# Ej. 1 · Crear tablas (DDL)

## Esqueleto

```sql
DROP TABLE IF EXISTS Hija;          -- borrar primero las que dependen de otras
CREATE TABLE Hija (
    id INT PRIMARY KEY AUTO_INCREMENT,
    padreId INT NOT NULL,                       -- FK obligatoria
    otroId INT,                                 -- FK opcional (admite NULL)
    nombre VARCHAR(255) NOT NULL,
    texto TEXT,                                 -- "sin límite de caracteres" ⇒ TEXT
    precio DECIMAL(10,2) NOT NULL CHECK (precio >= 0),
    fechaInicio DATE NOT NULL,
    fechaFin DATE,
    activo BOOLEAN NOT NULL DEFAULT FALSE,      -- "por defecto no ..." ⇒ DEFAULT
    estado VARCHAR(20) NOT NULL DEFAULT 'Abierta'
        CHECK (estado IN ('Abierta','En proceso','Cerrada')),
    FOREIGN KEY (padreId) REFERENCES Padre(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (otroId)  REFERENCES Otro(id)  ON DELETE SET NULL ON UPDATE SET NULL,
    CONSTRAINT chk_fechas CHECK (fechaFin IS NULL OR fechaFin > fechaInicio)
);
```

## Tipos

| Dato | Tipo |
|---|---|
| id / contador | `INT` |
| dinero, porcentajes | `DECIMAL(10,2)` (descuento 0..1 → `DECIMAL(4,2)` o `(3,2)`) |
| texto corto / largo | `VARCHAR(255)` / `TEXT` |
| fecha / fecha+hora | `DATE` / `DATETIME` |
| sí/no | `BOOLEAN` (TRUE/FALSE) |
| valores fijos | `VARCHAR + CHECK (x IN (...))` o `ENUM('a','b','c')` |
| entero de 1 a 5 | `INT NOT NULL CHECK (puntuacion BETWEEN 1 AND 5)` |

## Cardinalidades → dónde va la FK

| Enunciado | Solución |
|---|---|
| **1‑N**: "cada pedido puede tener varios pagos; cada pago es de un pedido" | FK `pedidoId NOT NULL` en `Pagos` (lado N). Sin UNIQUE. |
| **1‑1 / 0..1**: "cada producto tiene como máximo una garantía; cada garantía es de un producto" | FK `productoId NOT NULL UNIQUE` en `Garantias`. |
| **N‑M**: "un cliente valora muchos productos, un producto es valorado por muchos clientes" | Tabla intermedia con 2 FK `NOT NULL` + atributos. |
| **N‑M sin repetir**: "un cliente no puede valorar dos veces el mismo producto" | + `UNIQUE (clienteId, productoId)` |
| **N‑1 desde tabla existente**: "cada pedido va en un envío, un envío tiene varios pedidos" | Crear `Envios` y añadir `envioId INT` (FK) en `Pedidos` (ver ALTER abajo). |

## ON DELETE: qué elegir

| Enunciado | Opción |
|---|---|
| "si se borra X, se borran también sus Y" | `ON DELETE CASCADE` |
| "puede quedar sin X pero la fila se conserva" | `ON DELETE SET NULL` (la FK **sin** NOT NULL) |
| "no se puede borrar X si tiene Y" / por defecto | `ON DELETE RESTRICT` (o no poner nada) |

## Modificar una tabla existente (ALTER)

```sql
ALTER TABLE Pedidos ADD COLUMN envioId INT;
ALTER TABLE Pedidos ADD CONSTRAINT fk_pedido_envio
    FOREIGN KEY (envioId) REFERENCES Envios(id) ON DELETE SET NULL;
ALTER TABLE Pedidos DROP COLUMN fechaEnvio;        -- 3FN: el dato pasa a Envios
ALTER TABLE Productos ADD COLUMN stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0);
ALTER TABLE Productos MODIFY precio DECIMAL(12,2) NOT NULL;
ALTER TABLE X ADD CONSTRAINT uq_x UNIQUE (a, b);
ALTER TABLE X DROP FOREIGN KEY fk_nombre;          -- antes de borrar la columna FK
```

Si el examen da el `CREATE TABLE Pedidos` para modificar: basta con añadir la columna y la `FOREIGN KEY` dentro del propio `CREATE`.

## Ejemplos de exámenes (todos probados)

```sql
-- Modelo A: Garantias (0..1 por producto, fin > inicio)
CREATE TABLE Garantias (
    id INT PRIMARY KEY AUTO_INCREMENT,
    productoId INT NOT NULL UNIQUE,
    fechaInicio DATE NOT NULL,
    fechaFin DATE NOT NULL,
    esExtendida BOOLEAN NOT NULL DEFAULT FALSE,
    FOREIGN KEY (productoId) REFERENCES Productos(id) ON DELETE CASCADE,
    CHECK (fechaFin > fechaInicio)
);

-- Modelo B: Pagos (N por pedido, cantidad ≥ 0, revisado por defecto FALSE)
CREATE TABLE Pagos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    pedidoId INT NOT NULL,
    fechaPago DATE NOT NULL,
    cantidad DECIMAL(10,2) NOT NULL CHECK (cantidad >= 0),
    revisado BOOLEAN NOT NULL DEFAULT FALSE,
    FOREIGN KEY (pedidoId) REFERENCES Pedidos(id) ON DELETE CASCADE
);

-- Modelo C: Valoraciones (N‑M cliente‑producto, sin repetir, 1..5)
CREATE TABLE Valoraciones (
    id INT PRIMARY KEY AUTO_INCREMENT,
    clienteId INT NOT NULL,
    productoId INT NOT NULL,
    puntuacion INT NOT NULL CHECK (puntuacion BETWEEN 1 AND 5),
    fecha DATE NOT NULL,
    FOREIGN KEY (clienteId) REFERENCES Clientes(id) ON DELETE CASCADE,
    FOREIGN KEY (productoId) REFERENCES Productos(id) ON DELETE CASCADE,
    UNIQUE (clienteId, productoId)
);
```

## Probar las restricciones

```sql
INSERT INTO Garantias (productoId, fechaInicio, fechaFin, esExtendida) VALUES (1,'2025-01-01','2027-01-01',TRUE); -- OK
INSERT INTO Garantias (productoId, fechaInicio, fechaFin, esExtendida) VALUES (2,'2025-01-01','2024-01-01',FALSE); -- falla CHECK
INSERT INTO Garantias (productoId, fechaInicio, fechaFin, esExtendida) VALUES (1,'2025-01-01','2028-01-01',FALSE); -- falla UNIQUE
```
