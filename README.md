# 🚀 DICRI - Sistema de Gestión de Evidencias Criminalísticas

**Prueba Técnica - Ministerio Público de Guatemala**  
**Desarrollado por:** Luis Alonzo

Sistema completo de gestión de expedientes e indicios para la Dirección de Investigación Criminalística (DICRI).

[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-2019-CC2927?logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/sql-server)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)

---

## 📋 Contenido

- [Instalación Rápida](#-instalación-rápida)
- [Requisitos](#-requisitos)
- [Credenciales](#-credenciales)
- [Comandos Útiles](#-comandos-útiles)
- [Arquitectura](#-arquitectura)
- [Repositorios](#-repositorios)

---

## 🚀 Instalación Rápida

### Opción 1: Comando Único (Recomendado)
```bash
git clone https://github.com/doclaag/dicri-deploy.git && cd dicri-deploy && docker compose up -d
```

### Opción 2: Paso a Paso
```bash
# 1. Clonar repositorio
git clone https://github.com/doclaag/dicri-deploy.git
cd dicri-deploy

# 2. Iniciar servicios
docker compose up -d

# 3. Esperar ~90 segundos para que todo esté listo
```

### Opción 3: Sin Git (Solo Docker)
```bash
# 1. Descargar docker-compose.yml
curl -O https://raw.githubusercontent.com/doclaag/dicri-deploy/main/docker-compose.yml

# 2. Iniciar
docker compose up -d
```

---

## ⏱️ Tiempo de Inicialización

El sistema tarda aproximadamente **90 segundos** en estar completamente listo:

- 🗄️ SQL Server: 60 segundos
- 📝 Inicialización BD: 10 segundos
- 🚀 Backend: 10 segundos
- 🌐 Frontend: 10 segundos

**Nota:** Durante este tiempo, los servicios se están configurando automáticamente.

---

## 🌐 Acceso al Sistema

Una vez iniciado, accede a:

| Servicio | URL | Descripción |
|----------|-----|-------------|
| 🌐 **Frontend** | http://localhost:5173 | Interfaz de usuario |
| 📡 **API Backend** | http://localhost:3000 | API RESTful |
| 🗄️ **SQL Server** | localhost:1433 | Base de datos |

---

## 👤 Credenciales

### Usuarios de Prueba

| Rol | Usuario | Contraseña |
|-----|---------|------------|
| 👨‍💼 **Técnico** | `tecnico1` | `password123` |
| 👨‍💻 **Coordinador** | `coordinador1` | `admin123` |

### Base de Datos

| Campo | Valor |
|-------|-------|
| Host | `localhost:1433` |
| Usuario | `sa` |
| Contraseña | `Password123!` |
| Base de datos | `DICRI_DB` |

---

## 📋 Comandos Útiles

### Ver Estado
```bash
docker compose ps
```

### Ver Logs
```bash
# Todos los servicios
docker compose logs -f

# Solo backend
docker logs dicri-backend -f

# Solo SQL Server
docker logs dicri-mssql -f

# Solo inicialización
docker logs dicri-init
```

### Reiniciar
```bash
# Reiniciar un servicio
docker compose restart backend

# Reiniciar todo
docker compose restart
```

### Detener
```bash
# Detener (mantiene datos)
docker compose stop

# Detener y eliminar contenedores (mantiene volúmenes)
docker compose down

# Eliminar TODO (incluye base de datos)
docker compose down -v
```

### Reiniciar desde Cero
```bash
docker compose down -v && docker compose up -d
```

---

## 🏗️ Arquitectura
```
┌─────────────────┐
│    Frontend     │  React + Vite + TailwindCSS
│  localhost:5173 │  
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│     Backend     │  Node.js + Express
│  localhost:3000 │  RESTful API
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   SQL Server    │  SQL Server 2019
│  localhost:1433 │  Stored Procedures
└─────────────────┘
```

---

## 📦 Imágenes Docker

| Imagen | Docker Hub | Tamaño |
|--------|------------|--------|
| Backend | [doclaag/dicri-backend-luis-alonzo](https://hub.docker.com/r/doclaag/dicri-backend-luis-alonzo) | ~338MB |
| Frontend | [doclaag/dicri-frontend-luis-alonzo](https://hub.docker.com/r/doclaag/dicri-frontend-luis-alonzo) | ~80MB |

---

## 🔗 Repositorios

| Repositorio | Descripción |
|-------------|-------------|
| [dicri-deploy](https://github.com/doclaag/dicri-deploy) | 📦 Instalación Docker |
| [dicri-backend](https://github.com/doclaag/dicri-backend) | 💻 Código Backend |
| [dicri-frontend](https://github.com/doclaag/dicri-frontend) | 🌐 Código Frontend |
| [Gist BD](https://gist.github.com/doclaag/39f33b84e8c34f52d22aaac64746a862) | 🗄️ Scripts SQL |

---


## 🛠️ Stack Tecnológico

**Backend:**
- Node.js + Express
- SQL Server 2019
- Stored Procedures
- RESTful API

**Frontend:**
- React
- TypeScript
- Vite
- TailwindCSS

**DevOps:**
- Docker
- Docker Compose

---

## 🐛 Troubleshooting

### El frontend no carga
```bash
docker logs dicri-frontend
curl http://localhost:5173
```

### Error de conexión al backend
```bash
docker logs dicri-backend
curl http://localhost:3000
```

### Base de datos no inicializada
```bash
docker logs dicri-init
```

Si muestra errores, reiniciar:
```bash
docker compose down -v
docker compose up -d
```

---

## 👨‍💻 Contacto

**Luis Alonzo**

- 💼 [LinkedIn](https://linkedin.com/in/doclaag)
- 🐙 [GitHub](https://github.com/doclaag)

---

## 📄 Licencia

Este proyecto fue desarrollado como prueba técnica para el Ministerio Público de Guatemala.

---

**⭐ Si te gusta este proyecto, dale una estrella en GitHub**