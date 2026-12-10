# AA1 - Odoo 19 en AWS con arquitectura de 3 capas en alta disponibilidad

Módulo: Diseño, implementación y gestión de infraestructuras cloud y DevOps (2º DAM)
Alumno: Sandro López Díaz
Actividad: AA1, 1ª evaluación (curso 2026-2027)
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
| NAT Gateway | Es la puerta para que las capas privadas salgan a Internet (actualizaciones, descargas) sin comprometer su seguridad. Es de un solo sentido: deja salir, no entrar. Va en la subred pública porque es el puente entre lo privado y lo público; en concreto en la de la AZ A, con una IP elástica, y solo hay uno. Por eso, si cae la AZ A, las instancias privadas dejan de poder salir a Internet (por ejemplo, una instancia nueva no podría descargar Docker ni la imagen de Odoo). Los clientes que ya están conectados no lo notan, porque entran por el ALB. |
| Bastion host | Es el portero: una EC2 pequeña (t3.micro) en la subred pública A con el puerto 22 abierto solo a mi IP. Las EC2 privadas solo aceptan el 22 desde el bastion, así que es el único camino controlado para administrar (se entra a ellas con `ssh -J`). Si mi IP cambia, hay que actualizar la regla. |
| Grupos de seguridad (SG) | Son el portero de cada puerta, con su lista de quién puede pasar y por dónde. Son cortafuegos con estado que se asocian a cada recurso y se encadenan (el origen de cada regla es otro SG), así cada capa solo habla con la siguiente. Ver 1.5. |

#### Capa de aplicación

| Elemento | Qué es y qué hace en esta arquitectura |
|---|---|
| Application Load Balancer (ALB) | Es el portero de la calle: un balanceador de capa 7 (HTTP) expuesto a Internet en las dos subredes públicas, por el puerto 80. Recibe a todos los clientes y los reparte entre las cafeterías (EC2) de las dos zonas. Cada pocos segundos comprueba que cada cafetería responde y no manda clientes a las que no. En las 3 capas es la única entrada pública: los clientes nunca llegan directos a las EC2 privadas. |
| Target Group | Es la lista de cafeterías (instancias Odoo) a las que el ALB puede mandar clientes, junto con la regla para comprobar que están bien: un health check HTTP a `/web/login` (códigos 200-399). Si una falla, el ALB deja de enviarle clientes. |
| Launch Template | Es la ficha para abrir una cafetería nueva: dice cómo es cada instancia Odoo que se crea (Ubuntu Server 24.04, t3.small, SG-EC2, sin IP pública y el script de arranque, user-data, 02). |
| Auto Scaling Group (ASG) | Es el encargado de abrir y cerrar cafeterías: mantiene entre 2 y 4 (instancias Odoo, deseada 2) repartidas entre las dos subredes de aplicación. Si una falla pone otra y si hay mucha gente suma más (política de seguimiento de objetivo, por ejemplo CPU media al 50 %). Usa el health check del ELB y un periodo de gracia de 600 s para dar tiempo a que cada instancia arranque. |
| EC2 con Docker | Cada cafetería (una EC2 con Ubuntu) lleva dentro una caja sellada (un contenedor Docker con la imagen oficial `odoo:19.0`) con Odoo y todo lo que necesita, así arranca igual en cualquiera. Solo lleva Odoo: la base de datos está en el RDS y los ficheros en el EFS, así que si cambiamos una cafetería por otra no se pierde nada. La caja se instala y arranca sola con el script de user data, y vuelve a arrancar si la EC2 se reinicia. |

#### Datos

| Elemento | Qué es y qué hace en esta arquitectura |
|---|---|
| Amazon EFS | Es un archivador compartido que ven todas las cafeterías a la vez (un sistema de ficheros NFS, montado en `/var/lib/odoo` del contenedor). Guarda los ficheros de Odoo (adjuntos, logo, sesiones). No se copian entre EC2: hay una sola copia común, así que da igual a qué cafetería te mande el ALB, ves lo mismo. Tiene un punto de montaje en cada subred de aplicación (uno por zona) y su SG solo deja entrar el puerto 2049 desde SG-EC2. |
| Amazon RDS for PostgreSQL Multi-AZ | Es el libro de cuentas de la cafetería: guarda los datos ordenados en tablas (clientes, facturas, productos, usuarios), y lo gestiona Amazon. Tiene una primaria en la zona A y una copia en espera (standby) en la zona B que se mantiene igual al instante (replicación síncrona); si cae la primaria, la copia pasa a ser la principal sola (failover). Odoo siempre habla con el endpoint, así que no tiene que cambiar nada. No es una réplica de lectura: la standby no atiende consultas, solo está esperando para sustituir a la principal. Va en las subredes de datos (DB subnet group), sin acceso público, y solo acepta conexiones de SG-EC2. |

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

