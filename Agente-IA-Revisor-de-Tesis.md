# Agente IA Revisor de Tesis

Bienvenido al wiki del proyecto **Agente IA Revisor de Tesis**.  
Esta plataforma permite a estudiantes subir su tesis en PDF, procesarla con RAG y chatear con un asesor IA usando el contenido real del documento.

## Objetivo
Brindar retroalimentación contextualizada y rápida sobre documentos académicos, manteniendo trazabilidad y seguridad por usuario.

## Tecnologías
- Frontend: Next.js
- Backend: FastAPI
- Base de datos: Supabase (PostgreSQL + pgvector)
- IA: Gemini (embeddings y generación de texto)

## Flujo general
1. Registro/inicio de sesión.
2. Subida de PDF.
3. Extracción de texto + chunks + embeddings.
4. Búsqueda semántica y respuesta contextualizada en streaming.

## Enlaces rápidos
- Arquitectura
- Instalación y ejecución
- Endpoints de la API
- Seguridad y autenticación
- Modelo de datos
- Demo y casos de uso



# Arquitectura

## Vista general
El sistema se organiza en cuatro capas:
1. Frontend (Next.js)
2. Backend (FastAPI)
3. Base de datos (Supabase + pgvector)
4. IA (Gemini)

## Componentes principales
- Frontend: UI, visor PDF y chat en streaming.
- Backend: APIs de auth, upload, documentos y chat.
- Supabase: almacenamiento relacional y vectorial.
- Gemini: embeddings y generación de respuestas.

## Flujo de datos
1. Subida de PDF.
2. Extracción de texto y segmentación.
3. Embeddings y persistencia.
4. Consulta semántica y generación de respuesta.

## Diagramas
Se recomienda adjuntar los diagramas UML del repositorio en esta sección.



# Instalación y ejecución

## Requisitos
- Node.js 18+
- Python 3.11+
- Supabase configurado
- Claves de Gemini

## Backend
1. Crear entorno virtual y dependencias.
2. Configurar variables de entorno.
3. Ejecutar servidor.

## Frontend
1. Instalar dependencias.
2. Configurar variables de entorno.
3. Ejecutar servidor.

## URLs
- Frontend: http://localhost:3000
- Backend: http://localhost:8000


# Variables de entorno

## Backend
- GEMINI_API_KEY
- SUPABASE_URL
- SUPABASE_SERVICE_ROLE_KEY
- SUPABASE_PUBLISHABLE_KEY
- CORS_ORIGINS

## Frontend
- NEXT_PUBLIC_BACKEND_URL
- BACKEND_INTERNAL_URL


# Endpoints de la API

## Autenticación
- POST /api/auth/register
- POST /api/auth/login
- GET /api/auth/me

## Documentos
- POST /api/upload
- GET /api/documents

## Chat
- POST /api/chat (streaming)


# Seguridad y autenticación

## Autenticación
- JWT en cada request protegido.
- Validación de propietario de recursos.

## Buenas prácticas
- RLS recomendado en Supabase.
- No exponer claves en frontend.
- CORS limitado a orígenes permitidos.


# Modelo de datos

## Tablas principales
- users
- documents
- document_chunks

## Relación clave
Cada documento pertenece a un usuario y cada chunk pertenece a un documento.


# Guía de demo

1. Registro o login.
2. Subir PDF válido.
3. Ver confirmación de procesamiento.
4. Hacer pregunta en el chat.
5. Ver respuesta con streaming.
6. Ver lista de documentos.

# FAQ

**¿Qué pasa si el PDF no tiene texto?**  
Se notifica al usuario y se recomienda usar OCR.

**¿Qué pasa si Gemini no responde?**  
Se devuelve un mensaje de error amigable y se permite reintentar.

**¿El sistema guarda conversaciones?**  
Sí, cada sesión se guarda por usuario.