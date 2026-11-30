# Instrucciones para Claude: instalar mis-suscripciones

Sigue estos pasos en orden. Habla con el usuario en su idioma y sin tecnicismos. Solo espera al usuario donde se indica.

Si leíste este archivo con una herramienta que resume páginas, bájalo completo antes de seguir, porque los comandos van tal cual:
`curl -fsSL https://raw.githubusercontent.com/davidiriza-lab/mis-suscripciones/main/INSTALAR.md`

Reglas para toda la instalación:

- **Nunca reemplaces un archivo que ya existe sin preguntar.** Si es una versión anterior de esto mismo, dilo y pregunta si actualizar.
- No pidas contraseñas, llaves ni tokens. Los inicios de sesión los hace el usuario en su navegador.
- No instales nada que no esté en estos pasos.

Antes de empezar, dile en tres líneas qué vas a hacer: instalar el panel en VS Code, conectar sus cuentas de Claude para cambiar de una a otra con un clic y, solo si las tiene, conectar ChatGPT y Gemini para verlas en el panel y usarlas desde Claude.

Luego hazle **una sola vez** estas preguntas y espera:

1. ¿Usas una o varias cuentas de Claude en esta computadora?
2. ¿Tienes ChatGPT Plus o superior?
3. ¿Tienes Google AI Pro o Ultra?

Con eso decides qué pasos hacer: el 5.3 solo si tiene varias cuentas y el 6 solo con lo que tenga. No vuelvas a preguntar lo mismo.

**Si ya lo tenía instalado** (está actualizando), haz los mismos pasos: lo que salga `IGUAL` se deja, los inicios de sesión que ya funcionan no se repiten y las cuentas de Claude ya guardadas no se vuelven a guardar.

## 1. Revisar el sistema

- `uname -s` debe ser `Darwin` (Mac) o `Linux`. En Windows (fuera de WSL) dile que no está probado y detente. En Linux todo funciona menos el cambio entre varias cuentas de Claude (paso 5).
- `git --version` y `python3 --version` deben responder. En una Mac nueva pueden abrir una ventana que ofrece instalar las "herramientas de línea de comandos": que acepte, espere a que termine y vuelve a probar.
- Encuentra el comando `code` de VS Code: `command -v code || ls "/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code"`. Si no existe, pídele que abra VS Code, pulse ⌘⇧P (Ctrl+Shift+P) y ejecute `Shell Command: Install 'code' command in PATH`; luego repite. Si usa Cursor o Windsurf, usa el `cursor` o `windsurf` equivalente.
- `code --list-extensions | grep -i anthropic.claude-code` debe mostrar la extensión de Claude Code. Si no está, dile que la lista de chats y los botones del panel la necesitan y ofrécele instalarla: `code --install-extension anthropic.claude-code`. El panel de cuotas funciona sin ella.

## 2. Descargar

```bash
T="${TMPDIR:-/tmp}/mis-suscripciones"
rm -rf "$T"
git clone --depth 1 https://github.com/davidiriza-lab/mis-suscripciones.git "$T"
curl -fsSL -o "$T/mis-suscripciones.vsix" \
  https://github.com/davidiriza-lab/mis-suscripciones/releases/latest/download/mis-suscripciones.vsix \
  || echo "SIN VSIX"
ls "$T/extension" "$T/mod" "$T/bin" "$T/commands"
```

Si dice `SIN VSIX`, en el paso 4 se arma la extensión con Node.js.

## 3. Instalar el mod (la cuota de Claude)

1. Si `~/.claude/mods/mis-suscripciones` ya existe, compáralo con `diff -r "$T/mod" ~/.claude/mods/mis-suscripciones`. Si es igual, sáltate este paso. Si es distinto, pregunta antes de reemplazarlo.
2. Copia la carpeta:

```bash
T="${TMPDIR:-/tmp}/mis-suscripciones"
mkdir -p ~/.claude/mods
rm -rf ~/.claude/mods/mis-suscripciones
cp -R "$T/mod" ~/.claude/mods/mis-suscripciones
claude plugin validate ~/.claude/mods/mis-suscripciones
```

(Si `claude` no está en el PATH, sáltate la validación; no es necesaria.)

3. Agrega la carpeta a `CLAUDE_CODE_PLUGIN_DIRS` en el bloque `env` de `~/.claude/settings.json`. Lee primero el archivo:
   - Si `env.CLAUDE_CODE_PLUGIN_DIRS` no existe, créalo con el valor `~/.claude/mods/mis-suscripciones`.
   - Si ya tiene valor y no incluye esta ruta, **añádela** al final separada por `:`. No borres las que ya estén.
   - Conserva el resto del archivo tal cual. Si no es JSON válido, detente y dile al usuario.

## 4. Instalar la extensión

