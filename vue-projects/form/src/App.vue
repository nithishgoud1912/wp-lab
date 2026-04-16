<script setup>
  import { ref, computed } from 'vue';

const name = ref('');
const age = ref('');
const department = ref('');
const showOutput = ref(false);

const outputMessage = computed(() => {
  if (name.value && age.value && department.value) {
    return `${name.value} is ${age.value} year old and belongs to the ${department.value} department.`;
  } else {
    return '';
  }
});

const handleSubmit = () => {
  if (name.value && age.value && department.value) {
    showOutput.value = true;
  } else {
    alert('Please fill in all fields');
  }
};
</script>

<template>
  <h1>Form</h1>
  <form @submit.prevent="handleSubmit">
    <label for="fullName">Full Name:</label>
    <input type="text" id="name" v-model="name" placeholder="Enter your name:">
    <label for="Age">Age :</label>
    <input type="number" id="age" v-model="age" placeholder="Enter your age">
    <label for="Dept">Department</label>
    <select name="Dept" id="dept" v-model="department">
      <option value="CSE">CSE</option>
      <option value="ECE">ECE</option>
      <option value="IT">IT</option>
      <option value="Civil">Civil</option>
    </select>
    <button type="submit">Submit</button>
    <p v-if="showOutput">{{ outputMessage }}</p>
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