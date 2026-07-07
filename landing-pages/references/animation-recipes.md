# Recetas de animación — GSAP + ScrollTrigger + Lenis en Astro

Principios primero, recetas después. GSAP ≥ 3.13 (todos los plugins, incluido SplitText, son gratis).

## Reglas

1. TODA animación vive dentro de `gsap.matchMedia()` con `prefers-reduced-motion`. Sin excepciones.
2. Anima solo `transform` y `opacity` (compositor). Nunca `width/height/top/left`. Excepción aceptada: `clip-path` para reveals de imagen.
3. Entrada del hero ≤ 1s total. El usuario vino a leer, no a ver una intro.
4. Nada de `opacity: 0` en el CSS: sin JS la página debe verse completa. `gsap.from()` se encarga del estado inicial.
5. Un solo lenguaje de movimiento: 1 ease de entrada (`power3.out`), `none` para scrubs, duraciones 0.5–0.9s. Consistencia > variedad.
6. Reveals de scroll con `once: true` — repetir la animación en cada scroll cansa.
7. Menos es más: 2–3 patrones de animación bien ejecutados en toda la página. Si todo se mueve, nada destaca.

## Setup

```html
<!-- src/layouts/Layout.astro -->
<script>
  import { initMotion } from "../scripts/motion";
  document.addEventListener("astro:page-load", initMotion);
</script>
```

```ts
// src/scripts/motion.ts
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { SplitText } from "gsap/SplitText";
import Lenis from "lenis";

gsap.registerPlugin(ScrollTrigger, SplitText);

export function initMotion() {
  // Lenis + ScrollTrigger sincronizados por el ticker de GSAP
  const lenis = new Lenis({ autoRaf: false });
  lenis.on("scroll", ScrollTrigger.update);
  gsap.ticker.add((t) => lenis.raf(t * 1000));
  gsap.ticker.lagSmoothing(0);

  const mm = gsap.matchMedia();
  mm.add("(prefers-reduced-motion: no-preference)", () => {
    heroIntro();
    scrollReveals();
    // activa aquí solo las recetas que la página use
    return () => {}; // matchMedia limpia los tweens al cambiar la media query
  });
}
```

Si se usan View Transitions de Astro, matar los triggers antes del swap:

```ts
document.addEventListener("astro:before-swap", () => {
  ScrollTrigger.getAll().forEach((st) => st.kill());
});
```

## Receta 1 — Entrada del hero (líneas enmascaradas)

```ts
function heroIntro() {
  const split = SplitText.create(".hero h1", { type: "lines", mask: "lines" });
  gsap
    .timeline({ defaults: { ease: "power3.out" } })
    .from(split.lines, { yPercent: 110, duration: 0.9, stagger: 0.08 })
    .from(".hero p", { y: 24, autoAlpha: 0, duration: 0.6 }, "-=0.5")
    .from(".hero [data-cta]", { y: 16, autoAlpha: 0, duration: 0.5 }, "-=0.35");
}
```

## Receta 2 — Reveal genérico al hacer scroll

Marca cualquier elemento con `data-reveal`:

```ts
function scrollReveals() {
  gsap.utils.toArray<HTMLElement>("[data-reveal]").forEach((el) => {
    gsap.from(el, {
      y: 40,
      autoAlpha: 0,
      duration: 0.8,
      ease: "power2.out",
      scrollTrigger: { trigger: el, start: "top 85%", once: true },
    });
  });
}
```

Para grupos (cards, logos) usar `stagger` sobre los hijos en lugar de N triggers.

## Receta 3 — Parallax sutil

```ts
gsap.utils.toArray<HTMLElement>("[data-parallax]").forEach((el) => {
  const speed = parseFloat(el.dataset.parallax ?? "0.15");
  gsap.to(el, {
    yPercent: speed * 100,
    ease: "none",
    scrollTrigger: { trigger: el.parentElement, scrub: true },
  });
});
```

`speed` entre 0.1 y 0.3. Más que eso marea.

## Receta 4 — Reveal de imagen con clip-path

```ts
gsap.utils.toArray<HTMLElement>("[data-img-reveal]").forEach((el) => {
  gsap.from(el, {
    clipPath: "inset(0 0 100% 0)",
    duration: 1,
    ease: "power3.inOut",
    scrollTrigger: { trigger: el, start: "top 80%", once: true },
  });
});
```

## Receta 5 — Sección pineada (pasos / features)

```ts
gsap
  .timeline({
    scrollTrigger: {
      trigger: "[data-pin]",
      start: "top top",
      end: "+=200%",
      pin: true,
      scrub: 0.5,
    },
  })
  .to("[data-step='1']", { autoAlpha: 0 })
  .from("[data-step='2']", { autoAlpha: 0 })
  .to("[data-step='2']", { autoAlpha: 0 })
  .from("[data-step='3']", { autoAlpha: 0 });
```

## Receta 6 — Scroll horizontal

```ts
const track = document.querySelector<HTMLElement>("[data-h-track]")!;
gsap.to(track, {
  x: () => -(track.scrollWidth - window.innerWidth),
  ease: "none",
  scrollTrigger: {
    trigger: "[data-h-section]",
    start: "top top",
    end: () => `+=${track.scrollWidth - window.innerWidth}`,
    pin: true,
    scrub: 1,
    invalidateOnRefresh: true,
  },
});
```

## Receta 7 — Contadores de métricas

```ts
gsap.utils.toArray<HTMLElement>("[data-count]").forEach((el) => {
  const end = parseFloat(el.dataset.count!);
  gsap.fromTo(
    el,
    { textContent: 0 },
    {
      textContent: end,
      duration: 1.6,
      ease: "power1.out",
      snap: { textContent: 1 },
      scrollTrigger: { trigger: el, start: "top 85%", once: true },
    },
  );
});
```

## Receta 8 — Botón magnético (microinteracción)

```ts
document.querySelectorAll<HTMLElement>("[data-magnetic]").forEach((btn) => {
  btn.addEventListener("mousemove", (e) => {
    const r = btn.getBoundingClientRect();
    gsap.to(btn, {
      x: (e.clientX - r.left - r.width / 2) * 0.3,
      y: (e.clientY - r.top - r.height / 2) * 0.3,
      duration: 0.4,
      ease: "power2.out",
    });
  });
  btn.addEventListener("mouseleave", () =>
    gsap.to(btn, { x: 0, y: 0, duration: 0.5, ease: "elastic.out(1, 0.4)" }),
  );
});
```

## Receta 9 — Marquee infinito (solo CSS, sin JS)

```css
.marquee { overflow: hidden; }
.marquee-track {
  display: flex;
  gap: var(--spacing-8);
  width: max-content;
  animation: marquee 30s linear infinite;
}
@keyframes marquee {
  to { transform: translateX(-50%); }
}
@media (prefers-reduced-motion: reduce) {
  .marquee-track { animation: none; }
}
```

El contenido del track se duplica en el HTML para el loop perfecto (dos copias, `aria-hidden="true"` en la segunda).
