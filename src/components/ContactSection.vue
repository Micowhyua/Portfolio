<template>
  <section id="contact" class="contact section" ref="contactSection">
    <div class="container">
      <div class="section-label contact-fade">Hubungi Saya</div>
      <h2 class="section-title contact-fade">Mari <em>berkolaborasi</em></h2>

      <div class="contact-grid">
        <div class="contact-info">
          <p class="contact-intro contact-fade">
            Saat ini saya sangat terbuka untuk peluang baru. Jika Anda memiliki rencana proyek, 
            pertanyaan teknis, atau sekadar ingin menyapa — kotak masuk saya selalu terbuka lebar.
          </p>

          <div class="contact-links">
            <a 
              href="https://mail.google.com/mail/?view=cm&fs=1&to=mikowahyuandrianto@gmail.com&su=Halo,%20saya%20ingin%20bertanya" 
              target="_blank"
              rel="noopener noreferrer"
              class="contact-item animate-item"
              @mousemove="moveItem"
              @mouseleave="resetItem"
            >
              <span class="contact-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
              </span>
              <div>
                <span class="contact-item-label">Email</span>
                <span class="contact-item-value">mikowahyuandrianto@gmail.com</span>
              </div>
            </a>

            <a 
              href="https://instagram.com/andriantomico" 
              target="_blank" 
              rel="noopener noreferrer"
              class="contact-item animate-item"
              @mousemove="moveItem"
              @mouseleave="resetItem"
            >
              <span class="contact-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
              </span>
              <div>
                <span class="contact-item-label">Instagram</span>
                <span class="contact-item-value">@andriantomico</span>
              </div>
            </a>

            <a 
              href="https://github.com/Micowhyua" 
              target="_blank" 
              rel="noopener noreferrer"
              class="contact-item animate-item"
              @mousemove="moveItem"
              @mouseleave="resetItem"
            >
              <span class="contact-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 22v-4a4.8 4.8 0 0 0-1-3.2c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/><path d="M9 18c-4.51 2-5-2-7-2"/></svg>
              </span>
              <div>
                <span class="contact-item-label">GitHub</span>
                <span class="contact-item-value">github.com/Micowhyua</span>
              </div>
            </a>

            <a 
              href="https://www.google.com/maps/search/?api=1&query=Depok,Indonesia" 
              target="_blank"
              rel="noopener noreferrer"
              class="contact-item animate-item"
              @mousemove="moveItem"
              @mouseleave="resetItem"
            >
              <span class="contact-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg>
              </span>
              <div>
                <span class="contact-item-label">Lokasi</span>
                <span class="contact-item-value">Depok, Indonesia 🇮🇩</span>
              </div>
            </a>
          </div>
        </div>

        <div class="contact-cta animate-cta">
          <div class="cta-card">
            <div class="cta-icon">✉️</div>
            <h3>Siap untuk memulai?</h3>
            <p>Kirimkan pesan Anda lewat email dan saya akan membalasnya sesegera mungkin.</p>
            
            <a 
              href="https://mail.google.com/mail/?view=cm&fs=1&to=mikowahyuandrianto@gmail.com&su=Halo,%20saya%20ingin%20bertanya" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="btn-primary"
            >
              Kirim Email
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="m9 18 6-6-6-6"/></svg>
            </a>

            <a 
              href="/CV_Miko_Wahyu_Andrianto.pdf" 
              download="CV_Miko_Wahyu_Andrianto.pdf"
              class="btn-secondary"
            >
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>
              Download CV
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)
const contactSection = ref(null)

function moveItem(e) {
  const item = e.currentTarget
  const rect = item.getBoundingClientRect()
  const x = e.clientX - rect.left - rect.width / 2
  const y = e.clientY - rect.top - rect.height / 2
  gsap.to(item, {
    x: x * 0.15,
    y: y * 0.25,
    duration: 0.3,
    ease: 'power2.out'
  })
}

function resetItem(e) {
  gsap.to(e.currentTarget, {
    x: 0,
    y: 0,
    duration: 0.6,
    ease: 'power3.out'
  })
}

onMounted(() => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: contactSection.value,
      start: 'top 75%',
    }
  })

  tl.fromTo('.contact-fade', 
    { opacity: 0, y: 30, filter: 'blur(8px)' },
    { opacity: 1, y: 0, filter: 'blur(0px)', duration: 0.8, stagger: 0.15, ease: 'power3.out' }
  )
  .fromTo('.animate-item',
    { opacity: 0, x: -40, filter: 'blur(4px)' },
    { opacity: 1, x: 0, filter: 'blur(0px)', duration: 0.6, stagger: 0.1, ease: 'back.out(1.2)' },
    '-=0.5'
  )
  .fromTo('.animate-cta',
    { opacity: 0, scale: 0.9, y: 40 },
    { opacity: 1, scale: 1, y: 0, duration: 0.8, ease: 'back.out(1.4)' },
    '-=0.6'
  )
})
</script>

