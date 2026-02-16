<template>
    <div class="home">
      <div class="card">
        <h2>Welcome to the Student Info App</h2>
        <p>
          Manage student information, explore API data,
          and navigate easily using Vue Router.
        </p>
        <router-link to="/students">
          <button>Go to Students</button>
        </router-link>
      </div>
    </div>
  </template>
  
  <style scoped>
  .home {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 80vh;
  }
  
  .card {
    background: white;
    padding: 40px;
    width: 400px;
    text-align: center;
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }
  
  button {
    padding: 10px 20px;
    background: #4e73df;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 20px;
  }
  
  button:hover {
    background: #2e59d9;
  }
  </style>
  