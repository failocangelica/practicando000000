1. Qué es el Diseño Responsivo

Es una técnica de diseño web que adapta automáticamente la estructura y los elementos de una página al tamaño de la pantalla del dispositivo.
👉 Su objetivo es que el usuario tenga una buena experiencia visual y de navegación sin importar si entra desde un celular, una tablet o una PC.

🧩 2. Principios del Diseño Responsivo

El diseño responsivo se basa en tres pilares principales:

Diseño fluido (%):
En lugar de usar tamaños fijos en píxeles, se usan porcentajes o unidades relativas para que los elementos se ajusten al ancho de la pantalla.

Imágenes flexibles:
Las imágenes cambian de tamaño sin distorsionarse gracias a reglas como max-width: 100%; y height: auto;.

Media Queries:
Son reglas en CSS que permiten aplicar estilos diferentes según el ancho del dispositivo, por ejemplo:

@media (max-width: 600px) {
  /* estilos para celulares */
}

Diseño fluido (%):
En lugar de usar tamaños fijos en píxeles, se usan porcentajes o unidades relativas para que los elementos se ajusten al ancho de la pantalla.

Imágenes flexibles:
Las imágenes cambian de tamaño sin distorsionarse gracias a reglas como max-width: 100%; y height: auto;.

Media Queries:
Son reglas en CSS que permiten aplicar estilos diferentes según el ancho del dispositivo, por ejemplo:

@media (max-width: 600px) {
  /* estilos para celulares */
}
----------
3. Reglas de Accesibilidad (AT – Accessibility)

El diseño responsivo no solo debe verse bien, sino también ser accesible para todos los usuarios, incluso aquellos con discapacidades.
Algunas buenas prácticas son:

Texto legible (mínimo 16px y buen contraste).

Botones grandes y fáciles de tocar (mínimo 44x44px).

Usar el atributo alt en las imágenes para describirlas a lectores de pantalla.
--------------

4. Imágenes Responsivas

Se pueden usar dos técnicas:

Atributo srcset: permite cargar diferentes tamaños de imagen según el dispositivo.
<img src="foto-800.jpg" srcset="foto-400.jpg 400w, foto-800.jpg 800w" sizes="(max-width: 600px) 400px, 800px" alt="Ejemplo">

5. Importancia y utilidad

Conocer diseño responsivo nos ayuda a:

Crear sitios modernos y profesionales.

Asegurar que cualquier persona pueda navegar sin problemas.

Ahorrar tiempo, ya que no es necesario hacer una versión diferente para cada tipo de dispositivo.

🧠 6. Cierre – Lo que aprendí

Las tres ideas principales que me llevo de la sesión son:

El diseño responsivo mejora la experiencia del usuario.

Las Media Queries son clave para adaptar estilos a cada pantalla.

La accesibilidad hace que las páginas sean inclusivas y usables para todos.
Imágenes con CSS: usar background-size: cover; o contain; para que se ajusten correctamente.

Ejemplo con srcset:
