### 1. Usuario: Guardia de Seguridad

- **Historia de Usuario 1**: 
  - **Como** guardia de seguridad,
  - **Quiero** registrar novedades durante mi turno,
  - **Para** llevar un registro preciso de los eventos ocurridos.
  
  **Criterios de Aceptación**:
  - El guardia puede registrar una novedad con la fecha y hora actuales.
  - El registro debe incluir un campo para la descripción de la novedad.
  - Las novedades se almacenan en la base de datos y son accesibles para revisión posterior.

- **Historia de Usuario 2**: 
  - **Como** guardia de seguridad,
  - **Quiero** poder adjuntar fotos y videos a mis registros,
  - **Para** documentar incidentes de manera más efectiva.
  
  **Criterios de Aceptación**:
  - El guardia puede seleccionar y subir archivos de imagen o video al registro de novedad.
  - Los archivos adjuntos se almacenan de forma segura y son accesibles desde el registro correspondiente.
  - Se debe mostrar una vista previa de los archivos adjuntos antes de confirmar el registro.

- **Historia de Usuario 3**: 
  - **Como** guardia de seguridad,
  - **Quiero** recibir notificaciones de eventos importantes,
  - **Para** poder actuar rápidamente ante situaciones críticas.
  
  **Criterios de Aceptación**:
  - El sistema envía notificaciones en tiempo real a los dispositivos móviles del guardia.
  - Las notificaciones incluyen detalles sobre el evento que requiere atención.
  - El guardia puede marcar las notificaciones como leídas o ignoradas.

### 2. Usuario: Supervisor de Seguridad

- **Historia de Usuario 4**: 
  - **Como** supervisor de seguridad,
  - **Quiero** revisar los registros de guardia en tiempo real,
  - **Para** asegurarme de que se están siguiendo los procedimientos correctamente.
  
  **Criterios de Aceptación**:
  - El supervisor puede acceder a un panel que muestra todos los registros de guardia en tiempo real.
  - Los registros se pueden filtrar por fecha, guardia y tipo de novedad.
  - El supervisor puede ver detalles completos de cada registro, incluyendo archivos adjuntos.

- **Historia de Usuario 5**: 
  - **Como** supervisor de seguridad,
  - **Quiero** generar reportes de actividad de seguridad,
  - **Para** analizar el rendimiento y la efectividad del equipo de seguridad.
  
  **Criterios de Aceptación**:
  - El supervisor puede seleccionar un rango de fechas y generar un reporte en formato PDF o Excel.
  - Los reportes incluyen estadísticas sobre incidentes, rondas realizadas y ausencias.
  - Los reportes se pueden descargar y enviar por correo electrónico.

- **Historia de Usuario 6**: 
  - **Como** supervisor de seguridad,
  - **Quiero** recibir alertas sobre incidentes registrados,
  - **Para** poder tomar decisiones informadas y rápidas.
  
  **Criterios de Aceptación**:
  - El sistema envía alertas por correo electrónico o SMS sobre incidentes críticos.
  - Las alertas incluyen información relevante, como la ubicación y la naturaleza del incidente.
  - El supervisor puede acceder a los registros relacionados directamente desde la alerta.

### 3. Usuario: Administrador del Sistema

- **Historia de Usuario 7**: 
  - **Como** administrador del sistema,
  - **Quiero** gestionar los usuarios y sus permisos,
  - **Para** asegurar que solo los usuarios autorizados tengan acceso a ciertas funcionalidades.
  
  **Criterios de Aceptación**:
  - El administrador puede crear, editar y eliminar usuarios desde un panel de control.
  - Se pueden asignar roles y permisos específicos a cada usuario.
  - El sistema registra todas las acciones realizadas por el administrador.

- **Historia de Usuario 8**: 
  - **Como** administrador del sistema,
  - **Quiero** realizar copias de seguridad automáticas de los registros,
  - **Para** garantizar que la información no se pierda.
  
  **Criterios de Aceptación**:
  - El sistema realiza copias de seguridad de los registros de forma automática en intervalos definidos.
  - Las copias de seguridad se almacenan en un lugar seguro y son accesibles para restauración.
  - El administrador recibe notificaciones sobre el estado de las copias de seguridad.

- **Historia de Usuario 9**: 
  - **Como** administrador del sistema,
  - **Quiero** personalizar las categorías de novedades,
  - **Para** adaptarme a las necesidades específicas de la empresa.
  
  **Criterios de Aceptación**:
  - El administrador puede agregar, editar y eliminar categorías de novedades.
  - Los cambios en las categorías se reflejan inmediatamente en el sistema.
  - Los usuarios pueden seleccionar de las categorías personalizadas al registrar novedades.

### 4. Usuario: Cliente (Empresa de Seguridad)

- **Historia de Usuario 10**: 
  - **Como** cliente de la empresa de seguridad,
  - **Quiero** acceder a los informes de actividad de seguridad,
  - **Para** evaluar el desempeño del servicio de seguridad proporcionado.
  
  **Criterios de Aceptación**:
  - El cliente puede iniciar sesión en un portal para acceder a los informes.
  - Los informes son claros y detallan la actividad de seguridad en un rango de fechas seleccionado.
  - El cliente puede descargar los informes en formatos PDF o Excel.

- **Historia de Usuario 11**: 
  - **Como** cliente de la empresa de seguridad,
  - **Quiero** recibir notificaciones sobre incidentes relevantes,
  - **Para** estar informado sobre la seguridad de mis instalaciones.
  
  **Criterios de Aceptación**:
  - El cliente recibe notificaciones por correo electrónico sobre incidentes críticos.
  - Las notificaciones incluyen detalles sobre el incidente y las acciones tomadas.
  - El cliente puede acceder a un resumen de incidentes pasados a través del portal.