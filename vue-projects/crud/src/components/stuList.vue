<script setup>
import api from "../axios/index.js"
import { ref } from "vue"

const getStudents = async () => {
    try {
        const response = await api.get("/students");
        return response.data;
    } catch (error) {
        console.error("Error fetching students:", error);
        return [];
    }
};

const students = ref(await getStudents());

const newStudent = ref({
  name: "",
  email: "",
  course: ""
});

const addingStudent = ref(false);

const addStudent = async () => {
  try {
    if (!newStudent.value.name || !newStudent.value.email || !newStudent.value.course) {
      alert("Please fill all the fields");
      return;
    }
    await api.post("/students", newStudent.value);
    newStudent.value = { name: "", email: "", course: "" };
    students.value = await getStudents();
    addingStudent.value = false;
  } catch (error) {
    console.error("Error adding student:", error);
  }
};

const editingStudentId = ref(null);
const editFormData = ref({ name: '', email: '', course: '' });

const editStudent = (student) => {
    editingStudentId.value = student.id;
    editFormData.value = { ...student };
}

const cancelEdit = () => {
    editingStudentId.value = null;
    editFormData.value = { name: '', email: '', course: '' };
}

const saveStudent = async () => {
    try {
        const response = await api.put(`/students/${editingStudentId.value}`, editFormData.value);
        const index = students.value.findIndex(s => s.id === editingStudentId.value);
        if (index !== -1) {
            students.value[index] = response.data;
        }
        cancelEdit();
    } catch (error) {
        console.error("Error updating student:", error);
    }
}

const deleteStudent = async (student) => {
    try {
        await api.delete(`/students/${student.id}`);
        students.value = await getStudents();
    } catch (error) {
        console.error("Error deleting student:", error);
    }
}
</script>

<template>
  <button @click="addingStudent = !addingStudent">Add Student</button>

  <div v-if="addingStudent">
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

  <h1>Students List</h1>
  <ul v-if="students.length > 0">
      <li v-for="student in students" :key="student.id">
          <template v-if="editingStudentId === student.id">
              <input v-model="editFormData.name" placeholder="Name" />
              <input v-model="editFormData.email" placeholder="Email" />
              <input v-model="editFormData.course" placeholder="Course" />
              <button @click="saveStudent">Save</button>
              <button @click="cancelEdit">Cancel</button>
          </template>
          <template v-else>
              {{ student.name }} - {{ student.email }} - {{ student.course }}
              <button @click="editStudent(student)">Edit</button>
              <button @click="deleteStudent(student)">Delete</button>
          </template>
      </li>
  </ul>
  <p v-else>No students found</p>
</template>

<style></style>
