# Lienzo

Lienzo infinito para escribir y dibujar a mano (al estilo Freeform), pensado para iPad Mini de 1.ª generación (Safari de iOS 9).
Un solo archivo HTML, sin librerías, en ES5.

**Usarlo:** https://jumar-projects.github.io/mapas-mentales/

- Un dedo o lápiz capacitivo: dibuja. Dos dedos: mover y zoom.
- Lápiz, resaltador, borrador de trazos, 6 colores, 3 grosores, deshacer/rehacer.
- Varios lienzos, exportar/importar como texto.

En el iPad: abrir el link en Safari → Compartir → "Agregar a pantalla de inicio", y usarlo siempre desde ese ícono.
Funciona sin internet (Application Cache) y guarda todo en el propio dispositivo (localStorage).

Al modificar `index.html`, cambiar el comentario de versión en `offline.appcache` para que los dispositivos bajen la versión nueva.
