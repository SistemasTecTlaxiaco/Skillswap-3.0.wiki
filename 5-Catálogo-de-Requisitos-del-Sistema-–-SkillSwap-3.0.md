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

### RF–01 — Registrar / Autenticar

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

### RF–06 — Gestión de Perfil y Habilidades

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Perfil |
| **Objetivos asociados** | • OBJ–01 Gestionar perfiles de usuario <br>• OBJ–02 Actualizar información personal |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–05 Historial |
| **Descripción** | Permite editar la información personal, biografía, habilidades, foto, idiomas, zona horaria y tarifa base. |
| **Precondición** | El usuario debe estar autenticado. |
| **Secuencia normal** | 1. El usuario accede a la sección "Perfil". <br>2. El sistema muestra la información actual. <br>3. El usuario realiza cambios. <br>4. El sistema valida y guarda la información. |
| **Postcondición** | Los cambios quedan actualizados y almacenados correctamente. |
| **Excepciones** | 1. Campos obligatorios vacíos → el sistema solicita corrección. <br>2. Error de conexión → se reintenta guardar. |
| **Rendimiento** | Guardado ≤ 3 s. |
| **Frecuencia esperada** | Baja–Media |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Sincroniza reputación, idiomas y disponibilidad. |

---

### RF–07 — Calendario y Disponibilidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Agenda |
| **Objetivos asociados** | • OBJ–07 Coordinar reservas <br>• OBJ–09 Controlar programación |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Permite a los mentores definir horarios disponibles y a los aprendices reservar clases con conversión de zonas horarias. |
| **Precondición** | Usuario con rol válido autenticado. |
| **Secuencia normal** | 1. El mentor configura su disponibilidad. <br>2. El aprendiz consulta franjas disponibles. <br>3. El sistema convierte las zonas horarias. <br>4. El aprendiz confirma la reserva. |
| **Postcondición** | La clase queda registrada en el calendario. |
| **Excepciones** | 1. Sin horarios configurados → sugerencias automáticas. <br>2. Error de zona → usar UTC por defecto. |
| **Rendimiento** | Paso 3 ≤ 2 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Media |
| **Comentarios** | Sincroniza con historial y notificaciones. |

---

### RF–08 — Mensajería y Archivos

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Comunicación |
| **Objetivos asociados** | • OBJ–07 Comunicación directa <br>• OBJ–09 Interacción mentor–aprendiz |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Chat entre Aprendiz y Mentor en tiempo real con envío de archivos y control de lectura. |
| **Precondición** | Ambos usuarios autenticados con clase activa. |
| **Secuencia normal** | 1. El usuario abre el chat. <br>2. El sistema carga historial. <br>3. El usuario envía mensaje o archivo. <br>4. El sistema entrega y marca como leído. |
| **Postcondición** | Mensajes almacenados en el historial. |
| **Excepciones** | 1. Archivo no permitido → rechazo. <br>2. Desconexión → reintento automático. |
| **Rendimiento** | Entrega ≤ 1 s |
| **Frecuencia esperada** | Alta |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Media |
| **Comentarios** | Moderación automática y registro de eventos. |

---

### RF–09 — Notificaciones Multicanal

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Eventos |
| **Objetivos asociados** | • OBJ–05 Alertar eventos <br>• OBJ–12 Comunicación oportuna |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Envía alertas por email, push o SMS sobre solicitudes, clases y órdenes. |
| **Precondición** | Usuario con canales configurados. |
| **Secuencia normal** | 1. Ocurre un evento. <br>2. Se genera mensaje. <br>3. Se selecciona canal preferido. <br>4. Se envía y registra. |
| **Postcondición** | Notificación entregada y registrada. |
| **Excepciones** | 1. Error de envío → reintento automático o canal alternativo. |
| **Rendimiento** | Envío ≤ 2 s |
| **Frecuencia esperada** | Alta |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Permite resumen diario de notificaciones. |

---

### RF–10 — Cancelaciones y Reprogramaciones

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Políticas |
| **Objetivos asociados** | • OBJ–08 Políticas de uso <br>• OBJ–09 Controlar tiempos |
| **Requisitos asociados** | • RI–03 Órdenes <br>• RI–05 Historial |
| **Descripción** | Permite cancelar o reprogramar clases según políticas de reembolso y penalización. |
| **Precondición** | Clase agendada. |
| **Secuencia normal** | 1. Solicitud de cancelación o cambio. <br>2. Validación de políticas. <br>3. Actualización de estado. <br>4. Notificación al mentor o aprendiz. |
| **Postcondición** | Clase cancelada o reagendada correctamente. |
| **Excepciones** | 1. Fuera de plazo → penalización. <br>2. Error de actualización → rollback. |
| **Rendimiento** | Paso 3 ≤ 3 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Media |
| **Comentarios** | Ajuste automático de tokens reservados. |

