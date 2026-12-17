# DML · INSERT, UPDATE, DELETE

## INSERT

```sql
INSERT INTO Tabla (col1, col2, col3) VALUES
    (1, 'texto', '2025-10-23'),        -- fechas 'AAAA-MM-DD'
    (2, 'otro',  NULL);                -- sin dato ⇒ NULL
-- No se pone id (AUTO_INCREMENT). Los ids generados van 1, 2, 3... en orden.

-- Insertar a partir de una consulta
INSERT INTO Tabla (a, b) SELECT x, y FROM Otra WHERE ...;

-- Porcentajes: 10% ⇒ 0.10 ; fecha de hoy ⇒ CURDATE()
```

Orden: primero las tablas "padre" (las referenciadas por FK), luego las "hijas".

## UPDATE

```sql
UPDATE Productos SET precio = 19.99 WHERE id = 3;
UPDATE Productos SET precio = precio * 0.8 WHERE tipoProductoId = 2;  -- −20 %
UPDATE Pedidos SET fechaEnvio = CURDATE(), empleadoId = 1 WHERE id = 2;

-- UPDATE con JOIN (actualizar líneas de pedidos no enviados)
UPDATE LineasPedido lp
JOIN Pedidos p ON lp.pedidoId = p.id
SET lp.precio = 10
WHERE lp.productoId = 1 AND p.fechaEnvio IS NULL;

-- Equivalente con subconsulta
UPDATE LineasPedido SET precio = 10
WHERE productoId = 1 AND pedidoId IN (SELECT id FROM Pedidos WHERE fechaEnvio IS NULL);
```

⚠️ **Siempre con `WHERE`** (sin él cambia todas las filas).

## DELETE

```sql
DELETE FROM LineasPedido WHERE pedidoId = 5;   -- primero hijas
DELETE FROM Pedidos WHERE id = 5;              -- luego padre
```

- `ON DELETE CASCADE` borra las hijas solo; `RESTRICT` da error si hay hijas; `SET NULL` deja la FK a NULL.
- Vaciar todo para repetir pruebas:
```sql
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE LineasPedido; TRUNCATE TABLE Pedidos;   -- etc.
SET FOREIGN_KEY_CHECKS = 1;
```
