<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from "vue";

// The scroll ruler from getartcraft.com, ported to Vue
// (storytold/artcraft-services: artcraft-website-next/src/components/ruler).
//
// A vertical instrument that replaces the scrollbar. The tick track is 1:1
// with the document (tick p% sits at p% of the page) and moves with the
// scroll. The needle travels the viewport like a scrollbar thumb, and at
// progress p it points exactly at the tick labelled p: the track carries a
// small scroll-dependent offset that reconciles the two mappings.
//
// Clicking the rail jumps there, dragging scrubs, and hovering zooms the
// rail into a whole-page map. Each section heading has three homes in the
// gutter: queued at the bottom (where you're going), riding the rail as a
// vertical word beside its section, and stacked at the top (where you've
// been). Every pose is a pure function of scroll, so it all reverses.
//
// Fine pointers on wide screens get the full instrument, reduced-motion
// visitors a static rail, and touch devices or small screens nothing.

type Section = { id: string; label: string };
type Mode = "full" | "static";
type Metrics = { adv: number[]; cum: number[]; total: number };
type Pose = { x: number; y: number; rot: number; scale: number; alpha: number };
type Measured = { index: number; label: string; anchor: number; bottom: number; title: boolean };

const props = defineProps<{
    sections: Section[];
    /** The first section is the page's own title block: it sits in the top stack from the first frame. */
    pageTitle?: boolean;
}>();

/** Height of the fixed site header. The needle travels below it. */
const NAV_H = 48;

const L = {
    edgePad: 12,
    railW: 60,
    minorPct: 1,
    labelPct: 5,
    thresholdPct: 12,
    headingPx: 34,
    ridingPx: 20,
    queuePx: 16,
    topPad: 28,
    currentGap: 26,
    queueSlot: 20,
    queuePad: 36,
    textPad: 0,
};
const M = {
    flipZone: 200,
    detachZone: 240,
    stagger: 0.16,
    arc: 28,
    jumpDur: 1.25,
    snapDelay: 400,
    snapDur: 0.7,
    introDelay: 0.7,
    introDur: 1,
    introStagger: 0.01,
    velRadius: 180,
    velMax: 0.6,
    zoomInDelay: 150,
    zoomOutDelay: 150,
    zoomLerp: 10,
    dragLerp: 0.18,
};
const K = {
    minorAlpha: 0.4,
    majorAlpha: 0.8,
    labelAlpha: 0.5,
    minorLen: 10,
    majorLen: 20,
    ghostAlpha: 1,
    ghostThick: 3,
    queueAlpha: 0.35,
    yieldPad: 24,
    needleFadePct: 3,
    bracketAlpha: 0.1,
    mapAlpha: 0.85,
    poolAlpha: 1,
    frostSolid: 40,
    frostGamma: 2.2,
    poolPad: 64,
};

const clamp01 = (x: number) => Math.max(0, Math.min(1, x));
const easeOutExpo = (t: number) => (t >= 1 ? 1 : 1 - Math.pow(2, -10 * t));
const easeInOutCubic = (t: number) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);

/** Progress p in [0,1] maps onto [NAV_H + pad, vh - pad], zoomed or not. */
function rulerMap(vh: number) {
    const base = NAV_H + L.edgePad;
    return {
        base,
        span: Math.max(1, vh - NAV_H - 2 * L.edgePad),
        drift: (p: number) => base - p * (NAV_H + 2 * L.edgePad),
    };
}

// The frost's inner feather: solid for the first part from the outer edge,
// then a power-curve falloff sampled into gradient stops.
const FROST_MASK = (() => {
    const stops = [`black ${K.frostSolid}%`];
    for (let k = 1; k < 8; k++) {
        const x = k / 8;
        stops.push(
            `rgba(0,0,0,${Math.pow(1 - x, K.frostGamma).toFixed(3)}) ${(K.frostSolid + x * (100 - K.frostSolid)).toFixed(1)}%`,
        );
    }
    stops.push("transparent 100%");
    return `linear-gradient(to left, ${stops.join(", ")})`;
})();

// The tick cascade plays once per visit; later pages bring the rail up settled.
let introPlayed = false;

const mode = ref<Mode | null>(null);
const geom = ref({ docH: 0, vh: 0, vw: 0 });
const metricsVersion = ref(0);
const labels = computed(() => props.sections.map((s) => s.label.toUpperCase()));

const railEl = ref<HTMLElement | null>(null);
const trackEl = ref<HTMLElement | null>(null);
const needleEl = ref<HTMLElement | null>(null);
const readoutEl = ref<HTMLElement | null>(null);
const ghostEl = ref<HTMLElement | null>(null);
const bracketEl = ref<HTMLElement | null>(null);
const topPoolEl = ref<HTMLElement | null>(null);
const bottomPoolEl = ref<HTMLElement | null>(null);
const rowEls: (HTMLElement | null)[] = [];
const lineEls: (HTMLElement | null)[] = [];
const labelEls: (HTMLElement | null)[] = [];
const digitEls: (HTMLElement | null)[] = [];
const letterEls: (HTMLElement | null)[][] = [];
const hitEls: (HTMLElement | null)[] = [];

const asEl = (el: unknown) => (el instanceof HTMLElement ? el : null);
function setLetterRef(si: number, li: number, el: unknown) {
    (letterEls[si] ??= [])[li] = asEl(el);
}

let metrics: Record<string, Metrics> = {};
let measured: Measured[] = [];
let raf = 0;
let lastNow = 0;
let railSpans: { top: number; bottom: number; k: number }[] = [];
let fineMq: MediaQueryList | undefined;
let motionMq: MediaQueryList | undefined;
let resizeObserver: ResizeObserver | undefined;

