<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }" ref="navBarRef">
    <div class="nav-inner">
      <ul class="nav-list">
        <li v-for="item in navItems" :key="item.id" class="nav-li">
          <a
            :href="item.href"
            class="nav-item"
            :class="{ active: activeSection === item.id }"
            @click.prevent="scrollTo(item.href)"
            :title="item.label"
          >
            <div class="icon-box">
              <component :is="item.icon" class="nav-icon" />
            </div>
            <span class="nav-label">{{ item.label }}</span>
            <span class="active-glow-dot" v-if="activeSection === item.id"></span>
          </a>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted, defineComponent, h } from 'vue'
import { gsap } from 'gsap'

// Inline SVG icon components
const IconHome = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'm3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z' }),
  h('polyline', { points: '9 22 9 12 15 12 15 22' })
]) })

const IconAbout = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('circle', { cx: 12, cy: 8, r: 4 }),
  h('path', { d: 'M20 21a8 8 0 1 0-16 0' })
]) })

const IconWork = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('rect', { x: 2, y: 7, width: 20, height: 14, rx: 2 }),
  h('path', { d: 'M16 7V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v2' })
]) })

const IconSkills = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'M12 2L2 7l10 5 10-5-10-5z' }),
  h('path', { d: 'M2 17l10 5 10-5' }),
  h('path', { d: 'M2 12l10 5 10-5' })
]) })

// IKON BARU: After Class (Ikon Kopi/Cangkir)
const IconAfterClass = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'M17 8h1a4 4 0 1 1 0 8h-1' }),
  h('path', { d: 'M3 8h14v9a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z' }),
  h('line', { x1: 6, x2: 6, y1: 2, y2: 4 }),
  h('line', { x1: 10, x2: 10, y1: 2, y2: 4 }),
  h('line', { x1: 14, x2: 14, y1: 2, y2: 4 })
]) })

const IconContact = defineComponent({ render: () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: 18, height: 18, viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 2.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('rect', { width: 20, height: 16, x: 2, y: 4, rx: 2 }),
  h('path', { d: 'm22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7' })
]) })

// Menambahkan After Class ke dalam navItems
const navItems = [
  { id: 'home', label: 'Home', href: '#home', icon: IconHome },
  { id: 'about', label: 'About', href: '#about', icon: IconAbout },
  { id: 'work', label: 'Work', href: '#work', icon: IconWork },
  { id: 'skills', label: 'Skills', href: '#skills', icon: IconSkills },
  { id: 'after-class', label: 'Activities', href: '#after-class', icon: IconAfterClass }, // ITEM BARU
  { id: 'contact', label: 'Contact', href: '#contact', icon: IconContact }
]

const isScrolled = ref(false)
const activeSection = ref('home')
const navBarRef = ref(null)

const scrollTo = (href) => {
  if (href.startsWith('http')) { window.open(href, '_blank'); return }
  const el = document.querySelector(href)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
  const sections = navItems.map(i => i.id)
  
  // Logika pengecekan posisi layar untuk memindahkan status aktif (dot)
  let currentActive = 'home'
  for (let i = 0; i < sections.length; i++) {
    const el = document.getElementById(sections[i])
    // Jika scroll layar sudah melewati batas atas dari suatu section, maka section itu aktif
    if (el && window.scrollY >= el.offsetTop - 150) {
      currentActive = sections[i]
    }
  }
  activeSection.value = currentActive
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  // Trigger handleScroll sekali saat pertama dimuat agar dot tidak salah tempat saat di-refresh di tengah halaman
  handleScroll()

  // KINETIC DOCK ENTRANCE ANIMATION (GSAP)
  gsap.fromTo('.nav-inner', 
    { y: -50, opacity: 0, scale: 0.8 },
    { y: 0, opacity: 1, scale: 1, duration: 1, ease: 'back.out(1.5)' }
  )

  gsap.fromTo('.nav-li',
    { opacity: 0, y: -15, scale: 0.5 },
    { opacity: 1, y: 0, scale: 1, duration: 0.6, stagger: 0.08, ease: 'power4.out', delay: 0.3 }
  )
})

onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.nav-inner, .nav-li {
  opacity: 0;
  will-change: transform, opacity;
}

.navbar {
  position: fixed;
  top: 24px;
  left: 0;
  right: 0;
  z-index: 1000;
  display: flex;
  justify-content: center;
  pointer-events: none; 
}

/* ─── PREMIUM DARK DOCK ─── */
.nav-inner {
  pointer-events: all; 
  background: rgba(20, 20, 20, 0.7); 
  border: 1px solid rgba(255, 255, 255, 0.08); 
  border-radius: 100px;
  padding: 6px 10px;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  box-shadow: 
    0 10px 40px rgba(0, 0, 0, 0.6), 
    0 0 0 1px rgba(255, 255, 255, 0.02) inset;
  transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
}

/* Reaksi dock melayang saat di-scroll */
.navbar.scrolled .nav-inner {
  background: rgba(10, 10, 10, 0.9); 
  border-color: rgba(255, 255, 255, 0.15); 
  box-shadow: 
    0 16px 48px rgba(0, 0, 0, 0.8), 
    0 0 20px rgba(255, 255, 255, 0.05); 
  transform: translateY(-4px) scale(0.98);
}

.nav-list {
  list-style: none;
  display: flex;
  gap: 4px;
  align-items: center;
}

/* ─── MENU ITEMS ─── */
.nav-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  border-radius: 100px;
  color: #a1a1aa; 
  text-decoration: none;
  font-size: 13.5px;
  font-weight: 600;
  letter-spacing: 0.02em;
  position: relative;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  white-space: nowrap;
}

.icon-box {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.nav-item:hover {
  color: #fff;
  background: rgba(255, 255, 255, 0.05); 
}

.nav-item:hover .icon-box {
  transform: scale(1.15) rotate(-8deg);
}

/* Active State: Monokrom Bersih Kontras Tinggi */
.nav-item.active {
  color: #ffffff; 
  background: rgba(255, 255, 255, 0.08); 
  border: 1px solid rgba(255, 255, 255, 0.15); 
  text-shadow: 0 0 8px rgba(255, 255, 255, 0.2); 
}

.nav-item.active .icon-box {
  transform: scale(1.1);
  color: #ffffff; 
}

.nav-icon {
  flex-shrink: 0;
  display: block;
}

.nav-label {
  font-size: 13.5px;
}

/* Titik Indikator Aktif di bawah tombol */
.active-glow-dot {
  position: absolute;
  bottom: 4px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 4px;
  background-color: #ffffff; 
  border-radius: 50%;
  box-shadow: 0 0 8px #ffffff; 
}

/* ─── LAYOUT BREAKPOINT RESPONSIVE ─── */
@media (max-width: 768px) {
  .nav-item {
    padding: 10px 14px;
  }
}

@media (max-width: 600px) {
  .navbar {
    top: auto;
    bottom: 20px; 
  }

  .nav-inner {
    padding: 6px 8px;
    background: rgba(10, 10, 10, 0.92); 
    border-color: rgba(255, 255, 255, 0.1); 
    backdrop-filter: blur(25px);
    -webkit-backdrop-filter: blur(25px);
    box-shadow: 0 -10px 40px rgba(0,0,0,0.6);
  }

  .navbar.scrolled .nav-inner {
    transform: translateY(0) scale(1); 
    box-shadow: 0 -10px 40px rgba(0,0,0,0.7), 0 0 15px rgba(255, 255, 255, 0.05); 
  }

  .nav-label { 
    display: none; 
  }

  .nav-item { 
    padding: 12px; 
  }
  
  .active-glow-dot {
    bottom: 2px;
  }
}
</style>