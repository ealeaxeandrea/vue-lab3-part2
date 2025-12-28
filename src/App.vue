<template>
  <div id="app">
    <div class="card">
      <img alt="Vue logo" src="./assets/logo.png">
      <h1>Практична робота №3 (Частина 2)</h1>
      <div class="info">
        <p><strong>Студент:</strong> Олександра</p>
        <p><strong>Вік:</strong> 20 років</p>
        <p><strong>Університет:</strong> ВНТУ</p>
        <p><strong>Група:</strong> 1БС-22б</p>
        <p><strong>Курс:</strong> 4</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  display: flex;
  justify-content: center;
}
.card {
  border: 1px solid #ddd;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  background-color: #ffffff;
  max-width: 500px;
}
.info {
  text-align: left;
  margin-top: 20px;
  background: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
}
p {
  font-size: 18px;
  margin: 10px 0;
}
h1 {
  color: #42b983;
}
</style>