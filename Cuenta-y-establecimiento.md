> **Archivado.** El manual actual (v1.6) está en el [sitio](https://jaminsmoke.github.io/PersonalComander/manual/).

# Cuenta y establecimiento

> Este flujo está en desarrollo para v1.6. El APK público actual es v1.5.

## Cuenta del camarero

1. Abre **Ajustes**.
2. En **Cuenta de camarero**, introduce la URL de Identity.
3. Regístrate o inicia sesión.
4. Abre **Perfil** para revisar nombre, email, teléfono y avatar.

El perfil muestra una credencial QR. Puedes renovarla para generar una nueva o revocarla para invalidar la actual. Cerrar sesión desconecta el dispositivo; borrar la cuenta es una acción separada y requiere confirmación.

## Conectar un establecimiento

1. En **Ajustes**, abre **Establecimiento (Personal Bar)**.
2. Busca los Bares disponibles en la red local.
3. Selecciona el Bar del negocio y conecta la cuenta.
4. Comprueba el establecimiento y el estado de admisión.

El **establecimiento** es el negocio. Las **salas** son las zonas físicas del mapa: barra, interior, terraza, etc. No son cuentas ni servidores independientes.

## Qué cambia al conectar

- El mapa puede quedar en solo lectura porque pertenece al local.
- La carta puede quedar bloqueada para edición local.
- Las mesas mantienen su identidad de sala, por ejemplo `T3` para Terraza 3.
- Al enviar una comanda, Personal Comander actualiza primero el estado local y publica después una ronda a Personal Bar.

Si Personal Bar no responde, la comanda local permanece enviada y se muestra un aviso. La información no desaparece del tablet.

Para el contrato técnico de la ronda, consulta la [documentación del protocolo LAN](https://jaminsmoke.github.io/PersonalComander/sala-protocol/).
