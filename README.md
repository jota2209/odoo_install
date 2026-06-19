# Taller de aplicación de ejercicio despliegue de contenedores. AA2-EV02
Tal como se indicó en los requerimientos (ver `docs/requerimientos.md`) se provee los recursos necesarios para ejecución de Odoo mediante `docker compose`, se incluye en este repositorio pantallazos de los resultados esperados (ver `/screenshots`)

## Requisitos de entorno
- Virtualización activada (Se hace en la BIOS)
- Habilitar WSL en windows
- Instalar Docker y Docker Desktop

## Uso
1. Clonar repositorio
```bash
git clone --depth 1 https://github.com/jota2209/odoo_install
```
2. Cambiar el nombre de `.env.example` a `.env` y definir las variables solicitadas
3. En la terminal de WSL ejecutar
```bash
docker compose up -d
```