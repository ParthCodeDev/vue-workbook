<script setup lang="ts">
import { ref } from 'vue'
const email = ref('')
const password = ref('')
const username = ref('')

const submitHandler = (e: Event) => {
  e.preventDefault()
  console.log('email: ', email.value)
  console.log('password: ', password.value)
  console.log('username: ', username.value)
}
</script>

<template>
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
</template>

<style scoped>
.form-group {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
}
</style>