const zoom = { target: 0, p: 0, dragging: false };
const st = {
    vel: 0,
    lastY: 0,
    introStart: 0,
    introDone: false,
    prevDigits: [-1, -1, -1],
    prevPct: -1,
    readoutAbove: false,
    zoomIntent: false,
    zoomTimer: 0,
    zoomWrote: false,
    ghostActive: false,
    ghostY: 0,
    dragStartY: 0,
    dragMoved: 0,
    // Heading flow: at most one snap per organic-scroll episode. Snaps and
    // jumps disarm; only real user input re-arms.
    snapSince: null as number | null,
    snapping: false,
    armed: true,
    jumping: false,
    hoverWi: -1,
    hoverK: [] as number[],
    pressUntil: [] as number[],
};

// Programmatic scrolling (stands in for Lenis): a timed tween for jumps and
// snaps, and a damped chase for thumb drags. User input cancels both.
let tween: {
    from: number;
    to: number;
    start: number;
    dur: number;
    ease: (t: number) => number;
    end?: () => void;
} | null = null;
// The chase keeps its own position: read back from scrollY, whole-pixel
// rounding would swallow the last sub-pixel steps and it would never arrive.
let chase: { to: number; y: number } | null = null;

function maxScroll() {
    return Math.max(0, geom.value.docH - geom.value.vh);
}

function scrollTween(to: number, seconds: number, ease: (t: number) => number, end?: () => void) {
    stopScroll();
    const target = Math.max(0, Math.min(maxScroll(), to));
    if (mode.value !== "full") {
        window.scrollTo({ top: target, behavior: "instant" });
        end?.();
        return;
    }
    tween = { from: window.scrollY, to: target, start: performance.now(), dur: seconds * 1000, ease, end };
}

function stopScroll() {
    chase = null;
    const end = tween?.end;
    tween = null;
    end?.();
}

function stepScroll(now: number, dt: number) {
    if (tween) {
        const t = clamp01((now - tween.start) / Math.max(1, tween.dur));
        window.scrollTo({ top: tween.from + (tween.to - tween.from) * tween.ease(t), behavior: "instant" });
        if (t >= 1) {
            const end = tween.end;
            tween = null;
            end?.();
        }
    } else if (chase) {
        const c = chase;
        c.y = Math.abs(c.to - c.y) < 0.5 ? c.to : c.y + (c.to - c.y) * (1 - Math.exp(-M.dragLerp * 60 * dt));
        window.scrollTo({ top: c.y, behavior: "instant" });
        if (c.y === c.to && !zoom.dragging) chase = null;
    }
}

function onUserInput(event: Event) {
    if (
        event instanceof KeyboardEvent &&
        !["ArrowUp", "ArrowDown", "PageUp", "PageDown", "Home", "End", " "].includes(event.key)
    )
        return;
    st.armed = true;
    if (tween || chase) stopScroll();
}

function applyMode() {
    if (!fineMq || !motionMq) return;
    const mobileUa = /Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent);
    mode.value = !mobileUa && fineMq.matches ? (motionMq.matches ? "full" : "static") : null;
}

function measureGeom() {
    const next = {
        docH: document.documentElement.scrollHeight,
        vh: window.innerHeight,
        vw: document.documentElement.clientWidth,
    };
    const prev = geom.value;
    if (prev.docH !== next.docH || prev.vh !== next.vh || prev.vw !== next.vw) geom.value = next;
}

function measureSections() {
    measured = [];
    props.sections.forEach((section, index) => {
        const el = document.getElementById(section.id);
        if (!el) return;
        const rect = el.getBoundingClientRect();
        measured.push({
            index,
            label: labels.value[index],
            anchor: rect.top + window.scrollY,
            bottom: rect.bottom + window.scrollY,
            title: !!props.pageTitle && measured.length === 0,
        });
    });
}

// Per-letter advances, laid out in a hidden probe styled like the headings
// and normalized to a 1px font.
function measureLabels() {
    const probe = document.createElement("div");
    probe.style.cssText =
        "position:absolute;left:-9999px;top:0;visibility:hidden;white-space:pre;font-size:100px;line-height:1;" +
        "font-family:var(--craft-heading);font-stretch:118%;font-weight:620;";
    document.body.appendChild(probe);
    const out: Record<string, Metrics> = {};
    for (const label of labels.value) {
        probe.textContent = "";
        const spans = label.split("").map((ch) => {
            const span = document.createElement("span");
            span.textContent = ch;
            probe.appendChild(span);
            return span;
        });
        const adv = spans.map((span) => span.getBoundingClientRect().width / 100);
        const cum: number[] = [];
        let total = 0;
        for (const a of adv) {
            cum.push(total);
            total += a;
        }
        out[label] = { adv, cum, total };
    }
    probe.remove();
    metrics = out;
    metricsVersion.value++;
}

const ticks = computed(() => {
    const docH = geom.value.docH;
    if (!mode.value || !docH) return [];
    const out: { pct: number; docY: number; major: boolean; alpha: number }[] = [];
    for (let p = 0; p <= 100 + 1e-6; p += L.minorPct) {
        const pct = Math.round(p * 100) / 100;
        const major = Math.abs(pct % L.labelPct) < 1e-6;
        out.push({ pct, docY: (pct / 100) * docH, major, alpha: major ? K.majorAlpha : K.minorAlpha });
    }
    return out;
});

