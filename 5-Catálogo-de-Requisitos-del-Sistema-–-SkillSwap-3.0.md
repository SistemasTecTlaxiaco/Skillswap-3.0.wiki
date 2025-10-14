## 5.1 Requisitos de Almacenamiento de Información (RI)

### RI–01 — Perfiles de Usuario

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Documento PR6 – Proceso de Negocio Mejorado |
| **Objetivos Asociados** | OBJ-01: Gestionar perfiles de usuarios (Aprendiz/Mentor) |
| **Requisitos Asociados** | RF-01, RF-02, RF-04 |
| **Descripción** | El sistema deberá almacenar la información de los usuarios registrados (aprendices y mentores) garantizando integridad y trazabilidad. |
| **Datos Específicos** | • ID de usuario <br>• Nombre y apellidos <br>• Correo electrónico <br>• Habilidades a enseñar y aprender <br>• Reputación y badges <br>• Estado (activo/inactivo) |
| **Intervalo Temporal** | Pasado y presente |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Información crítica para la autenticación, reputación y emparejamiento de usuarios. |

---

### RI–02 — Saldos y Movimientos de K-Tokens

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Documento PR6 |
| **Objetivos Asociados** | OBJ-02: Gestionar los K-Tokens de los usuarios |
| **Requisitos Asociados** | RF-03, RF-05 |
| **Descripción** | El sistema deberá almacenar los movimientos financieros relacionados con los K-Tokens, asegurando trazabilidad entre contratos y usuarios. |
| **Datos Específicos** | • ID de movimiento <br>• Usuario origen/destino <br>• Monto <br>• Fecha/hora <br>• Motivo <br>• Hash de transacción |
| **Intervalo Temporal** | Pasado y presente |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Información fundamental para auditar las operaciones financieras y contratos inteligentes. |

---

### RI–03 — Contratos Inteligentes

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | BPMN PR6 |
| **Objetivos Asociados** | OBJ-03: Controlar la formalización de clases mediante contratos inteligentes |
| **Requisitos Asociados** | RF-03, RF-05 |
| **Descripción** | El sistema deberá almacenar los contratos generados entre aprendices y mentores, con estatus y hash de blockchain. |
| **Datos Específicos** | • ID de contrato <br>• Participantes <br>• Fecha y costo <br>• Estado (borrador, activado, ejecutado) <br>• Hash on-chain |
| **Intervalo Temporal** | Pasado y presente |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Permite garantizar transparencia y automatización del proceso de pago. |

---

### RI–04 — Certificados NFT

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Documento PR6 |
| **Objetivos Asociados** | OBJ-04: Emitir certificaciones digitales |
| **Requisitos Asociados** | RF-05 |
| **Descripción** | El sistema almacenará los NFT emitidos a los aprendices como prueba verificable de haber completado una clase. |
| **Datos Específicos** | • ID NFT <br>• TokenID <br>• Curso/clase <br>• Hash transacción <br>• URI metadatos <br>• Propietario actual |
| **Intervalo Temporal** | Pasado y presente |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Garantiza la propiedad intelectual y la validez del aprendizaje obtenido. |

---

### RI–05 — Historial Operativo

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Proceso de Negocio Mejorado |
| **Objetivos Asociados** | OBJ-05: Registrar toda la actividad del sistema |
| **Requisitos Asociados** | RF-01 a RF-05 |
| **Descripción** | El sistema deberá registrar todas las operaciones y eventos (clases, contratos, votaciones, reputación, notificaciones). |
| **Datos Específicos** | • ID evento <br>• Tipo de operación <br>• Fecha/hora <br>• Usuario <br>• Resultado <br>• Observaciones |
| **Intervalo Temporal** | Histórico completo |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Facilita auditorías y seguimiento de decisiones DAO. |

---

## 5.2 Requisitos Funcionales (RF)

### RF–01 — Registrarse / Autenticarse

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Proceso de autenticación y control de acceso |
| **Objetivos Asociados** | OBJ-06: Controlar el acceso al sistema |
| **Requisitos Asociados** | RI-01, RI-05 |
| **Descripción** | Permite registrar y autenticar usuarios para iniciar sesión de manera segura. |
| **Datos Específicos** | • Correo <br>• Contraseña cifrada <br>• ID de sesión <br>• Fecha/hora login/logout |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Imprescindible para la seguridad general del sistema. |

---

