# Cómo se hace, paso a paso

Ejemplo guiado con el examen **Modelo B1 · Imágenes de productos** (`IISSI1-IS-2026/examenesAnteriores`), que se hace sobre `tiendaOnline`.
Para cada ejercicio: **frase del enunciado → qué pongo en SQL**, la solución completa y cómo probarla.
Las técnicas generales (orden de ejecución, JOIN, GROUP BY, incluir los que tienen 0…) están en la [parte B](#b-técnicas-generales).

> En este examen la tabla `Productos` trae además `stock` (NULL en los digitales). No afecta a los ejercicios.
> Datos de prueba: `1.insertsFotos.sql` del repo, que se ejecuta **después** de crear tu tabla `Imagenes`.

---

# A. El examen, frase a frase

## A1. Ejercicio 1 · Creación de tabla (3 puntos)

> Se desea poder mostrar **varias imágenes de cada producto**. Además, se debe especificar una **url** para guardar la ruta de la imagen en el servidor (**máximo 255 caracteres**), que **no puede ser nula**. Se debe indicar también **cuál de esas fotos es la "principal"** para mostrar en el catálogo general. Para cada imagen necesitamos conocer la **fecha de subida que puede ser opcional**. Por último, hay que asegurar que **si un producto cambia su `id`, las imágenes se actualicen automáticamente**, pero **si el producto se elimina, las imágenes también deben desaparecer**.

| Frase del enunciado | Qué pongo | Por qué |
|---|---|---|
| (nombre de la tabla) | `CREATE TABLE Imagenes` | el nombre que da el enunciado, en plural |
| (siempre) | `id INT PRIMARY KEY AUTO_INCREMENT` | toda tabla lleva su clave primaria |
| "varias imágenes **de cada producto**" | `productoId INT NOT NULL` + `FOREIGN KEY (productoId) REFERENCES Productos(id)` | 1:N ⇒ la FK va en el lado "varios" (Imagenes). Cada imagen es de un producto ⇒ `NOT NULL`. **Sin** `UNIQUE`: un producto tiene varias |
| "url … máximo 255 caracteres" | `url VARCHAR(255)` | "máximo n caracteres" ⇒ `VARCHAR(n)` |
| "que no puede ser nula" | `NOT NULL` | literal |
| "cuál de esas fotos es la principal" | `esPrincipal BOOLEAN NOT NULL DEFAULT FALSE` | sí/no ⇒ `BOOLEAN`. Por defecto una foto no es la principal |
| "fecha de subida que puede ser opcional" | `fechaSubida DATE` | fecha ⇒ `DATE`. "opcional" ⇒ **sin** `NOT NULL` |
| "si un producto cambia su id, las imágenes se actualicen" | `ON UPDATE CASCADE` | el cambio de id se propaga a la FK |
| "si el producto se elimina, las imágenes también deben desaparecer" | `ON DELETE CASCADE` | se borran con el padre |

```sql
DROP TABLE IF EXISTS Imagenes;
CREATE TABLE Imagenes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    productoId INT NOT NULL,
    url VARCHAR(255) NOT NULL,
    esPrincipal BOOLEAN NOT NULL DEFAULT FALSE,
    fechaSubida DATE,
    FOREIGN KEY (productoId) REFERENCES Productos(id)
        ON UPDATE CASCADE
        ON DELETE CASCADE
);
```

Errores típicos aquí: poner `UNIQUE` en `productoId` (solo permitiría una foto por producto), `NOT NULL` en `fechaSubida` (es opcional), olvidar `ON UPDATE CASCADE` o usar `SET NULL` (las imágenes no deben quedarse sin producto).

**Probar** (con la tabla creada, ejecuta `1.insertsFotos.sql` y después):

```sql
INSERT INTO Imagenes (productoId, url) VALUES (5, '/img/camiseta/01.jpg');       -- OK: fecha NULL, esPrincipal FALSE
INSERT INTO Imagenes (productoId, url) VALUES (5, NULL);                         -- ERROR: url NOT NULL
INSERT INTO Imagenes (productoId, url) VALUES (999, '/img/x.jpg');               -- ERROR: no existe el producto 999
UPDATE Productos SET id = 44 WHERE id = 4;            -- el Videojuego no tiene pedidos, se puede cambiar
SELECT * FROM Imagenes WHERE productoId = 44;         -- sus 2 fotos ahora apuntan a 44 (ON UPDATE CASCADE)
DELETE FROM Productos WHERE id = 44;
SELECT * FROM Imagenes WHERE productoId = 44;         -- 0 filas (ON DELETE CASCADE)
```

---

## A2. Ejercicio 2 · Consulta (3 puntos)

> Devuelva el **nombre del producto** y el **número total de imágenes** que tiene asociadas **cada uno**, incluyendo **solo** aquellos productos que tienen **menos de tres fotos (0, 1 y 2 fotos)** y **ordenando de menor a mayor** cantidad de fotos.

| Frase del enunciado | Qué pongo | Por qué |
|---|---|---|
| "nombre del producto" | `SELECT p.nombre` | columna pedida |
| "número total de imágenes" | `COUNT(i.id) AS totalFotos` | contar imágenes. `COUNT(columna)` no cuenta NULL |
| "que tiene **cada uno**" | `GROUP BY p.id, p.nombre` | "cada X" ⇒ agrupar por X (por su id) |
| "**0**, 1 y 2 fotos" | `FROM Productos p LEFT JOIN Imagenes i ON i.productoId = p.id` | con 0 fotos no hay filas en Imagenes ⇒ hay que **partir de Productos** con `LEFT JOIN` |
| "menos de tres fotos" | `HAVING totalFotos < 3` | es un filtro sobre un `COUNT` ⇒ `HAVING`, no `WHERE` |
| "de menor a mayor" | `ORDER BY totalFotos ASC` | ascendente |

Construcción paso a paso:

```sql
-- Paso 1: JOIN y mirar las filas (los productos sin fotos salen con i.id = NULL)
SELECT p.id, p.nombre, i.id AS imagenId
FROM Productos p LEFT JOIN Imagenes i ON i.productoId = p.id;

-- Paso 2: agrupar y contar
SELECT p.nombre, COUNT(i.id) AS totalFotos
FROM Productos p LEFT JOIN Imagenes i ON i.productoId = p.id
GROUP BY p.id, p.nombre;

-- Paso 3 (solución): filtrar los grupos y ordenar
SELECT p.nombre, COUNT(i.id) AS totalFotos
FROM Productos p
LEFT JOIN Imagenes i ON i.productoId = p.id
GROUP BY p.id, p.nombre
HAVING totalFotos < 3
ORDER BY totalFotos ASC;
```

Resultado con `1.insertsFotos.sql` (antes de las pruebas del Ej. 1): Camiseta 0, Documental 0, Tableta Gráfica 1, Película 1, Videojuego 2, Curso Online 2.

| Si pones… | Pasa… |
|---|---|
| `JOIN` en vez de `LEFT JOIN` | desaparecen Camiseta y Documental (0 fotos) |
| `COUNT(*)` en vez de `COUNT(i.id)` | los que tienen 0 salen con **1** (cuenta la fila con NULL) |
| `WHERE totalFotos < 3` o `WHERE COUNT(i.id) < 3` | error: el `WHERE` va antes de agrupar y no conoce el alias |
| `FROM Imagenes i LEFT JOIN Productos p` | el LEFT conserva las imágenes, no los productos: otra vez sin los de 0 |

### Variante del mismo examen (`otroejercicio.md`)

> Nombre del producto y **fecha de la última foto** subida, **solo** para productos de **tipo 'Digitales'**.

| Frase | Qué pongo |
|---|---|
| "fecha de la última foto" | `MAX(i.fechaSubida)` |
| "de cada producto" (implícito) | `GROUP BY p.id, p.nombre` |
| "tipo 'Digitales'" | `JOIN TiposProducto tp ON p.tipoProductoId = tp.id` + `WHERE tp.nombre = 'Digitales'` (filtro de fila ⇒ `WHERE`) |
| (no pide los que no tienen fotos) | `JOIN` normal con Imagenes |

```sql
SELECT p.nombre, MAX(i.fechaSubida) AS ultimaFoto
FROM Productos p
JOIN TiposProducto tp ON p.tipoProductoId = tp.id
JOIN Imagenes i ON i.productoId = p.id
WHERE tp.nombre = 'Digitales'
GROUP BY p.id, p.nombre;
```

---

## A3. Ejercicio 3 · Trigger (4 puntos)

> Regla de negocio: "Un producto **no puede tener más de 5 fotos**". Crear un trigger que se ejecute **antes de insertar una nueva imagen** y **muestre un mensaje** en caso de no cumplirse.

| Frase del enunciado | Qué pongo | Por qué |
|---|---|---|
| "antes de insertar una nueva imagen" | `BEFORE INSERT ON Imagenes FOR EACH ROW` | momento + evento + tabla |
| "un producto" (el de la imagen nueva) | `NEW.productoId` | `NEW` = la fila que se intenta insertar |
| "no más de 5 fotos" | contar las que ya tiene: `SELECT COUNT(*) INTO v_total FROM Imagenes WHERE productoId = NEW.productoId` | la nueva aún **no** está en la tabla (es `BEFORE`) |
| (cuándo falla) | `IF v_total >= 5 THEN` | si ya tiene 5, la nueva sería la 6ª (equivale a `v_total + 1 > 5`) |
| "muestre un mensaje" | `SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '...'` | así se impide la inserción y se muestra el error |

```sql
DROP TRIGGER IF EXISTS t_limitar_fotos_producto;
DELIMITER //
CREATE TRIGGER t_limitar_fotos_producto
BEFORE INSERT ON Imagenes
FOR EACH ROW
BEGIN
    DECLARE v_total INT;

    SELECT COUNT(*) INTO v_total
    FROM Imagenes
    WHERE productoId = NEW.productoId;

    IF v_total >= 5 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Un producto no puede tener más de 5 fotos';
    END IF;
END //
DELIMITER ;
```

**Probar:**

```sql
INSERT INTO Imagenes (productoId, url) VALUES (2, '/img/laptop/06.jpg');           -- ERROR: la Laptop ya tiene 5
INSERT INTO Imagenes (productoId, url) VALUES (3, '/img/libro/muestra3.jpg');      -- OK: tenía 4, llega a 5
INSERT INTO Imagenes (productoId, url) VALUES (3, '/img/libro/muestra4.jpg');      -- ERROR: ya tiene 5
```

Errores típicos: `AFTER INSERT` (la fila ya se ha guardado), comparar `> 5` sin sumar la nueva (permitiría 6 fotos), contar todas las imágenes sin `WHERE productoId = NEW.productoId`.

---

# B. Técnicas generales

## B1. En qué orden ejecuta SQL una consulta (y por qué importa)

Escribes en este orden: `SELECT … FROM … WHERE … GROUP BY … HAVING … ORDER BY … LIMIT`.
MariaDB lo **ejecuta** en este otro:

```
1. FROM + JOIN   → junta las tablas (filas sueltas)
2. WHERE         → quita filas sueltas            (aún no hay grupos ni alias)
3. GROUP BY      → hace grupos
4. HAVING        → quita grupos                   (ya hay SUM/COUNT…)
5. SELECT        → calcula columnas y les pone alias
6. ORDER BY      → ordena                         (ya existen los alias)
7. LIMIT         → corta
```

Consecuencias que hay que recordar:

| Quiero… | ¿Dónde? | Por qué |
|---|---|---|
| filtrar por una columna normal (`fecha`, `estado`, `precio`) | `WHERE` | se hace antes de agrupar: más rápido y correcto |
| filtrar por `SUM`/`COUNT`/`AVG` | `HAVING` | en el `WHERE` aún no existen los grupos |
| usar un alias del `SELECT` | `HAVING` u `ORDER BY` (MariaDB lo permite), **nunca en `WHERE`** | el `WHERE` va antes que el `SELECT` |

```sql
-- MAL: el WHERE no conoce el alias ni puede usar SUM
SELECT p.id, SUM(lp.precio * lp.unidades) AS importe
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
WHERE importe > 500                -- ERROR: Unknown column 'importe'
GROUP BY p.id;

-- BIEN
SELECT p.id, SUM(lp.precio * lp.unidades) AS importe
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
WHERE YEAR(p.fechaRealizacion) = 2024      -- filtro de fila    → WHERE
GROUP BY p.id
HAVING importe > 500                       -- filtro de grupo   → HAVING
ORDER BY importe DESC;
```

---

## B2. Crear una tabla: qué poner según el enunciado (resumen)

### Paso a paso

1. **Nombre** de la tabla: el del enunciado, tal cual (plural).
2. `id INT PRIMARY KEY AUTO_INCREMENT`.
3. Una columna por cada dato que "necesitamos conocer". Elige tipo (ver [01-crear-tablas.md](01-crear-tablas.md)).
4. `NOT NULL` en todo lo obligatorio. Lo que "puede no existir" / "si lo hay" se deja sin `NOT NULL`.
5. **Relación**: lee la frase de cardinalidad y decide con esta tabla:

| Frase del enunciado | Lado con la FK | Cómo queda la FK |
|---|---|---|
| "cada A tiene **como máximo un** B; cada B es de un A" (0..1 / 1:1) | en B | `aId INT NOT NULL UNIQUE` |
| "cada A puede tener **varios** B; cada B es de un A" (1:N) | en B (el lado "varios") | `aId INT NOT NULL` |
| "un B **puede no tener** A" (opcional) | en B | `aId INT` (sin NOT NULL) |
| "cada A tiene varios B y cada B está en varios A" (N:M) | **tabla nueva** A_B | dos FK `NOT NULL` (+ `UNIQUE(aId,bId)` si no se repite) |

   Truco: `UNIQUE` en la FK significa "este A solo puede aparecer **una vez**" ⇒ máximo uno.

6. **ON DELETE**: pregúntate "si borro el padre, ¿qué pasa con esta fila?"

| Respuesta | Opción | Requisito |
|---|---|---|
| "se borra con él" (no tiene sentido sin el padre) | `ON DELETE CASCADE` | — |
| "se conserva, pero sin padre" | `ON DELETE SET NULL` | la FK **sin** `NOT NULL` |
| "no se puede borrar el padre si tiene hijos" | `ON DELETE RESTRICT` (o nada) | — |

7. `CHECK` para las reglas ("no negativa", "entre 1 y 5", "fin posterior a inicio") y `DEFAULT` para "por defecto".

---

## B3. Unir tablas (JOIN) sin perderse

**Regla única:** se une la **FK** de una tabla con la **PK (`id`)** de la tabla a la que apunta.

```
Pedidos.clienteId  ──→  Clientes.id        ON p.clienteId = c.id
Clientes.usuarioId ──→  Usuarios.id        ON c.usuarioId = u.id
LineasPedido.pedidoId ─→ Pedidos.id        ON lp.pedidoId = p.id
```

- El orden dentro del `ON` da igual: `p.clienteId = c.id` es lo mismo que `c.id = p.clienteId`.
- Para ir de una tabla a otra que no está unida directamente, **encadena** por las FK (como saltos de un mapa).
- Si necesitas la **misma tabla dos veces** (nombre del cliente y del empleado), usa dos alias distintos.

### Ejemplo: "nombre del cliente y nombre de cada producto que ha comprado"

Pienso el camino: `Usuarios ← Clientes ← Pedidos ← LineasPedido → Productos`.

```sql
SELECT u.nombre AS cliente, pr.nombre AS producto
FROM Usuarios u
JOIN Clientes c      ON c.usuarioId = u.id       -- FK de Clientes → PK de Usuarios
JOIN Pedidos p       ON p.clienteId = c.id       -- FK de Pedidos  → PK de Clientes
JOIN LineasPedido lp ON lp.pedidoId = p.id       -- FK de Lineas   → PK de Pedidos
JOIN Productos pr    ON lp.productoId = pr.id;   -- FK de Lineas   → PK de Productos
```

Consejo de examen: escribe primero `SELECT *` con los JOIN y ejecuta; cuando las filas tengan sentido, pon las columnas, los filtros y el `GROUP BY`.

---

## B4. GROUP BY: "por cada …"

Cuando el enunciado dice **"por cada X"**, **"de cada X"** o **"para cada X"** ⇒ `GROUP BY X`.

Reglas:
- En el `SELECT` solo puede haber: columnas del `GROUP BY` + funciones de agregado (`SUM`, `COUNT`, …).
- Agrupa por el **id** (y añade el nombre si lo muestras): dos clientes pueden llamarse igual.

```sql
-- Por cada cliente: nº de pedidos y unidades compradas
SELECT u.nombre,
       COUNT(DISTINCT p.id) AS numPedidos,   -- DISTINCT: el JOIN repite el pedido por cada línea
       SUM(lp.unidades)     AS unidades
FROM Clientes c
JOIN Usuarios u ON c.usuarioId = u.id
JOIN Pedidos p ON p.clienteId = c.id
JOIN LineasPedido lp ON lp.pedidoId = p.id
GROUP BY c.id, u.nombre;
```

---

## B5. No sumar algo que ya está sumado

No se puede anidar agregados: `SUM(importe)` donde `importe` ya es un `SUM` da error (*Invalid use of group function*).
Solución: **dos niveles**. Dentro, calcula una fila por pedido; fuera, agrega esas filas.

### Ejemplo: "importe medio de los pedidos de cada cliente"

```sql
-- Paso 1 (probar solo): importe de cada pedido
SELECT p.id, p.clienteId, SUM(lp.precio * lp.unidades) AS importe
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
GROUP BY p.id, p.clienteId;

-- Paso 2: ponerlo como subconsulta (con alias) y agregar por cliente
SELECT t.clienteId, AVG(t.importe) AS importeMedio, MAX(t.importe) AS mayorPedido
FROM (
    SELECT p.id, p.clienteId, SUM(lp.precio * lp.unidades) AS importe
    FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
    GROUP BY p.id, p.clienteId
) AS t
GROUP BY t.clienteId;
```

`AVG(lp.precio * lp.unidades)` directamente daría la media **por línea**, no por pedido.

---

## B6. "Deben aparecer también los que no tienen ninguno" (LEFT JOIN + subconsulta)

Este patrón sale en casi todos los exámenes (la consulta de 2 puntos).

### Ejemplo: "Para cada cliente, nº de pedidos de más de 100 € y su importe total. Los clientes sin ninguno deben salir con 0."

**Paso 1 · Lo que se cuenta, con sus filtros.** Una fila por pedido que cumple:

```sql
SELECT p.id AS pedidoId, p.clienteId, SUM(lp.precio * lp.unidades) AS importe
FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
GROUP BY p.id, p.clienteId
HAVING importe > 100;            -- el filtro sobre el importe va AQUÍ, dentro
```

**Paso 2 · Partir de TODOS los clientes** y pegar la subconsulta con `LEFT JOIN`:

```sql
SELECT u.nombre,
       COUNT(t.pedidoId)          AS numPedidos,    -- COUNT(columna) NO cuenta NULL ⇒ 0
       COALESCE(SUM(t.importe), 0) AS importeTotal   -- SUM de nada es NULL ⇒ COALESCE a 0
FROM Clientes c
JOIN Usuarios u ON c.usuarioId = u.id
LEFT JOIN (
    SELECT p.id AS pedidoId, p.clienteId, SUM(lp.precio * lp.unidades) AS importe
    FROM Pedidos p JOIN LineasPedido lp ON lp.pedidoId = p.id
    GROUP BY p.id, p.clienteId
    HAVING importe > 100
) AS t ON t.clienteId = c.id
GROUP BY c.id, u.nombre
ORDER BY importeTotal DESC;
```

Por qué cada pieza:

| Pieza | Si no la pones… |
|---|---|
| `FROM Clientes` (empezar por lo que **debe aparecer**) | si empiezas por Pedidos, los clientes sin pedidos no existen |
| `LEFT JOIN` | con `JOIN` normal desaparecen los que no tienen |
| filtro **dentro** de la subconsulta (o en el `ON`) | en el `WHERE` de fuera, las filas NULL no lo cumplen y desaparecen |
| `COUNT(t.pedidoId)` | `COUNT(*)` cuenta la fila NULL y daría 1 en vez de 0 |
| `COALESCE(SUM(...), 0)` | sale `NULL` en lugar de 0 |

---

## B7. Checklist antes de dar por buena una consulta

1. ¿Empiezo por la tabla de lo que **debe aparecer siempre**?
2. ¿Cada `JOIN` une FK = PK?
3. ¿Filtros de fila en `WHERE` y de agregado en `HAVING`?
4. ¿Ningún alias del `SELECT` usado en el `WHERE`?
5. ¿`GROUP BY` por el id de "cada X"?
6. ¿Cuento pedidos con `COUNT(DISTINCT p.id)` si hay líneas por medio?
7. ¿Hay un agregado sobre otro agregado? ⇒ subconsulta.
8. ¿"También los que no tienen"? ⇒ `LEFT JOIN` + `COUNT(col)` + `COALESCE`.
9. ¿Ordenación y columnas exactamente las que pide el enunciado?
