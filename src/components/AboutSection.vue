<template>
  <section id="about" class="about section">
    <div class="tech-lines" aria-hidden="true">
      <div class="line"></div>
      <div class="line"></div>
    </div>

    <div class="container">
      <div class="section-label">About me</div>
      <div class="about-grid">
        <div class="about-text">
          <h2 class="section-title">
            Tentang Saya<br />
            <em class="title-sub">Sedikit perkenalan tentang siapa saya.</em>
          </h2>
          <p class="para-animate">
            Saya adalah <strong>Miko Wahyu Andrianto</strong>, seorang siswa dari
            <br />
             <a 
              href="https://www.google.com/maps/search/SMK+Taruna+Bhakti+Depok" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="school-link"
              title="Lihat lokasi sekolah di Google Maps"
            >
              <strong>SMK Taruna Bhakti 📍</strong>
            </a> 
            yang saat ini sedang menempuh pendidikan di 
            <strong>Pengembangan Perangkat Lunak Dan Gim (PPLG)</strong>.
          </p>
          <p class="para-animate">
            Sebagai seorang pelajar, saya adalah pribadi yang memiliki rasa ingin tahu yang tinggi, senang mempelajari hal-hal baru, dan selalu bersemangat untuk berkembang. Melalui perjalanan pendidikan saya sejauh ini, 
            saya terus mengasah kemampuan diri agar menjadi individu yang adaptif, komunikatif, memiliki perhatian terhadap detail, serta siap untuk berkolaborasi dengan baik di dalam tim.
          </p>
        </div>

        <div class="about-images">
          <div class="about-bg-glow" aria-hidden="true"></div>

          <div class="img-wrapper card-1">
            <div class="card-glow"></div>
            <img src="/public/smk.jpg" alt="Aktivitas Miko 1" class="about-img" />
          </div>
          <div class="img-wrapper card-2">
            <div class="card-glow"></div>
            <img src="/public/pplg.jpeg" alt="Aktivitas Miko 2" class="about-img" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue'
import { gsap } from 'gsap'

onMounted(() => {
  const mm = gsap.matchMedia()

  // 1. ANIMASI UNTUK DESKTOP
  mm.add("(min-width: 769px)", () => {
    const tl = gsap.timeline({ defaults: { ease: 'power4.out', duration: 1.2 } })

    tl.fromTo('.line', 
      { scaleX: 0, opacity: 0 }, 
      { scaleX: 1, opacity: 0.1, stagger: 0.2, duration: 1.5 }
    )
    .fromTo('.section-label', 
      { opacity: 0, x: -40, filter: 'blur(4px)' }, 
      { opacity: 0.9, x: 0, filter: 'blur(0px)' }, 
      '-=1.2'
    )
    .fromTo('.section-title', 
      { opacity: 0, y: 30, scale: 0.95 }, 
      { opacity: 1, y: 0, scale: 1, ease: 'back.out(1.2)' }, 
      '-=1'
    )
    .fromTo('.para-animate', 
      { opacity: 0, y: 25, filter: 'blur(8px)' }, 
      { opacity: 1, y: 0, filter: 'blur(0px)', stagger: 0.15 }, 
      '-=0.8'
    )
    .fromTo('.card-1', 
      { opacity: 0, x: 60, y: 40, rotation: 15, scale: 0.7 }, 
      { opacity: 1, x: 0, y: 0, rotation: 6, scale: 1, ease: 'back.out(1.6)' }, 
      '-=1'
    )
    .fromTo('.card-2', 
      { opacity: 0, x: 100, y: -40, rotation: -15, scale: 0.7 }, 
      { opacity: 1, x: 0, y: 0, rotation: -6, scale: 1, ease: 'back.out(1.6)' }, 
      '-=1.2'
    )

    gsap.to('.card-1', {
      y: -14, rotation: 4, duration: 3.8, ease: 'sine.inOut', yoyo: true, repeat: -1
    })
    gsap.to('.card-2', {
      x: -12, y: 10, rotation: -4, duration: 4.2, ease: 'sine.inOut', yoyo: true, repeat: -1, delay: 0.4
    })
  })

  // 2. ANIMASI UNTUK MOBILE & TABLET
  mm.add("(max-width: 768px)", () => {
    const tl = gsap.timeline({ defaults: { ease: 'power3.out', duration: 1 } })

    tl.fromTo('.section-label, .section-title, .para-animate', 
      { opacity: 0, y: 20 }, 
      { opacity: 1, y: 0, stagger: 0.15 }
    )
    .fromTo('.img-wrapper', 
      { opacity: 0, y: 30 }, 
      { opacity: 1, y: 0, stagger: 0.2, ease: 'back.out(1.2)' },
      '-=0.5'
    )
  })
})
</script>

