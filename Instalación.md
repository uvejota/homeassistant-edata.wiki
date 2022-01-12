Para instalar esta integración en Home Assistant necesitarás:
* una cuenta funcional (y validada) en la web www.datadis.es,
* una instalación *reciente* y funcional de HA,
* tener o instalar HACS en tu entorno de HA, y
* (opcional) tener o instalar el componente apexchart-cards (también disponible en HACS).

Una vez satisfecho lo anterior, los pasos a seguir para la instalación son:

1. Instalar HACS en tu entorno de Home Assistant (ver https://hacs.xyz/),
2. Añadir este repositorio (https://github.com/uvejota/homeassistant-edata) a los repositorios personalizados de HACS,
3. Instalar la integración mediante HACS, y
4. Configurarla mediante:
   * (versión >= `2022.01.0`) la UI de Home Assistant (buscar "edata" en `Configuración > Dispositivos y servicios > Añadir integración`).
   * (versión <= `2021.12.2`) `configuration.yaml`:
``` yaml
sensor:
  - platform: edata
    username: !secret my_datadis_username 
    password: !secret my_datadis_password 
    cups: !secret my_cups
    #experimental: false # opcional, puede ser true/false y permite probar funciones experimentales
    #debug: false # opcional, puede ser true/false y permite "desbloquear" mensajes de log de tipo info y superior
```
5. Esperar unos minutos, le aparecerá un nuevo sensor llamado `sensor.edata_xxxx` donde `xxxx` dependerá de los últimos cuatro caracteres de su CUPS.

**NOTA IMPORTANTE:** copie y pegue el CUPS directamente desde la web de Datadis, en mayúscula. Algunas distribuidoras adhieren algunos caracteres adicionales.