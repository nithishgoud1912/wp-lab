<script setup>
import api from "../axios/index.js"
import { ref } from "vue"

const emit = defineEmits(["studentAdded"]);

const newStudent = ref({
  name: "",
  email: "",
  course: ""
});

const addStudent = async () => {
  try {
    if (!newStudent.value.name || !newStudent.value.email || !newStudent.value.course) {
      alert("Please fill all the fields");
      return;
    }
    await api.post("/students", newStudent.value);
    newStudent.value = { name: "", email: "", course: "" };
    emit("studentAdded");
  } catch (error) {
    console.error("Error adding student:", error);
  }
};

</script>


<template>
  <div>
    <form>
      <input type="text" placeholder="Name" v-model="newStudent.name" />
      <input type="email" placeholder="Email" v-model="newStudent.email" />
      <select name="course" id="course" v-model="newStudent.course">
        <option value="">Select Course</option>
        <option value="WP">Web Programming</option>
        <option value="DBMS">Database Management Systems</option>
        <option value="ToC">Theory of Computation</option>
      </select>
      <button type="submit" @click.prevent="addStudent">Add Student</button>
    </form>
  </div>
</template>