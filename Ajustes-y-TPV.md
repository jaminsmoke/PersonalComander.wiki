> **Archivado.** El manual actual (v1.6) está en el [sitio](https://jaminsmoke.github.io/PersonalComander/manual/).

# Ajustes y TPV

## Cuenta del camarero

Desde **Ajustes** puedes entrar o registrarte en Identity. Después, **Perfil** permite revisar tus datos, foto y credencial QR. El QR se puede renovar o revocar; cerrar sesión no elimina la cuenta.

## Establecimiento y Personal Bar

En la sección **Establecimiento (Personal Bar)** busca el Bar del local y conéctalo por la red local. El establecimiento es el negocio; las salas son las zonas del mapa.

La conexión de establecimiento, el perfil QR y el envío de rondas pertenecen a v1.6 en desarrollo. La release pública v1.5 sigue funcionando en modo Local.

## Sincronización con TPV

Personal Comander puede importar el catálogo de tu TPV por la **red local**:

1. Ve a **Ajustes**.
2. Selecciona el programa de gestión y usa **Buscar en red**, o configura la **IP del servidor TPV** (y el puerto si procede).
3. Revisa la vista previa de productos nuevos y actualizados.
4. Pulsa sincronizar para descargar y aplicar el catálogo.

> ⚠️ El tráfico LAN no va cifrado: usa solo redes de confianza.

## Copias de seguridad

- **Exportar**: guarda toda la base de datos (mesas, productos, pedidos) en un fichero JSON.
- **Importar**: restaura el estado desde un fichero de backup.

Recomendado: exporta una copia antes de grandes cambios de menú o al cambiar de dispositivo.

El TPV y Personal Bar son canales distintos: el TPV entrega el catálogo de productos y Personal Bar recibe rondas de comandas.
