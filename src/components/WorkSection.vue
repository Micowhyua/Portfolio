
<template>
  <section id="work" class="work section" ref="workSection">
    <div class="work-grid-bg" aria-hidden="true"></div>

    <div class="container">
      <div class="section-label project-fade">Karya Pilihan · Selected Work</div>
      <h2 class="section-title project-fade">
        Proyek yang Pernah Saya <em>Buat</em>
        <span class="title-en">Projects I've Built</span>
      </h2>

      <div class="projects-grid">
        <article
          v-for="(project, index) in projects"
          :key="project.id"
          class="project-card animate-card"
          tabindex="0"
          role="button"
          :aria-label="`View details for ${project.title}`"
          @click="openProject(project)"
          @keydown.enter="openProject(project)"
          @mousemove="tiltCard($event, index)"
          @mouseleave="resetTilt(index)"
          ref="cardRefs"
        >
          <div class="project-img">
            <img :src="project.image" :alt="project.title" />
            <span v-if="project.status" class="status-badge">{{ project.status }}</span>
            <div class="project-overlay">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                <circle cx="11" cy="11" r="7"/>
                <path d="m21 21-4.3-4.3"/>
              </svg>
              <span>EXPLORE DETAILS</span>
            </div>
          </div>

          <div class="project-body">
            <div class="project-tags">
              <span v-for="(tag, i) in project.tags" :key="i" class="tag">
                {{ tag }}
              </span>
            </div>

            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-desc">{{ project.desc }}</p>

            <div class="project-links">
              <a
                :href="project.github"
                class="link-btn github"
                target="_blank"
                rel="noopener noreferrer"
                @click.stop
              >
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                  <path d="M12 2C6.48 2 2 6.48 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.91-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.87 1.52 2.34 1.07 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2z"/>
                </svg>
                GitHub
              </a>
            </div>
          </div>
        </article>
      </div>
    </div>

    <Transition name="modal-hype" @enter="onModalEnter" @leave="onModalLeave">
      <div
        v-if="selectedProject"
        class="modal-overlay"
        @click.self="closeProject"
      >
        <div
          class="modal-card"
          role="dialog"
          aria-modal="true"
          :aria-label="selectedProject.title"
        >
          <button class="modal-close" @click="closeProject" aria-label="Close">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path d="M18 6 6 18"/>
              <path d="M6 6l12 12"/>
            </svg>
          </button>

          <div class="modal-header">
            <img :src="selectedProject.image" :alt="selectedProject.title" />
            <span v-if="selectedProject.status" class="status-badge">{{ selectedProject.status }}</span>
            <div class="modal-glow-layer"></div>
          </div>

          <div class="modal-body">
            <div class="project-tags">
              <span v-for="(tag, i) in selectedProject.tags" :key="i" class="tag">
                {{ tag }}
              </span>
            </div>

            <h3 class="modal-title">{{ selectedProject.title }}</h3>
            <p class="modal-desc">{{ selectedProject.longDesc }}</p>

            <ul class="modal-features">
              <li v-for="(feature, i) in selectedProject.features" :key="i" class="feature-item">
                {{ feature }}
              </li>
            </ul>

            <div class="project-links">
              <a
                :href="selectedProject.github"
                class="link-btn github"
                target="_blank"
                rel="noopener noreferrer"
              >
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                  <path d="M12 2C6.48 2 2 6.48 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.91-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.87 1.52 2.34 1.07 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2z"/>
                </svg>
                Source Code
              </a>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const workSection = ref(null)
const cardRefs = ref([])

