# AA1 - Odoo 19 en AWS con arquitectura de 3 capas en alta disponibilidad

Módulo: Diseño, implementación y gestión de infraestructuras cloud y DevOps (2º DAM)
Alumno: Sandro López Díaz
Entrega: 26 de enero de 2027
Repositorio: https://github.com/8sandro8/aa1-odoo-aws-3capas

En este repositorio no hay contraseñas, claves ni endpoints reales. Van como `<CAMBIAR>`.

## Fase 1. Análisis, diseño y documentación
### 1.1 Arquitectura de 3 capas
#### Monolito

Un monolito es una aplicación que está entera en un solo servidor: la aplicación (Odoo), la base de datos y los ficheros están juntos en la misma máquina (una EC2). Es lo que tiene ahora la empresa de Zaragoza. Es como una sola cafetería: el trabajador (Odoo), el almacén (PostgreSQL) y los ficheros están en el mismo local.

Es lo más rápido, barato y sencillo de montar, pero si falta el trabajador o se estropea el almacén, la cafetería deja de funcionar entera: es un punto único de fallo (SPOF). Si llegan más clientes, va más lento y hay más riesgo de que algo falle. Lo único que se puede hacer es agrandar el local (una EC2 más potente), lo que se llama escalar en vertical: tiene límite, obliga a parar el servicio y sigue siendo un único punto de fallo.

**Para la empresa de Zaragoza** esto es un problema, porque necesita seguir funcionando y facturando aunque algo falle. Por eso se migra a AWS con copias iguales de la aplicación repartidas en varias zonas de disponibilidad (centros de datos independientes): si una falla, las otras siguen dando servicio (redundancia).

#### Arquitectura de 2 capas

Aquí se separa la aplicación de la base de datos. Abrimos varias cafeterías (EC2 de un Auto Scaling Group) en dos zonas, con un cartel en la calle que reparte a los clientes (el ALB). Así repartimos la carga (escalado horizontal) y, si una falla, el ALB manda los clientes a otra (alta disponibilidad). Todas comparten el mismo almacén (RDS Multi-AZ, con una copia en espera en la otra zona) y los mismos ficheros (EFS). El problema: las cafeterías tienen IP pública y están en subred pública, así que se puede intentar llegar a ellas sin pasar por el ALB.

#### Arquitectura de 3 capas

Se separa en tres capas (presentación, aplicación y datos) y movemos las cafeterías a subredes privadas, así que desde Internet solo se llega al ALB. En la subred pública quedan el ALB, el bastion (el portero: una EC2 pequeña con el puerto 22 abierto solo a mi IP, único camino para administrar) y el NAT Gateway (puerta de un solo sentido: deja salir a las EC2 privadas a descargar cosas, pero no entrar). La base de datos sigue en subredes privadas. Es más segura, pero más cara (NAT y bastion) y más compleja de montar.

| Capa | Qué contiene | Quién puede llegar |
|---|---|---|
| Presentación (pública) | ALB, NAT Gateway y bastion, en las subredes públicas | Los usuarios, solo por el ALB (puerto 80). El bastion, solo desde mi IP. |
| Aplicación (privada) | Servidores EC2 con Docker y Odoo (Auto Scaling Group) y EFS | Solo el ALB por el puerto 80 y el bastion por SSH. |
| Datos (privada) | RDS PostgreSQL Multi-AZ | Solo los servidores Odoo, por el puerto 5432. |

#### Comparación

| | Monolito | 2 capas | 3 capas |
|---|---|---|---|
| Dónde está todo | Odoo, base de datos y ficheros en un solo servidor | Odoo en varios servidores en subredes públicas; base de datos aparte, en RDS Multi-AZ | Odoo y base de datos en subredes privadas; en las públicas solo el ALB, el NAT y el bastion |
| Si falla un servidor o una zona | Se cae todo | Sigue funcionando con los servidores y la base de datos de la otra zona | Igual que en 2 capas |
| Escalado | Solo vertical (una máquina más grande) | Horizontal, con Auto Scaling Group | Horizontal, con Auto Scaling Group |
| Seguridad | Todo en una sola máquina, normalmente pública | Los servidores Odoo están expuestos: un fallo en uno puede llegar a los demás y a la base de datos | La única entrada es el ALB; Odoo y la base de datos no son accesibles desde Internet |
| Coste y complejidad | El más barato y el más sencillo | Más caro: varios servidores, RDS Multi-AZ y ALB | El más caro y complejo: añade NAT y bastion (el NAT y RDS cobran por hora) |

