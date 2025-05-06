# Contexto de ejecución de la función

Es seguro decir que la palabra clave this es uno de los conceptos de JavaScript más confusos al comienzo del aprendizaje

El contexto en JavaScript es similar al contexto en una frase:

- Juan corre rápido porque Juan intenta alcanzar el tren.
- Juan corre rápido porque él intenta alcanzar el tren.
  
La segunda frase parece más concisa. El sujeto de la frase es Juan y podemos decir que el contexto de la frase es Juan, porque él es el foco en este momento particular de la frase. 

Y del mismo modo, un objeto puede ser el contexto de ejecución actual de una función.

Ejemplo:

```js

const Juan = {
  username: "Juan",
  showName() {
    console.log(Juan.username);
  },
};

Juan.showName();
```

Referirse a las propiedades del objeto dentro de los métodos utilizando el nombre del propio objeto, es similar a utilizar Juan en lugar de él.

La palabra clave reservada this puede utilizarse dentro de las funciones. En tiempo de ejecución, una referencia al objeto en el contexto de la función se escribe en this. en el contexto en el que ha sido llamado. De esta manera, podemos acceder a las propiedades y métodos de este objeto en el cuerpo de la función.

```js
// Petya corre rápido porque él (this) intenta alcanzar el tren.
const Juan = {
  username: "Juan",
  showName() {
    console.log(this.username);
  },
};

Juan.showName();
```
---

Ejemplo:

```js 
const bookShelf = {
  authors: ["Bernard Cornwell", "Robert Sheckley"],
  getAuthors() {
    return this.authors;
  },
  addAuthor(authorName) {
    this.authors.push(authorName);
  },
};

console.log(bookShelf.getAuthors()); // ["Bernard Cornwell", "Robert Sheckley"]
bookShelf.addAuthor("Tanith Lee");
console.log(bookShelf.getAuthors()); // ["Bernard Cornwell", "Robert Sheckley", "Tanith Lee"]
```

Los métodos `getAuthors` y `addAuthor` son funciones (métodos del objeto) que son llamados en el contexto del objeto `bookShelf`. Cuando se ejecutan, una referencia al objeto `bookShelf` se escribe en `this` y podemos referirnos a sus propiedades y métodos.