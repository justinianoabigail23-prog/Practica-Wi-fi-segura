# Seguridad en el aire: cómo sobrevivir a una Wi-Fi pública


## Introducción
Existe una falsa percepción de seguridad en torno a las redes Wi-Fi públicas: muchos usuarios asumen que por contar con una contraseña de acceso o por no descargar archivos ejecutables, su navegación es completamente segura. Sin embargo, el medio inalámbrico transmite los datos a través del aire, lo que expone la comunicación a diversos vectores de ataque.
El objetivo de esta auditoría es analizar técnicamente los riesgos asociados a la navegación mediante protocolos no cifrados (HTTP) en entornos de red no confiables. A través de este reporte, se examinan amenazas como la intercepción de paquetes (**Sniffing**), ataques de intermediario (**Man-in-the-Middle o MitM**) y puntos de acceso falsos (**Evil Twin**). Finalmente, se documentan las evidencias obtenidas mediante herramientas de inspección web y se evalúa el rol de una **VPN** junto con buenas prácticas esenciales para mitigar estas vulnerabilidades.

## 1. Exploración técnica: 

Sitio analizado y procedimiento 

* **Sitio web:** `http://neverssl.com`
* **Herramienta utilizada:** Herramienta desarrolladora del navegador (Devtools - Fn F12 / Network) 

Procedimiento.¿Qué hice?:Ingresé al sitio web `http://neverssl.com`, abrí las DevTools mediante 'Fn F12', me posicioné en la pestaña **Network (Red)**, recargué la página y seleccioné la primera petición para auditar los encabezados y la respuesta en texto claro.

## 2. Análisis: Parámetros expuestos sin cifrado

A través de la inspección de red, se identificaron los siguientes parámetros expuestos sin cifrado:

* **URL:** Silversplendidcoolmelody.neverssl.com/online/
* **Protocolo:** http:// (Sin cifrado/Puerto 80)
* **Método:** GET 
* **Host:** Silversplendidcoolmelody.neverssl.com
* **User agent:** Mozilla/5.0(Windows NT 10.0;win64;x64)
* **Content-Type:** `text/html; charset=utf-8` (indica que el contenido transferido es código HTML sin cifrar).
* **Cuerpo de la respuesta (Response / HTML):** Código fuente de la página recibido en texto plano, visible directamente en la pestaña Response de DevTools.

### Evidencia visual

#### 1. Encabezados de la petición (Headers)
![Encabezados de la petición](Captura-devtools.headers.png)

#### 2. Respuesta en texto plano (Response)
![Cuerpo de la respuesta](Captura-devtools.response.png)

## 3. Riesgos identificados(Amenazas en Wi-fi pública)

Navegar a través de conexiones no cifradas (HTTP) en redes públicas expone al usuario a diversos vectores de ataque:
 
### 1. Sniffing (Intercepción y captura de paquetes)
* **Descripción técnica:** Al transmitirse los datos por el medio inalámbrico sin cifrado, cualquier dispositivo conectado a la misma red puede poner su tarjeta de red en modo promiscuo y utilizar analizadores de protocolos (como Wireshark) para capturar los paquetes en tránsito.
* **Impacto en el usuario:** El atacante puede visualizar en texto plano credenciales, mensajes, cookies de sesión e historial de navegación.

### 2. Man-in-the-middle - MitM (Ataque de intermediario)
* **Descripción técnica:** El atacante se interpone activamente entre la víctima y el router o servidor de destino (por ejemplo, mediante técnicas de envenenamiento ARP o *ARP Spoofing*).
* **Impacto en el usuario:** Toda la información pasa primero por el atacante, quien no solo puede interceptar y leer los datos sensibles, sino también alterarlos en tiempo real (por ejemplo, inyectar código malicioso o modificar respuestas del servidor).

### 3. Evil Twin (Gemelo malvado / Punto de acceso falso)
* **Descripción técnica:** El atacante despliega un punto de acceso Wi-Fi falso clonando el identificador (SSID) de una red legítima y conocida (como "Wi-Fi Aeropuerto" o "Café_Gratis"), frecuentemente con una señal más potente para forzar la conexión automática de los dispositivos.
* **Impacto en el usuario:** La víctima cree estar conectada a la red oficial, pero todo su tráfico de red fluye a través de la infraestructura controlada por el atacante, facilitando ataques de captura de credenciales y redirecciones a sitios clonados (*phishing*).

