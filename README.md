# 🎁 Amigo Secreto

Aplicación web sencilla para organizar un amigo secreto y compartirlo por WhatsApp. Sin registros, sin servidor y sin base de datos: un solo archivo HTML que funciona en cualquier navegador y se puede publicar gratis en GitHub Pages.

## ✨ Características

- **El organizador crea el sorteo solo**: escribe los nombres y la página le genera un enlace.
- **Compartir por WhatsApp** con un clic, o copiar el enlace.
- **Cada persona ve únicamente su amigo secreto**: escribe su nombre y toca el regalo para revelarlo (se puede ocultar de nuevo).
- **Soporte para menores sin dispositivo**: una casilla permite escribir el nombre de uno o más niños y ver también su amigo secreto.
- **Resultado estable**: si alguien vuelve a escribir su nombre, le sale siempre el mismo amigo secreto.
- **Nadie se saca a sí mismo**: el sorteo forma un solo ciclo.
- Ignora tildes, mayúsculas y espacios extra al buscar nombres.
- Diseño colorido, adaptable a celular y con modo oscuro automático.

## 🚀 Cómo se usa

### Organizador
1. Abrir la página (sin nada después de la URL).
2. Escribir los participantes, uno por línea, incluyendo a los menores (mínimo 3).
3. Pulsar **Crear sorteo y generar enlace**.
4. Copiar el enlace o enviarlo por WhatsApp.

> No cambies la lista después de compartir el enlace: un enlace nuevo genera un sorteo nuevo.

### Participantes
1. Abrir el enlace recibido.
2. Escribir su nombre y pulsar **Descubrir mi amigo secreto**.
3. Si tienen un menor sin dispositivo, marcar la casilla y escribir su nombre.
4. Tocar el regalo para ver el resultado.

## ⚙️ Cómo funciona por dentro

- La lista de participantes y una semilla aleatoria se codifican en base64 dentro del fragmento del enlace (`#...`). El servidor nunca los recibe.
- El sorteo es **determinístico**: se ordenan los nombres, se mezclan con un generador pseudoaleatorio inicializado con la semilla (Fisher-Yates + mulberry32) y cada persona regala a la siguiente en el ciclo.
- Como todos los dispositivos usan los mismos datos y el mismo algoritmo, todos obtienen el mismo resultado sin necesidad de sincronizar nada.

## 📦 Publicar en GitHub Pages

1. Crear un repositorio y subir `index.html` (y `favicon.ico` si se usa).
2. Ir a **Settings → Pages**.
3. En **Branch** elegir `main` y la carpeta `/ (root)`, y guardar.
4. El sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Para agregar un icono, en el `<head>` de `index.html`:

```html
<link rel="icon" href="favicon.ico" type="image/x-icon">
```

## ⚠️ Limitaciones conocidas

- **No es secreto absoluto.** Como todo ocurre en el navegador, alguien con conocimientos técnicos puede decodificar el enlace y calcular el sorteo completo. Es adecuado para familias, amigos y grupos de confianza.
- Los enlaces con muchos participantes son largos (WhatsApp los maneja bien).
- No hay restricciones (por ejemplo, que dos personas no se regalen entre sí).
- No guarda historial ni permite editar un sorteo ya creado.

## 🛣️ Ideas a futuro

- Versión con backend (por ejemplo Java + Spring Boot + MySQL) para que el sorteo se resuelva en el servidor y sea realmente secreto.
- Monto máximo del regalo y fecha del intercambio.
- Lista de deseos por participante.
- Reglas de exclusión (parejas, familiares).

## 🛠️ Tecnologías

HTML, CSS y JavaScript puro. Sin dependencias ni librerías externas.

## 📄 Licencia

Sugerida: [MIT](https://opensource.org/license/mit). Si la elegís, agregá un archivo `LICENSE` al repositorio.
