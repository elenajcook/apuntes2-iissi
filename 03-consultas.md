# Ej. 2 · Consultas (DQL)

## Orden de las cláusulas

```sql
SELECT [DISTINCT] columnas, AGREGADOS AS alias
FROM T1 a
[LEFT] JOIN T2 b ON b.aId = a.id
WHERE condiciones_de_fila            -- antes de agrupar (sin agregados)
GROUP BY a.id, a.nombre              -- todo lo no agregado del SELECT
HAVING condiciones_de_grupo          -- con agregados: SUM(...) > 500
ORDER BY alias DESC
LIMIT 5;
```

Método: 1) qué tablas necesito y el camino de JOIN · 2) filtros · 3) ¿"por cada X"? ⇒ `GROUP BY X` · 4) orden/límite.

## Agregados

`COUNT(*)` filas · `COUNT(col)` no nulos · `COUNT(DISTINCT p.id)` pedidos sin repetir · `SUM` · `AVG` · `MIN` · `MAX` · `ROUND(x, 2)` · `COALESCE(SUM(...), 0)` convierte NULL en 0.

⚠️ Tras `JOIN LineasPedido`, cada pedido sale una vez **por línea** ⇒ para contar pedidos usa `COUNT(DISTINCT p.id)`.

## JOIN vs LEFT JOIN

- `JOIN`: solo filas con pareja.
- `LEFT JOIN`: todas las de la izquierda aunque no tengan pareja (columnas de la derecha a NULL).
- "**También deben aparecer** los X que no tengan ..." ⇒ partir de X con `LEFT JOIN`, y **los filtros de la tabla derecha van en el `ON`**, no en el `WHERE`.

```sql
-- Productos que nunca se han vendido (anti‑join)
SELECT pr.id, pr.nombre
FROM Productos pr LEFT JOIN LineasPedido lp ON lp.productoId = pr.id
WHERE lp.id IS NULL;

-- Nº de promociones por producto, incluidos los que tienen 0
SELECT pr.id, pr.nombre, COUNT(pm.id) AS numPromociones
FROM Productos pr LEFT JOIN Promociones pm ON pm.productoId = pr.id
GROUP BY pr.id, pr.nombre
ORDER BY numPromociones DESC;
```

## Subconsultas

```sql
-- NOT IN: productos no pedidos por menores
SELECT pr.id, pr.nombre FROM Productos pr
WHERE pr.id NOT IN (
    SELECT lp.productoId FROM LineasPedido lp
    JOIN Pedidos p ON lp.pedidoId = p.id JOIN Clientes c ON p.clienteId = c.id
    WHERE TIMESTAMPDIFF(YEAR, c.fechaNacimiento, CURDATE()) < 18);

-- NOT EXISTS (correlacionada): clientes sin pedidos
SELECT c.id FROM Clientes c
WHERE NOT EXISTS (SELECT * FROM Pedidos p WHERE p.clienteId = c.id);

-- Tabla derivada (subconsulta en FROM): siempre con alias
SELECT AVG(t.total) FROM (
    SELECT SUM(lp.precio * lp.unidades) AS total
    FROM LineasPedido lp GROUP BY lp.pedidoId) AS t;

-- El/los máximo(s) con empates
SELECT p.id, SUM(lp.precio * lp.unidades) AS total
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
GROUP BY p.id
HAVING total = (SELECT MAX(t.total) FROM (
    SELECT SUM(precio * unidades) AS total FROM LineasPedido GROUP BY pedidoId) AS t);

-- Top 1 sin empates
... ORDER BY total DESC LIMIT 1;
```

## Fechas (MariaDB)

| Necesito | SQL |
|---|---|
| hoy / ahora | `CURDATE()` / `NOW()` |
| este año | `YEAR(f) = YEAR(CURDATE())` |
| este mes | `YEAR(f) = YEAR(CURDATE()) AND MONTH(f) = MONTH(CURDATE())` |
| mes anterior | `YEAR(f) = YEAR(CURDATE() - INTERVAL 1 MONTH) AND MONTH(f) = MONTH(CURDATE() - INTERVAL 1 MONTH)` |
| último año / 30 días | `f >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)` / `INTERVAL 30 DAY` |
| hace más de 7 días | `f < DATE_SUB(CURDATE(), INTERVAL 7 DAY)` o `DATEDIFF(CURDATE(), f) > 7` |
| días entre dos fechas | `DATEDIFF(fin, inicio)` = `TIMESTAMPDIFF(DAY, inicio, fin)` |
| edad | `TIMESTAMPDIFF(YEAR, fechaNacimiento, CURDATE())` |
| entre fechas (incl.) | `CURDATE() BETWEEN fechaInicio AND fechaFin` |
| hasta ayer | `f < CURDATE()` |
| año‑mes | `DATE_FORMAT(f, '%Y-%m')` |
| sumar días | `DATE_ADD(f, INTERVAL 1 DAY)` |

