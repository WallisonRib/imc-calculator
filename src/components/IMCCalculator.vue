<template>
  <div class="bmi-calculator">
    <div class="input-group">
      <label for="weight">Peso (kg):</label>
      <input type="number" id="weight" v-model.number="weight" maxlength="3" oninput="javascript: if (this.value.length > this.maxLength) this.value = this.value.slice(0, this.maxLength);" placeholder="0" />
    </div>
    <div class="input-group">
      <label for="height">Altura (cm):</label>
      <input type="number" id="height" v-model.number="height" maxlength="3" oninput="javascript: if (this.value.length > this.maxLength) this.value = this.value.slice(0, this.maxLength);" placeholder="0" />
    </div>
    <div class="buttons">
      <button @click="calculateBmi">Calcular</button>
      <button @click="clearAll" class="clear-button">Limpar</button>
    </div>
    <transition name="fade">
      <div v-if="bmi" class="result">
        <h2>Seu IMC é: {{ bmi }}</h2>
        <h3>Categoria: {{ category }}</h3>
      </div>
    </transition>
  </div>
</template>

<script>
export default {
  data() {
    return {
      weight: null,
      height: null,
      bmi: 0,
      category: "",
    };
  },
  methods: {
    calculateBmi() {
      if (this.height > 0) {
        const heightInMeters = this.height / 100;
        this.bmi = (this.weight / (heightInMeters * heightInMeters)).toFixed(2);
        this.setCategory();
      }
    },
    setCategory() {
      if (this.bmi < 18.5) {
        this.category = "Abaixo do peso";
      } else if (this.bmi < 25) {
        this.category = "Peso normal";
      } else if (this.bmi < 30) {
        this.category = "Sobrepeso";
      } else {
        this.category = "Obesidade";
      }
    },
    clearAll() {
      this.weight = null;
      this.height = null;
      this.bmi = 0;
      this.category = "";
    },
  },
};
</script>

<style scoped>
.bmi-calculator {
  display: flex;
  flex-direction: column;
  align-items: center;
  max-width: 400px;
  margin: 0 auto;
  padding: 2rem;
  background: var(--color-background-soft);
  border-radius: 1rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.input-group {
  width: 100%;
  margin-bottom: 1.5rem;
  text-align: left;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: var(--color-text);
}

input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  box-sizing: border-box;
  transition: border-color 0.3s ease;
  background-color: var(--color-background);
  color: var(--color-text);
}

input:focus {
  outline: none;
  border-color: #42b983;
}

.buttons {
  display: flex;
  gap: 1rem;
}

button {
  padding: 0.75rem 1.5rem;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 0.5rem;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

button:hover {
  background-color: #36a476;
}

.clear-button {
  background-color: #e57373;
}

.clear-button:hover {
  background-color: #ef5350;
}

.result {
  margin-top: 1.5rem;
  padding: 1rem;
  width: 100%;
  background: var(--color-background-mute);
  border-radius: 1rem;
}

.result h2 {
  margin: 0;
  font-size: 1.5rem;
  color: var(--color-heading);
}

.result h3 {
  margin: 0.5rem 0 0;
  font-size: 1.1rem;
  font-weight: 500;
  color: var(--color-text);
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to /* .fade-leave-active below version 2.1.8 */ {
  opacity: 0;
}
</style>
