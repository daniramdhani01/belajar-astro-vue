<script setup>
import { ref, computed } from 'vue';

const formData = ref({
  name: '',
  email: '',
  password: '',
  phone: '',
  terms: false
});

const errors = ref({});
const isSubmitting = ref(false);
const submitMessage = ref('');

// Real-time validation
const validateEmail = computed(() => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return formData.value.email ? emailRegex.test(formData.value.email) : null;
});

const validatePassword = computed(() => {
  return formData.value.password.length >= 8;
});

const isFormValid = computed(() => {
  return formData.value.name &&
         validateEmail.value === true &&
         validatePassword.value &&
         formData.value.terms;
});

const handleSubmit = async () => {
  errors.value = {};
  
  // Validasi
  if (!formData.value.name) {
    errors.value.name = 'Nama harus diisi';
  }
  if (!validateEmail.value) {
    errors.value.email = 'Email tidak valid';
  }
  if (!validatePassword.value) {
    errors.value.password = 'Password minimal 8 karakter';
  }
  if (!formData.value.terms) {
    errors.value.terms = 'Anda harus menyetujui syarat dan ketentuan';
  }

  if (Object.keys(errors.value).length > 0) {
    return;
  }

  isSubmitting.value = true;
  
  // Simulasi API call
  try {
    await new Promise(resolve => setTimeout(resolve, 1500));
    
    submitMessage.value = `✅ Pendaftaran berhasil! Selamat datang, ${formData.value.name}!`;
    
    // Reset form
    formData.value = {
      name: '',
      email: '',
      password: '',
      phone: '',
      terms: false
    };
  } catch (error) {
    submitMessage.value = '❌ Terjadi kesalahan. Silakan coba lagi.';
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<template>
  <div class="container">
    <h1>📝 Form Pendaftaran (Vue + JavaScript)</h1>
    
    <div class="info-box warning">
      <h3>⚠️ Tentang Form Ini:</h3>
      <ul>
        <li>❌ <strong>~76 KB JavaScript</strong> dikirim ke browser</li>
        <li>✅ Real-time validation</li>
        <li>✅ Tidak perlu refresh halaman</li>
        <li>✅ Loading state & animasi</li>
        <li>❌ Tidak bekerja jika JavaScript dimatikan</li>
      </ul>
    </div>

    <div v-if="submitMessage" :class="submitMessage.includes('✅') ? 'success-message' : 'error-message'">
      {{ submitMessage }}
    </div>

    <form @submit.prevent="handleSubmit" class="registration-form">
      <div class="form-group">
        <label for="name-vue">Nama Lengkap</label>
        <input 
          type="text" 
          id="name-vue" 
          v-model="formData.name"
          :class="{ 'error': errors.name }"
          placeholder="Masukkan nama lengkap"
        />
        <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
      </div>

      <div class="form-group">
        <label for="email-vue">Email</label>
        <input 
          type="email" 
          id="email-vue" 
          v-model="formData.email"
          :class="{ 
            'error': errors.email || validateEmail === false,
            'success': validateEmail === true
          }"
          placeholder="nama@email.com"
        />
        <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
        <span v-else-if="validateEmail === true" class="success-text">✓ Email valid</span>
      </div>

      <div class="form-group">
        <label for="password-vue">Password</label>
        <input 
          type="password" 
          id="password-vue" 
          v-model="formData.password"
          :class="{ 
            'error': errors.password || (formData.password && !validatePassword),
            'success': validatePassword
          }"
          placeholder="Minimal 8 karakter"
        />
        <span v-if="errors.password" class="error-text">{{ errors.password }}</span>
        <span v-else-if="formData.password" :class="validatePassword ? 'success-text' : 'error-text'">
          {{ formData.password.length }}/8 karakter
        </span>
      </div>

      <div class="form-group">
        <label for="phone-vue">Nomor Telepon (Opsional)</label>
        <input 
          type="tel" 
          id="phone-vue" 
          v-model="formData.phone"
          placeholder="08xx-xxxx-xxxx"
        />
      </div>

      <div class="form-group checkbox-group">
        <label>
          <input type="checkbox" v-model="formData.terms" />
          Saya setuju dengan syarat dan ketentuan
        </label>
        <span v-if="errors.terms" class="error-text">{{ errors.terms }}</span>
      </div>

      <button 
        type="submit" 
        class="submit-btn"
        :disabled="!isFormValid || isSubmitting"
      >
        <span v-if="isSubmitting">⏳ Memproses...</span>
        <span v-else>Daftar Sekarang</span>
      </button>
    </form>

    <div class="note">
      <p><strong>💡 Catatan:</strong></p>
      <p>Form ini menggunakan Vue dengan <code>client:load</code>. JavaScript dijalankan di browser untuk validasi real-time.</p>
      <p>Trade-off: UX lebih baik, tapi ukuran bundle lebih besar.</p>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
}

h1 {
  color: #1e293b;
  margin-bottom: 1.5rem;
  font-size: 2rem;
}

.info-box {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  color: white;
  padding: 1.5rem;
  border-radius: 12px;
  margin-bottom: 2rem;
}

.info-box h3 {
  margin-top: 0;
  margin-bottom: 1rem;
}

.info-box ul {
  margin: 0;
  padding-left: 1.5rem;
}

.info-box li {
  margin-bottom: 0.5rem;
}

.success-message,
.error-message {
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  font-weight: 500;
  animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.success-message {
  background: #d1fae5;
  color: #065f46;
  border: 2px solid #10b981;
}

.error-message {
  background: #fee2e2;
  color: #991b1b;
  border: 2px solid #ef4444;
}

.registration-form {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #334155;
}

input[type="text"],
input[type="email"],
input[type="password"],
input[type="tel"] {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.2s;
}

input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

input.error {
  border-color: #ef4444;
}

input.success {
  border-color: #10b981;
}

.error-text {
  display: block;
  color: #ef4444;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.success-text {
  display: block;
  color: #10b981;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  font-weight: normal;
}

.checkbox-group input[type="checkbox"] {
  margin-right: 0.5rem;
  width: auto;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
}

.submit-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.note {
  margin-top: 2rem;
  padding: 1rem;
  background: #fef3c7;
  border-left: 4px solid #f59e0b;
  border-radius: 4px;
}

.note p {
  margin: 0.5rem 0;
}

code {
  background: #1e293b;
  color: #10b981;
  padding: 0.2rem 0.4rem;
  border-radius: 4px;
  font-size: 0.9em;
}
</style>
