<template>
  <section class="py-20 bg-surface-100 dark:bg-surface-900">
    <div class="container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-500 mb-3 block">Resultados reais</span>
        <h2 class="section-heading text-surface-900 dark:text-white">
          O que nossos leitores dizem
        </h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5">
        <div
          v-for="(testimonial, index) in visibleTestimonials"
          :key="testimonial.id"
          class="card flex flex-col gap-4"
          :class="index === 0 ? 'md:col-span-2 lg:col-span-1' : ''"
        >
          <div class="flex gap-1">
            <svg v-for="i in 5" :key="i" class="w-4 h-4 text-amber-400" fill="currentColor" viewBox="0 0 20 20">
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
            </svg>
          </div>
          <p class="text-surface-600 dark:text-surface-300 leading-relaxed flex-1">"{{ testimonial.content }}"</p>
          <div class="flex items-center gap-3 pt-2 border-t border-surface-100 dark:border-surface-900">
            <div class="w-9 h-9 rounded-full bg-brand-100 dark:bg-brand-900 flex items-center justify-center flex-shrink-0">
              <span class="text-sm font-semibold text-brand-600 dark:text-brand-400">{{ testimonial.author.charAt(0) }}</span>
            </div>
            <div>
              <p class="font-semibold text-sm text-surface-900 dark:text-white">{{ testimonial.author }}</p>
              <p class="text-xs text-surface-400">Leitor verificado</p>
            </div>
          </div>
        </div>
      </div>

      <div class="flex justify-center gap-3 mt-10">
        <button
          @click="prev"
          class="w-10 h-10 rounded-full border border-surface-200 dark:border-surface-700 flex items-center justify-center text-surface-500 dark:text-surface-400 hover:border-brand-400 hover:text-brand-600 dark:hover:text-brand-400 transition-all duration-200"
          aria-label="Anterior"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
          </svg>
        </button>
        <button
          @click="next"
          class="w-10 h-10 rounded-full border border-surface-200 dark:border-surface-700 flex items-center justify-center text-surface-500 dark:text-surface-400 hover:border-brand-400 hover:text-brand-600 dark:hover:text-brand-400 transition-all duration-200"
          aria-label="Próximo"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const testimonials = [
  { id: 1, content: 'Este e-book transformou minha abordagem ao web design. Altamente recomendado!', author: 'Maria S.' },
  { id: 2, content: 'Finalmente entendi como precificar meus serviços. Obrigado!', author: 'João P.' },
  { id: 3, content: 'O capítulo sobre portfólio é ouro puro. Consegui mais clientes desde que o implementei.', author: 'Ana R.' },
  { id: 4, content: 'As dicas de criatividade me ajudaram a superar o bloqueio criativo. Incrível!', author: 'Carlos M.' },
  { id: 5, content: 'Os modelos de contrato salvaram minha vida. Muito obrigado!', author: 'Fernanda L.' },
  { id: 6, content: 'Aprendi mais com este e-book do que em meses de pesquisa na internet.', author: 'Ricardo G.' },
  { id: 7, content: 'As técnicas de briefing melhoraram muito minha comunicação com os clientes.', author: 'Patrícia K.' },
  { id: 8, content: 'Excelente recurso para quem quer se destacar no mercado de web design.', author: 'Marcelo T.' },
];

const pageSize = 6;
const currentPage = ref(0);
const totalPages = Math.ceil(testimonials.length / pageSize);

const visibleTestimonials = computed(() => {
  const start = currentPage.value * pageSize;
  return testimonials.slice(start, start + pageSize);
});

const next = () => {
  currentPage.value = (currentPage.value + 1) % totalPages;
};

const prev = () => {
  currentPage.value = (currentPage.value - 1 + totalPages) % totalPages;
};
</script>
