# 📐 FotoCota Android Pro

![Android Friendly](https://img.shields.io/badge/Plataforma-Android%20%26%20Tablets-059669?style=for-the-badge&logo=android&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencias-Cero%20(100%25%20HTML5)-2563eb?style=for-the-badge&logo=html5&logoColor=white)
![Perspective Correction](https://img.shields.io/badge/Perspectiva-Homografía%202D-f59e0b?style=for-the-badge)
![Export](https://img.shields.io/badge/Exportación-JPG%20con%20Resumen-0f172a?style=for-the-badge)

https://josealvaq-sudo.github.io/Foto_Cota/

Aplicación web móvil de archivo único diseñada para **medir distancias y áreas ($m^2$) directamente sobre fotografías** en teléfonos y tablets Android. Integra nivel de burbuja digital mediante acelerómetro, corrección de perspectiva 2D, lupa de precisión, dictado por voz y exportación en alta resolución lista para guardar en la galería.

---

## ✨ Características Principales

* **🧭 Nivel de Burbuja Digital (Acelerómetro):** Mide en tiempo real la inclinación del dispositivo (`0.0°`) con modos **Pared (Vertical)** y **Mesa / Suelo**, cambiando a verde brillante (**¡RECTO!**) cuando la desviación es menor a `2.5°`.
* **📐 Calibración Lineal o Rectángulo 2D (Homografía):**
  * **Línea rápida:** Calibra con cualquier objeto conocido (tarjeta, metro, hoja).
  * **Rectángulo 2D:** Ajusta las 4 esquinas de una superficie rectangular (ej. hoja carta, baldosa o puerta) para corregir automáticamente la distorsión de perspectiva en toda la foto.
* **📏 Medición de Distancias y Áreas ($m^2$):** Traza múltiples cotas estilo CAD (`#1`, `#2`, `#3`...) o cierra polígonos de 3 o más puntos para calcular superficie y perímetro al instante en `cm`, `m` o `mm`.
* **🔍 Precisión Táctil en Campo:** Incluye lupa de aumento `2.8x` con mira al arrastrar, zoom con dos dedos (*pinch-to-zoom*) y **cruceta de ajuste fino (`1 px`)** para mover puntos con exactitud usando una sola mano.
* **🎙️ Etiquetas con Dictado por Voz:** Toca cualquier cota o área para escribir o dictar una nota descriptiva (*Web Speech API* en español).
* **💾 Exportación con Banda Resumen:** Genera una imagen `.jpg` en alta resolución con todas las cotas dibujadas y una franja técnica inferior que enumera cada medición, fecha, hora e inclinación registrada.

---

## 🚀 Cómo Usar la Aplicación (Flujo en 3 Pasos)

### 1️⃣ Paso 1: Cámara y Nivelación
1. Elige el modo de captura según la superficie a medir:
   * **🧱 Pared (Vertical):** Para fachadas, tableros, puertas o muros.
   * **📐 Mesa / Suelo:** Para planos horizontales o pisos.
2. Alinea la burbuja en el centro hasta que el indicador se ponga en verde (**¡RECTO!**) y presiona **📸 TOMAR FOTO** (o importa una imagen existente con **🖼️ Abrir Foto de Galería**).

---

### 2️⃣ Paso 2: Referencia y Calibración
Define una medida conocida dentro de la fotografía para establecer la escala real:

| Modo | Cuándo usarlo | Presets incluidos |
| :--- | :--- | :--- |
| **📏 Línea (Rápida)** | Cuando tomaste la foto de frente y tienes un objeto recto de referencia. | Tarjeta (`8.56 cm`), Hoja Carta (`27.94 cm`), `1 Metro` |
| **⬜ Rectángulo 2D** | Cuando la foto tiene ángulo o perspectiva lateral y necesitas corregir la deformación. | Hoja Carta (`21.6×27.9 cm`), Baldosa (`60×60 cm`), Puerta (`90×210 cm`) |

> 💡 **Tip de precisión:** Mientras arrastras un punto amarillo, observa la **lupa circular** en la esquina superior izquierda o usa la **cruceta (`▲ ▼ ◄ ►`)** inferior derecha para mover el nodo **1 píxel por toque**.

Al terminar, presiona **✓ LISTO, EMPEZAR A MEDIR**.

---

### 3️⃣ Paso 3: Medir y Guardar en Galería
1. **Elige la herramienta:**
   * **📏 Medir Línea:** Toca y arrastra sobre la foto para crear cada cota.
   * **⬟ Medir Área (m²):** Toca cada vértice del perímetro (mínimo 3 puntos) y pulsa **✓ Cerrar Área**.
2. **Personaliza y etiqueta:**
   * Cambia la unidad visible entre **`cm`**, **`m`** y **`mm`** en cualquier momento.
   * Selecciona entre 4 colores de alto contraste (`Azul`, `Amarillo`, `Verde`, `Rojo`).
   * **Toca el número de cualquier cota (`#1`, `#2`...)** en la foto para escribir o dictar con el micrófono **🎙️** qué representa esa medida.
3. **Exporta:** Pulsa **💾 GUARDAR EN GALERÍA** para descargar el archivo `.jpg` con su tabla resumen al pie o compartirlo directamente por WhatsApp / correo.

---

## 🛠️ Requisitos y Despliegue

La aplicación está construida en un **único archivo `index.html` sin dependencias externas**:

1. Sube `index.html` a **GitHub Pages**, Netlify, Vercel o cualquier servidor web.
2. Ábrelo mediante **HTTPS** (requisito de Android/Chrome para habilitar la cámara trasera, el acelerómetro y el micrófono).
