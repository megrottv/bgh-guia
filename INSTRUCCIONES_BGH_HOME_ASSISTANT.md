# BGH Smart en Home Assistant: archivos e instrucciones

## Archivos incluidos

- `bgh_smart\`: copia descargada del repositorio comunitario con la integración, el asistente de configuración Wi-Fi y la documentación original.
- `provision_windows\bgh_smart\`: paquete mínimo para ejecutar el asistente Wi-Fi desde una notebook Windows sin instalar Home Assistant en ella.
- `bgh_smart\docs\GUIA_BGH_SMART_CONTROL_KIT.md`: guía aparte para el kit físico HPA-4911.

La integración no es oficial de BGH. Está publicada en [firtman/bgh_smart](https://github.com/firtman/bgh_smart). La documentación indica compatibilidad con Home Assistant 2023.1 o superior y con equipos BGH Smart con Wi-Fi/IP o Smart Control Kit.

## Dónde se hace cada cosa

- **Netbook Windows:** se conecta temporalmente al hotspot `BGH-...` y ejecuta el asistente de aprovisionamiento Wi-Fi. No necesita tener Home Assistant.
- **Raspberry Pi:** permanece en la red local y ejecuta Home Assistant. Ahí se instala la integración BGH Smart mediante HACS y se agregan los aires usando sus IP reservadas.
- **Después del aprovisionamiento:** reconectá la netbook a la red doméstica. La netbook, la Raspberry Pi y los aires deben estar en la misma red local; evitá redes de invitados o aislamiento entre clientes.

## Antes de empezar

- Hacé la configuración de **un solo aire por vez**.
- Necesitás una notebook con Wi-Fi y Python 3 instalado. En PowerShell, `py -3 --version` permite comprobarlo. Si no está instalado, descargalo desde [python.org](https://www.python.org/downloads/windows/) y seleccioná también el Python Launcher durante la instalación.
- La red de tu router debe ser de **2,4 GHz** y aceptar WPA2-Personal/AES. El dispositivo no se conecta a redes de 5 GHz.
- No hace falta que el aire tenga internet durante la configuración; sí debe poder conectarse a la red local donde está Home Assistant.
- No compartas la clave Wi-Fi por chat ni en capturas. El protocolo del dispositivo no cifra la clave durante el aprovisionamiento y el argumento de la línea de comandos puede quedar en el historial de PowerShell. Si te preocupa, usá una red IoT con una clave dedicada.

## 1. Poner el aire en modo de configuración

Si el aire ya está emitiendo una red `BGH-...`, está en modo de configuración; no repitas el procedimiento.

Si no aparece el hotspot, el README del proyecto documenta este procedimiento con el control remoto:

1. Subí el setpoint a 29 °C y luego a 30 °C.
2. Repetí el ciclo varias veces hasta que el equipo se apague.
3. Volvé a encenderlo y comprobá si emite una red `BGH-...`.

Este atajo proviene de la documentación comunitaria, no de una guía oficial de BGH. Si tu control no permite hacerlo o el aire no vuelve a funcionar normalmente, no sigas repitiendo el ciclo: usá el control original para operarlo y confirmá el modelo/kit antes de intentar un reset.

## 2. Conectar el aire al Wi-Fi de casa

1. En Windows, conectá la notebook a la red `BGH-...` del aire. Es normal que Windows indique que esa red no tiene internet.
2. Abrí PowerShell y ejecutá:

   ```powershell
   Set-Location "$HOME\Downloads\BGH PROYECTO\provision_windows"
   py -3 -m bgh_smart.wifi_provision --help
   ```

   Si guardaste esta carpeta en otra ubicación, cambiá la ruta de `Set-Location`.
3. Descubrí la dirección MAC del dispositivo:

   ```powershell
   py -3 -m bgh_smart.wifi_provision --discover
   ```

   Si Windows pregunta, permití el acceso de Python a la red privada. La notebook debe seguir conectada al hotspot del aire. El firewall puede bloquear el descubrimiento UDP.
4. Usá la MAC que devolvió el comando para enviar el nombre y la clave de la red doméstica de 2,4 GHz:

   ```powershell
   py -3 -m bgh_smart.wifi_provision --device-mac MAC_DEL_AIRE --ssid "NOMBRE_WIFI_24" --password "CLAVE_WIFI"
   ```

   Reemplazá los tres valores de ejemplo; no escribas los signos `< >`. El programa usa por defecto la IP de configuración `10.10.100.254`. Si informa que no responde, consultá el gateway de la conexión del hotspot con `ipconfig` y volvé a intentar indicando `--device-ip IP_DEL_GATEWAY`.
5. Esperá hasta 30 segundos. Si el aprovisionamiento funciona, el hotspot debería desaparecer y el aire conectarse al router.
6. Volvé a conectar la notebook a tu red doméstica. En la lista de clientes del router, identificá el aire por su MAC y creá una **reserva DHCP** para que conserve siempre la misma IP. Anotá esa IP y el nombre de la habitación. Repetí el procedimiento para el segundo aire.

Si `--discover` no devuelve una MAC, confirmá que seguís conectado al hotspot, que el aire está en modo de configuración y que el firewall permite Python en esa red. No compartas aquí la clave ni la salida si contiene datos privados.

## 3. Instalar la integración en Home Assistant

La opción recomendada por el proyecto es HACS:

1. En Home Assistant, abrí **HACS → Integraciones → ⋮ → Repositorios personalizados**.
2. Agregá `https://github.com/firtman/bgh_smart` con categoría **Integración**.
3. Instalá **BGH Smart Control** y reiniciá Home Assistant.
4. Abrí **Configuración → Dispositivos y servicios → Agregar integración**, buscá **BGH Smart Control** y cargá un nombre y la IP reservada del primer equipo.
5. Repetí para el segundo aire.

