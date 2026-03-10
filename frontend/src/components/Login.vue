<template>
    <div class="login-container">
        <h1>Almotores Login</h1>
        <form @submit.prevent="login">
            <div class="form-group">
                <label for="email">Correo electrónico:</label>
                <input id="email" v-model="email" type="email" required />
            </div>
            <div class="form-group">
                <label for="password">Contraseña:</label>
                <input id="password" v-model="password" type="password" required />
            </div>
            <button type="submit" :disabled="isLoading">{{ isLoading ? 'Autenticando...' : 'Login' }}</button>
        </form>
        <p v-if="message">{{ message }}</p>
        <button @click="$emit('show-register')" class="register-button">¿No tienes cuenta? Regístrate</button>
    </div>
</template>

<script>
import { ref } from 'vue'

export default {
    emits: ['login'],
    setup(props, { emit }) {
        const email = ref('')
        const password = ref('')
        const message = ref('')
        const isLoading = ref(false)

        const login = async () => {
            if (!email.value || !password.value) {
                message.value = 'Por favor completa todos los campos'
                return
            }

            isLoading.value = true
            try {
                const formData = new FormData()
                formData.append('username', email.value)
                formData.append('password', password.value)

                const response = await fetch('http://localhost:8000/token', {
                    method: 'POST',
                    body: formData
                })
                const data = await response.json()
                if (response.ok) {
                    // Guardar token JWT
                    localStorage.setItem('token', data.access_token)
                    
                    // Obtener información del usuario usando el token
                    const userResponse = await fetch('http://localhost:8000/users/me', {
                        headers: {
                            'Authorization': `Bearer ${data.access_token}`
                        }
                    })
                    const userData = await userResponse.json()
                    
                    localStorage.setItem('user', JSON.stringify(userData))
                    // Emitir evento al componente padre
                    emit('login', { token: data.access_token, user: userData })
                } else {
                    message.value = data.detail || 'Credenciales incorrectas'
                }
            } catch (error) {
                message.value = 'Error al conectar con el servidor'
            } finally {
                isLoading.value = false
            }
        }

        return { email, password, message, login, isLoading }
    }
}
</script>

<style scoped>
.login-container {
    max-width: 300px;
    margin: 20px auto;
    padding: 40px;
    border: 2px solid #000000;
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
    border: 1px solid #000000;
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
}

button:hover:not(:disabled) {
    background-color: #314047
}

button:disabled {
    background-color: #ccc;
    cursor: not-allowed;
}

.register-button {
    background-color: transparent;
    color: #314047;
    border: none;
    cursor: pointer;
    text-decoration: underline;
    margin-top: 10px;
}

.error {
    color: red;
    margin-top: 10px;
}

.link-button {
    background: none;
    color: #007bff;
    text-decoration: underline;
    border: none;
    cursor: pointer;
    margin-top: 10px;
}

.link-button:hover {
    color: #0056b3;
}
</style>