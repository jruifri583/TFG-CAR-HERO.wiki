### Explicación textual

roles: define los tipos de usuario (admin, cliente, empleado, usuario).

usuarios: tabla principal con todos los usuarios; referencia a roles.

vehiculos: vehículos registrados por usuarios (clientes y administradores).

peticiones: solicitudes de recogida, con referencia al cliente y al empleado asignado.

registros_itv: registro de ITV vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.

### Diagrama ER


   <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/ce9f256c-4d17-409a-9881-9affbf2aebd9" />