const projects = [
  {
    id: 1,
    title: 'Tim 7 Naruto',
    desc: 'Website interaktif yang terinspirasi dari Tim 7 dalam serial Naruto, menampilkan karakter, kemampuan, dan informasi tim.',
    longDesc: 'Sebuah website bertema anime yang didedikasikan untuk Tim 7 dari Naruto, menampilkan profil karakter secara lengkap, jurus andalan, sejarah tim, serta antarmuka modern yang responsif dan menarik bagi penggemar anime.',
    features: [
      'Profil karakter Naruto, Sasuke, Sakura, dan Kakashi',
      'Menampilkan jurus dan kemampuan khas setiap karakter',
      'Desain responsif yang mendukung berbagai ukuran perangkat',
      'Animasi halus dengan tampilan bertema anime',
    ],
    tags: ['Next.js', 'Tailwind CSS'],
    image: '/images/tim7.jpg',
    github: 'https://github.com/Micowhyua/Team7',
  },
  {
    id: 2,
    title: 'Kalapedia',
    desc: 'Website e-commerce sederhana yang dibuat menggunakan HTML, Tailwind CSS, dan Flowbite.',
    longDesc: 'Kalapedia merupakan proyek website e-commerce sederhana yang dibangun menggunakan HTML, Tailwind CSS, dan Flowbite. Website ini menampilkan katalog produk, halaman detail produk, keranjang belanja, serta antarmuka yang responsif untuk memberikan pengalaman berbelanja yang nyaman.',
    features: [
      'Menampilkan daftar produk menggunakan Fake Store API',
      'Fitur keranjang belanja dengan pengaturan jumlah produk',
      'Halaman detail produk dan perhitungan total pembayaran',
      'Desain responsif menggunakan Tailwind CSS dan Flowbite',
    ],
    tags: ['HTML', 'Tailwind CSS', 'Flowbite', 'Fake Store API'],
    image: '/images/Kalapedia.jpg',
    github: 'https://github.com/Micowhyua/Kalapedia',
  },
  {
    id: 3,
    title: 'Sistem Pembayaran SPP',
    desc: 'Aplikasi pembayaran SPP berbasis web untuk mempermudah pengelolaan transaksi dan data siswa.',
    longDesc: 'Sistem Pembayaran SPP merupakan aplikasi berbasis web yang dikembangkan menggunakan Next.js dan MySQL untuk membantu sekolah dalam mengelola data siswa, mencatat transaksi pembayaran, serta memantau riwayat pembayaran secara lebih efisien dan terstruktur.',
    features: [
      'Manajemen data siswa dan data kelas',
      'Pencatatan dan pengelolaan transaksi pembayaran SPP',
      'Riwayat pembayaran setiap siswa secara lengkap',
      'Dashboard administrasi dengan tampilan yang responsif',
    ],
    tags: ['Next.js', 'MySQL'],
    image: '/images/SPP.jpg',
    github: 'https://github.com/username/sistem-spp',
  },
  {
    id: 4,
    title: 'SWASI (Suara Warga Sidamukti)',
    desc: 'Platform digital berbasis web dan mobile untuk mempermudah komunikasi serta pelaporan masyarakat secara real-time.',
    longDesc: 'SWASI (Suara Warga Sidamukti) merupakan platform multiplatform yang dikembangkan menggunakan Next.js untuk web dan React Native untuk aplikasi mobile. Sistem ini dirancang untuk mempermudah komunikasi antara masyarakat dan pemerintah desa melalui fitur pelaporan, verifikasi pengguna menggunakan OTP, serta pembaruan data secara real-time.',
    features: [
      'Verifikasi pengguna menggunakan OTP Email dan OTP WhatsApp',
      'Sinkronisasi data dan notifikasi secara real-time menggunakan WebSocket',
      'Dashboard administrasi untuk pengelolaan laporan dan data warga',
      'Mendukung platform web dan mobile dengan antarmuka yang responsif',
    ],
    tags: ['Next.js', 'React Native', 'MySQL', 'Google Cloud', 'WebSocket', 'Nodemailer', 'Fonnte'],
    image: '/images/SWASI.jpg',
    github: 'https://github.com/Micowhyua/SWASI',
  },
  {
    id: 5,
    title: 'Prediksi Penjualan (Linear Regression)',
    desc: 'Proyek data science untuk memprediksi penjualan menggunakan algoritma Linear Regression.',
    longDesc: 'Proyek ini merupakan implementasi data science untuk memprediksi penjualan berdasarkan dataset toko menggunakan metode Linear Regression. Sistem ini memproses data penjualan, melakukan training model, dan menghasilkan prediksi untuk membantu analisis tren penjualan di masa depan.',
    features: [
      'Data preprocessing dari file Excel (dataset penjualan)',
      'Training model menggunakan Linear Regression',
      'Evaluasi hasil prediksi penjualan',
      'Script Python untuk generate dan testing model',
    ],
    tags: ['Python', 'Pandas', 'Scikit-learn', 'Machine Learning'],
    image: '/images/datasains.jpg',
    github: 'https://github.com/Micowhyua/DataScience',
  },
  {
    id: 6,
    title: 'Sistem Pemesanan Makanan',
    desc: 'Aplikasi pemesanan makanan online (masih dalam tahap pengembangan).',
    longDesc: 'Sistem pemesanan makanan berbasis web yang sedang dikembangkan untuk memungkinkan pengguna melihat menu, menambahkan item ke keranjang, dan melakukan checkout. Fitur tambahan seperti manajemen pesanan dan real-time update masih dalam tahap pengembangan untuk meningkatkan pengalaman pengguna dan efisiensi sistem.',
    features: [
      'Menampilkan daftar menu makanan dan minuman',
      'Keranjang belanja (add & remove item)',
      'Proses checkout sederhana',
      'Struktur backend untuk pengelolaan data (in progress)',
      'Pengembangan fitur real-time order tracking (planned)',
    ],
    tags: ['Next.js', 'React Native', 'MySQL', 'Google Cloud', 'WebSocket', 'WebRTC', 'Nodemailer', 'Fonnte'],
    image: '/images/food-order.jpg',
    github: 'https://github.com/Micowhyua/SistemPemesananMakanan.git',
    status: 'In Progress',
  },
]

