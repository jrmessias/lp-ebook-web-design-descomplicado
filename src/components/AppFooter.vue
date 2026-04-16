<template>
  <footer class="bg-brand-950 text-white">
    <div class="container mx-auto px-4 py-12">
      <div class="flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="text-center md:text-left">
          <p class="font-display text-lg font-semibold text-white mb-1">imj.dev</p>
          <p class="text-sm text-brand-400">Web Design Descomplicado</p>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-6 text-sm text-brand-400">
          <a :href="paymentLink" class="hover:text-amber-400 transition-colors duration-200">
            Adquirir e-book
          </a>
          <span class="text-brand-700">·</span>
          <span class="flex items-center gap-1.5">
            <svg class="w-4 h-4 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
            </svg>
            Garantia de 7 dias
          </span>
        </div>
      </div>

      <div class="mt-8 pt-6 border-t border-brand-900 flex flex-col md:flex-row items-center justify-between gap-3 text-xs text-brand-500">
        <p>&copy; {{ currentYear }} imj.dev. Todos os direitos reservados.</p>
        <p>Produto digital distribuído via Hotmart.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
defineProps({
  paymentLink: {
    type: String,
    required: true,
  },
});

const currentYear = new Date().getFullYear();
</script>
