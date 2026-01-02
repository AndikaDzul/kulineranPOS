<template>
  <div>
    <!-- NAVBAR -->
    <nav class="navbar navbar-expand-lg premium-navbar shadow-lg fixed-top">
      <div class="container">
        <!-- TOGGLER MOBILE -->
        <!-- MOBILE TOGGLER & MENU CONTAINER -->
        <div class="d-flex align-items-center">
             <button
              class="navbar-toggler custom-toggler me-2"
              type="button"
              data-bs-toggle="collapse"
              data-bs-target="#navbarContent"
              aria-controls="navbarContent"
              aria-expanded="false"
              aria-label="Toggle navigation"
            >
              <span class="navbar-toggler-icon"></span>
            </button>

            <!-- TOMBOL MENU (Gold Gradient & Pulse for 'Cool' Effect) -->
            <button class="btn btn-menu-premium me-2" @click="showGuide = true">
              <i class="bi bi-journal-text fs-4 text-dark"></i>
            </button>
        </div>

        <!-- BRAND -->
        <router-link class="navbar-brand brand-text" to="/home">
          🍽️ Kart's Foods
        </router-link>

        <!-- NAVBAR CONTENT -->
        <div class="collapse navbar-collapse" id="navbarContent">
          <!-- MENU KIRI -->
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <router-link class="nav-link premium-link" to="/home">Home</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link premium-link" to="/foods">Foods</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link premium-link" to="/drinks">Minuman</router-link>
            </li>
          </ul>

          <!-- MENU KANAN -->
          <ul class="navbar-nav ms-auto align-items-center">
            <!-- KERANJANG -->
            <li class="nav-item me-3 cart-item">
              <router-link class="nav-link premium-link position-relative d-flex align-items-center" to="/cart">
                <i class="bi bi-bag fs-5 cart-icon"></i>
                <transition name="pop">
                  <span v-if="cartCount > 0" class="badge premium-badge rounded-pill">
                    {{ cartCount }}
                  </span>
                </transition>
              </router-link>
            </li>

            <!-- DROPDOWN USER -->
            <li class="nav-item dropdown" v-if="user">
              <a
                class="nav-link dropdown-toggle premium-link"
                href="#"
                role="button"
                data-bs-toggle="dropdown"
                aria-expanded="false"
                @click.prevent
              >
                👤 {{ user.name || user.email }}
              </a>
              <ul class="dropdown-menu premium-dropdown dropdown-menu-end">
                <li><router-link class="dropdown-item premium-dropdown-item" to="/profile">👤 Profil Saya</router-link></li>
                <li><router-link class="dropdown-item premium-dropdown-item" to="/settings">⚙️ Pengaturan</router-link></li>
                <li><router-link class="dropdown-item premium-dropdown-item" to="/scan">📷 Scan Barcode</router-link></li>
                <li><router-link class="dropdown-item premium-dropdown-item" to="/order-history">📝 Riwayat Pesanan</router-link></li>

                <!-- LINK MENU MANAGEMENT -->
                <li>
                  
                </li>

                <!-- TOMBOL CHATBOT -->
                <li>
                   
                </li>

                <li><hr class="dropdown-divider" /></li>
                <li><button class="dropdown-item text-danger premium-dropdown-item" @click="logout">🚪 Logout</button></li>
              </ul>
            </li>

            <!-- LOGIN -->
            <li v-else class="nav-item">
              <router-link class="btn btn-outline-light premium-login-btn" to="/login">
                Login
              </router-link>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- Overlay loading -->
    <div v-if="loading" class="overlay">
      <div class="spinner-border text-light" role="status"></div>
    </div>

    <!-- CHATBOT MODAL -->
    <div v-if="showChatbot" class="chatbot-modal">
      <div class="chatbot-box shadow-lg">

        <!-- HEADER -->
        <div class="chatbot-header d-flex justify-content-between align-items-center">
          <strong>🤖 Kart's Bot</strong>
          <button class="btn btn-sm btn-danger" @click="showChatbot = false">X</button>
        </div>

        <!-- CHAT AREA -->
        <div class="chatbot-messages" ref="msgScroll">
          <div
            v-for="(msg, i) in messages"
            :key="i"
            :class="['chat-msg', msg.sender]"
          >
            {{ msg.text }}
          </div>
        </div>

        <!-- INPUT + TOMBOL WHATSAPP -->
        <div class="chatbot-input-area d-flex flex-column">
          <div class="d-flex">
            <input
              v-model="chatInput"
              @keyup.enter="sendMessage"
              class="form-control"
              placeholder="Ketik pesan..."
            />
            <button class="btn btn-primary ms-2" @click="sendMessage">Kirim</button>
          </div>

          <a
            v-if="messages.length"
            :href="whatsappLink"
            target="_blank"
            class="btn btn-success mt-2 w-100"
          >
            💬 Kirim ke WhatsApp
          </a>
        </div>

      </div>
    </div>

    <!-- MODAL TATA CARA MESAN (GUIDE) -->
    <div v-if="showGuide" class="guide-modal-overlay" @click.self="showGuide = false">
      <div class="guide-modal-content shadow-lg">
        <div class="guide-header">
          <div class="d-flex align-items-center">
            <h5 class="mb-0 fw-bold me-2">📖 Tata Cara Memesan</h5>
            <button class="btn btn-sm btn-light rounded-circle text-primary" @click="readGuide" title="Bacakan Tata Cara">
              🔊
            </button>
          </div>
          <button class="btn-close btn-close-white" @click="showGuide = false"></button>
        </div>
        <div class="guide-body">
          <ol class="list-group list-group-numbered list-group-flush text-start">
            <li class="list-group-item bg-transparent text-dark">Login ke akun Anda.</li>
            <li class="list-group-item bg-transparent text-dark">Pilih menu favorit di halaman <strong>Foods</strong> atau <strong>Minuman</strong>.</li>
            <li class="list-group-item bg-transparent text-dark">Klik tombol keranjang atau "Pesan" pada menu.</li>
            <li class="list-group-item bg-transparent text-dark">Buka ikon <strong>Keranjang</strong> di pojok kanan atas.</li>
            <li class="list-group-item bg-transparent text-dark">Periksa pesanan, lalu klik <strong>Checkout</strong>.</li>
            <li class="list-group-item bg-transparent text-dark">Tunggu pesanan diantar ke meja Anda! 🚀</li>
          </ol>
          <div class="mt-4 text-center">
            <p class="text-muted small">Selamat menikmati hidangan di Kart's Foods!</p>
            <button class="btn btn-primary w-100" @click="showGuide = false">Mengerti</button>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: "AppNavbar",
  data() {
    return {
      cartCount: 0,
      user: null,

      // chatbot
      loading: false,
      showChatbot: false,
      chatInput: "",
      messages: [],
      
      // Guide Modal
      showGuide: false,
    };
  },

  mounted() {
    this.checkWelcome();
  },

  created() {
    this.loadUser();
    this.updateCartCount();
    window.addEventListener("storage", this.updateCartCount);
  },

  methods: {
    loadUser() {
      const data = localStorage.getItem("user");
      if (data) this.user = JSON.parse(data);
    },

    updateCartCount() {
      const cart = JSON.parse(localStorage.getItem("cart")) || [];
      this.cartCount = cart.reduce((total, item) => total + item.jumlah, 0);
    },

    logout() {
      this.loading = true;
      setTimeout(() => {
        localStorage.removeItem("user");
        localStorage.removeItem("auth");
        localStorage.removeItem("cart");
        this.user = null;
        this.loading = false;
        this.$router.push("/login");
      }, 1000);
    },

    async sendMessage() {
      if (!this.chatInput.trim()) return;

      const question = this.chatInput;
      this.messages.push({ sender: "user", text: question });
      this.chatInput = "";

      // Simulate "typing" delay
      this.loading = true; // reusing loading state for typing indicator if desired, or just wait
      
      setTimeout(() => {
        const reply = this.generateReply(question);
        this.messages.push({ sender: "bot", text: reply });
        this.loading = false;
        
        this.$nextTick(() => {
          const container = this.$refs.msgScroll;
          if (container) container.scrollTop = container.scrollHeight;
        });
      }, 1000);
    },

    generateReply(text) {
      const lower = text.toLowerCase();
      
      // GREETINGS
      if (lower.includes("halo") || lower.includes("hai") || lower.includes("pagi") || lower.includes("sore") || lower.includes("siang") || lower.includes("malam")) {
        return "Halo kak! Selamat datang di Kart's Foods. Ada yang bisa saya bantu? Kakak bisa tanya cara pesan, menu, atau info lainnya. 😊";
      }
      
      // CARA PAKAI / CARA PESAN
      if (lower.includes("cara pakai") || lower.includes("cara pesan") || lower.includes("cara order") || lower.includes("gimana cara") || lower.includes("panduan")) {
        return "Gampang banget kak! Ikuti langkah ini ya:\n1. Login dulu akun kakak.\n2. Pilih menu di halaman 'Foods' atau 'Minuman'.\n3. Klik tombol keranjang untuk memesan.\n4. Buka keranjang di pojok kanan atas, lalu klik Checkout.\n5. Tunggu pesanan kakak diantar! 🚀";
      }

      // MENU
      if (lower.includes("menu") || lower.includes("makan") || lower.includes("minum") || lower.includes("jual apa")) {
        return "Kami punya banyak menu enak! Ada Nasi Goreng, Mie Ayam, Sate, dan aneka minuman segar. Cek lengkapnya di halaman 'Foods' ya kak! 🍔🥤";
      }
      
      // JAM BUKA
      if (lower.includes("buka") || lower.includes("jam") || lower.includes("tutup")) {
        return "Kami buka setiap hari dari jam 10.00 pagi sampai 22.00 malam kak. Jangan sampai kehabisan ya! 🕙";
      }
      
      // LOKASI
      if (lower.includes("lokasi") || lower.includes("alamat") || lower.includes("dimana") || lower.includes("tempat")) {
        return "Lokasi kami ada di Komplek Spenda. Tempatnya asik buat nongkrong lho! Yuk mampir! 📍";
      }
      
      // PEMBAYARAN
      if (lower.includes("bayar") || lower.includes("harga") || lower.includes("qris") || lower.includes("cash")) {
        return "Harga kami mulai Rp 10.000-an aja! Pembayaran bisa pakai Cash (Tunai) atau Scan QRIS saat di kasir ya kak. 💸";
      }

      // PROMO
      if (lower.includes("promo") || lower.includes("diskon") || lower.includes("murah")) {
        return "Pantau terus sosmed kami ya kak untuk info promo terbaru! Biasanya ada diskon di hari Jumat lho. 🎉";
      }

      // KONTAK / ADMIN
      if (lower.includes("admin") || lower.includes("kontak") || lower.includes("hubungi") || lower.includes("wa")) {
        return "Kakak bisa hubungi admin kami via WhatsApp di 0813-222-33928. Atau klik tombol 'Kirim ke WhatsApp' di bawah ini ya! 📞";
      }
      
      // TERIMA KASIH
      if (lower.includes("terima kasih") || lower.includes("makasih") || lower.includes("thanks")) {
        return "Sama-sama kak! Senang bisa membantu. Ditunggu pesanannya ya! 🥰";
      }

      // FALLBACK
      return "Maaf kak, saya bot otomatis jadi belum mengerti itu. 😅\nCoba tanya:\n- 'Cara pesan gimana?'\n- 'Menu apa aja?'\n- 'Buka jam berapa?'\n- 'Lokasi dimana?'";
    },

    checkWelcome() {
      const shouldWelcome = localStorage.getItem("welcome_msg");
      if (shouldWelcome) {
        // Clear flag
        localStorage.removeItem("welcome_msg");
        
        // Show Guide
        this.showGuide = true;

        // Play Audio
        this.playAudio("Selamat datang di Karts Foods");
      }
    },

    playAudio(text) {
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel(); // Stop previous
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'id-ID'; // Bahasa Indonesia
        utterance.rate = 0.9;
        window.speechSynthesis.speak(utterance);
      }
    },

    readGuide() {
      const text = "Tata Cara Memesan. Satu, Login ke akun Anda. Dua, Pilih menu favorit di halaman Foods atau Minuman. Tiga, Klik tombol keranjang atau Pesan pada menu. Empat, Buka ikon Keranjang di pojok kanan atas. Lima, Periksa pesanan, lalu klik Checkout. Enam, Tunggu pesanan diantar ke meja Anda! Selamat menikmati.";
      this.playAudio(text);
    },
  },

  computed: {
    whatsappLink() {
      const phone = "6281322233928";
      const text = this.messages
        .map(msg => `${msg.sender === "user" ? "Anda" : "Bot"}: ${msg.text}`)
        .join("%0A");
      return `https://wa.me/${phone}?text=${text}`;
    },
  },

  beforeUnmount() {
    window.removeEventListener("storage", this.updateCartCount);
  },
};
</script>