<style scoped>
.section-label, .section-title, .para-animate, .img-wrapper, .line {
  opacity: 0;
  will-change: transform, opacity, filter;
}

.about { 
  padding: 120px 60px; 
  position: relative;
  background-color: #000000; 
  overflow: hidden;
}

.tech-lines {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-around;
  pointer-events: none;
  z-index: 1;
}

.line {
  width: 100%;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.15), transparent); 
  transform-origin: left;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.section-label {
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: #ffffff; 
  margin-bottom: 20px;
  text-shadow: 0 0 8px rgba(255, 255, 255, 0.2);
}

.section-title {
  font-size: clamp(32px, 4.5vw, 56px);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: #ffffff;
  margin-bottom: 32px;
}

.title-sub {
  font-style: normal;
  font-size: 0.5em;
  display: block;
  margin-top: 8px;
  background: linear-gradient(135deg, #ffffff, #a1a1aa); 
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 500;
}

.about-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 80px;
  align-items: center; 
}

.about-text p {
  font-size: 16px;
  line-height: 1.8;
  color: #a1a1aa; 
  margin-bottom: 20px;
}

.about-text strong { 
  color: #ffffff; 
  font-weight: 600; 
  border-bottom: 1px dashed rgba(255, 255, 255, 0.4); 
  transition: all 0.3s ease;
}

.school-link {
  text-decoration: none;
  display: inline-block;
  transition: transform 0.2s ease;
}

.school-link:hover {
  transform: translateY(-2px); 
}

.school-link:hover strong {
  border-bottom: 1px solid #ffffff; 
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.5); 
}

.about-images {
  display: flex;
  flex-direction: column;
  position: relative;
  height: 450px;
  justify-content: center;
}

.about-bg-glow {
  position: absolute;
  width: 350px;
  height: 350px;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.08) 0%, transparent 70%);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
  z-index: 0;
}

.img-wrapper {
  max-width: 260px;
  width: 100%;
  position: absolute;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.08); 
  border-radius: 24px;
  background: #141414; 
  box-shadow: 0 30px 60px rgba(0,0,0,0.8);
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

.card-1 { left: 5%; top: 10%; z-index: 2; }
.card-2 { left: 35%; top: 35%; z-index: 1; }

.card-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(255,255,255,0.1) 0%, transparent 80%); 
  opacity: 0;
  transition: opacity 0.4s ease;
  pointer-events: none;
  z-index: 2;
}

.img-wrapper:hover {
  border-color: #ffffff; 
  box-shadow: 0 30px 70px rgba(255, 255, 255, 0.15); 
  z-index: 5;
}

.img-wrapper:hover .card-glow { opacity: 1; }

.about-img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover; 
  display: block;
  transition: transform 0.6s cubic-bezier(0.165, 0.84, 0.44, 1);
}

.img-wrapper:hover .about-img {
  transform: scale(1.08);
}

@media (max-width: 900px) {
  .about { padding: 80px 30px; }
  .about-grid { gap: 50px; }
}

@media (max-width: 768px) {
  .about-grid { 
    grid-template-columns: 1fr;
    gap: 40px; 
  }

  .about-images {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    height: auto;
    padding: 20px 0;
  }

  .img-wrapper {
    position: relative;
    left: 0 !important;
    top: 0 !important;
    max-width: 100%;
    margin: 0;
  }
  
  .about-bg-glow { 
    width: 100%; 
    height: 100%; 
    border-radius: 50%;
  }
}

@media (max-width: 480px) {
  .about { padding: 60px 20px; }
  
  .about-text p { font-size: 15px; }

  .about-images {
    grid-template-columns: 1fr;
    max-width: 300px;
    margin: 0 auto;
  }
}
</style>