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

## RF–01 — Registrarse / Autenticarse

**Objetivos asociados**  
• OBJ-06 Controlar el acceso al sistema  

**Requisitos asociados**  
• RI-01 Perfiles de usuario • RI-05 Historial operativo  

**Descripción**  
El sistema permitirá registrar una nueva cuenta o autenticar a un usuario existente para habilitar el uso seguro de la plataforma.  

**Precondición**  
El usuario no está autenticado.  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El usuario solicita registrarse o iniciar sesión. |
| 2 | El sistema solicita correo y contraseña (o SSO/2FA si aplica). |
| 3 | El sistema valida credenciales y políticas de seguridad. |
| 4 | El sistema crea la sesión y carga el perfil del usuario. |

**Postcondición**  
Usuario autenticado con sesión activa y registrada en el historial.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 2 | Faltan datos obligatorios → el sistema solicita completarlos. |
| 3 | Credenciales inválidas o cuenta desactivada → el sistema rechaza el acceso y registra intento. |
| 3 | Error del proveedor SSO → el sistema informa indisponibilidad y sugiere reintentar. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 3 | ≤ 3 segundos |

**Frecuencia esperada**  
Varias veces al día.  

**Comentarios**  
Se recomienda MFA; registrar IP/UA para auditoría.  

---

## RF–02 — Buscar habilidad y Solicitar clase

**Objetivos asociados**  
• OBJ-07 Emparejamiento Aprendiz–Mentor  

**Requisitos asociados**  
• RI-01 Perfiles • RI-05 Historial  

**Descripción**  
El sistema permitirá buscar habilidades/mentores, proponer fecha y modalidad, y crear la solicitud de clase.  

**Precondición**  
Usuario autenticado (RF-01).  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El Aprendiz ingresa criterios de búsqueda y filtros. |
| 2 | El sistema lista mentores disponibles con su reputación y disponibilidad. |
| 3 | El Aprendiz selecciona mentor y propone fecha/modalidad. |
| 4 | El sistema registra la solicitud y notifica al mentor. |

**Postcondición**  
Solicitud creada y visible para ambas partes.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 1 | Búsqueda vacía/sin resultados → el sistema sugiere filtros alternos. |
| 4 | Notificación fallida → el sistema reintenta y registra incidente. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 2 | ≤ 2 segundos |

**Frecuencia esperada**  
Media-alta.  

**Comentarios**  
Trazabilidad completa de la solicitud.  

---

## RF–03 — Validar K-Tokens y Generar Orden de Servicio

**Objetivos asociados**  
• OBJ-08 Formalizar el intercambio de clases  

**Requisitos asociados**  
• RI-02 Saldos • RI-03 Órdenes de servicio  

**Descripción**  
El sistema validará el saldo del Aprendiz, reservará K-Tokens (congelamiento interno) y generará la Orden de Servicio con términos acordados.  

**Precondición**  
Existe una solicitud aceptada por el mentor.  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El sistema verifica saldo disponible del Aprendiz. |
| 2 | El sistema reserva (congela) el monto acordado. |
| 3 | El sistema genera la Orden de Servicio con folio y estado “activada”. |
| 4 | El sistema notifica a Aprendiz y Mentor. |

**Postcondición**  
Orden de Servicio activada y monto reservado.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 1 | Saldo insuficiente → el sistema rechaza y sugiere recarga. |
| 2 | Error al reservar → el sistema revierte y registra incidente. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 3 | ≤ 5 segundos |

**Frecuencia esperada**  
Media.  

**Comentarios**  
Sustituye la noción de “contrato inteligente” por orden centralizada y auditable.  

---

## RF–04 — Impartir clase y Confirmar calidad (con votación comunitaria opcional)

**Objetivos asociados**  
• OBJ-09 Controlar ejecución y validación de clase  

**Requisitos asociados**  
• RI-05 Historial • RI-03 Órdenes  

**Descripción**  
El Mentor imparte la clase; el Aprendiz confirma recepción/calidad y, si hay desacuerdo, se activa votación comunitaria o mediación.  

**Precondición**  
Orden de Servicio activada y clase agendada.  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El Mentor inicia y finaliza la clase en la plataforma. |
| 2 | El sistema registra finalización y solicita confirmación de calidad al Aprendiz. |
| 3 | El Aprendiz confirma satisfacción (o adjunta observaciones). |
| 4 | Si hay disputa, se envía a mediación/votación comunitaria. |

