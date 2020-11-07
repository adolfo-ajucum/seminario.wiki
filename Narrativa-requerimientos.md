# Subasta de vehículos por Internet

Puntos a evaluar, [aquí](#puntos-a-evaluar).

La empresa Venta de Autos S.A, ha considerado expandir sus operaciones de ventas, la
cual tiene como objetivo realizar ventas de vehículos por internet a través de unas subastas
OnLine.

Considera subastar cualquier tipo de vehículo, modelo y año, los mismos pueden estar en
condiciones optimas, usados, nuevos o pueden estar chocados. Para esto le dará privilegio
a sus principales clientes, a quienes ya los tiene registrados en una hoja de Excel, para sus
clientes considera crearles un usuario y clave para que ellos puedan participar y realizar
compras de vehículos, con esto se espera tener un aumento de las ventas.


La subasta de vehículos, dentro de sus reglas considerara, que únicamente podrán
participar clientes previamente registrados, la subasta será una vez por semana, se
consideraran todos los vehículos que ya fueron reservados con el precio base, en la subasta
podrán participar todos los clientes que quieran y se tendrá un máximo de 2 minutos por
cada vehículo. Se espera subastar cerca de 10 vehículos semanalmente y un cliente puede
participar en un máximo de 10 oportunidades (diferente vehículo) por cada subasta, es decir
en un día lo mas que puede llegar a comprar son 10 vehículos. El horario de la subasta
será normalmente en el horario de 5:30pm a 7:20pm en el dia Lunes o Viernes.


La empresa de Venta de Autos S.A, no cuenta con un depósito de autos, lo que utiliza para
ofrecer los vehículos en subastas es atreves de servicios que exponen los proveedores
donde se define una guía técnica de comunicación de los servicios entre los proveedores y
la empresa, estos servicios pueden ser servicios web o restfull donde se intercambia
información y se establece la mensajería a intercambiar.

Por último se estima tener estadísticas de todas las ventas realizadas, teniendo un
consolidado de la cantidad vendida en vehículos, monto y por cliente.
Se necesita un reporte donde se presenten los vehículos subastados y los vehículos
comprados (proveedores).

Cada vehículo al tenerlo en la subasta tendrá un precio de venta mínimo o base, pero en el
transcurso de la semana (antes del día a subastar), se pudo haber recibido varias ofertas
ya de aumento, en este sentido el precio de inicio de la subasta puede variar. Solo pueden
aumentar el precio base los clientes.

Un ejemplo de la subasta seria: En el sitio o pantalla donde se presentan los vehículos a
subastar, existirán fotos de los vehículos, el mismo al darle clic presentara un detalle de
fotos del vehículo. Ej. Presentara fotos de frente del vehículo, una foto del interior del
vehículo y otra foto de la parte trasera, esto como mínimo 3 fotos y como máximo 6 fotos.
Y datos como lo es la marca, línea, centímetros cúbicos entre otros.


Una vez que un cliente gana un vehículo en subasta, se le debe de debitar el monto de su
tarjeta de crédito o debido, esto porque cada cliente tiene reportada un número de tarjeta
con la empresa, la cual tiene como regla un mínimo de debito de $1000 y un máximo de
$5000. Al momento de generar la nota de debito, se descuenta de bancos asociados.
El cliente a través de una consulta que ofrecerá el sitio, podrá ver su saldo de disponible
que tiene en algún banco de su tarjeta de debito (El sistema debe tener un ABC de bancos
y notas de débito y crédito).


La entrega o envió del vehículo al cliente no se considera dentro del proceso, únicamente
las ofertas a través de proveedores y las ventas donde se determina la utilidad de la
transacción por cada vehículo.

### Puntos a evaluar

**Puntos a consideraciones a evaluar**
1.  Análisis de sistemas (con UML).
2.  Diseño de la Base de Datos
>  Entrega de ER
>  DDL y DML
3. Arquitectura para utilizar (arquitectura orientada a servicios), debe considerar
utilizar servicios rest con Json.
4. Desarrollo en lenguaje que considere.
5. Publicar en internet para su revisión, debe versionar su código con GitHub o
Subversión indicando usuario y clave de acceso para su revisión.
6. Se debe compartir usuario y credenciales para acceder a la aplicación, repositorio
de código.