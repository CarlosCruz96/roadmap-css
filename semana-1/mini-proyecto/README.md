# 🚀 Mini Proyecto — Card de Producto Tipo Amazon

## 📌 Descripción

En este mini proyecto desarrollarás una tarjeta de producto inspirada en el diseño simple de e-commerce tipo Amazon.

El enfoque no es copiar el diseño exacto, sino replicar su **estructura funcional y jerarquía visual**.

---

## 🎯 Objetivo

Construir una card de producto que incluya:

- Imagen del producto  
- Título  
- Precio  
- Rating simple (ej. ★★★★☆)  
- Botón "Agregar al carrito"  

Aplicando buenas prácticas de estructura HTML y estilos reutilizables en CSS.

---

## 📋 Requerimientos Obligatorios

- Diseño limpio y ordenado
- Uso correcto del modelo de caja
- Uso de `box-sizing: border-box`
- No usar estilos inline
- Separar estructura (HTML) de presentación (CSS)
- Mantener jerarquía visual clara

---

## 🧱 Estructura HTML Base

```html
<div class="product-card">
  <img 
    class="product-card__image"
    src="https://via.placeholder.com/300x200" 
    alt="Producto ejemplo"
  >

  <h2 class="product-card__title">
    Audífonos Inalámbricos Bluetooth con Cancelación de Ruido
  </h2>

  <p class="product-card__rating">
    ★★★★☆
  </p>

  <p class="product-card__price">
    $899 MXN
  </p>

  <button class="product-card__button">
    Agregar al carrito
  </button>
</div>
```

---

## 🎨 CSS Base

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #f3f3f3;
  padding: 2rem;
}

.product-card {
  width: 300px;
  background: white;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.product-card__image {
  width: 100%;
  border-radius: 6px;
  margin-bottom: 1rem;
}

.product-card__title {
  font-size: 1rem;
  margin-bottom: 0.5rem;
  line-height: 1.4;
}

.product-card__rating {
  color: #f0a500;
  margin-bottom: 0.5rem;
}

.product-card__price {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.product-card__button {
  width: 100%;
  padding: 0.6rem;
  border: none;
  border-radius: 4px;
  background: #ffd814;
  cursor: pointer;
  font-weight: bold;
}

.product-card__button:hover {
  background: #f7ca00;
}
```

---

## 🧠 Conceptos Aplicados

- Modelo de caja
- Jerarquía visual
- Organización con clases estructuradas
- Separación de responsabilidades (HTML vs CSS)
- Diseño reutilizable y escalable

---

## 🧪 Reto Extra (Opcional)

- Agrega efecto hover en la card completa
- Agrega transición suave en el botón
- Convierte el rating en estrellas con iconos SVG
- Crea una versión `.product-card--featured`

---

## ✅ Resultado Esperado

Una card visualmente profesional, clara y funcional, que respete:

- Espaciado consistente
- Jerarquía visual correcta
- Código limpio y mantenible
- Buena base para escalar a un catálogo completo