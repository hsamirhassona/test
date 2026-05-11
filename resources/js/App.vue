<template>
  <div class="min-h-screen bg-slate-50 text-slate-900">
    <div class="mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-8">
      <header class="mb-8">
        <p class="text-sm font-semibold uppercase tracking-[0.2em] text-teal-700">TaskFlow</p>
        <h1 class="mt-3 text-4xl font-semibold tracking-tight text-slate-900">A simple productivity dashboard for daily tasks</h1>
        <p class="mt-4 max-w-2xl text-base leading-7 text-slate-600">
          Manage priorities, schedule due dates, and monitor your progress with a mobile-friendly Vue interface.
        </p>
      </header>

      <TaskApp />
    </div>
  </div>
</template>

<script setup>
import TaskApp from './components/TaskApp.vue';
</script>
