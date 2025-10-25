# Fitness Tracker App 🏃‍♀️🚴‍♂️

Aplicación web interactiva desarrollada en **JavaScript**, que permite registrar y visualizar actividades físicas directamente sobre un mapa utilizando la **API de geolocalización** y la librería **Leaflet.js**.

---

## 📋 Descripción

Esta aplicación registra entrenamientos de **running** o **cycling**, guardando datos como distancia, duración, ritmo, velocidad, elevación y ubicación.  
Cada sesión se muestra visualmente sobre un mapa y en una lista detallada. Los datos se almacenan automáticamente en el **Local Storage**, por lo que permanecen disponibles tras recargar la página.

---

## 🧠 Tecnologías utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (ES6+)**
- **Leaflet.js** – para el manejo del mapa y marcadores
- **Geolocation API** – para obtener la posición del usuario
- **Local Storage** – para persistencia de datos

---

## ⚙️ Funcionalidades principales

- Detección automática de la ubicación mediante geolocalización.
- Registro de entrenamientos con tipo, distancia, duración y otros parámetros.
- Marcadores personalizados sobre el mapa.
- Visualización detallada de los entrenamientos.
- Persistencia de datos usando Local Storage.
- Interfaz totalmente dinámica y responsiva.

---

## 🚀 Cómo probar la aplicación

1. **Clonar el repositorio o abrir los archivos en un servidor local.**  
   Es necesario ejecutar el proyecto en un entorno con soporte para geolocalización (por ejemplo, usando la extensión _Live Server_ de VS Code).

2. **Permitir el acceso a la ubicación.**  
   Al cargar la página, el navegador solicitará permiso para conocer tu ubicación; acéptalo para que el mapa se centre en tu posición.

3. **Agregar una actividad física:**

   - Haz clic en cualquier punto del mapa.
   - Se desplegará un formulario.
   - Selecciona el tipo de entrenamiento:
     - `Running` 🏃‍♀️ (requiere _cadencia_).
     - `Cycling` 🚴‍♂️ (requiere _elevación_).
   - Introduce los valores de **distancia (km)** y **duración (min)**.
   - Pulsa **Enter** o haz clic en el botón de envío.
   - La actividad aparecerá tanto en el mapa como en la lista lateral.

4. **Visualizar y navegar:**
   - Haz clic sobre cualquier actividad en la lista para que el mapa se desplace hasta su ubicación.
   - Los entrenamientos se guardan automáticamente y se restauran al recargar la página.

---

## 🗑️ Restablecer datos

Si deseas eliminar todos los registros y comenzar de nuevo, abre la consola del navegador y ejecuta:

```js
app.reset();
```

---

🎯 Objetivo del proyecto

Este proyecto tiene fines educativos y demostrativos, mostrando el uso avanzado de:

Programación orientada a objetos en JavaScript.

Manipulación del DOM.

APIs del navegador (Geolocation y Local Storage).

Integración con librerías externas (Leaflet.js).

---

📄 Licencia

Desarrollado con fines de práctica y demostración.