// Contrast pools sized from the stacks' worst-case bounding boxes.
const pools = computed(() => {
    void metricsVersion.value;
    const n = props.sections.length;
    let width = 260;
    for (const label of labels.value) {
        const m = metrics[label];
        if (m) width = Math.max(width, m.total * L.headingPx);
    }
    width += L.railW + L.textPad + K.poolPad;
    return {
        top: {
            width: `${width}px`,
            height: `${NAV_H + L.topPad + Math.max(0, n - 1) * L.queueSlot + L.currentGap + L.headingPx + K.poolPad}px`,
        },
        bottom: { width: `${width}px`, height: `${L.queuePad + n * L.queueSlot + K.poolPad}px` },
    };
});

function frame(now: number) {
    raf = requestAnimationFrame(frame);
    const dt = Math.min((now - lastNow) / 1000, 0.1) || 0.016;
    lastNow = now;
    const { docH, vh } = geom.value;
    if (!mode.value || !docH || !vh) return;
    stepScroll(now, dt);

    const full = mode.value === "full";
    const scrollY = window.scrollY;
    const progress = clamp01(scrollY / Math.max(1, docH - vh));
    const raw = (scrollY - st.lastY) / dt;
    st.lastY = scrollY;
    st.vel += (raw - st.vel) * (1 - Math.exp(-6 * dt));
    const map = rulerMap(vh);
    const drift = map.drift(progress);

    // Zoom morph: hover intent (or a drag) compresses the document-scale
    // ruler onto the stationary needle.
    if (full) {
        zoom.target = st.zoomIntent || zoom.dragging ? 1 : 0;
        zoom.p += (zoom.target - zoom.p) * (1 - Math.exp(-M.zoomLerp * dt));
        if (zoom.target === 0 && zoom.p < 0.0005) zoom.p = 0;
        if (zoom.target === 1 && zoom.p > 0.9995) zoom.p = 1;
        flowHeadings(now, dt, scrollY, drift, map);
    }
    paintRuler(now, scrollY, progress, drift, map, full ? zoom.p : 0, full);
}

function paintRuler(
    now: number,
    scrollY: number,
    progress: number,
    drift: number,
    map: ReturnType<typeof rulerMap>,
    z: number,
    full: boolean,
) {
    const { docH, vh } = geom.value;
    if (trackEl.value) trackEl.value.style.transform = `translate3d(0, ${-scrollY + drift}px, 0)`;

    const ny = map.base + progress * map.span;
    if (needleEl.value) {
        needleEl.value.style.transform = `translate3d(0, ${ny}px, 0)`;
        // Quiet at the very top of the page.
        needleEl.value.style.opacity = String(clamp01(progress / Math.max(0.001, K.needleFadePct / 100)));
    }
    const above = ny > vh - 26;
    if (readoutEl.value && above !== st.readoutAbove) {
        st.readoutAbove = above;
        readoutEl.value.style.top = above ? "-14px" : "4px";
    }

    const pct = Math.round(progress * 100);
    if (pct !== st.prevPct) {
        st.prevPct = pct;
        railEl.value?.setAttribute("aria-valuenow", String(pct));
        const str = String(pct).padStart(3, "0");
        for (let c = 0; c < 3; c++) {
            const d = str.charCodeAt(c) - 48;
            if (d !== st.prevDigits[c]) {
                st.prevDigits[c] = d;
                const col = digitEls[c];
                if (col) col.style.transform = `translateY(${-d}em)`;
            }
        }
    }

    if (bracketEl.value) {
        const b = bracketEl.value;
        b.style.transform = `translate3d(0, ${map.base + (scrollY / docH) * map.span}px, 0)`;
        b.style.height = `${(vh / docH) * map.span}px`;
        b.style.opacity = String(z);
    }

    if (ghostEl.value) {
        const g = ghostEl.value;
        if (st.ghostActive) {
            g.style.transform = `translate3d(0, ${st.ghostY}px, 0)`;
            g.style.opacity = String(K.ghostAlpha * (0.2 + 0.8 * z));
        } else {
            g.style.opacity = "0";
        }
    }

    const list = ticks.value;
    if (!full || !list.length) return;

    // Load cascade: ticks draw in from the outer edge, top-down.
    if (!st.introDone) {
        const t0 = (now - st.introStart) / 1000 - M.introDelay;
        for (let i = 0; i < list.length; i++) {
            const el = lineEls[i];
            if (!el) continue;
            const t = clamp01((t0 - i * M.introStagger) / M.introDur);
            const e = 1 - Math.pow(1 - t, 3);
            el.style.transform = `scaleX(${e})`;
            el.style.opacity = String(list[i].alpha * e);
        }
        if (t0 >= (list.length - 1) * M.introStagger + M.introDur) st.introDone = true;
        return;
    }

    // Each tick blends from its live 1:1 position toward its compact map
    // position by z, and ticks near the needle stretch with scroll speed.
    const needleDocY = progress * docH;
    const velNorm = clamp01(Math.abs(st.vel) / 3000);
    const writeZoom = z > 0 || st.zoomWrote;
    for (let i = 0; i < list.length; i++) {
        const liveY = list[i].docY - scrollY + drift;
        const compactY = map.base + (list[i].pct / 100) * map.span;
        if (writeZoom) {
            const row = rowEls[i];
            if (row) row.style.transform = z > 0 ? `translate3d(0, ${z * (compactY - liveY)}px, 0)` : "";
        }

        // Percent labels fade out of a riding word's way and recover behind it.
        const label = labelEls[i];
        if (label) {
            const y = liveY + z * (compactY - liveY);
            let fade = 1;
            if (K.yieldPad > 0 && z < 1) {
                for (const span of railSpans) {
                    const d = y < span.top ? span.top - y : y > span.bottom ? y - span.bottom : 0;
                    if (d < K.yieldPad) fade = Math.min(fade, 1 - span.k * (1 - d / K.yieldPad));
                }
            }
            label.style.opacity = String(K.labelAlpha * (1 - (1 - fade) * (1 - z)));
        }

        const el = lineEls[i];
        if (!el) continue;
        const dist = Math.abs(list[i].docY - needleDocY);
        if (dist < M.velRadius && M.velRadius > 0) {
            const t = 1 - dist / M.velRadius;
            const boost = velNorm * t * t;
            el.style.transform = `scaleX(${1 + M.velMax * boost})`;
            el.style.opacity = String(Math.min(1, list[i].alpha + 0.6 * boost));
        } else {
            el.style.transform = "scaleX(1)";
            el.style.opacity = String(list[i].alpha);
        }
    }
    st.zoomWrote = z > 0;
}

