# Base-de-Datos-Inventario
bodegatech_inventario.sql
-- ══════════════════════════════════════════════════════════════════
-- BodegaTech — Script de Inventario
-- Autor: [Tu nombre]
-- Fecha: [Fecha de entrega]
-- Descripcion: Script completo DDL + DML para migracion del
--              inventario desde Excel a SQL Server
-- ══════════════════════════════════════════════════════════════════


-- ── SECCIÓN DDL ───────────────────────────────────────────────────
-- Definicion de la estructura de la base de datos y sus tablas
-- ─────────────────────────────────────────────────────────────────

-- DROP TABLE
-- Se elimina la tabla si ya existe para poder re-ejecutar el script
-- sin que SQL Server arroje error de objeto duplicado.
DROP TABLE IF EXISTS inventario;


-- CREATE TABLE
-- Se crea la tabla inventario con todas las columnas necesarias
-- para representar el stock de productos de BodegaTech.
CREATE TABLE inventario (

    -- INT: numero entero sin decimales, ideal para identificadores.
    -- PRIMARY KEY: garantiza unicidad; cada producto tiene un ID unico.
    id_producto      INT            NOT NULL PRIMARY KEY,

    -- VARCHAR(100): texto variable hasta 100 caracteres.
    -- Cubre nombres de productos sin desperdiciar espacio fijo.
    nombre_producto  VARCHAR(100)   NOT NULL,

    -- VARCHAR(50): suficiente para categorias como "Computacion" o "Audio".
    categoria        VARCHAR(50)    NOT NULL,

    -- DECIMAL(10,2): precision exacta para valores monetarios.
    -- NUNCA se usa FLOAT para dinero: FLOAT es una representacion
    -- aproximada en binario que puede generar errores de redondeo.
    -- DECIMAL(10,2) garantiza exactitud: hasta 10 digitos, 2 decimales.
    precio_unitario  DECIMAL(10,2)  NOT NULL,

    -- INT: unidades en stock, siempre numero entero (no hay medios productos).
    stock_actual     INT            NOT NULL,

    stock_minimo     INT            NOT NULL,

    -- DATE: solo dia/mes/ano, sin hora. Suficiente para fecha de ingreso.
    fecha_ingreso    DATE           NOT NULL,

    -- TINYINT: ocupa solo 1 byte. Ideal para flags booleanos (0/1).
    -- 1 = producto disponible, 0 = descontinuado.
    activo           TINYINT        NOT NULL DEFAULT 1

);


-- ── SECCIÓN DML ───────────────────────────────────────────────────
-- Carga, actualizacion y validacion de datos
-- ─────────────────────────────────────────────────────────────────

-- INSERT INTO
-- Carga inicial de los 10 productos del inventario de BodegaTech.
-- Se especifican los nombres de columnas para evitar errores de orden.
INSERT INTO inventario (id_producto, nombre_producto, categoria, precio_unitario, stock_actual, stock_minimo, fecha_ingreso, activo)
VALUES
    (1,  'Laptop Pro 15',       'Computacion',    1200.00,  15, 3,  '2024-01-10', 1),
    (2,  'Mouse Inalambrico',   'Accesorios',       28.00,  80, 10, '2024-01-10', 1),
    (3,  'Monitor 4K 27"',      'Computacion',     450.00,  12, 2,  '2024-01-15', 1),
    (4,  'Teclado Mecanico',    'Accesorios',       95.00,  40, 5,  '2024-01-15', 1),
    (5,  'Laptop Basic 14',     'Computacion',     650.00,  20, 3,  '2024-02-01', 1),
    (6,  'Auriculares BT Pro',  'Audio',           120.00,  35, 5,  '2024-02-01', 1),
    (7,  'Hub USB-C 7 puertos', 'Accesorios',       45.00,  60, 10, '2024-02-10', 1),
    (8,  'Webcam HD 1080p',     'Accesorios',       85.00,  25, 5,  '2024-02-10', 1),
    (9,  'SSD Externo 1TB',     'Almacenamiento',  130.00,  18, 3,  '2024-03-01', 1),
    (10, 'Parlante Bluetooth',  'Audio',            60.00,  45, 8,  '2024-03-01', 1);


-- UPDATE — Ventas del dia
-- Se descuenta del stock_actual la cantidad vendida de cada producto.
-- IMPORTANTE: siempre con WHERE id_producto = X para no afectar
-- toda la tabla. Sin WHERE se actualizarian los 10 productos a la vez.

-- Laptop Pro 15 (id 1): se vendieron 3 unidades → 15 - 3 = 12
UPDATE inventario
SET stock_actual = stock_actual - 3
WHERE id_producto = 1;

-- Mouse Inalambrico (id 2): se vendieron 12 unidades → 80 - 12 = 68
UPDATE inventario
SET stock_actual = stock_actual - 12
WHERE id_producto = 2;

-- Auriculares BT Pro (id 6): se vendieron 5 unidades → 35 - 5 = 30
UPDATE inventario
SET stock_actual = stock_actual - 5
WHERE id_producto = 6;


-- UPDATE — Producto descontinuado
-- La Webcam HD 1080p (id 8) fue descontinuada por el proveedor.
-- Se marca activo = 0 para indicar que ya no esta disponible.
UPDATE inventario
SET activo = 0
WHERE id_producto = 8;


-- SELECT de validacion
-- Muestra la tabla completa para confirmar que los datos se
-- cargaron correctamente y que los UPDATE se aplicaron bien.
-- Stocks esperados: Laptop Pro = 12, Mouse = 68, Auriculares = 30.
-- Webcam debe aparecer con activo = 0.
SELECT * FROM inventario;
