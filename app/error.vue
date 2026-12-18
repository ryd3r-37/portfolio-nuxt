<script setup>
import { Home, ArrowLeft } from 'lucide-vue-next'

const props = defineProps({
  error: {
    type: Object,
    required: true
  }
})

const isNotFound = computed(() => props.error?.statusCode === 404)

useHead({
  title: isNotFound.value ? '404 | Page Not Found' : 'Error | Juliane Cyruz Diaz'
})

useSeoMeta({
  robots: 'noindex, nofollow',
  description: 'The requested portfolio page could not be found.'
})

function goHome() {
  clearError({ redirect: '/' })
}

function goBack() {
  if (import.meta.client && window.history.length > 1) {
    window.history.back()
  } else {
    clearError({ redirect: '/' })
  }
}
</script>

<template>
  <main class="min-h-screen bg-[#0f0f10] text-[#ddd] relative overflow-hidden flex items-center justify-center px-6 py-16">
    <div class="absolute -top-32 -right-32 w-96 h-96 bg-[#ff3b3b]/10 rounded-full blur-3xl pointer-events-none" aria-hidden="true"></div>
    <div class="absolute -bottom-32 -left-32 w-96 h-96 bg-[#ff3b3b]/5 rounded-full blur-3xl pointer-events-none" aria-hidden="true"></div>

    <section class="relative z-10 w-full max-w-2xl text-center rounded-3xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm px-7 py-12 md:px-12 shadow-2xl">
      <p class="text-xs font-mono uppercase tracking-[0.3em] text-[#ff3b3b] font-bold mb-5">Portfolio // Navigation Error</p>
      <p class="text-[100px] md:text-[140px] leading-none font-black tracking-tighter text-white">
        {{ isNotFound ? '404' : error.statusCode || 'Oops' }}
      </p>
      <h1 class="text-2xl md:text-3xl font-extrabold text-white mt-5">
        {{ isNotFound ? 'Page Not Found' : 'Something Went Wrong' }}
      </h1>
      <p class="text-sm md:text-base text-[#999] leading-relaxed max-w-lg mx-auto mt-4">
        {{ isNotFound
          ? 'The page you are looking for may have been moved, deleted, or the address may be incorrect.'
          : 'An unexpected error occurred while opening this page. Please return to the portfolio homepage.' }}
      </p>

      <div class="flex flex-col sm:flex-row justify-center gap-3 mt-8">
        <button type="button" class="btn btn-error text-white border-0" @click="goHome">
          <Home :size="17" /> Back to Home
        </button>
        <button type="button" class="btn btn-outline border-[#444] text-[#ddd] hover:bg-[#222] hover:border-[#ff3b3b]" @click="goBack">
          <ArrowLeft :size="17" /> Go Back
        </button>
      </div>
    </section>
  </main>
</template>
