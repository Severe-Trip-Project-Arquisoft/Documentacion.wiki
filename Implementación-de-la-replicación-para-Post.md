![SevereTrip](https://github.com/Severe-Trip-Project-Arquisoft/Documentacion/blob/master/figs/LogoSevereTrip.png)
## Estudiantes:
- Daniel Alfonso Pinzon Chavarria 
- Alex Jose Alberto Barreto Cajicá 
- Katherine Viviana Sierra Briñez
- Alberto Nicolai Romero Martinez 
- Julian David Rodriguez Ruiz 
- Verbo Sebastian Camacho Silva
 
## Sharding

El sharding de MongoDB es un método para distribuir datos a través de varias máquinas. MongoDB lo utiliza para soportar despliegues con data sets muy grandes y alta carga de operaciones.

Para llevarlo a cabo, es necesario contar con una instancia de mongo que hará las veces de router (mongos), un conjunto de réplicas que se usarán para los servidores de configuración y una o más Shards (o fragmentos) que a su vez deberán ser conjuntos de réplicas.

![](https://docs.mongodb.com/manual/_images/sharded-cluster-production-architecture.bakedsvg.svg)

En nuestra arquitectura, contamos con un router (mongos), un conjunto de 3 réplicas para los servidores de configuración y una sola Shard (conjunto de 3 réplicas).

Entre las ventajas obtenidas por el proceso de Sharding o fragmentación, está una mejora en la disponibilidad, mayor capacidad de almacenamiento, más operaciones soportadas de lectura/escritura simultáneas y una mayor redundancia de los datos.