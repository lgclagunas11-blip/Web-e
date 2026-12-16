---
name: guia-extraordinario
description: Hace guías de estudio para pasar un examen extraordinario a partir del temario, apuntes y series de ejercicios del profesor (PDFs o fotos). Para cada materia entrega una guía escrita (Claude Doc + PDF para imprimir o mandar) con apuntes, qué copiar en la libreta, ejercicios y respuestas, y una guía de audio en .txt para subir a NotebookLM. Úsala cuando el usuario pida "una guía de estudio", "una guía para el extraordinario", "guía de [materia]", "igual que la de mate", o mande el temario o los apuntes de una materia para estudiar.
---

# Guía para el extraordinario

El usuario manda el material de UNA materia (temario, apuntes, serie de ejercicios del profe) y quiere:

1. **Guía escrita** en un Claude Doc, exportada a PDF.
2. **Guía de audio** en .txt para NotebookLM.
3. Los archivos listos para descargar y mandar.

Escribe todo en español de México, con palabras sencillas, para un alumno de prepa (primer semestre, UAEMéx CBU 2024, salvo que el material diga otra cosa). Si el usuario manda solo el nombre de la materia, pide el temario o los apuntes antes de empezar.

## 1. Leer el material

- PDFs grandes: primero `pdftotext -layout` a un .txt en el scratchpad y lee el texto. Las páginas que salen vacías o casi vacías son imágenes: léelas con la herramienta Read y `pages`.
- Arma la lista de módulos y temas con el temario oficial (por ejemplo "CONTENIDOS"). Si no hay temario, usa los títulos de los apuntes.
- Identifica la Serie de Ejercicios del profe y cada actividad: a qué módulo pertenece.
- Anota los errores que encuentres en el material del profe (una unidad mal escrita, un dato equivocado, un ejercicio que no se lee) para avisarlos con una nota en la guía y en el chat.

## 2. Guía escrita (Claude Doc)

1. `create_from_type` con el tipo Docs (slug `c8f0b311-af6a-4d22-a07b-61eb818fc35d`) y título **"Guía para el extraordinario: <Materia>"**.
2. En una sola llamada `batch`, crea el esqueleto: título, línea de fecha · autor, y un bloque `pending` para cada sección:
   - Cómo usar esta guía
   - Un bloque por módulo (Módulo I, II, III, IV…)
   - Respuestas de los ejercicios de esta guía
   - Respuestas de la Serie de Ejercicios del profesor (si la mandaron)
3. Manda el enlace al usuario y llena **una sección por llamada** (`update` con `replace` del bloque pending).

### Contenido de cada módulo

Para cada tema del temario (con su número, por ejemplo "2.4 Razón y proporción"):

- Apuntes claros y cortos: definiciones, reglas, fórmulas.
- Tablas donde ayuden: leyes, clasificaciones, equivalencias, comparaciones.
- Al menos un **ejemplo resuelto** paso a paso.
- Trucos para recordar y errores típicos en el examen.

Al final de cada módulo, siempre estas dos partes:

- `### Copiar en la libreta (Módulo X)`: lista de casillas `- [ ]` con lo que se pasa a mano. La primera es el título del módulo; después, cada definición, tabla y ejemplo resuelto que haya que copiar.
- `### Ejercicios para resolver en la libreta (Módulo X)`: de 8 a 14 ejercicios numerados, parecidos a los del examen. Si en los apuntes hay actividades con números, inclúyelas y di cuáles son ("son los ejercicios 3 y 6 de esta lista"). Si la Serie del profe tiene actividades de ese módulo, di cuáles resolver también.

La sección "Cómo usar esta guía" explica los pasos (leer, copiar lo de cada lista, resolver con procedimiento completo, revisar respuestas, al final la Serie del profe) y menciona los temas que más vienen en el examen.

### Respuestas

- **Respuestas de los ejercicios de esta guía**: separadas por módulo, con el procedimiento corto y el resultado en negritas.
- **Respuestas de la Serie del profe**: actividad por actividad. Para opción múltiple, la letra y la respuesta; para cálculos, el procedimiento corto. Si un reactivo no se entiende, da la lectura más probable y explica la otra.
- Verifica cada cálculo dos veces antes de escribirlo.

### Reglas de formato (para que el PDF salga bien)

- **No uses bloques ```latex**: en el PDF aparecen como código. Escribe las fórmulas en texto normal con Unicode: x², a⁻ⁿ, √, ∛, ×, ÷, ≤, H₂O, Ca²⁺, en negritas si son importantes.
- Usa tablas, listas y negritas; nada de emojis.

## 3. Guía de audio para NotebookLM (.txt)

Escribe `Guia_audio_<Materia>.txt` en el scratchpad, pensado para **escucharse**:

- Sin tablas ni símbolos: las fórmulas dichas con palabras ("dos elevado a la cinco", "hache dos o", "masa entre volumen").
- Los números grandes y los años escritos con letra.
- Mismo orden que la guía escrita: módulo por módulo y tema por tema, en párrafos cortos.
- Al final de cada módulo, **"Preguntas rápidas"** en formato "Pregunta: … Respuesta: …".
- Al final, **"Resumen final: lo que no puedes olvidar"**, con unas 10 reglas numeradas.

## 4. Entregar

1. Exporta la guía escrita a PDF con `export` (formato `pdf`, papel `letter`), cópiala al scratchpad como `Guia_Extraordinario_<Materia>.pdf` y revisa con `pdftotext` que no haya restos de LaTeX (`\frac`, `\text`).
2. Manda con SendUserFile el PDF y el .txt de audio (`display: attach`).
3. En el chat, en pocas líneas:
   - El enlace de la guía en línea.
   - Qué trae cada módulo, en una línea cada uno.
   - Los errores o páginas ilegibles que encontraste.
   - Cómo usar el .txt en NotebookLM: subirlo como fuente, ir a Resumen de audio, tocar Personalizar y pegar:
     > Habla en español de México. Explica como dos amigos que ayudan a un estudiante de prepa a pasar su extraordinario. Ve tema por tema, pon ejemplos sencillos y al final de cada módulo haz las preguntas rápidas y da un momento antes de la respuesta.
   - Pregunta cuál es la siguiente materia.
