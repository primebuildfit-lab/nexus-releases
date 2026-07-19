# Nexus — canal de distribución

Este repositorio **no contiene código fuente**. Solo aloja los instaladores
firmados de Nexus (Platform Nexus) y el manifiesto `latest.json` que consultan
las instalaciones para actualizarse automáticamente.

El canal usa una **etiqueta fija**: `nexus-latest`. Cada versión sobrescribe esa
misma release, de modo que el endpoint de actualización nunca cambia y no puede
verse desviado por releases de otras aplicaciones.

Endpoint: `https://github.com/primebuildfit-lab/nexus-releases/releases/download/nexus-latest/latest.json`

Los paquetes van firmados con minisign; una instalación rechaza cualquier
actualización cuya firma no corresponda a la clave pública que lleva incrustada.