# 🧪 Ejercicio 3 — Experimento de Cascada

## 📌 Descripción

Este ejercicio está diseñado para comprender cómo el navegador decide qué reglas CSS aplicar cuando existen conflictos.

El objetivo es observar el comportamiento de:

- La **cascada**
- El **orden de declaración**
- La **especificidad**

---

## 🎯 Objetivo

Analizar qué regla CSS gana cuando:

1. Dos selectores idénticos compiten.
2. Un selector de tipo compite contra un selector de clase.

---

## 🧪 Parte 1 — Misma Especificidad, Diferente Orden

### Código:

```css
.card {
  background: red;
}

.card {
  background: blue;
}
```

### 🔎 Observación

El fondo será **azul**.

### 📖 ¿Por qué?

Ambas reglas:

- Tienen el mismo selector.
- Tienen la misma especificidad.
- Afectan exactamente al mismo elemento.

👉 Cuando la especificidad es igual, **gana la última declaración**.

Esto es la **cascada en acción**.

---

### 🔄 Ahora invierte el orden:

```css
.card {
  background: blue;
}

.card {
  background: red;
}
```

### 🔎 Resultado

El fondo será **rojo**.

### 📖 Conclusión

Cuando la especificidad es idéntica,  
📌 **El orden importa.**  
La última regla declarada gana.

Esto es puro comportamiento de **cascada**, no de especificidad.

---

## 🧪 Parte 2 — Diferente Especificidad

### Código:

```css
div {
  background: yellow;
}

.card {
  background: green;
}
```

### 🔎 Pregunta: ¿Quién gana?

Gana **`.card` → fondo verde**.

---

## 📊 Análisis

### Especificidad:

- `div` → Selector de tipo → Especificidad: 0-0-1
- `.card` → Selector de clase → Especificidad: 0-1-0

La clase tiene mayor peso que el selector de tipo.

👉 Aunque `div` estuviera declarado después, `.card` seguiría ganando.

---

## 🧠 Entonces… ¿Especificidad o Cascada?

Depende del caso:

| Escenario | ¿Quién decide? |
|-----------|----------------|
| Selectores con misma especificidad | Cascada (orden) |
| Selectores con diferente especificidad | Especificidad |

---

## 🔥 Conclusión Mental Correcta

El navegador sigue este orden de prioridad:

1. Importancia (`!important`)
2. Especificidad
3. Orden de aparición (cascada)

Si dos reglas tienen el mismo peso, gana la última.  
Si una tiene mayor especificidad, gana aunque aparezca antes.

---

## 🧠 Resultado Esperado del Ejercicio

Después de este experimento debes poder responder sin dudar:

- Cuando dos reglas son iguales → importa el orden.
- Cuando una regla es más específica → importa el peso.
- La cascada solo actúa cuando la especificidad empata.

Ese es el modelo mental correcto.