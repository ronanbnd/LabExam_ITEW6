<template>
    <div class="container">
      <h2>Add Student</h2>
  
      <div class="form">
        <input v-model="name" placeholder="Student Name" />
        <input v-model="course" placeholder="Course" />
        <input v-model="year" placeholder="Year" />
        <button @click="addStudent">Add Student</button>
      </div>
  
      <h2>Student List</h2>
  
      <StudentComponent
        v-for="(student, index) in students"
        :key="index"
        :name="student.name"
        :course="student.course"
        :year="student.year"
        @delete="removeStudent(index)"
      />
  
      <h2>API Data (JSONPlaceholder Users)</h2>
  
      <div v-if="loading">Loading data...</div>
      <div v-if="error" class="error">{{ error }}</div>
  
      <ul v-if="!loading && !error">
        <li v-for="user in users" :key="user.id">
          {{ user.name }} - {{ user.email }}
        </li>
      </ul>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted } from 'vue'
  import axios from 'axios'
  import StudentComponent from '../components/StudentComponent.vue'
  
  const name = ref('')
  const course = ref('')
  const year = ref('')
  const students = ref([])
  
  const users = ref([])
  const loading = ref(false)
  const error = ref(null)
  
  // Add Student
  function addStudent() {
    if (!name.value || !course.value || !year.value) {
      alert("Please fill all fields")
      return
    }
  
    students.value.push({
      name: name.value,
      course: course.value,
      year: year.value
    })
  
    name.value = ''
    course.value = ''
    year.value = ''
  }
  
  // Remove Student
  function removeStudent(index) {
    students.value.splice(index, 1)
  }
  
  // Fetch API
  onMounted(async () => {
    loading.value = true
    try {
      const response = await axios.get(
        'https://jsonplaceholder.typicode.com/users'
      )
      users.value = response.data
    } catch (err) {
      error.value = "Failed to fetch API data."
    } finally {
      loading.value = false
    }
  })
  </script>
  
  <style scoped>
  .container {
    padding: 30px;
    max-width: 800px;
    margin: auto;
  }
  
  .form {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
  }
  
  input {
    padding: 8px;
    border-radius: 6px;
    border: 1px solid #ccc;
  }
  
  button {
    padding: 8px 15px;
    background: #1cc88a;
    border: none;
    color: white;
    border-radius: 6px;
    cursor: pointer;
  }
  
  button:hover {
    background: #17a673;
  }
  
  .error {
    color: red;
  }
  </style>
  