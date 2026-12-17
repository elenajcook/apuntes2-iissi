# Apuntes SQL · IISSI1 (MariaDB / HeidiSQL)

Chuletas y plantillas para el examen individual de laboratorio. Todo probado en MariaDB sobre `tiendaOnline`.

## Índice

| Archivo | Para qué ejercicio del examen |
|---|---|
| [00-esquema-tiendaOnline.md](00-esquema-tiendaOnline.md) | Tablas, columnas y datos de `tiendaOnline` (para no tener que abrirlas) |
| [01-crear-tablas.md](01-crear-tablas.md) | **Ej. 1** Crear tabla: tipos, PK/FK, cardinalidades, CHECK, DEFAULT, ON DELETE |
| [02-insertar-actualizar-borrar.md](02-insertar-actualizar-borrar.md) | **Ej. inserciones**: INSERT, UPDATE (con JOIN), DELETE |
| [03-consultas.md](03-consultas.md) | **Ej. 2** Consultas: JOIN, LEFT JOIN, GROUP BY/HAVING, subconsultas, fechas |
| [04-procedimientos-transacciones.md](04-procedimientos-transacciones.md) | **Ej. 3** Procedimiento + transacción + SIGNAL |
| [05-triggers.md](05-triggers.md) | **Ej. 4** Triggers (impedir, corregir NEW, actualizar otra tabla) |
| [06-funciones-y-vistas.md](06-funciones-y-vistas.md) | Funciones y vistas (salen como "otra posibilidad") |
| [07-como-se-hace-paso-a-paso.md](07-como-se-hace-paso-a-paso.md) | **Examen de ejemplo (Imágenes) frase a frase**: qué poner según el enunciado + técnicas generales (orden de ejecución, JOIN, GROUP BY/HAVING, "incluir los que tienen 0") |
| [examenes/](examenes/) | Exámenes pasados resueltos (modelos A, B, C, julio, octubre) |
| [plantillas/](plantillas/) | `.sql` listos para copiar y rellenar |

## Estrategia en el examen (orden recomendado)

1. Crear BD en HeidiSQL → ejecutar `0.creacionTablas.sql` y `0.poblarBd.sql` (F9).
2. **Ej. 1 tabla**: copiar [plantillas/tabla.sql](plantillas/tabla.sql). Decidir cardinalidad → dónde va la FK y si lleva `UNIQUE`.
3. **Ej. 2 consultas**: escribir primero los `JOIN` y comprobar filas; luego `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`.
4. **Ej. 3 procedimiento**: copiar [plantillas/procedimiento.sql](plantillas/procedimiento.sql) (ya trae handler + transacción).
5. **Ej. 4 trigger**: copiar [plantillas/trigger.sql](plantillas/trigger.sql).
6. **Probar todo**: `CALL ...;` y un `INSERT` que debe fallar y otro que debe funcionar.

## Lo que más puntos quita (guía de corrección oficial)

- Errores de sintaxis: falta `DELIMITER //` … `END //` `DELIMITER ;`, una coma, un `;`, una variable sin `DECLARE` (−0,5).
- Nombre de tabla / procedimiento / trigger distinto del que pide el enunciado (cópialo literal).
- Mensaje del `SIGNAL` distinto del literal del enunciado (cópialo con tildes y punto final).
- `NOT NULL` que falta en atributos obligatorios, o que sobra en atributos opcionales (FK con `ON DELETE SET NULL` **no** puede ser `NOT NULL`).
- `UNIQUE` puesto o quitado mal (1‑1 lleva `UNIQUE` en la FK; 1‑N no).
- `LEFT JOIN` + filtro en `WHERE` sobre la tabla de la derecha ⇒ desaparecen las filas "sin nada" (el filtro va en el `ON`).
- Contar mal tras JOIN con líneas: usar `COUNT(DISTINCT p.id)`.
- Transacción sin `EXIT HANDLER` que haga `ROLLBACK` + `RESIGNAL`.
- Trigger en la tabla/evento equivocados (casi siempre `BEFORE INSERT ON LineasPedido`).

## Atajos HeidiSQL

- `F9` ejecutar todo · `Ctrl+F9` ejecutar selección · `Ctrl+Shift+F9` ejecutar la sentencia del cursor · `F5` refrescar árbol.
- Los procedimientos/triggers/funciones creados aparecen en el árbol de la BD (refresca con F5).
- `SHOW TRIGGERS;` · `SHOW CREATE PROCEDURE nombre;` · `DROP PROCEDURE IF EXISTS nombre;`
