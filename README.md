# Cristian Pinilla

**Administrador de Infraestructura Cloud / AI Automation Architect**

> No solo implemento RAG o modelos puntuales — diseño y llevo a producción productos completos donde la IA es un componente más del sistema, con la misma disciplina de seguridad, arquitectura y operación que cualquier otro sistema crítico.

Construí y opero en producción tres consolas cloud propias — una por nube (AWS, Azure, GCP) — con un asistente de IA que administra la infraestructura con permisos graduados y aprobación humana explícita antes de ejecutar cualquier cambio, y un cuarto sistema que las orquesta a las tres a la vez, comparando costo y seguridad en tiempo real. En paralelo, tengo un portal médico-paciente real, con login federado de Google, videollamada y agenda, corriendo con usuarios reales desde hace meses.

---

## 🔥 Ember — CloudConsole AWS: multi-cuenta con seguridad graduada
**[cloud-console](https://github.com/cpinilla74/cloud-console)**

Plataforma Flask con un asistente de IA (Ember) con 3 niveles de autonomía — Observer (solo reporta), Advisor (propone comando sin ejecutar), Executor (propone y exige un "sí" explícito antes de correr nada). Identidades AWS separadas: una de solo lectura y otra de ejecución con *permission boundary* anti-escalación.

**Decisión clave:** el límite de seguridad real no está en una whitelist de comandos ni en un IAM angosto — está en la capa de aprobación humana.

**12 módulos en producción** (Inventory, Costs, Security, Monitoring, IaC Export, Backup, SLA, Architecture, Changelog, Reports, Settings, Chat). Selector multi-cuenta real, validado contra CloudTrail.

## 🌬️🌈 Céfiro (Azure) e Iris (GCP) — mismo patrón, tres nubes, una migró a serverless
**[cloudconsole-azure](https://github.com/cpinilla74/cloudconsole-azure)** · **[cloudconsole-gcp](https://github.com/cpinilla74/cloudconsole-gcp)**

Dos apps independientes, mismo diseño que Ember, adaptadas a las APIs nativas de cada nube — 11 módulos cada una.

**Decisión clave:** migré Iris de una EC2 compartida con PM2 a **Cloud Run** (serverless, escala a cero) sin perder estado — auth movida a Firestore, caches/logs a Cloud Storage, sin ningún secreto embebido en la imagen (Application Default Credentials).

Iris corre en Cloud Run con el proceso PM2 original apagado y el sitio funcionando igual. Céfiro corre con infraestructura Azure real a costo $0/mes (dentro del tier gratuito sin límite de tiempo).

## 🏥 Portal Asistente Médico — producto real, no demo
**[asistente-medico-app](https://github.com/cpinilla74/asistente-medico-app)**

Registro/login/perfil/ficha clínica/mensajería/agenda/videollamada, con un chatbot de intake que entrevista al paciente y arma el caso antes de derivarlo al médico — sin dar diagnóstico, solo estructura.

**Decisión clave:** para videollamada, en vez de un SaaS (Meet/Teams, no viable 1:1 sin licencia), construí WebRTC P2P nativo con servidor TURN/STUN propio. Para agenda, el anti-doble-booking se resuelve a nivel de base de datos (índice único parcial + `ON CONFLICT DO NOTHING`), no con lógica de aplicación.

SSO Google + reCAPTCHA validados en producción con cuenta real. Videollamada P2P confirmada real en logs.

## 🧠 RAG + Comunicación inteligente — IA como motor de acción
**[portafolio-rag](https://github.com/cpinilla74/portafolio-rag)** · **[rag-eval](https://github.com/cpinilla74/rag-eval)** · **[presentacion-rag](https://github.com/cpinilla74/presentacion-rag)**

5 chatbots RAG en producción sobre pgvector + PostgreSQL (CMF, PJUD, y 3 municipalidades), con query rewriting y grounding estricto. Recall@k subió de 0.53 a 0.58 al implementar búsqueda híbrida (vector + full-text) — validado con una herramienta de evaluación propia (`rag-eval`) que genera preguntas desde los propios documentos y mide recall@k + LLM-as-judge, sin dataset armado a mano.

> *"Lo que estos proyectos tienen en común es que la IA no es el producto — es el motor que convierte información en acción."*

## 🛰️ Aether — meta-orquestador que une las 3 nubes
**[aether](https://github.com/cpinilla74/aether)**

Una 4ª aplicación de solo lectura que llama a las APIs internas de Ember/Céfiro/Iris y expone un dashboard comparativo de costo y seguridad, más un chat con IA que responde preguntas cruzando las 3 nubes a la vez. Canal adicional por WhatsApp (Twilio).

**Decisión clave:** el límite de seguridad se decidió en el diseño, no como parche — Aether no tiene ni una sola credencial de AWS/Azure/GCP, solo HTTP hacia las otras 3 apps. Aun si se ve comprometido, no puede modificar nada en ninguna nube.

## Otros proyectos

- **[ats-copilot](https://github.com/cpinilla74/ats-copilot)** — agente que busca, matchea y postula automáticamente en GetOnBoard con carta de presentación generada por IA.
- **[biogate](https://github.com/cpinilla74/biogate)** — portal SSO + reCAPTCHA + reconocimiento facial (AWS Rekognition). CV/ML clásico, no GenAI.
- **[genai-gateway](https://github.com/cpinilla74/genai-gateway)** — gateway multi-provider LLM (OpenAI/Azure/GCP) con routing, resiliencia y benchmarking.
- **[spotify-agent](https://github.com/cpinilla74/spotify-agent)** — agente OpenAI que administra playlists de música (Spotify) y video (YouTube).
- **[denuncia-vecinal](https://github.com/cpinilla74/denuncia-vecinal)** — portal de denuncias con validación IA multimodal (foto+texto+geo).

---

📄 [CV](https://github.com/cpinilla74/cpinilla74-com) · 🌐 [cpinilla74.com](https://cpinilla74.com)
