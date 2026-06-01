Tarea Banco Pichincha
Este repositorio es la tarea de diseño responsivo para Android. La idea fue armar la pantalla de inicio de sesión parecida a la app del Banco Pichincha (solo la parte visual, no hace login ni nada por el estilo).

Es un proyecto académico, no es la app oficial del banco.

Qué hace la app
Al abrirla se ve una sola pantalla con:

el logo arriba y la versión (9.5.0),
la ilustración del centro con el celular y las personas,
el mensaje de “cuida tus contraseñas…”,
las 3 tarjetas (usuario/contraseña, huella, pin),
abajo Ubícanos, Clave digital y Llámanos,
y el texto de “¿Ingresar con otro usuario?”.
Todo está hecho en XML en activity_main.xml. En MainActivity casi no hay código, solo se carga el layout.

Capturas del diseño


Diseño de referencia

<img width="440" height="852" alt="image" src="https://github.com/user-attachments/assets/df4ece46-f335-4274-878b-f6a13d06cd8d" />

Pantalla en el emulador

<img width="308" height="547" alt="image" src="https://github.com/user-attachments/assets/b81fc327-98a1-4b7c-83dc-68e0703c7499" />






Cómo está organizado el repo
Lo principal está en app/src/main/:

res/layout/activity_main.xml → la pantalla completa
res/drawable/ → imágenes e íconos
res/values/strings.xml → textos
res/values/colors.xml → colores
MainActivity.java → solo abre el layout
Diseño responsivo (qué hice)
Usé NestedScrollView para que en pantallas chicas se pueda bajar y no se corte nada.

Las 3 tarjetas al principio se veían disparejas porque “Usuario y contraseña” ocupa dos líneas. Les puse la misma altura y limité el texto a 2 líneas para que queden parejas.

Cómo correrlo
Abrir en Android Studio.
Gradle sync.
Emulador API 34+.
Run.
Autor
Nombre: García Bazurto Kevin
Curso: 6 Soft A