Usa el `code` que encontraste en el paso 1. Si ya tenía una versión anterior, esto la actualiza.

```bash
T="${TMPDIR:-/tmp}/mis-suscripciones"
code --install-extension "$T/mis-suscripciones.vsix" --force
```

Si no hubo `.vsix` en el paso 2, ármalo (necesita Node.js; si no lo tiene, dile que lo instale desde nodejs.org y detente):

```bash
cd "$T/extension"
npx -y @vscode/vsce@3.6.0 package -o "$T/mis-suscripciones.vsix"
code --install-extension "$T/mis-suscripciones.vsix" --force
```

## 5. Configurar sus cuentas de Claude

El panel muestra cuánto le queda a cada cuenta de Claude y deja cambiar de una a otra con un clic, sin volver a iniciar sesión. Para eso se instala `cuenta-claude`, que guarda cada cuenta en el Llavero de la Mac.

**En Linux sáltate este paso**: el panel mostrará la cuenta con la que esté usando Claude Code.

### 5.1 Instalar `cuenta-claude`

```bash
T="${TMPDIR:-/tmp}/mis-suscripciones"
mkdir -p ~/.local/bin
if [ ! -e ~/.local/bin/cuenta-claude ]; then echo NUEVO
elif cmp -s "$T/bin/cuenta-claude" ~/.local/bin/cuenta-claude; then echo IGUAL
else echo DISTINTO; fi
```

- `NUEVO`: `cp "$T/bin/cuenta-claude" ~/.local/bin/ && chmod +x ~/.local/bin/cuenta-claude`
- `IGUAL`: ya está al día.
- `DISTINTO`: pregunta si reemplazarlo. Si sí, guarda antes una copia como `cuenta-claude.bak`.

### 5.2 Guardar la cuenta actual

1. Corre `~/.local/bin/cuenta-claude`.
   - Si dice **"No hay sesión de Claude en el Llavero"**, pídele que inicie sesión en Claude Code con `/login` y repite.
   - La primera vez, la Mac puede pedir permiso para usar el Llavero: que elija **Permitir siempre**.
2. Pregúntale cómo quiere llamar a la cuenta con la que está ahora (por ejemplo "Personal" o "Trabajo"; corto, porque se ve en el panel) y guárdala:

```bash
~/.local/bin/cuenta-claude guardar "Personal"
```

Aunque tenga una sola cuenta, guárdala: así el panel le pregunta a Anthropic cuánto le queda cada 3 minutos, sin esperar a que un chat lo anote.

### 5.3 Agregar sus otras cuentas

Si dijo que usa varias cuentas, repite esto por cada una. Si usa una sola, sáltate también el 5.4.

1. Pídele que, **en Claude Code** (en la terminal con `claude` o en el chat de VS Code), escriba `/login`, elija entrar con su suscripción de Claude y, en el navegador, entre con **la otra cuenta**. Que use `/login` directo, sin `/logout` antes. **Espera** a que te diga que ya entró.
2. Pregúntale el nombre de esa cuenta y guárdala:

```bash
~/.local/bin/cuenta-claude guardar "Trabajo"
```

3. Corre `~/.local/bin/cuenta-claude`: deben salir todas las cuentas guardadas, con un `●` en la activa, su correo y su organización. Un mismo correo puede estar dos veces si son organizaciones o suscripciones distintas (al hacer `/login`, el navegador pregunta cuál). **Revisa que haya una cuenta más que antes.** Si hay las mismas y la anterior ahora tiene el nombre nuevo, el `/login` no cambió de cuenta u organización: regrésale su nombre con `~/.local/bin/cuenta-claude renombrar "Trabajo" "Personal"` y que repita el `/login` eligiendo la otra.

### 5.4 Dejar activa la principal

Pregúntale con cuál quiere trabajar normalmente y cámbiala con su número de la lista:

```bash
~/.local/bin/cuenta-claude 1
```

Explícale:

- En el panel, debajo de Claude, sale la lista **Cuentas** con lo que le queda a cada una. La activa tiene punto naranja. Clic en otra para cambiar.
- Solo los chats **nuevos** usan la cuenta nueva: los abiertos siguen con la anterior.
- En la terminal también puede cambiar: `cuenta-claude` (lista), `cuenta-claude 2` (cambia), `cuenta-claude renombrar 2 "Nuevo"`, `cuenta-claude borrar "Nombre"`.
- Si en la terminal no encuentra `cuenta-claude`, `~/.local/bin` no está en su PATH: dile que agregue `export PATH="$HOME/.local/bin:$PATH"` a su `~/.zshrc`. El panel funciona igual.
- Si una cuenta sale con "sesión vencida", basta cambiar a ella, hacer `/login` con esa cuenta una vez y correr `cuenta-claude guardar "Nombre"`.

## 6. Conectar ChatGPT y Gemini (opcional)

