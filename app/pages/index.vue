<script setup>



useHead({
  title: 'Home | Juliane Cyruz Diaz'
})

useSeoMeta({
  description: 'Juliane Cyruz Diaz is an Information Technology student and developer focused on database management, web applications, and modern user interface design.',
  ogTitle: 'Juliane Cyruz Diaz | IT Student Portfolio',
  ogDescription: 'Juliane Cyruz Diaz is an Information Technology student and developer focused on database management, web applications, and modern user interface design.',
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <div class="bg-[#0f0f10] text-[#ddd] flex min-h-screen flex-col md:flex-row font-inter transition-colors duration-300 relative overflow-hidden">
    <PortfolioBackground />

    <PortfolioSidebar />

    <main class="flex-1 p-5 md:p-10 flex flex-col justify-center items-center z-10">
      <div class="w-full max-w-[1000px]">
        
        <ContentCard class="rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm p-8 md:p-12 shadow-2xl flex flex-col md:flex-row items-center gap-8 md:gap-12">
          
          <div class="w-44 h-44 md:w-52 md:h-52 rounded-2xl p-1 bg-gradient-to-tr from-[#ff3b3b] to-[#2a2a2a] shrink-0 overflow-hidden shadow-lg">
            <img src="/images/personal/Jisi.jpg" alt="Juliane Cyruz Diaz" class="w-full h-full object-cover rounded-[14px]" />
          </div>

          <div class="space-y-4 text-center md:text-left">
            <h1 class="text-4xl md:text-5xl font-extrabold text-white tracking-tight leading-tight">
              Hi, I'm <span class="text-[#ff3b3b]">Juliane Cyruz Diaz</span>
            </h1>
            <p class="text-sm md:text-base text-[#bbb] leading-relaxed max-w-xl">
              Information Technology student and developer specializing in database management, web applications, and modern UI design.
            </p>
          </div>

        </ContentCard>

      </div>
          <PortfolioFooter />
    </main>

  </div>
</template>