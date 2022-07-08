## ¿Que es una VPC?

Ambiente de **red virtual**, aislado y privado que se basa en el concepto de red **definida** por **software**, es decir es una forma de establecer conectividad entre los recursos que tengamos en la nube.

![VPC Google](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgAePfFzrHGKMLiEGDiC_W14IeaKdzRC7db5pZ_7IoGP5ypQX6U1xt_Qfi8UBlUZHyAyBSBguku1nvIzIXbThjvIODsiTOPH-p2RZx6zwNwz7MxPRs5-3T_5j6DsHmqMummXV_YuOXaWQSxzgvESZrjwkOyvEn49HMj49b-KVFHahMcqXbudXcz6GDq/s1600/Captura%20de%20Pantalla%202022-07-08%20a%20la(s)%206.33.52%20a.m..png)

## Tipos de VPC

* **Default**: Crea una subred en todas las regiones de GCP, crea algunos Firewalls.
* **Auto Mode**: Similar a la anterior pero es expandible a /16.
* **Custom Mode**: No crea las subredes por defecto, se tiene control total de las IPs. Expandible a cualquier tamaño RFC 1918

## Subredes

Las VPC se forman de subredes. Una VPC debe tener al menos una subred. Las subredes tienen alcance regional. Es decir, podemos conectar recursos que están en diferentes zonas de una región usando la subred. Las subredes tienen asociados rangos de IPs, se usan para asignar IPs privadas a los recursos que están asociados a la subred.

## Rangos de subred

Cuando se crea una subred, se debe definir su rango principal de direcciones IP. Las principales direcciones internas para los recursos (instancias de VM, balanceadores de carga internos y reenvío de protocolo interno) son del rango principal de la subred.

**Limitaciones**

* El rango de IP principal de la subred se puede expandir, pero no reemplazar ni reducir, después de que se haya creado la subred.
* Se puede eliminar y reemplazar el rango de direcciones IP secundarias de una subred solo si ninguna instancia está usando ese rango.
* El tamaño mínimo del rango primario o secundario es de ocho direcciones IP. Lo que significa que, la máscara de subred más larga que puede usar es `/29`


## Ejemplo VPC - Google

