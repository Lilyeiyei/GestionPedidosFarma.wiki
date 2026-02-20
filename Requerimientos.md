### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan José Pérez Franco|Lilyeiyei||02/17/2026|

| Nro. | Descripción |
|-|-|
|1.  | El sistema debe permitir al cliente registrarse en el aplicativo con nombre, identificación, ciudad y dirección.| 
|2.  | El sistema debe permitir al cliente iniciar sesión mediante credenciales previamente registradas. |
|3.  | El sistema debe permitir al cliente crear un pedido de productos farmacéuticos seleccionando producto, cantidad y dirección de entrega. |
|4.  | Cuando el cliente crea un pedido, el sistema debe asignar automáticamente el estado "Pendiente". |
|5.  | El sistema debe permitir al cliente modificar un pedido únicamente cuando este se encuentre en estado "Pendiente". |
|6.  | El sistema debe permitir al cliente eliminar un pedido únicamente cuando este se encuentre en estado "Pendiente". |
|7.  | El sistema debe validar que el cliente tenga cupo de crédito disponible antes de aprobar el pago del pedido. |
|8.  | El sistema debe permitir al cliente realizar el pago del pedido utilizando su cupo de crédito registrado en el aplicativo. |
|9.  | Si el pago es aprobado, el sistema debe cambiar automáticamente el estado del pedido a "Procesado". |
|10.  | Una vez el pedido esté en estado "Procesado", el sistema no debe permitir modificaciones ni eliminación del mismo. |
|11.  | El sistema debe generar un número de factura único por cada pedido aprobado. |
|12.  | El sistema debe calcular automáticamente el total del pedido según la cantidad y precio de los productos seleccionados. |
|13.  | El sistema debe mostrar un listado general de pedidos con la siguiente información: Estado, ID Cliente, Nombre Cliente, Número de Factura, ID Producto, Nombre Producto, Cantidad, Total Pagado, Ciudad y Dirección. |
|14.  | El sistema debe permitir consultar el historial de pedidos realizados por un cliente. |
|15.  | El sistema debe descontar automáticamente del cupo de crédito del cliente el valor total del pedido cuando el pago sea aprobado. |
|16.  | El sistema debe notificar al cliente cuando el pago sea rechazado por insuficiencia de cupo. |