function flowHeadings(now: number, dt: number, scrollY: number, drift: number, map: ReturnType<typeof rulerMap>) {
    if (!measured.length || !metricsVersion.value) return;
    const { docH, vh, vw } = geom.value;
    const maxY = Math.max(1, docH - vh);
    const T = (L.thresholdPct / 100) * vh;
    const yTopLine = NAV_H + L.topPad;
    const yQueueLine = vh - L.queuePad;
    const hp = L.headingPx;
    const rs = L.ridingPx / hp;
    const qs = L.queuePx / hp;
    const railCenterX = vw - L.railW / 2;
    // Zoomed map: every word converges on a horizontal label at its section's true percent.
    const zoomE = easeInOutCubic(zoom.p);

    // Phase pass. Anchors increase with index, so stacked words are always a
    // prefix and at most one word is mid-flip at a time.
    const phases = measured.map((s) => {
        const rideLen = (metrics[s.label]?.total ?? 0) * hp * rs;
        const v = s.anchor - scrollY + drift;
        let flipP: number;
        let detachP = 0;
        let scrollFlip: { start: number; end: number } | null = null;
        if (s.title) {
            // The page's own title block is current from the first frame.
            flipP = 1;
            detachP = 1;
        } else {
            flipP = clamp01((T + M.flipZone - v) / M.flipZone);
            // A section too short to ever carry its word up to the flip line
            // flips between "section fully in view" and "no more scroll".
            if (s.anchor - maxY > T) {
                const endStart = Math.min(s.bottom - vh, maxY - 24);
                const zone = Math.max(24, maxY - endStart);
                flipP = Math.max(flipP, clamp01((scrollY - endStart) / zone));
                scrollFlip = { start: endStart, end: maxY };
            }
        }
        return { v, rideLen, flipP, detachP, scrollFlip, yq: yQueueLine };
    });

    // Backward pass: a word's queue slot depends on the words below it, and
    // its detach completes when its riding column's bottom reaches that slot.
    let below = 0;
    for (let wi = measured.length - 1; wi >= 0; wi--) {
        if (measured[wi].title) continue;
        const ph = phases[wi];
        ph.yq = yQueueLine - L.queueSlot * below;
        ph.detachP = clamp01((ph.yq + M.detachZone - (ph.v + ph.rideLen)) / M.detachZone);
        below += 1 - ph.detachP;
    }

    railSpans = [];
    let stackedCount = 0;
    let flipShift = 0;
    let topK = 0;
    let botK = 0;
    for (const ph of phases) {
        if (ph.flipP >= 1) stackedCount++;
        else if (ph.flipP > 0) flipShift += ph.flipP;
        topK = Math.max(topK, ph.flipP);
        botK = Math.max(botK, 1 - ph.detachP);
    }
    if (topPoolEl.value) topPoolEl.value.style.opacity = String(K.poolAlpha * topK);
    if (bottomPoolEl.value) bottomPoolEl.value.style.opacity = String(K.poolAlpha * botK);

    // Horizontal home: letters run inward from the rail, tail nearest it.
    const horizPose = (m: Metrics, i: number, yLine: number, s: number, alpha: number): Pose => {
        const along = (m.cum[i] + m.adv[i] / 2) * hp * s;
        return { x: vw - (L.railW + L.textPad + m.total * hp * s - along), y: yLine, rot: 0, scale: s, alpha };
    };
    // Vertical column (reading upward) with its top at `top`.
    const ridePose = (m: Metrics, i: number, top: number): Pose => ({
        x: railCenterX,
        y: top + (m.total - m.cum[i] - m.adv[i] / 2) * hp * rs,
        rot: -90,
        scale: rs,
        alpha: K.queueAlpha,
    });

    for (let wi = 0; wi < measured.length; wi++) {
        const s = measured[wi];
        const m = metrics[s.label];
        const letters = letterEls[s.index];
        if (!m || !letters) continue;
        const { v, rideLen, flipP, detachP, yq } = phases[wi];
        const n = m.adv.length;

        let p: number;
        let from: (i: number) => Pose;
        let to: (i: number) => Pose;
        let reverseStagger = true;
        if (flipP > 0) {
            p = flipP;
            from = (i) => ridePose(m, i, v);
            if (flipP >= 1) {
                // The newest stacked word holds the full-size "current" pose and
                // demotes into the compact pile as the next word flips in.
                const demote = wi === stackedCount - 1 ? flipShift : 1;
                const y = yTopLine + wi * L.queueSlot + L.currentGap * (1 - demote);
                const scale = 1 - (1 - qs) * demote;
                const alpha = 1 - (1 - K.queueAlpha) * demote;
                to = (i) => horizPose(m, i, y, scale, alpha);
            } else {
                to = (i) => horizPose(m, i, yTopLine + wi * L.queueSlot + L.currentGap, 1, 1);
            }
        } else if (detachP < 1) {
            // Morph from the queue slot to the riding pose resting just above it.
            p = detachP;
            const vForm = yq - rideLen;
            to = (i) => ridePose(m, i, vForm);
            from = (i) => horizPose(m, i, yq, qs, K.queueAlpha);
        } else {
            p = 1;
            reverseStagger = false;
            from = to = (i) => ridePose(m, i, v);
        }

        // Staggered eased progress along an inward-bowed quadratic curve.
        const span = 1 + (n - 1) * M.stagger;
        const mapY = map.base + (s.anchor / docH) * map.span;
        const prevK = st.hoverK[s.index] ?? 0;
        const hk = (st.hoverK[s.index] =
            prevK + ((st.hoverWi === s.index ? 1 : 0) - prevK) * (1 - Math.exp(-dt / 0.08)));
        const pk = clamp01(((st.pressUntil[s.index] ?? 0) - now) / 350);
        let minX = Infinity;
        let maxX = -Infinity;
        let minY = Infinity;
        let maxYb = -Infinity;
        let maxAlpha = 0;
        for (let i = 0; i < n; i++) {
            const el = letters[i];
            if (!el) continue;
            const si = reverseStagger ? n - 1 - i : i;
            const e = easeInOutCubic(clamp01(p * span - si * M.stagger));
            const a = from(i);
            const b = to(i);
            const cx = (a.x + b.x) / 2 - M.arc;
            const cy = (a.y + b.y) / 2;
            const u = 1 - e;
            let x = u * u * a.x + 2 * u * e * cx + e * e * b.x;
            let y = u * u * a.y + 2 * u * e * cy + e * e * b.y;
            let rot = a.rot + (b.rot - a.rot) * e;
            let scale = a.scale + (b.scale - a.scale) * e;
            let alpha = a.alpha + (b.alpha - a.alpha) * e;
            if (zoomE > 0) {
                const mp = horizPose(m, i, mapY, qs, K.mapAlpha);
                x += (mp.x - x) * zoomE;
                y += (mp.y - y) * zoomE;
                rot *= 1 - zoomE;
                scale += (mp.scale - scale) * zoomE;
                alpha += (mp.alpha - alpha) * zoomE;
            }
            el.style.transform = `translate3d(${x}px, ${y}px, 0) translate(-50%, -50%) rotate(${rot}deg) scale(${scale})`;
            // Dimming is a solid ink-toward-page mix, not translucency, so dimmed
            // headings still mask whatever passes beneath them.
            el.style.opacity = "1";
            const aEff = alpha + (1 - alpha) * hk;
            const baseCol =
                aEff >= 0.995
                    ? "var(--white)"
                    : `color-mix(in srgb, var(--white) ${(clamp01(aEff) * 100).toFixed(1)}%, var(--background))`;
            el.style.color =
                pk > 0.01 ? `color-mix(in srgb, var(--primary) ${(pk * 70).toFixed(0)}%, ${baseCol})` : baseCol;
            maxAlpha = Math.max(maxAlpha, alpha);
            // Per-axis extents, swapped when the glyph turns vertical, so hit boxes stay tight.
            const wHalf = (m.adv[i] * hp * scale) / 2 + 2;
            const hHalf = (hp * scale) / 2 + 2;
            const vertical = Math.abs(rot) > 45;
            const xHalf = vertical ? hHalf : wHalf;
            const yHalf = vertical ? wHalf : hHalf;
            minX = Math.min(minX, x - xHalf);
            maxX = Math.max(maxX, x + xHalf);
            minY = Math.min(minY, y - yHalf);
            maxYb = Math.max(maxYb, y + yHalf);
        }

        // Publish the settled riding column so tick labels can yield to it.
        const onRail = detachP * (1 - flipP);
        if (onRail > 0.02) railSpans.push({ top: v, bottom: v + rideLen, k: onRail });

        const hit = hitEls[s.index];
        if (hit && Number.isFinite(minX)) {
            hit.style.left = `${minX - 2}px`;
            hit.style.top = `${minY - 2}px`;
            hit.style.width = `${maxX - minX + 4}px`;
            hit.style.height = `${maxYb - minY + 4}px`;
            hit.style.pointerEvents = maxAlpha > 0.05 ? "auto" : "none";
        }
    }

    // Snap: scroll resting with a top flip half-done resolves to the nearest
    // side after a beat.
    const midIdx = phases.findIndex((ph) => ph.flipP > 0.04 && ph.flipP < 0.96);
    if (zoom.dragging) st.armed = true;
    if (st.snapping) {
        if (midIdx < 0) st.snapping = false;
    } else if (midIdx >= 0 && st.armed && !st.jumping && Math.abs(st.vel) < 30 && !zoom.dragging && zoom.p < 0.3) {
        if (st.snapSince === null) {
            st.snapSince = now;
        } else if (now - st.snapSince > M.snapDelay) {
            const ph = phases[midIdx];
            const sMid = measured[midIdx];
            let target: number;
            if (ph.scrollFlip) {
                target = ph.flipP >= 0.5 ? ph.scrollFlip.end + 4 : ph.scrollFlip.start - 4;
            } else {
                const vTarget = ph.flipP >= 0.5 ? T - 4 : T + M.flipZone + 4;
                target = sMid.anchor + drift - vTarget;
            }
            // Scroll bounds keeping a word fully flipped / fully unflipped.
            const boundsFor = (sec: Measured, phase: (typeof phases)[number]) => {
                const yFlip = sec.anchor + drift - T - 0.04 * M.flipZone;
                const yUnflip = sec.anchor + drift - T - 0.96 * M.flipZone;
                if (!phase.scrollFlip) return { yFlip, yUnflip };
                const range = phase.scrollFlip.end - phase.scrollFlip.start;
                return {
                    yFlip: Math.min(yFlip, phase.scrollFlip.start + 0.96 * range),
                    yUnflip: Math.min(yUnflip, phase.scrollFlip.start + 0.04 * range),
                };
            };
            // Nudge the target so every other resolved word stays resolved;
            // if the windows conflict, the original target stands.
            let adj = target;
            for (let wj = 0; wj < phases.length; wj++) {
                if (wj === midIdx) continue;
                const bw = boundsFor(measured[wj], phases[wj]);
                if (phases[wj].flipP >= 0.96) adj = Math.max(adj, bw.yFlip + 2);
                else if (phases[wj].flipP <= 0.04) adj = Math.min(adj, bw.yUnflip - 2);
            }
            const bm = boundsFor(sMid, ph);
            const midOk = ph.flipP >= 0.5 ? adj >= bm.yFlip : adj <= bm.yUnflip;
            stopScroll();
            st.snapping = true;
            st.armed = false;
            st.snapSince = null;
            scrollTween(midOk ? adj : target, M.snapDur, easeInOutCubic, () => {
                st.snapping = false;
            });
        }
    } else {
        st.snapSince = null;
    }
}