<style scoped>
.contact-fade, .animate-item, .animate-cta {
  opacity: 0;
  will-change: transform, opacity, filter;
}

.contact { 
  padding: 120px 60px 140px; 
  background: #000000; 
}

.container { max-width: 1100px; margin: 0 auto; }

.section-label {
  font-size: 12px; 
  font-weight: 600; 
  text-transform: uppercase;
  letter-spacing: 0.12em; 
  color: #ffffff; 
  margin-bottom: 20px; 
  opacity: 0.85;
}

.section-title {
  font-size: clamp(32px, 4vw, 52px); 
  font-weight: 800; 
  line-height: 1.1;
  letter-spacing: -0.02em; 
  color: #ffffff; 
  margin-bottom: 52px;
}

.section-title em {
  font-style: normal;
  background: linear-gradient(135deg, #ffffff, #a1a1aa); 
  -webkit-background-clip: text; 
  -webkit-text-fill-color: transparent; 
  background-clip: text;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.contact-intro {
  font-size: 15px; 
  line-height: 1.8; 
  color: #a1a1aa; 
  margin-bottom: 32px; 
  max-width: 420px;
}

.contact-links { display: flex; flex-direction: column; gap: 14px; }

.contact-item {
  display: flex; 
  align-items: center; 
  gap: 14px;
  padding: 14px 16px;
  background: #141414; 
  border: 1px solid rgba(255, 255, 255, 0.06); 
  border-radius: 16px; 
  text-decoration: none;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.contact-item:hover {
  border-color: #ffffff; 
  box-shadow: 0 10px 25px rgba(255, 255, 255, 0.08);
}

.contact-icon {
  width: 38px; 
  height: 38px; 
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.05); 
  border: 1px solid rgba(255, 255, 255, 0.1); 
  display: flex; 
  align-items: center; 
  justify-content: center;
  color: #ffffff; 
  flex-shrink: 0;
}

.contact-item > div { display: flex; flex-direction: column; gap: 2px; }

.contact-item-label {
  font-size: 11px; 
  font-weight: 600; 
  text-transform: uppercase;
  letter-spacing: 0.08em; 
  color: #71717a; 
}

.contact-item-value { 
  font-size: 14px; 
  font-weight: 500; 
  color: #e4e4e7; 
}

.cta-card {
  background: #141414; 
  border: 1px solid rgba(255, 255, 255, 0.06); 
  border-radius: 24px;
  padding: 40px 32px;
  text-align: center;
  display: flex; 
  flex-direction: column; 
  align-items: center; 
  gap: 14px;
}

.cta-icon { font-size: 40px; }

.cta-card h3 {
  font-size: 22px; 
  font-weight: 700; 
  color: #ffffff;
  letter-spacing: -0.01em;
}

.cta-card p {
  font-size: 14px; 
  line-height: 1.7; 
  color: #a1a1aa; 
  max-width: 280px;
}

.btn-primary {
  display: inline-flex; 
  align-items: center; 
  gap: 6px;
  background: #ffffff; 
  color: #000000;
  padding: 12px 24px; 
  border-radius: 12px;
  text-decoration: none; 
  font-size: 14px; 
  font-weight: 600;
  transition: background 0.3s ease, transform 0.3s ease, box-shadow 0.3s ease;
  margin-top: 6px;
  width: 100%;
  justify-content: center;
}

.btn-primary:hover {
  background: #e4e4e7;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(255, 255, 255, 0.15); 
}

.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  width: 100%;
  background: transparent;
  color: #ffffff;
  padding: 12px 24px;
  border-radius: 12px;
  text-decoration: none;
  font-size: 14px;
  font-weight: 600;
  border: 1px solid rgba(255, 255, 255, 0.15);
  transition: border-color 0.3s ease, background 0.3s ease, transform 0.3s ease;
}

.btn-secondary:hover {
  border-color: #ffffff;
  background: rgba(255, 255, 255, 0.05);
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .contact { padding: 80px 24px 100px; }
  .contact-grid { grid-template-columns: 1fr; gap: 40px; }
  .contact-intro { max-width: 100%; }
  .animate-item { transform: none !important; }
}
</style>
