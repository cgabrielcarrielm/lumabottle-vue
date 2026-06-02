<template>
  <section class="contact section" id="contacto">
    <div>
      <p class="eyebrow">Contacto</p>
      <h2>Solicita mas informacion.</h2>
      <p>Completa el formulario y te contactaremos pronto.</p>
    </div>
    <form class="contact-form" novalidate @submit.prevent="sendForm">
      <FormField label="Nombre" name="name" v-model="form.name" :error="errors.name" @update:model-value="clearError('name')" />
      <FormField label="Correo" name="email" type="email" v-model="form.email" :error="errors.email" @update:model-value="clearError('email')" />
      <FormField label="Mensaje" name="message" type="textarea" :rows="4" v-model="form.message" :error="errors.message" @update:model-value="clearError('message')" />
      <button class="button" type="submit">Enviar formulario</button>
      <p v-if="sent" class="success">Formulario enviado correctamente.</p>
    </form>
  </section>
</template>

<script setup>
import { reactive, ref } from "vue";
import FormField from "./FormField.vue";

const form = reactive({ name: "", email: "", message: "" });
const errors = reactive({});
const sent = ref(false);

function clearError(field) {
  errors[field] = "";
  sent.value = false;
}

function sendForm() {
  errors.name = form.name.trim().length < 3 ? "Escribe un nombre de al menos 3 caracteres." : "";
  errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? "" : "Escribe un correo valido.";
  errors.message = form.message.trim().length < 10 ? "El mensaje debe tener al menos 10 caracteres." : "";

  if (!errors.name && !errors.email && !errors.message) {
    Object.assign(form, { name: "", email: "", message: "" });
    sent.value = true;
  }
}
</script>
