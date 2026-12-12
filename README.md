# toad-research

Herramienta interna de solo lectura para analizar el mercado de Mercado Libre Uruguay (MLU).

## Qué hace
- Lee categorías, tendencias de búsqueda, más vendidos y precios de MLU vía la API oficial de Mercado Libre.
- Calcula indicadores simples (precio medio, cantidad de vendedores, ventas) para decidir qué productos vender.

## Qué no hace
- No publica, modifica ni borra publicaciones.
- No accede a datos de compradores ni de otros vendedores más allá de la información pública del mercado.

## Uso
Uso interno de un solo vendedor con su propia cuenta. Permisos: solo lectura + `offline_access`.
