<template>
  <div>
    <h2>Gold Calculator</h2>
    <div>
      <label for="karat">Karat (k):</label>
      <input type="number" v-model="karat" />
    </div>
    <div>
      <label for="grams">Grams:</label>
      <input type="number" v-model="grams" />
    </div>
    <div>
      <label for="goldRate">Gold Rate (PHP):</label>
      <input type="number" v-model="goldRate" />
    </div>
    <div>
      <label for="makingCharge">Making Charge (PHP):</label>
      <input type="number" v-model="makingCharge" />
    </div>
    <button @click="calculate">Calculate</button>
    <div v-if="result">
      <p>Purity: {{ purity.toFixed(2) }}%</p>
      <p>Total Price: PHP {{ result.toFixed(2) }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      karat: 0,
      grams: 0,
      goldRate: 0,
      makingCharge: 0,
      result: null,
    };
  },
  computed: {
    purity() {
      return (this.karat / 24) * 100;
    },
  },
  methods: {
    calculate() {
      const vat = 0.12;
      const total = this.goldRate * this.grams + this.makingCharge;
      this.result = total + total * vat;
    },
  },
};
</script>