// Hover intent: the zoom engages and relaxes after a short beat, so grazing
// the viewport edge doesn't fire it.
function scheduleZoom(on: boolean) {
    window.clearTimeout(st.zoomTimer);
    st.zoomTimer = window.setTimeout(
        () => {
            st.zoomIntent = on;
        },
        on ? M.zoomInDelay : M.zoomOutDelay,
    );
}

function progressAt(clientY: number) {
    const map = rulerMap(geom.value.vh);
    return clamp01((clientY - map.base) / map.span);
}

function railClick(event: MouseEvent) {
    if (st.dragMoved > 4) return; // that was a drag, not a click
    const target = progressAt(event.clientY) * maxScroll();
    const dist = Math.abs(target - window.scrollY);
    scrollTween(target, M.jumpDur * (0.4 + 0.6 * Math.min(1, dist / (geom.value.vh * 2.5))), easeOutExpo);
}

function railPointerEnter() {
    if (mode.value === "full") scheduleZoom(true);
}

function railPointerLeave() {
    if (mode.value !== "full") return;
    st.ghostActive = false;
    if (!zoom.dragging) scheduleZoom(false);
}

function railPointerMove(event: PointerEvent) {
    if (mode.value !== "full") return;
    const map = rulerMap(geom.value.vh);
    const y = Math.max(map.base, Math.min(map.base + map.span, event.clientY));
    st.ghostActive = true;
    st.ghostY = y;
    // Absolute thumb drag: the page chases the cursor; release stops.
    if (zoom.dragging) {
        st.dragMoved = Math.max(st.dragMoved, Math.abs(event.clientY - st.dragStartY));
        tween = null;
        chase = { to: progressAt(y) * maxScroll(), y: chase?.y ?? window.scrollY };
    }
}

