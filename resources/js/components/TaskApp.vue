<template>
  <div class="space-y-6">
    <div v-if="status.visible" :class="statusClass" class="rounded-3xl border px-5 py-4 text-sm font-medium transition">
      {{ status.message }}
    </div>

    <section class="grid gap-6 lg:grid-cols-[1.6fr_0.9fr]">
      <div class="rounded-[32px] bg-white p-6 shadow-sm ring-1 ring-slate-200">
        <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <p class="text-sm font-semibold uppercase tracking-[0.2em] text-teal-700">My tasks</p>
            <h2 class="mt-2 text-2xl font-semibold text-slate-900">Today’s work board</h2>
            <p class="mt-2 max-w-2xl text-sm leading-6 text-slate-500">
              Add new tasks quickly, update priorities, and let the board refresh automatically when you return to the window.
            </p>
          </div>
          <div class="flex items-center gap-3">
            <div class="rounded-full bg-slate-100 px-4 py-2 text-sm font-medium text-slate-700">
              {{ filteredTasks.length }} tasks
            </div>
            <div v-if="networkError" class="flex items-center gap-2 rounded-full bg-rose-100 px-3 py-2 text-xs font-medium text-rose-700">
              <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.964-.833-2.732 0L3.732 16.5c-.77.833.192 2.5 1.732 2.5z"></path>
              </svg>
              Offline
            </div>
          </div>
        </div>

        <div class="mt-6 grid gap-6 lg:grid-cols-[1fr_0.9fr]">
          <form @submit.prevent="createTask" class="space-y-4 rounded-3xl border border-slate-200 p-5 shadow-sm">
            <div>
              <label class="mb-2 block text-sm font-medium text-slate-700">Task name</label>
              <input
                v-model="newTask.title"
                placeholder="Add a new task"
                class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                required
              />
            </div>

            <div>
              <label class="mb-2 block text-sm font-medium text-slate-700">Description</label>
              <textarea
                v-model="newTask.description"
                placeholder="Optional details"
                rows="3"
                class="w-full resize-none rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
              />
            </div>

            <div class="grid gap-4 sm:grid-cols-2">
              <div>
                <label class="mb-2 block text-sm font-medium text-slate-700">Priority</label>
                <select
                  v-model="newTask.priority"
                  class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                >
                  <option value="high">High</option>
                  <option value="medium">Medium</option>
                  <option value="low">Low</option>
                </select>
              </div>
              <div>
                <label class="mb-2 block text-sm font-medium text-slate-700">Due date</label>
                <input
                  type="date"
                  v-model="newTask.due_date"
                  class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                />
              </div>
            </div>

            <div class="flex items-center justify-between gap-3 pt-2">
              <button
                type="submit"
                :disabled="actionLoading.create"
                class="inline-flex items-center justify-center rounded-2xl bg-teal-700 px-5 py-3 text-sm font-semibold text-white transition hover:bg-teal-600 disabled:cursor-not-allowed disabled:opacity-60"
              >
                <svg v-if="actionLoading.create" class="mr-2 w-4 h-4 animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
                </svg>
                {{ actionLoading.create ? 'Creating…' : 'Create task' }}
              </button>
              <p class="text-sm text-slate-500">Toggle complete from each task card.</p>
            </div>
          </form>

          <div class="space-y-4 rounded-3xl bg-slate-950/95 p-6 text-slate-50 shadow-sm ring-1 ring-white/10">
            <div>
              <p class="text-sm uppercase tracking-[0.24em] text-teal-300">Quick summary</p>
              <h3 class="mt-3 text-xl font-semibold">Progress this week</h3>
            </div>
            <div class="rounded-3xl bg-slate-900/80 p-5">
              <div class="flex items-center justify-between text-sm text-slate-400">
                <span>Completed</span>
                <span>{{ completedCount }}/{{ tasks.length }}</span>
              </div>
              <div class="mt-3 h-3 overflow-hidden rounded-full bg-slate-800">
                <div
                  class="h-full rounded-full bg-teal-400 transition-all"
                  :style="{ width: progressPercent + '%' }"
                />
              </div>
              <p class="mt-3 text-sm text-slate-400">Priority tasks left: {{ highPriorityCount }}</p>
            </div>
            <div class="rounded-3xl border border-slate-800 bg-slate-900/80 p-4 text-sm text-slate-300">
              <p class="font-medium">Live sync</p>
              <p class="mt-2 text-slate-400">The board polls the API every 10 seconds and refreshes when the window regains focus.</p>
              <p class="mt-2 text-xs text-slate-500">{{ syncing ? 'Syncing now…' : 'Last sync: ' + formattedLastSynced }}</p>
            </div>
          </div>
        </div>
      </div>

      <div class="rounded-[32px] bg-white p-6 shadow-sm ring-1 ring-slate-200">
        <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <p class="text-sm font-semibold uppercase tracking-[0.2em] text-slate-500">Filters</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button
              v-for="option in filterOptions"
              :key="option.value"
              type="button"
              @click="filter = option.value"
              :class="filter === option.value ? 'bg-teal-700 text-white' : 'bg-slate-100 text-slate-700'
                + ' rounded-full px-4 py-2 text-sm font-medium transition hover:bg-slate-200'"
            >
              {{ option.label }}
            </button>
          </div>
        </div>

        <div class="mt-6 space-y-3 rounded-3xl border border-slate-200 bg-slate-50 p-4 text-sm text-slate-700">
          <p><span class="font-semibold">High priority:</span> Red badge for important tasks.</p>
          <p><span class="font-semibold">Due soon:</span> Scheduled tasks appear first.</p>
          <p><span class="font-semibold">Completed:</span> Mark tasks done to keep the board clean.</p>
        </div>
      </div>
    </section>

    <section class="rounded-[32px] bg-white p-6 shadow-sm ring-1 ring-slate-200">
      <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h2 class="text-2xl font-semibold text-slate-900">Task list</h2>
          <p class="text-sm text-slate-500">Review and update tasks with inline editing.</p>
        </div>
        <div class="text-sm text-slate-500">
          Updated automatically from the API.
          <span class="block text-xs text-slate-400">Last sync: {{ formattedLastSynced }}</span>
        </div>
      </div>

      <div class="mt-6 space-y-4">
        <template v-if="loading">
          <div class="space-y-4">
            <div class="h-24 rounded-3xl bg-slate-100 animate-pulse flex items-center justify-center">
              <div class="flex items-center gap-3">
                <div class="w-6 h-6 border-2 border-teal-600 border-t-transparent rounded-full animate-spin"></div>
                <span class="text-sm text-slate-600">Loading tasks...</span>
              </div>
            </div>
            <div class="h-24 rounded-3xl bg-slate-100 animate-pulse"></div>
            <div class="h-24 rounded-3xl bg-slate-100 animate-pulse"></div>
          </div>
        </template>

        <template v-else-if="error">
          <div class="rounded-3xl border border-rose-200 bg-rose-50 p-6 text-center">
            <div class="flex flex-col items-center gap-4">
              <div class="w-12 h-12 rounded-full bg-rose-100 flex items-center justify-center">
                <svg class="w-6 h-6 text-rose-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.964-.833-2.732 0L3.732 16.5c-.77.833.192 2.5 1.732 2.5z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-lg font-semibold text-rose-900">Unable to load tasks</h3>
                <p class="text-sm text-rose-700 mt-1">{{ error }}</p>
              </div>
              <button
                @click="fetchTasks({ showStatus: true })"
                class="rounded-2xl bg-rose-600 px-4 py-2 text-sm font-semibold text-white hover:bg-rose-700 transition"
              >
                Try again
              </button>
            </div>
          </div>
        </template>

        <template v-else-if="filteredTasks.length === 0">
          <div class="rounded-3xl border border-slate-200 bg-slate-50 p-8 text-center">
            <div class="flex flex-col items-center gap-4">
              <div class="w-16 h-16 rounded-full bg-slate-200 flex items-center justify-center">
                <svg class="w-8 h-8 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v10a2 2 0 002 2h8a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-lg font-semibold text-slate-900">{{ emptyStateTitle }}</h3>
                <p class="text-sm text-slate-600 mt-1">{{ emptyStateMessage }}</p>
              </div>
              <button
                v-if="filter !== 'all'"
                @click="filter = 'all'"
                class="rounded-2xl bg-teal-600 px-4 py-2 text-sm font-semibold text-white hover:bg-teal-700 transition"
              >
                Show all tasks
              </button>
            </div>
          </div>
        </template>

        <div class="space-y-4">
          <article
            v-for="task in filteredTasks"
            :key="task.id"
            class="rounded-[26px] border border-slate-200 bg-slate-50 p-5 shadow-sm transition hover:border-teal-400"
          >
            <div class="flex flex-col gap-4 lg:flex-row lg:items-start lg:justify-between">
              <div class="space-y-2">
                <div class="flex flex-wrap items-center gap-2">
                  <span
                    class="rounded-full px-3 py-1 text-xs font-semibold"
                    :class="priorityClass(task.priority)"
                  >
                    {{ task.priority }} priority
                  </span>
                  <span class="text-sm text-slate-500">Due {{ formatDate(task.due_date) }}</span>
                </div>
                <h3 class="text-xl font-semibold text-slate-900">{{ task.title }}</h3>
                <p class="text-sm leading-6 text-slate-600">{{ task.description || 'No additional details yet.' }}</p>
              </div>

              <div class="flex flex-wrap items-center gap-2 text-sm">
                <button
                  @click="toggleCompleted(task)"
                  class="rounded-full px-4 py-2 text-white"
                  :class="task.completed ? 'bg-slate-600 hover:bg-slate-700' : 'bg-teal-700 hover:bg-teal-600'"
                >
                  {{ task.completed ? 'Completed' : 'Mark done' }}
                </button>
                <button
                  @click="startEdit(task)"
                  class="rounded-full border border-slate-300 bg-white px-4 py-2 text-slate-700 transition hover:border-teal-400 hover:text-teal-700"
                >
                  Edit
                </button>
                <button
                  @click="deleteTask(task.id)"
                  class="rounded-full border border-rose-300 bg-rose-50 px-4 py-2 text-rose-700 transition hover:bg-rose-100"
                >
                  Delete
                </button>
              </div>
            </div>

            <div v-if="editingTaskId === task.id" class="mt-5 rounded-3xl border border-slate-200 bg-white p-5">
              <div class="grid gap-4 md:grid-cols-2">
                <div>
                  <label class="mb-2 block text-sm font-medium text-slate-700">Title</label>
                  <input
                    v-model="editTask.title"
                    class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                  />
                </div>
                <div>
                  <label class="mb-2 block text-sm font-medium text-slate-700">Priority</label>
                  <select
                    v-model="editTask.priority"
                    class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                  >
                    <option value="high">High</option>
                    <option value="medium">Medium</option>
                    <option value="low">Low</option>
                  </select>
                </div>
              </div>

              <div class="mt-4 grid gap-4 md:grid-cols-2">
                <div>
                  <label class="mb-2 block text-sm font-medium text-slate-700">Due date</label>
                  <input
                    type="date"
                    v-model="editTask.due_date"
                    class="w-full rounded-2xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm text-slate-900 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"
                  />
                </div>
                <div class="flex items-end gap-3">
                  <label class="flex items-center gap-3 text-sm text-slate-700">
                    <input type="checkbox" v-model="editTask.completed" class="h-4 w-4 rounded border-slate-300 text-teal-600 focus:ring-teal-500" />
                    Completed
                  </label>
                </div>
              </div>

              <div class="mt-4 flex flex-wrap gap-3">
                <button
                  @click="saveEdit(task.id)"
                  class="rounded-2xl bg-teal-700 px-5 py-3 text-sm font-semibold text-white hover:bg-teal-600"
                >
                  Save changes
                </button>
                <button
                  type="button"
                  @click="cancelEdit()"
                  class="rounded-2xl border border-slate-300 bg-white px-5 py-3 text-sm font-semibold text-slate-700 hover:border-teal-400 hover:text-teal-700"
                >
                  Cancel
                </button>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue';