**Postcondición**  
Resultado listo para liquidación (aprobada o con fallo de mediación).  

**Excepciones**

| Paso | Acción |
|------|---------|
| 1 | No-show de alguna parte → el sistema marca incidente según políticas. |
| 4 | Falta de quórum/tiempo de mediación → el sistema aplica regla por defecto. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 2 | ≤ 3 segundos (registro) |

**Frecuencia esperada**  
Media.  

**Comentarios**  
Permite adjuntar evidencias (archivos/chat).  

---

## RF–05 — Liquidar Orden y Emitir Certificado

**Objetivos asociados**  
• OBJ-10 Automatizar pagos y certificaciones  

**Requisitos asociados**  
• RI-02 Saldos • RI-03 Órdenes • RI-04 Certificados • RI-05 Historial  

**Descripción**  
El sistema liquidará la Orden de Servicio (liberación de K-Tokens al Mentor) y emitirá el certificado digital al Aprendiz.  

**Precondición**  
Resultado de calidad aprobado (RF-04).  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El sistema ejecuta la liquidación interna de la orden. |
| 2 | El sistema libera K-Tokens al Mentor. |
| 3 | El sistema emite el certificado y lo asocia al Aprendiz. |
| 4 | El sistema actualiza reputaciones y notifica a las partes. |

**Postcondición**  
Pago liberado y certificado emitido.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 1 | Error en liquidación → el sistema reintenta/compensa y mantiene reserva. |
| 3 | Error al emitir certificado → el sistema reintenta y registra incidente. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 1–3 | ≤ 60 segundos (con reintentos) |

**Frecuencia esperada**  
Media.  

**Comentarios**  
Se registran referencias de liquidación y folio del certificado.  

---

# Requisitos No Funcionales (RNF)

---

## RNF–01 — Rendimiento

**Objetivos asociados**  
• OBJ-11 Optimizar tiempos de respuesta  

**Requisitos asociados**  
• Aplica transversalmente a RF-01…RF-20  

**Descripción**  
El sistema responderá eficientemente bajo concurrencia alta.  

**Precondición**  
N/A  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El usuario realiza operaciones típicas (login, búsqueda, generar orden). |
| 2 | El sistema procesa con colas/cache y devuelve respuesta dentro de SLA. |

**Postcondición**  
Respuestas dentro de SLA definidos.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 2 | Picos excepcionales → el sistema degrada elegantemente y prioriza operaciones críticas. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 1 | Login y búsqueda ≤ 3 s |
| 2 | Generación de orden ≤ 5 s |

**Frecuencia esperada**  
Alta.  

**Comentarios**  
Medir P95/P99 en dashboards.  

---

## RNF–02 — Disponibilidad

**Objetivos asociados**  
• OBJ-12 Mantener disponibilidad 24/7  

**Requisitos asociados**  
• Observabilidad y DRP  

**Descripción**  
La plataforma debe estar accesible de forma continua con ventanas de mantenimiento planificadas.  

**Precondición**  
N/A  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | Los usuarios consumen el servicio en cualquier horario. |
| 2 | Monitoreo y failover mantienen la disponibilidad. |

**Postcondición**  
Uptime dentro del objetivo.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 2 | Falla regional → se activa conmutación automática. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 2 | Uptime mensual ≥ 99.5 % |

**Frecuencia esperada**  
Continuo.  

**Comentarios**  
Multi-zona/auto-healing.  

---

## RNF–03 — Seguridad y Privacidad

**Objetivos asociados**  
• OBJ-13 Proteger datos y transacciones  

**Requisitos asociados**  
• RI-01, RI-05; gestión de sesiones/MFA  

**Descripción**  
Confidencialidad, integridad y disponibilidad de datos mediante controles técnicos y organizativos.  

**Precondición**  
N/A  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El usuario interactúa por canales cifrados (TLS). |
| 2 | El sistema aplica RBAC, cifrado en reposo y control de sesiones. |

**Postcondición**  
Datos protegidos y accesos auditables.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 2 | Detección de anomalías → bloqueo/rate-limit y alerta. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 2 | Revocación de sesión ≤ 5 s |

**Frecuencia esperada**  
Continuo.  

**Comentarios**  
Cumplimiento normativo (p. ej., RGPD/CCPA).  

---

