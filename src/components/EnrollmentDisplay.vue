<script setup>
defineProps([
  'name',
  'studentId',
  'email',
  'course',
  'yearLevel',
  'enrollmentConfirmation',
  'reasonForEnrollment'
])
</script>

<template>
  <div>
    <h2>Enrollment Information</h2>

    <p>
      <strong>Student Name:</strong>
      {{ name }}
    </p>

    <p>
      <strong>Student ID:</strong>
      {{ studentId }}
    </p>

    <p>
      <strong>Email:</strong>
      {{ email }}
    </p>

    <p>
      <strong>Course:</strong>
      {{ course }}
    </p>

    <p>
      <strong>Year Level:</strong>
      {{ yearLevel }}
    </p>

    <p>
      <strong>Enrollment Confirmation:</strong>
      {{ confirmation ? 'Yes' : 'No' }}
    </p>

    <p>
      <strong>Reason:</strong>
      {{ reason }}
    </p>
  </div>
</template>