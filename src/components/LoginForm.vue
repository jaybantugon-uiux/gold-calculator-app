<!-- filepath: /c:/gold-calculator/src/components/LoginForm.vue -->
<template>
  <div class="auth-form">
    <form @submit.prevent="handleSubmit">
      <h2>{{ isLogin ? "Login" : "Register" }}</h2>

      <!-- Name field (only for Register) -->
      <div v-if="!isLogin" class="form-group">
        <label for="name">Name:</label>
        <input
          type="text"
          id="name"
          v-model="name"
          placeholder="Enter your name"
          required
        />
      </div>

      <!-- Email field -->
      <div class="form-group">
        <label for="email">Email:</label>
        <input
          type="email"
          id="email"
          v-model="email"
          placeholder="Enter your email"
          required
        />
      </div>

      <!-- Password field -->
      <div class="form-group">
        <label for="password">Password:</label>
        <input
          type="password"
          id="password"
          v-model="password"
          placeholder="Enter your password"
          required
        />
      </div>

      <!-- Submit button -->
      <button type="submit" class="btn">
        {{ isLogin ? "Login" : "Register" }}
      </button>

      <!-- Error message -->
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

      <!-- Toggle link -->
      <p class="toggle">
        {{ isLogin ? "Don't have an account?" : "Already have an account?" }}
        <a href="#" @click.prevent="toggleForm">
          {{ isLogin ? "Register" : "Login" }}
        </a>
      </p>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isLogin: true, // Toggle between Login and Register
      name: "",
      email: "",
      password: "",
      errorMessage: "",
    };
  },
  methods: {
    toggleForm() {
      this.isLogin = !this.isLogin;
      this.errorMessage = ""; // Clear error message when switching
    },
    handleSubmit() {
      if (this.isLogin) {
        this.login();
      } else {
        this.register();
      }
    },
    login() {
      const users = JSON.parse(localStorage.getItem("users")) || [];
      const user = users.find(
        (u) => u.email === this.email && u.password === this.password
      );

      if (!user) {
        this.errorMessage = "Invalid email or password.";
        return;
      }

      alert(`Welcome back, ${user.name}!`);
      this.errorMessage = "";
      this.$router.push("/home");
    },
    register() {
      if (!this.name || !this.email || !this.password) {
        this.errorMessage = "Please fill in all fields.";
        return;
      }

      const users = JSON.parse(localStorage.getItem("users")) || [];
      const userExists = users.some((u) => u.email === this.email);

      if (userExists) {
        this.errorMessage = "Email is already registered.";
        return;
      }

      users.push({
        name: this.name,
        email: this.email,
        password: this.password,
      });
      localStorage.setItem("users", JSON.stringify(users));

      alert("Registration successful! You can now log in.");
      this.errorMessage = "";
      this.isLogin = true; // Switch to Login after successful registration
    },
  },
};
</script>

<style scoped>
/* Monochromatic greyscale theme */
.auth-form {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  font-family: Arial, sans-serif;
}

h2 {
  text-align: center;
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
  width: 100%;
  padding: 10px;
  background-color: #333;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.btn:hover {
  background-color: #555;
}

.error {
  margin-top: 10px;
  color: #d9534f;
  text-align: center;
}

.toggle {
  margin-top: 15px;
  text-align: center;
  color: #555;
}

.toggle a {
  color: #333;
  text-decoration: none;
  font-weight: bold;
}

.toggle a:hover {
  text-decoration: underline;
}
</style>