const selectedProject = ref(null)

function openProject(project) {
  selectedProject.value = project
}

function closeProject() {
  selectedProject.value = null
}

function tiltCard(e, index) {
  const card = cardRefs.value[index]
  if (!card) return
  const rect = card.getBoundingClientRect()
  const x = e.clientX - rect.left - rect.width / 2
  const y = e.clientY - rect.top - rect.height / 2

  gsap.to(card, {
    rotationX: -(y / rect.height) * 15,
    rotationY: (x / rect.width) * 15,
    transformPerspective: 800,
    ease: 'power2.out',
    duration: 0.3,
  })
}

function resetTilt(index) {
  const card = cardRefs.value[index]
  if (!card) return
  gsap.to(card, {
    rotationX: 0,
    rotationY: 0,
    ease: 'power3.out',
    duration: 0.6,
  })
}

function onModalEnter(el, done) {
  const card = el.querySelector('.modal-card')
  const items = el.querySelectorAll('.tag, .modal-title, .modal-desc, .feature-item, .link-btn')

  gsap.fromTo(el, { opacity: 0 }, { opacity: 1, duration: 0.3 })
  gsap.fromTo(
    card,
    { scale: 0.7, y: 100, rotationX: 20 },
    { scale: 1, y: 0, rotationX: 0, transformPerspective: 1000, duration: 0.6, ease: 'back.out(1.4)', onComplete: done }
  )
  gsap.fromTo(
    items,
    { opacity: 0, y: 15 },
    { opacity: 1, y: 0, stagger: 0.05, duration: 0.4, ease: 'power2.out', delay: 0.1 }
  )
}

function onModalLeave(el, done) {
  const card = el.querySelector('.modal-card')
  gsap.to(el, { opacity: 0, duration: 0.3, delay: 0.1 })
  gsap.to(card, { scale: 0.8, y: 40, opacity: 0, duration: 0.3, ease: 'power2.in', onComplete: done })
}

function handleKeydown(e) {
  if (e.key === 'Escape') closeProject()
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)

  gsap.fromTo(
    '.project-fade',
    { opacity: 0, y: 30 },
    {
      opacity: 1,
      y: 0,
      duration: 0.8,
      stagger: 0.15,
      scrollTrigger: {
        trigger: workSection.value,
        start: 'top 80%',
      },
    }
  )

  gsap.fromTo(
    '.animate-card',
    { opacity: 0, y: 60, scale: 0.9 },
    {
      opacity: 1,
      y: 0,
      scale: 1,
      duration: 0.8,
      stagger: 0.1,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: '.projects-grid',
        start: 'top 85%',
      },
    }
  )
})

onUnmounted(() => window.removeEventListener('keydown', handleKeydown))
</script>

<style scoped>
.project-fade,
.animate-card {
  opacity: 0;
  will-change: transform, opacity;
}

.work {
  padding: 120px 60px;
  background: #000000;
  position: relative;
  overflow: hidden;
}

.work-grid-bg {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.015) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.015) 1px, transparent 1px);
  background-size: 40px 40px;
  background-position: center;
  mask-image: radial-gradient(circle at center, black 40%, transparent 90%);
  pointer-events: none;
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
  opacity: 0.5;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.15);
}

.section-title {
  font-size: clamp(36px, 4.5vw, 56px);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: #fff;
  margin-bottom: 56px;
}

