# 🎄 Rewind Navideño

Presentación tipo "Wrapped" para la posada: la banda vota en un **Google Forms** ("¿Quién es el más wey?", "¿el más chambeador?", "¿el más antojeador?"…) y esta página arma sola las categorías, cuenta los votos en vivo y, al **cerrar votaciones**, revela a los ganadores con podio, redoble, corona, confeti y foto.

**▶ Demo en vivo:** https://yizusdp.github.io/rewind-navideno/ (botón **🧪 Datos de prueba**)

## Cómo usarlo

1. **Arma el Forms.** Haz una pregunta por categoría, de tipo *Desplegable*, *Opción múltiple* o *Casillas*, con los nombres de los participantes como opciones.
   - Si una pregunta **no** debe contar como categoría (por ejemplo "¿Quién eres?" o un comentario libre), empieza su texto con `#`.
   - La marca temporal y el correo se ignoran solos.
2. **Conéctalo.** En el Forms ve a *Respuestas → Vincular con Hojas de cálculo*. En la hoja entra a *Archivo → Compartir → Publicar en la web*, elige la hoja de respuestas y el formato **CSV**, y copia el link.
3. Abre la página, pega el link y dale a **🔗 Conectar**. El contador de votos se actualiza cada 8 s, sin mostrar quién va ganando.
4. **Fotos.** Toca a cada persona para ponerle su foto, o carga varias a la vez nombradas igual que en el Forms (`Isra.jpg`). Se guardan en el navegador.
5. Dale a **🔒 Cerrar votaciones**. Apaga también *"Aceptar respuestas"* en el Forms.

## Controles

| Tecla | Acción |
|---|---|
| Clic / Espacio / → | Siguiente |
| ← | Anterior |
| M | Silenciar / activar el sonido |
| F | Pantalla completa |
| Esc | Volver al panel (para continuar, reiniciar o reabrir las votaciones) |

## Detalles

- Es un solo archivo HTML, sin servidor, sin claves y sin dependencias que instalar.
- Los sonidos (redoble y fanfarria) se generan con Web Audio, sin archivos de audio.
- Detecta empates, votos de casillas múltiples, nombres con acentos o espacios de más, y categorías con un solo nominado.
- A cada categoría le pone un emoji automático según la pregunta (🤪 💼 🍔 ⏰ 🕺 🗣️ 🍻 …).
- Las fotos y el link se guardan solo en tu navegador (`localStorage`). **No se suben a ningún lado.**
