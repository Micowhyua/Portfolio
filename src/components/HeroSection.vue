<template>
  <section id="home" class="hero">
    <div class="hero-glow glow-white" aria-hidden="true"></div>

    <div class="hero-content">
      <div class="hero-text">
        <p class="hero-eyebrow animate-fade">
          <span class="dot"></span>
          <span class="eyebrow-text">Available for work</span>
        </p>

        <h1 class="hero-name animate-fade">
          <span class="gradient-text">Miko Wahyu</span> <br />
          <span class="gradient-text">Andrianto</span>
        </h1>

        <p class="hero-bio animate-fade">
          "Menghubungkan estetika <strong>frontend</strong> dengan fungsionalitas <strong>backend</strong>. Saya fokus membangun situs web yang tidak 
          hanya responsif dan ramah pengguna, tapi juga memiliki logika yang berjalan baik di balik layar. Selalu
          bertumbuh dan belajar setiap hari."
        </p>

        <div class="hero-actions animate-fade">
          <a href="#work" @click.prevent="scrollTo('#work')" class="btn-primary">
            Lihat karya saya
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="m9 18 6-6-6-6"/></svg>
          </a>
         <a href="https://wa.me/62895616891234" target="_blank" rel="noopener noreferrer" class="btn-ghost">
          Hubungi saya
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
            <path d="m9 18 6-6-6-6"/>
          </svg>
        </a>
        </div>

       <div class="hero-meta animate-fade">
  <a 
    href="https://mail.google.com/mail/?view=cm&fs=1&to=mikowahyuandrianto@gmail.com&su=Halo,%20saya%20ingin%20bertanya" 
    target="_blank" 
    rel="noopener noreferrer"
    class="meta-item"
  >
    <span class="meta-icon mail-icon">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
    </span>
    mikowahyuandrianto@gmail.com
  </a>
  
  <span class="meta-sep">·</span>
  
  <a href="https://www.google.com/maps/search/?api=1&query=Depok,Indonesia" target="_blank" class="meta-item">
    <span class="meta-icon pin-icon">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg>
    </span>
    Depok, Indonesia
  </a>
  
  <span class="meta-sep">·</span>
  
  <span class="meta-item open-badge">
    <span class="open-dot"></span>
    Open to Work
  </span>
</div>
      </div>

      <div class="hero-visual" ref="visualContainer">
        <div class="photo-frame" ref="photoFrame">
          <div class="glass-overlay"></div>
          <img src="/mico.jpeg" alt="Miko" class="photo" />
        </div>

        <div class="floating-badge">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
          Frontend & Backend Developer
        </div>
      </div>
    </div>

    <div class="scroll-hint" aria-hidden="true">
      <div class="scroll-line"></div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'

const visualContainer = ref(null)
const photoFrame = ref(null)

const scrollTo = (href) => {
  const el = document.querySelector(href)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

onMounted(() => {
  // 1. TIMELINE ANIMASI MASUK (EXPLOSIVE ENTRANCE)
  const tl = gsap.timeline({ defaults: { ease: 'power4.out', duration: 1.2 } })

  tl.fromTo('.glow-white', 
    { opacity: 0, scale: 0.6 },
    { opacity: 0.4, scale: 1, duration: 2, ease: 'power3.out' }
  )
  .fromTo('.animate-fade', 
    { opacity: 0, y: 45, filter: 'blur(10px)' },
    { opacity: 1, y: 0, filter: 'blur(0px)', stagger: 0.1, duration: 1 },
    '-=1.5'
  )
  .fromTo(photoFrame.value,
    { opacity: 0, scale: 0.5, rotationY: -40, rotationZ: -10 },
    { opacity: 1, scale: 1, rotationY: 0, rotationZ: 0, duration: 1.6, ease: 'back.out(1.5)' },
    '-=1.4'
  )
  .fromTo('.floating-badge',
    { opacity: 0, scale: 0, y: 30 },
    { opacity: 1, scale: 1, y: 0, duration: 0.8, ease: 'back.out(2)' },
    '-=1'
  )
  .fromTo('.scroll-hint', { opacity: 0, y: -20 }, { opacity: 1, y: 0, duration: 0.5 }, '-=0.5')

  // 2. KUNCI PERUBAHAN: ANIMASI CAHAYA BERGERAK OTOMATIS (FLOATING AMBIENT)
  // Pergerakan Horizontal (Kanan-Kiri)
  gsap.to('.glow-white', {
    x: '+=150',
    duration: 7,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1
  })

  // Pergerakan Vertikal (Atas-Bawah) dengan durasi berbeda agar lintasannya dinamis
  gsap.to('.glow-white', {
    y: '-=120',
    duration: 9,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1
  })

  // Efek Pendaran Latar Belakang (Berdenyut/Pulsing Lembut)
  gsap.to('.glow-white', {
    opacity: 0.55,
    scale: 1.2,
    duration: 5,
    ease: 'sine.inOut',
    yoyo: true,
    repeat: -1
  })

  // 3. EFEK INTERAKTIF 3D CARD TILT PADA FOTO (MOUSE HOVER)
  if (visualContainer.value && photoFrame.value) {
    visualContainer.value.addEventListener('mousemove', (e) => {
      const rect = visualContainer.value.getBoundingClientRect()
      const x = e.clientX - rect.left - rect.width / 2
      const y = e.clientY - rect.top - rect.height / 2
      
      const rotateX = -(y / rect.height) * 30 
      const rotateY = (x / rect.width) * 30

      gsap.to(photoFrame.value, {
        rotationX: rotateX,
        rotationY: rotateY,
        transformPerspective: 1000,
        scale: 1.05,
        duration: 0.4,
        ease: 'power2.out'
      })
    })

    visualContainer.value.addEventListener('mouseleave', () => {
      gsap.to(photoFrame.value, {
        rotationX: 0,
        rotationY: 0,
        scale: 1,
        duration: 0.8,
        ease: 'power3.out'
      })
    })
  }
})
</script>

<style scoped>
.animate-fade, .photo-frame, .floating-badge, .scroll-hint {
  opacity: 0;
  will-change: transform, opacity, filter;
}

.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 100px 60px 60px;
  position: relative;
  overflow: hidden;
  background-color: #000000; /* Hitam Pekat */
}

