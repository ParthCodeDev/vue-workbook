<script lang="ts" setup>
import { reactive } from 'vue'

interface FormItem {
  username: string
  id: string
  email: string
  address: string
  location: string
}

const reactiveForm: FormItem = reactive({
  username: '',
  id: '',
  email: '',
  address: '',
  location: '',
})
const submittedData: FormItem[] = []

const submitForm = (): void => {
  console.log('Form submitted with data:', reactiveForm)
  submittedData.push({ ...reactiveForm })
  reactiveForm.username = ''
  reactiveForm.id = ''
  reactiveForm.email = ''
  reactiveForm.address = ''
  reactiveForm.location = ''
}
</script>

<template>
  <div class="reactive-form">
    <h1>Reactive Form</h1>

    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="username">Username:</label>
        <input
          v-model="reactiveForm.username"
          type="text"
          id="username"
          placeholder="Enter username"
          required
        />
      </div>

      <div class="form-group">
        <label for="id">ID:</label>
        <input v-model="reactiveForm.id" type="number" id="id" placeholder="Enter ID" required />
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input
          v-model="reactiveForm.email"
          type="email"
          id="email"
          placeholder="Enter email"
          required
        />
      </div>

      <div class="form-group">
        <label for="address">Address:</label>
        <textarea
          v-model="reactiveForm.address"
          id="address"
          placeholder="Enter address"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="location">Location:</label>
        <input
          v-model="reactiveForm.location"
          type="text"
          id="location"
          placeholder="Enter location"
          required
        />
      </div>

      <button type="submit" class="btn-submit">Submit</button>
    </form>

    <h2>Data Table</h2>
    <table class="data-table" v-if="submittedData.length > 0">
      <thead>
        <tr>
          <th>ID</th>
          <th>Username</th>
          <th>Email</th>
          <th>Address</th>
          <th>Location</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in submittedData" :key="item.id">
          <td>{{ item?.id }}</td>
          <td>{{ item?.username }}</td>
          <td>{{ item?.email }}</td>
          <td>{{ item?.address }}</td>
          <td>{{ item?.location }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else class="no-data">No data submitted yet.</p>
  </div>
</template>

<style scoped>
.reactive-form {
  max-width: 600px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #f9f9f9;
}

h1 {
  text-align: center;
  color: #333;
}

h2 {
  color: #333;
  margin-top: 30px;
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

input,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
}

.btn-submit {
  padding: 10px 20px;
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #45a049;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

.data-table th,
.data-table td {
  padding: 12px;
  text-align: left;
  border: 1px solid black;
}

.data-table thead {
  background-color: #4caf50;
  color: black;
}

.data-table tbody tr:nth-child(even) {
  background-color: black;
}

.data-table tbody tr:hover {
  background-color: black;
}

.no-data {
  text-align: center;
  color: #555;
  margin-top: 20px;
}
</style>
