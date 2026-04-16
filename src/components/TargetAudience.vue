<template>
  <section class="py-20 bg-white dark:bg-surface-800">
    <div class="container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-500 mb-3 block">Para quem é</span>
        <h2 class="section-heading text-surface-900 dark:text-white">
          Este e-book foi feito para você?
        </h2>
        <p class="mt-4 text-surface-500 dark:text-surface-400 max-w-xl mx-auto">
          Se você se identifica com algum dos perfis abaixo, a resposta é sim.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5 max-w-5xl mx-auto">
        <div
          v-for="(profile, index) in profiles"
          :key="index"
          class="flex items-start gap-4 p-5 rounded-2xl border border-surface-500 dark:border-surface-700 bg-surface-50 dark:bg-surface-900 hover:border-brand-300 dark:hover:border-brand-700 hover:shadow-sm transition-all duration-200"
        >
          <div class="flex-shrink-0 w-10 h-10 rounded-xl bg-brand-50 dark:bg-brand-900/50 flex items-center justify-center">
            <svg class="w-5 h-5 text-brand-600 dark:text-brand-400" fill="none" stroke="currentColor" viewBox="0 0 24 24" v-html="profile.svgPath"/>
          </div>
          <div>
            <h3 class="font-semibold text-surface-900 dark:text-white mb-1">{{ profile.title }}</h3>
            <p class="text-sm text-surface-500 dark:text-surface-400 leading-relaxed">{{ profile.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const profiles = [
  {
    title: 'Freelancer de Web Design',
    description: 'Quer profissionalizar seus serviços, fechar mais contratos e cobrar o que seu trabalho vale.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>',
  },
  {
    title: 'Agência de Marketing Digital',
    description: 'Busca processos mais eficientes para entregar projetos de qualidade com briefings e contratos sólidos.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"/>',
  },
  {
    title: 'Empreendedor',
    description: 'Quer criar o próprio site sem depender de terceiros e entender como comunicar sua marca online.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 10V3L4 14h7v7l9-11h-7z"/>',
  },
  {
    title: 'Profissional em Transição',
    description: 'Está migrando de área e quer uma base sólida em web design para entrar no mercado com confiança.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/>',
  },
  {
    title: 'Estudante de Design',
    description: 'Busca conhecimento prático que vai além da teoria e quer se preparar para o mercado de trabalho.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/>',
  },
  {
    title: 'Dono de Negócio Online',
    description: 'Quer entender web design para orientar melhor sua equipe, reduzir custos e ter mais autonomia.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
  },
];
</script>