function railPointerDown(event: PointerEvent) {
    if (mode.value !== "full" || !event.isPrimary || event.button !== 0) return;
    event.preventDefault();
    st.dragStartY = event.clientY;
    st.dragMoved = 0;
    zoom.dragging = true;
    (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
}

function railPointerUp(event: PointerEvent) {
    if (!zoom.dragging) return;
    zoom.dragging = false;
    // Capture suppressed enter/leave while dragging: relax the zoom ourselves
    // if the pointer let go outside the rail.
    const rect = railEl.value?.getBoundingClientRect();
    const inside =
        !!rect &&
        event.clientX >= rect.left &&
        event.clientX <= rect.right &&
        event.clientY >= rect.top &&
        event.clientY <= rect.bottom;
    if (!inside) {
        st.ghostActive = false;
        scheduleZoom(false);
    }
}

function jump(event: MouseEvent, index: number) {
    event.preventDefault();
    event.stopPropagation();
    stopScroll();
    st.pressUntil[index] = performance.now() + 350;
    // A jump lands exactly where the user asked: no snap may fight it.
    st.armed = false;
    st.jumping = true;
    const el = document.getElementById(props.sections[index].id);
    const target = el ? el.getBoundingClientRect().top + window.scrollY - NAV_H : 0;
    scrollTween(target, M.jumpDur, easeOutExpo, () => {
        st.jumping = false;
    });
}

function hoverWord(index: number, on: boolean) {
    if (on) st.hoverWi = index;
    else if (st.hoverWi === index) st.hoverWi = -1;
}

function start() {
    cancelAnimationFrame(raf);
    st.lastY = window.scrollY;
    st.prevPct = -1;
    st.prevDigits = [-1, -1, -1];
    st.readoutAbove = false;
    st.zoomWrote = false;
    st.introDone = introPlayed || mode.value !== "full";
    st.introStart = performance.now();
    if (mode.value === "full") introPlayed = true;
    lastNow = performance.now();
    raf = requestAnimationFrame(frame);
}

function stop() {
    cancelAnimationFrame(raf);
    raf = 0;
    window.clearTimeout(st.zoomTimer);
    st.zoomIntent = false;
    zoom.target = zoom.p = 0;
    zoom.dragging = false;
    tween = null;
    chase = null;
}

watch(mode, (next) => {
    stop();
    if (!next) return;
    measureGeom();
    measureSections();
    if (next === "full") document.fonts.ready.then(measureLabels).catch(measureLabels);
    start();
});
watch(geom, measureSections);
watch(labels, () => {
    if (mode.value === "full") measureLabels();
    measureSections();
});

onMounted(() => {
    fineMq = window.matchMedia("(pointer: fine) and (hover: hover) and (min-width: 1024px)");
    motionMq = window.matchMedia("(prefers-reduced-motion: no-preference)");
    fineMq.addEventListener("change", applyMode);
    motionMq.addEventListener("change", applyMode);
    resizeObserver = new ResizeObserver(measureGeom);
    resizeObserver.observe(document.body);
    window.addEventListener("resize", measureGeom);
    document.fonts.ready.then(measureGeom).catch(() => {});
    window.addEventListener("wheel", onUserInput, { passive: true });
    window.addEventListener("touchmove", onUserInput, { passive: true });
    window.addEventListener("keydown", onUserInput);
    applyMode();
});

onUnmounted(() => {
    stop();
    fineMq?.removeEventListener("change", applyMode);
    motionMq?.removeEventListener("change", applyMode);
    resizeObserver?.disconnect();
    window.removeEventListener("resize", measureGeom);
    window.removeEventListener("wheel", onUserInput);
    window.removeEventListener("touchmove", onUserInput);
    window.removeEventListener("keydown", onUserInput);
});
</script>

<template>
    <template v-if="mode">
        <div
            ref="railEl"
            class="ruler-rail"
            role="scrollbar"
            aria-orientation="vertical"
            aria-valuemin="0"
            aria-valuemax="100"
            aria-valuenow="0"
            aria-label="Page position"
            :style="{ width: `${L.railW}px` }"
            @click="railClick"
            @pointerenter="railPointerEnter"
            @pointerleave="railPointerLeave"
            @pointermove="railPointerMove"
            @pointerdown="railPointerDown"
            @pointerup="railPointerUp"
            @pointercancel="railPointerUp"
        >
            <div class="ruler-frost" aria-hidden="true" :style="{ '--ruler-frost-mask': FROST_MASK }" />
            <div ref="trackEl" class="ruler-track" aria-hidden="true" :style="{ height: `${geom.docH}px` }">
                <div
                    v-for="(tick, i) in ticks"
                    :key="tick.pct"
                    :ref="(el) => (rowEls[i] = asEl(el))"
                    class="ruler-tick"
                    :style="{ top: `${tick.docY}px` }"
                >
                    <span
                        :ref="(el) => (lineEls[i] = asEl(el))"
                        class="ruler-tick-line"
                        :style="{
                            width: `${tick.major ? K.majorLen : K.minorLen}px`,
                            opacity: mode === 'full' ? 0 : tick.alpha,
                        }"
                    />
                    <span
                        v-if="tick.major"
                        :ref="(el) => (labelEls[i] = asEl(el))"
                        class="ruler-tick-label"
                        :style="{ right: `${K.majorLen + 4}px`, opacity: K.labelAlpha }"
                        >{{ tick.pct }}</span
                    >
                </div>
            </div>
            <div v-if="mode === 'full'" ref="bracketEl" class="ruler-bracket" aria-hidden="true">
                <div class="ruler-bracket-fill" :style="{ opacity: K.bracketAlpha }" />
                <span class="ruler-bracket-edge is-top" />
                <span class="ruler-bracket-edge is-bottom" />
            </div>
            <div ref="needleEl" class="ruler-needle" aria-hidden="true">
                <span class="ruler-needle-line" />
                <span ref="readoutEl" class="ruler-readout">
                    <span class="ruler-digits">
                        <span
                            v-for="c in 3"
                            :key="c"
                            :ref="(el) => (digitEls[c - 1] = asEl(el))"
                            class="ruler-digit-col"
                        >
                            <span v-for="d in 10" :key="d">{{ d - 1 }}</span>
                        </span>
                    </span>
                    <span class="ruler-percent">%</span>
                </span>
            </div>
        </div>

        <div
            v-if="mode === 'full'"
            ref="ghostEl"
            class="ruler-ghost"
            aria-hidden="true"
            :style="{ width: `${L.railW}px` }"
        >
            <div
                class="ruler-ghost-line"
                :style="{
                    top: `${-K.ghostThick / 2}px`,
                    width: `${L.railW}px`,
                    height: `${K.ghostThick}px`,
                    opacity: K.ghostAlpha,
                }"
            />
        </div>

        <template v-if="mode === 'full'">
            <!-- Frosted page-colour pools behind the top stack and bottom queue. -->
            <div v-if="metricsVersion" class="ruler-pools" aria-hidden="true">
                <div ref="topPoolEl" class="ruler-pool is-top" :style="pools.top" />
                <div ref="bottomPoolEl" class="ruler-pool is-bottom" :style="pools.bottom" />
            </div>
            <div v-show="metricsVersion" class="ruler-words">
                <template v-for="(section, si) in sections" :key="section.id">
                    <a
                        :ref="(el) => (hitEls[si] = asEl(el))"
                        :href="`#${section.id}`"
                        class="ruler-hit"
                        :aria-label="`Jump to ${section.label}`"
                        @click="jump($event, si)"
                        @pointerenter="hoverWord(si, true)"
                        @pointerleave="hoverWord(si, false)"
                    />
                    <span
                        v-for="(ch, li) in labels[si].split('')"
                        :key="li"
                        :ref="(el) => setLetterRef(si, li, el)"
                        class="ruler-letter ruler-display"
                        aria-hidden="true"
                        :style="{ fontSize: `${L.headingPx}px` }"
                        >{{ ch }}</span
                    >
                </template>
            </div>
        </template>

        <nav
            v-else-if="mode === 'static'"
            class="ruler-static-nav"
            aria-label="Sections"
            :style="{ bottom: `${L.queuePad}px`, right: `${L.railW + L.textPad}px` }"
        >
            <!-- Reduced motion: a plain section index by the rail's bottom. -->
            <div class="ruler-static-pool" aria-hidden="true" :style="{ opacity: K.poolAlpha }" />
            <ul>
                <li v-for="(section, si) in sections" :key="section.id">
                    <a
                        :href="`#${section.id}`"
                        class="ruler-display"
                        :style="{ fontSize: `${L.queuePx + 2}px` }"
                        @click="jump($event, si)"
                        >{{ labels[si] }}</a
                    >
                </li>
            </ul>
        </nav>
    </template>
