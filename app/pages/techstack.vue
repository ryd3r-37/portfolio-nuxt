<script setup>
import { computed, ref } from 'vue'


const techCategories = ref([
  {
    category: 'Databases & Architecture',
    desc: 'Relational schema design, normalization, and SQL query tuning.',
    items: [
      { name: 'PostgreSQL', icon: 'postgre.png' },
      { name: 'MySQL', icon: 'MySQL.png' }
    ]
  },
  {
    category: 'Languages & Frameworks',
    desc: 'Building responsive web frontends, desktop utilities, and mobile applications.',
    items: [
      { name: 'Java', icon: 'java.png' },
      { name: 'JavaScript', icon: 'javascript.png' },
      { name: 'Tailwind CSS', icon: 'Tailwind.png' },
      { name: 'HTML5', icon: 'html.png' }
    ]
  },
  {
    category: 'Tools & Development Workflow',
    desc: 'IDEs, version control platforms, and database management systems.',
    items: [
      { name: 'VS Code', icon: 'VsCode.png' },
      { name: 'Android Studio', icon: 'andstud.png' },
      { name: 'GitHub', icon: 'github.png' },
      { name: 'Git', icon: 'Git.png' }
    ]
  }
])

const chartData = computed(() =>
  techCategories.value.map(category => ({
    category: category.category,
    count: category.items.length
  }))
)

useHead({
  title: 'Tech Stack | Juliane Cyruz Diaz'
})

useSeoMeta({
  description: 'Explore the programming languages, frameworks, database technologies, and development tools used by Juliane Cyruz Diaz.',
  ogTitle: 'Tech Stack | Juliane Cyruz Diaz',
  ogDescription: 'Explore the programming languages, frameworks, database technologies, and development tools used by Juliane Cyruz Diaz.',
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
            <div class="text-xs font-mono uppercase tracking-widest text-[#ff3b3b] font-bold mb-1">Portfolio // Tools & Environment</div>
            <h1 class="text-3xl md:text-4xl font-extrabold text-white tracking-tight">Tech Stack</h1>
          </div>
          <div class="text-xs font-mono text-[#888] bg-[#141416] px-3 py-1.5 rounded-lg border border-[#2a2a2a] w-fit flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-[#ff3b3b] animate-pulse"></span>
            Development Ecosystem
          </div>
        </div>
        <TechStackChart :data="chartData" />

        <div class="space-y-6">
          <ContentCard 
            v-for="(cat, idx) in techCategories" 
            :key="cat.category"
            class="rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm p-8 shadow-xl space-y-6"
          >
            <div class="flex items-center gap-3">
              <span class="px-2.5 py-1 rounded-md bg-[#ff3b3b]/10 border border-[#ff3b3b]/20 text-xs font-mono font-bold text-[#ff3b3b]">0{{ idx + 1 }}</span>
              <div>
                <h2 class="text-xl font-bold text-white">{{ cat.category }}</h2>
                <p class="text-xs text-[#888]">{{ cat.desc }}</p>
              </div>
            </div>

            <div class="flex flex-wrap gap-3">
              <div 
                v-for="item in cat.items" 
                :key="item.name"
                class="px-4 py-2.5 rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] flex items-center gap-3 text-xs text-[#ddd] hover:border-[#ff3b3b]/50 hover:text-white transition cursor-default"
              >
                <div class="w-5 h-5 flex items-center justify-center shrink-0">
                  <img 
                    :src="`/images/tech-stack/${item.icon}`" 
                    :alt="item.name" 
                    class="w-full h-full object-contain"
                    @error="$event.target.style.display='none'" 
                  />
                </div>
                <span class="font-medium">{{ item.name }}</span>
              </div>
            </div>
          </ContentCard>
        </div>

      </div>
          <PortfolioFooter />
    </main>

  </div>
</template>