---

### RF–11 — Gestión de Disputas y Mediación

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – DAO/Moderación |
| **Objetivos asociados** | • OBJ–09 Resolver disputas <br>• OBJ–14 Moderación comunitaria |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–03 Órdenes <br>• RI–05 Historial |
| **Descripción** | Apertura de disputas con evidencias y resolución mediante mediación o votación. |
| **Precondición** | Orden con resultado no conforme. |
| **Secuencia normal** | 1. Presentar disputa. <br>2. Subir evidencias. <br>3. Evaluación y dictamen. <br>4. Actualización de saldos. |
| **Postcondición** | Disputa cerrada con resolución. |
| **Excepciones** | 1. Evidencia inválida → solicitud de reenvío. <br>2. Falta de quórum → decisión automática. |
| **Rendimiento** | Resolución ≤ 10 s |
| **Frecuencia esperada** | Baja |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | SLA de resolución y registro completo. |

---

### RF–12 — Verificación de Identidad (KYC)

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | PR6 – KYC |
| **Objetivos asociados** | • OBJ–06 Seguridad de acceso <br>• OBJ–13 Prevención de fraude |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–05 Historial |
| **Descripción** | Permite validar la identidad del usuario mediante documentos oficiales, selfie y verificación automática o manual. |
| **Precondición** | Cuenta registrada y correo verificado. |
| **Secuencia normal** | 1. El usuario carga sus documentos y selfie. <br>2. El sistema valida formato y coincidencia facial. <br>3. El sistema aprueba o rechaza la verificación. <br>4. Actualiza el estado de la cuenta. |
| **Postcondición** | La cuenta queda marcada como verificada o rechazada. |
| **Excepciones** | 1. Documento ilegible → solicitar reenvío. <br>2. Falla del motor automático → revisión manual. |
| **Rendimiento** | Validación ≤ 60 s |
| **Frecuencia esperada** | Una vez por usuario |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | Mejora la confianza entre usuarios y reduce el fraude. |

---

### RF–13 — Recuperación de Cuenta y Sesiones

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Autenticación |
| **Fuentes** | PR6 – Seguridad de cuenta |
| **Objetivos asociados** | • OBJ–06 Controlar accesos |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–05 Historial |
| **Descripción** | Permite restablecer contraseñas, cerrar sesiones remotas y revocar accesos no autorizados. |
| **Precondición** | Usuario con correo verificado. |
| **Secuencia normal** | 1. El usuario solicita recuperación. <br>2. El sistema envía enlace o token temporal. <br>3. El usuario establece una nueva contraseña. <br>4. Se invalidan sesiones previas. |
| **Postcondición** | El usuario recupera el acceso de forma segura. |
| **Excepciones** | 1. Correo no verificado → se solicita validación. <br>2. Token expirado → generar nuevo. |
| **Rendimiento** | Respuesta ≤ 5 s |
| **Frecuencia esperada** | Ocasional |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | MFA recomendado y registro de IPs. |

---

### RF–14 — Sistema de Reputación y Badges

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Reputación |
| **Fuentes** | PR6 – Reputación |
| **Objetivos asociados** | • OBJ–03 Evaluar desempeño <br>• OBJ–04 Reconocimiento digital |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–04 Certificados <br>• RI–05 Historial |
| **Descripción** | Calcula la reputación de los usuarios y otorga insignias automáticamente según desempeño y evaluación DAO. |
| **Precondición** | Haber completado al menos una clase calificada. |
| **Secuencia normal** | 1. El sistema recopila calificaciones. <br>2. Calcula promedio y métricas. <br>3. Asigna badges o niveles. <br>4. Actualiza el perfil. |
| **Postcondición** | Reputación actualizada y visible en el perfil. |
| **Excepciones** | 1. Datos incompletos → cálculo aplazado. <br>2. Error de sincronización → recálculo automático. |
| **Rendimiento** | Cálculo ≤ 10 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Aplica mecanismos anti-manipulación. |

---