## RNF–04 — Auditabilidad y Trazabilidad

**Objetivos asociados**  
• OBJ-14 Mantener registro verificable de acciones  

**Requisitos asociados**  
• RI-05 Historial operativo  

**Descripción**  
Toda acción relevante deberá ser registrable, consultable y sellada en tiempo.  

**Precondición**  
N/A  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | Las operaciones generan eventos de log firmados y correlacionados. |
| 2 | Un auditor consulta el historial y reconstruye la secuencia. |

**Postcondición**  
Trazabilidad completa de punta a punta.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 1 | Falla temporal de logging → cola de respaldo y reenvío garantizado. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 2 | Consulta típica ≤ 2 s |

**Frecuencia esperada**  
Media.  

**Comentarios**  
Retención mínima 90 días.  

---

## RNF–05 — Usabilidad y Accesibilidad

**Objetivos asociados**  
• OBJ-15 Asegurar accesibilidad a todo tipo de usuario  

**Requisitos asociados**  
• Pautas WCAG 2.1 AA  

**Descripción**  
Interfaz intuitiva, responsive y compatible con lectores de pantalla.  

**Precondición**  
N/A  

**Secuencia normal**

| Paso | Acción |
|------|---------|
| 1 | El usuario navega desde móvil o escritorio. |
| 2 | La UI adapta diseño y controles de accesibilidad. |

**Postcondición**  
Tareas completadas sin barreras.  

**Excepciones**

| Paso | Acción |
|------|---------|
| 2 | Dispositivo/versión no compatible → el sistema ofrece ruta de fallback. |

**Rendimiento**

| Paso | Cota de tiempo |
|------|----------------|
| 1 | LCP ≤ 2.5 s, TTI ≤ 3 s (3G rápido) |

**Frecuencia esperada**  
Alta.  

**Comentarios**  
Pruebas con usuarios y lector de pantalla.  


### 5.2.1 Diagrama de Casos de Uso (Explicación)


El sistema **SkillSwap 3.0** permite que el **Aprendiz** solicite clases y el **Mentor** las imparta.  
La **Plataforma** valida **K-Tokens**, genera **contratos inteligentes**, y tras la votación de calidad en la **DAO/Comunidad**, la **Blockchain** ejecuta el contrato, libera tokens al mentor y emite NFTs al aprendiz.  
Finalmente, se **actualizan los perfiles y reputaciones** y se envían **notificaciones automáticas**.

---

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

## RF–01 — Registrarse / Autenticarse
| Campo | Contenido |
|---|---|
| **Objetivos asociados** | • Crear/validar cuentas y sesiones seguras |
| **Requisitos asociados** | • RI–01 Perfiles de usuario • RI–05 Historial operativo |
| **Descripción** | El sistema permite registrar una nueva cuenta o autenticar a un usuario existente para habilitar el uso de las funciones. :contentReference[oaicite:2]{index=2} |
| **Precondición** | El usuario no está autenticado. |

**Secuencia normal**
| Paso | Acción |
|---|---|
| 1 | El usuario solicita registro o inicio de sesión. |
| 2 | El sistema solicita correo y contraseña o redirige a SSO. |
| 3 | El sistema valida credenciales y políticas (cuenta activa, 2FA si aplica). |
| 4 | El sistema crea la sesión y carga el perfil. |

**Postcondición**  
Usuario autenticado con sesión activa.

**Excepciones**
| Paso | Acción |
|---|---|
| 2 | Credenciales inválidas. |
| 3 | Cuenta desactivada. |
| 3 | SSO no disponible. |

**Rendimiento** Paso 3: ≤3s.  
**Frecuencia esperada:** Alta (varias veces/día).  
**Estabilidad:** Alta.  
**Comentarios:** Registrar accesos para auditoría.  

---

## RF–02 — Buscar habilidad y Solicitar clase
| Campo | Contenido |
|---|---|
| **Objetivos asociados** | • Emparejar Aprendiz–Mentor • Facilitar solicitud de clase |
| **Requisitos asociados** | • RI–01 Perfiles • RI–05 Historial |
| **Descripción** | El Aprendiz busca habilidades/mentores, configura fecha y modalidad, y envía una solicitud; el sistema notifica al mentor. |
| **Precondición** | Usuario autenticado (RF–01). |

