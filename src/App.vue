<script setup>
import { ref } from "vue";
const showForm = ref(false);
const newMemo = ref("");
const memos = ref([]);
const errorMessage = ref("");

function addMemo() {

  if (newMemo.value.trim() === "") {
    errorMessage.value = "Memo cannot be empty!";
    setTimeout(() => {
    return;
  }

    ,memos.value.push({
    id: Date.now(),
    memo: newMemo.value,
    date: new Date().toLocaleDateString("en-US"),
    backgroundColor: getRandomColor(),
  }));
    errorMessage.value = "";
  }
  newMemo.value = "";
  showForm.value = false;
}

function getRandomColor() {
  return `{Math.floor(Math.random()*16777215).toString(16)}`;
}
</script>

<template>
  <main>
    <!-- {{ memos }} -->
    <div class="container">
      <header>
        <h1 class="header-title">memo</h1>
        <button @click="showForm = true" class="header-button">+</button>
      </header>
      <div class="card-container">
        <div
          @v-for="(memos, index) in memos"
          class="card"
          :key="memos.id"
          :style="{ backgroundColor: memos.backgroundColor }"
        >
          <p class="card-content">{{ memos.memo }}</p>
          <p class="card-date">{{ memos.date }}</p>
        </div>
      </div>
    </div>
    <div v-if="showForm" class="form-overlay">
      <div class="form-modal">
        <button @click="showForm = true" class="form-close-btn">
          &times;
        </button>
        <p v-if="errorMessage" class="form-error">{{ errorMessage }}</p>
        <textarea
          v-model="newMemo"
          name="memo"
          id="memo"
          cols="30"
          rows="10"
        ></textarea>
        <button @click="addMemo" class="form-save-btn">save</button>
      </div>
    </div>
  </main>
</template>

<style scoped>
main {
  height: 100vh;
  width: 100vw;
  background-color: #dd5110;
}

.container {
  max-width: 900px;
  padding: 10px;
  margin: 0 auto;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  /* padding: 10px; */
}

.header-title {
  font-size: 48px;
  font-weight: bold;
  margin-bottom: 25px;
  color: #07f727;
}

.header-button {
  background-color: #07f727;
  color: #080707;
  border: none;
  padding: 10px 20px;
  font-size: 24px;
  cursor: pointer;
  border-radius: 100%;
  /* transition: background-color 1s ease; */
  width: 50px;
  height: 50px;
}

.card-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  background-color: #f0f0f0;
  padding: 10px;
  border-radius: 10px;
  /* box-shadow: 0 2px 5px rgba(10, 86, 185, 0.1); */
  width: 225px;
  height: 300px;
  flex-direction: column;
  margin-bottom: 20px;
  /* display: flex; 
  justify-content: space-between; */
}

.form-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
}

.form-modal {
  width: 420px;
  background-color: white;
  border-radius: 10px;
  padding: 30px;
  position: relative;
  display: flex;
  flex-direction: column;
}

.form-save-btn {
  padding: 10px 20px;
  font-size: 20px;
  width: 100%;
  background-color: #495a7d;
  border: none;
  cursor: pointer;
  border-radius: 5px;
  margin-top: 15px;
  color: white;
}

.form-close-btn {
  position: absolute;
  top: 5px;
  right: 10px;
  width: 30px;
  height: 30px;
  background-color: transparent;
  border: none;
  font-size: 25px;
  cursor: pointer;
}

.form-error {
  color: red;
  font-size: 14px;
  margin-bottom: 10px;
}
</style>
