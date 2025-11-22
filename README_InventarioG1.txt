# Sophyfarm – Sistema de Inventario (Flask + Vite + Docker)

Este proyecto corresponde al sistema de inventario de Sophyfarm, compuesto por:

- **Backend:** Flask (Python)
- **Frontend:** Vite.js (JavaScript + Tailwind)
- **Base de datos y servicios:** A través de contenedores Docker

Este README documenta **exactamente los pasos necesarios para ejecutar el proyecto**, basados en la experiencia real del despliegue.

---

## 🚀 Requisitos Previos

Antes de ejecutar el proyecto debes instalar:

### ✔ Node.js (versión LTS recomendada)
https://nodejs.org/

Esto permite usar los comandos:
- `npm install`
- `npm run dev`

### ✔ Docker Desktop
https://www.docker.com/

Necesario para levantar la base de datos y servicios del backend.

### ✔ Python 3.10 o superior  
*(solo si necesitas ejecutar Flask por fuera de Docker)*

---

## 📥 1. Descargar el proyecto

En lugar de clonar el repositorio (por permisos o bloqueo), se debe:

1. Entrar al repositorio en GitHub.
2. Presionar el botón **Code**.
3. Seleccionar **Download ZIP**.
4. Extraer el ZIP.
5. Abrir la carpeta extraída en **Visual Studio Code**.

---

## 🧩 2. Abrir dos terminales en VS Code

Se requieren **dos terminales simultáneas**:

### 🔹 Terminal 1 – Backend + Docker  
Ruta:
PS C:\Proyecto Final sexto semestre\Sophyfarm_FlaskAplication_Inventario-main>


### 🔹 Terminal 2 – Frontend (Vite)  
Ruta:
PS C:\Proyecto Final sexto semestre\Sophyfarm_FlaskAplication_Inventario-main\inventario-front>

---

## 🔐 3. Habilitar ejecución de scripts en PowerShell

PowerShell bloquea los scripts de Node por seguridad.  
Para evitar errores como:

> "la ejecución de scripts está deshabilitada en este sistema"

Ejecuta **en ambas terminales**:

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

Esto habilita temporalmente la ejecución de scripts.

---

## 🐳 4. Levantar los contenedores Docker (backend + BD)

Desde la **Terminal 1**:

### 1️⃣ Eliminar contenedores previos:
docker compose down -v


### 2️⃣ Construir e iniciar los contenedores:
docker compose up --build


Esto levanta:

- API Flask
- Base de datos
- Servicios necesarios para que el backend funcione

Cuando veas logs estables, ya está ejecutándose correctamente.

---

## 🌐 5. Instalar dependencias del frontend

Ahora ve a la **Terminal 2** (carpeta `inventario-front`):

### 1️⃣ Confirmar que Node está instalado:
node -v


### 2️⃣ Instalar dependencias:
npm install



Esto instalará Vite, Tailwind, React (si aplica) y todas las librerías del frontend.

---

## 🎨 6. Ejecutar el frontend (Vite)

En la **Terminal 2**, ejecutar:

npm run dev

css
Copiar código

El servidor mostrará una URL similar a:

http://localhost:5173/


Abrir esta dirección en el navegador.  
El frontend ya estará conectado al backend desplegado en Docker.

---


## 🛠 Comandos útiles

### 🔹 Apagar contenedores
docker compose down

shell
Copiar código

### 🔹 Reconstruir contenedores desde cero
docker compose down -v
docker compose up --build

shell
Copiar código

### 🔹 Ejecutar frontend
cd inventario-front
npm run dev

yaml
Copiar código

---

## ❗ Errores comunes

### ❌ “Execution of scripts is disabled on this system”
Solución:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

yaml
Copiar código

### ❌ “npm : command not found”
No está instalado Node.js → instalarlo desde https://nodejs.org/

### ❌ Frontend no carga datos
Verificar que Docker esté corriendo correctamente.

---

## ✅ Proyecto funcionando

Si todo se ejecutó correctamente tendrás:

### Frontend:
👉 http://localhost:5173/

### Backend Flask (Docker):
👉 http://localhost:5000/  *(o puerto configurado en docker-compose)*

