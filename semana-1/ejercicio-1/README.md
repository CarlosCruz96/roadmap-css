## 🧱 Ejercicio 1 — Replica una tarjeta simple

### 🎯 Objetivo

Construir una tarjeta básica utilizando HTML y CSS que contenga:

- Un título
- Una descripción
- Un botón de acción

Este ejercicio tiene como finalidad reforzar el entendimiento del modelo de caja, el comportamiento del ancho real de los elementos y la aplicación correcta de estilos básicos en CSS.

---

### 📋 Requerimientos

Para completar correctamente el ejercicio debes cumplir con lo siguiente:

- Aplicar `box-sizing: border-box`
- Definir un ancho fijo (ejemplo: `300px`)
- Agregar `padding` interno a la tarjeta
- Centrar la tarjeta horizontalmente en la página
- Implementar un efecto `hover` en el botón
- Mantener una estructura de clases clara y organizada

---

### 🏗 HTML Base

```html
<div class="card">
  <h2 class="card__title">Título</h2>
  <p class="card__description">
    Esta es una descripción de ejemplo.
  </p>
  <button class="card__button">
    Comprar
  </button>
</div>
```