import axios from 'axios';

let statusTimeout = null;
const tasks = ref([]);
const loading = ref(true);
const syncing = ref(false);
const isSubmitting = ref(false);
const error = ref('');
const networkError = ref(false);
const status = reactive({
  visible: false,
  message: '',
  type: 'success',
});
const filter = ref('all');
const editingTaskId = ref(null);
const lastSyncedAt = ref('');
const pollInterval = ref(null);
const actionLoading = reactive({
  create: false,
  edit: {},
  delete: {},
});
const newTask = reactive({
  title: '',
  description: '',
  priority: 'medium',
  due_date: '',
  completed: false,
});
const editTask = reactive({
  title: '',
  description: '',
  priority: 'medium',
  due_date: '',
  completed: false,
});

const filterOptions = [
  { value: 'all', label: 'All' },
  { value: 'active', label: 'Active' },
  { value: 'completed', label: 'Completed' },
  { value: 'high', label: 'High priority' },
];

const statusClass = computed(() => {
  return status.type === 'success'
    ? 'border-emerald-200 bg-emerald-50 text-emerald-700'
    : 'border-rose-200 bg-rose-50 text-rose-700';
});

const formattedLastSynced = computed(() => {
  if (!lastSyncedAt.value) {
    return 'never';
  }
  return new Date(lastSyncedAt.value).toLocaleTimeString([], {
    hour: '2-digit',
    minute: '2-digit',
  });
});

