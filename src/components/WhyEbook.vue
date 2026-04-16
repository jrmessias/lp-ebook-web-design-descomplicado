<template>
  <section class="py-20 bg-white dark:bg-surface-800">
    <div class="container mx-auto px-4">
      <div class="text-center mb-14">
        <span class="text-xs font-semibold tracking-widest uppercase text-amber-500 mb-3 block">Por que este e-book</span>
        <h2 class="section-heading text-surface-900 dark:text-white">
          Um divisor de águas na sua carreira
        </h2>
      </div>

      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div class="flex justify-center">
          <div class="relative">
            <div class="absolute -inset-4 bg-gradient-to-br from-brand-400/30 to-brand-800/30 rounded-3xl blur-xl"/>
            <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-0 dark:border-0 p-3">
              <img
                src="/assets/img/ebooks.png"
                alt="Capa do eBook Web Design Descomplicado"
                class="w-full max-w-sm object-cover"
              />
            </div>
            <div class="absolute -bottom-4 -right-4 bg-amber-400 text-surface-950 text-xs font-bold px-4 py-2 rounded-xl shadow-lg rotate-2">
              + Bônus exclusivos!
            </div>
          </div>
        </div>

        <div>
          <p class="text-lg mb-8 text-surface-600 dark:text-surface-300 font-medium leading-relaxed">
            Se você quer criar sites incríveis e fechar contratos sem complicação, este e-book foi feito especialmente para você.
          </p>
          <ul class="space-y-4">
            <li
              v-for="(advantage, index) in advantages"
              :key="index"
              class="flex items-start gap-3 group"
            >
              <span class="flex-shrink-0 mt-0.5 w-5 h-5 rounded-full bg-amber-100 dark:bg-amber-900/40 flex items-center justify-center">
                <svg class="w-3 h-3 text-amber-600 dark:text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"/>
                </svg>
              </span>
              <p class="text-surface-700 dark:text-surface-300 leading-snug">{{ advantage }}</p>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  advantages: {
    type: Array,
    required: true,
  },
});
</script>
