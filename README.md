# 🎮 Agencia Semiótica: El Expediente Lácteo
> Aplicativo web gamificado para la enseñanza de Semiótica de la Imagen en el nivel universitario.

---

## 📋 Descripción general

**Agencia Semiótica: El Expediente Lácteo** es una actividad gamificada de evaluación diagnóstico-formativa diseñada para la asignatura *Semiótica de la Imagen* (Sesión 1 y 3). El recurso integra las teorías del signo de **Charles Sanders Peirce** y el sistema semiológico del mito de **Roland Barthes**, aplicándolas al análisis de materiales publicitarios reales de las marcas lácteas peruanas **Gloria** y **Laive**.

El formato de agencia creativa ficticia convierte al equipo de estudiantes en analistas semióticos que deben entregar un *dictamen profesional* antes de que venza el temporizador de 90 minutos.

---

## 🎯 Objetivos de aprendizaje

- Identificar los tres elementos de la tríada de Peirce (representamen, objeto, interpretante) en piezas visuales reales.
- Clasificar signos visuales como íconos, índices o símbolos según la tipología de Peirce.
- Aplicar los conceptos de denotación, connotación y mito barthesiano al análisis de publicidad gráfica.
- Comparar los modelos semióticos de Peirce y Saussure en contextos visuales contemporáneos.
- Producir un dictamen semiótico integrado con vocabulario técnico preciso.

---

## 🏗️ Estructura del aplicativo

```
agencia_semiotica.html
└── Nivel 0 — Sala de Briefing          (registro del equipo)
└── Nivel 1 — La Tríada en la Lata      (Peirce: representamen / objeto / interpretante)
└── Nivel 2 — ¿Qué tipo de signo eres?  (Peirce: ícono / índice / símbolo)
└── Nivel 3 — Dos capas de sentido      (Barthes: denotación / connotación)
└── Nivel 4 — El Mito de la Marca       (Barthes: mito / sistema de 2.º orden)
└── Nivel 5 — Dictamen Semiótico Final  (síntesis Peirce + Barthes)
└── Actividad Pixel Art Semiótico       (identificación de conceptos por código 1–9)
└── Mapas conceptuales SVG              (Tríada · Tipos de signo · Barthes 2 órdenes)
└── Pantalla de resultados              (XP, insignia, exportación CSV, envío al docente)
```

---

## 👥 Roles del equipo

El aplicativo requiere un mínimo de **2 integrantes** y admite hasta 4. Cada rol tiene responsabilidad editorial en al menos un nivel:

| Rol | Avatar | Responsabilidad principal |
|---|---|---|
| El Semiólogo | 🔬 | Tríada de Peirce · tablas comparativas |
| El Iconólogo | 🔍 | Clasificación ícono / índice / símbolo |
| El Crítico de Imagen | 🎭 | Denotación · connotación · mito de Barthes |
| El Director Creativo | ✏️ | Redacción de respuestas abiertas y dictamen |

> Al hacer clic en el ícono **ⓘ** de cada rol se abre una ventana emergente con la descripción de funciones y tareas específicas.

---

## 📊 Sistema de puntuación (XP)

| Nivel | Tema | XP máximo |
|---|---|---|
| 1 | Tríada de Peirce | 240 |
| 2 | Ícono · Índice · Símbolo | 300 |
| 3 | Denotación / Connotación | 280 |
| 4 | El Mito de la Marca | 230 |
| 5 | Dictamen Final | 200 |
| **Total** | | **1 250 XP** |

### Tabla de insignias

| XP obtenido | Insignia | Descripción |
|---|---|---|
| 1 125 – 1 250 | ⭐ Semiólogos Expertos | Dominio completo |
| 875 – 1 124 | 🎯 Analistas Visuales | Nivel sólido |
| 625 – 874 | 🔬 Aprendices Críticos | Base adquirida |
| < 625 | 📌 En Proceso | Revisión recomendada |

---

## ❓ Tipos de preguntas

### Preguntas cerradas (opción múltiple A/B/C/D)
Evaluación automática con retroalimentación inmediata. Incluyen:
- Identificación de elementos de la tríada en logos reales (Gloria · Laive)
- Clasificación de signos mediante *drag & drop*
- Distinción entre denotación, connotación y mito en piezas publicitarias

### Preguntas abiertas (evaluadas por el docente)
Campos de texto con máximo **1 200 caracteres** y contador visible. Incluyen:
- Tabla comparativa tríada Gloria vs. Laive
- Análisis de denotación/connotación en dos piezas simultáneas
- Identificación del mito barthesiano en una pieza elegida
- Dictamen semiótico integrado con 6 términos técnicos obligatorios

---

## 🖼️ Recursos visuales interactivos

### Hotspots sobre imágenes
Las preguntas abiertas del Nivel 1 incluyen puntos interactivos (*hotspots*) sobre los logos de Gloria y Laive que al posicionar el cursor revelan tooltips con:
- `R` → Representamen
- `O` → Objeto
- `I` → Interpretante

Los tooltips se posicionan con `position: fixed` calculando `getBoundingClientRect()`, lo que garantiza que nunca queden recortados por el contenedor con `overflow: hidden`.

