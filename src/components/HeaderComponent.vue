<template>
    <header class="header">
      <h1>🎓 Student Info App</h1>
      <nav>
        <router-link to="/">Home</router-link>
        <router-link to="/students">Students</router-link>
      </nav>
    </header>
  </template>
  
  <style scoped>
  .header {
    background: linear-gradient(to right, #4e73df, #1cc88a);
    padding: 20px;
    color: white;
    text-align: center;
  }
  
  nav {
    margin-top: 10px;
  }
  
  nav a {
    margin: 0 15px;
    color: white;
    text-decoration: none;
    font-weight: bold;
  }
  
  nav a.router-link-active {
    text-decoration: underline;
  }
  </style>
  