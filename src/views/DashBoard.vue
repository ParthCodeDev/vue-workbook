<script setup lang="ts">
import { ref } from 'vue'
import BasicForm from '../components/BasicForm.vue'
import ReactiveForm from '../components/ReactiveForm.vue'

const tab1 = ref(false)
const tab2 = ref(false)

const handleTabClick = (tabName: number) => {
  console.log(`Tab ${tabName} clicked`)
  if (tabName === 1) {
    tab1.value = !tab1.value
    tab2.value = false
  } else if (tabName === 2) {
    tab2.value = !tab2.value
    tab1.value = false
  }
}
</script>

<template>
  <div>
    <h1>Welcome to th e Dashboard</h1>

    <Tab name="basic-form" @click="handleTabClick(1)" class="tab" :class="{ active: tab1 }">
      <span>Basic Form With Ref</span>
    </Tab>
    <BasicForm v-if="tab1" />
    <Tab name="basic-form" @click="handleTabClick(2)" class="tab" :class="{ active: tab2 }">
      <span>Basic Form with Reactive Data</span>
    </Tab>
    <ReactiveForm v-if="tab2" />
  </div>
</template>

<style>
h1 {
  text-align: center;
  margin-top: 2rem;
  color: yellow;
}
tab {
  display: block;
  padding: 1rem;
  margin: 1rem auto;
  width: fit-content;
  border-radius: 5px;
  cursor: pointer;
}
</style>
