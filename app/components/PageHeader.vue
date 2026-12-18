<script setup>
defineProps({
  eyebrow: { type: String, required: true },
  title: { type: String, required: true }
})
</script>

<template>
  <header class="flex flex-col justify-between gap-4 border-b border-[#2a2a2a] pb-6 sm:flex-row sm:items-center">
    <div>
      <p class="mb-1 text-xs font-mono font-bold uppercase tracking-widest text-[#ff3b3b]">
        {{ eyebrow }}
      </p>
      <h1 class="text-3xl font-extrabold tracking-tight text-white md:text-4xl">
        {{ title }}
      </h1>
    </div>
    <div v-if="$slots.meta" class="w-fit">
      <slot name="meta" />
    </div>
  </header>
</template>
