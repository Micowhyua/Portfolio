<template>
  <section class="skills-section" id="skills" ref="skillsSection">
    <div class="skills-bg-glow" aria-hidden="true"></div>

    <div class="skills-container">

      <div class="section-header">
        <span class="section-eyebrow skills-fade">Keahlian</span>
        <h2 class="section-title skills-fade">Tech <em>Stack</em></h2>
        <p class="section-subtitle skills-fade">Teknologi yang saya gunakan untuk membangun produk digital dari nol.</p>
      </div>

      <div class="filter-tabs skills-fade" role="tablist">
        <button
          v-for="cat in categories"
          :key="cat.key"
          class="tab-btn"
          :class="{ active: activeCategory === cat.key }"
          @click="setCategory(cat.key)"
          role="tab"
          :aria-selected="activeCategory === cat.key"
        >
          <span class="tab-label">{{ cat.label }}</span>
          <span class="tab-count">{{ cat.count }}</span>
        </button>
      </div>

      <TransitionGroup
        name="skill-grid"
        tag="div"
        class="skills-grid"
        @before-enter="onBeforeEnter"
        @enter="onEnter"
        @leave="onLeave"
      >
        <div
          v-for="(skill, index) in filteredSkills"
          :key="skill.name"
          class="skill-pill"
          :class="[`color-${skill.color}`]"
          :data-index="index"
          @mouseenter="hovered = skill.name"
          @mouseleave="hovered = null"
          :style="{ '--pill-glow': skill.glow }"
        >
          <div class="icon-wrapper">
            <span class="skill-icon" v-html="skill.icon"></span>
          </div>
          <span class="skill-name">{{ skill.name }}</span>
          <span class="skill-ripple" v-if="hovered === skill.name"></span>
        </div>
      </TransitionGroup>

    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const skillsSection = ref(null)
const activeCategory = ref('all')
const hovered = ref(null)

// Function untuk ganti category tab
function setCategory(category) {
  activeCategory.value = category
}

const categories = [
  { key: 'all',      label: 'Semua',    count: 29 },
  { key: 'utama',    label: 'Utama',    count: 13 },
  { key: 'frontend', label: 'Frontend', count: 12 },
  { key: 'backend',  label: 'Backend',  count: 7  },
  { key: 'mobile',   label: 'Mobile',   count: 2  },
  { key: 'database', label: 'Database', count: 2  },
  { key: 'tools',    label: 'Tools',    count: 5  },
]

