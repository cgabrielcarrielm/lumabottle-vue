<template>
  <header class="site-header">
    <a class="brand" href="#inicio">LumaBottle Vue</a>
    <nav class="nav-list" aria-label="Navegacion principal">
      <a v-for="link in links" :key="link.href" :href="link.href">{{ link.text }}</a>
    </nav>
  </header>
</template>

<script setup>
const links = [
  { text: "Inicio", href: "#inicio" },
  { text: "Beneficios", href: "#beneficios" },
  { text: "Contacto", href: "#contacto" }
];
</script>
