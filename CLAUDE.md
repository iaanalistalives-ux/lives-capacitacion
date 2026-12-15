# CLAUDE.md — Capacitación de herramientas (lives-capacitacion)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
`index.html` — registro de capacitaciones de las pantallas nuestras del portal (pedido de Christian, 15/12/2026). Va FUERA del portal, por link directo; con `?usuario=` firma con ese usuario, sin él sale «Identificarme» (el nombre queda en el equipo, `localStorage` `lives_cap_usuario`).
- Entrada = dashboard: KPIs (ya la usan solos = personas-pantalla con nivel S en su última revisión ÷ las que tienen nivel; capacitaciones sin anuladas; personas capacitadas; pantallas sin capacitar), tablas «Personas» (evolución S/A/N) y «Capacitaciones registradas» (Ver PDF, Anular; regla 500), y «Avance por pantalla» (las 38, por área, con ▶ Video si la pantalla tiene video). Filtros: área, pantalla, persona, desde, hasta. Excel LIVES (`LS_XLS`): Resumen (avance por pantalla y personas) y Detalle (una fila por asistente).
- «+ Registrar» abre una ventana: arriba fija la pantalla (se reduce a una línea con «Cambiar» y ▶ Video); pestañas Sesión (fecha, hora, capacitador, lugar, tipo, equipo), Temas (los de la pantalla, Explicado / Lo practicó, otros temas), Asistentes (se eligen de la lista de usuarios de Sistemas; cada uno S/A/N y firma con el dedo) y Cierre (observaciones, firma del capacitador obligatoria, jefe y su firma opcionales). Obligatorio: pantalla, fecha, capacitador, tipo, al menos un asistente con nivel y firma, y firma del capacitador.
- Firmas: lienzo propio (se pinta de blanco dentro del dibujo, así el modo oscuro no lo oscurece), se recorta y se guarda como PNG en base64 (máx. 500×170).
- PDF: igual al formato Word del 15/12/2026 (2 hojas A4 con logo, firmas incluidas); «Compartir PDF» (html2canvas + jsPDF de cdnjs) e «Imprimir». Mientras está abierto la pantalla pasa a claro y vuelve al cerrar.
- «Evaluar»: evaluación posterior S/A/N de una persona en una pantalla, con su historial.
- Sin botones por persona (`lives-botones`): la herramienta va fuera del portal; quién registra lo decide `cap_puede`.
- Formato Word en blanco y por pantalla: `AD\entregables\Capacitacion` (generador en `_generador`).

## Base de datos (Supabase lives-datos, registro `Cap01`)
- Tablas `cap_parametros` (`registro_libre`), `cap_pantallas` (PAN-0001…), `cap_temas` (TEM-00001…), `cap_videos` (rutas del almacén privado `instrucciones-videos`), `cap_sesiones` (CAP-000001…), `cap_sesion_temas`, `cap_asistentes` (persona = usuario de Sistemas en MAYÚSCULAS), `cap_evaluaciones` (EVA-000001…).
- Puerta única `cap_api(p jsonb)`: `catalogos`, `puede`, `listar`, `leer`, `guardar`, `anular` (con motivo), `evaluar`, `anular_eval`. Personas: `nombres_sistemas` + `perfiles` (activos).
- `cap_puede`: Christian siempre; Rodrigo no guarda; sin usuario no; los demás según `registro_libre` (hoy SI).
- Para agregar una pantalla o un tema nuevo se inserta en `cap_pantallas` / `cap_temas` (sin borrar: los viejos se desactivan con `activo=false`).

## A Sistemas
- `cap_puede` es la pieza que reemplazan con su seguridad; en SQL Server se exige usuario para abrir y leer.
- Exclusivo de Postgres: jsonb, `text[]` en `equipos`, security definer, RLS. Firmas en base64 dentro de la base (pasan a VARCHAR(MAX) o a archivos en su servidor con ruta relativa).