### 1.2 Elementos del esquema
Los elementos del esquema, agrupados por lo que hacen.

#### Red y acceso

| Elemento | Qué es y qué hace en esta arquitectura |
|---|---|
| VPC (`odoo-vpc`, 10.100.0.0/16) | Es el local entero con sus paredes: nuestra red privada dentro de AWS, aislada del resto, y todo lo demás se monta dentro. Tiene activados DNS hostnames y DNS resolution, que hacen falta para montar EFS por su nombre DNS. |
| Zonas de disponibilidad (AZ A y AZ B) | Son como dos locales distintos de la misma región de AWS (centros de datos independientes), cada uno con su luz, su red y su refrigeración. Los montamos repartidos en dos para que, si cae un local entero, el otro siga atendiendo a los clientes (alta disponibilidad). |
| Subredes | Son como las salas de la cafetería. Dividimos la VPC en 6: dos públicas (la entrada: ALB, NAT y bastion), dos de aplicación (la cocina: las EC2 con Odoo y los puntos de montaje del EFS) y dos de datos (el almacén: RDS). Hay una de cada tipo en cada zona para que el servicio siga si cae una. Cada tipo tiene sus propias reglas de paso (tablas de rutas): las públicas tienen ruta al IGW, las de aplicación salen a Internet por el NAT y las de datos son privadas y sin salida a Internet. |
| Internet Gateway (IGW) | Es la puerta de la calle del local: por ahí entra y sale todo lo que es público. Conecta la VPC con Internet y solo la usan las subredes públicas. |
| NAT Gateway | Es la puerta para que las capas privadas salgan a Internet (actualizaciones, descargas) sin comprometer su seguridad. Es de un solo sentido: deja salir, no entrar. Va en la subred pública porque es el puente entre lo privado y lo público; en concreto en la de la AZ A, con una IP elástica, y solo hay uno. |
| Bastion host | Es el portero: una EC2 pequeña (t3.micro) en la subred pública A con el puerto 22 abierto solo a mi IP. Las EC2 privadas solo aceptan el 22 desde el bastion, así que es el único camino controlado para administrar (se entra a ellas con `ssh -J`). Si mi IP cambia, hay que actualizar la regla. |
| Grupos de seguridad (SG) | Son el portero de cada puerta, con su lista de quién puede pasar y por dónde. Son cortafuegos con estado que se asocian a cada recurso y se encadenan (el origen de cada regla es otro SG), así cada capa solo habla con la siguiente. Ver 1.5. |

#### Capa de aplicación

