# Jinsei

![Status](https://img.shields.io/badge/Status-En_desarrollo-blue)
![Category](https://img.shields.io/badge/Category-Productividad_personal-purple)
![Platform](https://img.shields.io/badge/Platform-Windows_|_Android_(PWA)-green)
![Privacy](https://img.shields.io/badge/Datos-Cifrados_de_extremo_a_extremo-success)

**Jinsei** es tu espacio personal para organizar dinero, salud, calendario, tareas, notas y hábitos. Funciona en el ordenador y en el móvil, también sin conexión, en español, inglés y valenciano.

**Tus datos son tuyos.** Se cifran en tu dispositivo antes de salir y se guardan en **tu propia cuenta gratuita de Cloudflare**. Quien creó Jinsei (camu.dev) no tiene acceso a ellos ni a tu cuenta. Sin publicidad ni telemetría.

### [Descargar el instalador](../../releases)

> Jinsei es de uso personal y se entrega «tal cual», sin garantía. Todos los derechos reservados (ver [LICENSE.txt](LICENSE.txt)). El código fuente no se distribuye.

---

## Funcionalidades

### Organización personal
- Dinero, salud, calendario, tareas, notas y hábitos.
- Perfil con nombre e imagen, idioma (español, inglés, valenciano) y moneda (EUR, USD).
- Tema claro y oscuro.

### Seguridad y privacidad
- Cifrado de extremo a extremo con tu contraseña y **24 palabras de recuperación**.
- Acceso a tu app protegido con tu correo y un segundo factor (Cloudflare Access).
- Desbloqueo rápido opcional con huella, cara o PIN, según tu dispositivo.
- Copias de seguridad cifradas descargables.

### Multiplataforma
- Aplicación web instalable (PWA) en Windows y Android.
- Funciona sin conexión.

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
Uso personal, «tal cual» y sin garantía de ningún tipo. Todos los derechos reservados © camu.dev. Ver [LICENSE.txt](LICENSE.txt).

## Contacto
[GitHub · camu-al](https://github.com/camu-al)

## English summary
Jinsei is a personal, single-user app (money, health, calendar, notes, habits) with end-to-end encryption. You install your own copy in your own free Cloudflare account: download the ZIP from Releases, double-click `Instalar.cmd` (Windows, needs Node.js) and follow the guided steps. If you lose your password and 24 recovery words your data cannot be recovered. Personal use only; all rights reserved; provided "as is".
