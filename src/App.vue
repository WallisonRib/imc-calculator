<template>
  <div id="app" :class="theme">
    <div class="title-container">
      <h1>Calculadora de IMC</h1>
      <ThemeSwitcher :theme="theme" @toggle-theme="toggleTheme" />
    </div>
    <BmiCalculator />
  </div>
</template>

<script>
import BmiCalculator from "./components/IMCCalculator.vue";
import ThemeSwitcher from "./components/ThemeSwitcher.vue";

export default {
  name: "App",
  components: {
    BmiCalculator,
    ThemeSwitcher,
  },
  data() {
    return {
      theme: "light",
    };
  },
  methods: {
    toggleTheme() {
      this.theme = this.theme === "light" ? "dark" : "light";
    },
  },
};
</script>

<style>
#app {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  width: 100vw;
  background: var(--color-background);
  transition: background-color 0.5s;
}

.title-container {
  display: flex;
  align-items: center;
  margin-bottom: 1rem;
}

h1 {
  color: var(--color-heading);
  font-size: 2rem;
  font-weight: bold;
  font-family: monospace;
}
</style>