| Elemento | Qué es y qué hace en esta arquitectura |
|---|---|
| Application Load Balancer (ALB) | Es el portero de la calle: un balanceador de capa 7 (HTTP) expuesto a Internet en las dos subredes públicas, por el puerto 80. Recibe a todos los clientes y los reparte entre las cafeterías (EC2) de las dos zonas. Cada pocos segundos comprueba que cada cafetería responde y no manda clientes a las que no. En las 3 capas es la única entrada pública: los clientes nunca llegan directos a las EC2 privadas. |
| Target Group | Es la lista de cafeterías (instancias Odoo) a las que el ALB puede mandar clientes, junto con la regla para comprobar que están bien: un health check HTTP a `/web/login` (códigos 200-399). Si una falla, el ALB deja de enviarle clientes. |
| Launch Template | Es la ficha para abrir una cafetería nueva: dice cómo es cada instancia Odoo que se crea (Ubuntu Server 24.04, t3.small o t3.medium, SG-EC2, sin IP pública y el script de arranque, user-data, 02). |
| Auto Scaling Group (ASG) | Es el encargado de abrir y cerrar cafeterías: mantiene entre 2 y 4 (instancias Odoo, deseada 2) repartidas entre las dos subredes de aplicación. Si una falla pone otra y si hay mucha gente suma más (política de seguimiento de objetivo, por ejemplo CPU media al 50 %). Usa el health check del ELB y un periodo de gracia de 600 s para dar tiempo a que cada instancia arranque. |
| EC2 con Docker | Cada cafetería (una EC2 con Ubuntu) lleva dentro una caja sellada (un contenedor Docker con la imagen oficial `odoo:19.0`) con Odoo y todo lo que necesita, así arranca igual en cualquiera. Solo lleva Odoo: la base de datos está en el RDS y los ficheros en el EFS, así que si cambiamos una cafetería por otra no se pierde nada. La caja se instala y arranca sola con el script de user data, y vuelve a arrancar si la EC2 se reinicia. |

#### Datos

| Elemento | Qué es y qué hace en esta arquitectura |
|---|---|
| Amazon EFS | Es un archivador compartido que ven todas las cafeterías a la vez (un sistema de ficheros NFS, montado en `/var/lib/odoo` del contenedor). Guarda los ficheros de Odoo (adjuntos, logo, sesiones). No se copian entre EC2: hay una sola copia común, así que da igual a qué cafetería te mande el ALB, ves lo mismo. Tiene un punto de montaje en cada subred de aplicación (uno por zona) y su SG solo deja entrar el puerto 2049 desde SG-EC2. |
| Amazon RDS for PostgreSQL Multi-AZ | Es el libro de cuentas de la cafetería: guarda los datos ordenados en tablas (clientes, facturas, productos, usuarios), y lo gestiona Amazon. Tiene una primaria en la zona A y una copia en espera (standby) en la zona B que se mantiene igual al instante (replicación síncrona); si cae la primaria, la copia pasa a ser la principal sola (failover). Odoo siempre habla con el endpoint, así que no tiene que cambiar nada. Va en las subredes de datos (DB subnet group), sin acceso público, y solo acepta conexiones de SG-EC2. |

### 1.3 Diagrama propio

Este es mi esquema de la arquitectura de 3 capas. El tráfico entra desde Internet por el Internet Gateway hasta el balanceador (ALB), que reparte entre los servidores Odoo de las dos zonas. Los Odoo comparten los ficheros en el EFS y hablan con la base de datos RDS: la primaria está en la zona A y la standby en la zona B, que se activa sola si cae la primaria. El NAT y el bastion están en la zona A.

![Esquema de la arquitectura de 3 capas de Odoo en AWS](diagrama/esquema_3capas_odoo_aws.png)

### 1.4 Plan de direccionamiento y tablas de rutas

Plan de direccionamiento de la VPC `odoo-vpc` (10.100.0.0/16), repartida en dos zonas de disponibilidad (AZ A y AZ B):

| Subred | CIDR | AZ | Tipo | Tabla de rutas | Recursos |
|---|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | A | Pública | odoo-rt-public | ALB, NAT Gateway, bastion |
| odoo-public-b | 10.100.2.0/24 | B | Pública | odoo-rt-public | ALB |
| odoo-app-a | 10.100.3.0/24 | A | Privada (aplicación) | odoo-rt-app | EC2 Odoo, EFS |
| odoo-app-b | 10.100.4.0/24 | B | Privada (aplicación) | odoo-rt-app | EC2 Odoo, EFS |
| odoo-data-a | 10.100.5.0/24 | A | Privada (datos) | odoo-rt-data | RDS principal |
| odoo-data-b | 10.100.6.0/24 | B | Privada (datos) | odoo-rt-data | RDS standby |

Tablas de rutas:

