<template>
  <div class="home">
    <header class="header">
      <div class="container header-content">
        <div class="logo">
          <h1>Calcugoldator</h1>
        </div>

        <nav class="nav">
          <ul>
            <li><a href="#">Home</a></li>
            <li><a href="#" @click.prevent="logout">Logout</a></li>
          </ul>
        </nav>
      </div>
    </header>

    <main class="main-content">
      <div class="container">
        <section class="calculator-section">
          <h2>Calculate Gold Value by Karat</h2>
          <div class="card-container">
            <div v-for="karat in karats" :key="karat.value" class="card">
              <h3>{{ karat.label }}</h3>
              <form @submit.prevent="calculateGoldValue(karat.value)">
                <div class="form-group">
                  <label for="grams">Weight (grams):</label>
                  <input
                    type="number"
                    v-model="karat.grams"
                    placeholder="Enter weight in grams"
                    required
                  />
                </div>
                <div class="form-group">
                  <label for="goldRate">Gold Rate (PHP):</label>
                  <input
                    type="number"
                    v-model="karat.goldRate"
                    :placeholder="`PHP ${karat.goldRate}`"
                    disabled
                  />
                </div>
                <div class="form-group">
                  <label for="makingCharge">Making Charge (PHP):</label>
                  <input
                    type="number"
                    v-model="karat.makingCharge"
                    placeholder="Enter making charge"
                    required
                  />
                </div>
                <button type="submit" class="btn">Calculate</button>
              </form>

              <!-- Results -->
              <div v-if="karat.result !== null" class="result">
                <p><strong>Purity:</strong> {{ karat.purity.toFixed(2) }}%</p>
                <p>
                  <strong>Total Price:</strong> PHP
                  {{ karat.result.toFixed(2) }}
                </p>
              </div>
            </div>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      karats: [
        {
          label: "24 Karat",
          value: 24,
          grams: 0,
          goldRate: 9840.03,
          makingCharge: 0,
          result: null,
        },
        {
          label: "22 Karat",
          value: 22,
          grams: 0,
          goldRate: 9023.42,
          makingCharge: 0,
          result: null,
        },
        {
          label: "21 Karat",
          value: 21,
          grams: 0,
          goldRate: 8586.92,
          makingCharge: 0,
          result: null,
        },
        {
          label: "18 Karat",
          value: 18,
          grams: 0,
          goldRate: 7360.22,
          makingCharge: 0,
          result: null,
        },
        {
          label: "14 Karat",
          value: 14,
          grams: 0,
          goldRate: 5740.97,
          makingCharge: 0,
          result: null,
        },
        {
          label: "10 Karat",
          value: 10,
          grams: 0,
          goldRate: 4092.28,
          makingCharge: 0,
          result: null,
        },
        {
          label: "6 Karat",
          value: 6,
          grams: 0,
          goldRate: 2453.41,
          makingCharge: 0,
          result: null,
        },
      ],
    };
  },
  methods: {
    calculateGoldValue(karatValue) {
      const karat = this.karats.find((k) => k.value === karatValue);
      if (!karat) return;

      const vat = 0.12;
      const purity = (karat.value / 24) * 100;
      const total = karat.goldRate * karat.grams + karat.makingCharge;
      karat.result = total + total * vat;
      karat.purity = purity;
    },
    logout() {
      alert("You have been logged out.");
      this.$router.push("/");
    },
  },
};
</script>

<style scoped>
:root {
  --gold-primary: #d4af37;
  --gold-light: #f5e6a8;
  --dark-bg: #1f1f1f;
  --dark-card: #2a2a2a;
}

.header {
  background: linear-gradient(135deg, #1f1f1f, #2a2a2a);
  border-bottom: 2px solid var(--gold-primary);
  padding: 15px 0;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo h1 {
  margin: 0;
  font-size: 26px;
  color: var(--gold-primary);
  letter-spacing: 1px;
}

.nav ul {
  list-style: none;
  display: flex;
  gap: 20px;
  margin: 0;
  padding: 0;
}

.nav ul li a {
  color: #fff;
  font-weight: 600;
  position: relative;
}

.nav ul li a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -5px;
  width: 0;
  height: 2px;
  background-color: var(--gold-primary);
  transition: width 0.3s ease;
}

.nav ul li a:hover::after {
  width: 100%;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: #333;
  background-color: #f9f9f9;
}

.container {
  width: 90%;
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  background-color: #333;
  color: #fff;
  padding: 15px 0;
}

.header h1 {
  margin: 0;
  font-size: 24px;
  text-align: center;
}

.header nav ul {
  list-style: none;
  padding: 0;
  margin: 0;
  text-align: center;
}

.header nav ul li {
  display: inline-block;
  margin: 0 10px;
}

.header nav ul li a {
  color: #fff;
  text-decoration: none;
  font-weight: bold;
}

.header nav ul li a:hover {
  text-decoration: underline;
}

.main-content {
  padding: 30px 0;
}

.calculator-section {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.calculator-section h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

.card-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.card {
  background: linear-gradient(145deg, #ffffff, #f7f7f7);
  border-top: 4px solid var(--gold-primary);
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(212, 175, 55, 0.35);
}

.card h3 {
  margin-top: 0;
  color: #333;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  color: #555;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: #fff;
  color: #333;
}

input:focus {
  border-color: #888;
  outline: none;
}

.btn {
  background: linear-gradient(135deg, var(--gold-primary), #b8962e);
  color: white;
  background-color: #333;
  font-weight: bold;
  border: none;
  border-radius: 6px;
  padding: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn:hover {
  box-shadow: 0 0 12px rgba(212, 175, 55, 0.7);
}

.result {
  margin-top: 20px;
  padding: 15px;
  background-color: #e9e9e9;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.result p {
  margin: 5px 0;
  font-size: 16px;
}
</style>
