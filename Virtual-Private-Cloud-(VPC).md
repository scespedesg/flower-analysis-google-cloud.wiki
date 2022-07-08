## ¿Que es una VPC?

Ambiente de **red virtual**, aislado y privado que se basa en el concepto de red **definida** por **software**, es decir es una forma de establecer conectividad entre los recursos que tengamos en la nube.

![VPC Google](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgAePfFzrHGKMLiEGDiC_W14IeaKdzRC7db5pZ_7IoGP5ypQX6U1xt_Qfi8UBlUZHyAyBSBguku1nvIzIXbThjvIODsiTOPH-p2RZx6zwNwz7MxPRs5-3T_5j6DsHmqMummXV_YuOXaWQSxzgvESZrjwkOyvEn49HMj49b-KVFHahMcqXbudXcz6GDq/s1600/Captura%20de%20Pantalla%202022-07-08%20a%20la(s)%206.33.52%20a.m..png)

## Subredes

Las VPC se forman de subredes. Una VPC debe tener al menos una subred. Las subredes tienen alcance regional. Es decir, podemos conectar recursos que están en diferentes zonas de una región usando la subred. Las subredes tienen asociados rangos de IPs, se usan para asignar IPs privadas a los recursos que están asociados a la subred.

## Tipos de VPC

* **Default**: Crea una subred en todas las regiones de GCP, crea algunos Firewalls.
* **Auto Mode**: Similar a la anterior pero es expandible a /16.
* **Custom Mode**: No crea las subredes por defecto, se tiene control total de las IPs. Expandible a cualquier tamaño RFC 1918

## Ejemplo VPC - Google

![Ejemplo VPC - Google](https://cloud.google.com/static/vpc/images/vpc-overview-example.svg)





