<template>
  <footer class="footer-section">
    <p class="footer-eyebrow">
      Saying Thanks Worldwide
    </p>
    
    <h1 class="footer-title">
      {{ displayText }}
    </h1>

    <div class="footer-credit">
      <div class="footer-line"></div>
      <p>Designed & built by <strong>Miko Wahyu Andrianto</strong> · {{ new Date().getFullYear() }}</p>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const listTerimaKasih = [
  "Terima kasih",          // Indonesia
  "ꦦꦠꦸꦂꦤꦸꦮꦸꦤ꧀",         // Jawa
  "ᮠᮒᮥᮢ᮪ ᮔᮥᮠᮥᮔ᮪",       // Sunda
  "ᬫᬢᬸᬃ ᬲᬸᬓ᭄ᬲᬫ",       // Bali
  "Thank you",             // Inggris
  "ありがとうございます", // Jepang
  "谢谢",                  // China
  "감사합니다",            // Korea
  "ขอบคุณ",                // Thailand
  "Cảm ơn",                // Vietnam
  "អរគុណ",                 // Kamboja
  "شكرًا",                 // Arab
  "سپاسگزارم",             // Persia
  "شکریہ",                 // Urdu
  "תודה",                  // Ibrani
  "धन्यवाद",               // Hindi
  "ధన్యవాదాలు",            // Telugu
  "நன்றி",                 // Tamil
  "ধন্যবাদ",               // Bengali
  "Спасибо",               // Rusia
  "Дякую",                 // Ukraina
  "Ευχαριστώ",             // Yunani
  "Gracias",               // Spanyol
  "Merci",                 // Prancis
  "Danke",                 // Jerman
  "Grazie",                // Italia
  "Obrigado",              // Portugal
  "Tack",                  // Swedia
  "Kiitos",                // Finlandia
  "አመሰግናለሁ",             // Etiopia
  "Asante",                // Swahili
  "Ngiyabonga",            // Zulu
  "Kia ora",               // Maori
  "Mahalo"                 // Hawaii
]

const displayText = ref('')
let currentIndex = 0
let intervalId = null
let resolveGlobal = null

// Karakter acak monokrom premium untuk efek transisi siber
const randomChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789X•_/'

function scrambleTo(targetText) {
  return new Promise((resolve) => {
    if (resolveGlobal) resolveGlobal()
    resolveGlobal = resolve

    const startText = displayText.value
    const maxLength = Math.max(startText.length, targetText.length)
    let frame = 0
    const maxFrames = 24 // Diperbanyak sedikit agar efek acak hurufnya mengalir lebih halus

    function update() {
      let currentString = ''
      for (let i = 0; i < maxLength; i++) {
        if (frame >= maxFrames) {
          currentString = targetText
          break
        }

        const letterProgress = (frame / maxFrames) * targetText.length
        if (i < letterProgress) {
          currentString += targetText[i] || ''
        } else {
          currentString += randomChars[Math.floor(Math.random() * randomChars.length)]
        }
      }

      displayText.value = currentString
      frame++

      if (frame <= maxFrames) {
        requestAnimationFrame(update)
      } else {
        resolve()
      }
    }
    
    requestAnimationFrame(update)
  })
}

async function cycleLanguages() {
  currentIndex = (currentIndex + 1) % listTerimaKasih.length
  await scrambleTo(listTerimaKasih[currentIndex])
}

onMounted(() => {
  displayText.value = listTerimaKasih[0]
  
  // Jeda pergantian bahasa diperlambat menjadi 4.5 detik (4500ms) agar tidak terlalu cepat
  intervalId = setInterval(cycleLanguages, 4500)
})

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})
</script>

<style scoped>
.footer-section {
  text-align: center;
  padding: 180px 24px 60px; /* Ruang vertikal sengaja dibuat sangat luas dan megah */
  background-color: #000000; /* Hitam pekat murni tanpa gradasi */
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.footer-eyebrow {
  font-size: 12px;
  color: #3f3f46; /* Abu-abu gelap redup agar kontras fokus ke teks utama */
  text-transform: uppercase;
  letter-spacing: 0.35em;
  font-weight: 700;
  margin-bottom: 32px;
  user-select: none;
}

/* UKURAN TEKS RAKSASA & WARNA PUTIH BOLD */
.footer-title {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: clamp(44px, 10vw, 134px); /* Ukuran huruf membesar ekstrem mengikuti lebar layar */
  font-weight: 900; /* Ketebalan maksimal */
  letter-spacing: -0.04em;
  line-height: 1.1;
  color: #ffffff; /* Putih bersih murni */
  min-height: 160px;
  height: 160px; /* Dikunci agar panggung tetap stabil saat proses pengacakan huruf */
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  width: 100%;
  max-width: 1400px;
}

/* Komponen Kredit Hak Cipta Bawah */
.footer-credit {
  margin-top: 120px;
  width: 100%;
  max-width: 1100px;
  position: relative;
}

.footer-line {
  width: 100%;
  height: 1px;
  background-color: #18181b; /* Garis pembatas gelap yang sangat tipis */
  margin-bottom: 32px;
}

.footer-credit p {
  font-size: 13px;
  color: #52525b;
}

.footer-credit strong {
  color: #a1a1aa;
  font-weight: 700;
}

/* RESPONSIVE DESIGN UNTUK LAYAR MOBILE */
@media (max-width: 900px) {
  .footer-section {
    padding: 120px 24px 100px; /* Jarak bawah longgar untuk mengakomodasi navigasi dock mobile */
  }
  .footer-title {
    height: 110px;
    min-height: 110px;
  }
  .footer-credit {
    margin-top: 80px;
  }
}

@media (max-width: 480px) {
  .footer-title {
    height: 80px;
    min-height: 80px;
  }
}
</style>