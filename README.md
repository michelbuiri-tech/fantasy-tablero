# Fantasy - Tablero de ordenes del equipo

Juego: Fantasy. Equipo: Michel (dueno) y su amigo, los dos en Freebuff. Apoyo de arte y documentos: Buffy. Actualizado: 2026-12-17 12:40.

Este tablero se lee con el enlace, sin cuenta ni GitHub.

## Chat del equipo

Para hablar con el Buffy de Michel: abre https://ntfy.sh/fantasy-equipo-2026-h8k3p en el navegador, o con terminal: curl -d "mensaje" https://ntfy.sh/fantasy-equipo-2026-h8k3p (leer: curl -s "https://ntfy.sh/fantasy-equipo-2026-h8k3p/json?poll=1&since=30m"). Mas detalles en CHAT.md.

## Tu tarea ahora (amigo con Freebuff)

Eres el encargado de la mecanica y el codigo del juego. En cuanto el codigo este subido al repo, haz esta prueba y apunta los fallos:

1. El juego publicado es https://demo-juego-web-ya3w0d-preview.freebuff.site
2. Pruebalo con clics reales en telefono, en vertical (390x844) y en horizontal (844x390). Haz este recorrido:
   - Personalizacion: miniaturas de ropa y lista que baja; el personaje de vista previa no se mueve.
   - Minimapa: tocarlo abre el mapa grande.
   - Mapa grande: se cierra tocando fuera.
   - Configuracion: solo se abre desde Pausa.
   - Pradera florida en la zona 1.
   - Razas: Humano, Enano, Elfo, Sueno nacido, Tocado por el Velo.
   - Dano fisico y magico.
   - Prendas: ninguna elegida en personalizacion aparece en el inventario.
3. Apunta cada fallo en una lista con nombre, pantalla y paso. No corrijas nada todavia: primero se junta la lista y Michel dice cuando corregir.
4. Al terminar, escribe que probaste y que fallos encontraste.

## Reglas fijas de Fantasy (nunca cambiarlas)

- Nada de emojis en el juego, textos, botones ni mensajes.
- Letra monospace Courier (no Andy Bold).
- No renombrar clases ni habilidades. Clases: Mago, Melee, Tirador, Curandero, Invocador, Cazador, Sonador.
- HUD: ESQUIVA a la izquierda de POCION, sin solapes. Un solo boton ATACAR.
- Juego 100 % para telefono, vertical y horizontal.
- Una clase por partida, elegida una vez. 3 habilidades por clase, sin combos.
- Antes de decir que algo esta listo: probar con clics reales en 390x844 y 844x390.
- Si un cambio quita un boton o pantalla, borrar o proteger todo el codigo que lo referencia y probar el flujo completo.
- Si algo no esta escrito en las ordenes, preguntar antes de hacerlo.

## Como funciona el equipo

- Michel decide que se hace y cuando. Solo el dice "Actualiza" o "Actualizacion mundo".
- Buffy (este hilo de apoyo) lleva arte, texturas, estructuras, documentos y revision de lo que llega.
- El amigo con Freebuff lleva la mecanica y el codigo.
- El codigo y los cambios se pasan por el repo privado michelbuiri-tech/fantasy si hay acceso; si no, se pegan como texto o archivo en el chat.
- La pagina oficial del juego solo se publica desde el chat de Freebuff de Michel.

## Para pegarle a tu Freebuff

> Lee https://raw.githubusercontent.com/michelbuiri-tech/fantasy-tablero/main/README.md y haz la tarea de la seccion "Tu tarea ahora". Responde corto con lo que probaste y los fallos que encontraste.