const emptyStateTitle = computed(() => {
  switch (filter.value) {
    case 'active':
      return 'No active tasks';
    case 'completed':
      return 'No completed tasks';
    case 'high':
      return 'No high priority tasks';
    default:
      return 'No tasks yet';
  }
});

const emptyStateMessage = computed(() => {
  switch (filter.value) {
    case 'active':
      return 'All your tasks are completed! Time to add new ones or relax.';
    case 'completed':
      return 'You haven\'t completed any tasks yet. Start marking them done!';
    case 'high':
      return 'No urgent tasks right now. Great job staying on top of priorities!';
    default:
      return 'Get started by creating your first task above.';
  }
});

const setStatus = (message, type = 'success') => {
  status.message = message;
  status.type = type;
  status.visible = true;

  if (statusTimeout) {
    clearTimeout(statusTimeout);
  }

  statusTimeout = setTimeout(() => {
    status.visible = false;
  }, 3200);
};

const refreshOnFocus = () => {
  fetchTasks({ showStatus: true });
};

const startPolling = () => {
  stopPolling();
  pollInterval.value = setInterval(() => {
    fetchTasks();
  }, 10000);
};

const stopPolling = () => {
  if (pollInterval.value) {
    clearInterval(pollInterval.value);
    pollInterval.value = null;
  }
};