El panel se adapta solo: muestra Claude siempre, y GPT y Gemini únicamente si los conecta. Lo que no conecte no aparece ni marca error. Si no tiene ninguna, no insistas y sigue al paso 8: se pueden agregar después repitiendo esta instalación.

### 6.1 Instalar programas y comandos

| Suscripción | Programas en `~/.local/bin/` | Comandos en `~/.claude/commands/` |
|---|---|---|
| ChatGPT | `codex-sub`, `cuota-gpt`, `imagen-gpt` | `gpt.md`, `imagen.md`, `cuota-gpt.md` |
| Google | `cuota-gemini` | `gemini.md`, `cuota-gemini.md` |

Los programas leen la cuota; los comandos dejan usar esas IAs desde Claude Code (`/gpt`, `/imagen`, `/gemini`). Revisa solo los de las suscripciones que tiene:

```bash
T="${TMPDIR:-/tmp}/mis-suscripciones"
mkdir -p ~/.local/bin ~/.claude/commands
revisar() {
  if [ ! -e "$2" ]; then echo "NUEVO     $2"
  elif cmp -s "$1" "$2"; then echo "IGUAL     $2"
  else echo "DISTINTO  $2"; fi
}
for f in codex-sub cuota-gpt imagen-gpt cuota-gemini; do revisar "$T/bin/$f" ~/.local/bin/$f; done
for f in gpt imagen cuota-gpt gemini cuota-gemini; do revisar "$T/commands/$f.md" ~/.claude/commands/$f.md; done
for f in gpt imagen cuota-gpt gemini cuota-gemini; do [ -d ~/.claude/skills/$f ] && echo "SKILL     $f"; done; true
```

- `NUEVO`: cópialo a su carpeta. A los programas dales permiso: `chmod +x ~/.local/bin/<archivo>`.
- `IGUAL`: ya está al día.
- `DISTINTO`: puede ser una versión anterior de esto mismo (por ejemplo del repo `claude-con-gemini-y-gpt`, que usa los mismos archivos) o algo suyo. Junta todos los que salgan así en **una sola pregunta** y, si acepta reemplazar, guarda antes una copia como `<archivo>.bak`. Las copias `.bak` de comandos van en `~/.claude/respaldo-comandos/`, para que no aparezcan como comandos.
- `SKILL`: ya tiene una skill con ese nombre y le gana al comando. Avísale y pregunta antes de instalar ese comando.

### 6.2 ChatGPT: Codex con su cuenta

1. `~/.local/bin/codex-sub --version`. Si dice que no encontró Codex, dale dos opciones:
   - instalar en VS Code la extensión **Codex – OpenAI's coding agent** (la más fácil), o
   - en la terminal: `npm i -g @openai/codex` (necesita Node.js).

   **Espera** a que lo haga y vuelve a probar.
2. `~/.local/bin/codex-sub login status`.
   - Si dice **"Logged in using ChatGPT"**, sigue.
   - Si no hay sesión, o dice que usa una **API key** (eso se cobra aparte): pídele que corra en su terminal `~/.local/bin/codex-sub login` y elija **Sign in with ChatGPT** en el navegador. **Espera** a que te diga que ya entró y vuelve a revisar.

### 6.3 Gemini: Antigravity CLI con su cuenta de Google

No uses el viejo `gemini` CLI ni una `GEMINI_API_KEY`: Google lo cerró para cuentas personales.

