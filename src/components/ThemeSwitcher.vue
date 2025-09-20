<template>
  <button @click="toggleTheme" class="theme-switcher">
    {{ theme === 'light' ? '🌙' : '☀️' }}
  </button>
</template>

<script>
export default {
  props: {
    theme: String,
  },
  methods: {
    toggleTheme() {
      this.$emit('toggle-theme');
    },
  },
};
</script>

<style scoped>
.theme-switcher {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  margin-left: 1rem;
}
</style>
