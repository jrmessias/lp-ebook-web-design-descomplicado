<template>
  <div :class="{ 'dark': isDarkMode }" class="font-body min-h-screen bg-surface-50 dark:bg-surface-950 transition-colors duration-300">
    <div class="fixed top-4 right-4 z-50">
      <button
        @click="toggleTheme"
        class="p-2.5 rounded-full bg-white/80 dark:bg-surface-800/80 backdrop-blur border border-surface-200 dark:border-surface-800 shadow-sm hover:shadow-md transition-all duration-200 text-surface-700 dark:text-surface-200"
        :aria-label="isDarkMode ? 'Ativar modo claro' : 'Ativar modo escuro'"
      >
        <svg v-if="isDarkMode" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="5"/>
          <line x1="12" y1="1" x2="12" y2="3"/>
          <line x1="12" y1="21" x2="12" y2="23"/>
          <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/>
          <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
          <line x1="1" y1="12" x2="3" y2="12"/>
          <line x1="21" y1="12" x2="23" y2="12"/>
          <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/>
          <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/>
        </svg>
      </button>
    </div>

    <HeroSection :payment-link="paymentLink" />
    <WhyEbook :advantages="advantages" />
    <LearningTopics />
    <TargetAudience />
    <BonusSection />
    <GuaranteeSection />
<!--    <TestimonialsSection />-->
    <CtaSection :payment-link="paymentLink" />
    <FaqSection />
    <AppFooter :payment-link="paymentLink" />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import HeroSection from './components/HeroSection.vue';
import WhyEbook from './components/WhyEbook.vue';
import LearningTopics from './components/LearningTopics.vue';
import TargetAudience from './components/TargetAudience.vue';
import BonusSection from './components/BonusSection.vue';
import GuaranteeSection from './components/GuaranteeSection.vue';
import TestimonialsSection from './components/TestimonialsSection.vue';
import CtaSection from './components/CtaSection.vue';
import FaqSection from './components/FaqSection.vue';
import AppFooter from './components/AppFooter.vue';

const isDarkMode = ref(false);
const isDarkModeLocalStorageItem = 'color-theme';
const paymentLink = ref('https://pay.cakto.com.br/32r7hay_1564791');

const getTheme = () => {
  const stored = localStorage.getItem(isDarkModeLocalStorageItem);
  if (stored === 'dark' || (!stored && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
    document.documentElement.classList.add('dark');
    isDarkMode.value = true;
  } else {
    document.documentElement.classList.remove('dark');
    isDarkMode.value = false;
  }
};
getTheme();

const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value;
  if (isDarkMode.value) {
    document.documentElement.classList.add('dark');
    localStorage.setItem(isDarkModeLocalStorageItem, 'dark');
  } else {
    document.documentElement.classList.remove('dark');
    localStorage.setItem(isDarkModeLocalStorageItem, 'light');
  }
};

const advantages = ref([
  'Aprenda a criar sites incríveis que convertem visitantes em clientes.',
  'Descubra como precificar seus serviços de web design de forma estratégica.',
  'Domine as técnicas de briefing para entender perfeitamente as necessidades dos seus clientes.',
  'Construa um portfólio profissional que atrai clientes e demonstra seu talento.',
  'Receba modelos de contratos prontos para usar, garantindo a segurança dos seus negócios.',
  'Aprenda dicas de criatividade para superar o bloqueio criativo e gerar ideias inovadoras.',
  'Descubra como se destacar no mercado de web design e conquistar mais clientes.',
  'Entenda sobre tipos de hospedagens de site para revender e recomendar ao seu cliente.',
  'Conheça as principais tecnologias para desenvolvimento web.',
]);
</script>
