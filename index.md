# Política de privacidad de AgainstApp

Última actualización: 10/12/2026 (primera versión para Google Play)

## En una frase

AgainstApp revisa tus apps dentro de tu teléfono. En esta primera versión no está configurado el envío de validaciones al equipo. Puedes compartir voluntariamente un reporte con una persona de confianza. El visor de
conexiones hace pasar el tráfico de una app por AgainstApp para mostrarte con quién habla,
pero ese tráfico sigue hacia su destino normal y nunca llega a nosotros.

## Qué información usa la app

| Información | Para qué | Dónde se procesa | ¿Sale del teléfono? |
|---|---|---|---|
| Lista de apps instaladas y sus archivos de instalación | Detectar apps que se esconden o actúan por su cuenta | En tu teléfono. El resultado del análisis se guarda **cifrado** (AES-256, llave en el chip) | No |
| Historial reciente de qué app estuvo en pantalla (solo si activas "Acceso a uso") | Detectar apps que aparecen sin que las abras | En tu teléfono | No |
| Cuántos datos usó cada app, según la contabilidad de Android (solo con "Acceso a uso") | Mostrar qué apps envían datos en segundo plano | En tu teléfono | No |
| Apps que marcas como "de confianza" y alertas ya mostradas, con su fecha | No repetirte avisos y enseñarte el historial de alertas | En tu teléfono | No |
| Apps a las que les cortaste internet y la que estás observando | Mantener esa decisión aunque cierres la app | En tu teléfono, **cifrado** | No |
| Conexiones de la app que observas: servidor, IP, puerto, protocolo, bytes y horas | Mostrártelo mientras el visor está puesto | En tu teléfono, **solo en memoria**. Se borra al detener el visor, salvo que elijas guardarlo (ver más abajo) | No, salvo que tú compartas el archivo |
| De las conexiones **sin cifrar** de esa app: método, ruta, código de respuesta y cabeceras | Mostrarte qué pide la app cuando no cifra | Solo en memoria. **No** se incluye en el archivo guardado | No |
| Batería, temperatura y uso de CPU durante la observación | Enseñarte lo que cuesta observar | En tu teléfono | No, salvo en el archivo que tú guardes |

El contenido cifrado de las conexiones no se lee nunca: del primer mensaje solo se toma el
nombre del servidor. De las conexiones sin cifrar se leen la línea de petición y las
cabeceras. El valor de las cabeceras con credenciales (`Cookie`, `Authorization`) se muestra
tapado hasta que lo tocas.

## El visor de conexiones

Es una función opcional que activas tú desde el detalle de una app, con «Ver a dónde se
conecta».

**Cómo funciona.** AgainstApp usa la función de VPN de Android (`VpnService`) **dentro de tu
teléfono**. No hay ningún servidor VPN nuestro. Solo entra al túnel la app que eliges observar:

- Cada conexión de esa app se reenvía **sin modificar** al servidor al que iba, y la respuesta
  vuelve a la app.
- El tráfico de tus demás apps no pasa por AgainstApp.
- Android te pide permiso la primera vez y muestra el ícono de llave mientras el túnel está
  activo.
- Android solo permite una VPN a la vez: si tienes otra puesta, se desconecta.

**Cortar internet a una app** usa el mismo túnel, pero el tráfico de las apps bloqueadas no
se reenvía a ninguna parte: se descarta.

**Guardar el registro.** Al tocar «Dejar de observar» puedes elegir **Detener y guardar**. El
selector de archivos de Android te deja escoger la carpeta y el nombre. El archivo CSV contiene
la app observada, el intervalo, los totales, las conexiones retenidas (servidor, IP, puertos,
protocolo, bytes y horas) y el costo de la sesión. No contiene rutas ni cabeceras HTTP. Una vez
guardado, el archivo es tuyo: AgainstApp no lo envía a nadie y no lo borra. Si lo compartes,
quien lo reciba verá con qué servidores habló esa app.

**Lo que el visor no ve.** Las consultas DNS que hace el sistema en nombre de la app, el DNS
cifrado, el contenido de las conexiones cifradas y, en las conexiones que van directas a una
IP, el nombre del servidor.

## Validar con el equipo

Esta función no está configurada en la primera versión. Si se habilita en una versión futura, se actualizará esta política antes de activarla.

## Acciones que abren otras apps

- **Ver en Play Store** abre la ficha de la app en Google Play.
- **Buscar en la web** abre tu navegador con una búsqueda del nombre del paquete.
- **Pedir ayuda a alguien** prepara un texto con los datos de **una** app (nombre, paquete,
  versión, motivos y huellas técnicas) y abre la hoja de compartir de Android. Tú eliges la
  app y el destinatario, y puedes leer el texto antes de enviarlo. No incluye tus otras apps
  ni datos personales.

En todos los casos la conexión la realiza esa otra aplicación, solo cuando tocas el botón, y se
rige por la política de privacidad de esa aplicación.

## Permisos

| Permiso | Uso |
|---|---|
| Ver todas las apps instaladas | Función principal de la app |
| Acceso a uso (opcional) | Saber qué app apareció en pantalla y cuántos datos usó cada una |
| VPN (opcional, la concedes en un diálogo de Android) | Cortar internet a las apps que elijas y observar a dónde se conecta una app |
| Solicitar desinstalación | Abrir el diálogo de Android; tú confirmas |
| Cerrar procesos en segundo plano | Detener una app señalada cuando lo pides |
| Ocultar ventanas superpuestas | Evitar que otra app tape las pantallas de AgainstApp |
| Notificaciones (opcional) | Avisarte de hallazgos nuevos |
| Servicio en primer plano y arranque al encender | Vigilar las instalaciones nuevas al momento, también tras reiniciar |
| Ignorar optimización de batería (opcional) | Que Android no detenga el vigilante |
| Internet | Para reenviar a su destino el tráfico de la app que decides observar |

Puedes retirar cualquier permiso desde los Ajustes de tu teléfono.

## Conservación y eliminación

Todo lo que guarda la app (preferencias, historial de alertas, análisis, listas) vive solo en
tu teléfono y está excluido de las copias de seguridad y de las transferencias entre
dispositivos. Al desinstalar AgainstApp se elimina por completo. Los archivos CSV que guardaste
con el visor están en la carpeta que elegiste y no se borran al desinstalar: son tuyos.

## Menores

La app está dirigida a adultos.

## Cambios

Si una versión futura cambia este comportamiento, se actualizará esta política y se avisará
dentro de la app antes de activar la función.

## Contacto

AgainstApp — e.a.t.r.live@gmail.com