const fetchTasks = async ({ showStatus = false } = {}) => {
  if (!tasks.value.length) {
    loading.value = true;
  }

  syncing.value = true;
  error.value = '';
  networkError.value = false;

  try {
    const response = await axios.get('/api/tasks');
    tasks.value = response.data.data ?? [];
    lastSyncedAt.value = new Date().toISOString();
    networkError.value = false;

    if (showStatus) {
      setStatus('Tasks synced successfully.', 'success');
    }
  } catch (err) {
    networkError.value = true;
    if (err.code === 'NETWORK_ERROR' || !navigator.onLine) {
      error.value = 'You appear to be offline. Please check your connection.';
    } else if (err.response?.status === 500) {
      error.value = 'Server error. Please try again later.';
    } else {
      error.value = 'Unable to load tasks. Please try again.';
    }

    if (showStatus) {
      setStatus('Unable to sync tasks.', 'error');
    }
  } finally {
    loading.value = false;
    syncing.value = false;
  }
};

const createTask = async () => {
  if (!newTask.title.trim()) {
    error.value = 'Enter a title for the task.';
    return;
  }

  actionLoading.create = true;
  isSubmitting.value = true;
  error.value = '';

  try {
    const response = await axios.post('/api/tasks', {
      title: newTask.title,
      description: newTask.description,
      priority: newTask.priority,
      due_date: newTask.due_date || null,
      completed: newTask.completed,
    });
    const created = response.data.data ?? response.data;
    tasks.value.unshift(created);
    lastSyncedAt.value = new Date().toISOString();
    setStatus('Task created.', 'success');

    newTask.title = '';
    newTask.description = '';
    newTask.priority = 'medium';
    newTask.due_date = '';
    newTask.completed = false;
  } catch (err) {
    error.value = 'Unable to create the task. Please try again.';
    setStatus('Create failed.', 'error');
  } finally {
    actionLoading.create = false;
    isSubmitting.value = false;
  }
};

