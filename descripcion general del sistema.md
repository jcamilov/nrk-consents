
# Digitalizacion de recoleccion de consentimientos informados y otros formatos en un centro de estética

## Objetivo
Este proyecto busca generar una aplicacion que permita a los usuarios de un centro de estetica y maquillaje permanente recolectar de una manera facil los consentimientos informados y otros formularios de sus clientes. Actualmente los formularios estan en formato PDF, se imprimen y se pasan a los clientes para que los firmen, se guardan en papel. El objetivo es digitalizar este proceso.

En el momento 4 tipos de consentimiento informado se recolectan (uno por cada categoria de servicios prestados):
Gesichtsbehandlungen
LashExtension
PMU
Wimpernlifting

El formato para cada uno de ellos esta disponible como referencia, en formato pdf.

## Implementacion tecnica.
Se requiere una aplicacion que sea muy simple, ya que no hay equipo desarrollador que la mantenga y el centro de estetica es muy pequeño, no atiende mas de 20 clientes por semana.

La aplicacion se alojará en un servicio de hosting gratuito como Vercel o Hostinger.

## Funcionalidad
- Se debe generar una página web simple única por cada formulario. El url de cada formulario se compartirá, por ejemplo, via QR al cliente quien lo llenará en su movil, asi que la aplicacion debe tener diseño mobile first.

- Cada formulario diligenciado se guardará en una carpeta en formato pdf con la siguiente nomenclatura:
DDMMYY_[tipo_formulario] [Nombre del cliente] [Appelido del cliente].pdf

- El usuario debe poder firmar usando su pantalla táctil y su dedo




## Tecnologias preferidas
Se prefiere implementar la solucion utilizando tecnologias web modernas, de preferencia nextjs y relacionados. El codigo debe ser limpio, claro, sencillo, con comentarios relevantes.