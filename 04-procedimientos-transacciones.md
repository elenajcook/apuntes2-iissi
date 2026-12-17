# Ej. 3 · Procedimientos, transacciones y SIGNAL

## Plantilla completa (la de la guía de corrección)

```sql
DROP PROCEDURE IF EXISTS nombre_proc;
DELIMITER //
CREATE PROCEDURE nombre_proc(IN p_id INT, IN p_valor DECIMAL(10,2))
BEGIN
    -- 1) DECLARE: primero variables, después el handler
    DECLARE v_actual DECIMAL(10,2) DEFAULT NULL;

    -- 2) Si algo falla (incluido nuestro SIGNAL): deshacer y propagar el error
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    -- 3) Leer datos en variables
    SELECT precio INTO v_actual FROM Productos WHERE id = p_id;

    -- 4) Validar ⇒ SIGNAL con el mensaje LITERAL del enunciado
    IF v_actual IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No existe';
    END IF;

    -- 5) Operaciones (INSERT / UPDATE / DELETE)
    UPDATE Productos SET precio = p_valor WHERE id = p_id;

    COMMIT;
END //
DELIMITER ;

CALL nombre_proc(1, 500);       -- probar caso bueno
CALL nombre_proc(1, 1);         -- probar caso que lanza el error
```

**Por qué así:** el `EXIT HANDLER` captura cualquier error (de un `CHECK`, de una FK o de nuestro `SIGNAL`), hace `ROLLBACK` y con `RESIGNAL` quien llama ve el error original. Si solo hace `ROLLBACK`, el error se pierde (descuento).
Alternativa aceptada: `ROLLBACK; SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Error ...';` dentro del handler.

## Reglas de sintaxis

- `DELIMITER //` antes y `END //` + `DELIMITER ;` al final.
- Orden de `DECLARE`: variables → `HANDLER`. Todos al principio del `BEGIN`.
- Parámetros con prefijo `p_` y variables con `v_`: si un parámetro se llama igual que una columna (`clienteId = clienteId`), la condición siempre es cierta.
- `SET v_x = valor;` · `SELECT col INTO v_x FROM ... WHERE ...;` (la consulta debe devolver 1 fila; si devuelve 0, la variable no cambia ⇒ declara con `DEFAULT NULL` y comprueba `IS NULL`).
- Varias a la vez: `SELECT a, b INTO v_a, v_b FROM ...;`
- Id recién insertado: `SET v_id = LAST_INSERT_ID();` **justo después** del `INSERT` (el siguiente INSERT lo cambia).
- Parámetro de salida: `OUT p_total DECIMAL(10,2)` y `CALL proc(1, @t); SELECT @t;`

## Control de flujo

```sql
IF cond THEN ... ELSEIF cond2 THEN ... ELSE ... END IF;

WHILE v_i < 10 DO
    SET v_i = v_i + 1;
END WHILE;

-- ¿existe? 
IF NOT EXISTS (SELECT * FROM Pedidos WHERE id = p_id) THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'El pedido no existe';
END IF;

-- Mensaje con valores
SET v_msg = CONCAT('Límite de ', v_limite, ' superado');
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = v_msg;
```

-- CALL insertar_producto_y_regalos('Taza', 'Taza regalo', 10, 1, TRUE);

-- Anular pedido: devolver stock, borrar líneas y pedido
--   UPDATE Productos pr JOIN LineasPedido lp ON lp.productoId = pr.id
--   SET pr.stock = pr.stock + lp.unidades WHERE lp.pedidoId = p_pedidoId;
--   DELETE FROM LineasPedido WHERE pedidoId = p_pedidoId;
--   DELETE FROM Pedidos WHERE id = p_pedidoId;

-- Nuevo envío con todos los pedidos hasta ayer sin envío 
--   INSERT INTO Envios (fechaEnvio, estado) VALUES (CURDATE(), 'En preparación');
--   SET v_envioId = LAST_INSERT_ID();
--   UPDATE Pedidos SET envioId = v_envioId WHERE fechaRealizacion < CURDATE() AND envioId IS NULL;
```