### Mapas conceptuales SVG (inline)
Tres diagramas vectoriales integrados que funcionan como andamiaje cognitivo:
1. **Tríada de Peirce** — triángulo con relaciones representamen / objeto / interpretante
2. **Tipos de signo (Peirce)** — árbol jerárquico ícono · índice · símbolo con ejemplos lácteos
3. **Dos órdenes de significación (Barthes)** — diagrama de 1.er orden (denotación) y 2.º orden (connotación / mito)

### Actividad Pixel Art Semiótico
Cuadrícula interactiva de **12 celdas** (3 filas × 4 columnas). El estudiante hace clic en cada celda para ciclar entre los códigos del 1 al 9, donde cada número corresponde a un concepto semiótico (1 = representamen, 9 = mito). Al verificar, las celdas correctas se iluminan con el color del concepto.

---

## 📧 Exportación y envío al docente

### Descarga CSV
Botón **📊 Descargar CSV** genera automáticamente un archivo `informe_G[n].csv` con:
- Datos del equipo (nombre, correo, rol)
- XP por nivel y XP total
- Respuestas abiertas completas
- Marca de tiempo

### Envío al docente
Botón **📧 Enviar al docente**:
1. Descarga el CSV automáticamente
2. Abre el cliente de correo del dispositivo con:
   - **Para:** correo del docente (configurable en el código)
   - **Asunto:** `SemioAgency · G[n] · Informe [fecha]`
   - **Cuerpo:** resumen de integrantes, XP por nivel, extracto de respuestas abiertas e instrucción para adjuntar el CSV

> **Configuración requerida:** cambiar `docente@utp.edu.pe` por el correo real en la función `sendToTeacher()` del archivo HTML.

---

## ⚙️ Especificaciones técnicas

| Parámetro | Valor |
|---|---|
| Tipo de archivo | HTML5 single-file (sin dependencias externas de backend) |
| Librerías externas | Ninguna · CSS y JS puramente vanilla |
| Fuentes | Google Fonts — DM Sans · DM Mono |
| Compatibilidad | Chrome 90+ · Firefox 88+ · Safari 14+ · Edge 90+ |
| Responsive | Sí — optimizado para desktop (1280px+) y móvil (375px+) |
| Almacenamiento | Memoria de sesión únicamente (sin localStorage) |
| Modo oscuro | Sí — toggle manual + `prefers-color-scheme` |
| Duración estimada | 90 minutos |
| Integrantes | 2 a 4 estudiantes |

---

## 🔧 Configuración inicial

Abrir `agencia_semiotica.html` en cualquier navegador moderno. No requiere servidor.

### Parámetros editables en el bloque `<script>`

```js
// Correo del docente (línea ~890)
var teacherEmail = 'docente@utp.edu.pe';   // ← cambiar aquí

// Duración del temporizador en segundos (línea ~45)
var TIMER_TOTAL = 5400;   // 90 min = 5400 s

// XP de aprobación mínima (línea ~52)
var XP_PASS = 875;
```

---

## 📚 Marco teórico del contenido

| Autor | Teoría | Conceptos evaluados |
|---|---|---|
| **Charles Sanders Peirce** (1839–1914) | Semiótica anglosajona / interpretativa | Tríada (representamen · objeto · interpretante), tipología del signo (ícono · índice · símbolo), semiosis ilimitada |
| **Ferdinand de Saussure** (1857–1913) | Semiología estructuralista | Díada (significante · significado), arbitrariedad del signo, valor diferencial |
| **Roland Barthes** (1915–1980) | Sistema semiológico del mito | Denotación · connotación, mito como sistema de 2.º orden, distinción mito / ideología |

---

## 🗂️ Corpus de análisis

Materiales publicitarios utilizados como corpus de análisis semiótico:

- **Gloria** — logotipo institucional, billboard *"Lo estás haciendo bien"*, afiche vintage *"De sabor nacional"*, campaña *"El sabor de lo nuestro"*
- **Laive** — logotipo con ola verde, campaña de quesos (renovación de marca), pieza *"Mi primer Laive"*

---

## 🎓 Contexto pedagógico

| Campo | Descripción |
|---|---|
| Asignatura | Semiótica de la Imagen |
| Sesión | 1 y 3 (Peirce + Barthes) |
| Nivel | Universitario — Comunicación y Diseño Gráfico |
| Modalidad | Presencial / Semipresencial |
| Evaluación | Diagnóstico-formativa |
| Metodología | Gamificación + Aprendizaje Basado en Problemas |
| Instrumento complementario | Cuestionario diagnóstico-formativo (25 preguntas por sesión) |

---

## 📁 Archivos del proyecto

```
/
├── agencia_semiotica.html      ← Aplicativo principal (self-contained)
└── README.md                   ← Este documento
```

---

## ✏️ Créditos

Diseñado por docente universitario de Semiótica de la Imagen  
Facultad de Comunicación y Diseño — Lima, Perú  
Versión: 1.0 · Abril 2026

---

*"Todo signo está en lugar de otra cosa para alguien en algún aspecto o capacidad."*  
— Charles Sanders Peirce
