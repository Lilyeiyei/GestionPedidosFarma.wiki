## Descripción del sistema

El presente proyecto consiste en el desarrollo de un aplicativo de escritorio orientado a la gestión de pedidos y compra de productos farmacéuticos entre clientes tipo droguería y un laboratorio proveedor. El sistema busca facilitar el proceso de solicitud, aprobación y control de pedidos, permitiendo administrar de forma organizada la relación comercial entre el cliente y el laboratorio.

El aplicativo permitirá registrar y gestionar clientes dentro del sistema, incluyendo la posibilidad de añadir, modificar o eliminar la información de cada cliente. A cada cliente se le podrá asignar un cupo de crédito que le permitirá realizar pedidos de productos farmacéuticos dentro del límite establecido por el laboratorio.

El sistema también permitirá la creación y gestión de pedidos de productos, donde el cliente podrá seleccionar los productos disponibles y especificar la cantidad requerida. Cada pedido será registrado dentro del sistema y tendrá asociado un estado que permitirá conocer su situación dentro del proceso de compra.

Los pedidos podrán manejar diferentes estados dentro del sistema, tales como **Pendiente**, **Procesado**, **Rechazado** o **Eliminado**. Un pedido se registrará inicialmente en estado *Pendiente*, posteriormente podrá ser *Procesado* si el cliente cuenta con el cupo de crédito suficiente para cubrir el valor total del pedido. En caso contrario, el pedido podrá ser marcado como *Rechazado*. Adicionalmente, el cliente podrá eliminar un pedido antes de que este sea procesado.

El aplicativo también permitirá la generación de reportes de pedidos, los cuales incluirán información relevante como la fecha del pedido, el número de pedido, el estado del pedido, el cliente asociado, los productos solicitados y el valor total de la compra. Estos reportes permitirán realizar seguimiento a las transacciones realizadas dentro del sistema y facilitar el análisis de la información comercial.

De esta manera, el sistema busca mejorar la organización, control y trazabilidad de los pedidos realizados entre las droguerías y el laboratorio, optimizando el proceso de compra y reduciendo la gestión manual de la información.