<template>
  <q-layout view="lHh Lpr lFf">
    <q-page-container>
      <q-page class="row no-wrap full-height">
        <!-- Left Section -->
        <div class="col-6 flex flex-center bg-white">
          <div class="login-container">
            <!-- Logo inside form -->
            <div class="text-h6 text-weight-bold q-mb-lg">TheCubeFactory</div>

            <div class="text-h4 text-weight-bold q-mb-sm">Welcome back</div>
            <div class="text-grey q-mb-lg">Please enter your details</div>

            <q-input outlined label="Email address" class="q-mb-md" />

            <q-input outlined type="password" label="Password" class="q-mb-md" />

            <div class="row items-center justify-between q-mb-md">
              <q-checkbox v-model="remember" label="Remember for 30 days" />
              <a href="#" class="text-primary">Forgot password</a>
            </div>

            <!-- Sign In Button -->
            <q-btn label="Sign in" unelevated class="full-width modern-btn q-mb-md" />

            <q-btn outline class="full-width q-mb-md google-btn">
              <q-icon
                name="img:https://cdn-icons-png.flaticon.com/512/281/281764.png"
                class="q-mr-sm"
              />
              Sign in with Google
            </q-btn>

            <div class="text-center text-grey">
              Don't have an account?
              <a href="#" class="text-primary">Sign up</a>
            </div>
          </div>
        </div>

        <!-- Right Section -->
        <div class="col-6 right-section flex flex-center">
          <div class="illustration">
            <img src="/src/assets/wallpaper-vector.jpg" />
          </div>
        </div>
      </q-page>
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'

const remember = ref(false)
</script>

<style scoped>
.login-container {
  width: 350px;
}

.right-section {
  background: linear-gradient(135deg, #7b5cff, #9b7bff);
}

.illustration img {
  max-width: 80%;
}

.text-primary {
  color: #7b5cff;
}

.modern-btn {
  background: linear-gradient(135deg, #7b5cff, #9b7bff);
  color: white;
  border-radius: 10px;
  padding: 12px;
  font-weight: 600;
  letter-spacing: 0.5px;
  transition: all 0.3s ease;
}

.modern-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(123, 92, 255, 0.3);
}

.google-btn {
  border-radius: 10px;
}
</style>
