### 1. Usuario: Guardia de Seguridad

- **Historia de Usuario 1**: 
  - **Como** guardia de seguridad,
  - **Quiero** registrar novedades durante mi turno,
  - **Para** llevar un registro preciso de los eventos ocurridos.
  
  **Criterios de Aceptación**:
  - El guardia puede registrar una novedad con la fecha y hora actuales.
  - El registro debe incluir un campo para la descripción de la novedad.
  - Las novedades deben ser accesibles para revisión posterior.

- **Historia de Usuario 2**: 
  - **Como** guardia de seguridad,
  - **Quiero** poder adjuntar fotos a mis registros,
  - **Para** documentar incidentes de manera más efectiva.
  
  **Criterios de Aceptación**:
  - El guardia puede seleccionar y subir archivos de imagen al registro de novedad.
  - Los archivos adjuntos se almacenan de forma segura y son accesibles desde el registro correspondiente.
  - Se debe mostrar una vista previa de los archivos adjuntos antes de confirmar el registro.

### 2. Usuario: Supervisor de Seguridad

- **Historia de Usuario 3**: 
  - **Como** supervisor de seguridad,
  - **Quiero** revisar los registros de guardia en tiempo real,
  - **Para** asegurarme de que se están siguiendo los procedimientos correctamente.
  
  **Criterios de Aceptación**:
  - El supervisor puede acceder a un panel que muestra todos los registros de guardia en tiempo real.
  - Los registros se pueden filtrar por fecha, guardia y tipo de novedad.
  - El supervisor puede ver detalles completos de cada registro, incluyendo archivos adjuntos.

- **Historia de Usuario 4**: 
  - **Como** supervisor de seguridad,
  - **Quiero** generar reportes de actividad de seguridad,
  - **Para** analizar el rendimiento y la efectividad del equipo de seguridad.
  
  **Criterios de Aceptación**:
  - El supervisor puede seleccionar un rango de fechas y generar un reporte en formato PDF o Excel.
  - Los reportes incluyen estadísticas sobre incidentes, rondas realizadas y ausencias.
  - Los reportes se pueden descargar y enviar por correo electrónico.

### 3. Usuario: Administrador del Sistema

- **Historia de Usuario 5**: 
  - **Como** administrador del sistema,
  - **Quiero** gestionar los usuarios y sus permisos,
  - **Para** asegurar que solo los usuarios autorizados tengan acceso a ciertas funcionalidades.
  
  **Criterios de Aceptación**:
  - El administrador puede crear, editar y eliminar usuarios desde un panel de control.
  - Se pueden asignar roles y permisos específicos a cada usuario.
  - El sistema registra todas las acciones realizadas por el administrador.

- **Historia de Usuario 6**: 
  - **Como** administrador del sistema,
  - **Quiero** realizar copias de seguridad automáticas de los registros,
  - **Para** garantizar que la información no se pierda.
  
  **Criterios de Aceptación**:
  - El sistema realiza copias de seguridad de los registros de forma automática en intervalos definidos.
  - Las copias de seguridad se almacenan en un lugar seguro y son accesibles para restauración.
  - El administrador recibe notificaciones sobre el estado de las copias de seguridad.

### 4. Usuario: Cliente (Empresa de Seguridad)

- **Historia de Usuario 7**: 
  - **Como** cliente de la empresa de seguridad,
  - **Quiero** acceder a los informes de actividad de seguridad,
  - **Para** evaluar el desempeño del servicio de seguridad proporcionado.
  
  **Criterios de Aceptación**:
  - El cliente puede iniciar sesión en un portal para acceder a los informes.
  - Los informes son claros y detallan la actividad de seguridad en un rango de fechas seleccionado.
  - El cliente puede descargar los informes en formatos PDF o Excel.

### 5. Las historias de usuario relevantes para la arquitectura son: Nro.1, Nro.2, Nro.3, Nro.4 y Nro.5