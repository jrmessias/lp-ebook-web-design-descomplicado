<template>
  <section class="py-20 relative overflow-hidden bg-brand-950">
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top_right,_#4B31C4_0%,_transparent_55%)] opacity-50 pointer-events-none"/>
    <div class="absolute inset-0 bg-grain opacity-20 pointer-events-none"/>

    <div class="relative container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-400 mb-3 block">O que você leva</span>
        <h2 class="section-heading text-white">
          Bônus Exclusivos Incluídos
        </h2>
        <p class="mt-4 text-brand-300 max-w-xl mx-auto">
          Além do e-book principal, você recebe materiais prontos para usar no seu trabalho.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-5">
        <div
          v-for="(bonus, index) in bonuses"
          :key="index"
          class="group relative p-6 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 hover:border-amber-400/40 transition-all duration-300"
        >
          <div class="absolute top-4 right-4 text-xs font-bold text-amber-400/60 group-hover:text-amber-400 transition-colors">
            #{{ String(index + 1).padStart(2, '0') }}
          </div>
          <div class="w-12 h-12 rounded-xl bg-brand-800/60 flex items-center justify-center mb-5 group-hover:bg-amber-900/40 transition-colors duration-300">
            <svg class="w-6 h-6 text-brand-300 group-hover:text-amber-400 transition-colors duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" v-html="bonus.svgPath"/>
          </div>
          <h3 class="font-semibold text-white mb-2">{{ bonus.title }}</h3>
          <p class="text-sm text-brand-300 leading-relaxed">{{ bonus.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const bonuses = [
  {
    title: 'Modelos de Mensagens',
    description: 'Mais de 35 modelos prontos de comunicação com clientes para todas as etapas do projeto.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"/>',
  },
  {
    title: 'Recursos para Sites',
    description: 'Mais de 40 ferramentas e sites com recursos premium para criação de sites com diferenciais.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"/>',
  },
  {
    title: 'Modelos de Documentos',
    description: 'Proposta comercial, contratos, planilha de precificação, planejamento, briefing e técnicas de criatividade.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/>',
  },
  {
    title: 'Checklist Profissional',
    description: 'Checklist completo para criação de sites profissionais — nunca mais esqueça nenhum detalhe.',
    svgPath: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/>',
  },
];
</script>
