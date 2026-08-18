<script setup>
import { reactive } from 'vue'
import EnrollmentForm from './components/EnrollmentForm.vue'
import EnrollmentDisplay from './components/EnrollmentDisplay.vue'

const enrollment = reactive({
  name: '',
  studentId: '',
  email: '',
  course: '',
  yearLevel: '',
  confirmation: false,
  reason: ''
})

const receiveData = (data) => {
  enrollment.name = data.name
  enrollment.studentId = data.studentId
  enrollment.email = data.email
  enrollment.course = data.course
  enrollment.yearLevel = data.yearLevel
  enrollment.confirmation = data.confirmation
  enrollment.reason = data.reason
}
</script>

<template>
  <div>
    <EnrollmentForm
      @enrollment-submitted="receiveData"
    />

    <EnrollmentDisplay
      v-if="enrollment.name"
      :name="enrollment.name"
      :studentId="enrollment.studentId"
      :email="enrollment.email"
      :course="enrollment.course"
      :yearLevel="enrollment.yearLevel"
      :confirmation="enrollment.confirmation"
      :reason="enrollment.reason"
    />
  </div>
</template>