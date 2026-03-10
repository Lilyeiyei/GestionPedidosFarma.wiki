### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan José Pérez Franco|Diego Alejandro Fernandez Rodriguez||02/17/2026|

| Nro. | Descripción |
|-|-|
|1.| El sistema debe permitir al cliente registrarse en el aplicativo ingresando los siguientes datos obligatorios: nombre completo, número de identificación, ciudad y dirección de residencia. El sistema debe almacenar esta información en la base de datos para permitir el uso posterior del aplicativo.|
|2.| El sistema debe permitir al cliente iniciar sesión en el aplicativo ingresando número de identificación y contraseña previamente registrados en el sistema.|
|3.| El sistema debe validar que el número de identificación y la contraseña ingresados por el cliente coincidan con los datos almacenados en la base de datos antes de permitir el acceso al sistema.|
|4.| El sistema debe permitir registrar un depósito inicial de dinero por parte del cliente como garantía para habilitar su cupo de crédito dentro del sistema.|
|5.| El sistema debe calcular automáticamente el cupo de crédito total del cliente con base en el valor del depósito registrado, permitiendo asignar un cupo mayor al valor depositado como incentivo de compra.|
|6.| El sistema debe almacenar y mantener actualizado el cupo de crédito total y el cupo de crédito disponible del cliente.|
|7.| El sistema debe permitir al cliente crear un pedido seleccionando uno o varios productos farmacéuticos disponibles e indicando para cada producto la cantidad solicitada. El sistema debe asociar automáticamente el pedido al cliente utilizando su ID de cliente.|
|8.| Cuando el cliente cree un pedido, el sistema debe registrar automáticamente la fecha del pedido y asignar el estado inicial "Pendiente" al pedido creado.|
|9.| El sistema debe permitir al cliente modificar los productos seleccionados o las cantidades solicitadas de un pedido únicamente cuando el estado del pedido sea "Pendiente".|
|10.| El sistema debe permitir al cliente eliminar un pedido únicamente cuando el estado del pedido sea "Pendiente", antes de que el pago sea procesado.|
|11.| El sistema debe calcular automáticamente el valor total del pedido multiplicando el precio unitario de cada producto por la cantidad solicitada y sumando el valor total de todos los productos incluidos en el pedido.|
|12.| El sistema debe permitir al cliente realizar el pago de un pedido utilizando el cupo de crédito disponible asociado a su cuenta dentro del aplicativo.|
|13.| Antes de aprobar el pago de un pedido, el sistema debe verificar que el cupo de crédito disponible del cliente sea mayor o igual al valor total del pedido.|
|14.| Si el cupo de crédito disponible del cliente es suficiente para cubrir el valor total del pedido, el sistema debe aprobar el pago y cambiar automáticamente el estado del pedido a "Procesado".|
|15.| Si el cupo de crédito disponible del cliente es insuficiente para cubrir el valor total del pedido, el sistema debe rechazar el pago del pedido y mantener el estado del pedido como "Pendiente".|
|16.| Cuando el pago de un pedido sea aprobado, el sistema debe generar automáticamente un número de factura único asociado al pedido procesado.|
|17.| Cuando el pago del pedido sea aprobado, el sistema debe descontar automáticamente del cupo de crédito disponible del cliente el valor total correspondiente al pedido procesado.|
|18.| Una vez un pedido se encuentre en estado "Procesado", el sistema no debe permitir la modificación ni eliminación del pedido por parte del cliente.|
|19.| El sistema debe permitir consultar un listado general de pedidos mostrando la siguiente información: Fecha del pedido, Estado del pedido, ID del cliente, Nombre del cliente, Número de factura, ID del producto, Nombre del producto, Cantidad solicitada, Valor pagado, Ciudad y Dirección registrada del cliente.|
|20.| El sistema debe permitir generar un archivo en formato Excel (.xlsx) con el listado de pedidos incluyendo los siguientes campos: Fecha del pedido, Número de pedido, Estado del pedido, Número de factura, ID del cliente, Nombre del cliente, ID del producto, Nombre del producto, Cantidad y Valor pagado.|
|21.| El sistema debe mostrar una notificación al cliente indicando que el pago del pedido fue rechazado cuando el cupo de crédito disponible sea insuficiente para cubrir el valor total del pedido.|