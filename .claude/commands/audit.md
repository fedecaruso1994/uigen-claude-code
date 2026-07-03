Tu objetivo es identificar dependencias vulnerables en este proyecto.

Haz lo siguiente:
1. Corre `npm audit` para buscar paquetes vulnerables instalados en este proyecto.
2. Resumí las vulnerabilidades encontradas (paquete, severidad, versión afectada y corregida).
3. NO corras `npm audit fix` — según CLAUDE.md, rompe la app al instalar versiones incompatibles. Si hay una corrección segura, proponé el cambio puntual (por ejemplo, actualizar una versión específica en package.json) y pedí confirmación antes de aplicarlo.
4. Si se aplica algún cambio, corré los tests para verificar que no se haya roto nada.