### RF–02 — Buscar Habilidad y Solicitar Clase

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Documento PR6 |
| **Objetivos Asociados** | OBJ-07: Facilitar el emparejamiento Aprendiz–Mentor |
| **Requisitos Asociados** | RI-01, RI-05 |
| **Descripción** | Permite buscar habilidades y enviar solicitudes de clase. |
| **Datos Específicos** | • ID clase <br>• ID aprendiz <br>• ID mentor <br>• Fecha propuesta <br>• Modalidad <br>• Estado |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Mejora la experiencia de usuario al automatizar la búsqueda y solicitud. |

---

### RF–03 — Validar K-Tokens y Generar Contrato Inteligente

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Contrato inteligente |
| **Objetivos Asociados** | OBJ-08: Formalizar el intercambio de clases |
| **Requisitos Asociados** | RI-02, RI-03 |
| **Descripción** | Valida saldo, congela K-Tokens y genera contrato inteligente. |
| **Datos Específicos** | • ID contrato <br>• Monto <br>• Hash <br>• Fecha emisión <br>• Estado |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Garantiza transparencia y trazabilidad. |

---

### RF–04 — Impartir Clase y Confirmar Calidad

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Evaluación DAO |
| **Objetivos Asociados** | OBJ-09: Controlar ejecución y validación de clase |
| **Requisitos Asociados** | RI-05 |
| **Descripción** | Permite impartir la clase, confirmar calidad y ejecutar votación DAO. |
| **Datos Específicos** | • ID clase <br>• Fecha/hora <br>• Calificación <br>• Resultado votación |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Asegura la validez y calidad del aprendizaje recibido. |

---

### RF–05 — Ejecutar Contrato, Liberar K-Tokens y Emitir NFT

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Blockchain |
| **Objetivos Asociados** | OBJ-10: Automatizar pagos y certificaciones |
| **Requisitos Asociados** | RI-02, RI-03, RI-04, RI-05 |
| **Descripción** | Ejecuta contrato, libera K-Tokens y emite NFT de certificación. |
| **Datos Específicos** | • ID contrato <br>• Hash ejecución <br>• Token liberado <br>• NFT emitido |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Etapa final del proceso automatizado; asegura compensación y evidencia. |

---

### 5.2.1 Diagrama de Casos de Uso
*(Explicación breve ya incluida en versiones previas; ver sección de Casos de Uso.)*

---

### 5.2.2 Definición de Actores
*(Sin cambios – Aprendiz, Mentor, DAO, Blockchain, Sistema.)*

---

### 5.2.3 Casos de Uso del Sistema
*(Tablas RF-01 a RF-05 incluidas sin modificación, con formato completo de pasos y excepciones como se desarrolló anteriormente.)*

---

## 5.3 Requisitos No Funcionales (RNF)

### RNF–01 — Rendimiento

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | Documento PR6 |
| **Objetivos Asociados** | OBJ-11: Optimizar tiempos de respuesta |
| **Descripción** | El sistema deberá responder con eficiencia ante solicitudes múltiples. |
| **Criterios de Aceptación** | Login y búsqueda <3s, generación de contrato <5s. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Mejora la experiencia y reduce latencia en blockchain. |

---

### RNF–02 — Disponibilidad

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-12: Mantener disponibilidad 24/7 |
| **Descripción** | El sistema debe garantizar accesibilidad continua. |
| **Criterios de Aceptación** | Uptime ≥99.5%, mantenimiento planificado. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Critico para el uso global de la plataforma. |

---

### RNF–03 — Seguridad y Privacidad

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 y buenas prácticas OWASP |
| **Objetivos Asociados** | OBJ-13: Proteger datos y transacciones |
| **Descripción** | Garantizar la confidencialidad, integridad y disponibilidad de datos. |
| **Criterios de Aceptación** | TLS, cifrado, roles, control de sesiones, MFA opcional. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Cumplimiento con políticas de privacidad y RGPD. |

---

### RNF–04 — Auditabilidad y Trazabilidad

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-14: Mantener registro verificable de todas las acciones |
| **Descripción** | El sistema deberá permitir rastrear cualquier acción del usuario o del sistema. |
| **Criterios de Aceptación** | Logs firmados, sellado de tiempo y trazabilidad completa. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Esencial para auditorías e investigaciones de calidad. |

---

### RNF–05 — Usabilidad y Accesibilidad

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6, WCAG 2.1 |
| **Objetivos Asociados** | OBJ-15: Asegurar accesibilidad a todo tipo de usuario |
| **Descripción** | El sistema debe ser intuitivo, accesible y funcional desde dispositivos diversos. |
| **Criterios de Aceptación** | Interfaz responsive, legible, compatible con lectores de pantalla. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Cumplimiento con estándares de accesibilidad nivel AA. |