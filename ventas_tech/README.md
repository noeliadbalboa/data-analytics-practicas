# TechStore · Análisis de ventas con SQL

Proyecto de práctica de **Data Analytics** que modela y analiza las ventas de una tienda de tecnología (TechStore). Parte de la creación de una base de datos relacional en SQL Server, la carga de datos de ejemplo y la construcción de consultas que responden preguntas de negocio para un equipo comercial.

**Autora:** Noelia Balboa

---

## Objetivo

- Diseñar un modelo relacional simple para un negocio de ventas de productos tecnológicos.
- Practicar consultas con `JOIN`, agregaciones y ordenamientos.
- Obtener métricas que permitan tomar decisiones comerciales: facturación, ticket promedio y ranking de productos.
- Dejar una vista base reutilizable como fuente de datos para un dashboard.

## Modelo de datos

Base de datos: `TechStore`

| Tabla | Descripción | Clave primaria | Relaciones |
|---|---|---|---|
| `categorias` | Categorías de producto (Computación, Accesorios, Audio, Almacenamiento) | `id_categoria` | — |
| `clientes` | Clientes registrados (nombre, email, ciudad, fecha de registro) | `id_cliente` | — |
| `productos` | Catálogo con precio, stock y estado | `id_producto` | `id_categoria` → `categorias` |
| `ventas` | Transacciones: cliente, producto, cantidad, precio y fecha | `id_venta` | `id_cliente` → `clientes`, `id_producto` → `productos` |

```
categorias 1 ──< productos 1 ──< ventas >── 1 clientes
```

**Volumen de datos de ejemplo:** 4 categorías, 5 clientes, 6 productos y 10 ventas (marzo de 2024).

## Contenido del repositorio

```
ventas_tech/
├── README.md
├── <script_creacion>.sql        # Crea la base, las tablas e inserta los datos
├── m5_consultas_joins.sql       # Consultas con JOINs (vista base, etc.)
└── <consultas_analisis>.sql     # Resumen mensual y ranking de productos
```

> Ajustar los nombres de archivo a los que figuren realmente en la carpeta.

### Scripts y consultas

**Script de creación** (secciones):
1. `DROP TABLE IF EXISTS`: elimina las tablas en orden inverso a sus dependencias.
2. `CREATE TABLE`: define tablas, claves primarias y foráneas.
3. `INSERT`: carga los datos de ejemplo.
4. Validación: `SELECT *` por tabla con el número de filas esperado (4, 5, 6 y 10).

**Consultas principales**

| Consulta | Qué responde | Técnica |
|---|---|---|
| Vista base de ventas | Detalle completo de cada venta (cliente, ciudad, producto, categoría, total) | `INNER JOIN` entre 4 tablas |
| Resumen ejecutivo mensual | Total facturado, cantidad de pedidos y ticket promedio por mes | `GROUP BY`, `SUM`, `COUNT`, `AVG` |
| Ranking de productos | Top 5 por facturación, con unidades vendidas | `GROUP BY`, `TOP 5`, `ORDER BY` |

## Herramientas utilizadas

- **SQL Server** (T-SQL): motor de base de datos y lenguaje de consulta.
- **SQL Server Management Studio (SSMS)** o **Azure Data Studio**: ejecución de los scripts.
- **Git y GitHub**: control de versiones y publicación del proyecto.

## Cómo ejecutar los scripts

### Requisitos

- SQL Server 2016 o superior (por el uso de `DROP TABLE IF EXISTS`). Sirve la edición Express o Developer.
- SSMS o Azure Data Studio instalado y una conexión activa a la instancia.

### Pasos

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/noeliadbalboa/data-analytics-practicas.git
   cd data-analytics-practicas/ventas_tech
   ```

2. **Abrir el script de creación** en SSMS (`Archivo > Abrir > Archivo`).

3. **Ejecutar el script** (secciones 1 a 4). Es repetible: las tablas se eliminan y se vuelven a crear en cada ejecución, por lo que no se duplican datos.

4. **Verificar la carga.** Las consultas de validación deben devolver 4, 5, 6 y 10 filas respectivamente.

5. **Ejecutar las consultas de análisis** abriendo cada archivo `.sql` y presionando `F5` (con `TechStore` como base activa).

### Resultados esperados

- **Resumen mensual:** 1 fila (marzo), con un total facturado de 6.444, 10 pedidos y un ticket promedio de 644,40.
- **Ranking de productos:** Laptop Pro 15 (3.600), Monitor 4K 27 (1.350), SSD Externo 1TB (390), Teclado Mecánico (380) y Mouse Inalámbrico (364).

## Hallazgos principales

| Hallazgo | Implicancia | Acción propuesta | Métrica de seguimiento |
|---|---|---|---|
| Laptop Pro 15 y Monitor 4K suman el 77 % de la facturación con el 21 % de las unidades | Dependencia de dos productos | Armar paquetes laptop + monitor + accesorio para vender más por cliente | % de facturación de ambos productos (hoy 77 %) |
| El Mouse Inalámbrico es el más vendido (13 unidades, 45 % del volumen) pero aporta el 5,6 % de la facturación | Accesorio de alto volumen y bajo aporte por sí solo | Ofrecerlo como complemento en las ventas de equipos | % de pedidos de laptop o monitor que incluyen un accesorio |
| Una sola venta (2 laptops) pesa el 37 % del total; la mediana (385) está lejos del promedio (644,40) | El promedio sobreestima la venta típica | Fijar metas sobre el ticket segmentado (equipos vs. accesorios) o la mediana | Mediana y ticket promedio por segmento |

> Con 10 ventas en 11 días, estos patrones son orientativos. Deben validarse con un período más largo.

## Limitaciones y próximos pasos

- Los datos corresponden a un único mes, por lo que no hay tendencia temporal. Con más períodos, agrupar por `YEAR` y `MONTH`.
- Falta el costo de cada producto para calcular márgenes.
- Con volúmenes mayores, crear índices sobre las claves foráneas (`ventas.id_cliente`, `ventas.id_producto`, `productos.id_categoria`).
- Conectar la vista base a Power BI para construir el dashboard.
