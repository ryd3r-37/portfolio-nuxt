<script setup>
import { Code2, Database, Smartphone } from 'lucide-vue-next'

const strengths = [
  {
    title: 'Database Optimization',
    description: 'Relational schema design, SQL query tuning, and entity relationship modeling.',
    icon: Database
  },
  {
    title: 'Full-Stack Development',
    description: 'Building responsive web interfaces backed by structured database services.',
    icon: Code2
  },
  {
    title: 'Mobile Solutions',
    description: 'Developing practical mobile features and local database synchronization.',
    icon: Smartphone
  }
]
</script>

<template>
  <ContentCard class="space-y-6 p-8">
    <div class="space-y-4">
      <span class="badge badge-outline border-[#ff3b3b]/30 bg-[#ff3b3b]/10 px-3 py-3 font-mono text-[10px] uppercase tracking-wider text-[#ff7777]">
        Overview
      </span>
      <h2 class="text-2xl font-bold leading-snug text-white md:text-3xl">
        Building backend precision with modern user interfaces.
      </h2>
      <p class="text-sm leading-relaxed text-[#bbbbbb] md:text-base">
        As a 3rd-year Information Technology student, I focus heavily on relational database architecture, SQL optimization, and end-to-end software development.
      </p>
      <p class="text-sm leading-relaxed text-[#bbbbbb] md:text-base">
        I enjoy tackling complex schema designs and engineering responsive applications ensuring backend data is structured cleanly while frontend experiences remain fast and fluid.
      </p>
    </div>

    <div class="grid grid-cols-1 gap-4 border-t border-[#2a2a2a] pt-6 md:grid-cols-3">
      <div v-for="strength in strengths" :key="strength.title" class="space-y-2">
        <component :is="strength.icon" :size="19" class="text-[#ff3b3b]" aria-hidden="true" />
        <h3 class="text-xs font-mono font-bold uppercase text-[#ff7777]">{{ strength.title }}</h3>
        <p class="text-xs leading-relaxed text-[#888888]">{{ strength.description }}</p>
      </div>
    </div>
  </ContentCard>
</template>