**Secuencia normal**
| Paso | Acción |
|---|---|
| 1 | Buscar habilidad con filtros (modalidad, reputación). |
| 2 | Listar mentores disponibles. |
| 3 | Seleccionar mentor y proponer fecha/modalidad. |
| 4 | Registrar solicitud y enviar notificación. |

**Postcondición**  
Solicitud creada y visible.

**Excepciones**
| Paso | Acción |
|---|---|
| 1 | Sin resultados. |
| 4 | Notificación fallida (reintento). |

**Rendimiento:** ≤2s búsqueda.  
**Frecuencia:** Media-Alta.  
**Estabilidad:** Media.  
**Comentarios:** Guardar trazabilidad.  

---

## RF–03 — Validar K-Tokens y Generar contrato inteligente
| Campo | Contenido |
|---|---|
| **Objetivos asociados** | • Asegurar solvencia • Formalizar acuerdos |
| **Requisitos asociados** | • RI–02 Tokens • RI–03 Contratos |
| **Descripción** | Valida saldo, congela monto y genera contrato inteligente con términos acordados. |
| **Precondición** | Solicitud aceptada. |

**Secuencia normal**
| Paso | Acción |
|---|---|
| 1 | Verificar saldo K-Tokens. |
| 2 | Congelar monto. |
| 3 | Generar contrato con términos (fecha, costo, participantes). |
| 4 | Registrar contrato (estado: activado). |

**Postcondición:** Contrato activado y tokens congelados.  
**Excepciones:** Saldo insuficiente / error generación.  
**Rendimiento:** ≤5s.  
**Frecuencia:** Media.  
**Estabilidad:** Media.  
**Comentarios:** Guardar hash y auditoría.  

---

## RF–04 — Impartir clase, Confirmar recepción / calidad y Votación DAO
| Campo | Contenido |
|---|---|
| **Objetivos asociados** | • Ejecutar la clase • Verificar calidad |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | El Mentor imparte la clase; el Aprendiz confirma calidad y la DAO vota el resultado. |
| **Precondición** | Contrato activado y clase agendada. |

**Secuencia normal**
| Paso | Acción |
|---|---|
| 1 | Impartir clase. |
| 2 | Registrar finalización. |
| 3 | Confirmar recepción/calidad. |
| 4 | DAO vota resultado. |

**Postcondición:** Resultado listo para ejecutar contrato.  
**Excepciones:** No-show / Falta quórum DAO.  
**Rendimiento:** ≤3s registro.  
**Frecuencia:** Media.  
**Estabilidad:** Media.  
**Comentarios:** Adjuntar evidencias.  

---

## RF–05 — Ejecutar contrato, Liberar K-Tokens y Emitir NFT
| Campo | Contenido |
|---|---|
| **Objetivos asociados** | • Pago transparente • Certificación verificable |
| **Requisitos asociados** | • RI–02 Tokens • RI–03 Contratos • RI–04 NFTs • RI–05 Historial |
| **Descripción** | La Blockchain ejecuta el contrato, libera tokens y emite NFT de certificación. |
| **Precondición** | Resultado aprobado (RF–04). |

**Secuencia normal**
| Paso | Acción |
|---|---|
| 1 | Orden on-chain de ejecución. |
| 2 | Blockchain ejecuta y confirma tx. |
| 3 | Liberar K-Tokens al mentor. |
| 4 | Emitir NFT y registrar URI/txHash. |
| 5 | Actualizar reputación/perfil y notificar. |

**Postcondición:** Pago y NFT emitidos.  
**Excepciones:** Error on-chain / gas insuficiente / NFT fallido.  
**Rendimiento:** ≤60s con reintentos.  
**Frecuencia:** Media.  
**Estabilidad:** Media.  
**Comentarios:** Vincular txHash en historial.  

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

### RNF–06 — Escalabilidad
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Plataforma |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-11, OBJ-12 |
| **Descripción** | Escalado horizontal de servicios críticos. |
| **Criterios de Aceptación** | P95 con degradación <10% ante picos ×10. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Auto-scaling y colas. |

---

### RNF–07 — Resiliencia y Recuperación ante Desastres (DRP)
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Operaciones |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-12, OBJ-14 |
| **Descripción** | Continuidad del negocio con fallos regionales. |
| **Criterios de Aceptación** | RPO ≤ 15 min, RTO ≤ 1 h, backups multi-región. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Pruebas trimestrales. |

---

