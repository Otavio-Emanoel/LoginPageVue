<template>
  <div class="login-container">
    <div class="form-wrapper">
      <h1 class="form-title">Login</h1>
      <form @submit.prevent="handleLogin" class="login-form">
        <input class="login-input" type="email" placeholder="Email" v-model="email" />
        <input class="login-input" type="password" placeholder="Senha" v-model="password" />
        <button class="login-button" type="submit">Login</button>
      </form>
      <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
      <p v-if="validLogin" class="seccess-message">{{ validLogin }}</p>
    </div>
  </div>
</template>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #181818;
}

.form-wrapper {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  border-radius: 10px;
  background-color: #f5f5f5;
}

.form-wrapper form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.login-input {  
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

.login-button {
  padding: 10px;
  border-radius: 5px;
  border: none;
  background-color: #003253;
  color: white;
  cursor: pointer;

  &:hover {
    background-color: #002147;
    transition: background-color 0.3s ease;
  }
}
</style>

<script setup lang="ts">
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const errorMessage = ref('')
const validLogin = ref('')

interface Credentials {
  email: string
  username: string
  password: string
}

const loginList: Credentials[] = [
  {
    email: 'admin@email.com',
    username: 'admin',
    password: 'admin'
  },
  {
    email: 'user@email.com',
    username: 'user',
    password: '123456'
  }
]

const handleLogin = () => {
  const user = loginList.find((user) => user.email === email.value && user.password === password.value)

  if (user) {
    errorMessage.value = ''
    validLogin.value = `Bem-vindo, ${user.username}!`
  } else {
    errorMessage.value = 'Usuário ou senha incorretos'
    validLogin.value = ''
  }
}
</script>
