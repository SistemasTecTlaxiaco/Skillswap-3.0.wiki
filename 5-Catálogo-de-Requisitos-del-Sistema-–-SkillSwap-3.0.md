## 5.2 Requisitos Funcionales (RF)

---

### RF–06 — Información para Editar Perfil de Usuario (Actualizar / Cancelar)

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Proceso de Negocio Mejorado |
| **Objetivos Asociados** | OBJ-01: Gestionar registro y actualización de usuarios |
| **Requisitos Asociados** | RI-01, RI-05 |
| **Descripción** | Información que permite al usuario modificar sus datos personales, habilidades o preferencias, con opciones de **Actualizar** o **Cancelar** los cambios realizados. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Garantiza que los datos estén siempre actualizados y editables de forma segura. |

---

### RF–07 — Información para Votación de Clase

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – DAO y Evaluación |
| **Objetivos Asociados** | OBJ-03: Gestionar reputación |
| **Requisitos Asociados** | RI-04, RI-05 |
| **Descripción** | Información que permite emitir votaciones sobre clases finalizadas, valorando desempeño, puntualidad y calidad del mentor o aprendiz. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Los votos actualizan la reputación y generan insignias automáticas. |

---

### RF–08 — Información para Cancelar Clase

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Gestión de Clases |
| **Objetivos Asociados** | OBJ-09: Organizar clases |
| **Requisitos Asociados** | RI-02, RI-05 |
| **Descripción** | Información que permite cancelar una clase programada, notificando al participante afectado y liberando los recursos o tokens asociados. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Incluye verificación previa y registro del motivo de cancelación. |

---

### RF–09 — Información del Sistema de Mensajería Interna

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Comunicación |
| **Objetivos Asociados** | OBJ-04: Gestionar comunicación entre usuarios |
| **Requisitos Asociados** | RI-05 |
| **Descripción** | Información que permite enviar y recibir mensajes entre mentores y aprendices antes, durante o después de una clase. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Implementa cifrado y registro de actividad para auditoría. |

---

### RF–10 — Información del Sistema de Notificaciones

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Eventos de Plataforma |
| **Objetivos Asociados** | OBJ-09: Mantener informados a los usuarios |
| **Requisitos Asociados** | RI-05 |
| **Descripción** | Información que genera alertas automáticas sobre solicitudes, clases, cancelaciones y votaciones DAO. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Disponible vía web push, correo o notificaciones móviles. |

---

### RF–11 — Información del Sistema de Reputación y Badges

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – DAO y Evaluación |
| **Objetivos Asociados** | OBJ-03: Gestionar reputación |
| **Requisitos Asociados** | RI-01, RI-05 |
| **Descripción** | Información que asigna puntuaciones, logros o insignias a los usuarios según evaluaciones y desempeño. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Incentiva la calidad y el compromiso de los participantes. |

---

### RF–12 — Información para Filtrado Avanzado de Búsqueda

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Matching Engine |
| **Objetivos Asociados** | OBJ-02: Gestionar intercambio de habilidades |
| **Requisitos Asociados** | RI-01 |
| **Descripción** | Información que permite buscar habilidades o mentores mediante filtros como idioma, nivel, reputación o costo. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Mejora la precisión del emparejamiento y la experiencia de búsqueda. |

---

### RF–13 — Información para Gestión de Calendario

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Agendamiento |
| **Objetivos Asociados** | OBJ-09: Organizar clases |
| **Requisitos Asociados** | RI-01, RI-05 |
| **Descripción** | Información que sincroniza las clases y recordatorios con el calendario personal del usuario (Google Calendar / iCal). |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Permite notificaciones automáticas de inicio o cambio de clase. |

---

### RF–14 — Información del Sistema de Soporte y Feedback

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Atención al Usuario |
| **Objetivos Asociados** | OBJ-14: Mejorar soporte |
| **Requisitos Asociados** | RI-05 |
| **Descripción** | Información que permite registrar incidencias, sugerencias y dar seguimiento a solicitudes de ayuda. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Genera un ticket y envía confirmación al usuario. |

---

### RF–15 — Información para Exportar Historial y Certificados

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.1 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Módulo Blockchain |
| **Objetivos Asociados** | OBJ-10: Evidenciar aprendizaje |
| **Requisitos Asociados** | RI-04, RI-05 |
| **Descripción** | Información que permite generar certificados NFT o reportes de historial académico en formato PDF o JSON verificable. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Aporta trazabilidad y validación descentralizada. |


