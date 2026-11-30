# Auditoría de seguridad en redes Wi-Fi públicas

## 1. Introducción

El objetivo de esta práctica es analizar los riesgos de seguridad asociados al uso de redes Wi-Fi públicas, comprender las diferencias entre HTTP y HTTPS y estudiar cómo una VPN puede contribuir a proteger la información transmitida.

Para realizar el análisis se utilizó **Wireshark**, una herramienta de captura y análisis de tráfico de red. Se realizaron pruebas de navegación hacia un sitio web que permite conexiones HTTP sin cifrado, primero sin utilizar una VPN y posteriormente con Proton VPN.

El propósito fue observar qué información puede visualizarse en cada situación y comparar el comportamiento del tráfico de red.

## 2. Herramientas utilizadas

- **Wireshark:** captura y análisis de paquetes de red.
- **Proton VPN:** servicio VPN utilizado durante la segunda parte de la práctica.
- **WireGuard:** protocolo VPN seleccionado para realizar una captura adicional.
- **NeverSSL:** sitio web utilizado para generar tráfico HTTP sin cifrado.

Sitio analizado: http://neverssl.com

## 3. Primera prueba: conexión sin VPN

Se inició una captura de tráfico en la interfaz Ethernet de la máquina virtual, manteniendo la VPN desactivada.

Luego se accedió a `http://neverssl.com` y se utilizó el filtro `http` en Wireshark para identificar las solicitudes realizadas.

Se encontró una solicitud HTTP con los siguientes datos:

| Elemento | Resultado observado |
|---|---|
| Host | neverssl.com |
| Protocolo | HTTP |
| Método HTTP | GET |
| Recurso solicitado | / |
| Respuesta del servidor | HTTP 200 OK |

Mediante la función **Follow a TCP Stream** fue posible observar la comunicación en texto legible.

También se identificaron encabezados HTTP adicionales, entre ellos:

- `Host`: identifica el servidor solicitado.
- `User-Agent`: proporciona información sobre el navegador utilizado.
- `Accept`: indica los tipos de contenido que acepta el navegador.
- `Accept-Encoding`: indica los métodos de compresión admitidos.
- `Accept-Language`: indica los idiomas preferidos.
- `Connection`: proporciona información sobre la administración de la conexión.

La respuesta del servidor incluyó el estado `HTTP/1.1 200 OK`, que indica que la solicitud fue procesada correctamente.

**Resultado:** al no existir cifrado HTTPS, la solicitud y sus encabezados pudieron observarse directamente en la captura de red.

## 4. Segunda prueba: conexión con Proton VPN

Posteriormente se activó Proton VPN y se repitió el procedimiento de captura utilizando Wireshark.

Durante esta prueba se analizaron dos interfaces de red:

### 4.1. Interfaz ProTUN

Al utilizar el filtro `http` sobre la interfaz ProTUN, se encontraron solicitudes HTTP.

Una de las solicitudes observadas fue:

| Elemento | Resultado observado |
|---|---|
| Host | neverssl.com |
| Protocolo | HTTP |
| Método HTTP | GET |
| Recurso solicitado | /online |

Mediante **Follow a TCP Stream** también fue posible observar la solicitud y sus encabezados.

Esto ocurre porque la interfaz virtual permite observar el tráfico interior antes de que sea encapsulado y cifrado para su transporte mediante la VPN.

Por lo tanto, encontrar paquetes HTTP en ProTUN no significa que la VPN haya fallado.

### 4.2. Interfaz Ethernet

Con Proton VPN conectado, se realizó otra captura sobre Ethernet.

Al aplicar el filtro `http`, no se encontraron solicitudes HTTP legibles en esta interfaz.

Al retirar el filtro fue posible observar tráfico de red. Posteriormente, se seleccionó WireGuard como protocolo de conexión de Proton VPN y se identificaron paquetes UDP en la captura.

WireGuard utiliza UDP como protocolo de transporte para establecer el túnel VPN.

**Resultado:** en Ethernet se observó el tráfico exterior de la conexión VPN, sin poder identificar directamente las solicitudes HTTP interiores mediante el filtro utilizado.

## 5. Comparación de resultados

| Característica | Sin VPN | Con VPN |
|---|---|---|
| Interfaz analizada | Ethernet | ProTUN y Ethernet |
| Solicitudes HTTP visibles | Sí | Sí en ProTUN |
| Solicitudes HTTP visibles en Ethernet | Sí | No se encontraron |
| Tráfico UDP del túnel WireGuard | No corresponde a esta prueba | Sí, observado |
| Contenido HTTP directamente visible en Ethernet | Sí | No |

La comparación permite observar cómo cambia la visibilidad del tráfico de red al utilizar una VPN.