![Ejemplo VPC - Google](https://cloud.google.com/static/vpc/images/vpc-overview-example.svg)

## Cloud NAT

Es un servicio administrado distribuido definido por software. No se basa en dispositivos o máquinas virtuales proxy. Cloud NAT configura el software de Andromeda que alimenta nuestra VPC para que proporcione traducción de direcciones de red de origen (NAT de origen o SNAT) para máquinas virtuales sin direcciones IP externas. También proporciona traducción de direcciones de red de destino (NAT de destino o DNAT) para paquetes de respuesta entrantes establecidos.

### Beneficios

**Seguridad**

Puede reducir la necesidad de máquinas virtuales individuales para que cada una tenga direcciones IP externas. Sujeto a las reglas del firewall de salida, las VM sin direcciones IP externas pueden acceder a destinos en Internet. Por ejemplo, es posible que tenga máquinas virtuales que solo necesiten acceso a Internet para descargar actualizaciones o completar el aprovisionamiento.

**Disponibilidad**

Cloud NAT es un servicio administrado distribuido definido por software. No depende de ninguna máquina virtual en su proyecto o de un solo dispositivo de puerta de enlace físico. Configura una puerta de enlace NAT en un Cloud Router, que proporciona el plano de control para NAT y contiene los parámetros de configuración que usted especifica. Google Cloud ejecuta y mantiene procesos en las máquinas físicas que ejecutan sus VM de Google Cloud.

**Escalabilidad**

Cloud NAT se puede configurar para escalar automáticamente la cantidad de direcciones IP de NAT que usa, y admite VM que pertenecen a grupos de instancias administrados, incluidos aquellos con ajuste de escala automático habilitado.

**Rendimiento**

Cloud NAT no reduce el ancho de banda de la red por VM. Cloud NAT es implementado por la red definida por software Andromeda de Google.

## VPC Peering

El intercambio de tráfico entre redes de VPC de Google Cloud permite la conectividad de las [direcciones IP internas](https://cloud.google.com/vpc/docs/ip-addresses) entre dos redes de nube privada virtual (VPC), sin importar si pertenecen al mismo proyecto o a la misma organización.

El intercambio de tráfico entre redes de VPC te permite conectar redes de VPC para que las cargas de trabajo que se encuentran en redes de VPC diferentes puedan comunicarse de forma interna. El tráfico permanece dentro de la red de Google y no se desvía a la Internet pública.

El intercambio de tráfico entre redes de VPC es útil para estos entornos:

* Ecosistemas de SaaS ([software como servicio](https://wikipedia.org/wiki/Software_as_a_service)) en Google Cloud. Puedes hacer que los servicios estén disponibles de forma privada en distintas redes de VPC dentro de las organizaciones y entre ellas.

* Organizaciones que tienen varios dominios administradores de redes que deben comunicarse mediante direcciones IP internas.

## Shared VPC

En la VPC compartida, una [organización](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy) puede conectar recursos de varios proyectos a una [red de nube privada virtual (VPC)](https://cloud.google.com/vpc/docs/vpc) común para que se comuniquen entre sí de manera segura y eficiente mediante las IP internas de esa red. Cuando usas una VPC compartida, debes designar un proyecto como proyecto host y conectarle uno o más proyectos de servicio. Las redes de VPC en el proyecto host se conocen como redes de VPC compartida. Los [recursos aptos](https://cloud.google.com/vpc/docs/shared-vpc#resources_that_can_be_attached_to_shared_vpc_networks_from_a_service_project) de proyectos de servicio pueden usar subredes en la red de VPC compartida.

La VPC compartida permite que los [administradores de la organización](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy#organizations) deleguen responsabilidades administrativas, como crear y administrar instancias, a los [Administradores de proyectos de servicio](https://cloud.google.com/vpc/docs/shared-vpc#iam_in_shared_vpc), mientras mantienen un control centralizado de los recursos de la red, como las subredes, las rutas y los firewalls. Este modelo permite que las organizaciones hagan lo siguiente:

* Implementar una recomendación de seguridad de menor privilegio para la administración de la red, la auditoría y el control de acceso. Los Administradores de VPC compartida pueden delegar tareas de administración de la red a los Administradores de la red y seguridad en la red de VPC compartida sin permitir que los Administradores de proyectos de servicio realicen cambios en la red. Los Administradores de proyectos de servicio solo tienen la capacidad de crear y administrar instancias a fin de utilizar la red de VPC compartida. Consulta la sección [administradores y la IAM](https://cloud.google.com/vpc/docs/shared-vpc#iam_in_shared_vpc) para obtener más detalles.

* Aplicar y poner en práctica políticas de control de acceso unificadas a nivel de red para múltiples proyectos de servicio en la organización y, al mismo tiempo, delegar responsabilidades administrativas. Por ejemplo, los Administradores de proyectos de servicio pueden ser Administradores de las instancias de procesamiento en su proyecto, y crear y quitar instancias que utilicen subredes aprobadas en su proyecto host de la VPC compartida.

* Utilizar proyectos de servicio para separar los centros de presupuestos o de costos internos. Consulta [Facturación](https://cloud.google.com/vpc/docs/shared-vpc#billing) para obtener más detalles.

## Reglas de Firewall

Las reglas de firewall de la nube privada virtual (VPC) se aplican a un proyecto y una red determinados. Las reglas de firewall de VPC permiten o rechazan las conexiones hacia o desde las instancias de máquina virtual (VM) según la configuración que especifiques. Las reglas de firewall de VPC habilitadas siempre se aplican, ya que protegen las instancias sin importar la configuración ni el sistema operativo, incluso si no se iniciaron.

Cada red de VPC funciona como un firewall distribuido. Mientras que las reglas de firewall se definen a nivel de red, las conexiones se permiten o deniegan por instancia. Se puede considerar que las reglas de firewall de VPC existen entre las instancias y otras redes y, también, entre instancias individuales dentro de la misma red.

### Documentación
[Documentación Oficial Google VPC](https://cloud.google.com/vpc/docs/vpc)

[Documentación Oficial Google VPC Peering](https://cloud.google.com/vpc/docs/vpc-peering)

[Documentación Oficial Google Shared VPC](https://cloud.google.com/vpc/docs/shared-vpc)

[Documentación Oficial Google Reglas de Firewall](https://cloud.google.com/vpc/docs/firewalls?hl=es-419)


