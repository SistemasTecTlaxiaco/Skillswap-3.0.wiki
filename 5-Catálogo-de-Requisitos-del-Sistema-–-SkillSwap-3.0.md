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
| **Objetivos asociados** | • OBJ–06 Controlar el acceso al sistema |
| **Requisitos asociados** | • RI–01 Perfiles de usuario <br>• RI–05 Historial operativo |
| **Descripción** | Permite registrar una nueva cuenta o autenticar a un usuario existente para habilitar el uso seguro de la plataforma. |
| **Precondición** | El usuario no está autenticado. |
| **Secuencia normal** | **Paso** | **Acción** |
| | 1 | El usuario solicita registrarse o iniciar sesión. |
| | 2 | El sistema solicita correo y contraseña (o SSO/2FA si aplica). |
| | 3 | El sistema valida credenciales y políticas de seguridad. |
| | 4 | El sistema crea la sesión y carga el perfil del usuario. |
| **Postcondición** | Usuario autenticado con sesión activa y registrada en el historial. |
| **Excepciones** | **Paso** | **Acción** |
| | 2 | Faltan datos obligatorios → el sistema solicita completarlos. |
| | 3 | Credenciales inválidas o cuenta desactivada → el sistema rechaza el acceso. |
| | 3 | Error del proveedor SSO → el sistema informa indisponibilidad. |
| **Rendimiento** | **Paso** | **Cota de tiempo** |
| | 3 | ≤ 3 segundos |
| **Frecuencia esperada** | Varias veces al día |
| **Comentarios** | Se recomienda MFA; registrar IP/UA para auditoría. |

---

### RF–02 — Buscar habilidad y Solicitar clase

| **Campo** | **Descripción** |
|------------|----------------|
| **Objetivos asociados** | • OBJ–07 Emparejamiento Aprendiz–Mentor |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–05 Historial |
| **Descripción** | Permite buscar habilidades o mentores, proponer fecha y modalidad, y crear la solicitud de clase. |
| **Precondición** | Usuario autenticado (RF–01). |
| **Secuencia normal** | **Paso** | **Acción** |
| | 1 | El Aprendiz ingresa criterios de búsqueda y filtros. |
| | 2 | El sistema lista mentores disponibles con reputación y disponibilidad. |
| | 3 | El Aprendiz selecciona mentor y propone fecha/modalidad. |
| | 4 | El sistema registra la solicitud y notifica al mentor. |
| **Postcondición** | Solicitud creada y visible para ambas partes. |
| **Excepciones** | **Paso** | **Acción** |
| | 1 | Búsqueda vacía/sin resultados → el sistema sugiere filtros alternos. |
| | 4 | Notificación fallida → el sistema reintenta y registra incidente. |
| **Rendimiento** | **Paso** | **Cota de tiempo** |
| | 2 | ≤ 2 segundos |
| **Frecuencia esperada** | Media–alta |
| **Comentarios** | Trazabilidad completa de la solicitud. |

---

### RF–03 — Validar K-Tokens y Generar Orden de Servicio

| **Campo** | **Descripción** |
|------------|----------------|
| **Objetivos asociados** | • OBJ–08 Formalizar el intercambio de clases |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–03 Órdenes de servicio |
| **Descripción** | Valida saldo, reserva K-Tokens (congelamiento interno) y genera la Orden de Servicio con términos acordados. |
| **Precondición** | Existe una solicitud aceptada por el mentor. |
| **Secuencia normal** | **Paso** | **Acción** |
| | 1 | El sistema verifica el saldo disponible del Aprendiz. |
| | 2 | El sistema reserva (congela) el monto acordado. |
| | 3 | El sistema genera la Orden de Servicio con folio y estado “activada”. |
| | 4 | El sistema notifica al Aprendiz y al Mentor. |
| **Postcondición** | Orden de Servicio activada y monto reservado. |
| **Excepciones** | **Paso** | **Acción** |
| | 1 | Saldo insuficiente → el sistema rechaza y sugiere recarga. |
| | 2 | Error al reservar → el sistema revierte y registra incidente. |
| **Rendimiento** | **Paso** | **Cota de tiempo** |
| | 3 | ≤ 5 segundos |
| **Frecuencia esperada** | Media |
| **Comentarios** | Sustituye la noción de “contrato inteligente” por una orden centralizada y auditable. |