/* Konfigurasi Light Putih di Latar Belakang */
.glow-white {
  position: absolute;
  width: 700px;
  height: 700px;
  filter: blur(120px);
  opacity: 0.4; 
  background: radial-gradient(circle, rgba(255, 255, 255, 0.45) 0%, rgba(255, 255, 255, 0.05) 60%, transparent 80%);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%); 
  pointer-events: none;
  z-index: 0;
}

.hero-content {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 60px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.hero-text {
  flex: 1;
  max-width: 620px;
}

.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 24px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  background: rgba(255, 255, 255, 0.05);
  padding: 6px 16px;
  border-radius: 100px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #00ff87;
  box-shadow: 0 0 12px #00ff87;
  animation: pulse 1.5s ease infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.3); opacity: 0.4; }
}

.hero-name {
  font-size: clamp(54px, 6.5vw, 88px);
  font-weight: 900;
  line-height: 0.9;
  letter-spacing: -0.03em;
  margin-bottom: 28px;
}

.gradient-text {
  background: linear-gradient(45deg, #ffffff, #a1a1aa, #ffffff, #71717a);
  background-size: 300% 300%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: gradientMove 6s ease infinite;
}

@keyframes gradientMove {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.hero-bio {
  font-size: 16px;
  line-height: 1.8;
  color: #b3b3c6;
  margin-bottom: 40px;
  max-width: 520px;
}

.hero-bio strong {
  color: #fff;
  font-weight: 600;
}

.hero-actions {
  display: flex;
  gap: 16px;
  margin-bottom: 48px;
  flex-wrap: wrap;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #ffffff;
  color: #000000;
  padding: 14px 28px;
  border-radius: 14px;
  text-decoration: none;
  font-size: 15px;
  font-weight: 700;
  transition: all 0.3s ease;
  box-shadow: 0 8px 30px rgba(255,255,255,0.15);
}

.btn-primary:hover {
  transform: translateY(-4px) scale(1.02);
  box-shadow: 0 15px 35px rgba(255,255,255,0.3);
}

.btn-ghost {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.02);
  color: #b3b3c6;
  padding: 14px 24px;
  border-radius: 14px;
  text-decoration: none;
  font-size: 15px;
  font-weight: 600;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
}

.btn-ghost:hover {
  color: #fff;
  border-color: #fff;
  background: rgba(255, 255, 255, 0.05);
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255,255,255,0.1);
}

.btn-primary svg, .btn-ghost svg { transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
.btn-primary:hover svg, .btn-ghost:hover svg { transform: translateX(6px) scale(1.2); }

.hero-meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  font-size: 13.5px;
  color: #797993;
}

.meta-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
  color: #797993;
  transition: color 0.3s;
}
a.meta-item:hover { color: #fff; }
.open-badge { color: #00ff87; font-weight: 600; }
.open-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #00ff87;
  box-shadow: 0 0 8px #00ff87;
}

.hero-visual {
  flex-shrink: 0;
  position: relative;
  padding: 20px;
  perspective: 1000px;
}

.photo-frame {
  width: 330px;
  height: 440px;
  border-radius: 32px;
  background: #141414;
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
  position: relative;
  box-shadow: 0 50px 100px rgba(0,0,0,0.8);
  transform-style: preserve-3d;
}

.glass-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.1) 0%, transparent 50%, rgba(0,0,0,0.6) 100%);
  z-index: 2;
  pointer-events: none;
}

.photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  transition: transform 0.5s ease;
}

.floating-badge {
  position: absolute;
  bottom: -5px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.85);
  border: 2px solid #ffffff;
  border-radius: 100px;
  padding: 10px 20px;
  font-size: 13px;
  font-weight: 700;
  color: #fff;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
  backdrop-filter: blur(20px);
  box-shadow: 0 15px 35px rgba(255,255,255,0.1);
  z-index: 3;
}

.scroll-hint {
  position: absolute;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
}
.scroll-line {
  width: 2px;
  height: 60px;
  background: linear-gradient(to bottom, #ffffff, #52525b, transparent);
  animation: scrollExplode 2.2s cubic-bezier(0.4, 0, 0.2, 1) infinite;
}

@keyframes scrollExplode {
  0% { transform: scaleY(0); transform-origin: top; opacity: 0; }
  30% { transform: scaleY(1); transform-origin: top; opacity: 1; }
  60% { transform: scaleY(1); transform-origin: bottom; opacity: 1; }
  100% { transform: scaleY(0); transform-origin: bottom; opacity: 0; }
}

@media (max-width: 900px) {
  .hero { padding: 80px 24px 40px; }
  .hero-content { flex-direction: column-reverse; text-align: center; gap: 40px; }
  .hero-eyebrow, .hero-tagline, .hero-meta, .hero-actions { justify-content: center; }
  .hero-bio { margin-left: auto; margin-right: auto; }
  .photo-frame { width: 260px; height: 340px; }
  
  /* Supaya tetap kelihatan di mobile dengan performa aman */
  .glow-white { width: 450px; height: 450px; opacity: 0.35; filter: blur(80px); }
  .photo-frame { transform: none !important; }
}
</style>