<script setup>
import { useCounterStore } from '@/stores/counter'
const counterStore = useCounterStore()
</script>

<template>
  <div class="about">
    <h1>This is an about page</h1>
    <p>{{ counterStore.count }}</p>
    <button @click="counterStore.increment">Increase</button>
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
p {
  margin: 20px;
  font-size: 50px;
}
</style>
