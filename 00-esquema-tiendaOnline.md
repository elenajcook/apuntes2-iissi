# Esquema `tiendaOnline`

```
Usuarios(id PK, email UNIQUE, contraseña ≥8 chars, nombre)
Empleados(id PK, usuarioId → Usuarios ON DELETE CASCADE, salario)
Clientes(id PK, usuarioId → Usuarios ON DELETE CASCADE, direccionEnvio, codigoPostal, fechaNacimiento)
Pedidos(id PK, fechaRealizacion, fechaEnvio NULL=no enviado, direccionEntrega, comentarios,
        clienteId → Clientes ON DELETE RESTRICT, empleadoId NULL → Empleados ON DELETE SET NULL)
TiposProducto(id PK, nombre)              -- datos: 1 'Físicos', 2 'Digitales'
Productos(id PK, nombre, descripción, precio ≥0, tipoProductoId → TiposProducto, puedeVenderseAMenores BOOLEAN)
LineasPedido(id PK, pedidoId → Pedidos, productoId → Productos, unidades 1..100, precio ≥0,
             UNIQUE(pedidoId, productoId))
```

⚠️ La columna se llama `descripción` (con tilde) y `contraseña` (con ñ).

## Caminos de JOIN típicos

```sql
-- nombre del CLIENTE de un pedido
Pedidos p JOIN Clientes c ON p.clienteId = c.id JOIN Usuarios u ON c.usuarioId = u.id
-- nombre del EMPLEADO de un pedido (LEFT si pueden faltar empleados)
Pedidos p LEFT JOIN Empleados e ON p.empleadoId = e.id LEFT JOIN Usuarios ue ON e.usuarioId = ue.id
-- importe de un pedido
Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id      -- SUM(lp.precio * lp.unidades)
-- tipo de un producto
Productos pr JOIN TiposProducto tp ON pr.tipoProductoId = tp.id   -- tp.nombre = 'Físicos' / 'Digitales'
```

Para **cliente y empleado a la vez** hay que unir `Usuarios` dos veces con alias distintos (`uc`, `ue`).

## Conceptos del enunciado → SQL

| Enunciado | SQL |
|---|---|
| Pedido no enviado | `p.fechaEnvio IS NULL` |
| Importe de pedido / línea | `SUM(lp.precio * lp.unidades)` / `lp.precio * lp.unidades` |
| Edad del cliente | `TIMESTAMPDIFF(YEAR, c.fechaNacimiento, CURDATE())` |
| Menor de edad | `TIMESTAMPDIFF(YEAR, c.fechaNacimiento, CURDATE()) < 18` |
| Producto digital / físico | `tp.nombre = 'Digitales'` / `'Físicos'` (o `tipoProductoId = 2 / 1`) |
| Cliente más antiguo | `ORDER BY c.id ASC LIMIT 1` (o por id de usuario) |