### RNF–08 — Observabilidad (Logs, Métricas, Trazas)
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos/DevOps |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-14 |
| **Descripción** | Logs, métricas y trazas distribuidas. |
| **Criterios de Aceptación** | Retención 90 días, correlación de requests. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Dashboards P95/P99. |

---

### RNF–09 — Compatibilidad de Navegadores/Dispositivos
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Frontend |
| **Fuentes** | WCAG/UI |
| **Objetivos Asociados** | OBJ-15 |
| **Descripción** | Funcionamiento consistente en navegadores modernos y móviles. |
| **Criterios de Aceptación** | Últimas 2 versiones; responsive. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Pruebas reales. |

---

### RNF–10 — Portabilidad y Contenedorización
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | DevOps |
| **Fuentes** | — |
| **Objetivos Asociados** | OBJ-11 |
| **Descripción** | Despliegue reproducible con contenedores e IaC. |
| **Criterios de Aceptación** | Staging=Prod; provisionamiento <30 min. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Versionado de infra. |

---

### RNF–11 — Gestión de Claves y Secretos
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | OWASP |
| **Objetivos Asociados** | OBJ-13 |
| **Descripción** | Custodia de llaves (API/firma/cifrado). |
| **Criterios de Aceptación** | Secret manager/HSM; rotación; RBAC. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Auditoría de accesos. |

---

### RNF–12 — Protección contra Fraude y Abusos
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-13, OBJ-14 |
| **Descripción** | Detección de anomalías (multi-cuentas, spam, brigadas). |
| **Criterios de Aceptación** | Rate-limit; blocklists; scoring de riesgo; revisión humana. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | Métricas de falsos positivos. |

---

### RNF–13 — Mantenibilidad y Calidad de Código
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Ingeniería |
| **Fuentes** | DevEx |
| **Objetivos Asociados** | OBJ-11 |
| **Descripción** | Código modular, probado y documentado. |
| **Criterios de Aceptación** | Cobertura ≥70%; linters; MTTR < 1 día. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Revisiones de par. |

---

### RNF–14 — Cumplimiento Legal y Privacidad
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Legal |
| **Fuentes** | RGPD/CCPA |
| **Objetivos Asociados** | OBJ-13 |
| **Descripción** | Adecuación normativa de datos y consumo. |
| **Criterios de Aceptación** | Consentimiento granular; DSR; registro de propósitos. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | DPIA cuando aplique. |

---

### RNF–15 — Retención y Ciclo de Vida de Datos
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-14 |
| **Descripción** | Políticas de retención/borrado seguro por tipo de dato. |
| **Criterios de Aceptación** | TTL por colección; borrado verificable; registros de eliminación. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Congelamiento por disputa. |

---

### RNF–16 — Eficiencia y Costos (Green IT)
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Operaciones |
| **Fuentes** | — |
| **Objetivos Asociados** | OBJ-11 |
| **Descripción** | Optimización de cómputo y almacenamiento. |
| **Criterios de Aceptación** | Coste por transacción objetivo; jobs off-peak. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Alertas presupuestales. |

---

### RNF–17 — Seguridad de Sesiones y MFA
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | OWASP |
| **Objetivos Asociados** | OBJ-13 |
| **Descripción** | Protección de sesión, revocación y MFA. |
| **Criterios de Aceptación** | Cookies httpOnly/SameSite; rotación; TOTP/WebAuthn. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Alertas de login. |

---

### RNF–18 — Rendimiento Frontend
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Frontend |
| **Fuentes** | Web Perf |
| **Objetivos Asociados** | OBJ-11, OBJ-15 |
| **Descripción** | Carga rápida y fluida. |
| **Criterios de Aceptación** | LCP ≤ 2.5s, TTI ≤ 3s (3G rápido), lazy-load. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Imágenes optimizadas/CDN. |

---

### RNF–19 — Integridad y Consistencia de Datos
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-14 |
| **Descripción** | Consistencia entre tokens, contratos y NFTs. |
| **Criterios de Aceptación** | Idempotencia; colas “exactly-once lógico”; compensaciones. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Patrón Sagas. |

---

### RNF–20 — Documentación y API Pública
| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Plataforma |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-11, OBJ-14 |
| **Descripción** | Portal con documentación para usuarios y API para integraciones. |
| **Criterios de Aceptación** | OpenAPI, ejemplos, versionado, límites de uso. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Claves de sandbox. |