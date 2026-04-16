<template>
  <section class="relative overflow-hidden bg-brand-950 text-white">
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top_left,_#4B31C4_0%,_transparent_60%)] opacity-60 pointer-events-none"/>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_bottom_right,_#2D0EC0_0%,_transparent_55%)] opacity-40 pointer-events-none"/>
    <div class="absolute inset-0 bg-grain opacity-30 pointer-events-none"/>

    <div class="relative container mx-auto px-4 py-24 md:py-32 flex flex-col items-center text-center">
      <div class="inline-flex items-center gap-2 bg-white/10 border border-white/20 backdrop-blur-sm rounded-full px-4 py-1.5 mb-8 text-sm font-medium text-amber-300 tracking-wide">
        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
          <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
        </svg>
        O Guia Definitivo de Web Design
      </div>

      <h1 class="font-display text-4xl md:text-6xl lg:text-7xl font-semibold leading-tight text-balance mb-6 max-w-4xl">
        Descomplique o Web Design e Transforme Ideias em
        <em class="not-italic text-amber-400"> Projetos Lucrativos</em>
      </h1>

      <p class="text-lg md:text-xl text-brand-200 max-w-2xl mb-10 leading-relaxed">
        O guia prático para criar sites incríveis, fechar contratos com segurança e construir uma carreira sólida em web design.
      </p>

      <div class="flex flex-col sm:flex-row items-center gap-4">
        <a :href="paymentLink" class="btn-primary text-base px-10 py-4">
          Quero meu e-book agora
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
          </svg>
        </a>
        <span class="text-sm text-brand-300 flex items-center gap-1.5">
          <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
          </svg>
          Garantia de 7 dias ou seu dinheiro de volta
        </span>
      </div>

      <div class="mt-16 flex flex-wrap items-center justify-center gap-8 text-sm text-brand-300">
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 20 20">
            <path d="M9 4.804A7.968 7.968 0 005.5 4c-1.255 0-2.443.29-3.5.804v10A7.969 7.969 0 015.5 14c1.669 0 3.218.51 4.5 1.385A7.962 7.962 0 0114.5 14c1.255 0 2.443.29 3.5.804v-10A7.968 7.968 0 0014.5 4c-1.255 0-2.443.29-3.5.804V12a1 1 0 11-2 0V4.804z"/>
          </svg>
          Conteúdo completo e prático
        </div>
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 20 20">
            <path fill-rule="evenodd" d="M6 2a2 2 0 00-2 2v12a2 2 0 002 2h8a2 2 0 002-2V7.414A2 2 0 0015.414 6L12 2.586A2 2 0 0010.586 2H6zm5 6a1 1 0 10-2 0v3.586l-1.293-1.293a1 1 0 10-1.414 1.414l3 3a1 1 0 001.414 0l3-3a1 1 0 00-1.414-1.414L11 11.586V8z" clip-rule="evenodd"/>
          </svg>
          +35 modelos prontos para uso
        </div>
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 20 20">
            <path fill-rule="evenodd" d="M11.3 1.046A1 1 0 0112 2v5h4a1 1 0 01.82 1.573l-7 10A1 1 0 018 18v-5H4a1 1 0 01-.82-1.573l7-10a1 1 0 011.12-.38z" clip-rule="evenodd"/>
          </svg>
          Atualizações incluídas
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  paymentLink: {
    type: String,
    required: true,
  },
});
</script>