.section-title em {
  font-style: normal;
  background: linear-gradient(135deg, #ffffff, #a1a1aa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.title-en {
  display: block;
  font-size: 0.55em;
  font-weight: 600;
  color: #52525b;
  -webkit-text-fill-color: #52525b;
  background: none;
  margin-top: 6px;
  letter-spacing: 0;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 28px;
}

.project-card {
  background: #141414;
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 24px;
  overflow: hidden;
  cursor: pointer;
  transform-style: preserve-3d;
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
  display: flex;
  flex-direction: column;
}

.project-card:hover,
.project-card:focus-visible {
  border-color: #ffffff;
  box-shadow: 0 30px 60px rgba(255, 255, 255, 0.1);
}

.project-card:focus-visible {
  outline: 2px solid #ffffff;
  outline-offset: 4px;
}

.project-img {
  position: relative;
  height: 200px;
  overflow: hidden;
  transform: translateZ(20px);
  flex-shrink: 0;
}

.project-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.project-card:hover .project-img img {
  transform: scale(1.05);
}

.status-badge {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: rgba(234, 179, 8, 0.15);
  color: #fbbf24;
  border: 1px solid rgba(234, 179, 8, 0.3);
  padding: 4px 10px;
  border-radius: 100px;
  backdrop-filter: blur(6px);
}

.project-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(4px);
  color: #ffffff;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.15em;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.project-card:hover .project-overlay,
.project-card:focus-visible .project-overlay {
  opacity: 1;
}

.project-body {
  padding: 24px;
  transform: translateZ(10px);
  display: flex;
  flex-direction: column;
  flex: 1;
}

.project-tags {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin-bottom: 14px;
}

.tag {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.02em;
  background: rgba(255, 255, 255, 0.05);
  color: #e4e4e7;
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 4px 12px;
  border-radius: 100px;
}

.project-title {
  font-size: 20px;
  font-weight: 800;
  color: #fff;
  margin-bottom: 10px;
}

.project-desc {
  font-size: 14px;
  line-height: 1.6;
  color: #a1a1aa;
  margin-bottom: 24px;
  flex: 1;
}

.project-links {
  display: flex;
  gap: 10px;
}

.link-btn.github {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  font-weight: 700;
  background: #ffffff;
  color: #000000;
  padding: 8px 18px;
  border-radius: 10px;
  text-decoration: none;
  transition: all 0.3s ease;
}

.link-btn.github:hover {
  background: #e4e4e7;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 255, 255, 0.15);
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.9);
  backdrop-filter: blur(12px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  z-index: 100;
}

.modal-card {
  position: relative;
  width: 100%;
  max-width: 520px;
  max-height: 85vh;
  overflow-y: auto;
  background: #141414;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 32px;
  box-shadow: 0 40px 100px rgba(0, 0, 0, 0.9), 0 0 40px rgba(255, 255, 255, 0.05);
}

.modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.6);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 50%;
  cursor: pointer;
  z-index: 3;
  transition: all 0.3s ease;
}

.modal-close:hover {
  border-color: #ffffff;
  transform: rotate(90deg);
}

.modal-header {
  position: relative;
  height: 200px;
  overflow: hidden;
  border-radius: 32px 32px 0 0;
}

.modal-header img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.modal-glow-layer {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 40%, rgba(20, 20, 20, 1));
  z-index: 1;
}

.modal-body {
  padding: 10px 32px 36px;
}

.modal-title {
  font-size: 26px;
  font-weight: 900;
  color: #fff;
  margin: 6px 0 14px;
  letter-spacing: -0.01em;
}

.modal-desc {
  font-size: 14.5px;
  line-height: 1.7;
  color: #a1a1aa;
  margin-bottom: 24px;
}

.modal-features {
  list-style: none;
  padding: 0;
  margin: 0 0 32px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.modal-features li {
  position: relative;
  padding-left: 24px;
  font-size: 14px;
  line-height: 1.5;
  color: #d4d4d8;
}

.modal-features li::before {
  content: '✓';
  position: absolute;
  left: 0;
  top: 0;
  color: #ffffff;
  font-weight: 900;
}

@media (max-width: 768px) {
  .work {
    padding: 80px 24px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .modal-card {
    max-height: 90vh;
    border-radius: 24px;
  }

  .modal-header {
    border-radius: 24px 24px 0 0;
  }

  .modal-body {
    padding: 10px 24px 28px;
  }

  .project-card {
    transform: none !important;
  }
}
</style>
