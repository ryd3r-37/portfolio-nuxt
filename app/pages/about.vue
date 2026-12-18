<script setup>



useHead({
  title: 'About Me | Juliane Cyruz Diaz'
})

useSeoMeta({
  description: 'Learn about Juliane Cyruz Diaz, a third-year Information Technology student interested in relational database architecture, SQL, and full-stack development.',
  ogTitle: 'About Juliane Cyruz Diaz',
  ogDescription: 'Learn about Juliane Cyruz Diaz, a third-year Information Technology student interested in relational database architecture, SQL, and full-stack development.',
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <div class="bg-[#0f0f10] text-[#ddd] flex min-h-screen flex-col md:flex-row font-inter transition-colors duration-300 relative overflow-hidden">
    <PortfolioBackground />

    <PortfolioSidebar />

    <main class="flex-1 p-6 md:p-12 overflow-y-auto">
      <div class="max-w-[1200px] mx-auto space-y-8">
        
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-[#2a2a2a] pb-6">
          <div>
            <div class="text-xs font-mono uppercase tracking-widest text-[#ff3b3b] font-bold mb-1">Portfolio // Profile</div>
            <h1 class="text-3xl md:text-4xl font-extrabold text-white tracking-tight">About Me</h1>
          </div>
          <div class="text-xs font-mono text-[#888] bg-[#141416] px-3 py-1.5 rounded-lg border border-[#2a2a2a] w-fit">
            BSIT / SDCA
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          
          <ContentCard class="lg:col-span-2 rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm p-8 shadow-xl flex flex-col justify-between space-y-6">
            <div class="space-y-4">
              <span class="text-xs font-mono uppercase tracking-wider text-[#ff3b3b] bg-[#ff3b3b]/10 px-3 py-1 rounded-full border border-[#ff3b3b]/20">Overview</span>
              <h2 class="text-2xl md:text-3xl font-bold text-white leading-snug">
                Building backend precision with modern user interfaces.
              </h2>
              <p class="text-sm md:text-base text-[#bbb] leading-relaxed">
                As a 3rd-year Information Technology student, I focus heavily on relational database architecture, SQL optimization, and end-to-end software development.
              </p>
              <p class="text-sm md:text-base text-[#bbb] leading-relaxed">
                I enjoy tackling complex schema designs and engineering responsive applications ensuring backend data is structured cleanly while frontend experiences remain fast and fluid.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 pt-6 border-t border-[#2a2a2a]">
              <div>
                <h3 class="text-xs font-mono font-bold uppercase text-[#ff3b3b] mb-1">Database Optimization</h3>
                <p class="text-xs text-[#888] leading-relaxed">Relational schema design, SQL query tuning, and entity relationship modeling.</p>
              </div>
              <div>
                <h3 class="text-xs font-mono font-bold uppercase text-[#ff3b3b] mb-1">Full-Stack Development</h3>
                <p class="text-xs text-[#888] leading-relaxed">Building responsive web interfaces backed by structured database services.</p>
              </div>
              <div>
                <h3 class="text-xs font-mono font-bold uppercase text-[#ff3b3b] mb-1">Mobile Solutions</h3>
                <p class="text-xs text-[#888] leading-relaxed">Developing practical mobile features and local database synchronization.</p>
              </div>
            </div>
          </ContentCard>

          <div class="rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm p-8 shadow-xl flex flex-col justify-between space-y-6">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="text-xs font-mono uppercase tracking-wider text-[#ff3b3b] bg-[#ff3b3b]/10 px-3 py-1 rounded-full border border-[#ff3b3b]/20">Interests</span>
              </div>
              <h2 class="text-xl font-bold text-white mb-2">IT Field Focus</h2>
              <p class="text-xs text-[#bbb] mb-6 leading-relaxed">
                Core academic interests and technical domains I actively explore and specialize in:
              </p>

              <div class="space-y-3">
                <div class="p-3 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-[#ff3b3b]"></div>
                  <span class="text-xs font-medium text-white">Database Management Systems</span>
                </div>
                <div class="p-3 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-[#ff3b3b]"></div>
                  <span class="text-xs font-medium text-white">Relational Schema Optimization</span>
                </div>
                <div class="p-3 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-[#ff3b3b]"></div>
                  <span class="text-xs font-medium text-white">SQL Query Development</span>
                </div>
                <div class="p-3 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-[#ff3b3b]"></div>
                  <span class="text-xs font-medium text-white">Entity-Relationship Diagram Design</span>
                </div>
                <div class="p-3 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-[#ff3b3b]"></div>
                  <span class="text-xs font-medium text-white">Web & Mobile Application Development</span>
                </div>
              </div>
            </div>
          </div>

        </div>

        <div class="rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm p-8 shadow-xl flex flex-col md:flex-row items-center justify-between gap-6">
          <div>
            <span class="text-xs font-mono uppercase tracking-wider text-[#ff3b3b] bg-[#ff3b3b]/10 px-3 py-1 rounded-full border border-[#ff3b3b]/20">Goals</span>
            <h2 class="text-xl font-bold text-white mt-3">Current Technical Objectives</h2>
            <p class="text-xs text-[#bbb] mt-1">Expanding expertise across database performance tuning and full-stack application deployment.</p>
          </div>
          <div class="flex items-center gap-3 w-full md:w-auto">
            <div class="flex-1 md:flex-initial p-4 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] text-center">
              <div class="text-xs font-mono text-[#ff3b3b] font-bold">01</div>
              <div class="text-xs text-[#ddd] mt-1">Schema Optimization</div>
            </div>
            <div class="flex-1 md:flex-initial p-4 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] text-center">
              <div class="text-xs font-mono text-[#ff3b3b] font-bold">02</div>
              <div class="text-xs text-[#ddd] mt-1">Full-Stack Delivery</div>
            </div>
            <div class="flex-1 md:flex-initial p-4 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] text-center">
              <div class="text-xs font-mono text-[#ff3b3b] font-bold">03</div>
              <div class="text-xs text-[#ddd] mt-1">Mobile Solutions</div>
            </div>
          </div>
        </div>

      </div>
          <PortfolioFooter />
    </main>

  </div>
</template>