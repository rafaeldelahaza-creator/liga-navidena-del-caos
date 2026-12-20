# La Liga Navideña del Caos · Rosco, risas y traiciones

Juego navideño completo para **6.º de Primaria**, pensado para una sesión de **60-75 minutos**, en equipos y proyectado en la pizarra digital. Incluye rosco relámpago, circuito de 6 pruebas de risa, rosco final con cartas de caos y muerte súbita de tres campanadas. **Ocho tradiciones navideñas de Andalucía** están integradas en las preguntas, las tarjetas y las pruebas.

## Enlace público del juego

- Juego: https://rafaeldelahaza-creator.github.io/liga-navidena-del-caos/
- Repositorio: https://github.com/rafaeldelahaza-creator/liga-navidena-del-caos
- Texto para el Material de Classroom: `classroom-material.txt`

## Inicio rápido

1. **Abre `index.html`** con Chrome o Edge (doble clic). No necesita Internet. Pulsa «Pantalla completa» o F11.
2. **Imprime el kit** (recomendado):
   - `cartas-caos.pdf` (4 págs.): 20 cartas de caos + 9 comodines.
   - `estaciones-fase2.pdf` (12 págs.): 6 cartas de estación + tarjetas para recortar.
   - `marcador-equipos.pdf` (6 págs.): marcador, roles, hojas de ruta y tarjetas A/B/C.
   - `rubrica-observacion.pdf` (3 págs.): rúbrica, registro y diplomas.
   - `hoja-respuestas-docente.pdf` (3 págs.): solucionario con pistas.
   - `cuadernillo-preguntas.pdf` (5 págs.): preguntas sin respuestas (respaldo si no usas la app).
3. **Prepara los equipos** en Inicio (4, 5 o 6) y pulsa «Aplicar equipos y empezar la Fase 1».
4. **Sigue la guía:** `GUIA_DOCENTE.md` contiene las 14 secciones con reglas, cronograma, todas las preguntas y respuestas, los 6 retos, las 20 cartas, la final, adaptaciones, texto para Google Classroom y rúbrica.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Aplicación proyectable autocontenida: rosco de 27 letras, banco de preguntas A/B/C, cronómetro flotante, marcador, Fase 2 con rotación y atajos, Fase 3 con todas las cartas y comodines, Fase 4 con tres campanadas y desempate, y vista Docente con respuestas. |
| `imprimibles.html` | Todos los imprimibles en una página, con pestañas y botón «Imprimir sección visible». |
| `cuadernillo-preguntas.pdf` | 27 preguntas A + 27 preguntas B + 6 preguntas de cambio + preguntas de la final y desempate. Sin respuestas. |
| `hoja-respuestas-docente.pdf` | Solucionario A/B con pistas, preguntas de cambio, final, desempate y puntuación exprés. |
| `cartas-caos.pdf` | 20 cartas (4 robo, 3 letra en huelga, 3 cambio de guion, 3 responde tú, 3 doble Navidad, 2 apagón, 2 escudo) + 9 comodines. |
| `estaciones-fase2.pdf` | 6 cartas de estación (una por página) y 6 sets de tarjetas recortables (villancicos A/B, dibujo, trabalenguas, personajes, juguetes). |
| `marcador-equipos.pdf` | Marcador en blanco, 6 tarjetas de roles, 6 hojas de ruta de la Fase 2 y 6 juegos de tarjetas A/B/C. |
| `rubrica-observacion.pdf` | Rúbrica de 6 criterios con 3 niveles, hoja de registro rápido, autoevaluación y 2 diplomas. |
| `GUIA_DOCENTE.md` | Guía completa del docente (14 secciones + anexo). |
| `vista-previa/` | Capturas de la app y de los PDFs. |
| `contenido.py`, `app.css`, `app.js`, `app_template.html`, `construir_app.py`, `construir_guia.py`, `construir_imprimibles.py`, `generar_pdf.py` | Código fuente para regenerar el kit. |

## Qué imprimir según el número de equipos

- **Roles:** una tarjeta por rol y equipo (6 roles × 6 equipos como máximo; en equipos de 4 se usan los 4 primeros).
- **Hojas de ruta:** una por equipo (hay 6).
- **Tarjetas A/B/C:** un juego por equipo (hay 6).
- **Comodines de pista:** uno por equipo (hay 6) + 2 «Premio de la risa».
- **Cartas de caos:** un mazo de 20. Reparte 3 a cada equipo y que se queden con 2; el resto queda para devoluciones.
- **Estaciones:** si hay 4-5 equipos, monta las estaciones 1-5 y usa la estación 6 (Anuncia tu juguete) como función final. Si hay 6 equipos, monta las 6 estaciones y rota 6 rondas.

## Notas de uso

- La app guarda la partida en el navegador: si refrescas, puedes continuar. Para empezar con otro grupo, pulsa «Reiniciar partida» en Docente o aplica equipos nuevos en Inicio.
- El cronómetro emite un pitido al terminar (si el sonido está activado en Docente). Puedes usar una campana real para los cambios de estación.
- Los botones «−10 / +10» del marcador son un ajuste manual para corregir errores; van a la columna «Ajuste».
- Si no usas la app, el cuadernillo de preguntas y el marcador en papel permiten jugar igual; solo necesitas un cronómetro.
- No entregues la hoja de respuestas ni el cuadernillo del docente al alumnado. Para Google Classroom, usa el texto de la sección 13 de la guía.

## Regenerar el kit

Requisitos: Python 3, `beautifulsoup4`, `pymupdf` y Microsoft Edge o Google Chrome.

```powershell
python construir_app.py
python construir_guia.py
python construir_imprimibles.py
python generar_pdf.py
```

`vista-previa/` se actualiza al ejecutar `generar_pdf.py`; las capturas de la app se hicieron con Chrome/Edge en modo headless.