### RF–15 — Panel Administrativo y Moderación

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Operación |
| **Fuentes** | PR6 – Administración |
| **Objetivos asociados** | • OBJ–14 Supervisar calidad y seguridad |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Permite a administradores y moderadores gestionar reportes, revisar cuentas y aplicar sanciones. |
| **Precondición** | Usuario con rol administrativo. |
| **Secuencia normal** | 1. El moderador accede al panel. <br>2. Consulta reportes y métricas. <br>3. Aplica acciones (bloqueo, advertencia, restauración). <br>4. Registra la acción. |
| **Postcondición** | La acción administrativa queda registrada. |
| **Excepciones** | 1. Permiso insuficiente → denegado. <br>2. Error al aplicar → rollback y registro. |
| **Rendimiento** | Acciones ≤ 2 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | Accesos controlados por roles. |

---

### RF–16 — Reportes y Analítica

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos |
| **Fuentes** | PR6 – Métricas |
| **Objetivos asociados** | • OBJ–11 Analizar rendimiento <br>• OBJ–14 Generar indicadores |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Permite generar reportes y KPIs de uso, satisfacción y cancelaciones exportables a CSV/JSON. |
| **Precondición** | Usuario con permisos de análisis. |
| **Secuencia normal** | 1. Seleccionar filtros o periodos. <br>2. Generar KPIs. <br>3. Mostrar resultados. <br>4. Exportar. |
| **Postcondición** | Reporte generado y descargado. |
| **Excepciones** | 1. Sin datos → mensaje informativo. <br>2. Error de exportación → reintento. |
| **Rendimiento** | Generación ≤ 5 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Reportes automáticos o manuales. |

---

### RF–17 — Catálogo de Clases/Paquetes

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Ofertas |
| **Fuentes** | PR6 – Catálogo |
| **Objetivos asociados** | • OBJ–02 Ofrecer clases y paquetes |
| **Requisitos asociados** | • RI–05 Historial |
| **Descripción** | Publicación y edición de clases o paquetes con duración, modalidad y precio. |
| **Precondición** | Usuario autenticado con rol mentor o admin. |
| **Secuencia normal** | 1. Acceder al catálogo. <br>2. Crear o editar clase. <br>3. Validar datos. <br>4. Publicar. |
| **Postcondición** | Clase publicada y visible. |
| **Excepciones** | 1. Campos faltantes → aviso. <br>2. Error de guardado → reintento. |
| **Rendimiento** | Guardado ≤ 3 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Media |
| **Comentarios** | Permite filtros por categoría. |

---

### RF–18 — Membresías y Beneficios

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Monetización |
| **Fuentes** | PR6 – Membresías |
| **Objetivos asociados** | • OBJ–10 Incentivar participación |
| **Requisitos asociados** | • RI–02 Saldos <br>• RI–05 Historial |
| **Descripción** | Permite adquirir membresías con beneficios como descuentos o prioridad de clase. |
| **Precondición** | Usuario autenticado. |
| **Secuencia normal** | 1. Consultar planes. <br>2. Elegir membresía. <br>3. Pagar con tokens. <br>4. Activar beneficios. |
| **Postcondición** | Membresía activa y aplicada. |
| **Excepciones** | 1. Pago fallido → reintentar. <br>2. Error de activación → reversión. |
| **Rendimiento** | Activación ≤ 4 s |
| **Frecuencia esperada** | Baja |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | Beneficios visibles en el perfil. |

---

### RF–19 — On/Off-Ramp de K-Tokens (Fiat ⇄ K-Tokens)

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Pagos |
| **Fuentes** | PR6 – Pasarelas |
| **Objetivos asociados** | • OBJ–10 Gestionar intercambios financieros |
| **Requisitos asociados** | • RI–02 Saldos |
| **Descripción** | Permite convertir moneda tradicional a K-Tokens y viceversa mediante proveedores externos. |
| **Precondición** | Usuario verificado (KYC). |
| **Secuencia normal** | 1. Seleccionar operación (compra/venta). <br>2. Calcular tasa y comisión. <br>3. Ejecutar con proveedor. <br>4. Actualizar saldo. |
| **Postcondición** | Conversión reflejada en cuenta. |
| **Excepciones** | 1. Tasa no disponible → cancelar. <br>2. Error de proveedor → revertir. |
| **Rendimiento** | Procesamiento ≤ 15 s |
| **Frecuencia esperada** | Media |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Media |
| **Comentarios** | Registro de tasas y auditoría. |

---

### RF–20 — Portabilidad de Datos del Usuario

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Plataforma |
| **Fuentes** | PR6 – Cumplimiento |
| **Objetivos asociados** | • OBJ–13 Protección de datos <br>• OBJ–14 Transparencia |
| **Requisitos asociados** | • RI–01 Perfiles <br>• RI–04 Certificados <br>• RI–05 Historial |
| **Descripción** | Permite descargar todos los datos personales, historial y certificados en formatos JSON, CSV o PDF. |
| **Precondición** | Usuario autenticado. |
| **Secuencia normal** | 1. Abrir la opción "Mis datos". <br>2. Seleccionar tipo de información. <br>3. Generar exportación. <br>4. Descargar archivo. |
| **Postcondición** | Datos exportados correctamente. |
| **Excepciones** | 1. Error de generación → reintento. <br>2. Archivo corrupto → regenerar. |
| **Rendimiento** | Generación ≤ 8 s |
| **Frecuencia esperada** | Ocasional |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Cumple con políticas de privacidad y retención de datos. |