---

### RF–04 — Impartir clase y Confirmar calidad (con votación comunitaria opcional)

| **Campo** | **Descripción** |
|------------|----------------|
| **Objetivos asociados** | • OBJ–09 Controlar ejecución y validación de clase |
| **Requisitos asociados** | • RI–05 Historial <br>• RI–03 Órdenes |
| **Descripción** | El Mentor imparte la clase; el Aprendiz confirma recepción/calidad y, si hay desacuerdo, se activa votación comunitaria o mediación. |
| **Precondición** | Orden de Servicio activada y clase agendada. |
| **Secuencia normal** | **Paso** | **Acción** |
| | 1 | El Mentor inicia y finaliza la clase en la plataforma. |
| | 2 | El sistema registra finalización y solicita confirmación de calidad al Aprendiz. |
| | 3 | El Aprendiz confirma satisfacción (o adjunta observaciones). |
| | 4 | Si hay disputa, se envía a mediación/votación comunitaria. |
| **Postcondición** | Resultado listo para liquidación (aprobada o con fallo de mediación). |
| **Excepciones** | **Paso** | **Acción** |
| | 1 | No-show de alguna parte → el sistema marca incidente según políticas. |
| | 4 | Falta de quórum/tiempo de mediación → el sistema aplica regla por defecto. |
| **Rendimiento** | **Paso** | **Cota de tiempo** |
| | 2 | ≤ 3 segundos (registro) |
| **Frecuencia esperada** | Media |
| **Comentarios** | Permite adjuntar evidencias (archivos/chat). |

---

### RF–05 — Liquidar Orden y Emitir Certificado

| **Campo** | **Descripción** |
|------------|----------------|
| **Objetivos asociados** | • OBJ–10 Automatizar pagos y certificaciones |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–03 Órdenes <br>• RI–04 Certificados <br>• RI–05 Historial |
| **Descripción** | La plataforma liquidará la Orden de Servicio (liberación de K-Tokens al Mentor) y emitirá el certificado digital al Aprendiz. |
| **Precondición** | Resultado de calidad aprobado (RF–04). |
| **Secuencia normal** | **Paso** | **Acción** |
| | 1 | El sistema ejecuta la liquidación interna de la orden. |
| | 2 | El sistema libera K-Tokens al Mentor. |
| | 3 | El sistema emite el certificado y lo asocia al Aprendiz. |
| | 4 | El sistema actualiza reputaciones y notifica a las partes. |
| **Postcondición** | Pago liberado y certificado emitido. |
| **Excepciones** | **Paso** | **Acción** |
| | 1 | Error en liquidación → el sistema reintenta/compensa y mantiene reserva. |
| | 3 | Error al emitir certificado → el sistema reintenta y registra incidente. |
| **Rendimiento** | **Paso** | **Cota de tiempo** |
| | 1–3 | ≤ 60 segundos (con reintentos) |
| **Frecuencia esperada** | Media |
| **Comentarios** | Se registran referencias de liquidación y folio del certificado. |



### 5.2.2 Definición de Actores
- **Aprendiz:** solicita clases, recibe NFTs.  
- **Mentor:** ofrece clases y recibe K-Tokens.  
- **DAO/Comunidad:** vota y aprueba calidad.  
- **Blockchain:** ejecuta contratos, emite NFTs.  
- **Plataforma:** gestiona lógica, validaciones y registros.

---

### 5.2.3 Casos de uso del sistema — formato extendido

(Se incluye cada tabla con estructura: *Objetivos asociados, Requisitos asociados, Descripción, Precondición, Secuencia normal, Postcondición, Excepciones, Rendimiento, Frecuencia esperada, Estabilidad, Comentarios.*)

---


