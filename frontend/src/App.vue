<template>
    <div id="app">
        <Login v-if="!isLoggedIn && showLogin" @login="handleLogin" @show-register="showRegister" />
        <Register v-else-if="!isLoggedIn && !showLogin" @show-login="showLoginForm" />
        <Dashboard v-else-if="isLoggedIn && user" :user="user" @logout="handleLogout" />
    </div>
</template>
<script>
import Login from './components/Login.vue'
import Register from './components/Register.vue'
import Dashboard from './components/Dashboard.vue'

export default {
    name: 'App',
    components: {
        Login,
        Register,
        Dashboard
    },
    data() {
        return {
            isLoggedIn: false,
            showLogin: true,
            user: null
        }
    },
    mounted() {
        const token = localStorage.getItem('token')
        const userData = localStorage.getItem('user')
        if (token && userData) {
            this.isLoggedIn = true
            this.user = JSON.parse(userData)
        }
    },
    methods: {
        handleLogin({ token, user }) {
            localStorage.setItem('token', token)
            localStorage.setItem('user', JSON.stringify(user))
            this.isLoggedIn = true
            this.user = user
            this.showLogin = true
        },
        handleLogout() {
            localStorage.removeItem('token')
            localStorage.removeItem('user')
            this.isLoggedIn = false
            this.user = null
            this.showLogin = true
        },
        showRegister() {
            this.showLogin = false
        },
        showLoginForm() {
            this.showLogin = true
        }
    }
}
</script>

<style>
#app {
    font-family: Avenir, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    color: #000000;
    background-color: rgba(199, 193, 193, 0.3);
}
</style>
