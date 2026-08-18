<script setup>
import { ref } from 'vue'

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const yearLevel = ref('')
const enrollmentConfirmation = ref(false)
const reasonForEnrollment = ref('')

const emit = defineEmits(['enrollment-submitted'])

const submitForm = () => {
  emit('enrollment-submitted', {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    yearLevel: yearLevel.value,
    confirmation: confirmation.value,
    reason: reason.value
  })
}
</script>

<template>
  <div>
    <h2>College Course Enrollment</h2>

    <form @submit.prevent="submitForm">

      <label>Student Name:</label>
      <input v-model="studentName" type="text" required>

      <br><br>

      <label>Student ID:</label>
      <input v-model="studentId" type="text" required>

      <br><br>

      <label>Email:</label>
      <input v-model="email" type="email" required>

      <br><br>

      <label>Course:</label>
      <select v-model="course" required>
        <option value="">Select Course</option>
        <option value="BSIT">BSIT</option>
        <option value="BSCS">BSCS</option>
        <option value="BSIS">BSIS</option>
      </select>

      <br><br>

      <label>Year Level:</label>
      <select v-model="yearLevel" required>
        <option value="">Select Year Level</option>
        <option value="1st Year">1st Year</option>
        <option value="2nd Year">2nd Year</option>
        <option value="3rd Year">3rd Year</option>
        <option value="4th Year">4th Year</option>
      </select>

      <br><br>

      <label>Enrollment Confirmation:</label>

      <input
        type="radio"
        v-model="confirmation"
        :value="true"
        required
      >
      Yes

      <input
        type="radio"
        v-model="confirmation"
        :value="false"
      >
      No

      <br><br>

      <label>Reason for Enrollment:</label>
      <br>

      <textarea
        v-model="reason"
        rows="4"
        required
      ></textarea>

      <br><br>

      <button type="submit">
        Submit Enrollment
      </button>

    </form>
  </div>
</template>