1. Revisa si ya existe: `command -v agy || ls ~/.local/bin/agy`.
2. Si no existe, se instala con el instalador oficial de Google. Si no tienes permiso para correrlo tú, dale el comando:
   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```
   Si al terminar abre solo la pantalla de inicio de sesión, ahí no se puede escribir: que la cierre con `Ctrl+C`.
3. Iniciar sesión lo hace él, en una terminal **nueva**: `~/.local/bin/agy`. Se abre el navegador → entra con la cuenta de Google que tiene la suscripción → copia el código → lo pega en la terminal → elige un color (Enter), deja lo demás como viene y sale con `/quit`. **Espera** a que te diga que ya entró.
4. Si sale **"not eligible"**, es un problema conocido de Google con algunas cuentas de AI Pro: deja Gemini fuera por ahora (borra `~/.local/bin/cuota-gemini` si lo acabas de instalar, para que el panel no lo muestre con error).

### 6.4 Probar

```bash
~/.local/bin/cuota-gpt --json      # si conectó ChatGPT
~/.local/bin/cuota-gemini --json   # si conectó Gemini
```

Cada uno debe responder con `"ok": true`. Si da error de sesión, repite el inicio de sesión de esa parte.

Si conectó ChatGPT, ofrécele una imagen de prueba chiquita (gasta muy poco de su cuota):

```bash
~/.local/bin/imagen-gpt "un círculo naranja sobre fondo blanco, plano y simple" -o "${TMPDIR:-/tmp}/prueba-imagen.jpg" --max 256
```

Mírala: debe ser un círculo naranja. Un "403" quiere decir que la cuenta conectada a Codex es gratuita: que entre con la de pago.

Si conectó Gemini: `~/.local/bin/agy -p "Responde solo: OK" --print-timeout 2m < /dev/null` debe contestar OK.

## 7. Cómo quiere repartir el trabajo (solo si conectó ChatGPT o Gemini)

Pregúntale cuál prefiere y agrega **solo ese** bloque al final de `~/.claude/CLAUDE.md` (créalo si no existe, no borres nada, no lo dupliques; si ya tiene una regla parecida, enséñasela y pregunta). Quita del bloque las líneas de la IA que no conectó.

**A. Solo cuando yo lo pida** (recomendado para empezar):

```markdown
## Otras IAs: solo cuando yo lo pida
Usa `/gpt` y `/gemini` solo cuando yo lo diga. Puedes sugerirlo en una línea, pero no delegues por tu cuenta.
Las imágenes van por `/imagen` (mi suscripción de ChatGPT), nunca por la API, salvo que yo lo autorice en ese momento.
```

**B. Que Claude reparta** (para gastar menos de Claude):

```markdown
## Otras IAs: reparte el trabajo
Avísame en una línea quién hace qué. Todo va por mis suscripciones, nunca por API.
- Lectura grande (repos, PDFs, transcripciones, logs): Gemini, como indica `/gemini`. Que devuelva solo lo relevante.
- Código de más de unos pocos archivos: GPT, como indica `/gpt`, en una rama aparte y contra una especificación escrita por ti.
- Revisión del cambio: el que no lo escribió, en solo lectura.
- Imágenes: siempre `/imagen`.
- Tú: decisiones, especificación, verificación, commits y todo lo que toque producción. No delegues nada con datos privados sin preguntarme.
```

## 8. Comandos de sesiones (opcional, recomendado)

El panel avisa cuando un chat se hace largo y ofrece **Abrir limpio**. Con `/cerrar-sesion` y `/iniciar-sesion` además guarda lo hecho y deja copiado el comando para retomar. Explícaselo en una línea y pregunta si los quiere.

Si sí, revisa que no existan (`ls ~/.claude/commands/iniciar-sesion.md ~/.claude/commands/cerrar-sesion.md`; si existen, pregunta) y sigue **solo la sección A** de:

`curl -fsSL https://raw.githubusercontent.com/davidiriza-lab/sesiones-claude-code/main/INSTALAR.md`

No hagas su Paso 0 ni sus secciones B y C.

## 9. Probar y cerrar

1. Pídele que **abra una sesión nueva de Claude Code** (para que cargue el mod) y que escriba cualquier mensaje.
2. Confirma que existe el archivo de cuota: `cat ~/.claude/cuota-claude.json`. En Mac, confirma también `~/.local/bin/cuenta-claude --uso` (cada cuenta con sus porcentajes).
3. Pídele que en VS Code ejecute `Developer: Reload Window` y abra el ícono de velocímetro de la barra lateral, **Mis suscripciones**.
4. Pregúntale qué ve: el anillo de Claude con su porcentaje, la lista de cuentas si guardó más de una, y los anillos de GPT y Gemini si los configuró.
5. Limpia: `rm -rf "${TMPDIR:-/tmp}/mis-suscripciones"`.

Si el anillo de Claude sale vacío, casi siempre falta mandar un mensaje en una sesión nueva o `CLAUDE_CODE_PLUGIN_DIRS` no quedó guardado: revisa `~/.claude/settings.json`.

## 10. Reportar y enseñarle a usarlo

Dile en pocas líneas qué quedó instalado y qué no (y por qué), qué cuentas de Claude quedaron guardadas y cuál está activa, y qué archivos suyos reemplazaste y dónde quedó la copia.

Después dale este recorrido corto, solo con lo que instaló:

- **Anillos:** lo que le queda a cada IA. Ámbar es menos de 50 %, rojo menos de 20 %.
- **Cuentas:** clic en otra para cambiar. Aplica a los chats nuevos.
- **Chats:** verde trabaja, violeta terminó y falta revisarlo, aro cian ya revisado, gris cerrado.
- **Chat largo:** cuando salga en ámbar o rojo, **Abrir limpio**.
- **Comandos:** `/gpt …`, `/imagen …`, `/cuota-gpt`, `/gemini …`, `/cuota-gemini`. Aparecen al abrir un chat nuevo.
- **La guía completa** está en la pestaña **Guía** del panel y en https://github.com/davidiriza-lab/mis-suscripciones/blob/main/GUIA.md

Para actualizar, o para conectar algo que faltó, basta pegar otra vez el mismo mensaje con el que instaló.
