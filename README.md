# Mi horario · Cap Negret

App para los trabajadores de Cap Negret Lavanderías. Cada persona entra con su código personal y solo ve su horario semanal.

## Cómo funciona

- Los horarios se guardan en el servidor (Supabase) **cifrados** con el código de cada persona (AES-GCM con clave derivada por PBKDF2). Sin el código no se puede leer ni saber de quién es cada horario.
- La app pide el código una vez y lo recuerda en ese móvil. "No soy yo · Salir" lo borra.
- Se ven 8 semanas desde la fecha en que se generó el archivo.
- **Vacaciones:** días del año, disfrutados, programados y sin asignar, con sus periodos.
- **Justificante:** al pedir algo (o después, desde Mis solicitudes) se puede añadir una foto o un PDF. Las fotos se reducen solas.
- **Avisos:** al abrir la app avisa si su horario ha cambiado (marca los días) y si le han aprobado o rechazado una solicitud, con la respuesta.
- **Solicitar:** día libre, cambio de horario (con motivo obligatorio) o vacaciones. Se envían al panel del administrador y el trabajador ve si están pendientes, aprobadas o rechazadas, con la respuesta.

## Actualizar los horarios

Desde el panel: **Publicar horarios**. Mi horario los lee del servidor al abrirse.

Los códigos están en el panel: Plantilla, debajo de cada nombre. Dale a cada persona solo el suyo.

## Publicar con GitHub Pages

Settings → Pages → Branch `main`, carpeta `/ (root)` → Save.