| Tabla | Rutas | Subredes asociadas |
|---|---|---|
| odoo-rt-public | 10.100.0.0/16 → local; 0.0.0.0/0 → Internet Gateway | odoo-public-a, odoo-public-b |
| odoo-rt-app | 10.100.0.0/16 → local; 0.0.0.0/0 → NAT Gateway | odoo-app-a, odoo-app-b |
| odoo-rt-data | 10.100.0.0/16 → local (sin salida a Internet) | odoo-data-a, odoo-data-b |

### 1.5 Grupos de seguridad

Tabla de los 5 grupos de seguridad, encadenados entre sí: cada capa solo admite tráfico de la anterior. El origen de las reglas es otro grupo de seguridad y no una IP, porque así las instancias nuevas del ASG ya tienen permiso sin tocar nada.

| Grupo | Se asocia a | Entrada | Origen | Por qué |
|---|---|---|---|---|
| SG-ALB | ALB | HTTP 80 | 0.0.0.0/0 | Es la única puerta pública: los usuarios llegan desde cualquier IP. |
| SG-Bastion | Bastion | SSH 22 | Mi IP | Solo yo administro. Si estuviera abierto a todo Internet, cualquiera podría intentar entrar. |
| SG-EC2 (Odoo) | Instancias Odoo | HTTP 80 | SG-ALB | Odoo solo atiende al balanceador, nadie puede saltarse el ALB. |
| SG-EC2 (Odoo) | Instancias Odoo | SSH 22 | SG-Bastion | A las instancias privadas solo se entra saltando por el bastion. |
| SG-EFS | Puntos de montaje de EFS | NFS 2049 | SG-EC2 | Solo los servidores Odoo pueden montar los ficheros compartidos. |
| SG-Postgres | RDS | 5432 | SG-EC2 | Solo los servidores Odoo hablan con la base de datos. |

### 1.6 Por qué Odoo necesita EFS y RDS

Odoo guarda dos tipos de cosas: ficheros (logo, adjuntos de las facturas, sesiones) y datos ordenados en tablas (clientes, facturas, productos, usuarios). Si cada cafetería (EC2) los guardara en su propio disco, cada una sería distinta: lo que se hiciera en una no se vería en las otras, según a cuál mandara los clientes el ALB. Y además, cuando el Auto Scaling Group cierra una EC2 (porque falla o porque baja la demanda), su disco se va con ella y se pierde todo lo que tuviera.

| Qué se guarda | Dónde va | Qué pasaría si estuviera en la instancia |
|---|---|---|
| Los datos del negocio (clientes, facturas, pedidos) | RDS PostgreSQL Multi-AZ | Se perderían al borrar la instancia y cada servidor tendría su propia base de datos, distinta de las demás. Con RDS hay una única base de datos, con una copia en la otra zona. Es el libro de cuentas de la cafetería, con copia en otro local. |
| Adjuntos (filestore), logotipos, plantillas y sesiones | EFS, montado en `/var/lib/odoo` del contenedor | Cada instancia tendría sus propios ficheros: el ALB te llevaría a una u otra y verías cosas distintas, y las sesiones se perderían al cambiar de instancia. Con EFS todas ven lo mismo. Es el archivador compartido por todas las cafeterías. |

Por eso sacamos los datos de las cafeterías: los ficheros van al EFS (el archivador compartido: una sola copia común que ven todas) y los datos en tablas van al RDS (el libro de cuentas, gestionado por Amazon y con copia en espera en la otra zona). Así las EC2 no guardan nada importante (son "sin estado", *stateless*) y se pueden cambiar por otras sin perder nada.

Por qué RDS y no PostgreSQL en una EC2: montar la base de datos en una EC2 sería comprar el libro de cuentas y encargarme yo de las copias, la cerradura y los fallos. Con RDS contrato a una empresa que lleva el libro por mí (copias, cifrado, parches y cambio a la copia si falla): cuesta más, pero no me preocupo de nada de eso.

### 1.7 Estimación de costes

La estimación la he hecho con la AWS Pricing Calculator, en la región Norte de Virginia (us-east-1, la del laboratorio). He supuesto todo encendido las 24 horas del mes (730 horas) y precios bajo demanda, que es lo único que deja usar el laboratorio.