const skills = [
  // ─── Frontend ───────────────────────────────────────────────────────────────
  {
    name: 'HTML', color: 'orange', glow: '#e34c26', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#e34c26"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="13" font-weight="bold" font-family="sans-serif">5</text></svg>`
  },
  {
    name: 'CSS', color: 'blue', glow: '#264de4', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#264de4"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="13" font-weight="bold" font-family="sans-serif">3</text></svg>`
  },
  {
    name: 'TailwindCSS', color: 'teal', glow: '#38bdf8', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#0ea5e9"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="14" font-family="sans-serif">~</text></svg>`
  },
  {
    name: 'JavaScript', color: 'yellow', glow: '#f7df1e', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#f7df1e"/><text x="16" y="22" text-anchor="middle" fill="#222" font-size="11" font-weight="bold" font-family="sans-serif">JS</text></svg>`
  },
  {
    name: 'TypeScript', color: 'blue2', glow: '#3178c6', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#3178c6"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="11" font-weight="bold" font-family="sans-serif">TS</text></svg>`
  },
  {
    name: 'React.js', color: 'cyan', glow: '#61dafb', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#222"/><circle cx="16" cy="16" r="3" fill="#61dafb"/><ellipse cx="16" cy="16" rx="12" ry="5" stroke="#61dafb" stroke-width="1.5" fill="none"/><ellipse cx="16" cy="16" rx="12" ry="5" stroke="#61dafb" stroke-width="1.5" fill="none" transform="rotate(60 16 16)"/><ellipse cx="16" cy="16" rx="12" ry="5" stroke="#61dafb" stroke-width="1.5" fill="none" transform="rotate(120 16 16)"/></svg>`
  },
  {
    name: 'Next.js', color: 'dark2', glow: '#aaaaaa', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#000"/><circle cx="16" cy="16" r="9" stroke="white" stroke-width="2" fill="none"/><text x="16" y="21" text-anchor="middle" fill="white" font-size="13" font-weight="bold" font-family="sans-serif">N</text></svg>`
  },
  {
    name: 'Vue.js', color: 'green4', glow: '#42b883', cat: ['all', 'frontend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a2f1f"/><polygon points="16,7 24,21 8,21" fill="none" stroke="#42b883" stroke-width="2"/><polygon points="16,12 21,21 11,21" fill="#42b883" opacity="0.5"/></svg>`
  },
  {
    name: 'Angular', color: 'red3', glow: '#dd0031', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg"><rect width="32" height="32" rx="8" fill="#1f1115"/><path d="M16 6.5L8.3 9.2l1.2 11.3 6.5 3.6 6.5-3.6 1.2-11.3L16 6.5z" fill="#DD0031"/><path d="M16 6.5v17.6l6.5-3.6 1.2-11.3L16 6.5z" fill="#C3002F"/><path d="M16 10.2l-4.7 7.4h2.4l1.1-1.9h2.4l1.1 1.9h2.4l-4.7-7.4zm-1.2 4.4l1.2-2.1 1.2 2.1h-2.4z" fill="#FFF"/></svg>`
  },
  {
    name: 'Bootstrap', color: 'purple', glow: '#7952b3', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#7952b3"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="13" font-weight="bold" font-family="sans-serif">B</text></svg>`
  },
  {
    name: 'Shadcn UI', color: 'gray', glow: '#aaaaaa', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1c1c1c"/><line x1="8" y1="24" x2="24" y2="8" stroke="white" stroke-width="2"/><line x1="20" y1="24" x2="28" y2="16" stroke="white" stroke-width="2"/></svg>`
  },
  {
    name: 'NextAuth.js', color: 'dark', glow: '#888', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#111"/><path d="M10 22 L16 10 L22 22" stroke="white" stroke-width="2" fill="none"/><path d="M12 18 L20 18" stroke="white" stroke-width="2"/><circle cx="24" cy="10" r="3" fill="white"/></svg>`
  },
  {
    name: 'Axios', color: 'purple2', glow: '#5a29e4', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#5a29e4"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="18" font-family="sans-serif">↑</text></svg>`
  },
  {
    name: 'Zod', color: 'blue3', glow: '#3b82f6', cat: ['all', 'frontend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1d4ed8"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="13" font-weight="bold" font-family="sans-serif">Z</text></svg>`
  },

  // ─── Backend ─────────────────────────────────────────────────────────────────
  {
    name: 'Node.js', color: 'green', glow: '#68a063', cat: ['all', 'backend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#215732"/><text x="16" y="22" text-anchor="middle" fill="#68a063" font-size="10" font-weight="bold" font-family="sans-serif">NODE</text></svg>`
  },
  {
    name: 'Express.js', color: 'gray2', glow: '#888', cat: ['all', 'backend', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#222"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="11" font-family="sans-serif">ex</text></svg>`
  },
  {
    name: 'Prisma', color: 'teal2', glow: '#2d3748', cat: ['all', 'backend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#0f766e"/><polygon points="16,6 26,24 6,24" fill="none" stroke="white" stroke-width="2"/><line x1="16" y1="6" x2="6" y2="24" stroke="white" stroke-width="2"/></svg>`
  },
  {
    name: 'PHP', color: 'indigo2', glow: '#787cb5', cat: ['all', 'backend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#4f5b93"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="10" font-weight="bold" font-family="sans-serif">PHP</text></svg>`
  },
  {
    name: 'Laravel', color: 'red', glow: '#ef3b2d', cat: ['all', 'backend'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#5c1d1d"/><text x="16" y="22" text-anchor="middle" fill="#ef3b2d" font-size="16" font-family="sans-serif">⬡</text></svg>`
  },

  // ─── Mobile ──────────────────────────────────────────────────────────────────
  {
    name: 'React Native', color: 'cyan', glow: '#61dafb', cat: ['all', 'mobile'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a2a33"/><circle cx="16" cy="16" r="3" fill="#61dafb"/><ellipse cx="16" cy="16" rx="12" ry="4.5" stroke="#61dafb" stroke-width="1.5" fill="none"/><ellipse cx="16" cy="16" rx="12" ry="4.5" stroke="#61dafb" stroke-width="1.5" fill="none" transform="rotate(60 16 16)"/><ellipse cx="16" cy="16" rx="12" ry="4.5" stroke="#61dafb" stroke-width="1.5" fill="none" transform="rotate(120 16 16)"/></svg>`
  },
  {
    name: 'Dart', color: 'cyan3', glow: '#00b4ab', cat: ['all', 'mobile', 'utama'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#0f2733"/><polygon points="9,7 23,7 25,9 16,25 7,25 7,9" fill="none" stroke="#00b4ab" stroke-width="1.8"/><polygon points="9,7 15,7 7,15 7,9" fill="#00b4ab" opacity="0.7"/></svg>`
  },
  {
  name: 'Go', color: 'cyan2', glow: '#00acd7', cat: ['all', 'backend'],
  icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#00acd7"/><text x="16" y="22" text-anchor="middle" fill="white" font-size="11" font-weight="bold" font-family="sans-serif">Go</text></svg>`
},
{
  name: 'Python', color: 'yellow2', glow: '#3572A5', cat: ['all', 'backend'],
  icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a2c3d"/><text x="16" y="15" text-anchor="middle" fill="#f7c948" font-size="9" font-weight="bold" font-family="sans-serif">Py</text><text x="16" y="25" text-anchor="middle" fill="#4b8bbe" font-size="9" font-weight="bold" font-family="sans-serif">thon</text></svg>`
},

  // ─── Database ────────────────────────────────────────────────────────────────
  {
    name: 'MySql', color: 'orange2', glow: '#f29111', cat: ['all', 'database'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1e2b38"/><text x="16" y="22" text-anchor="middle" fill="#f29111" font-size="9" font-weight="bold" font-family="sans-serif">MySQL</text></svg>`
  },
  {
    name: 'Supabase', color: 'green3', glow: '#3ecf8e', cat: ['all', 'database'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a3a2a"/><polygon points="10,6 22,16 10,26" fill="#3ecf8e"/><polygon points="22,6 22,26 10,16" fill="#3ecf8e" opacity=".4"/></svg>`
  },

  // ─── Tools ───────────────────────────────────────────────────────────────────
  {
    name: 'Docker', color: 'blue5', glow: '#2496ed', cat: ['all', 'tools'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a2f47"/><rect x="6" y="16" width="20" height="8" rx="2" fill="none" stroke="#2496ed" stroke-width="1.5"/><rect x="8" y="12" width="4" height="4" rx="1" fill="#2496ed"/><rect x="14" y="12" width="4" height="4" rx="1" fill="#2496ed"/><rect x="14" y="7" width="4" height="4" rx="1" fill="#2496ed"/></svg>`
  },
  {
    name: 'Npm', color: 'red2', glow: '#cb3837', cat: ['all', 'tools'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#4a1010"/><text x="16" y="22" text-anchor="middle" fill="#cb3837" font-size="10" font-weight="bold" font-family="sans-serif">npm</text></svg>`
  },
  {
    name: 'Github', color: 'gray4', glow: '#aaa', cat: ['all', 'tools'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a1a1a"/><path d="M16 8a9 9 0 0 0-2.84 17.54c.45.08.61-.2.61-.43v-1.5c-2.5.54-3.03-1.2-3.03-1.2-.41-1.04-1-1.32-1-1.32-.82-.56.06-.55.06-.55.9.06 1.38.93 1.38.93.8 1.37 2.1.97 2.61.74.08-.58.31-.97.57-1.19-2-.23-4.1-1-4.1-4.44 0-.98.35-1.78.93-2.41-.09-.23-.4-1.14.09-2.37 0 0 .76-.24 2.49.93a8.67 8.67 0 0 1 4.54 0c1.72-1.17 2.48-.93 2.48-.93.49 1.23.18 2.14.09 2.37.58.63.93 1.43.93 2.41 0 3.45-2.1 4.2-4.1 4.43.32.28.61.83.61 1.67v2.48c0 .24.16.52.62.43A9 9 0 0 0 16 8z" fill="white"/></svg>`
  },
  {
    name: 'Figma', color: 'figma', glow: '#a259ff', cat: ['all', 'tools'],
    icon: `<svg viewBox="0 0 32 32" fill="none"><rect width="32" height="32" rx="8" fill="#1a1228"/><rect x="10" y="6" width="6" height="6" rx="3" fill="#f24e1e"/><rect x="16" y="6" width="6" height="6" rx="3" fill="#ff7262"/><rect x="10" y="12" width="6" height="6" rx="3" fill="#a259ff"/><rect x="10" y="18" width="6" height="6" rx="3" fill="#1abcfe"/><circle cx="19" cy="15" r="3" fill="#0acf83"/></svg>`
  },
  {
    name: 'Google Cloud', color: 'blue6', glow: '#4285f4', cat: ['all', 'tools', 'utama'], 
    icon: `<svg viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg"><rect width="32" height="32" rx="8" fill="#111926"/><path d="M19.19 14.14a4.34 4.34 0 0 0-4.04-3.1 4.39 4.39 0 0 0-4.36 3.93 3.61 3.61 0 0 0-2.3 3.35 3.66 3.66 0 0 0 3.66 3.65h6.63a4.57 4.57 0 0 0 4.57-4.57 4.53 4.53 0 0 0-4.16-4.26z" fill="#fff" opacity="0.15"/><path d="M16.7 9c-2.3 0-4.2 1.5-4.8 3.6-.6-.3-1.3-.5-2-.5-2.2 0-4 1.8-4 4s1.8 4 4 4h1.9c-.3-.7-.5-1.4-.5-2.2 0-3 2.1-5.6 5-6.2.7-1.6 2.3-2.7 4.2-2.7 1.8 0 3.3.9 4.1 2.3l1.8-1.8C22.2 10.3 19.6 9 16.7 9z" fill="#EA4335"/><path d="M23.3 13.9l-1.8 1.8c.4.6.6 1.3.6 2 0 .8-.3 1.5-.7 2.1l1.8 1.8c1.1-1.1 1.8-2.6 1.8-4.3 0-1.4-.5-2.8-1.7-3.4z" fill="#4285F4"/><path d="M21.4 19.7c-.6.6-1.4 1-2.2 1H11.3c0 .8.2 1.5.5 2.2h7.4c1.4 0 2.8-.5 3.8-1.4l-1.6-1.8z" fill="#34A853"/><path d="M11.3 19.7H9.9c-1.2 0-2.2-1-2.2-2.2 0-1 .7-1.9 1.7-2.1l1.2 2.1c.2.8.5 1.5.7 2.2z" fill="#FBBC05"/></svg>`
  }
]

const filteredSkills = computed(() =>
  skills.filter(s => s.cat.includes(activeCategory.value))
)

onMounted(() => {
  gsap.fromTo('.skills-fade',
    { opacity: 0, y: 35, filter: 'blur(8px)' },
    {
      opacity: 1, 
      y: 0, 
      filter: 'blur(0px)',
      duration: 0.8,
      stagger: 0.15, 
      ease: 'power3.out',
      scrollTrigger: {
        trigger: skillsSection.value,
        start: 'top 80%', 
      }
    }
  )
})

function onBeforeEnter(el) {
  gsap.set(el, { opacity: 0, scale: 0.4, y: 25, filter: 'blur(8px)' })
}

function onEnter(el, done) {
  const index = el.dataset.index || 0
  gsap.to(el, {
    opacity: 1, scale: 1, y: 0, filter: 'blur(0px)',
    duration: 0.5,
    ease: 'back.out(1.6)',
    delay: (index % 12) * 0.025,
    onComplete: done
  })
}

function onLeave(el, done) {
  gsap.to(el, {
    opacity: 0, scale: 0.4, y: -20, filter: 'blur(6px)',
    duration: 0.25,
    ease: 'power2.in',
    onComplete: done
  })
}
</script>

<style scoped>
.skills-fade {
  opacity: 0;
  will-change: transform, opacity, filter;
}

.tab-btn, .skill-pill {
  will-change: transform, opacity, filter;
}

.skills-section {
  padding: 120px 24px;
  background: #000000; 
  position: relative;
  overflow: hidden;
}

.skills-bg-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 650px;
  height: 650px;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.04) 0%, transparent 70%); 
  pointer-events: none;
  z-index: 0;
}

.skills-container {
  max-width: 960px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

/* ─── Header ──────────────────────────────── */
.section-header {
  text-align: center;
  margin-bottom: 56px;
}

.section-eyebrow {
  display: inline-block;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #ffffff; 
  margin-bottom: 14px;
  padding: 6px 16px;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 100px;
  background: rgba(255, 255, 255, 0.03);
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.1);
}

.section-title {
  font-size: clamp(32px, 5vw, 48px);
  font-weight: 900;
  color: #fff;
  margin: 0 0 14px;
  letter-spacing: -0.02em;
}

.section-title em {
  font-style: normal;
  background: linear-gradient(135deg, #ffffff, #a1a1aa); 
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.section-subtitle {
  font-size: 15.5px;
  color: #a1a1aa; 
  margin: 0 auto;
  max-width: 500px;
}

/* ─── Filter Tabs ─────────────────────────── */
.filter-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
  margin-bottom: 48px;
}

.tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 18px;
  border-radius: 100px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  background: rgba(255, 255, 255, 0.02);
  color: #a1a1aa;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  outline: none;
}

.tab-btn:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.2);
  color: #fff;
  transform: translateY(-2px);
}

.tab-btn.active {
  background: #ffffff; 
  border-color: transparent;
  color: #000000; 
  font-weight: 700;
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(255, 255, 255, 0.15);
}

.tab-count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 22px;
  height: 22px;
  padding: 0 6px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 700;
  background: rgba(255, 255, 255, 0.08);
  color: inherit;
  transition: background 0.3s;
}

.tab-btn.active .tab-count {
  background: rgba(0, 0, 0, 0.1);
  color: #000000;
}

/* ─── Skills Grid ─────────────────────────── */
.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
  position: relative;
}

/* ─── Skill Pill ──────────────────────────── */
.skill-pill {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 11px;
  padding: 8px 20px 8px 8px;
  border-radius: 100px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  background: #141414; 
  color: #e4e4e7;
  font-size: 14.5px;
  font-weight: 600;
  cursor: default;
  overflow: hidden;
  backdrop-filter: blur(8px);
  transition:
    border-color 0.3s ease,
    transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1),
    box-shadow 0.3s ease,
    color 0.3s ease;
}

.skill-pill:hover {
  border-color: var(--pill-glow, #ffffff); 
  transform: translateY(-4px) scale(1.03);
  box-shadow:
    0 12px 24px -6px color-mix(in srgb, var(--pill-glow, #ffffff) 35%, transparent),
    0 0 15px 0px color-mix(in srgb, var(--pill-glow, #ffffff) 15%, transparent);
  color: #fff;
  z-index: 3;
}

.icon-wrapper {
  background: rgba(255, 255, 255, 0.03);
  padding: 6px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.skill-pill:hover .icon-wrapper {
  transform: rotate(12deg) scale(1.1);
  background: rgba(255, 255, 255, 0.08);
}

.skill-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  flex-shrink: 0;
}

.skill-icon :deep(svg) {
  width: 100%;
  height: 100%;
  border-radius: 7px;
}

.skill-name {
  white-space: nowrap;
  letter-spacing: 0.01em;
}

/* Ripple */
.skill-ripple {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(circle at center, color-mix(in srgb, var(--pill-glow, #fff) 20%, transparent) 0%, transparent 75%);
  pointer-events: none;
  animation: ripple-in 0.45s ease-out forwards;
}

@keyframes ripple-in {
  from { opacity: 0; transform: scale(0.5); }
  to   { opacity: 1; transform: scale(1.2); }
}

.skill-grid-move {
  transition: transform 0.5s cubic-bezier(0.25, 1, 0.5, 1);
}

.skill-grid-leave-active {
  position: absolute !important;
  pointer-events: none;
}

/* ─── Responsive ──────────────────────────── */
@media (max-width: 768px) {
  .skills-section { padding: 80px 16px; }
  .tab-btn { font-size: 12.5px; padding: 7px 14px; }
  .skill-pill { font-size: 13.5px; padding: 6px 16px 6px 6px; }
  .skill-icon { width: 22px; height: 22px; }
  .icon-wrapper { padding: 5px; }
  .skills-bg-glow { width: 450px; height: 450px; }
}

@media (max-width: 480px) {
  .filter-tabs {
    flex-wrap: nowrap;
    justify-content: flex-start;
    overflow-x: auto;
    padding: 8px 4px;
    width: 100%;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
  }
  .filter-tabs::-webkit-scrollbar { display: none; }
  .tab-btn { flex-shrink: 0; }
}
</style>