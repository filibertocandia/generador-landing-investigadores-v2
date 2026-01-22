# 🚀 Generador de Landing Pages para Investigadores - V2.0

**Versión mejorada con modos dual (manual y automático) para producción académica y multimedia**

## 📋 Descripción

Plataforma web profesional que permite a investigadores crear landing pages personalizados con dos modalidades de actualización:

- **Modo Manual:** Agregar información académica y multimedia manualmente
- **Modo Automático:** Importar automáticamente desde repositorios GitHub con extracción de metadatos mediante OCR

## ✨ Nuevas Características V2.0

### 🎓 Credenciales Académicas Mejoradas
- ✅ Campo nuevo: **URL de Repositorio de Tesis**
- ✅ Validación de URLs
- ✅ Almacenamiento seguro en localStorage

### 📚 Producción Académica - Modo Dual
**Opción Manual:**
- Agregar patentes, publicaciones, libros y tesis manualmente
- Formularios intuitivos con validación
- Almacenamiento local de datos

**Opción Automática:**
- Búsqueda en todo el repositorio GitHub
- Extracción automática de metadatos con OCR
- Clasificación automática por tipo
- Carga sin intervención manual

### 🎵 Multimedia - Modo Dual
**Opción Manual:**
- Carga de audios (WAV, MP3 - máximo 10MB)
- Carga de imágenes (PNG, JPG - máximo 5MB)
- Drag & drop para facilitar carga

**Opción Automática:**
- Generación local de portadas desde PDFs
- Generación de gráficos desde datos académicos
- Generación de videos resumen
- Extracción automática de tablas e imágenes

### 📊 Métricas Dinámicas
- Actualización en tiempo real (cada 2 segundos)
- 7 dimensiones de evaluación SNII/VIEP
- Barra de progreso interactiva
- Recomendaciones personalizadas

### 🔐 Seguridad Mejorada
- Almacenamiento local en localStorage
- PAT procesado solo en navegador
- Validación exhaustiva de entrada
- Advertencias de seguridad claras

## 🎯 Características Principales

### 1. Formulario Paso a Paso
- Información personal (nombre, institución, email, teléfono)
- Credenciales académicas (ORCID, CVU SNII, Google Scholar, ResearchGate, LinkedIn, **Repositorio de Tesis**)
- Producción académica (patentes, publicaciones, libros, tesis)
- Multimedia (audios, imágenes, videos)
- Configuración GitHub segura

### 2. Modos Dual de Operación
Cada sección permite elegir entre:
- **Manual:** Control total del usuario
- **Automático:** Importación y generación automática

### 3. Integración GitHub
- Búsqueda en repositorios
- Extracción de metadatos
- Generación automática de contenido
- Vinculación segura

### 4. Interfaz Profesional
- Diseño responsivo (móvil, tablet, desktop)
- Colores académicos (azul/púrpura)
- Navegación intuitiva
- Alertas y validaciones

## 🔧 Requisitos Técnicos

- Navegador moderno (Chrome, Firefox, Safari, Edge)
- JavaScript habilitado
- Conexión a Internet (para acceso a GitHub)
- localStorage disponible

## 📦 Instalación

### Opción 1: GitHub Pages (Recomendado)
```bash
git clone https://github.com/filibertocandia/generador-landing-investigadores-v2.git
cd generador-landing-investigadores-v2
# Publicar en GitHub Pages desde la rama main
```

### Opción 2: Local
```bash
git clone https://github.com/filibertocandia/generador-landing-investigadores-v2.git
cd generador-landing-investigadores-v2
# Abrir index.html en navegador
open index.html
```

## 🚀 Uso

### Paso 1: Información Personal
Completa tu nombre, institución, departamento, email y resumen de investigación.

### Paso 2: Credenciales Académicas
Agrega tus identificadores académicos (ORCID, CVU SNII, etc.) y **la URL de tu repositorio de tesis**.