---

## 5.2 Requisitos no Funcionales (RNF)

### RNF–01 — Rendimiento

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Métricas y rendimiento |
| **Objetivos asociados** | • OBJ-11 Optimizar tiempos de respuesta |
| **Requisitos asociados** | • Transversal a RF-01 … RF-20 |
| **Descripción** | El sistema deberá responder eficientemente bajo concurrencia alta; login y búsqueda ≤ 3 s; generación de orden ≤ 5 s (P95). |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Monitoreo P95/P99 y SLAs por operación. |

---

### RNF–02 — Disponibilidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Operaciones |
| **Fuentes** | PR6 – Disponibilidad |
| **Objetivos asociados** | • OBJ-12 Mantener disponibilidad 24/7 |
| **Requisitos asociados** | • Observabilidad • DRP |
| **Descripción** | Uptime mensual ≥ 99.5 % con conmutación automática entre zonas y ventanas de mantenimiento planificadas. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Alertamiento 24/7 y escalamiento por niveles. |

---

### RNF–03 — Seguridad y Privacidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Seguridad |
| **Fuentes** | OWASP • PR6 – Seguridad |
| **Objetivos asociados** | • OBJ-13 Proteger datos y transacciones |
| **Requisitos asociados** | • RI-01 • RI-05 |
| **Descripción** | Cifrado TLS en tránsito y reposo, RBAC, gestión de sesiones y MFA opcional; revocación ≤ 5 s. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Cumplimiento RGPD/CCPA. |

---

### RNF–04 — Auditabilidad y Trazabilidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Datos / DevOps |
| **Fuentes** | PR6 – Auditoría |
| **Objetivos asociados** | • OBJ-14 Registro verificable |
| **Requisitos asociados** | • RI-05 Historial |
| **Descripción** | Logs firmados con sellado de tiempo y correlación; consultas ≤ 2 s; retención ≥ 90 días. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Protección contra alteración y colas de respaldo. |

---

### RNF–05 — Usabilidad y Accesibilidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-13) |
| **Autores** | Frontend |
| **Fuentes** | WCAG 2.1 |
| **Objetivos asociados** | • OBJ-15 Accesibilidad para todos |
| **Requisitos asociados** | • UI responsive |
| **Descripción** | Interfaz intuitiva y adaptable; compatible con lectores de pantalla; LCP ≤ 2.5 s; TTI ≤ 3 s en 3G rápido. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Pruebas con NVDA y JAWS. |

---

### RNF–06 — Escalabilidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Plataforma |
| **Fuentes** | PR6 – Arquitectura |
| **Objetivos asociados** | • OBJ-11 • OBJ-12 |
| **Requisitos asociados** | • Microservicios / Auto-scaling |
| **Descripción** | Escalado horizontal automático con degradación < 10 % ante picos ×10. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Uso de Kubernetes y colas de mensajería. |

---

### RNF–07 — Resiliencia y DRP

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Operaciones |
| **Fuentes** | PR6 – Continuidad |
| **Objetivos asociados** | • OBJ-12 • OBJ-14 |
| **Requisitos asociados** | • Backups multi-región |
| **Descripción** | RPO ≤ 15 min y RTO ≤ 1 h con pruebas trimestrales y replicación geográfica. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Procedimientos auditados anualmente. |

---

### RNF–08 — Observabilidad (Logs, Métricas, Trazas)

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos / DevOps |
| **Fuentes** | PR6 – Observabilidad |
| **Objetivos asociados** | • OBJ-14 |
| **Requisitos asociados** | • Retención 90 días |
| **Descripción** | Dashboards en tiempo real con correlación de requests; latencia ≤ 5 s. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | KPIs P95/P99 visibles en paneles. |

---

### RNF–09 — Compatibilidad de Navegadores y Dispositivos

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Frontend |
| **Fuentes** | UI / QA |
| **Objetivos asociados** | • OBJ-15 |
| **Requisitos asociados** | • Responsive / Testing |
| **Descripción** | Soporte a las 2 últimas versiones de navegadores principales y móviles; aviso de versión no soportada. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Probado en Chrome, Edge, Firefox y Safari. |

