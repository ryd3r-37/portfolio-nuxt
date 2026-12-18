<script setup>
import { Target } from 'lucide-vue-next'

const objectives = ['Schema Optimization', 'Full-Stack Delivery', 'Mobile Solutions']
</script>

<template>
  <ContentCard class="flex flex-col items-start justify-between gap-6 p-8 md:flex-row md:items-center">
    <div>
      <span class="badge badge-outline border-[#ff3b3b]/30 bg-[#ff3b3b]/10 px-3 py-3 font-mono text-[10px] uppercase tracking-wider text-[#ff7777]">
        <Target :size="13" class="mr-1" aria-hidden="true" /> Goals
      </span>
      <h2 class="mt-3 text-xl font-bold text-white">Current Technical Objectives</h2>
      <p class="mt-1 text-xs text-[#bbbbbb]">
        Expanding expertise across database performance tuning and full-stack application deployment.
      </p>
    </div>
    <ol class="grid w-full grid-cols-1 gap-3 sm:grid-cols-3 md:w-auto">
      <li
        v-for="(objective, index) in objectives"
        :key="objective"
        class="rounded-xl border border-[#2a2a2a] bg-[#1a1a1c] p-4 text-center"
      >
        <span class="text-xs font-mono font-bold text-[#ff3b3b]">0{{ index + 1 }}</span>
        <p class="mt-1 text-xs text-[#dddddd]">{{ objective }}</p>
      </li>
    </ol>
  </ContentCard>
</template>
