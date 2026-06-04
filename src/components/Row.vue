<script setup>
defineProps({
  dieValue: [Number, String],
  timesRolled: [Number, String],
})
</script>

<template>
  <tr>
    <td>{{ dieValue }}</td>
    <td>{{ timesRolled }}</td>
  </tr>
</template>

<style scoped></style>