---

### RNF–10 — Portabilidad y Contenedorización

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | DevOps |
| **Fuentes** | IaC / CI-CD |
| **Objetivos asociados** | • OBJ-11 |
| **Requisitos asociados** | • Pipelines CI/CD |
| **Descripción** | Despliegue reproducible con contenedores e infraestructura como código; provisionamiento ≤ 30 min. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Staging≈Prod y versionado de infraestructura. |

---

### RNF–11 — Gestión de Claves y Secretos

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | OWASP |
| **Objetivos asociados** | • OBJ-13 |
| **Requisitos asociados** | • Secret manager / HSM |
| **Descripción** | Custodia de llaves (API, firma, cifrado) con rotación periódica y RBAC auditado. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Registro de uso y alertas de acceso. |

---

### RNF–12 — Protección contra Fraude y Abusos

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Seguridad |
| **Fuentes** | PR6 – Riesgos |
| **Objetivos asociados** | • OBJ-13 • OBJ-14 |
| **Requisitos asociados** | • Rate-limit • Blocklists |
| **Descripción** | Detección de anomalías (multi-cuentas, spam, brigadas) con scoring de riesgo y revisión humana. |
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
| **Objetivos asociados** | • OBJ-11 |
| **Requisitos asociados** | • Linters • Pruebas |
| **Descripción** | Código modular, probado y documentado; cobertura ≥ 70 %; MTTR < 1 día. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Revisiones de par obligatorias. |

---

### RNF–14 — Cumplimiento Legal y Privacidad

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Legal |
| **Fuentes** | RGPD / CCPA |
| **Objetivos asociados** | • OBJ-13 |
| **Requisitos asociados** | • DSR • Consentimiento |
| **Descripción** | Adecuación normativa de datos y tratamiento; consentimiento granular y registro de propósitos. |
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
| **Fuentes** | PR6 – Retención |
| **Objetivos asociados** | • OBJ-14 |
| **Requisitos asociados** | • TTL por colección |
| **Descripción** | Políticas de retención y borrado seguro por tipo de dato; registro de eliminación verificable. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Congelamiento de datos por disputa. |

---

### RNF–16 — Eficiencia y Costos (Green IT)

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Operaciones |
| **Fuentes** | FinOps |
| **Objetivos asociados** | • OBJ-11 |
| **Requisitos asociados** | • Presupuestos / KPIs |
| **Descripción** | Optimización de cómputo y almacenamiento; coste por transacción objetivo y tareas off-peak. |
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
| **Objetivos asociados** | • OBJ-13 |
| **Requisitos asociados** | • Cookies httpOnly/SameSite • Rotación |
| **Descripción** | Protección de sesión, revocación, detección de anomalías y MFA (TOTP / WebAuthn). |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Alertas de inicio de sesión. |

---

### RNF–18 — Rendimiento Frontend

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Frontend |
| **Fuentes** | Web Perf |
| **Objetivos asociados** | • OBJ-11 • OBJ-15 |
| **Requisitos asociados** | • Optimización / Assets |
| **Descripción** | Carga rápida (LCP ≤ 2.5 s, TTI ≤ 3 s en 3G rápido); lazy-load y CDN de imágenes. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Seguimiento en dashboards de rendimiento. |

---

### RNF–19 — Integridad y Consistencia de Datos

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Datos |
| **Fuentes** | PR6 – Consistencia |
| **Objetivos asociados** | • OBJ-14 |
| **Requisitos asociados** | • Idempotencia • Sagas |
| **Descripción** | Consistencia entre tokens, órdenes y certificados con colas exactly-once y compensaciones. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Validaciones cruzadas. |

---

### RNF–20 — Documentación y API Pública

| **Campo** | **Descripción** |
|---|---|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Plataforma |
| **Fuentes** | PR6 – Documentación |
| **Objetivos asociados** | • OBJ-11 • OBJ-14 |
| **Requisitos asociados** | • OpenAPI • Versionado |
| **Descripción** | El sistema deberá incluir un portal con documentación técnica para usuarios y desarrolladores, junto con una API pública con ejemplos, límites de uso y versionado. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Diseño |
| **Estabilidad** | Alta |
| **Comentarios** | Se deben ofrecer claves de sandbox y ejemplos de integración en distintos lenguajes. |

---

### 5.2.3 Casos de uso del sistema — formato extendido

(Se incluye cada tabla con estructura: *Objetivos asociados, Requisitos asociados, Descripción, Precondición, Secuencia normal, Postcondición, Excepciones, Rendimiento, Frecuencia esperada, Estabilidad, Comentarios.*)

---


