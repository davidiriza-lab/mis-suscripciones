# Guía de uso

Todo lo que hace el panel y cómo sacarle provecho. La versión corta está dentro del propio panel, en la pestaña **Guía**.

## La rutina

1. **Al empezar**, mira los anillos. Si Claude está en ámbar y tienes otra cuenta, cambia antes de arrancar, no a media tarea.
2. **Un chat por tarea.** Deja que trabaje y sigue con otra cosa: el punto violeta te dice cuál terminó.
3. **Reparte.** Lo que sea leer mucho va a Gemini; las imágenes y el código mecánico, a GPT; Claude decide, escribe lo delicado y revisa.
4. **Al terminar**, `/cerrar-sesion` (si instalaste los comandos de sesiones) y **Abrir limpio**. Pegas `/iniciar-sesion proyecto` y sigues sin arrastrar el chat viejo.

## Los anillos

- El número es lo que **te queda**, no lo que gastaste.
- Cada IA tiene dos tanques, uno de 5 horas y uno semanal. El anillo muestra el más bajo, que es el que te va a frenar.
- Cian es bien, ámbar es menos de 50 % y rojo es menos de 20 %.
- Te avisa cuando un tanque baja de 20 % y cuando se recarga.
- En la barra de abajo de VS Code está el resumen, `C 97 · G 97 · Ge 100` (Claude, GPT, Gemini). Clic para abrir el panel.

GPT y Gemini solo aparecen si los conectaste.

## Varias cuentas de Claude (Mac)

Debajo de **Claude** sale la lista de cuentas con lo que le queda a cada una.

- **Cambiar:** clic en otra cuenta. No hay que volver a iniciar sesión.
- **Qué cambia:** solo los chats nuevos. Los que están abiertos siguen con la cuenta anterior hasta que los cierres.
- **Agregar una:** en Claude Code, `/login` con esa cuenta (directo, sin `/logout` antes). Después, en la terminal, `cuenta-claude guardar "Nombre"`.
- **El mismo correo en dos organizaciones** cuenta como dos cuentas. Al hacer `/login`, el navegador pregunta cuál.

| En la terminal | Qué hace |
|---|---|
| `cuenta-claude` | lista las cuentas, con ● en la activa |
| `cuenta-claude 2` o `cuenta-claude trabajo` | cambia a esa cuenta |
| `cuenta-claude guardar "Trabajo"` | guarda la cuenta con la que estás |
| `cuenta-claude renombrar 2 "Otra"` | le cambia el nombre |
| `cuenta-claude plan 2 "Max"` | corrige el plan que se muestra (`auto` lo quita) |
| `cuenta-claude borrar "Otra"` | la quita de la lista |

Si una dice **sesión vencida**: cambia a ella, haz `/login` una vez con esa cuenta y corre `cuenta-claude guardar "Nombre"`.

## Tus chats

| Punto | Qué significa |
|---|---|
| Verde | está trabajando |
| Violeta | terminó y no lo has revisado (dura 2 horas) |
| Aro cian | abierto y ya revisado |
| Gris | cerrado |

- Clic en un chat lo abre. El buscador también encuentra los cerrados.
- La **×** lo manda a Recientes. No borra nada: si le vuelves a escribir, regresa a Activos.
- Si una tarea tardó más de 2 minutos, te avisa al terminar, salvo que lo tengas enfrente.

## Chats largos

Cada mensaje vuelve a mandar toda la conversación, así que un chat de 500 mil tokens cuesta varias veces lo de uno nuevo. Suele ser el mayor gasto de la semana.

- **300 mil tokens:** marca ámbar y aviso.
- **500 mil tokens:** marca roja y advertencia.
- **Abrir limpio** cierra esa pestaña y abre un chat nuevo. Ahorra lo mismo que escribir `/clear`.

Con `/iniciar-sesion` y `/cerrar-sesion` (el instalador los ofrece, vienen de [sesiones-claude-code](https://github.com/davidiriza-lab/sesiones-claude-code)):

1. `/cerrar-sesion` guarda lo hecho y lo pendiente en el proyecto.
2. El panel lo detecta y marca **sesión cerrada · Abrir limpio**.
3. Clic: abre el chat nuevo y te deja copiado `/iniciar-sesion proyecto`. Pégalo.
4. Si le sigues escribiendo al chat cerrado, te avisa que sigues pagando todo su contexto.

## GPT (con tu suscripción de ChatGPT)

| Comando en Claude Code | Para qué |
|---|---|
| `/gpt revisa este cambio antes de publicar` | segunda opinión; GPT solo lee |
| `/gpt escribe el código de docs/spec.md` | Claude escribe la especificación, GPT construye en una rama aparte y Claude revisa |
| `/imagen una taza roja sobre fondo blanco` | hace una imagen; con una foto, la edita |
| `/cuota-gpt` | lo que te queda, con detalle |

## Gemini (con tu suscripción de Google)

| Comando en Claude Code | Para qué |
|---|---|
| `/gemini lee esta carpeta y dime dónde se calcula el precio` | leer mucho sin gastar Claude |
| `/gemini resume esta transcripción` | PDFs, juntas, logs |
| `/cuota-gemini` | lo que te queda, con detalle |

Ninguno gasta API: todo sale de tus suscripciones.

## Cómo repartir el trabajo

| Trabajo | Quién |
|---|---|
| Decidir, diseñar, escribir lo delicado, tocar producción | Claude |
| Leer repos, PDFs y transcripciones largas | Gemini |
| Imágenes | GPT (`/imagen`) |
| Código mecánico, con una especificación clara | GPT, en una rama aparte |
| Revisar código antes de publicar | GPT o Gemini, el que no lo escribió |
| Verificar lo que hicieron los otros | Claude, siempre |

El instalador te pregunta si quieres que Claude use a los otros **solo cuando tú lo pidas** o que **reparta por su cuenta** con esta tabla. Se guarda en `~/.claude/CLAUDE.md` y lo puedes cambiar ahí.

## Si algo falla

| Qué ves | Qué hacer |
|---|---|
| El anillo de Claude vacío | abre un chat nuevo y manda un mensaje |
| GPT con error de sesión | `~/.local/bin/codex-sub login` en la terminal y entra con ChatGPT |
| Gemini con error de sesión | `~/.local/bin/agy` en la terminal, entra con Google y sal con `/quit` |
| Una cuenta de Claude «sin dato» | pasa el cursor para ver la razón; casi siempre es sesión vencida |
| No salen los comandos `/gpt` o `/gemini` | abre un chat nuevo de Claude Code |
| Cambiaste de cuenta y un chat sigue igual | ciérralo y ábrelo: solo los nuevos cambian |
