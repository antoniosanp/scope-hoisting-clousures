# scope-hoisting-clousures
Guia de los conceptos de scope, hoisting y clousures en JS

# 📘 Guía práctica de **Scope**, **Hoisting** y **Closures** en JavaScript

Este repositorio está pensado como una **guía clara y progresiva** para entender tres conceptos fundamentales de JavaScript que suelen generar confusión, incluso en personas con experiencia:

* **Scope (alcance)**
* **Hoisting (elevación)**
* **Closures (clausuras)**

El objetivo no es solo que memorices definiciones, sino que **entiendas qué pasa en la cabeza del motor de JavaScript** cuando ejecuta tu código.

---

## 🧠 ¿Por qué estos conceptos son tan importantes?

JavaScript tiene un modelo de ejecución particular:

* El código **no se ejecuta exactamente en el orden en que lo lees**.
* Las variables y funciones **no viven todas en el mismo lugar**.
* Las funciones **recuerdan cosas**, incluso después de haber terminado.

Entender *scope*, *hoisting* y *closures* te permite:

* Evitar errores como `undefined` inesperados
* Escribir código más predecible
* Comprender frameworks modernos (React, Vue, etc.)
* Dejar de “programar por ensayo y error”

---

# 1️⃣ Scope (Alcance)

## 📌 ¿Qué es el scope?

El **scope** define **desde qué partes del código puedes acceder a una variable o función**.

Dicho simple:

> *El scope responde a la pregunta: «¿desde aquí puedo usar esta variable?»*

---

## 🧩 Tipos de scope en JavaScript

### 1. Scope global

Una variable declarada fuera de cualquier función o bloque.

* Existe durante toda la ejecución del programa
* Puede ser usada desde cualquier lugar

```js
let mensaje = "Hola mundo";

function saludar() {
  console.log(mensaje);
}
```

📌 **Idea clave (sin código):**

> Es como un cartel en la plaza del pueblo: todos pueden verlo.

---

### 2. Scope de función

Las variables declaradas dentro de una función **solo existen dentro de esa función**.

```js
function ejemplo() {
  let secreto = "solo aquí";
}

console.log(secreto); // ❌ Error
```

📌 **Idea clave:**

> Una habitación cerrada: lo que hay dentro no se ve desde afuera.

---

### 3. Scope de bloque (`let` y `const`)

Un bloque es cualquier código entre `{}` (if, for, while…).

```js
if (true) {
  let x = 10;
}

console.log(x); // ❌ Error
```

📌 **Idea clave:**

> Cada bloque es una burbuja independiente.

---

### ⚠️ `var` y el problema del scope

```js
if (true) {
  var y = 20;
}

console.log(y); // ✅ Funciona
```

📌 **Conclusión:**

* `var` **no respeta el scope de bloque**
* `let` y `const` sí

---

# 2️⃣ Hoisting (Elevación)

## 📌 ¿Qué es el hoisting?

El **hoisting** es el comportamiento por el cual JavaScript:

> *“mueve” las declaraciones al inicio del scope antes de ejecutar el código.*

⚠️ **Importante:**

* Se elevan las **declaraciones**, no las **asignaciones**

---

## 🧪 Hoisting con `var`

```js
console.log(a); // undefined
var a = 5;
```

Lo que el motor entiende:

```js
var a;
console.log(a);
a = 5;
```

📌 **Idea clave (sin código):**

> JavaScript sabe que la variable existe, pero aún no sabe su valor.

---

## 🧪 Hoisting con `let` y `const`

```js
console.log(b); // ❌ Error
let b = 10;
```

📌 **Zona muerta temporal (TDZ):**

* La variable existe
* Pero **no puede usarse antes de su declaración**

📌 **Idea clave:**

> Está registrada, pero bloqueada hasta que llegas a su línea.

---

## 🧪 Hoisting de funciones

### Funciones declaradas

```js
saludar();

function saludar() {
  console.log("Hola");
}
```

✔️ Funciona porque la función completa se eleva.

---

### Funciones expresadas

```js
saludar(); // ❌ Error

const saludar = function () {
  console.log("Hola");
};
```

📌 **Conclusión:**

* Solo las **declaraciones de función** tienen hoisting completo

---

# 3️⃣ Closures (Clausuras)

## 📌 ¿Qué es un closure?

Un **closure** ocurre cuando:

> *Una función recuerda las variables de su scope exterior, incluso después de que ese scope haya terminado.*

---

## 🧪 Ejemplo básico

```js
function contador() {
  let cuenta = 0;

  return function () {
    cuenta++;
    return cuenta;
  };
}

const sumar = contador();

sumar(); // 1
sumar(); // 2
sumar(); // 3
```

📌 **Qué está pasando:**

* `contador()` ya terminó
* Pero la función interna **sigue recordando `cuenta`**

---

## 🧠 Explicación sin código

Imagina que:

* Una función es una **mochila**
* Cuando se crea, guarda referencias a las variables que necesita
* Aunque la función externa desaparezca, la mochila sigue ahí

Eso es un **closure**.

---

## 📌 ¿Para qué sirven los closures?

* Encapsular datos (simular variables privadas)
* Crear contadores
* Manejar estados
* Callbacks y eventos
* Hooks en React (`useState` funciona con closures)

---

# 🔗 Cómo se conectan estos conceptos

| Concepto | Relación                            |
| -------- | ----------------------------------- |
| Scope    | Define **dónde** vive una variable  |
| Hoisting | Define **cuándo** está disponible   |
| Closure  | Define **qué recuerda** una función |

📌 **Idea final:**

> JavaScript no es confuso — solo es muy consistente una vez entiendes estas reglas.

---

## 🚀 Recomendaciones para practicar

* Reescribe ejemplos usando `var`, `let` y `const`
* Predice el resultado antes de ejecutar el código
* Usa `console.log` para inspeccionar scopes

---

## 📚 Recursos sugeridos

* MDN Web Docs
* JavaScript.info
* DevTools del navegador

---

✨ Si este repositorio te ayudó, ¡una estrella ⭐ siempre se agradece!
