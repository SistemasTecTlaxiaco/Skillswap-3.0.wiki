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
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Autenticación y control de acceso |
| **Objetivos asociados** | • OBJ–06 Controlar el acceso al sistema |
| **Requisitos asociados** | • RI–01 Perfiles de usuario <br>• RI–05 Historial operativo |
| **Descripción** | El sistema permitirá registrar una nueva cuenta o autenticar a un usuario existente, garantizando seguridad (hash de contraseña) y, cuando aplique, 2FA/MFA. |
| **Precondición** | El usuario no está autenticado. |
| **Secuencia normal** | 1) El usuario solicita registrarse o iniciar sesión. <br>2) El sistema solicita correo y contraseña (o SSO/2FA). <br>3) El sistema valida credenciales y políticas de seguridad. <br>4) El sistema crea la sesión y carga el perfil. |
| **Postcondición** | Usuario autenticado con sesión activa y registro de acceso en el historial. |
| **Excepciones** | 1) Datos incompletos → el sistema solicita completarlos. <br>2) Credenciales inválidas o cuenta desactivada → acceso denegado y registro del intento. <br>3) Error SSO → se informa indisponibilidad y se sugiere reintentar. |
| **Rendimiento** | Paso 3: ≤ 3 s. |
| **Frecuencia esperada** | Varias veces al día. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Recomendado habilitar MFA y registrar IP/UA para auditoría. |

---

### RF–02 — Buscar habilidad y Solicitar clase

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Búsqueda y solicitud |
| **Objetivos asociados** | • OBJ–07 Emparejamiento Aprendiz–Mentor |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–05 Historial |
| **Descripción** | Permite buscar habilidades/mentores con filtros, proponer fecha y modalidad, y crear la solicitud de clase. |
| **Precondición** | Usuario autenticado (RF–01). |
| **Secuencia normal** | 1) El Aprendiz ingresa criterios y filtros. <br>2) El sistema lista mentores disponibles con reputación/disponibilidad. <br>3) El Aprendiz selecciona mentor y propone fecha/modalidad. <br>4) El sistema registra la solicitud y notifica al mentor. |
| **Postcondición** | Solicitud creada y visible para ambas partes. |
| **Excepciones** | 1) Sin resultados → el sistema sugiere ajustar filtros. <br>2) Notificación fallida → reintentos automáticos y registro de incidente. |
| **Rendimiento** | Paso 2: ≤ 2 s (búsqueda). |
| **Frecuencia esperada** | Media–alta. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Trazabilidad completa de la solicitud y filtros aplicados. |

---

### RF–03 — Validar K-Tokens y Generar Orden de Servicio

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Órdenes y pagos internos |
| **Objetivos asociados** | • OBJ–08 Formalizar el intercambio de clases |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–03 Órdenes de servicio |
| **Descripción** | Valida saldo, reserva K-Tokens (congelamiento interno) y genera la Orden de Servicio con términos acordados. |
| **Precondición** | Existe una solicitud aceptada por el mentor. |
| **Secuencia normal** | 1) El sistema verifica saldo disponible del Aprendiz. <br>2) El sistema reserva (congela) el monto acordado. <br>3) El sistema genera Orden de Servicio (folio/estado “activada”). <br>4) El sistema notifica a Aprendiz y Mentor. |
| **Postcondición** | Orden de Servicio activada y monto reservado. |
| **Excepciones** | 1) Saldo insuficiente → rechazo y sugerencia de recarga. <br>2) Error al reservar → reversión y registro del incidente. |
| **Rendimiento** | Paso 3: ≤ 5 s. |
| **Frecuencia esperada** | Media. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Sustituye “contrato inteligente” por orden centralizada y auditable. |

---

### RF–04 — Impartir clase y Confirmar calidad (con votación comunitaria opcional)

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Ejecución y validación |
| **Objetivos asociados** | • OBJ–09 Controlar ejecución y validación de clase |
| **Requisitos asociados** | • RI–05 Historial <br>• RI–03 Órdenes |
| **Descripción** | El Mentor imparte la clase; el Aprendiz confirma recepción/calidad y, si hay desacuerdo, se activa mediación o votación comunitaria. |
| **Precondición** | Orden de Servicio activada y clase agendada. |
| **Secuencia normal** | 1) El Mentor inicia y finaliza la clase en la plataforma. <br>2) El sistema registra finalización y solicita confirmación al Aprendiz. <br>3) El Aprendiz confirma satisfacción o añade observaciones. <br>4) Si hay disputa, se envía a mediación/votación. |
| **Postcondición** | Resultado listo para liquidación (aprobada o con fallo de mediación). |
| **Excepciones** | 1) No-show de alguna parte → el sistema marca incidente según políticas. <br>2) Falta de quórum/tiempo de mediación → regla por defecto. |
| **Rendimiento** | Paso 2: ≤ 3 s (registro). |
| **Frecuencia esperada** | Media. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Media |
| **Comentarios** | Permite adjuntar evidencias (archivos/chat). |

---

### RF–05 — Liquidar Orden y Emitir Certificado

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Liquidación y certificación |
| **Objetivos asociados** | • OBJ–10 Automatizar pagos y certificaciones |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–03 Órdenes <br>• RI–04 Certificados <br>• RI–05 Historial |
| **Descripción** | La plataforma liquida la Orden (libera K-Tokens al Mentor) y emite el certificado digital al Aprendiz. |
| **Precondición** | Resultado de calidad aprobado (RF–04). |
| **Secuencia normal** | 1) El sistema ejecuta la liquidación interna. <br>2) Libera K-Tokens al Mentor. <br>3) Emite el certificado y lo asocia al Aprendiz. <br>4) Actualiza reputaciones y notifica a las partes. |
| **Postcondición** | Pago liberado y certificado emitido. |
| **Excepciones** | 1) Error en liquidación → reintentos/compensación; se mantiene reserva. <br>2) Error al emitir certificado → reintentos y registro del incidente. |
| **Rendimiento** | Pasos 1–3: ≤ 60 s (con reintentos). |
| **Frecuencia esperada** | Media. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Se registran referencias de liquidación y folio del certificado para auditoría. |
---

### 5.2.3 Casos de uso del sistema — formato extendido

(Se incluye cada tabla con estructura: *Objetivos asociados, Requisitos asociados, Descripción, Precondición, Secuencia normal, Postcondición, Excepciones, Rendimiento, Frecuencia esperada, Estabilidad, Comentarios.*)

---


