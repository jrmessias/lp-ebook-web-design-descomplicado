<template>
  <section class="py-20 bg-surface-100 dark:bg-surface-900">
    <div class="container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-500 mb-3 block">Conteúdo do e-book</span>
        <h2 class="section-heading text-surface-900 dark:text-white">
          O que você vai aprender?
        </h2>
      </div>

      <div class="grid md:grid-cols-3 gap-6">
        <div
          v-for="(topic, index) in topics"
          :key="index"
          class="card card-hover group cursor-default"
        >
          <div class="w-12 h-12 rounded-xl bg-brand-50 dark:bg-brand-900/40 flex items-center justify-center mb-5 group-hover:bg-amber-100 dark:group-hover:bg-amber-900/30 transition-colors duration-200">
            <component :is="'svg'" class="w-6 h-6 text-brand-600 dark:text-brand-400 group-hover:text-amber-600 dark:group-hover:text-amber-400 transition-colors duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24" v-html="topic.svgPath"/>
          </div>
          <h3 class="font-semibold text-lg mb-2 text-surface-900 dark:text-white">{{ topic.title }}</h3>
          <p class="text-surface-500 dark:text-surface-400 leading-relaxed">{{ topic.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const topics = [
  {
    title: 'Portfólio',
    description: 'Como montar um portfólio para área de design e programação que atrai clientes e demonstra seu talento.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
  },
  {
    title: 'Briefing',
    description: 'As perguntas certas para alinhar expectativas com clientes e evitar retrabalho desnecessário.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"/>',
  },
  {
    title: 'Criatividade',
    description: 'Técnicas práticas para desbloquear ideias geniais e superar o bloqueio criativo.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"/>',
  },
  {
    title: 'Precificação',
    description: 'Defina seus preços de forma justa e lucrativa. Pare de cobrar barato e valorize seu trabalho.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>',
  },
  {
    title: 'Contratos',
    description: 'Evite problemas legais com um contrato bem estruturado. Modelos prontos para usar.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>',
  },
  {
    title: 'Tecnologias Web',
    description: 'Conheça as principais ferramentas e tecnologias para desenvolvimento web que vão facilitar sua vida.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>',
  },
];
</script>
