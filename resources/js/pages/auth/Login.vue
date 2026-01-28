<script setup lang="ts">
import { Head, useForm, Link } from '@inertiajs/vue3'

const form = useForm({
  email: '',
  password: '',
  remember: false,
})

const submit = () => {
  form.post('/login')
}
</script>

<template>
  <Head title="Login" />

  <v-app theme="dark">
    <v-row class="fill-height ma-0">

      <!-- LEFT IMAGE PANEL -->
      <v-col
         cols="12"
  md="6"
  class="pa-0 d-none d-md-flex"
  style="height: 100vh"
      >
        <v-img
          src="https://ableproadmin.com/assets/images/authentication/img-auth-sideimg.jpg"
          cover
    height="100vh"
    width="100%"
    class="bg-dark"
    opacity="0.9"
        />
      </v-col>

      <!-- RIGHT FORM PANEL -->
      <v-col
        cols="12"
        md="6"
        class="d-flex align-center justify-center"
      >
        <v-card
          flat
          max-width="420"
          width="100%"
          class="pa-8 bg-surface"
        >
          <!-- LOGO -->
          <div class="text-center mb-6">
            <h2 class="text-h4 font-weight-bold text-primary">
              Able
            </h2>
          </div>

          <!-- SOCIAL LOGIN -->
          <v-btn block variant="outlined" class="mb-3">
            <v-icon start icon="mdi-facebook" />
            Sign in with Facebook
          </v-btn>

          <v-btn block variant="outlined" class="mb-3">
            <v-icon start icon="mdi-twitter" />
            Sign in with Twitter
          </v-btn>

          <v-btn block variant="outlined" class="mb-6">
            <v-icon start icon="mdi-google" />
            Sign in with Google
          </v-btn>

          <div class="text-center text-caption text-medium-emphasis mb-6">
            OR
          </div>

          <!-- LOGIN FORM -->
          <v-form @submit.prevent="submit">
            <v-text-field
              v-model="form.email"
              label="Email Address"
              type="email"
              required
              variant="outlined"
              color="primary"
              class="mb-3"
            />

            <v-text-field
              v-model="form.password"
              label="Password"
              type="password"
              required
              variant="outlined"
              color="primary"
              class="mb-2"
            />

            <div class="d-flex align-center justify-space-between mb-4">
              <v-checkbox
                v-model="form.remember"
                label="Remember me"
                density="compact"
              />

              <Link
                href="/forgot-password"
                class="text-primary text-caption"
              >
                Forgot Password?
              </Link>
            </div>

            <v-btn
              type="submit"
              color="primary"
              block
              size="large"
              :loading="form.processing"
            >
              Login
            </v-btn>
          </v-form>

          <!-- REGISTER -->
          <div class="text-center mt-6 text-caption text-medium-emphasis">
            Don’t have an account?
            <Link href="/register" class="text-primary">
              Create Account
            </Link>
          </div>
        </v-card>
      </v-col>

    </v-row>
  </v-app>
</template>
