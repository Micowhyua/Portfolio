<template>
  <div id="layout">
    <Preloader />

    <NavBar></NavBar>
    
    <main class="main-content">
      <HeroSection></HeroSection>
      <AboutSection></AboutSection>
      <WorkSection></WorkSection>
      <SkillsSection></SkillsSection>
      
      <AfterClassSection></AfterClassSection>
      
      <ContactSection></ContactSection>
    </main>
    
    <Footer />
  </div>
</template>

<script setup>
import Preloader from './components/PreLoader.vue' 
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import WorkSection from './components/WorkSection.vue'
import SkillsSection from './components/SkillSection.vue'
import AfterClassSection from './components/AfterClassSection.vue'
import ContactSection from './components/ContactSection.vue'
import Footer from './components/Footer.vue'
</script>

<style>
/* ─── 1. PENGATURAN VARIABEL TEMA GLOBAL ─── */
:root {
  /* Default: Dark Mode Premium */
  --bg-primary: #000000;
  --bg-card: #141414;
  --text-primary: #ffffff;
  --text-secondary: #a1a1aa;
  --text-muted: #71717a;
  --border-color: rgba(255, 255, 255, 0.08);
  --scrollbar-thumb: linear-gradient(to bottom, #ffffff, #52525b);
}

.light-theme {
  /* Alternatif: Light Mode Minimalis */
  --bg-primary: #ffffff;
  --bg-card: #f4f4f5;
  --text-primary: #000000;
  --text-secondary: #4b5563;
  --text-muted: #9ca3af;
  --border-color: rgba(0, 0, 0, 0.08);
  --scrollbar-thumb: linear-gradient(to bottom, #000000, #a1a1aa);
}

/* ─── 2. STYLING RESET DAN TRANSISI ELEMEN UTAMA ─── */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  background-color: var(--bg-primary);
  color: var(--text-primary);
  /* Efek transisi warna halus saat tema diubah */
  transition: background-color 0.4s ease, color 0.4s ease; 
}

body {
  font-family: 'Inter', sans-serif;
  overflow-x: hidden;
}

/* ─── 3. SCROLLBAR DINAMIS MENGIKUTI TEMA ─── */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: var(--bg-primary);
  transition: background-color 0.4s ease;
}
::-webkit-scrollbar-thumb {
  background: var(--scrollbar-thumb);
  border-radius: 100px;
  border: 2px solid var(--bg-primary);
}
</style>

<style scoped>
#layout {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-primary);
  transition: background-color 0.4s ease;
}

.main-content {
  flex: 1;
}

/* ─── 4. FOOTER MENGIKUTI VARIABEL TEMA ─── */
.footer {
  text-align: center;
  padding: 40px 24px;
  font-size: 13.5px;
  color: var(--text-secondary); /* Menggunakan variabel teks portofolio */
  position: relative;
  background: var(--bg-primary); /* Dinamis mengikuti tema */
  z-index: 10;
  transition: background-color 0.4s ease, color 0.4s ease;
}

.footer-line {
  width: 100%;
  max-width: 1100px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-color), transparent);
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
}

.footer p {
  letter-spacing: 0.02em;
}

.footer strong { 
  color: var(--text-primary); /* Menjadi hitam saat light mode dan putih saat dark mode */
  font-weight: 700; 
}
</style>