</template>

<style scoped lang="scss">
.ruler-display {
    font-family: var(--craft-heading);
    font-stretch: 118%;
    font-weight: 620;
}
.ruler-rail {
    position: fixed;
    top: 0;
    bottom: 0;
    right: 0;
    z-index: 40;
    overflow: hidden;
    cursor: crosshair;
    touch-action: none;
    user-select: none;
}
.ruler-frost {
    position: absolute;
    inset: 0;
    backdrop-filter: blur(9px);
    -webkit-backdrop-filter: blur(9px);
    background-color: color-mix(in srgb, var(--background) 55%, transparent);
    mask-image: var(--ruler-frost-mask);
    -webkit-mask-image: var(--ruler-frost-mask);
}
.ruler-track {
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
}
.ruler-tick {
    position: absolute;
    left: 0;
    right: 0;
    height: 0;
}
.ruler-tick-line {
    position: absolute;
    display: block;
    right: 0;
    top: 0;
    height: 1px;
    background: var(--white);
    transform-origin: right center;
}
.ruler-tick-label,
.ruler-readout {
    position: absolute;
    font-family: var(--craft-mono);
    font-size: 9px;
    letter-spacing: 0.08em;
    line-height: 1;
}
.ruler-tick-label {
    top: 0;
    transform: translateY(-50%);
    color: var(--white);
}
.ruler-bracket {
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    height: 0;
    opacity: 0;
}
.ruler-bracket-fill {
    position: absolute;
    inset: 0;
    background: var(--white);
}
.ruler-bracket-edge {
    position: absolute;
    display: block;
    left: 0;
    right: 0;
    height: 1px;
    background: var(--white);
    opacity: 0.5;
    &.is-top {
        top: 0;
    }
    &.is-bottom {
        bottom: 0;
    }
}
.ruler-needle {
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    height: 0;
    opacity: 0;
}
.ruler-needle-line {
    position: absolute;
    display: block;
    left: 0;
    right: 0;
    top: 0;
    height: 1px;
    background: var(--primary);
    box-shadow: 0 0 6px var(--primary);
}
.ruler-readout {
    right: 2px;
    top: 4px;
    white-space: nowrap;
    color: var(--primary);
}
.ruler-percent {
    margin-left: 2px;
}
// Rolling odometer: digit columns translate by whole digits.
.ruler-digits {
    display: inline-flex;
    height: 1em;
    overflow: hidden;
    line-height: 1;
    vertical-align: top;
}
.ruler-digit-col {
    display: flex;
    flex-direction: column;
    transition: transform 280ms cubic-bezier(0.2, 0.9, 0.2, 1);
    > span {
        display: block;
        height: 1em;
    }
}
.ruler-ghost {
    position: fixed;
    top: 0;
    right: 0;
    height: 0;
    z-index: 40;
    opacity: 0;
    pointer-events: none;
}
.ruler-ghost-line {
    position: absolute;
    display: block;
    right: 0;
    background: var(--white);
}
.ruler-pools {
    position: fixed;
    inset: 0;
    z-index: 39;
    pointer-events: none;
}
.ruler-pool {
    position: absolute;
    right: 0;
    opacity: 0;
    backdrop-filter: blur(9px);
    -webkit-backdrop-filter: blur(9px);
    background-color: color-mix(in srgb, var(--background) 80%, transparent);
    // The fade completes inside the box, so its bounds never read as a cut.
    --pool-fade:
        black 38%, rgba(0, 0, 0, 0.82) 56%, rgba(0, 0, 0, 0.48) 72%, rgba(0, 0, 0, 0.2) 86%, rgba(0, 0, 0, 0.05) 94%,
        transparent 97%;
    &.is-top {
        top: 0;
        mask-image: radial-gradient(100% 100% at 100% 0%, var(--pool-fade));
        -webkit-mask-image: radial-gradient(100% 100% at 100% 0%, var(--pool-fade));
    }
    &.is-bottom {
        bottom: 0;
        mask-image: radial-gradient(100% 100% at 100% 100%, var(--pool-fade));
        -webkit-mask-image: radial-gradient(100% 100% at 100% 100%, var(--pool-fade));
    }
}
.ruler-words {
    position: fixed;
    inset: 0;
    z-index: 40;
    pointer-events: none;
}
.ruler-hit {
    position: absolute;
    cursor: pointer;
    pointer-events: none;
}
.ruler-letter {
    position: absolute;
    top: 0;
    left: 0;
    line-height: 1;
    white-space: pre;
    opacity: 0;
    color: var(--white);
    will-change: transform, opacity;
    text-shadow:
        0 0 4px var(--background),
        0 0 10px var(--background);
}
.ruler-static-nav {
    position: fixed;
    z-index: 40;
    text-align: right;
    ul {
        position: relative;
        display: flex;
        flex-direction: column;
        gap: 6px;
        margin: 0;
        padding: 0;
        list-style: none;
    }
    a {
        color: var(--white);
        text-decoration: none;
        &:hover {
            color: var(--white);
        }
        &:active {
            color: var(--primary);
        }
    }
}
.ruler-static-pool {
    position: absolute;
    inset: -40px -64px;
    backdrop-filter: blur(9px);
    -webkit-backdrop-filter: blur(9px);
    background-color: color-mix(in srgb, var(--background) 82%, transparent);
    mask-image: radial-gradient(closest-side, black 55%, transparent 100%);
    -webkit-mask-image: radial-gradient(closest-side, black 55%, transparent 100%);
}
</style>
