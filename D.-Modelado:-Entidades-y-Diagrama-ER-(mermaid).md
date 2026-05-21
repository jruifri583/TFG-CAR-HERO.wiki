### D.1 Descripción Técnica de las Entidades

La arquitectura de datos se ha diseñado siguiendo la **Tercera Forma Normal (3NF)** para garantizar la integridad y evitar redundancias. Cada entidad está implementada mediante un modelo Eloquent y su correspondiente migración, con las siguientes responsabilidades:

*   **Roles**: Define los niveles de acceso al sistema (Administrador, Empleado, Cliente) mediante un campo `slug` único. Es la base del sistema de autorización basado en Policies y Middlewares.
*   **Users** (Usuarios): Almacena la identidad y datos de contacto y mantiene una relación obligatoria con la tabla de roles.
*   **Direcciones**: Almacena las direcciones de los contactos. Incluye campos de geolocalización personalizada (`ciudad`, `codigo_postal`) y mantiene una relación obligatoria con la tabla de users.
*   **Vehículos**: Representa el garaje digital del cliente. Almacena datos técnicos (`matricula`, `vin`, `marca`, `modelo`, `año`) y la fecha de la última inspección para facilitar el seguimiento preventivo.
*   **Solicitudes**: Entidad central que coordina el servicio. Relaciona a clientes, empleados y vehículos, gestionando el ciclo de vida mediante una **máquina de estados** y capturando coordenadas geográficas detalladas.
*   **Estados**: Tabla catálogo que rige el flujo operativo (Pendiente, En Recogida, En ITV, etc.). Los cambios de estado disparan eventos automáticos en el backend (ej. registro de horas o actualización de vehículo).
*   **Resoluciones**: Contiene los veredictos oficiales de la inspección (Favorable, Desfavorable, Pendiente). Su valor es determinante para el cierre de la solicitud y la generación del historial técnico.
*   **Historiales** (Registros ITV): Bitácora de auditoría con relación **1:1** con la solicitud. Se genera de forma automatizada al finalizar el proceso para preservar la "foto fija" del resultado técnico y las observaciones.
*   **Pagos**: Gestión financiera con relación **1:1** con la solicitud. Almacena el `importe_cobro` final y los métodos aplicados, garantizando la trazabilidad económica del servicio.
*   **Métodos y Estados de Pago**: Catálogos que normalizan las opciones de cobro (Efectivo, Tarjeta, Transferencia) y su situación administrativa (Pendiente, Pagado).
*   **Mensajes de Contacto**: Gestiona las comunicaciones de la landing page. Permite al administrador leer, marcar como leído y almacenar la respuesta enviada al remitente.
*   **Personal Access Tokens**: Tabla técnica requerida por **Laravel Sanctum** para la gestión de sesiones seguras y persistencia del estado de autenticación.

#### Notas sobre Integridad y Automatismos
1.  **Integridad Referencial**: Se aplica política de **borrado en cascada (CASCADE)** en entidades dependientes (Vehículos, Solicitudes) para evitar registros huérfanos si se elimina un usuario del sistema.
2.  **Generación de Registros**: Los Historiales y Pagos se generan automáticamente mediante `SolicitudService` al cumplirse ciertas precondiciones del flujo, garantizando que nunca exista una solicitud finalizada sin su registro financiero y técnico asociado.

### D.2 Diagrama ER
![Diagrama ER](https://raw.githubusercontent.com/jruifri583/TFG-CAR-HERO/main/er_diagram_carhero.png)


<img width="1024" height="1024" alt="er_diagram_carhero" src="https://github.com/user-attachments/assets/0b6deff1-b991-45a9-9c6b-d330db0f1872" />



    