En la primera prueba, las solicitudes HTTP pudieron visualizarse directamente desde Ethernet.

En la segunda prueba, las solicitudes continuaron siendo observables desde ProTUN, pero no desde Ethernet. Esto es coherente con el funcionamiento de una VPN: el tráfico interior se encapsula y cifra antes de ser transportado por la interfaz de red exterior.

## 6. Riesgos encontrados al utilizar HTTP en redes Wi-Fi públicas

La navegación mediante HTTP en una red Wi-Fi pública presenta distintos riesgos de seguridad:

- **Intercepción de datos:** un atacante con acceso al tráfico de red podría capturar y analizar información transmitida sin cifrado.
- **Ataques Man-in-the-Middle:** un atacante podría posicionarse entre el usuario y el destino de la comunicación para interceptar o modificar información.
- **Exposición de información:** las direcciones solicitadas, los encabezados HTTP y otros datos pueden quedar visibles.
- **Manipulación del tráfico:** un atacante podría modificar respuestas o intentar redirigir al usuario hacia sitios maliciosos.

HTTPS reduce considerablemente estos riesgos porque cifra la comunicación entre el navegador y el servidor, protegiendo la confidencialidad e integridad de los datos transmitidos.

## 7. ¿Cómo ayuda una VPN?

Una VPN protege el tráfico de red mediante la creación de un túnel cifrado entre el dispositivo del usuario y el servidor VPN.

Sus principales funciones son:

- **Cifrado:** transforma la información transmitida dentro del túnel en datos que no pueden interpretarse directamente sin las claves correspondientes.
- **Encapsulamiento:** los paquetes originales se introducen dentro de otros paquetes para transportarlos mediante el túnel VPN.
- **Túnel VPN:** establece una conexión protegida entre el dispositivo y el servidor VPN, evitando que otros usuarios de la red local puedan inspeccionar directamente el contenido interior.
- **Privacidad:** oculta el tráfico original frente a otros dispositivos de la red local, aunque el proveedor VPN sigue siendo un intermediario de confianza.

En esta práctica, al utilizar WireGuard, se observaron paquetes UDP en Ethernet. El tráfico HTTP interior dejó de ser directamente visible en esa interfaz porque estaba transportándose mediante el túnel VPN.

Es importante destacar que una VPN no convierte una conexión HTTP en HTTPS. El tráfico HTTP puede seguir siendo visible al llegar al servidor VPN o al salir del túnel si no utiliza cifrado HTTPS.

Por lo tanto, una VPN complementa la seguridad de la conexión, pero no reemplaza HTTPS ni garantiza protección absoluta frente a todas las amenazas.

## 8. Las 3 reglas de oro para utilizar redes Wi-Fi públicas

1. **Evitar operaciones sensibles:** no acceder a cuentas bancarias ni realizar operaciones importantes mediante redes públicas que no sean de confianza.
2. **Utilizar conexiones seguras:** comprobar que los sitios web utilicen HTTPS y, cuando sea necesario, utilizar una VPN confiable.
3. **Desconfiar de redes desconocidas:** verificar el nombre de la red con el establecimiento, evitar conectarse a puntos de acceso sospechosos y desactivar la conexión automática a redes públicas.

## 9. Conclusión

Mediante esta práctica fue posible comprobar cómo una comunicación HTTP sin cifrado puede ser inspeccionada utilizando herramientas de análisis de tráfico como Wireshark.

La comparación entre las capturas realizadas sin VPN y con Proton VPN permitió observar las diferencias entre el tráfico interior y el tráfico exterior de una conexión protegida.

También se pudo identificar el uso de UDP al utilizar WireGuard y comprender cómo el cifrado y el encapsulamiento contribuyen a proteger la información durante su transporte por redes públicas.

Finalmente, se concluye que utilizar HTTPS y una VPN confiable, junto con hábitos seguros de navegación, permite reducir considerablemente los riesgos asociados al uso de redes Wi-Fi públicas.

## 10. Evidencias

### Prueba sin VPN

Capturas de tráfico realizada con la VPN desactivada.
- [TCP Stream sin VPN](captura-sin-vpn-reducido.pcapng) 
- ![TCP Stream sin VPN](3-get-no-vpn-follow-stream.png): evidencia de la solicitud HTTP y sus encabezados.
- ![GET Stream sin VPN](1-get-no-vpn-follow.png)
- ![GET Sin VPN](2-get-no-vpn.png)

### Prueba con VPN

Capturas de tráfico realizadas con la VPN Activada

- [TCP Stream con VPN](captura-con-vpn.pcapng) : captura realizada sobre la interfaz ProTUN.
- ![TCP Stream sin VPN](4-get-con-vpn-follow-stream.png): evidencia de la solicitud HTTP y sus encabezados.


