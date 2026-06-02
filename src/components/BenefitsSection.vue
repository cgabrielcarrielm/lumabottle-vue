<template>
  <section class="section" id="beneficios">
    <p class="eyebrow">Beneficios</p>
    <h2>Una botella pensada para tu rutina.</h2>
    <div class="benefits-grid">
      <article v-for="[title, text] in benefits" :key="title" class="benefit-card">
        <h3>{{ title }}</h3>
        <p>{{ text }}</p>
      </article>
    </div>
  </section>
</template>

<script setup>
const benefits = [
  ["Recordatorios utiles", "Recibe avisos sencillos para beber agua durante el dia."],
  ["Temperatura estable", "Conserva tus bebidas frias o calientes durante mas tiempo."],
  ["Diseno reutilizable", "Reduce botellas desechables con una opcion durable y practica."]
];
</script>
