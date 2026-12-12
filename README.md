# Navidad en Barcelona: app familiar

App para organizar en familia los planes del viaje (17 dic 2026 – 5 ene 2027). Es una página estática (sin compilación) que guarda los datos en Firebase Firestore, así que todos ven lo mismo desde su celular sin crear cuenta.

## Archivos

- `index.html`: la app.
- `config.js`: configuración de Firebase y PIN familiar opcional.
- `semilla.js`: los planes iniciales. Se cargan solos la primera vez que alguien abre la app.
- `firestore.rules`: reglas de seguridad para pegar en Firebase.

## 1. Firebase (unos 10 min)

1. Entra en https://console.firebase.google.com y crea un proyecto (por ejemplo `navidad-familia`). Puedes desactivar Google Analytics.
2. En el menú, entra a **Firestore Database > Crear base de datos**. Elige una ubicación en Europa y el **modo producción**.
3. En la pestaña **Reglas**, borra lo que haya, pega el contenido de `firestore.rules` y dale a **Publicar**.
4. Ve a **Configuración del proyecto** (el engranaje) **> Tus apps**, toca el ícono web `</>` y registra una app (por ejemplo `app familia`). No hace falta Firebase Hosting.
5. Copia los valores de `firebaseConfig` (apiKey, authDomain, projectId, etc.) dentro de `config.js`. Estos valores no son secretos: están hechos para ir en una página web.
6. El PIN familiar ya está puesto: `2026`. Se pide una sola vez en cada teléfono.

## 2. GitHub (unos 5 min, sin instalar nada)

1. En https://github.com toca **+ > New repository**. Nómbralo `navidad-familia`, déjalo en **Public** y dale a **Create repository**.
2. En la página del repositorio vacío, toca el enlace **uploading an existing file**. Arrastra los 5 archivos (descomprimidos, no el .zip) y dale a **Commit changes**.
3. Si todavía no pusiste la configuración de Firebase, abre `config.js` en GitHub, toca el lápiz, pega los valores y dale a **Commit changes**.

## 3a. Publicar con GitHub Pages (lo más simple)

1. En el repositorio, ve a **Settings > Pages**.
2. En Source elige **Deploy from a branch**, luego la rama **main** y la carpeta **/ (root)**, y dale a **Save**.
3. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/navidad-familia/`. Ese es el enlace para la familia.

## 3b. O publicar con Vercel (unos 3 min)

1. Entra en https://vercel.com con tu cuenta de GitHub.
2. Ve a **Add New > Project** e importa el repositorio.
3. En Framework Preset elige **Other**. No hace falta configurar nada más.
4. Dale a **Deploy**. Vercel te da un enlace `https://...vercel.app` para compartir con la familia.

Cada cambio que se suba al repositorio se publica solo en Vercel.

## Para tener en cuenta

- Quien tenga el enlace puede ver la app, y editarla si pasa el PIN. El PIN solo evita que alguien entre por accidente: no es seguridad de verdad.
- Tu presupuesto (disponible y gastos fijos) no va en el código: lo escribes en la pestaña Cuentas de la app y se guarda en Firebase.
- Las reglas permiten editar hasta el 1 de febrero de 2027. Después la app queda de recuerdo, solo para ver.
