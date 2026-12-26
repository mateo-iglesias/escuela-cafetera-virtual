# ☕ Escuela Cafetera Virtual

Plataforma web gratuita de formación en **café y cooperativismo** para caficultores, asociados de cooperativas y profesores que dan capacitaciones.

**👉 Pruébala: [escuelacafetera.com](https://escuelacafetera.com)**

![Portada de la Escuela Cafetera Virtual](portada.png)

## El problema

En muchas fincas cafeteras hay poca señal, y la formación suele depender de talleres presenciales. Esta plataforma lleva cursos cortos al celular y sigue funcionando sin internet.

## Qué incluye

**10 cursos · 30 módulos · 75 lecciones · 117 preguntas de práctica**

| Línea café | Línea cooperativa |
|---|---|
| Secado y humedad del café | Cooperativismo básico |
| Cultivo y renovación | Economía solidaria |
| Cosecha y beneficio | Derechos y deberes del asociado |
| Calidad y defectos | Liderazgo y asambleas |
| Introducción a la catación | |
| Comercialización y precio | |

- **Quiz** al final de cada módulo.
- **Insignia y certificado de participación** al completar un curso.
- **Modo juego**, con preguntas contra el reloj.
- **Modo aula**, con letra grande para proyectar en talleres.

## Cómo está hecha

| Parte | Solución |
|---|---|
| Interfaz | HTML, CSS y JavaScript, sin frameworks |
| Instalación | Aplicación web progresiva (PWA): se instala desde el navegador, sin tienda de aplicaciones |
| Uso sin internet | *Service worker* que guarda la app y los cursos en el dispositivo |
| Contenido | Cursos en archivos JSON, separados del código: se puede agregar o corregir un curso sin tocar la aplicación |
| Avance de cada persona | Se guarda solo en su dispositivo; no hay que crear una cuenta |

## Decisiones de diseño

- **Sin cuentas ni contraseñas:** entrar solo pide un nombre, para que nadie se quede por fuera por un registro.
- **Primero sin conexión:** después de la primera visita, funciona aunque no haya señal.
- **Lenguaje y letra claros:** lecciones cortas, pensadas para todas las edades.

## Sobre este repositorio

Aquí se explica el proyecto. El código fuente no está publicado; la plataforma se puede usar completa y gratis en el enlace de arriba.

## Autor

**Anderson Mateo Iglesias Suarez**
[LinkedIn](https://www.linkedin.com/in/anderson-mateo-iglesias-suarez-0a8b69262) · [GitHub](https://github.com/mateo-iglesias)
