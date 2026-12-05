# Mi horario · Cap Negret

App para los trabajadores de Cap Negret Lavanderías. Cada persona entra con su código personal y solo ve su horario semanal.

## Cómo funciona

- `horarios.json` guarda el horario de cada persona **cifrado** con su código (AES-GCM con clave derivada por PBKDF2). Sin el código no se puede leer ni saber de quién es cada horario.
- La app pide el código una vez y lo recuerda en ese móvil. "No soy yo · Salir" lo borra.
- Se ven 8 semanas desde la fecha en que se generó el archivo.
- **Vacaciones:** días del año, disfrutados, programados y sin asignar, con sus periodos.
- **Justificante:** al pedir algo (o después, desde Mis solicitudes) se puede añadir una foto o un PDF. Las fotos se reducen solas.
- **Avisos:** al abrir la app avisa si su horario ha cambiado (marca los días) y si le han aprobado o rechazado una solicitud, con la respuesta.
- **Solicitar:** día libre, cambio de horario (con motivo obligatorio) o vacaciones. Se envían al panel del administrador y el trabajador ve si están pendientes, aprobadas o rechazadas, con la respuesta.

## Actualizar los horarios

Desde el panel: **Publicar horarios**. Mi horario los lee del servidor (Supabase) al abrirse. `horarios.json` solo se usa como respaldo si el servidor no responde.

### Respaldo manual (opcional)

1. En la app de administración (Horarios Cap Negret) → Plantilla → **Generar horarios.json**.
2. En este repositorio: **Add file → Upload files**, sube el `horarios.json` nuevo (sustituye al anterior) y pulsa **Commit changes**.
3. En 1-2 minutos los trabajadores ven el horario nuevo.

Los códigos están en la app de administración: Plantilla → **Copiar lista de códigos**. Dale a cada persona solo el suyo.

## Publicar con GitHub Pages

Settings → Pages → Branch `main`, carpeta `/ (root)` → Save.
