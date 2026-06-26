<template>
  <div v-if="isVisible" class="intro-overlay" ref="introRef">
    <div class="intro-content">
      
      <div class="particle-vortex" ref="vortexRef"></div>

      <div class="text-display">
        <h1 class="intro-name" ref="nameRef">Miko Wahyu Andrianto</h1>
        <p class="intro-sub" ref="subRef">WELCOME TO MY PORTFOLIO</p>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { gsap } from 'gsap'

const isVisible = ref(true)
const introRef = ref(null)
const vortexRef = ref(null)
const nameRef = ref(null)
const subRef = ref(null)

const PARTICLE_COUNT = 100 

onMounted(async () => {
  // Kunci scrollbar komputer sejak awal halaman dimuat
  document.body.style.overflow = 'hidden'
  await nextTick()

  // Inisialisasi Audio kustom kamu
  const introAudio = new Audio('/voice/mikovoice.mp3') 
  introAudio.volume = 0.6 

  const tl = gsap.timeline({
    onComplete: () => {
      document.body.style.overflow = 'auto' // Kembalikan scrollbar portfolio
      isVisible.value = false
    }
  })

  // Membuat partikel vortex secara dinamis
  const particles = []
  for (let i = 0; i < PARTICLE_COUNT; i++) {
    const p = document.createElement('div')
    p.className = 'vortex-particle'
    vortexRef.value.appendChild(p)
    particles.push(p)

    gsap.set(p, {
      x: gsap.utils.random(-800, 800),
      y: gsap.utils.random(-600, 600),
      z: gsap.utils.random(-1000, -200),
      opacity: 0,
      scale: gsap.utils.random(0.5, 1.5)
    })
  }

  gsap.set([nameRef.value, subRef.value], { opacity: 0, filter: 'blur(15px)', scale: 0.9 })

  // Jalannya Animasi GSAP otomatis saat komponen terpasang (Mounted)
  tl.to(particles, {
    opacity: 0.8,
    x: 0,
    y: 0,
    z: 0,
    duration: 1.8,
    stagger: { amount: 1, from: "random" },
    ease: "power2.inOut",
    rotation: gsap.utils.random(-720, 720),
    onStart: () => {
      // Audio otomatis dicoba putar langsung di sini
      introAudio.play().catch(err => {
        console.log("Catatan: Autoplay audio otomatis diblokir sistem browser sebelum ada interaksi pengguna.", err)
      })
    }
  })
  .to(particles, {
    opacity: 1,
    scale: 2,
    x: (i) => gsap.utils.random(-150, 150),
    y: (i) => gsap.utils.random(-100, 100),
    z: 100,
    duration: 0.8,
    ease: "back.out(1.4)",
    stagger: 0.005,
    delay: -0.2
  })
  .to([nameRef.value, subRef.value], {
    opacity: 1,
    filter: 'blur(0px)',
    scale: 1,
    duration: 0.8,
    ease: "power3.out",
    stagger: 0.2
  }, "-=0.6")
  .to('.intro-content', {
    opacity: 0,
    scale: 0.98,
    filter: 'blur(8px)',
    duration: 0.6,
    ease: 'power2.in',
    delay: 1
  })
  .to(introRef.value, {
    yPercent: -100,
    duration: 1.2,
    ease: 'power4.inOut'
  }, '-=0.1')
})
</script>

<style scoped>
.intro-overlay {
  position: fixed;
  inset: 0;
  background: #000000; 
  z-index: 999999; 
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  perspective: 1000px; 
}

.intro-content {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.particle-vortex {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}

.particle-vortex :deep(.vortex-particle) {
  width: 3px;
  height: 3px;
  background-color: #ffffff;
  border-radius: 50%;
  position: absolute;
  box-shadow: 0 0 5px rgba(255, 255, 255, 0.4);
}

.text-display {
  position: relative;
  z-index: 10;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.intro-name {
  font-size: clamp(38px, 6vw, 68px);
  font-weight: 900;
  color: #ffffff;
  letter-spacing: 0.15em;
  line-height: 1;
}

.intro-sub {
  font-size: 12px;
  font-weight: 700;
  color: #a1a1aa; 
  letter-spacing: 0.4em;
  text-transform: uppercase;
}

@media (max-width: 768px) {
  .particle-vortex :deep(.vortex-particle) {
    width: 2px; 
    height: 2px;
  }
}
</style>