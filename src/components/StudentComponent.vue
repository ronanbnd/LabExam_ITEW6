<template>
  <div class="student-card">
    <h3>{{ name }}</h3>
    <p>Course: {{ course }}</p>
    <p>Year: {{ year }}</p>
    <button @click="removeStudent">Remove</button>
  </div>
</template>

<script setup>
const props = defineProps(['name', 'course', 'year'])
const emit = defineEmits(['delete'])

function removeStudent() {
  emit('delete')
}
</script>

<style scoped>
.student-card {
  background: white;
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
  box-shadow: 0 3px 8px rgba(0,0,0,0.08);
}

button {
  background: crimson;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 6px;
  cursor: pointer;
}
</style>