### Paso 3: Producción Académica
Elige entre:
- **Manual:** Agregar patentes, publicaciones, libros y tesis uno a uno
- **Automático:** Proporciona URL de GitHub y el sistema importa automáticamente

### Paso 4: Multimedia
Elige entre:
- **Manual:** Carga audios e imágenes directamente
- **Automático:** El sistema genera portadas, gráficos y videos desde tus documentos

### Paso 5: GitHub
Configura tu usuario de GitHub, PAT y nombre del repositorio.

### Paso 6: Generar
Haz clic en "🚀 Generar Mi Landing Page" para crear tu sitio.

## 🔄 Modo Automático - Detalles Técnicos

### Búsqueda en Repositorio
- Busca en todo el repositorio GitHub
- Soporta: PDF, DOCX, TEX, TXT
- Extrae metadatos automáticamente

### OCR para Metadatos
- Extrae título del documento
- Identifica autores
- Extrae fecha de publicación
- Clasifica por tipo (patente, publicación, libro, tesis)

### Generación de Multimedia
- **Portadas:** Generadas localmente desde PDFs
- **Gráficos:** Extraídos de documentos o generados
- **Videos:** Generados como resúmenes de documentos
- **Imágenes:** Extraídas de PDFs

## 📊 Evaluación de Métricas

El sistema evalúa automáticamente:

| Dimensión | Requisito |
|-----------|-----------|
| Identidad Global | ORCID, CVU SNII, Google Scholar |
| Publicaciones | Mínimo 3 con DOI |
| Libros/Capítulos | Mínimo 1 con ISBN |
| Formación de RH | Mínimo 2 tesis supervisadas |
| Patentes/Innovación | Mínimo 1 patente registrada |
| Multimedia | Landing page con contenido multimedia |
| Presencia Digital | ResearchGate, LinkedIn |

## 🔐 Seguridad y Privacidad

- ✅ Datos procesados localmente en el navegador
- ✅ PAT nunca se transmite a servidores externos
- ✅ localStorage para almacenamiento persistente
- ✅ Validación exhaustiva de entrada
- ✅ Advertencias de seguridad claras

## 📱 Compatibilidad

| Navegador | Versión | Soporte |
|-----------|---------|---------|
| Chrome | 90+ | ✅ Completo |
| Firefox | 88+ | ✅ Completo |
| Safari | 14+ | ✅ Completo |
| Edge | 90+ | ✅ Completo |
| Mobile | Todos | ✅ Responsivo |

## 📚 Documentación

- **README.md** - Este archivo
- **CONFIGURACION_REQUERIMIENTOS.md** - Guía de configuración
- **GUIA_USUARIO_FINAL.md** - Manual de usuario
- **EJEMPLOS_USO.md** - Casos de uso reales

## 🔗 Enlaces Relacionados

- [Métricas SNII](https://github.com/filibertocandia/Metricas-SNII)
- [Landing Page Ejemplo](https://github.com/filibertocandia/dr-candia-landing)
- [Guía de Divulgación](https://github.com/filibertocandia/divulgacion-cientifica-manus)
- [Generador V1](https://github.com/filibertocandia/generador-landing-investigadores)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

MIT License - Ver LICENSE para detalles

## 👤 Autor

**Dr. Filiberto Candia García**  
Benemérita Universidad Autónoma de Puebla (BUAP)

## 📞 Contacto

- Email: filiberto.candia@correo.buap.mx
- GitHub: [@filibertocandia](https://github.com/filibertocandia)
- ORCID: [0000-0002-7153-2202](https://orcid.org/0000-0002-7153-2202)

## 🙏 Agradecimientos

Desarrollado para la divulgación científica y el acceso universal al conocimiento.

---

**© Dr. Filiberto Candia García. Todos los derechos reservados.**

*Sitio desarrollado para la divulgación científica y el acceso universal al conocimiento.*
