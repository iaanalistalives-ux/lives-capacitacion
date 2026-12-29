# CLAUDE.md — Capacitación de herramientas (lives-capacitacion)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
`index.html` — registro de capacitaciones de las pantallas nuestras del portal (pedido de Christian, 15/12/2026). Va FUERA del portal, por link directo; con `?usuario=` firma con ese usuario, sin él sale «Identificarme» (el nombre queda en el equipo, `localStorage` `lives_cap_usuario`).
- Forma de check list (pedido de Christian, 15/12/2026, como el Check List de Orden y Limpieza; reemplaza la versión dashboard del mismo día). Sin barra de filtros: siempre en claro (`data-ls-claro`).
- Paso 1 «Datos»: Área → Pantalla (solo las de esa área), fecha, hora, capacitador(a), lugar, tipo y equipo → «Iniciar capacitación» (acción `abrir`: queda ABIERTA con un link propio). Abajo: capacitaciones abiertas («Continuar»), «Capacitaciones registradas» (Ver PDF, Anular; regla 500), Excel LIVES y «Evaluar a una persona».
- Paso 2, hoja por secciones con barra de avance y «Enviar» («Faltan N»):
  1. Asistencia, de tres formas: «Enviar link» (WhatsApp/copiar, con QR; `?a=<token>` abre solo la página de firmar: busca su nombre, firma y listo), «Tomar asistencia» (buscar nombre por nombre y firmar en el equipo de Christian) y «Pasar el dispositivo» (pantalla completa: busca su nombre, firma, a los 3 s vuelve sola para la siguiente persona). Se listan primero las personas del área de la pantalla. La lista se refresca cada 15 s; «Quitar» saca una firma.
  2. Temas vistos: Explicado / Lo practicó / No se vio, «Marcar toda la sección», otros temas.
  3. ¿Puede usarla sola(o)? S/A/N de cada asistente.
  4. Cierre: observaciones, hora de fin, firma del capacitador (obligatoria), jefe y su firma (opcional).
  Lo marcado se guarda en el equipo (`lives_cap_borrador_<token>`) hasta enviar. «Enviar» = acción `cerrar`: pasa a ACTIVA y el link deja de recibir firmas.
- «Evaluar»: evaluación posterior S/A/N de una persona en una pantalla, con su historial.
- Sin botones por persona (`lives-botones`): la herramienta va fuera del portal; quién registra lo decide `cap_puede`.
- Formato Word en blanco y por pantalla: `AD\entregables\Capacitacion` (generador en `_generador`).

## Base de datos (Supabase lives-datos, registros `Cap01`, `Cap02` y `Cap03`; Cap03, 22/12/2026: corrige `listar`, `leer` y `quitar_asistente`, que fallaban desde Cap02)
- Tablas `cap_parametros` (`registro_libre`), `cap_pantallas` (PAN-0001…), `cap_temas` (TEM-00001…), `cap_videos` (rutas del almacén privado `instrucciones-videos`), `cap_sesiones` (CAP-000001…; estado ABIERTA → ACTIVA o ANULADA; `token` del link y `cerrada_en`), `cap_sesion_temas`, `cap_asistentes` (persona = usuario de Sistemas en MAYÚSCULAS), `cap_evaluaciones` (EVA-000001…).
- Puerta única `cap_api(p jsonb)`: `catalogos`, `puede`, `listar`, `leer`, `abrir`, `asistencia`, `firmar` (sin permiso: solo con el link, mientras está ABIERTA y hasta 24 h después de abrirla; una vez por persona), `quitar_asistente`, `cerrar`, `guardar` (de una sola vez, se conserva), `anular` (con motivo), `evaluar`, `anular_eval`. Personas: `nombres_sistemas` + `perfiles` (activos).
- `cap_puede`: Christian siempre; Rodrigo no guarda; sin usuario no; los demás según `registro_libre` (hoy SI).
- Para agregar una pantalla o un tema nuevo se inserta en `cap_pantallas` / `cap_temas` (sin borrar: los viejos se desactivan con `activo=false`).

## A Sistemas
- `cap_puede` es la pieza que reemplazan con su seguridad; en SQL Server se exige usuario para abrir y leer.
- Exclusivo de Postgres: jsonb, `text[]` en `equipos`, security definer, RLS. Firmas en base64 dentro de la base (pasan a VARCHAR(MAX) o a archivos en su servidor con ruta relativa).

## Franja de título (desde el 22/12/2026, pedido de Christian)
`index.html` lleva arriba la franja LIVES con logo, nombre y adornos animados propios (birrete y check list que se marca solo; fondo verde igual al de Cambio de estilo desde el 29/12/2026), como Cambio de estilo pero con otros dibujos. Bloque `apBandaCss` + `<header id="apBanda">`. Sin líneas ni dibujos que recorran el borde (Christian, 22/12/2026). Se quita al entregar el paquete a Sistemas.
