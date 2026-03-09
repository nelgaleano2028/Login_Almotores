# Aplicación de Login Almotores

Una aplicación completa de autenticación de usuarios para la Organización Almotores con backend en FastAPI y frontend en Vue.js.

## Descripción

Esta aplicación permite a los usuarios registrarse y autenticarse de forma segura. El backend maneja toda la lógica de autenticación usando tokens JWT (JSON Web Tokens) y almacena los datos de usuarios en un archivo de texto plano. El frontend proporciona una interfaz de usuario intuitiva construida con Vue.js para el login y registro.

## Características Principales

- 🔐 **Autenticación JWT**: Sistema seguro con tokens de acceso
- 👤 **Registro de usuarios**: Validación de emails únicos
- 🔒 **Hash de contraseñas**: Almacenamiento seguro con PBKDF2
- 🎨 **Interfaz moderna**: Frontend responsive con Vue.js
- 📡 **API REST**: Endpoints documentados y probados
- 🛡️ **Protección de rutas**: Endpoints protegidos con Bearer tokens

## Estructura del Proyecto

```
login-almotores/
├── README.md                          # Documentación del proyecto
├── backend/                           # Servidor backend (FastAPI)
│   ├── main.py                        # Endpoints de la API FastAPI
│   ├── requirements.txt               # Dependencias de Python
│   └── users.txt                      # Base de datos de usuarios (simulada)
├── frontend/                          # Aplicación frontend (Vue.js)
│   ├── index.html                     # Página principal HTML
│   ├── package.json                   # Dependencias de Node.js
│   ├── vite.config.js                 # Configuración de Vite
│   └── src/                           # Código fuente de Vue.js
│       ├── App.vue                    # Componente principal
│       ├── main.js                    # Punto de entrada de la aplicación
│       ├── style.css                  # Estilos globales
│       └── components/                # Componentes de Vue.js
│           ├── Login.vue              # Formulario de login
│           ├── Register.vue           # Formulario de registro
│           └── Dashboard.vue          # Panel de usuario autenticado
└── .venv/                             # Entorno virtual de Python
```

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalados los siguientes programas:

- **Python 3.8 o superior** - Para el backend
- **Node.js 16 o superior** - Para el frontend
- **Git** - Para control de versiones

## Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone <url-del-repositorio>
cd login-almotores
```

### 2. Configuración del Backend

#### Instalar Dependencias de Python

```bash
# Navegar al directorio del backend
cd backend

# Crear entorno virtual (recomendado)
python -m venv ../../.venv

# Activar entorno virtual
# En Windows:
../../.venv/Scripts/activate
# En Linux/Mac:
source ../../.venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

#### Verificar Instalación

```bash
python -c "import fastapi, uvicorn, jose, passlib; print('✅ Todas las dependencias instaladas correctamente')"
```

### 3. Configuración del Frontend

#### Instalar Dependencias de Node.js

```bash
# Navegar al directorio del frontend
cd ../frontend

# Instalar dependencias
npm install
```

#### Verificar Instalación

```bash
npm --version
node --version
```

## Cómo Ejecutar la Aplicación

### Ejecutar el Backend

```bash
# Desde el directorio raíz del proyecto
cd backend

# Ejecutar el servidor con recarga automática
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

El backend estará disponible en: `http://localhost:8000`

**Comandos alternativos:**
```bash
# Usando uvicorn directamente
uvicorn main:app --reload

# Con host específico
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

### Ejecutar el Frontend

```bash
# Desde el directorio del frontend
cd frontend

# Ejecutar servidor de desarrollo
npm run dev
```

El frontend estará disponible en: `http://localhost:5173` (o siguiente puerto disponible)

### Ejecutar Ambos Servidores Simultáneamente

**Terminales separadas**
```bash
# Terminal 1 - Backend
cd backend && python -m uvicorn main:app --reload

# Terminal 2 - Frontend
cd frontend && npm run dev
```

## Funcionamiento de la Validación de Login

### Almacenamiento de Usuarios

Los datos de los usuarios se almacenan en el archivo `backend/users.txt` en formato CSV con contraseñas hasheadas:

```
id,nombre,email,contraseña_hasheada
1,Demo User,demo@test.com,64_chars_salt:64_chars_key
2,Test User,test@test.com,64_chars_salt:64_chars_key
```

### Proceso de Autenticación Completo

#### 1. Registro de Usuario
```
Usuario ingresa datos → Validación → Hash de contraseña → Almacenamiento
```

#### 2. Login de Usuario
```
Usuario ingresa email/contraseña → Verificación → Generación de JWT → Respuesta
```

#### 3. Acceso a Recursos Protegidos
```
Cliente envía token → Validación JWT → Acceso concedido/denegado
```

