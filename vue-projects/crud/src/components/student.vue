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

const refresh = async () => {
    students.value = await getStudents();
};
defineExpose({ refresh });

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