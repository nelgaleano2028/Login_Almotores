<template>
    <div class="register-container">
        <h1>Registro de Usuario</h1>
        <form @submit.prevent="register">
            <div class="form-group">
                <label for="name">Nombre:</label>
                <input id="name" v-model="name" type="text" required />
            </div>
            <div class="form-group">
                <label for="email">Correo electrónico:</label>
                <input id="email" v-model="email" type="email" required />
            </div>
            <div class="form-group">
                <label for="password">Contraseña:</label>
                <input id="password" v-model="password" type="password" required />
            </div>
            <button type="submit" :disabled="isLoading">{{ isLoading ? 'Registrando...' : 'Registrar' }}</button>
        </form>
        <p v-if="message">{{ message }}</p>
        <button @click="$emit('show-login')" class="back-button">Volver al Login</button>
    </div>
</template>

<script>
import { ref } from 'vue'

export default {
    emits: ['show-login'],
    setup(props, { emit }) {
        const name = ref('')
        const email = ref('')
        const password = ref('')
        const message = ref('')
        const isLoading = ref(false)

        const register = async () => {
            if (!name.value || !email.value || !password.value) {
                message.value = 'Por favor completa todos los campos'
                return
            }

            isLoading.value = true
            try {
                const response = await fetch('http://localhost:8000/register', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ 
                        name: name.value, 
                        email: email.value, 
                        password: password.value 
                    })
                })
                const data = await response.json()
                if (data.success) {
                    message.value = 'Usuario registrado exitosamente. Ahora puedes iniciar sesión.'
                    // Clear form
                    name.value = ''
                    email.value = ''
                    password.value = ''
                } else {
                    message.value = data.message
                }
            } catch (error) {
                message.value = 'Error al conectar con el servidor'
            } finally {
                isLoading.value = false
            }
        }

        return { name, email, password, message, register, isLoading }
    }
}
</script>

<style scoped>
.register-container {
    max-width: 300px;
    margin: 50px auto;
    padding: 40px;
    border: 2px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-group {
    margin-bottom: 15px;
}

label {
    display: block;
    margin-bottom: 5px;
}

input {
    width: 100%;
    padding: 8px;
    border: 1px solid #ddd;
    border-radius: 4px;
}

button {
    width: 100%;
    padding: 10px;
    background-color: #00aeff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    margin-bottom: 10px;
}

.back-button {
    background-color: #00aeff;
    color: #ffffff;
}

button:hover:not(:disabled) {
    background-color: #314047
}

button:disabled {
    background-color: #ccc;
    cursor: not-allowed;
}
</style>