# Busqueda de elementos

## 📌 Métodos para acceder al DOM

- `document.getElementById('id')` – Selecciona un único elemento por su ID.
- `document.getElementsByClassName('clase')` – Devuelve una colección de todos los elementos con esa clase.
- `document.getElementsByTagName('tag')` – Devuelve todos los elementos con esa etiqueta (por ejemplo, 'div', 'li').
- `document.getElementsByName('name')` – Selecciona elementos por el atributo `name` (útil en formularios).
- `document.querySelector('selector')` – Devuelve el **primer** elemento que coincida con un selector CSS.
- `document.querySelectorAll('selector')` – Devuelve **todos** los elementos que coincidan con un selector CSS (como una NodeList).

> 💡 Recuerda: los que devuelven múltiples elementos (`getElementsBy*`, `querySelectorAll`) requieren conversión a array para usar métodos como `map()` o `filter()`.

Siguiente: [ Propiedades y atributos](propiedades-y-atributos)