- **La red (NAT e IPv4): 47,90 $, un tercio del total.** El NAT Gateway se paga por cada hora que está encendido, pase tráfico o no. Es como el alquiler del local de una cafetería: se paga abra o no la puerta (NAT Gateway). Las IPv4 públicas también se cobran por hora. Es el precio de tener las cafeterías (EC2) en subredes privadas.
- **RDS Multi-AZ: 30,88 $.** Se paga una segunda base de datos de reserva (standby) en otra zona. Es el precio de que la base de datos aguante la caída de una zona de disponibilidad.
- **El balanceador: 22,27 $.** También se cobra por hora de funcionamiento.
- **Las EC2 son lo más barato por pieza.** Cada t3.small con su disco sale por unos 16 <span>$</span> y el bastion por unos 8 <span>$</span>. Entre las tres suman 39,88 <span>$</span>. Si el Auto Scaling Group escalara hasta las 4 instancias, serían unos 32 <span>$</span> más mientras dure la carga.

**Cosas a tener en cuenta**

- La calculadora obliga a rellenar el apartado «Gateway NAT regional». Como mi arquitectura tiene un solo NAT, he puesto 1 NAT regional en 1 zona (cuesta lo mismo: 0,045 $ por hora y 0,045 $ por GB) y 0 en el NAT normal. El resultado es el de un único NAT.
- En la calculadora puse discos de 8 GB, pero el Launch Template usa 20 GiB. Son 24 GB más entre las dos instancias, unos 2 $ más al mes con gp3 (0,08 $ por GB y mes).
- No incluye impuestos, el tráfico de salida a Internet, las copias de seguridad de RDS por encima del espacio gratuito ni extras que mi arquitectura no usa (RDS Proxy, soporte ampliado de RDS, etc.).
- Aunque se paren las EC2, siguen cobrando el NAT, el balanceador, RDS, las IP, EFS y los discos: unos 100 $ al mes (suma mía de esas filas). Lo caro no es montar la arquitectura, sino dejarla encendida muchos días.

**Cómo se podría bajar el coste**

- Montar, probar y documentar, y borrar todo en orden inverso al terminar la sesión.
- Usar un solo NAT Gateway en vez de uno por zona ahorra unos 33 $ al mes, a cambio de que la salida a Internet de las instancias privadas dependa de una sola zona.
- Mantener instancias pequeñas (t3.micro y t3.small) mientras la carga lo permita.

## Fase 2. Capa de red y seguridad

En esta fase monto el local entero (la VPC) con sus puertas y pasillos. Todo está en la región us-east-1 (Norte de Virginia), repartido en dos zonas de disponibilidad: us-east-1a (zona A) y us-east-1b (zona B). Los nombres de los recursos son los de mi plan de direccionamiento de la Fase 1.

### 2.1 VPC y subredes

Creé la VPC `odoo-vpc` con el rango 10.100.0.0/16 y con las dos opciones de DNS activadas (DNS hostnames y DNS resolution), que hacen falta para que las instancias encuentren el EFS y la base de datos por su nombre. Dentro hay 6 subredes de tipo /24, tres por zona: dos públicas (`odoo-public-a` y `odoo-public-b`), dos de aplicación (`odoo-app-a` y `odoo-app-b`) y dos de datos (`odoo-data-a` y `odoo-data-b`). Solo las públicas asignan IP pública automáticamente; las de aplicación y las de datos no.

![Mapa de recursos de la VPC](evidencias/fase2/F2_01_vpc.png)
*Mapa de recursos de `odoo-vpc`: las 6 subredes repartidas en las dos zonas y cada una conectada a su tabla de rutas.*

