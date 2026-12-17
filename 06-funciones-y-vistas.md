# Funciones y vistas

## Función

```sql
DROP FUNCTION IF EXISTS calcular_fidelidad_cliente;
DELIMITER //
CREATE FUNCTION calcular_fidelidad_cliente(p_clienteId INT)
RETURNS DECIMAL(10,2)
READS SQL DATA          -- o DETERMINISTIC (si el enunciado lo pide)
BEGIN
    DECLARE v_numPedidos INT;
    DECLARE v_gasto DECIMAL(10,2);

    SELECT COUNT(*) INTO v_numPedidos FROM Pedidos WHERE clienteId = p_clienteId;

    SELECT COALESCE(SUM(lp.unidades * lp.precio), 0) INTO v_gasto
    FROM LineasPedido lp JOIN Pedidos p ON lp.pedidoId = p.id
    WHERE p.clienteId = p_clienteId;

    RETURN v_numPedidos * 0.5 + v_gasto * 0.05;
END //
DELIMITER ;

SELECT calcular_fidelidad_cliente(1);                          -- usar
SELECT c.id, calcular_fidelidad_cliente(c.id) FROM Clientes c; -- en una consulta
```

- Siempre `RETURNS tipo` en la cabecera y `RETURN valor;` en el cuerpo.
- Solo parámetros de entrada (sin `IN`/`OUT`). No admite transacciones ni `SELECT` que devuelva filas.
- "Si no tiene X debe devolver 0" ⇒ `COALESCE(SUM(...), 0)`.


## Vista

```sql
CREATE OR REPLACE VIEW v_importes_pedidos AS
SELECT p.id AS pedidoId, p.clienteId, p.empleadoId, p.fechaRealizacion,
       SUM(lp.unidades * lp.precio) AS importe
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
GROUP BY p.id, p.clienteId, p.empleadoId, p.fechaRealizacion;

SELECT * FROM v_importes_pedidos WHERE importe > 500;   -- se usa como una tabla
```

Una vista es una consulta guardada: útil para no repetir subconsultas (p. ej. "importe de cada pedido") en la 2.2.
