# DHCPv6_Spoofing
Realizacion de un ataque de red DHCPv6 Spoof (MITM6_ATTACK)

Ataque de Relevo NTLM mediante Suplantación de DHCPv6.
El ataque aprovecha que los sistemas Windows modernos buscan configuraciones IPv6 por defecto, incluso si la red funciona principalmente en IPv4. Utilizando la herramienta mitm6, el atacante se posiciona como el servidor DNS primario de la víctima. Cuando la víctima intenta autenticarse en la red, sus credenciales (hashes NTLMv2) son interceptadas y enviadas automáticamente (Relay) hacia el Controlador de Dominio a través del protocolo LDAP.

Herramientas utilizadas : 
  -Maquinas virtuales Virtual Box
  -Kali Linux (atacante) : Mitm6 y ntlrealayx
  -Windows 10 Pro(Victima) : Equipo unido al dominio del servidor y con IPv6 activado
  -Windows Server 22(Objetivo) : Controlador del dominio

Configuracion de red : 
Las maquinas virtuales deben estar conectadas por medio de un adaptador puente ()

Proceso de configuracion : 
El primer paso es tener todas las maquinas instaladas, luego vendiran los siguientes pasos : 
  - Crear el dominio en Windows server
  - Crear un nuevo usuario en Windows server
  - En windows 10, se debe conectar al dominio creado en el server
  - Insertar el usuario creado en el servidor
  - En kali debemos de instalar(Si no estan instaladas) las herramientas mitm6 y ntlmrelayx
  - En kali debemos de detenr el servicio smdb

Proceso del ataque : 
  - Fase de engaño : Con mitm6 Kali se está haciendo pasar por el servidor DNS de la red mediante anuncios DHCPv6.
  - Fase de intercepcion : Windows 10 intentando navegar o buscando el archivo wpad.dat. En la terminal de Kali, se verán las peticione
  - Fase de relay : Usando la herramienta ntlmrelayx. En lugar de guardar el hash, lo estamos reenviando en tiempo real al Servidor vía LDAP.
  - Exito : Cuando la herramienta ntlmrealyx muestre el mensaje de SUCCEED y ver como se ha extraido informacion del dominio con los ficheros looteados.

Mitigacion
Para evitar que estos nos pueda pasar lo que podemos hacer es lo siguiente : 
  -Activar LDAP Signing y Channel Binding: Es la defensa número uno. Obliga al servidor a verificar que la conexión LDAP no ha sido interceptada ni reenviada.
  - Deshactivar DHCPv6 si no se usa
  - Habilitar SMB Signing (Firma SMB):
  - Reealizar DHCPv6 snooping

Enlace del video de demostracion : 
https://youtu.be/3kGR0HbCHzU
