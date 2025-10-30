<template>
  <div id="app">
    <h1>Список дел</h1>
    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>
  </div>
</template>

<script>
import TaskItem from './components/TaskItem.vue'

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        { id: 1, title: 'Изучить Vue', text: 'Пройти основы Vue.js' },
        { id: 2, title: 'Создать приложение', text: 'Сделать приложение список дел' },
        { id: 3, title: 'Выложить на GitHub', text: 'Загрузить проект на GitHub' }
      ]
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.tasks {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
</style>