![Listado de subredes](evidencias/fase2/F2_02_subredes.png)
*Las 6 subredes con su CIDR y su zona de disponibilidad.*

### 2.2 Internet Gateway, NAT Gateway y tablas de rutas

- **Internet Gateway** (`odoo-igw`): la puerta de la VPC a Internet, asociada a `odoo-vpc`.
- **NAT Gateway** (`odoo-nat`): uno solo, en `odoo-public-a`, con una IP elástica. Es la puerta de un solo sentido: deja que las instancias privadas salgan a Internet (para instalar Docker y descargar la imagen de Odoo) sin que nadie de fuera pueda entrar.
- **Tres tablas de rutas**, cada una con sus dos subredes:

| Tabla | Rutas | Subredes asociadas |
|---|---|---|
| odoo-rt-public | 10.100.0.0/16 → local; 0.0.0.0/0 → Internet Gateway | odoo-public-a, odoo-public-b |
| odoo-rt-app | 10.100.0.0/16 → local; 0.0.0.0/0 → NAT Gateway | odoo-app-a, odoo-app-b |
| odoo-rt-data | 10.100.0.0/16 → local (sin salida a Internet) | odoo-data-a, odoo-data-b |

En la lista aparece una cuarta tabla sin nombre: es la tabla principal que AWS crea automáticamente con toda VPC. Ninguna de mis subredes la usa, porque las 6 están asociadas a una de mis tres tablas.

![Internet Gateway](evidencias/fase2/F2_04_igw.png)
![NAT Gateway](evidencias/fase2/F2_04_nat.png)
![Lista de tablas de rutas](evidencias/fase2/F2_03_tablas_rutas_lista.png)
*Internet Gateway asociado a la VPC, NAT Gateway en `odoo-public-a` y las tablas de rutas de la VPC.*

![Rutas de odoo-rt-public](evidencias/fase2/F2_03_rt_public_rutas.png)
![Asociaciones de odoo-rt-public](evidencias/fase2/F2_03_rt_public_asociaciones.png)
![Rutas de odoo-rt-app](evidencias/fase2/F2_03_rt_app_rutas.png)
![Asociaciones de odoo-rt-app](evidencias/fase2/F2_03_rt_app_asociaciones.png)
![Rutas de odoo-rt-data](evidencias/fase2/F2_03_rt_data_rutas.png)
![Asociaciones de odoo-rt-data](evidencias/fase2/F2_03_rt_data_asociaciones.png)
*Rutas y subredes asociadas de cada tabla: la pública sale por el Internet Gateway, la de aplicación por el NAT y la de datos solo tiene la ruta local.*

### 2.3 Grupos de seguridad

Creé los 5 grupos de seguridad de la tabla del apartado 1.5, encadenados por referencia: el origen de cada regla es otro grupo y no una IP, salvo el SSH del bastion, que solo admite mi IP.

| Grupo (nombre en AWS) | Entrada | Origen |
|---|---|---|
| alb-sg | HTTP 80 | 0.0.0.0/0 |
| bastion-sg | SSH 22 | Mi IP (/32) |
| ec2-sg | HTTP 80 | alb-sg |
| ec2-sg | SSH 22 | bastion-sg |
| efs-sg | NFS 2049 | ec2-sg |
| postgres-sh | PostgreSQL 5432 | ec2-sg |

(El grupo de PostgreSQL se llama `postgres-sh` en AWS; en el resto de la memoria lo llamo SG-Postgres.)

![Reglas de alb-sg](evidencias/fase2/F2_05_sg_alb.png)
![Reglas de bastion-sg](evidencias/fase2/F2_05_sg_bastion.png)
![Reglas de ec2-sg](evidencias/fase2/F2_05_sg_ec2.png)
![Reglas de efs-sg](evidencias/fase2/F2_05_sg_efs.png)
![Reglas de postgres-sh](evidencias/fase2/F2_05_sg_postgres.png)
*Reglas de entrada de cada grupo. En `bastion-sg` he tapado mi IP personal.*

### 2.4 Bastion host

El bastion es una instancia Amazon Linux 2023 de tipo t3.micro, en `odoo-public-a`, con `bastion-sg` y la clave del laboratorio (`vockey`). Es la única instancia con IP pública (que he tapado en las capturas) y la única puerta de entrada por SSH a las instancias privadas.