### Archivo users.txt

**Formato:**
```
id,nombre,email,hash_contraseña
```

**Ejemplo:**
```
1,Demo User,demo@test.com,a1b2c3d4...:wxyz1234...
2,Test User,test@test.com,e5f6g7h8...:abcd5678...
```

## Consumir Endpoints desde Postman

### Configuración Inicial

1. **Abrir Postman**
2. **Crear nueva colección:** "Almotores Login API"
3. **Asegurarse de que el backend esté ejecutándose** en `http://localhost:8000`

### 1. Probar Endpoint Raíz

**Crear nueva request:**
- Method: `GET`
- URL: `http://localhost:8000/`
- Headers: Ninguno necesario

**Enviar y verificar respuesta:**
```json
{
  "message": "Almotores Login API"
}
```

### 2. Registrar un Nuevo Usuario

**Crear nueva request:**
- Method: `POST`
- URL: `http://localhost:8000/register`

**Headers:**
- Key: `Content-Type`
- Value: `application/json`

**Body (raw - JSON):**
```json
{
  "name": "Ana García",
  "email": "ana@test.com",
  "password": "AnaPass123"
}
```

**Response esperado:**
```json
{
  "success": true,
  "message": "User registered successfully"
}
```

### 3. Obtener Token de Acceso (Login)

**Crear nueva request:**
- Method: `POST`
- URL: `http://localhost:8000/token`

**Body (form-data):**
- Key: `username`, Value: `demo@test.com`
- Key: `password`, Value: `Demo123`

**Response esperado:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Copiar el `access_token` para el siguiente paso.**

### 4. Acceder a Endpoint Protegido

**Crear nueva request:**
- Method: `GET`
- URL: `http://localhost:8000/users/me`

**Headers:**
- Key: `Authorization`
- Value: `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` (pegar el token)

**Response esperado:**
```json
{
  "id": "1",
  "name": "Demo User",
  "email": "demo@test.com"
}
```

## Uso de la Aplicación

### Acceso a la Aplicación

1. **Iniciar ambos servidores** (backend y frontend)
2. **Abrir navegador** y acceder a `http://localhost:5173`
3. **Navegar por la aplicación:**
   - **Login:** Ingresar credenciales existentes
   - **Registro:** Hacer clic en "¿No tienes cuenta? Regístrate"
   - **Dashboard:** Panel de usuario después del login exitoso

### Credenciales de Prueba

| Email | Contraseña | Rol |
|-------|------------|-----|
| `demo@test.com` | `Demo123` | Usuario de demostración |
| `test@test.com` | `Test123` | Usuario de pruebas |

### Flujo de Usuario

1. **Primera visita:** Usuario ve formulario de login
2. **Registro:** Usuario puede crear nueva cuenta
3. **Login:** Usuario ingresa credenciales
4. **Autenticación:** Sistema valida credenciales y genera token
5. **Dashboard:** Usuario accede a área protegida
6. **Logout:** Usuario puede cerrar sesión

## Desarrollo

### Backend (FastAPI)

- **Framework:** FastAPI con async/await
- **Autenticación:** OAuth2PasswordBearer
- **JWT:** python-jose para tokens
- **Hash:** passlib con bcrypt/PBKDF2
- **CORS:** Habilitado para desarrollo

### Frontend (Vue.js)

- **Framework:** Vue.js 3 con Composition API
- **Build tool:** Vite para desarrollo rápido
- **Routing:** Componentes condicionales
- **Estado:** localStorage para persistencia
- **HTTP:** Fetch API nativa

### Arquitectura

```
Frontend (Vue.js) ↔️ API REST ↔️ Backend (FastAPI) ↔️ Archivo users.txt
```

### Scripts Disponibles

**Backend:**
```bash
cd backend
python -m uvicorn main:app --reload          # Desarrollo
uvicorn main:app --host 0.0.0.0 --port 8000  # Producción
```

**Frontend:**
```bash
cd frontend
npm run dev      # Servidor de desarrollo
npm run build    # Build para producción
npm run preview  # Vista previa del build
```

## Solución de Problemas

### Backend no inicia
```bash
# Verificar dependencias
cd backend && pip list | grep -E "(fastapi|uvicorn|jose|passlib)"

# Verificar puerto disponible
netstat -ano | findstr :8000
```

### Frontend no compila
```bash
# Limpiar node_modules
cd frontend && rm -rf node_modules && npm install

# Verificar versiones
npm --version && node --version
```

### Error de CORS
- Asegurarse de que el backend tenga CORS habilitado
- Verificar que el frontend apunte a la URL correcta del backend

### Token expirado
- Los tokens expiran en 30 minutos
- Hacer login nuevamente para obtener nuevo token


**Desarrollado con ❤️ para Almotores**