<script setup>
  import { ref } from 'vue';

const name = ref('');
const age = ref('');
const department = ref('');
const outputMessage = ref('');

const handleSubmit = () => {
  const fullName = name.value.trim();
  if (!fullName || !Number.isInteger(age.value) || age.value < 1 || !department.value) {
    outputMessage.value = '';
    return;
  }
  outputMessage.value = `${fullName} is ${age.value} years old and belongs to the ${department.value} department.`;
};
</script>

<template>
  <h1>Form</h1>
  <form @submit.prevent="handleSubmit">
    <label for="name">Full Name:</label>
    <input type="text" id="name" v-model="name" required placeholder="Enter your name:">
    <label for="age">Age :</label>
    <input type="number" id="age" v-model.number="age" min="1" step="1" required placeholder="Enter your age">
    <label for="dept">Department</label>
    <select name="Dept" id="dept" v-model="department" required>
      <option value="" disabled>Select department</option>
      <option value="CSE">CSE</option>
      <option value="ECE">ECE</option>
      <option value="IT">IT</option>
      <option value="Civil">Civil</option>
    </select>
    <button type="submit">Submit</button>
    <p v-if="outputMessage">{{ outputMessage }}</p>
  </form>
</template>

<style scoped>
  form {
    display: flex;
    flex-direction: column;
    width: 50%;
    margin: 0 auto;
  }

  button {
    margin-top: 10px;
    padding: 0.5em 1em;
    background-color: #4CAF50;
    color: #fff;
    border: none;
    border-radius: 0.25em;
    cursor: pointer;
  }
</style>