Para demostrar el salto: cargo la clave en mi equipo con `ssh-add`, entro al bastion con `ssh -A` (con el usuario `ec2-user`) y desde ahí salto a una instancia de Odoo por su IP privada, con el usuario `ubuntu` (las instancias de Odoo son Ubuntu 24.04, el bastion es Amazon Linux).

```
ssh-add labsuser.pem
ssh -A -i labsuser.pem ec2-user@<IP-publica-del-bastion>
ssh ubuntu@<IP-privada-de-la-instancia-Odoo>
```

![Instancias EC2](evidencias/fase2/F2_06_instancias.png)
*Las instancias de la VPC: el bastion (única con IP pública) y las dos de Odoo, que no tienen.*

![Conexión al bastion](evidencias/fase2/F2_07_ssh_bastion.png)
*Entro por SSH al bastion (`ip-10-100-1-96`).*

![Salto a la instancia privada](evidencias/fase2/F2_08_salto_bastion_ubuntu.png)
*Desde el bastion salto a la instancia de Odoo de la zona A (`ip-10-100-3-192`), que no tiene IP pública. Con `ec2-user` falla, porque esa instancia es Ubuntu y su usuario es `ubuntu`.*

## Fase 3. Capa de datos y primera instancia de Odoo

En esta fase monto el libro de cuentas (la base de datos RDS) y el archivador compartido (el EFS), y lanzo la primera cafetería (una EC2 con Odoo) para que prepare la base de datos.

### 3.1 RDS PostgreSQL

Primero creé el **DB subnet group** `odoo-db-subnet` con las dos subredes de datos (`odoo-data-a`, 10.100.5.0/24, y `odoo-data-b`, 10.100.6.0/24). Con él, RDS sabe en qué subredes puede poner la base de datos y su copia.

Después creé la instancia `odoo-server`: PostgreSQL 16, clase db.t3.micro, 20 GiB de disco, **Multi-AZ** (una copia en espera en la otra zona), con el usuario `odoo`, la base de datos inicial `odoo` y una contraseña propia. **No es accesible públicamente** y usa el grupo de seguridad `postgres-sh`, que solo admite el puerto 5432 desde `ec2-sg`.

En el diseño la principal va en la zona A y la standby en la B, pero la zona de la principal la decide AWS y puede cambiar tras un failover. En mi laboratorio la consola la mostraba en us-east-1b (ver la prueba 4). Lo importante es que hay una instancia en cada zona.

![Configuración de RDS](evidencias/fase3/F3_01_rds_configuracion.png)
![Conectividad de RDS](evidencias/fase3/F3_02_rds_conectividad.png)
*Configuración de `odoo-server` (Multi-AZ, db.t3.micro, PostgreSQL 16) y su conectividad: subredes de datos, grupo de seguridad `postgres-sh` y acceso público en "No". He tapado el endpoint.*

### 3.2 Amazon EFS

Creé el sistema de ficheros `odoo-efs` con un punto de montaje en cada subred de aplicación (`odoo-app-a` y `odoo-app-b`, una por zona) y el grupo `efs-sg`, que solo admite NFS (puerto 2049) desde `ec2-sg`. Así solo las instancias de Odoo pueden montar el archivador.

![Red del EFS](evidencias/fase3/F3_03_efs_red.png)
*Puntos de montaje del EFS en las dos zonas, con `efs-sg`. He tapado el nombre DNS.*

### 3.3 Primera instancia de Odoo

La primera instancia (`odoo-init`) es una EC2 en `odoo-app-a`, sin IP pública y con `ec2-sg`. Le puse como user data el script 01 (`scripts/odoo_ec2_01_inicializar.sh`) con mis valores de `DB_HOST`, `DB_PASSWORD` y `EFS_DNS` (en el repo están como `<CAMBIAR>`). Ese script solo se ejecuta una vez: comprueba que la base de datos `odoo` existe y está vacía, ejecuta la instalación de Odoo (`-i base`), deja preparados los ficheros en el EFS y crea la marca `.odoo-init-ready` para que las demás instancias puedan arrancar. Después la terminé, como explico en la Fase 4.

### 3.4 Verificación

