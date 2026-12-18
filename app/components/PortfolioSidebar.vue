<script setup>
import { ref } from 'vue'
import { Github, Linkedin, Menu, X } from 'lucide-vue-next'

const route = useRoute()
const navOpen = ref(false)

const navigation = [
  { label: 'Home', to: '/' },
  { label: 'About', to: '/about' },
  { label: 'Tech Stack', to: '/techstack' },
  { label: 'Certifications', to: '/certification' }
]
</script>

<template>
  <aside class="sticky top-0 h-auto md:h-screen w-full md:w-[240px] bg-[#141416] border-b md:border-b-0 md:border-r border-[#2a2a2a] p-5 flex flex-row md:flex-col justify-between items-center z-50">
    <div class="w-full flex md:flex-col items-center justify-between md:justify-start gap-4">
      <div class="w-full flex items-center justify-between">
        <NuxtLink to="/" class="block transition hover:scale-105 active:scale-95 shrink-0" aria-label="Go to home page">
          <div class="w-16 h-16 bg-[#2a2a2a] rounded-[14px] flex items-center justify-center border border-[#333] overflow-hidden">
            <img src="/images/background/logo.png" alt="Portfolio logo" class="w-full h-full object-cover" />
          </div>
        </NuxtLink>
      </div>

      <div class="flex items-center gap-3 md:hidden">
        <button
          type="button"
          class="btn btn-ghost btn-square text-[#bbb]"
          @click="navOpen = !navOpen"
          :aria-expanded="navOpen"
          aria-controls="portfolio-navigation"
          aria-label="Toggle navigation menu"
        >
          <X v-if="navOpen" :size="22" />
          <Menu v-else :size="22" />
        </button>
      </div>
    </div>

    <div
      id="portfolio-navigation"
      :class="navOpen ? 'flex' : 'hidden'"
      class="md:flex flex-col items-center gap-4 w-full my-auto py-6 absolute md:static top-full left-0 bg-[#141416] md:bg-transparent p-5 md:p-0 border-b border-[#2a2a2a] md:border-none z-40"
    >
      <div class="text-xs font-mono uppercase tracking-widest text-[#ff3b3b] font-bold mb-1">Navigation</div>
      <nav class="flex flex-col items-center gap-3 w-full" aria-label="Main navigation">
        <NuxtLink
          v-for="item in navigation"
          :key="item.to"
          :to="item.to"
          class="text-sm font-medium transition hover:scale-105 hover:text-[#ff3b3b]"
          :class="route.path === item.to ? 'text-[#ff3b3b] font-semibold' : 'text-[#bbb]'"
          :aria-current="route.path === item.to ? 'page' : undefined"
          @click="navOpen = false"
        >
          {{ item.label }}
        </NuxtLink>
      </nav>
    </div>

    <div class="hidden md:flex flex-col items-center gap-3 w-full pt-4 border-t border-[#2a2a2a]">
      <div class="text-[10px] font-mono text-[#888] uppercase tracking-wider">Connect</div>
      <div class="flex items-center justify-center gap-3">
        <a
          href="https://github.com/ryd3r-37"
          target="_blank"
          rel="noopener noreferrer"
          class="w-9 h-9 rounded-lg bg-[#1a1a1c] border border-[#2a2a2a] flex items-center justify-center text-[#bbb] hover:text-white hover:border-[#ff3b3b]/50 hover:bg-[#ff3b3b]/10 transition"
          title="GitHub Profile"
          aria-label="GitHub profile (opens in a new tab)"
        >
          <Github :size="17" />
        </a>
        <a
          href="https://linkedin.com"
          target="_blank"
          rel="noopener noreferrer"
          class="w-9 h-9 rounded-lg bg-[#1a1a1c] border border-[#2a2a2a] flex items-center justify-center text-[#bbb] hover:text-white hover:border-[#ff3b3b]/50 hover:bg-[#ff3b3b]/10 transition"
          title="LinkedIn Profile"
          aria-label="LinkedIn profile (opens in a new tab)"
        >
          <Linkedin :size="17" />
        </a>
      </div>
    </div>
  </aside>
</template>