const startEdit = (task) => {
  editingTaskId.value = task.id;
  editTask.title = task.title;
  editTask.description = task.description || '';
  editTask.priority = task.priority || 'medium';
  editTask.due_date = task.due_date || '';
  editTask.completed = task.completed;
};

const saveEdit = async (taskId) => {
  isSubmitting.value = true;
  error.value = '';

  try {
    const response = await axios.put(`/api/tasks/${taskId}`, {
      title: editTask.title,
      description: editTask.description,
      priority: editTask.priority,
      due_date: editTask.due_date || null,
      completed: editTask.completed,
    });
    const updated = response.data.data ?? response.data;
    tasks.value = tasks.value.map((task) => (task.id === taskId ? updated : task));
    editingTaskId.value = null;
    lastSyncedAt.value = new Date().toISOString();
    setStatus('Task updated.', 'success');
  } catch (err) {
    error.value = 'Unable to save changes. Please try again.';
    setStatus('Update failed.', 'error');
  } finally {
    isSubmitting.value = false;
  }
};

const cancelEdit = () => {
  editingTaskId.value = null;
};

const deleteTask = async (taskId) => {
  const confirmed = window.confirm('Delete this task?');
  if (!confirmed) {
    return;
  }

  try {
    await axios.delete(`/api/tasks/${taskId}`);
    tasks.value = tasks.value.filter((task) => task.id !== taskId);
    lastSyncedAt.value = new Date().toISOString();
    setStatus('Task deleted.', 'success');
  } catch (err) {
    error.value = 'Unable to delete the task. Please try again.';
    setStatus('Delete failed.', 'error');
  }
};

const toggleCompleted = async (task) => {
  const originalCompleted = task.completed;
  task.completed = !originalCompleted;

  try {
    await axios.put(`/api/tasks/${task.id}`, {
      title: task.title,
      description: task.description,
      priority: task.priority,
      due_date: task.due_date || null,
      completed: task.completed,
    });
    lastSyncedAt.value = new Date().toISOString();
    setStatus('Task status updated.', 'success');
  } catch (err) {
    task.completed = originalCompleted;
    error.value = 'Unable to update completion status.';
    setStatus('Update failed.', 'error');
  }
};

const filteredTasks = computed(() => {
  return tasks.value
    .filter((task) => {
      if (filter.value === 'active') {
        return !task.completed;
      }
      if (filter.value === 'completed') {
        return task.completed;
      }
      if (filter.value === 'high') {
        return task.priority === 'high';
      }
      return true;
    })
    .sort((a, b) => {
      if (a.completed !== b.completed) {
        return a.completed ? 1 : -1;
      }
      if (a.priority !== b.priority) {
        const order = { high: 0, medium: 1, low: 2 };
        return order[a.priority] - order[b.priority];
      }
      return new Date(a.due_date || '2100-01-01') - new Date(b.due_date || '2100-01-01');
    });
});

const completedCount = computed(() => tasks.value.filter((task) => task.completed).length);
const highPriorityCount = computed(() => tasks.value.filter((task) => task.priority === 'high' && !task.completed).length);
const progressPercent = computed(() => {
  if (tasks.value.length === 0) {
    return 0;
  }
  return Math.round((completedCount.value / tasks.value.length) * 100);
});

const priorityClass = (priority) => {
  if (priority === 'high') {
    return 'bg-rose-100 text-rose-700';
  }
  if (priority === 'medium') {
    return 'bg-amber-100 text-amber-700';
  }
  return 'bg-emerald-100 text-emerald-700';
};

const formatDate = (value) => {
  if (!value) {
    return 'no date';
  }
  try {
    return new Date(value).toLocaleDateString(undefined, {
      month: 'short',
      day: 'numeric',
    });
  } catch {
    return value;
  }
};

onMounted(() => {
  fetchTasks();
  startPolling();
  window.addEventListener('focus', refreshOnFocus);
});

onBeforeUnmount(() => {
  stopPolling();
  window.removeEventListener('focus', refreshOnFocus);
});
</script>
