<script setup lang="ts">
import { ref } from 'vue'
const email = ref('')
const isEmailValid = ref(false)
const password = ref('')
const username = ref('')
const showData = ref(false)

// Submit handler for the form
const submitHandler = (e: Event) => {
  console.log('value', e)
  e.preventDefault()
  console.log('email: ', email.value)
  console.log('password: ', password.value)
  console.log('username: ', username.value)
  email.value = email.value.trim()
  password.value = password.value.trim()
  username.value = username.value.trim()
  console.log('showData: ', showData.value)
  showData.value = true
}
</script>

<template>
  <div class="form-container">
    <form name="email" id="emailform">
      <div class="form-group">
        <label for="email">Username</label>
        <input
          type="text"
          class="form-control"
          id="email"
          placeholder="Enter Username"
          v-model="username"
        />
      </div>
      <div class="form-group">
        <label for="email">Email address</label>
        <input
          type="email"
          class="form-control"
          id="email"
          placeholder="Enter email"
          v-model="email"
        />
        <span v-if="email && !isEmailValid">Please enter a valid email</span>
      </div>
      <div class="form-group">
        <label for="email">Password</label>
        <input
          type="password"
          class="form-control"
          id="email"
          placeholder="Enter password"
          v-model="password"
        />
      </div>
      <div>
        <button type="submit" class="btn btn-primary" @click="submitHandler">Submit</button>
      </div>
    </form>
  </div>
  {{ showData }}
  <div v-show="showData">
    <h1>Form Data</h1>
    <p>Username: {{ username }}</p>
    <p>Email: {{ email }}</p>
    <p>Password: {{ password }}</p>
  </div>
</template>

<style scoped>
form-container form {
  max-width: 400px;
  margin: 0 auto;
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 5px;
  background-color: #f9f9f9;
}
.form-group {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
}
</style>