---

## 4. Rol de la VPN y mitigaciones técnicas

### ¿Cómo protege una VPN en redes públicas?
Una **VPN (Virtual Private Network / Red Privada Virtual)** establece un túnel cifrado de comunicación entre el dispositivo del usuario y el servidor VPN de destino.

* **Cifrado de extremo a extremo en la red local:** Aunque el usuario navegue en un sitio HTTP o esté conectado a una Wi-Fi abierta, todo el tráfico inalámbrico viaja completamente cifrado (mediante protocolos como OpenVPN o WireGuard).
* **Neutralización de ataques locales:** Un atacante que realice *Sniffing*, *MitM* o controle un *Evil Twin* solo observará paquetes cifrados ininteligibles, sin poder leer URLs, contenido web, cookies ni credenciales.
* **Ocultamiento de la IP real:** El servidor de destino ve la dirección IP del servidor VPN, no la IP asignada por la red pública.

### Comparativa: Tráfico sin VPN vs. Tráfico con VPN 

* **Sin VPN (Tráfico expuesto):** Cualquier atacante en la red inalámbrica puede capturar los paquetes HTTP y leer headers, URLs y contenido en texto claro (como se demostró en la Sección 2).
* **Con VPN (Túnel cifrado):** El tráfico viaja encapsulado mediante protocolos como OpenVPN/WireGuard. Un atacante en la red Wi-Fi solo observa paquetes cifrados dirigidos a la IP del servidor VPN, sin acceso al contenido ni a los destinos reales.

#### Evidencia con VPN activa 

#### 1. Modificación de Request URL y Accept-Encoding
![Request URL modificada; Accept ecoding modificada](Captura.Url-Accept-encoding.png)

#### 2. Modificación de Host
![Host modificado](Captura-Modific.Host.png)

### VPN vs. Modo Incógnito / Navegación Privada
Es fundamental no confundir estas dos herramientas:

| Característica | Modo Incógnito (Navegador) | VPN (Red Privada Virtual) |
| :--- | :--- | :--- |
| **Protección local en el equipo** | No guarda historial, cookies ni datos de formularios en el dispositivo al cerrar la ventana. | No borra el historial local del navegador por sí sola. |
| **Cifrado del tráfico de red** | **No cifra la conexión.** El tráfico sigue expuesto a sniffers en la red local. | **Cifra todo el tráfico de red** saliente del dispositivo. |
| **Protección frente a Wi-Fi pública** | Nula frente a atacantes en la red o proveedores de internet. | Alta: protege contra intercepción local, MitM y Evil Twin. |

### Buenas prácticas de seguridad para el usuario
Para mitigar al máximo los riesgos en redes públicas, se deben implementar las siguientes medidas:
1. **Priorizar HTTPS:** Verificar siempre la presencia del protocolo seguro y certificados válidos (o utilizar extensiones como *HTTPS Everywhere*).
2. **Utilizar siempre una VPN confiable:** Activarla antes de transmitir cualquier información o iniciar sesión en redes abiertas.
3. **Desactivar la conexión automática:** Configurar los dispositivos para que no se conecten automáticamente a redes Wi-Fi abiertas o recordadas.
4. **Autenticación de Dos Factores (2FA):** Habilitar 2FA en todas las cuentas críticas para evitar accesos no autorizados en caso de filtración de credenciales.
5. **Evitar transacciones sensibles:** No realizar operaciones bancarias ni ingresar claves críticas desde redes públicas sin una capa adicional de protección.

---
## 5. Las 3 Reglas de Oro para navegar en Wi-Fi pública

1. **Regla 1: Usar siempre una VPN activa antes de navegar**  
   Establecer un túnel cifrado en redes abiertas para evitar que terceros capturen o lean el tráfico mediante técnicas de *Sniffing* o *MitM*.

2. **Regla 2: Exigir HTTPS en todo momento y no ignorar advertencias**  
   Verificar que la conexión utilice certificados TLS válidos y nunca introducir datos confidenciales en sitios HTTP o con alertas de seguridad.

3. **Regla 3: Desactivar la conexión automática y evitar transacciones críticas**  
   Prevenir ataques de *Evil Twin* desactivando la conexión automática a redes conocidas y realizar operaciones sensibles únicamente sobre redes móviles privadas (datos celulares).