---
### RF–16 — Información del Sistema de K–Tokens

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Economía Interna |
| **Objetivos Asociados** | OBJ-12: Gestionar recompensas y transacciones |
| **Requisitos Asociados** | RI-02, RI-05 |
| **Descripción** | Información que administra el uso de K–Tokens dentro de la plataforma para recompensas, pagos, bonificaciones o participación en votaciones DAO. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Registra saldos, movimientos y canjes de tokens. |

---

## 5.3 Requisitos No Funcionales (RNF)

### RNF–06 — Compatibilidad Multiplataforma

| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Interfaz |
| **Objetivos Asociados** | OBJ-16: Acceso desde cualquier dispositivo |
| **Descripción** | La plataforma debe funcionar correctamente en navegadores modernos y móviles (Android/iOS). |
| **Criterios de Aceptación** | Chrome ≥ v110, Firefox ≥ v100, Safari ≥16, Android 12+, iOS 15+. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Requiere pruebas cruzadas en dispositivos reales. |

---

### RNF–07 — Escalabilidad
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-17: Crecimiento sostenible |
| **Descripción** | El sistema deberá soportar incremento de usuarios y transacciones sin pérdida de rendimiento. |
| **Criterios de Aceptación** | Soportar +5000 usuarios concurrentes sin degradación >10%. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Escalamiento horizontal en microservicios. |

---

### RNF–08 — Mantenibilidad
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-18: Facilitar mantenimiento |
| **Descripción** | El código y documentación deben permitir correcciones y mejoras rápidas. |
| **Criterios de Aceptación** | Documentación ≥80 %, tests unitarios ≥70 %. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Basado en CI/CD y versionado semántico. |

---

### RNF–09 — Respaldo y Recuperación
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Infraestructura |
| **Objetivos Asociados** | OBJ-19: Prevenir pérdida de datos |
| **Descripción** | Copias automáticas de seguridad y plan de recuperación ante fallos. |
| **Criterios de Aceptación** | Backup diario y restauración ≤1 h. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Uso de almacenamiento redundante. |

---

### RNF–10 — Interoperabilidad
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-20: Integrarse con servicios externos |
| **Descripción** | Compatible con APIs externas, blockchain y wallets. |
| **Criterios de Aceptación** | REST/JSON + OAuth 2.0. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Uso de API Gateway seguro. |

---

### RNF–11 — Portabilidad
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-21: Despliegue multiplataforma |
| **Descripción** | Ejecutable en Linux y Windows sin cambios de código. |
| **Criterios de Aceptación** | Docker universal y configuración por variables. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Despliegue en Docker/Kubernetes. |

---

### RNF–12 — Tolerancia a Fallos
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 |
| **Objetivos Asociados** | OBJ-22: Garantizar continuidad |
| **Descripción** | La arquitectura debe seguir operando ante fallos parciales. |
| **Criterios de Aceptación** | Uptime ≥99.8 %, failover automático. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Clustering y balanceo. |

---

### RNF–13 — Localización y Multilenguaje
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Internacionalización |
| **Objetivos Asociados** | OBJ-23: Alcance global |
| **Descripción** | Soporta varios idiomas y formatos regionales. |
| **Criterios de Aceptación** | Español / Inglés / Francés. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Archivos de traducción JSON. |

---

### RNF–14 — Eficiencia Energética
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Sostenibilidad |
| **Objetivos Asociados** | OBJ-24: Reducir consumo de recursos |
| **Descripción** | Optimiza procesos para minimizar uso de CPU y red. |
| **Criterios de Aceptación** | CPU ≤50 % bajo carga media. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Basado en buenas prácticas Green IT. |

---

### RNF–15 — Cumplimiento Normativo
| **Campo** | **Descripción** |
|------------|----------------|
| **Versión** | 1.0 (2025-10-28) |
| **Autores** | Equipo SkillSwap 3.0 |
| **Fuentes** | PR6 – Legal y Privacidad |
| **Objetivos Asociados** | OBJ-25: Cumplir normas de protección de datos |
| **Descripción** | Cumple con RGPD, LOPD y normativas blockchain. |
| **Criterios de Aceptación** | Consentimiento explícito y eliminación segura. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Supervisado por oficial de privacidad. |