Entrando por el bastion, comprobé la instancia con los comandos del enunciado. Terminé `odoo-init` antes de hacer las capturas del script 01 (fue un despiste mío), así que esas capturas no las tengo. Como la primera instancia ya no existe, hice las comprobaciones sobre una instancia del Auto Scaling Group (que usa el script 02, no el 01, y por eso el log termina con `[odoo-replica] Finalizado`).

```
sudo tail -n 25 /var/log/cloud-init-output.log
sudo docker ps
sudo docker logs --tail=30 odoo19
df -h | grep odoo-efs
```

![Log de cloud-init](evidencias/fase3/F3_04_cloud_init_log.png)
*El log de cloud-init termina sin errores.*

![docker ps, docker logs y EFS](evidencias/fase3/F3_05_docker_ps_logs_efs.png)
*El contenedor `odoo19` lleva 31 minutos en marcha con el puerto 80 apuntando al 8069. Los logs solo muestran las comprobaciones `GET /web/login` del balanceador con respuesta 200, sin errores. El EFS está montado en `/mnt/odoo-efs`.*

## Fase 4. Capa de presentación, Auto Scaling y pruebas de alta disponibilidad

### 4.1 Launch Template

La plantilla `odoo-lt-final` tiene una sola versión: Ubuntu Server 24.04 LTS, t3.small, el grupo `ec2-sg`, la clave `vockey`, un disco de 20 GiB y, como user data, el script 02 (`scripts/odoo_ec2_02_y_siguientes.sh`) con las mismas variables que el script 01. No define IP pública: las instancias nacen en las subredes privadas. No he capturado el user data porque lleva la contraseña de la base de datos. Antes tenía otra plantilla, `odoo-lt`, con varias versiones; la he borrado para que solo quede esta.

![Lista de plantillas de lanzamiento](evidencias/fase4/F4_10_lt_lista.png)

![Launch Template](evidencias/fase4/F4_01_launch_template.png)
*Plantilla `odoo-lt-final`, versión 1.*

### 4.2 Target Group y ALB

El Target Group `tg-odoo` es de tipo instancia, HTTP en el puerto 80, dentro de `odoo-vpc`, y comprueba la salud de cada instancia con `/web/login` (códigos 200-399, cada 30 segundos). El balanceador `alb-odoo` es *internet-facing*, está en las dos subredes públicas con `alb-sg` y su listener HTTP:80 reenvía a `tg-odoo`. Las dos instancias salen *healthy*, una en cada zona.

![Destinos del Target Group](evidencias/fase4/F4_02_tg_destinos.png)
![Health check del Target Group](evidencias/fase4/F4_02_tg_healthcheck.png)
![Balanceador](evidencias/fase4/F4_03_alb.png)
*Los dos destinos healthy (us-east-1a y us-east-1b), la configuración del health check y el ALB con su listener. He tapado el DNS del ALB.*

### 4.3 Auto Scaling Group

`asg-odoo` usa `odoo-lt-final` y reparte las instancias en `odoo-app-a` y `odoo-app-b`. Está asociado a `tg-odoo`, usa las comprobaciones de salud del balanceador (ELB) con un periodo de gracia de 600 segundos y mantiene mínimo 2, deseada 2 y máximo 4 instancias. Tiene una política de escalado de seguimiento de objetivo con la CPU media al 50 %.

![Detalles del ASG](evidencias/fase4/F4_04_asg_detalles.png)
![Escalado automático](evidencias/fase4/F4_04_asg_escalado.png)
![Historial de actividad](evidencias/fase4/F4_04_asg_actividad.png)
![Instancias del ASG](evidencias/fase4/F4_04_asg_instancias.png)

### La primera instancia y el acceso a Odoo

Cuando las instancias del ASG estuvieron healthy, **terminé la primera instancia** (`odoo-init`) en lugar de registrarla en el Target Group. Ya había hecho su trabajo (preparar la base de datos y dejar la marca en el EFS) y el ASG ya mantiene las 2 instancias que necesito, así que dejarla encendida solo habría costado una EC2 más.

Entro en Odoo con el DNS del ALB por HTTP, con el usuario `admin`. He cambiado la contraseña del administrador, como pide el enunciado (no la pongo aquí).

![Login de Odoo por el ALB](evidencias/fase4/F4_05_odoo_login_alb.png)

### 4.4 Pruebas de alta disponibilidad

