# Jinsei

![Status](https://img.shields.io/badge/Status-En_desarrollo-blue)
![Category](https://img.shields.io/badge/Category-Productividad_personal-purple)
![Platform](https://img.shields.io/badge/Platform-Windows_|_Android_(PWA)-green)
![Privacy](https://img.shields.io/badge/Datos-Cifrados_de_extremo_a_extremo-success)

**Jinsei** es tu espacio personal para organizar finanzas, salud, calendario, tareas, notas y hábitos. Funciona en el ordenador y en el móvil, en español, inglés y valenciano. Es **gratuita y de uso personal**: no se vende ni se cobra, y no se comparten datos con nadie.

**Tus datos son tuyos.** Se cifran en tu dispositivo antes de salir y se guardan en **tu propia cuenta gratuita de Cloudflare**. Quien creó Jinsei (camu.dev) no tiene acceso a ellos ni a tu cuenta. Sin publicidad ni telemetría.

### [Descargar el instalador](../../releases)

> Jinsei es de uso personal y se entrega «tal cual», sin garantía. Todos los derechos reservados sobre el software (ver [LICENSE.txt](LICENSE.txt)). El código fuente no se distribuye. Material de terceros en [AVISOS-TERCEROS.txt](AVISOS-TERCEROS.txt).

---

## Así se ve
Capturas con datos de ejemplo (no son datos reales).

**Escritorio**

| Hoy | Finanzas |
|---|---|
| ![Hoy](capturas/escritorio-hoy.png) | ![Finanzas](capturas/escritorio-finanzas.png) |

| Organizar | Calendario |
|---|---|
| ![Organizar](capturas/escritorio-organizar.png) | ![Calendario](capturas/escritorio-calendario.png) |

| Gimnasio | Rutinas |
|---|---|
| ![Gimnasio](capturas/escritorio-gimnasio.png) | ![Rutinas](capturas/escritorio-rutinas.png) |

| Nutrición | Personalizar «Hoy» |
|---|---|
| ![Nutrición](capturas/escritorio-nutricion.png) | ![Personalizar](capturas/escritorio-personalizar.png) |

**Móvil**

| Bienvenida | Hoy | Finanzas | Calendario |
|---|---|---|---|
| ![Bienvenida](capturas/movil-bienvenida.png) | ![Hoy](capturas/movil-hoy.png) | ![Finanzas](capturas/movil-finanzas.png) | ![Calendario](capturas/movil-calendario.png) |

| Gimnasio | Rutinas | Nutrición | Personalizar «Hoy» |
|---|---|---|---|
| ![Gimnasio](capturas/movil-gimnasio.png) | ![Rutinas](capturas/movil-rutinas.png) | ![Nutrición](capturas/movil-nutricion.png) | ![Personalizar](capturas/movil-personalizar.png) |

## Funcionalidades

### Tu espacio, a tu manera
- **Elige qué usar:** en la primera apertura una bienvenida te deja activar solo los módulos que quieras; los demás no salen en el menú. Se cambia cuando quieras en Ajustes → Personalizar.
- **«Hoy» como centro de control:** saludo, resumen del día (tareas, hábitos y próximo evento), accesos rápidos y paneles de cada módulo (dinero, tareas, agenda, hábitos, entrenamiento, nutrición…).
- **Diseñador de «Hoy»** (Ajustes → Personalizar): una vista previa en vivo, en móvil y en escritorio, donde **arrastras los paneles** para ordenarlos, cambias su **ancho** (1/3, 1/2, 2/3 o completo), los ocultas o los vuelves a añadir, y eliges la barra inferior del móvil. Para el **móvil** eliges también si cada panel va a **una o dos columnas** y **cuántos elementos** enseñan las listas. No se guarda nada hasta que lo confirmas.
- **Tamaño de la interfaz** (Ajustes → Personalizar): Pequeño, Normal, Grande o Muy grande. Escala textos, botones, iconos y espacios a la vez y se guarda en cada dispositivo, así que el móvil y el ordenador pueden tener tamaños distintos.
- Un color propio por módulo, tarjetas más limpias y navegación pensada para el móvil (barra inferior flotante, pestañas en una sola fila).
- Captura rápida con el botón «+», buscador y paleta de comandos.
- Español, inglés y valenciano; tema claro y oscuro; moneda EUR o USD.

### Finanzas
- Movimientos, cuentas, presupuestos, ahorro y recurrentes, con importes exactos (sin decimales flotantes).

### Salud
- **Gimnasio:** rutinas editables (empezar, editar, duplicar, eliminar) y entrenamiento con una barra fija (tiempo, volumen, series y «Finalizar» siempre a mano), cronómetro de descanso configurable (60, 90, 120 o 180 s), opciones de cada ejercicio plegadas (notas, descanso, superserie, RPE) y lo que hiciste la última vez en cada serie. Récords, progresión por ejercicio, volumen, series y racha semanal; grupos musculares; imágenes de ejercicios; importar tu historial desde Hevy o Strong (CSV) y exportar/importar rutinas.
- **Nutrición:** diario por comidas con un arranque claro cuando aún no hay datos, objetivos de calorías y macros, alimentos propios y recetas, y agua del día. Búsqueda de alimentos y escáner de códigos de barras con Open Food Facts, **opcionales y desactivados hasta que los actives**.
- Sueño, peso y actividad.

### Organización y vida
- Tareas, proyectos, bandeja de entrada, calendario y agenda (en el móvil, desliza para cambiar de mes), notas y diario, hábitos y rutinas.

### Seguridad y privacidad
- Cifrado de extremo a extremo con tu contraseña y **24 palabras de recuperación**: el servidor solo guarda datos cifrados.
- Acceso a tu app protegido con tu correo y un segundo factor (Cloudflare Access).
- Desbloqueo rápido opcional con huella, cara o PIN, según tu dispositivo.
- Copias de seguridad cifradas descargables y restaurables.
- Sin publicidad, analítica ni rastreadores.

### Multiplataforma
- Aplicación web instalable (PWA) en Windows y Android.

### Servicios externos opcionales
Solo si los usas, tu navegador contacta con **Open Food Facts** (alimentos y códigos de barras) y con **jsDelivr** (imágenes de ejercicios del proyecto free-exercise-db). Reciben tu dirección IP y lo que buscas, nunca tus datos guardados. Las imágenes se pueden desactivar en el detalle de un ejercicio.

### ¿Qué es lo que se instala?
Jinsei se instala **en tu propia cuenta de Cloudflare**: una web estática, un pequeño programa de servidor (un Worker) y una base de datos (D1) que hace de buzón de datos ya cifrados. Quien creó Jinsei no tiene acceso a ello. Es solo tuyo.

### Aviso importante
Jinsei es una herramienta de registro personal. **No ofrece consejo médico, nutricional, deportivo, financiero ni fiscal.** Los valores de alimentos de bases externas pueden tener errores: comprueba siempre la etiqueta, sobre todo si tienes alergias.

---

## Qué necesitas
- Un ordenador con Windows.
- Una cuenta gratuita de [Cloudflare](https://dash.cloudflare.com/sign-up). La primera vez Cloudflare pide una tarjeta para activar su protección de acceso; en el plan gratuito no se cobra.
- [Node.js](https://nodejs.org) (botón «LTS»).
- Unos 10 minutos.

## Instalar en 4 pasos
1. **Descarga** `Jinsei-instalador.zip` desde la sección [Releases](../../releases) y descomprímelo.
2. **Doble clic** en `Instalar.cmd`. Se abre una ventana que te guía paso a paso.
3. Cuando te lo pida, sigue en el navegador las indicaciones para proteger tu app con tu correo y un segundo factor (te las explica el propio instalador). Pega los tres datos que te pide.
4. Al terminar te da la **dirección de tu app**. Ábrela, crea tu contraseña y **apunta en papel las 24 palabras**.

En el móvil: abre la misma dirección en Chrome → menú → «Instalar aplicación».

## Muy importante
- **Si pierdes la contraseña y las 24 palabras, tus datos no se pueden recuperar.** Nadie puede ayudarte: es el precio de que sean realmente privados.
- Descarga una copia cifrada de vez en cuando (Ajustes → Datos) y guárdala fuera del dispositivo.
- Guarda el código de recuperación que crea el instalador fuera del ordenador.

## Actualizar
Descarga la versión nueva y vuelve a ejecutar `Instalar.cmd`. Conserva tus datos.

## Desbloqueo rápido (opcional)
En Ajustes → Seguridad puedes entrar con huella, cara o PIN. Depende de tu dispositivo y navegador; si no está disponible, sigue valiendo la contraseña.

## Problemas frecuentes
- *«Necesitas instalar Node.js»*: instálalo desde nodejs.org y vuelve a abrir `Instalar.cmd`.
- *El instalador se detuvo*: puedes volver a ejecutarlo, retoma donde se quedó y no borra nada.
- *No puedo entrar a mi app*: comprueba que el correo es el de la política de acceso de Cloudflare.

---

## Estado del proyecto
Jinsei está **en desarrollo activo**. Aún no ha pasado una revisión legal ni una auditoría de seguridad independiente: úsala bajo tu responsabilidad y mantén siempre copias de seguridad.

## Aviso legal
Gratuita, de uso personal, «tal cual» y sin garantía. Todos los derechos reservados sobre el software © camu.dev. Ver [LICENSE.txt](LICENSE.txt) y [AVISOS-TERCEROS.txt](AVISOS-TERCEROS.txt).

## English summary
Jinsei is a personal, single-user app (money, health, calendar, notes, habits) with end-to-end encryption. You install your own copy in your own free Cloudflare account: download the ZIP from Releases, double-click `Instalar.cmd` (Windows, needs Node.js) and follow the guided steps. If you lose your password and 24 recovery words your data cannot be recovered. Personal use only; all rights reserved; provided "as is".
