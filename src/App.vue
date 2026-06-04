<script setup>
import { ref } from 'vue'
import Row from './components/Row.vue'
import Dicetable from './components/Dicetable.vue'

const randomDie = () => {
  return Math.ceil(Math.random() * 6)
}

const count = ref({
  1: 0,
  2: 0,
  3: 0,
  4: 0,
  5: 0,
  6: 0,
})

const rollDice = () => {
  for (let key in count.value) {
    count.value[key] = 0
  }
  for (let i = 0; i < 8; i++) {
    count.value[randomDie()]++
  }
}
</script>

<template>
  <Dicetable>
    <Row v-for="(value, key) in count" :key="key" :dieValue="Number(key)" :timesRolled="value" />
  </Dicetable>  
  <button @click="rollDice"">
    Roll Dice!
  </button>
</template>

<style scoped></style>
