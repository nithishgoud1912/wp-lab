<script setup>
import api from "./axios/index.js"
import { ref } from "vue"
import addStu from "./components/addStu.vue";
import student from "./components/student.vue";

const addingStudent = ref(false)
const studentListRef = ref(null);

const handleStudentAdded = () => {
  if (studentListRef.value) {
    studentListRef.value.refresh();
  }
}

</script>

<template>
  <button @click="addingStudent = true">Add Student</button>
  <button>View Students</button>

  <addStu v-if="addingStudent" @studentAdded="handleStudentAdded" />
  <Suspense>
    <student ref="studentListRef" />
    <template #fallback>
      <div>Loading...</div>
    </template>
  </Suspense>
</template>

<style scoped></style>
