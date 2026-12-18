<script setup>
import { ref } from 'vue'

const selectedCertification = ref(null)

const certifications = ref([
  {
    title: 'Microsoft Word Associate',
    issuer: 'Microsoft 365 Apps',
    date: 'May 2026',
    code: 'CREDENTIAL VERIFICATION CODE',
    desc: 'mBPe - uTFJ',
    badge: '/images/personal/CertWord_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  },
  {
    title: 'Specialist in Java',
    issuer: 'Certiport | Pearson VUE',
    date: 'May 2026',
    code: 'CREDENTIAL VERIFICATION CODE',
    desc: 'waFQx - FaSp',
    badge: '/images/personal/CertJava_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  },
  {
    title: 'IT Specialist - Databases',
    issuer: 'Certiport | Pearson VUE',
    date: 'June 2026',
    code: 'CERT-DATABASE-2026',
    desc: 'wYPQX - 2FvB',
    badge: '/images/personal/CertDatabase_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  }
])


useHead({
  title: 'Certifications | Juliane Cyruz Diaz'
})

useSeoMeta({
  description: 'View the professional technology certifications earned by Juliane Cyruz Diaz, including Microsoft Word, Java, and database credentials.',
  ogTitle: 'Certifications | Juliane Cyruz Diaz',
  ogDescription: 'View the professional technology certifications earned by Juliane Cyruz Diaz, including Microsoft Word, Java, and database credentials.',
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <div
    class="bg-[#0f0f10] text-[#ddd] flex min-h-screen flex-col md:flex-row font-inter transition-colors duration-300 relative overflow-hidden"
    @keydown.esc.window="selectedCertification = null"
  >
    <PortfolioBackground />

    <PortfolioSidebar />

    <main class="flex-1 p-5 md:p-10 flex flex-col justify-center items-center z-10 overflow-y-auto">
      <div class="w-full max-w-[1100px] space-y-6">
    
        <div class="flex items-center justify-between border-b border-[#2a2a2a] pb-4">
          <div>
            <span class="text-xs font-mono text-[#ff3b3b] tracking-wider uppercase font-bold">Portfolio // Verified Credentials</span>
            <h1 class="text-3xl md:text-4xl font-extrabold text-white mt-1">Certifications</h1>
          </div>
          <div class="hidden sm:block text-right">
            <span class="inline-block w-2.5 h-2.5 bg-[#ff3b3b] rounded-full animate-pulse mr-2"></span>
            <span class="text-xs text-[#888] font-mono">3 Records</span>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <ContentCard
            v-for="cert in certifications" 
            :key="cert.title"
            class="rounded-2xl border border-[#2a2a2a] p-6 md:p-8 bg-[#141416]/90 backdrop-blur-sm shadow-xl flex flex-col justify-between hover:border-[#ff3b3b]/50 transition duration-300 group"
          >
            <div>
              <div class="flex items-center justify-between mb-5">
                <span class="px-3 py-1 rounded bg-[#ff3b3b]/10 text-[#ff3b3b] text-xs font-mono border border-[#ff3b3b]/30">
                  {{ cert.issuer }}
                </span>
                <span class="text-xs text-[#888] font-mono tracking-wider">{{ cert.date }}</span>
              </div>

              <button
                type="button"
                class="w-full aspect-[16/10] rounded-xl bg-[#1a1a1c] border border-[#2a2a2a] p-3 mb-6 flex items-center justify-center overflow-hidden group-hover:border-[#ff3b3b]/40 transition cursor-zoom-in"
                :aria-label="`Zoom in on ${cert.title} certificate`"
                @click="selectedCertification = cert"
              >
                <img 
                  :src="cert.badge" 
                  :alt="cert.title" 
                  class="w-full h-full object-contain rounded transform group-hover:scale-105 transition duration-500"
                  @error="$event.target.src='/images/background/logo.png'"
                />
              </button>

              <h2 class="text-xl font-bold text-white group-hover:text-[#ff3b3b] transition leading-snug mb-1">{{ cert.title }}</h2>
              <span class="text-[11px] text-[#888] font-mono block mb-4">{{ cert.code }}</span>

              <p class="text-xs text-[#bbb] leading-relaxed mb-6">{{ cert.desc }}</p>
            </div>

            <div class="pt-4 border-t border-[#2a2a2a] flex items-center justify-between">
              <span class="text-[11px] text-[#888] font-mono flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 rounded-full bg-[#ff3b3b]"></span> Verified Status
              </span>
              <a
                :href="cert.verifyUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#ff3b3b] hover:translate-x-1 transition flex items-center gap-1 font-mono"
              >
                Verify Credential &rarr;
              </a>
            </div>
          </ContentCard>
        </div>

      </div>
          <PortfolioFooter />
    </main>

    <div
      v-if="selectedCertification"
      class="fixed inset-0 z-[100] bg-black/90 p-4 flex items-center justify-center"
      role="dialog"
      aria-modal="true"
      :aria-label="`${selectedCertification.title} certificate preview`"
      @click.self="selectedCertification = null"
    >
      <button
        type="button"
        class="absolute top-4 right-4 rounded-lg border border-white/20 bg-[#1a1a1c] px-4 py-2 text-sm text-white hover:border-[#ff3b3b] transition"
        aria-label="Close certificate preview"
        @click="selectedCertification = null"
      >
        Close
      </button>
      <img
        :src="selectedCertification.badge"
        :alt="selectedCertification.title"
        class="max-h-[85vh] max-w-[95vw] object-contain rounded shadow-2xl"
        @click.stop
      />
    </div>

  </div>
</template>