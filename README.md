<div align="center">

# WorkSync Platform

**Applicant Tracking System — Documentación Técnica & Arquitectura**

<br/>

![Estado](https://img.shields.io/badge/Estado-En%20Desarrollo-f59e0b?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

Este repositorio centraliza la documentación técnica, decisiones de arquitectura y especificaciones de **WorkSync** — una plataforma ATS moderna construida sobre microservicios.  
El código de cada servicio vive en su propio repositorio (ver tabla de repos).

---

## 🗂️ Repositorios del Proyecto

| Servicio             | Descripción                                                                                | Estado             | Enlace                                                  |
| -------------------- | ------------------------------------------------------------------------------------------ | ------------------ | ------------------------------------------------------- |
| 🖥️ **worksync**      | Frontend React — Auth, Admin UI, Recruiter UI                                              | 🟡 En progreso     | [ver repo](https://github.com/tuttodev27/worksync)      |
| 🔐 **ats-usuarios**  | Microservicio de autenticación, gestión de roles y permisos                                | 🟠 Modelo definido | [ver repo](https://github.com/tuttodev27/ats-usuarios)  |
| 🎯 **ats-candidate** | Microservicio de gestión de candidatos, historial de postulaciones y almacenamiento de CVs | 🟠 Modelo definido | [ver repo](https://github.com/tuttodev27/ats-candidate) |
| ⚙️ **ats-request**   | Microservicio de solicitudes de clientes y flujo de reclutamiento.                         | 🔴 Pendiente       | [ver repo](https://github.com/tuttodev27/ats-recruiter) |

**Leyenda:** 🟢 Completo · 🟡 En progreso · 🟠 Modelo definido · 🔴 Pendiente

---

## 🏗️ Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────┐
│                    WorkSync Platform                     │
│                                                          │
│   ┌───────────────────────┐                              │
│   │       worksync        │  React + Vite                │
│   │  Auth · Admin · Recruiter UI                         │
│   └──────────┬────────────┘                              │
│              │ REST                                      │
│   ┌──────────┴──────────────────────────┐                │
│   │                                     │                │
│  ┌▼────────────────┐  ┌─────────────────▼──────────┐     │
│  │  ats-usuarios   │  │      ats-candidate          │     │
│  │  Autenticación  │  │  Candidatos · CV · Estados  │     │
│  │  Roles · JWT    │  │  Historial postulaciones    │     │
│  └─────────────────┘  └────────────────────────────┘     │
│                                     │                    │
│                       ┌─────────────▼──────────┐         │
│                       │      ats-recruiter      │         │
│                       │  Requisiciones · Flujo  │         │
│                       └─────────────┬──────────┘         │
│                                     │                    │
│                            ┌────────▼───────┐            │
│                            │     Kafka      │            │
│                            │  Mensajería    │            │
│                            └───────────────┘            │
└─────────────────────────────────────────────────────────┘
```

---

## ✅ Estado de Avance

### 🖥️ worksync (Frontend)

- [x] Arquitectura modular: `auth`, `admin-ui`, `recruiter-ui`, `shared`
- [x] Autenticación con rutas protegidas (`RequireAuth` + React Router)
- [x] Panel Admin: CRUD de roles y módulos
- [x] Panel Recruiter: vista de candidatos
- [x] Formulario multi-step de creación de candidatos (stepper vertical)
- [x] Integración con APIs de microservicios
- [ ] Gestión de requisiciones

### 🔐 ats-user

- [x] Modelo de datos: usuarios, roles, módulos
- [x] API REST (Spring Boot + Spring Security)
- [x] Autenticación JWT
- [ ] Kafka producer/consumer

### 🎯 ats-candidate

- [x] Modelo de datos: ficha del candidato (datos personales, experiencia, educación)
- [x] Subida de CV (PDF) y almacenamiento local
- [x] Extracción automática de datos desde el CV
- [x] Pre-llenado de ficha por secciones
- [ ] Revisión y completado manual por el reclutador
- [] API REST (Spring Boot)

## 🛠️ Stack Tecnológico

| Capa          | Tecnología                                               |
| ------------- | -------------------------------------------------------- |
| Backend       | Java 21, Spring Boot 4, Spring Security, Spring Data JPA |
| Mensajería    | Apache Kafka                                             |
| Frontend      | React 18, React Router, Vite, Axios                      |
| Autenticación | JWT (JSON Web Tokens)                                    |
| Contenedores  | Docker, Docker Compose                                   |
| Base de datos | PostgreSQL                                               |

---

## 💡 Motivación

Los ATS tradicionales suelen ser monolíticos, difíciles de personalizar y costosos.  
WorkSync propone una alternativa modular donde cada dominio es un servicio independiente que puede escalar, desplegarse y evolucionar de forma autónoma.

Este proyecto refleja cómo abordo el diseño de sistemas: **separación de responsabilidades, comunicación asíncrona y experiencia de usuario sin fricciones**.

---

## 👨‍💻 Autor

**Pablo Gallegos Celis**  
Senior Backend Java Engineer · Santiago, Chile

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pablo-gallegos-celis)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tuttodev27)

---

<div align="center">
  <sub>🚧 Proyecto en desarrollo activo · 2025</sub>
</div>