⚠️ `MONTH(CURDATE()) - 1` falla en enero ⇒ usa `CURDATE() - INTERVAL 1 MONTH`.

## Otras utilidades

`LIKE 'Smart%'` · `IN ('a','b')` · `BETWEEN 1 AND 5` · `IS NULL` / `IS NOT NULL` · `<>` distinto ·
`CASE WHEN cond THEN x ELSE y END` · `IF(cond, x, y)` · `CONCAT(a, ' ', b)` ·
`SUM(CASE WHEN cond THEN lp.unidades ELSE 0 END)` (suma condicional).

## Consultas tipo de examen (probadas)

```sql
-- Precio al que se vendieron los productos digitales (Modelo A 2.1)
SELECT pr.nombre, tp.nombre AS tipo, lp.precio
FROM LineasPedido lp
JOIN Productos pr ON lp.productoId = pr.id
JOIN TiposProducto tp ON pr.tipoProductoId = tp.id
WHERE tp.nombre = 'Digitales';

-- Por empleado: nº de pedidos > 500 € de este año e importe; también empleados sin pedidos (Modelo A 2.2)
SELECT u.nombre, COUNT(t.pedidoId) AS numPedidos, COALESCE(SUM(t.importe), 0) AS importeTotal
FROM Empleados e
JOIN Usuarios u ON e.usuarioId = u.id
LEFT JOIN (
    SELECT p.id AS pedidoId, p.empleadoId, SUM(lp.precio * lp.unidades) AS importe
    FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
    WHERE YEAR(p.fechaRealizacion) = YEAR(CURDATE())
    GROUP BY p.id, p.empleadoId
    HAVING importe > 500
) AS t ON t.empleadoId = e.id
GROUP BY e.id, u.nombre
ORDER BY importeTotal DESC;

-- Empleado, fecha y cliente de los pedidos de este mes (Modelo B 2.1) — Usuarios dos veces
SELECT ue.nombre AS empleado, p.fechaRealizacion, uc.nombre AS cliente
FROM Pedidos p
JOIN Clientes c ON p.clienteId = c.id
JOIN Usuarios uc ON c.usuarioId = uc.id
LEFT JOIN Empleados e ON p.empleadoId = e.id
LEFT JOIN Usuarios ue ON e.usuarioId = ue.id
WHERE YEAR(p.fechaRealizacion) = YEAR(CURDATE()) AND MONTH(p.fechaRealizacion) = MONTH(CURDATE());

-- Clientes con más de 5 pedidos en el último año: unidades e importe (Modelo B 2.2)
SELECT u.nombre, SUM(lp.unidades) AS unidades, SUM(lp.unidades * lp.precio) AS importe
FROM Clientes c
JOIN Usuarios u ON c.usuarioId = u.id
JOIN Pedidos p ON p.clienteId = c.id
JOIN LineasPedido lp ON lp.pedidoId = p.id
WHERE p.fechaRealizacion >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)
GROUP BY c.id, u.nombre
HAVING COUNT(DISTINCT p.id) > 5;

-- Las 5 líneas con más unidades (Modelo C 2.1)
SELECT pr.nombre, lp.precio, lp.unidades
FROM LineasPedido lp JOIN Productos pr ON lp.productoId = pr.id
ORDER BY lp.unidades DESC LIMIT 5;

-- Pedidos de hace más de 7 días con empleado (aunque no tengan), total y unidades (Modelo C 2.2)
SELECT ue.nombre AS empleado, p.fechaRealizacion,
       SUM(lp.precio * lp.unidades) AS total, SUM(lp.unidades) AS unidades
FROM Pedidos p
LEFT JOIN Empleados e ON p.empleadoId = e.id
LEFT JOIN Usuarios ue ON e.usuarioId = ue.id
JOIN LineasPedido lp ON lp.pedidoId = p.id
WHERE p.fechaRealizacion < DATE_SUB(CURDATE(), INTERVAL 7 DAY)
GROUP BY p.id, ue.nombre, p.fechaRealizacion;
```

⚠️ `NOT IN (subconsulta)` devuelve **vacío** si la subconsulta contiene algún NULL (p. ej. `empleadoId`). Añade `WHERE col IS NOT NULL` dentro o usa `NOT EXISTS`.
