<script setup>
import { ArrowUpRight, Github, Linkedin } from 'lucide-vue-next'
</script>

<template>
  <ContentCard class="flex flex-col items-center gap-8 p-8 shadow-persona md:flex-row md:gap-12 md:p-12">
    <div class="h-44 w-44 shrink-0 overflow-hidden rounded-2xl bg-gradient-to-tr from-[#ff3b3b] to-[#2a2a2a] p-1 shadow-lg md:h-52 md:w-52">
      <img
        src="/images/personal/Jisi.jpg"
        alt="Portrait of Juliane Cyruz Diaz"
        class="h-full w-full rounded-[14px] object-cover"
        width="208"
        height="208"
        fetchpriority="high"
      />
    </div>

    <div class="space-y-5 text-center md:text-left">
      <div class="badge badge-outline border-[#ff3b3b]/40 bg-[#ff3b3b]/10 px-3 py-3 font-mono text-[10px] uppercase tracking-wider text-[#ff7777]">
        Information Technology · Developer Portfolio
      </div>
      <h1 class="text-4xl font-extrabold leading-tight tracking-tight text-white md:text-5xl">
        Hi, I'm <span class="text-[#ff3b3b]">Juliane Cyruz Diaz</span>
      </h1>
      <p class="mx-auto max-w-xl text-sm leading-relaxed text-[#bbbbbb] md:mx-0 md:text-base">
        Information Technology student and developer specializing in database management, web applications, and modern UI design.
      </p>
      <div class="flex flex-wrap justify-center gap-3 md:justify-start">
        <a
          class="btn btn-error border-0 text-white shadow-lg shadow-[#ff3b3b]/10"
          href="https://github.com/ryd3r-37"
          target="_blank"
          rel="noopener noreferrer"
        >
          <Github :size="17" aria-hidden="true" /> GitHub <ArrowUpRight :size="15" aria-hidden="true" />
        </a>
        <a
          class="btn btn-outline border-[#444444] text-[#dddddd] hover:border-[#ff3b3b] hover:bg-[#ff3b3b]/10 hover:text-white"
          href="https://linkedin.com"
          target="_blank"
          rel="noopener noreferrer"
        >
          <Linkedin :size="17" aria-hidden="true" /> LinkedIn <ArrowUpRight :size="15" aria-hidden="true" />
        </a>
      </div>
    </div>
  </ContentCard>
</template>
