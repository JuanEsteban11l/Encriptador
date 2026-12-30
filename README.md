# Encriptador de Texto

Página web que transforma un texto en un mensaje en clave y lo devuelve a su forma original. Proyecto de Alura Latam.

**Tecnologías:** HTML, CSS y JavaScript, sin librerías.

## Cómo funciona

Cada vocal se cambia por una palabra:

| Letra | Se convierte en |
|---|---|
| `e` | `enter` |
| `i` | `imes` |
| `a` | `ai` |
| `o` | `ober` |
| `u` | `ufat` |

Por ejemplo, `gato` se convierte en `gaitober`. El botón **Copiar** copia el resultado.

Es un ejercicio para practicar textos y eventos en JavaScript. No sirve para proteger contraseñas ni datos reales.

## Cómo usarlo

Descarga el repositorio y abre `index.html` en el navegador. No hay que instalar nada.

## Mejoras pendientes

- Comprobar que el texto solo tenga minúsculas sin acentos: hoy la página lo indica, pero no lo valida.
- Corregir algunas palabras que no vuelven a su forma original, como `llames`.
- Sustituir `document.execCommand("copy")`, que está obsoleto, por la API del portapapeles.
