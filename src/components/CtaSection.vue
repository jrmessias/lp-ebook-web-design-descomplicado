<template>
  <section class="py-24 relative overflow-hidden bg-brand-950">
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_center,_#4B31C4_0%,_transparent_65%)] opacity-50 pointer-events-none"/>
    <div class="absolute inset-0 bg-grain opacity-20 pointer-events-none"/>

    <div class="relative container mx-auto px-4 text-center">
      <span class="text-xs font-semibold tracking-widest uppercase text-amber-400 mb-4 block">Comece agora</span>
      <h2 class="font-display text-4xl md:text-5xl font-semibold text-white mb-4 text-balance">
        Pronto para transformar sua carreira em web design?
      </h2>
      <p class="text-brand-300 text-lg max-w-xl mx-auto mb-10 leading-relaxed">
        Invista no seu crescimento profissional e comece a criar sites incríveis e fechar contratos com segurança.
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-10">
        <a :href="paymentLink" class="btn-primary text-base px-12 py-4 animate-pulse-slow">
          Quero meu e-book agora
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
          </svg>
        </a>
      </div>

      <div class="flex flex-wrap items-center justify-center gap-6 text-sm text-brand-400">
        <span class="flex items-center gap-2">
          <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
          </svg>
          Acesso imediato após a compra
        </span>
        <span class="flex items-center gap-2">
          <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
          </svg>
          Garantia de 7 dias
        </span>
        <span class="flex items-center gap-2">
          <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
          </svg>
          Atualizações gratuitas
        </span>
        <span class="flex items-center gap-2">
          <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
          </svg>
          +35 bônus incluídos
        </span>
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