Home Assistant y los aires deben estar en la misma red local. La integración usa comunicación UDP local; no depende del servicio cloud de BGH. En instalaciones de Home Assistant dentro de Docker, revisá las indicaciones del proyecto sobre broadcast UDP y `network_mode: host`.

## 4. Siri y Alexa (cuando los aires ya funcionen en Home Assistant)

- **Siri / Apple Casa:** agregá la integración **HomeKit Bridge** de Home Assistant y exponé solo las entidades de clima de los aires. Después vinculá el puente desde la app Casa. Para control remoto fuera de casa, Apple requiere un HomePod o Apple TV configurado como central de la casa.
- **Alexa:** la vía más simple es Home Assistant Cloud (Nabu Casa), vincular la cuenta de Alexa y exponer las entidades de clima. Es un servicio de suscripción. También existe una configuración manual de Alexa Smart Home, pero requiere configurar servicios de Amazon y es más compleja.

Primero confirmá que cada aire responda desde Home Assistant; luego exponelos a los asistentes de voz.

## 5. Si el equipo es un kit HPA-4911

El HPA-4911 es un kit físico con una base Wi-Fi y una unidad infrarroja, no simplemente el módulo Wi-Fi integrado del aire. Si reconocés una base enchufable y un emisor IR con pilas, seguí [`bgh_smart\docs\GUIA_BGH_SMART_CONTROL_KIT.md`](bgh_smart/docs/GUIA_BGH_SMART_CONTROL_KIT.md), que explica el reseteo, el enlace entre ambas unidades y la sincronización del control remoto. El script `bgh_sync.py` también se puede ejecutar desde la netbook en la misma red local, después de configurar el kit; Home Assistant permanece en la Raspberry Pi. **No apliques los pasos de reset del HPA-4911 a un aire con Wi-Fi integrado.**

## Referencias

- [README de la integración y aprovisionamiento Wi-Fi](bgh_smart/README.md)
- [Guía del kit HPA-4911](bgh_smart/docs/GUIA_BGH_SMART_CONTROL_KIT.md)
- [Repositorio upstream](https://github.com/firtman/bgh_smart)
