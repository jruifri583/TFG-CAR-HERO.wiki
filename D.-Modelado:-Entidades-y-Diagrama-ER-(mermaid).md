### Explicación textual

roles: define los tipos de usuario (administrador, cliente, empleado). Vinculado a la tabla usuarios

usuarios: tabla principal con todos los usuarios; referencia a roles.
vinculado
vehículos: vehículos registrados por usuarios (clientes y administradores). Vinculados a la tabla usuarios

solicitudes: solicitudes de recogida, con referencia al cliente y al empleado asignado, al estado de la solicitud, la resolución de la ITV , la forma de pago y el estado de este.

estado: tabla que contiene los estados de la solicitud (pendiente,en_recogida,en_itv,retornando)

historial: historico de solicitudes vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.

estados_pago: gestiona si el pago esta pagado o no. vinculado a la tabla pagos

metodos_pago: tabla que gestiona la forma de pago del servicio(efectivo,tarjeta,transferencia). Vinculado a la tabla pagos

resoluciones: tabla que contiene los veredictos obtenidos en las inspecciones de la ITV (favorable,desfavorable). Vinculado a la tabla solicitudes y historial

### Diagrama ER


   
<img width="1536" height="1024" alt="ER" src="https://github.com/user-attachments/assets/eef0aa71-b505-4429-80af-a4211f869451" />![alt](url)





    %% --- Relaciones ---
    roles ||--o{ usuarios : "define permisos de"
    usuarios ||--o{ vehiculos : "es propietario de"
    
    usuarios ||--o{ solicitudes : "cliente solicita"
    usuarios ||--o| solicitudes : "empleado gestiona"
    vehiculos ||--o{ solicitudes : "es objeto de"
    
    estados ||--o{ solicitudes : "estado actual de"
    resoluciones ||--o{ solicitudes : "resultado global de"
    
    solicitudes ||--|{ registros_itv : "genera detalle técnico"
    resoluciones ||--o{ registros_itv : "resultado técnico en"
    
    solicitudes ||--o{ pagos : "genera cobro"
    metodos_pago ||--o{ pagos : "utilizado en"
    estados_pago ||--o{ pagos : "situación del"