<template>
  <section class="py-20 bg-white dark:bg-surface-800">
    <div class="container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-500 mb-3 block">Dúvidas</span>
        <h2 class="section-heading text-surface-900 dark:text-white">
          Perguntas Frequentes
        </h2>
      </div>

      <div class="max-w-2xl mx-auto space-y-3">
        <div
          v-for="(item, index) in faq"
          :key="index"
          class="rounded-2xl border overflow-hidden transition-colors duration-200"
          :class="item.isOpen
            ? 'border-brand-300 dark:border-brand-700'
            : 'border-surface-900 dark:border-surface-700'"
        >
          <button
            @click="toggle(index)"
            class="flex justify-between items-center w-full px-6 py-5 text-left transition-colors duration-200"
            :class="item.isOpen
              ? 'bg-brand-50 dark:bg-brand-950/60'
              : 'bg-surface-50 dark:bg-surface-800 hover:bg-surface-100 dark:hover:bg-surface-700'"
          >
            <span class="font-semibold text-surface-900 dark:text-white pr-4">{{ item.question }}</span>
            <span
              class="flex-shrink-0 w-6 h-6 rounded-full flex items-center justify-center transition-all duration-300"
              :class="item.isOpen
                ? 'bg-brand-600 text-white rotate-180'
                : 'bg-surface-200 dark:bg-surface-700 text-surface-500 dark:text-surface-400 dark:bg-surface-900'"
            >
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"/>
              </svg>
            </span>
          </button>

          <transition name="fade">
            <div
              v-if="item.isOpen"
              class="px-6 pb-6 pt-1 bg-white dark:bg-surface-900 text-surface-600 dark:text-surface-300 leading-relaxed"
              v-html="item.answer"
            />
          </transition>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const faq = ref([
  {
    question: 'O material é para iniciantes?',
    answer: 'Sim, o conteúdo é explicado de forma clara e didática, ideal para iniciantes e profissionais que buscam se aprimorar!',
    isOpen: false,
  },
  {
    question: 'Eu preciso saber programar?',
    answer: 'Não! O foco do e-book é em web design estratégico, não em programação. Porém temos um capítulo dedicado a tecnologias para desenvolvimento de site.',
    isOpen: false,
  },
  {
    question: 'Posso compartilhar o e-book com outras pessoas?',
    answer: 'O e-book é para uso pessoal. Por favor, incentive seus amigos a comprarem sua própria cópia.',
    isOpen: false,
  },
  {
    question: 'Recebo somente um e-book?',
    answer: 'Você terá acesso ao e-book <strong>Web Design Descomplicado</strong> e seus adicionais:<br><br>- <b>Modelos de mensagens</b> — mais de 35 modelos de comunicação com clientes;<br>- <b>Recursos para sites</b> — mais de 40 ferramentas e sites com recursos para criação de sites;<br>- <b>Modelos de documentos</b> — proposta comercial, contratos, planilha de precificação, planejamento, briefing e técnicas de criatividade;<br>- <b>Checklist para criação de sites profissionais</b>.',
    isOpen: false,
  },
  {
    question: 'Haverá atualizações?',
    answer: 'Tecnologia é inovação. Nesta área estamos sempre buscando melhorar, assim este e-book terá atualizações e você que adquirir terá acesso a todas.',
    isOpen: false,
  },
]);

const toggle = (index) => {
  faq.value[index].isOpen = !faq.value[index].isOpen;
};
</script>