**Prueba 1. Persistencia.** Instalé Facturación en Odoo, creé la factura INV/2026/00001 para un cliente de prueba y le adjunté un fichero. La factura y el adjunto siguen ahí aunque me atiendan instancias distintas, porque el adjunto está en el EFS y la factura en RDS, y no en el disco de cada EC2.

![Factura con adjunto](evidencias/fase4/F4_06_HA1_factura_adjunto_antes.png)

**Prueba 2. Autorreparación.** Terminé a mano la instancia de la zona A (us-east-1a). Mientras tanto, Odoo siguió respondiendo con la instancia de la zona B: el Target Group mostraba un único destino sano. El ASG lanzó una instancia nueva en la zona A y, cuando pasó el health check, el Target Group volvió a tener 2 de 2 sanos. La factura y el adjunto seguían ahí con la instancia nueva. El historial de actividad del grupo (abajo) enseña cómo funciona la sustitución: el ASG da de baja la instancia y lanza la nueva en unos 3 segundos (por ejemplo, de las 22:25:07 a las 22:25:10 del 9 de diciembre). Después hay que esperar a que la nueva arranque y pase el health check, que es lo que tarda en volver a los 2 destinos sanos.

![TG con una instancia sana](evidencias/fase4/F4_07_HA1_tg_una_instancia_sana.png)
![TG con 2 sanas tras el reemplazo](evidencias/fase4/F4_08_HA1_tg_2_sanas_tras_reemplazo.png)
![Factura con adjunto tras el reemplazo](evidencias/fase4/F4_09_HA1_factura_adjunto_tras_reemplazo.png)
![Historial del ASG con las sustituciones](evidencias/fase4/F4_19_prueba2_historial_asg_pagina2.png)

**Prueba 3. Escalado.** Con el grupo en capacidad deseada 2, la subí a 3. El ASG creó una tercera instancia en la zona B (us-east-1b), que es la zona en la que ya había una instancia, y las tres quedaron *InService* y *Healthy*. Después volví la capacidad deseada a 2 y el ASG terminó la instancia sobrante, esperando antes a que el balanceador drenara sus conexiones. Todo aparece en el historial de actividad del grupo.

![ASG con 3 instancias](evidencias/fase4/F4_11_prueba3_tres_instancias.png)
![Historial de actividad del ASG](evidencias/fase4/F4_12_prueba3_historial_actividad.png)

**Prueba 4. Failover de la base de datos.** En RDS, sobre `odoo-server`, elegí *Reiniciar* con la opción *Reiniciar con conmutación por error*. Los eventos de RDS registran el inicio del failover a las 22:43 y su finalización a las 22:44, así que tardó alrededor de un minuto. Después, el Target Group seguía con sus 2 instancias *healthy*. Ojo: la consola siguió mostrando la zona us-east-1b como principal antes y después, así que no puedo afirmar que haya cambiado de zona; lo que muestran los eventos es que el failover se hizo y se completó. Después abrí la página de login de Odoo por el balanceador y cargó con normalidad.

![Antes del failover](evidencias/fase4/F4_13_prueba4_antes_primario_1b.png)
![Reiniciando con failover](evidencias/fase4/F4_14_prueba4_reiniciando_failover.png)
![Eventos de RDS](evidencias/fase4/F4_15_prueba4_eventos_failover.png)
![Target Group tras el failover](evidencias/fase4/F4_16_prueba4_tg_2_sanos_tras_failover.png)

**Prueba 5. Aislamiento.** En la lista de instancias, solo el bastion tiene IP pública (la he tapado en la captura); las dos instancias de Odoo no tienen ni IP ni DNS públicos. La base de datos tampoco es accesible desde fuera: su grupo de seguridad `postgres-sh` solo tiene una regla de entrada y su origen es otro grupo de seguridad (`ec2-sg`), no una dirección IP. Y `ec2-sg` solo admite el puerto 80 desde `alb-sg`, así que a Odoo solo se llega por el balanceador.

![Instancias sin IP pública](evidencias/fase4/F4_17_prueba5_instancias_sin_ip_publica.png)
![Grupo de seguridad de RDS](evidencias/fase4/F4_18_prueba5_rds_sg_solo_desde_ec2.png)

## Ampliaciones voluntarias
No he hecho ninguna ampliación voluntaria.
