<script setup>
import { ref, computed } from 'vue'
import TodoItem from './TodoItem.vue'

const newTodo = ref('')
const filter = ref('all')
let nextId = 0

const todos = ref([
  { id: nextId++, text: '学习 Vue 3 组合式 API', completed: true },
  { id: nextId++, text: '构建一个 Todo List 应用', completed: false },
  { id: nextId++, text: '掌握 Vue Router 和 Pinia', completed: false },
])

const filteredTodos = computed(() => {
  switch (filter.value) {
    case 'active':
      return todos.value.filter((t) => !t.completed)
    case 'completed':
      return todos.value.filter((t) => t.completed)
    default:
      return todos.value
  }
})

const stats = computed(() => {
  const total = todos.value.length
  const completed = todos.value.filter((t) => t.completed).length
  const active = total - completed
  return { total, completed, active }
})

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  todos.value.push({ id: nextId++, text, completed: false })
  newTodo.value = ''
}

function toggleTodo(id) {
  const todo = todos.value.find((t) => t.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}

function deleteTodo(id) {
  todos.value = todos.value.filter((t) => t.id !== id)
}

function clearCompleted() {
  todos.value = todos.value.filter((t) => !t.completed)
}
</script>

<template>
  <div class="todo-app">
    <header class="app-header">
      <h1>Todo List</h1>
      <p class="subtitle">用 Vue.js 构建的任务管理应用</p>
    </header>

    <!-- 输入区域 -->
    <form class="input-section" @submit.prevent="addTodo">
      <input
        v-model="newTodo"
        type="text"
        placeholder="添加新任务..."
        class="todo-input"
        autofocus
      />
      <button type="submit" class="add-btn" :disabled="!newTodo.trim()">
        添加
      </button>
    </form>

    <!-- 统计信息 -->
    <div class="stats" v-if="stats.total > 0">
      <span class="stat-item">
        <span class="stat-number">{{ stats.total }}</span> 总计
      </span>
      <span class="stat-item">
        <span class="stat-number active">{{ stats.active }}</span> 待完成
      </span>
      <span class="stat-item">
        <span class="stat-number completed">{{ stats.completed }}</span> 已完成
      </span>
    </div>

    <!-- 筛选器 -->
    <div class="filters" v-if="stats.total > 0">
      <button
        v-for="f in ['all', 'active', 'completed']"
        :key="f"
        :class="['filter-btn', { active: filter === f }]"
        @click="filter = f"
      >
        {{ { all: '全部', active: '待完成', completed: '已完成' }[f] }}
      </button>
    </div>

    <!-- Todo 列表 -->
    <TransitionGroup name="list" tag="ul" class="todo-list">
      <TodoItem
        v-for="todo in filteredTodos"
        :key="todo.id"
        :todo="todo"
        @toggle="toggleTodo"
        @delete="deleteTodo"
      />
    </TransitionGroup>

    <!-- 空状态 -->
    <div class="empty-state" v-if="filteredTodos.length === 0 && stats.total > 0">
      <p>当前筛选条件下没有任务</p>
    </div>

    <div class="empty-state" v-if="stats.total === 0">
      <p>暂无任务，添加一个开始吧！</p>
    </div>

    <!-- 底部操作 -->
    <div class="footer" v-if="stats.completed > 0">
      <button class="clear-btn" @click="clearCompleted">
        清除已完成 ({{ stats.completed }})
      </button>
    </div>
  </div>
</template>

<style scoped>
.todo-app {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.app-header {
  text-align: center;
  margin-bottom: 8px;
}

.app-header h1 {
  font-size: 32px;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 4px;
}

.subtitle {
  color: var(--text-secondary);
  font-size: 14px;
}

/* 输入区域 */
.input-section {
  display: flex;
  gap: 10px;
}

.todo-input {
  flex: 1;
  padding: 12px 16px;
  font-size: 15px;
  border: 2px solid var(--border);
  border-radius: var(--radius);
  background: var(--surface);
  color: var(--text);
  outline: none;
  transition: border-color 0.2s ease;
  font-family: var(--font);
}

.todo-input:focus {
  border-color: var(--primary);
}

.todo-input::placeholder {
  color: var(--text-secondary);
}

.add-btn {
  padding: 12px 24px;
  font-size: 15px;
  font-weight: 600;
  color: white;
  background: var(--primary);
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  transition: background 0.2s ease;
  font-family: var(--font);
  white-space: nowrap;
}

.add-btn:hover:not(:disabled) {
  background: var(--primary-hover);
}

.add-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* 统计信息 */
.stats {
  display: flex;
  gap: 16px;
  justify-content: center;
  padding: 12px;
  background: var(--surface);
  border-radius: var(--radius);
  border: 1px solid var(--border);
}

.stat-item {
  font-size: 13px;
  color: var(--text-secondary);
}

.stat-number {
  font-weight: 700;
  color: var(--text);
  font-size: 16px;
  margin-right: 4px;
}

.stat-number.active {
  color: var(--primary);
}

.stat-number.completed {
  color: var(--success);
}

/* 筛选器 */
.filters {
  display: flex;
  gap: 6px;
  justify-content: center;
}

.filter-btn {
  padding: 6px 16px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: var(--font);
}

.filter-btn:hover {
  color: var(--text);
  border-color: #cbd5e1;
}

.filter-btn.active {
  color: white;
  background: var(--primary);
  border-color: var(--primary);
}

/* Todo 列表 */
.todo-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* 列表动画 */
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.3s ease;
}

/* 空状态 */
.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-secondary);
  font-size: 14px;
}

/* 底部 */
.footer {
  display: flex;
  justify-content: center;
}

.clear-btn {
  padding: 8px 20px;
  font-size: 13px;
  font-weight: 500;
  color: var(--danger);
  background: none;
  border: 1px solid var(--danger);
  border-radius: var(--radius);
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: var(--font);
}

.clear-btn:hover {
  background: var(--danger);
  color: white;
}
</style>
