<template>
  <div class="login-wrapper d-flex justify-content-center align-items-center">
    <div class="login-container text-center">

      <!-- Logo -->
      <img :src="logo" alt="Logo" class="logo" />

      <!-- Card Login -->
      <div class="card login-card shadow p-4 mt-3">
        <h4 class="fw-bold mb-3">Login Customer</h4>

        <form @submit.prevent="login">
          <div class="mb-3 text-start">
            <label class="form-label fw-semibold">Email</label>
            <input
              type="email"
              v-model="email"
              class="form-control rounded-3"
              placeholder="Masukkan email"
              required
            />
          </div>

          <div class="mb-3 text-start">
            <label class="form-label fw-semibold">Password</label>
            <input
              type="password"
              v-model="password"
              class="form-control rounded-3"
              placeholder="Masukkan password"
              required
            />
          </div>

          <button class="btn btn-primary w-100 py-2 fw-bold rounded-3" :disabled="loading">
            Login
          </button>
        </form>

        <p class="mt-3 text-muted">
          Belum punya akun?
          <router-link to="/signup" class="fw-bold text-primary text-decoration-none">
            Daftar di sini
          </router-link>
        </p>
      </div>

      <!-- Tombol di Bawah -->
      <div class="action-buttons mt-4">
        <button class="btn btn-outline-primary w-100 mb-3 py-2" @click="goToDemo">
          Jadwalkan Demo
        </button>

        <button class="btn btn-success w-100 py-2 d-flex justify-content-center align-items-center gap-2"
                @click="openWhatsApp">
          <i class="fab fa-whatsapp fs-5"></i> WhatsApp Kami
        </button>
      </div>

      <!-- QR 1 -->
      <div class="qr-box text-center mt-4 p-3 shadow-sm rounded">
        <h6 class="fw-bold mb-2">Akses Cepat ke Website Login</h6>
        <qrcode-vue :value="frontendUrl" :size="120" level="H" />
        <p class="small text-muted mt-2">{{ frontendUrl }}</p>
      </div>

      <!-- QR 2 (BARU DITAMBAH) -->
      <div class="qr-box text-center mt-3 p-3 shadow-sm rounded">
        <h6 class="fw-bold mb-2">Akses Cepat ke Culinary Foods</h6>
        <qrcode-vue :value="frontendCulinary" :size="120" level="H" />
        <p class="small text-muted mt-2">{{ frontendCulinary }}</p>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="overlay">
        <div class="spinner-border text-primary"></div>
      </div>
    </div>
  </div>
</template>

<script>
import QrcodeVue from "qrcode.vue";
import Logo from "@/assets/images/karts-foods.png";

export default {
  name: "LoginView",
  components: { QrcodeVue },
  data() {
    return {
      email: "",
      password: "",
      loading: false,
      backendUrl: "https://backend-kulineran-complited.vercel.app",
      frontendUrl: "https://cashierlogin.netlify.app",
      frontendCulinary: "https://culinaryfoods.netlify.app", // QR BARU
      logo: Logo,
    };
  },
  methods: {
    async login() {
      this.loading = true;
      try {
        const res = await fetch(`${this.backendUrl}/auth/login`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            email: this.email,
            password: this.password,
          }),
        });

        const data = await res.json();
        if (!res.ok) throw new Error(data.message || "Login gagal");

        localStorage.setItem("auth", data.access_token);
        localStorage.setItem("user", JSON.stringify(data.user));
        
        // Trigger Audio Greeting on next page
        localStorage.setItem("welcome_msg", "true");

        this.$router.push("/home");
      } catch (err) {
        alert(err.message);
      } finally {
        this.loading = false;
      }
    },
    openWhatsApp() {
      const phone = "6281234567890";
      const message = encodeURIComponent(
        "Halo! Saya tertarik untuk menjadwalkan demo aplikasi POS Anda."
      );
      window.open(`https://wa.me/${phone}?text=${message}`, "_blank");
    },
    goToDemo() {
      this.$router.push("/demo");
    },
  },
};
</script>

<style scoped>
/* Background putih bersih */
.login-wrapper {
  background: #f0f2f5;
  min-height: 100vh;
  padding: 20px;
}

/* Container tengah */
.login-container {
  max-width: 380px;
  width: 100%;
}

/* Logo */
.logo {
  width: 90px;
  height: 90px;
  object-fit: contain;
}

/* Card Login */
.login-card {
  background: white;
  border-radius: 10px;
}

/* QR Box */
.qr-box {
  background: white;
  border-radius: 10px;
}

/* Overlay Loading */
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 999;
}
</style>