Enlace a la estimación: https://calculator.aws/#/estimate?id=fb0445b65c63e7efc85ade678ab730d41ef1f7f6 (el enlace caduca al año, por eso dejo también las capturas).

![Resumen de la estimación en la AWS Pricing Calculator](evidencias/fase1/F1_01_estimacion_resumen.jpg)

![Servicios de la estimación en la AWS Pricing Calculator](evidencias/fase1/F1_02_estimacion_servicios.jpg)

| Pieza | Qué he puesto en la calculadora | Coste al mes |
|---|---|---|
| EC2 de Odoo (Auto Scaling Group) | 2 × t3.small, Linux, disco de 8 GB gp3 cada una | 31,65 $ |
| EC2 bastion | 1 × t3.micro, disco de 8 GB gp3 | 8,23 $ |
| Application Load Balancer | 1 balanceador, tráfico pequeño (1 GB por hora, 1 LCU) | 22,27 $ |
| NAT Gateway e IPv4 públicas | 1 NAT con 10 GB al mes y 4 IPv4 públicas (NAT, bastion y las 2 del balanceador) | 47,90 $ |
| RDS PostgreSQL | db.t3.micro Multi-AZ, 20 GB gp2 | 30,88 $ |
| EFS | 1 GB, con poco tráfico | 0,51 $ |
| **Total** | | **141,44 $ al mes (1.697,28 $ al año)** |

**Qué es lo que más cuesta y por qué**

- **La red (NAT e IPv4): 47,90 $, casi un tercio del total.** El NAT Gateway se paga por cada hora que está encendido, pase tráfico o no. Es como el alquiler del local de una cafetería: se paga abra o no la puerta (NAT Gateway). Las IPv4 públicas también se cobran por hora. Es el precio de tener las cafeterías (EC2) en subredes privadas.
- **RDS Multi-AZ: 30,88 $.** Se paga una segunda base de datos de reserva (standby) en otra zona. Es el precio de que la base de datos aguante la caída de una zona de disponibilidad.
- **El balanceador: 22,27 $.** También se cobra por hora de funcionamiento.
- **Las EC2 son lo más barato por pieza.** Cada t3.small con su disco sale por unos 16 <span>$</span> y el bastion por unos 8 <span>$</span>. Entre las tres suman 39,88 <span>$</span>. Si el Auto Scaling Group escalara hasta las 4 instancias, serían unos 32 <span>$</span> más mientras dure la carga.

**Cosas a tener en cuenta**

- La calculadora obliga a rellenar el apartado «Gateway NAT regional». Como mi arquitectura tiene un solo NAT, he puesto 1 NAT regional en 1 zona (cuesta lo mismo: 0,045 $ por hora y 0,045 $ por GB) y 0 en el NAT normal. El resultado es el de un único NAT.
- No incluye impuestos, el tráfico de salida a Internet, las copias de seguridad de RDS por encima del espacio gratuito ni extras que mi arquitectura no usa (RDS Proxy, soporte ampliado de RDS, etc.).
- Aunque se paren las EC2, siguen cobrando el NAT, el balanceador, RDS, las IP, EFS y los discos: unos 100 $ al mes (suma mía de esas filas). Lo caro no es montar la arquitectura, sino dejarla encendida muchos días.

**Cómo se podría bajar el coste**

- Montar, probar y documentar, y borrar todo en orden inverso al terminar la sesión.
- Usar un solo NAT Gateway en vez de uno por zona ahorra unos 33 $ al mes, a cambio de que la salida a Internet de las instancias privadas dependa de una sola zona.
- Mantener instancias pequeñas (t3.micro y t3.small) mientras la carga lo permita.

## Fase 2. Capa de red y seguridad
(pendiente)

## Fase 3. Capa de datos y primera instancia de Odoo
(pendiente)

## Fase 4. Capa de presentación, Auto Scaling y pruebas de alta disponibilidad
(pendiente)

## Ampliaciones voluntarias
(si hago alguna)
