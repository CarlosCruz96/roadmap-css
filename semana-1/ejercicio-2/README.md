# 🧪 Ejercicio 2 — 3 Variaciones sin Duplicar Reglas

## 📌 Descripción

En este ejercicio se debe aplicar el principio de reutilización de estilos en CSS mediante el uso de **modificadores**, evitando duplicar reglas innecesarias.

El objetivo es mantener una estructura base sólida (`.card`) y extender su comportamiento con clases modificadoras siguiendo una metodología escalable (tipo BEM).

---

## 🎯 Objetivo

Crear tres variaciones visuales de una tarjeta reutilizando la clase base `.card`, sin copiar ni duplicar sus reglas CSS.

Se deben implementar modificadores:

- `.card--dark`
- `.card--outline`
- `.card--primary`

---

## 📋 Requerimientos Obligatorios

- No duplicar reglas de `.card`
- Mantener una clase base reutilizable
- Aplicar modificadores para cambiar apariencia
- Usar una estructura HTML limpia y semántica
- Seguir una convención clara de nombres (ej. BEM)

---

## 🧱 Estructura HTML Base

```html
<div class="card card--dark">
  <h2 class="card__title">Card Dark</h2>
  <p class="card__text">Contenido de ejemplo</p>
  <button class="card__button">Acción</button>
</div>

<div class="card card--outline">
  <h2 class="card__title">Card Outline</h2>
  <p class="card__text">Contenido de ejemplo</p>
  <button class="card__button">Acción</button>
</div>

<div class="card card--primary">
  <h2 class="card__title">Card Primary</h2>
  <p class="card__text">Contenido de ejemplo</p>
  <button class="card__button">Acción</button>
</div>
```

---

## 🎨 CSS Base

```css
.card {
  width: 300px;
  padding: 1.5rem;
  border-radius: 8px;
  background: #f5f5f5;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

.card__title {
  margin-bottom: 0.5rem;
}

.card__text {
  margin-bottom: 1rem;
}

.card__button {
  padding: 0.5rem 1rem;
  border: none;
  cursor: pointer;
  background: #ddd;
}
```

---

## 🧩 Modificadores

```css
.card--dark {
  background: #222;
  color: white;
}

.card--outline {
  background: white;
  border: 2px solid black;
  box-shadow: none;
}

.card--primary .card__button {
  background: blue;
  color: white;
}
```

---

## 🧠 Concepto Clave

La clase `.card` define la estructura y estilos comunes.  
Los modificadores (`--dark`, `--outline`, `--primary`) alteran únicamente lo necesario.

Esto permite:

- Mayor mantenibilidad
- Escalabilidad
- Menos repetición
- Código más limpio

---

## 🧾 Notas Técnicas

- Este patrón sigue el principio **DRY (Don't Repeat Yourself)**.
- Es una práctica común en metodologías como **BEM**.
- Los modificadores nunca deben redefinir completamente el componente base, solo extenderlo o ajustarlo.

---

## ✅ Resultado Esperado

Tres tarjetas visualmente distintas, compartiendo una misma base estructural y estilística, con variaciones aplicadas exclusivamente mediante clases modificadoras.