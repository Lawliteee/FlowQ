<template>
  <div class="modal" @click.self="$emit('close')">
    <div class="modal-content">
      <button class="modal-close" @click="$emit('close')">X</button>
      <h3>Регистрация аккаунта</h3>

      <form @submit.prevent="register">
        <div class="input-group">
          <input v-model="name" type="text" placeholder="Имя" class="modal-input" />
          <input v-model="email" type="email" placeholder="Email" required class="modal-input" />
          <input v-model="password" type="password" placeholder="Пароль" class="modal-input" />
        </div>

        <label class="checkbox-label">
          <input v-model="agreed" type="checkbox" class="checkbox" required />
          <span>
            Согласен с пользовательским
            <a :href="TERMS_URL" target="_blank" rel="noopener noreferrer">соглашением</a>
          </span>
        </label>
        <p v-if="errorMsg" class="error-msg">{{ errorMsg }}</p>

        <button type="submit" class="modal-btn">Зарегистрироваться</button>
      </form>

      <p class="switch-text">
        Уже есть аккаунт?
        <a href="#" @click.prevent="$emit('switch-to-login')">Войти</a>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { saveUser } from '../utils/auth.js'
import axios from 'axios'

const emit = defineEmits(['close', 'switch-to-login', 'registered'])

// Ссылка на пользовательское соглашение
const TERMS_URL = 'https://docs.google.com/document/d/1e5jkwOS0IW_izkh9axvvIiKYhkLIibIu5XZaXr6gDWY/edit?usp=sharing'

const name = ref('')
const email = ref('')
const password = ref('')
const agreed = ref(false)

const errorMsg = ref('')

async function register() {
  if (!agreed.value) {
    errorMsg.value = 'Необходимо принять пользовательское соглашение'
    return
  }
  errorMsg.value = ''
  try {
    const res = await axios.post('http://localhost:8080/api/auth/register', {
      email: email.value,
      password: password.value,
      displayName: name.value,
    })
    saveUser(res.data.user, res.data.token)
    emit('registered', res.data.user)
  } catch (err) {
    if (err.response?.status === 409) {
      errorMsg.value = 'Email уже зарегистрирован'
    } else if (err.response?.status === 400) {
      errorMsg.value = 'Пароль минимум 6 символов'
    } else {
      errorMsg.value = 'Ошибка регистрации'
    }
  }
}
</script>

<style scoped>
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
}

.modal-content {
  background: white;
  padding: 40px 30px 32px;
  border-radius: 18px;
  width: 100%;
  max-width: 380px;
  text-align: center;
  position: relative;
}

.modal-close {
  position: absolute;
  top: 14px;
  right: 18px;
  background: none;
  border: none;
  font-size: 16px;
  color: var(--text-muted);
  cursor: pointer;
  line-height: 1;
  padding: 6px 6px 4px 6px;
  border-radius: 6px;
  transition: background 0.20s;
}

.modal-close:hover {
  background: var(--divider);
}

h3 {
  font-size: 22px;
  font-weight: 400;
  color: var(--text);
  margin-bottom: 24px;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 16px;
}

.modal-input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid var(--divider);
  border-radius: 12px;
  font-family: 'Fira Sans', sans-serif;
  font-size: 15px;
  color: var(--text);
  background: #f5f5f5;
  box-sizing: border-box;
  transition: border-color 0.18s;
}

.modal-input:focus {
  outline: none;
  border-color: var(--primary);
  background: white;
}

.modal-input::placeholder {
  color: #aaa;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 22px;
  cursor: pointer;
  text-align: left;
}

.checkbox-label a {
  color: var(--primary-dark);
  text-decoration: underline;
}

.checkbox-label a:hover {
  text-decoration: none;
}

.checkbox {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  accent-color: var(--primary-dark);
  cursor: pointer;
}

.modal-btn {
  background: var(--primary-dark);
  color: white;
  border: none;
  border-radius: 12px;
  padding: 14px 0;
  font-size: 17px;
  font-weight: 700;
  width: 80%;
  font-family: 'Fira Sans', sans-serif;
  cursor: pointer;
  transition: background 0.20s;
}

.modal-btn:hover {
  background: var(--primary-hover);
}

.switch-text {
  font-size: 13px;
  color: var(--text-muted);
  margin-top: 18px;
  margin-bottom: 0;
}

.switch-text a {
  color: var(--primary-dark);
  text-decoration: none;
  font-weight: 500;
}

.switch-text a:hover {
  text-decoration: underline;
}

@media (max-width: 768px) {
  .modal {
    padding: 16px;
  }

  .modal-content {
    padding: 32px 20px 24px;
    max-height: 100%;
    overflow-y: auto;
  }

  .modal-btn {
    width: 100%;
  }
}
</style>
