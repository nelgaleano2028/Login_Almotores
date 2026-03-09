<template>
    <div class="dashboard-container">
        <div class="dashboard-header">
            <h1>¡Bienvenido, {{ user.name }}!</h1>
        </div>

        <div class="user-info">
            <h2>Información del Usuario</h2>
            <div class="info-card">
                <div class="info-item">
                    <label>ID:</label>
                    <span>{{ user.id }}</span>
                </div>
                <div class="info-item">
                    <label>Nombre:</label>
                    <span>{{ user.name }}</span>
                </div>
                <div class="info-item">
                    <label>Correo Electrónico:</label>
                    <span>{{ user.email }}</span>
                </div>
            </div>
        </div>
        <div style="margin-top: 40px; text-align: center;">
            <button @click="handleLogout" class="logout-btn">Cerrar Sesión</button>
        </div>
    </div>
</template>

<script>
export default {
    name: 'Dashboard',
    props: {
        user: {
            type: Object,
            required: true
        }
    },
    emits: ['logout'],
    methods: {
        handleLogout() {
            localStorage.removeItem('token')
            localStorage.removeItem('user')
            this.$emit('logout')
        }
    }
}
</script>

<style scoped>
.dashboard-container {
    padding: 40px;
    max-width: 600px;
    margin: 0 auto;
}

.dashboard-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
    padding-bottom: 20px;
    border-bottom: 2px solid #42b883;
}

.dashboard-header h1 {
    margin: 0;
    color: #42b883;
    font-size: 28px;
}

.logout-btn {
    padding: 10px 20px;
    background-color: #d32f2f;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    transition: background-color 0.3s;
}

.logout-btn:hover {
    background-color: #b71c1c;
}

.user-info {
    margin-top: 30px;
}

.user-info h2 {
    color: #ffffff;
    margin-bottom: 20px;
}

.info-card {
    background-color: #f5f5f5;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.info-item {
    display: flex;
    justify-content: space-between;
    padding: 12px 0;
    border-bottom: 1px solid #ddd;
}

.info-item:last-child {
    border-bottom: none;
}

.info-item label {
    font-weight: 700;
    color: #555;
}

.info-item span {
    color: #333;
    font-family: monospace;
}

@media (max-width: 600px) {
    .dashboard-container {
        padding: 20px;
    }

    .dashboard-header {
        flex-direction: column;
        gap: 15px;
        align-items: flex-start;
    }

    .dashboard-header h1 {
        font-size: 22px;
    }

    .logout-btn {
        width: 100%;
    }
}
</style>