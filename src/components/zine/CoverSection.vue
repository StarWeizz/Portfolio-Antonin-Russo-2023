<script setup>
</script>

<template>
  <section class="cover" aria-label="Présentation">
    <div>
      <p class="role">Développeur full-stack</p>
      <h1 class="name">Antonin Russo</h1>
      <p class="lede">
        Je fabrique des sites, des plugins Minecraft et des outils en ligne de commande depuis <mark>l'âge de dix ans</mark>.
        Aujourd'hui développeur full-stack, fondateur d'Arkéa et étudiant en IA &amp; Data à Ynov.
        <span class="hand lede-note">← oui, dix. c'était en 2017</span>
      </p>
    </div>
  </section>
</template>

<style scoped>
.cover {
  
  padding-block: clamp(56px, 10vw, 140px) 24px;
}
.role { margin: 0 0 14px; font-family: var(--disp); font-stretch: 85%; font-weight: 600; font-size: 15px; letter-spacing: .08em; text-transform: uppercase; color: var(--accent); }
.name {
  margin: 0; font-family: var(--disp); color: var(--ink);
  font-size: clamp(56px, 8.6vw, 124px); font-weight: 800; font-stretch: 88%;
  line-height: .92; letter-spacing: -.02em; text-wrap: balance;
}
.lede { font-size: clamp(20px, 2.1vw, 25px); line-height: 1.38; max-width: 36ch; margin: 30px 0 0; text-wrap: pretty; }
.lede mark { background: linear-gradient(transparent 55%, var(--accent-soft) 55% 92%, transparent 92%); color: inherit; padding-inline: 2px; }
.lede-note { display: block; margin-top: 6px; transform: rotate(-2deg); transform-origin: left; }

</style>
