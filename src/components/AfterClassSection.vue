<template>
  <section id="after-class" class="after-class section">
    <div class="container">
      <div class="section-header after-fade">
        <p class="section-label">After Class</p>
        <h2 class="section-title">Belajar <em>Golang</em></h2>
      </div>

      <div class="activity-grid">
        <div class="activity-card after-item">
          <div class="card-img-wrapper">
            <img src="/public/kegiatan1.jpeg" alt="Sintaks Dasar Go" class="activity-img" />
          </div>
          <div class="card-text">
            <h3>Sintaks Dasar Go</h3>
            <p>Belajar cara menulis program Go pertama, memahami struktur kode, variabel, tipe data seperti int, string, dan bool, serta cara mencetak output ke layar.</p>
          </div>
        </div>

        <div class="activity-card after-item">
          <div class="card-img-wrapper">
            <img src="/public/kegiatan2.jpeg" alt="Kondisi dan Perulangan" class="activity-img" />
          </div>
          <div class="card-text">
            <h3>Kondisi & Perulangan</h3>
            <p>Memahami penggunaan if-else untuk percabangan logika, serta for loop sebagai satu-satunya cara perulangan di Go yang simpel namun powerful.</p>
          </div>
        </div>

        <div class="activity-card after-item">
          <div class="card-img-wrapper">
            <img src="/public/kegiatan3.jpeg" alt="Fungsi dan Package" class="activity-img" />
          </div>
          <div class="card-text">
            <h3>Fungsi & Package</h3>
            <p>Belajar cara membuat fungsi, mengirim parameter, mengembalikan nilai, serta mengenal package bawaan Go seperti fmt dan math untuk keperluan sehari-hari.</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: '#after-class',
      start: 'top 75%',
    }
  })

  tl.fromTo('.after-fade', 
    { opacity: 0, y: 30, filter: 'blur(8px)' },
    { opacity: 1, y: 0, filter: 'blur(0px)', duration: 0.8, stagger: 0.2, ease: 'power3.out' }
  )
  .fromTo('.after-item',
    { opacity: 0, y: 50 },
    { opacity: 1, y: 0, duration: 0.8, stagger: 0.2, ease: 'back.out(1.2)' },
    '-=0.4'
  )
})
</script>

<style scoped>
.after-fade, .after-item {
  opacity: 0;
  will-change: transform, opacity, filter;
}

.after-class {
  padding: 120px 24px;
  background-color: #000000;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}

.section-header {
  margin-bottom: 60px;
}

.section-label {
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: #ffffff;
  margin-bottom: 12px;
  opacity: 0.5;
}

.section-title {
  font-size: clamp(32px, 4vw, 48px);
  font-weight: 800;
  line-height: 1.2;
  color: #ffffff;
  margin: 0;
}

.section-title em {
  font-style: normal;
  background: linear-gradient(135deg, #ffffff, #a1a1aa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.activity-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 32px;
}

.activity-card {
  background-color: #141414;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  overflow: hidden;
  transition: transform 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
  display: flex;
  flex-direction: column;
}

.activity-card:hover {
  transform: translateY(-8px);
  border-color: #ffffff;
  box-shadow: 0 15px 30px rgba(255, 255, 255, 0.05);
}

.card-img-wrapper {
  width: 100%;
  height: 220px;
  overflow: hidden;
  background-color: #000;
}

.activity-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.activity-card:hover .activity-img {
  transform: scale(1.08);
}

.card-text {
  padding: 24px;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card-text h3 {
  font-size: 20px;
  font-weight: 700;
  color: #ffffff;
}

.card-text p {
  font-size: 15px;
  line-height: 1.7;
  color: #a1a1aa;
}

@media (max-width: 768px) {
  .after-class { padding: 80px 24px; }
  .section-header { margin-bottom: 40px; }
  .activity-grid { gap: 24px; }
}
</style>