<style scoped>
/* NAVBAR PREMIUM */
.premium-navbar {
  background: rgba(20, 20, 20, 0.8);
  backdrop-filter: blur(15px);
  padding: 10px 0;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  z-index: 1000;
}

.premium-navbar .navbar-brand {
  font-weight: 800;
  font-size: 1.4rem;
  letter-spacing: 1px;
  color: #ffd700 !important;
  text-shadow: 0 0 8px rgba(255, 215, 0, 0.6);
  transition: transform 0.2s ease;
  white-space: nowrap; /* Prevent wrapping */
}
.premium-navbar .navbar-brand:hover { transform: scale(1.05); }

@media (max-width: 576px) {
  .premium-navbar .navbar-brand {
    font-size: 1.1rem; /* Smaller on mobile */
    margin-right: auto; /* Push push right items */
  }
}

.premium-link { color: #f2f2f2 !important; font-weight: 500; transition: all 0.3s ease; }
.premium-link:hover { color: #ffd700 !important; text-shadow: 0 0 8px rgba(255, 215, 0, 0.7); transform: translateY(-2px); }

.premium-badge {
  background-color: #ffd700 !important;
  color: black !important;
  font-weight: bold;
  font-size: 0.75rem;
  min-width: 18px;
  height: 18px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0 4px;
  position: absolute;
  top: -5px;
  right: -5px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.3);
  transition: transform 0.3s ease;
}

.premium-dropdown {
  background: rgba(30,30,30,0.95);
  border: 1px solid #ffd700;
  backdrop-filter: blur(5px);
  transition: all 0.3s ease;
}
.premium-dropdown-item {
  color: #f2f2f2 !important;
  transition: all 0.3s ease;
}
.premium-dropdown-item:hover {
  color: #ffd700 !important;
  background-color: rgba(255, 215, 0, 0.1);
}

.premium-login-btn {
  border-color: #ffd700 !important;
  color: #ffd700 !important;
  transition: all 0.3s ease;
}
.premium-login-btn:hover {
  background-color: #ffd700 !important;
  color: #141414 !important;
  transform: scale(1.05);
}

/* CHATBOT MODAL */
.chatbot-modal { position: fixed; bottom: 25px; right: 25px; z-index: 2000; }
.chatbot-box { width: 320px; height: 420px; background: #222; color: white; border-radius: 15px; overflow: hidden; display: flex; flex-direction: column; }
.chatbot-header { background: #ffd700; color: black; padding: 10px; }
.chatbot-messages { flex: 1; padding: 10px; overflow-y: auto; background: #333; }
.chat-msg { padding: 8px 10px; border-radius: 10px; margin-bottom: 10px; max-width: 75%; }
.chat-msg.user { background: #ffd700; color: black; align-self: flex-end; }
.chat-msg.bot { background: #444; align-self: flex-start; }
.chatbot-input-area { padding: 10px; background: #222; }

.overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  backdrop-filter: blur(3px); background: rgba(14, 92, 194, 0.5);
  z-index: 9999; display: flex; justify-content: center; align-items: center;
}

/* Custom Toggler (Gold) */
.custom-toggler {
  border-color: #ffd700 !important;
}
.custom-toggler .navbar-toggler-icon {
  background-image: url("data:image/svg+xml;charset=utf8,%3Csvg viewBox='0 0 30 30' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath stroke='rgba(255, 215, 0, 1)' stroke-width='2' stroke-linecap='round' stroke-miterlimit='10' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E") !important;
}

/* MENU BUTTON PREMIUM (Cool Gold Gradient + Pulse) */
.btn-menu-premium {
  background: linear-gradient(135deg, #FFD700 0%, #FDB931 100%);
  border: 1px solid rgba(255, 255, 255, 0.4);
  border-radius: 12px;
  padding: 8px 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(255, 215, 0, 0.4);
  animation: pulse-gold 2s infinite;
}
.btn-menu-premium:hover {
  background: linear-gradient(135deg, #ffdf33 0%, #ffc107 100%);
  transform: translateY(-2px) scale(1.05);
  box-shadow: 0 6px 20px rgba(255, 215, 0, 0.6);
}
.btn-menu-premium:active {
  transform: scale(0.95);
}

@keyframes pulse-gold {
  0% { box-shadow: 0 0 0 0 rgba(255, 215, 0, 0.7); }
  70% { box-shadow: 0 0 0 10px rgba(255, 215, 0, 0); }
  100% { box-shadow: 0 0 0 0 rgba(255, 215, 0, 0); }
}

/* GUIDE MODAL OVERLAY */
.guide-modal-overlay {
  position: fixed;
  top: 0; 
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7); /* Darker overlay */
  backdrop-filter: blur(5px);
  z-index: 2050;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px; /* Cushioning for mobile */
  animation: fadeIn 0.3s;
}

.guide-modal-content {
  background: white;
  width: 100%;
  max-width: 480px; /* Slightly tighter width */
  border-radius: 20px; /* More modern rounded */
  overflow: hidden;
  display: flex;
  flex-direction: column;
  max-height: 85vh; /* Prevent overflow on small screens */
  animation: slideUp 0.3s ease-out;
}

.guide-header {
  background: #141414; /* Dark theme header to contrast Gold actions or match theme */
  border-bottom: 3px solid #ffd700;
  color: white;
  padding: 15px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.guide-body {
  padding: 20px;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch; /* Smooth scroll mobile */
}

.guide-body li {
  font-size: 0.95rem;
  margin-bottom: 5px;
}
</style>
