# Ej. 4 · Triggers

## Plantilla

```sql
DROP TRIGGER IF EXISTS nombre_trigger;
DELIMITER //
CREATE TRIGGER nombre_trigger
BEFORE INSERT ON LineasPedido          -- BEFORE|AFTER  INSERT|UPDATE|DELETE  ON tabla
FOR EACH ROW
BEGIN
    DECLARE v_x INT DEFAULT NULL;

    SELECT ... INTO v_x FROM ... WHERE ... = NEW.pedidoId;

    IF condicion_prohibida THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Mensaje del enunciado';
    END IF;
END //
DELIMITER ;
```

## Elegir el momento y la tabla

| Enunciado | Trigger |
|---|---|
| "impedir que un pedido incluya / supere / ..." (al añadir productos) | `BEFORE INSERT ON LineasPedido` |
| "impedir que un pedido sea enviado si ..." | `BEFORE UPDATE ON Pedidos` (y/o `BEFORE INSERT`) |
| "aplicar descuento / corregir un valor al insertar" | `BEFORE INSERT` + `SET NEW.col = ...` |
| "al insertar X, cambiar el estado de Y" | `BEFORE`/`AFTER INSERT ON X` + `UPDATE Y ... WHERE id = NEW.yId` |
| "a partir de ahora" | solo afecta a lo que se inserte después: un trigger, no un CHECK |

## NEW y OLD

- `INSERT`: solo `NEW` · `UPDATE`: `OLD` (antes) y `NEW` (después) · `DELETE`: solo `OLD`.
- Modificar el valor que se va a guardar: solo en `BEFORE`: `SET NEW.precio = NEW.precio * 0.9;`
- La fila nueva **todavía no está** en la tabla durante `BEFORE INSERT`: al sumar lo que ya hay, súmale `NEW.unidades` a mano.

## Prohibido dentro de un trigger

- `START TRANSACTION` / `COMMIT` / `ROLLBACK`.
- Hacer `UPDATE`/`INSERT`/`DELETE` sobre **la misma tabla** del trigger (error 1442). Leer con `SELECT` sí se puede.
- Devolver resultados (`SELECT` sin `INTO`).

## Patrones de examen (probados)

```sql
-- 1) No mezclar productos físicos y digitales en un pedido (Modelo A)
DELIMITER //
CREATE TRIGGER t_asegurar_mismo_tipo_producto_en_pedidos
BEFORE INSERT ON LineasPedido
FOR EACH ROW
BEGIN
    DECLARE v_tipoNuevo INT;
    SELECT tipoProductoId INTO v_tipoNuevo FROM Productos WHERE id = NEW.productoId;
    IF EXISTS (SELECT * FROM LineasPedido lp JOIN Productos pr ON lp.productoId = pr.id
               WHERE lp.pedidoId = NEW.pedidoId AND pr.tipoProductoId <> v_tipoNuevo) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Un pedido no puede incluir productos físicos y digitales';
    END IF;
END //
DELIMITER ;

-- 2) Pedidos de menores no pueden superar 500 € (Modelo B)
DELIMITER //
CREATE TRIGGER t_limitar_importe_pedidos_de_menores
BEFORE INSERT ON LineasPedido
FOR EACH ROW
BEGIN
    DECLARE v_edad INT;
    DECLARE v_total DECIMAL(10,2);
    SELECT TIMESTAMPDIFF(YEAR, c.fechaNacimiento, CURDATE()) INTO v_edad
    FROM Pedidos p JOIN Clientes c ON p.clienteId = c.id WHERE p.id = NEW.pedidoId;
    SELECT COALESCE(SUM(precio * unidades), 0) + NEW.precio * NEW.unidades INTO v_total
    FROM LineasPedido WHERE pedidoId = NEW.pedidoId;
    IF v_edad < 18 AND v_total > 500 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Los pedidos de menores no pueden superar los 500€';
    END IF;
END //
DELIMITER ;

-- 3) Máx. 1000 unidades al mes de cada producto físico (Modelo C)
DELIMITER //
CREATE TRIGGER p_limitar_unidades_mensuales_de_productos_fisicos
BEFORE INSERT ON LineasPedido
FOR EACH ROW
BEGIN
    DECLARE v_tipo VARCHAR(255);
    DECLARE v_unidadesMes INT;
    SELECT tp.nombre INTO v_tipo FROM Productos pr JOIN TiposProducto tp ON pr.tipoProductoId = tp.id
    WHERE pr.id = NEW.productoId;
    SELECT COALESCE(SUM(lp.unidades), 0) INTO v_unidadesMes
    FROM LineasPedido lp JOIN Pedidos p ON lp.pedidoId = p.id
    WHERE lp.productoId = NEW.productoId
      AND YEAR(p.fechaRealizacion) = YEAR(CURDATE()) AND MONTH(p.fechaRealizacion) = MONTH(CURDATE());
    IF v_tipo = 'Físicos' AND v_unidadesMes + NEW.unidades > 1000 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No se pueden vender más de 1000 unidades al mes de un producto físico';
    END IF;
END //
DELIMITER ;

-- 4) Modificar NEW: aplicar promoción activa al insertar línea (julio)
DELIMITER //
CREATE TRIGGER trg_actualizar_precio_pedido_promocion
BEFORE INSERT ON LineasPedido
FOR EACH ROW
BEGIN
    DECLARE v_descuento DECIMAL(4,2) DEFAULT NULL;
    SELECT MAX(descuento) INTO v_descuento FROM Promociones
    WHERE productoId = NEW.productoId AND CURDATE() BETWEEN fechaInicio AND fechaFin;
    IF v_descuento IS NOT NULL THEN
        SET NEW.precio = NEW.precio * (1 - v_descuento);
    END IF;
END //
DELIMITER ;

-- 5) Bloquear y además cambiar el estado en otra tabla (octubre 2026)
DELIMITER //
CREATE TRIGGER asegurar_respuesta_incidencia_abierta
BEFORE INSERT ON RespuestasIncidencia
FOR EACH ROW
BEGIN
    DECLARE v_estado VARCHAR(20);
    SELECT estado INTO v_estado FROM Incidencias WHERE id = NEW.incidenciaId;
    IF v_estado = 'Cerrada' THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No se pueden añadir respuestas a una incidencia cerrada.';
    END IF;
    IF v_estado = 'Abierta' THEN
        UPDATE Incidencias SET estado = 'En proceso' WHERE id = NEW.incidenciaId;
    END IF;
END //
DELIMITER ;
```

## Probar

```sql
INSERT INTO Pedidos (fechaRealizacion, direccionEntrega, clienteId) VALUES (CURDATE(), 'C/ Prueba', 1);
SET @p = LAST_INSERT_ID();
INSERT INTO LineasPedido (pedidoId, productoId, unidades, precio) VALUES (@p, 1, 1, 699.99); -- físico: OK
INSERT INTO LineasPedido (pedidoId, productoId, unidades, precio) VALUES (@p, 3, 1, 9.99);   -- digital: ERROR
```
