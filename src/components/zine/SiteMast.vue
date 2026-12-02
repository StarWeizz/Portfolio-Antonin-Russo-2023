<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const links = [
  { id: 'index', label: 'Index' },
  { id: 'parcours', label: 'Parcours' },
  { id: 'outils', label: 'Outils' },
  { id: 'contact', label: 'Contact' },
]

const open = ref(false)
const active = ref('')
const scrolled = ref(false)
let observer

const onScroll = () => { scrolled.value = window.scrollY > 8 }
const onKey = (e) => { if (e.key === 'Escape') open.value = false }

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('keydown', onKey)
  // Section courante : celle dont le titre a dépassé le tiers haut de l'écran
  observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => { if (entry.isIntersecting) active.value = entry.target.id })
  }, { rootMargin: '-30% 0px -60% 0px' })
  links.forEach(({ id }) => { const el = document.getElementById(id); if (el) observer.observe(el) })
})
onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('keydown', onKey)
  observer?.disconnect()
})
</script>

<template>
  <header class="mast" :class="{ scrolled, open }">
    <a class="brand" href="#" aria-label="Antonin Russo, retour en haut">
      <span class="mono">AR</span>
      <span class="who">Antonin Russo</span>
    </a>

    <button class="burger" type="button" :aria-expanded="open" aria-controls="menu" @click="open = !open">
      <span class="sr">Menu</span><span class="bars" aria-hidden="true"></span>
    </button>

    <nav id="menu" aria-label="Sommaire">
      <a v-for="link in links" :key="link.id" :href="`#${link.id}`" :class="{ on: active === link.id }"
         :aria-current="active === link.id ? 'true' : undefined" @click="open = false">{{ link.label }}</a>
      <a class="cv" href="/cv-antonin-russo.pdf" download @click="open = false">CV ↓</a>
    </nav>
  </header>
</template>

<style scoped>
.mast {
  position: sticky; top: 0; z-index: 40;
  display: flex; justify-content: space-between; align-items: center; gap: 24px;
  margin-inline: calc(-1 * clamp(16px, 4.5vw, 64px)); padding: 14px clamp(16px, 4.5vw, 64px);
  background: color-mix(in srgb, var(--paper) 88%, transparent); backdrop-filter: blur(10px);
  border-bottom: 1px solid transparent; transition: border-color .25s, box-shadow .25s;
  font-family: var(--disp); font-stretch: 85%; font-weight: 600; font-size: 14px; letter-spacing: .07em; text-transform: uppercase; color: var(--ink);
}
.mast.scrolled { border-bottom-color: var(--line); box-shadow: 0 10px 24px -22px rgba(0, 0, 0, .5); }

.brand { display: flex; align-items: center; gap: 12px; text-decoration: none; }
.mono { display: grid; place-items: center; width: 38px; height: 38px; background: var(--ink); color: var(--paper); font-weight: 900; font-stretch: 100%; letter-spacing: 0; border-radius: 50%; transition: background-color .2s; }
.brand:hover .mono { opacity: .75; }
.who { font-weight: 700; font-size: 15px; }

nav { display: flex; align-items: center; gap: 6px; }
nav a { position: relative; text-decoration: none; padding: 8px 12px; transition: color .2s; }
nav a:not(.cv)::after {
  content: ""; position: absolute; left: 12px; right: 12px; bottom: 3px; height: 2px; background: var(--accent);
  transform: scaleX(0); transform-origin: left; transition: transform .3s ease;
}
nav a:not(.cv):hover::after, nav a.on::after { transform: scaleX(1); }
nav a.on { color: var(--accent); }
nav .cv { margin-left: 10px; padding: 8px 16px; background: var(--ink); color: var(--paper); border-radius: 999px; transition: background-color .2s; }
nav .cv:hover { opacity: .75; }

.burger { display: none; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); }

@media (max-width: 760px) {
  .burger { display: grid; place-items: center; width: 42px; height: 42px; background: none; border: 1.5px solid var(--ink); border-radius: 50%; cursor: pointer; color: var(--ink); }
  .bars, .bars::before { content: ""; display: block; width: 18px; height: 2px; background: currentColor; transition: transform .25s; }
  .bars { position: relative; transform: translateY(-3px); }
  .bars::before { position: absolute; top: 6px; left: 0; }
  .open .bars { transform: rotate(45deg); }
  .open .bars::before { transform: translateY(-6px) rotate(-90deg); top: 6px; }
  nav {
    position: absolute; top: 100%; left: 0; right: 0; flex-direction: column; align-items: stretch; gap: 0;
    padding: 8px clamp(16px, 4.5vw, 64px) 20px; background: var(--paper); border-bottom: 1px solid var(--line);
    font-size: 22px; display: none;
  }
  .open nav { display: flex; }
  nav a { padding: 14px 0; border-bottom: 1px solid var(--line); }
  nav a:not(.cv)::after { display: none; }
  nav .cv { margin: 16px 0 0; text-align: center; border-bottom: 0; }
  .open { background: var(--paper); }
}
@media (prefers-reduced-motion: reduce) {
  .mast, nav a, nav a::after, .mono, .bars, .bars::before { transition: none; }
}
</style>
