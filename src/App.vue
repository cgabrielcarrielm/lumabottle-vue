<template>
  <SiteHeader />
  <main>
    <HeroSection />
    <BenefitsSection />
    <ContactForm />
  </main>
  <SiteFooter />
</template>

<script setup>
import SiteHeader from "./components/SiteHeader.vue";
import HeroSection from "./components/HeroSection.vue";
import BenefitsSection from "./components/BenefitsSection.vue";
import ContactForm from "./components/ContactForm.vue";
import SiteFooter from "./components/SiteFooter.vue";
</script>
