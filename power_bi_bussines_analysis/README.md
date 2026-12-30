# 📊 Reporte Power BI | Retail de tecnología

Este reporte forma parte de un proyecto analítico End-to-End que se puede ver completo en el [repositorio de GitHub](https://github.com/manticafacundoelian/dbt_elt_analytics).

## Introducción

Este directorio contiene el reporte interactivo desarrollado en Power BI sobre los datos en formato parquet generados en dbt, y el detalle del modelo semántico que lo sostiene.

El reporte no reemplaza a la investigación en SQL: es su capa visual. Cada hoja retoma una pregunta del [README de SQL](../sql_business_analysis/) y permite repetir el análisis con filtros por canal y categoría. Todos los números del reporte se validaron contra las consultas de ese README (ver [Validación](#25-validación-contra-el-readme-de-sql)).

## Índice

**[1. El reporte](#1-el-reporte)** · lo que se ve: cada hoja con su captura, qué pregunta responde y cómo se filtra
- [1.1 Cómo leer el reporte](#11-cómo-leer-el-reporte)
- [1.2 Vista ejecutiva](#12-vista-ejecutiva)
- [1.3 Rama comercial](#13-rama-comercial)
  - [Ventas netas (Q2)](#ventas-netas-q2)
  - [Ticket (Q3)](#ticket-q3)
  - [Clientes (Q3)](#clientes-q3)
- [1.4 Rama de rentabilidad](#14-rama-de-rentabilidad)
  - [Ganancia bruta y margen bruto (Q5)](#ganancia-bruta-y-margen-bruto-q5)
  - [Cuadrantes de producto (Q6)](#cuadrantes-de-producto-q6)

**[2. Modelo de datos y capa semántica](#2-modelo-de-datos-y-capa-semántica)** · lo que hay detrás: tablas, relaciones, medidas y decisiones de diseño
- [2.1 Origen de los datos](#21-origen-de-los-datos)
- [2.2 Modelo](#22-modelo)
- [2.3 Medidas](#23-medidas)
- [2.4 Decisiones de diseño](#24-decisiones-de-diseño)
- [2.5 Validación contra el README de SQL](#25-validación-contra-el-readme-de-sql)
- [2.6 Límites y cómo abrir el reporte](#26-límites-y-cómo-abrir-el-reporte)

---

# 1. El reporte

## 1.1 Cómo leer el reporte

| Hoja | Pregunta que responde | Consulta del README SQL | Rama |
| :--- | :--- | :--- | :--- |
| [Vista ejecutiva](#12-vista-ejecutiva) | ¿Cómo le está yendo al negocio? | — (vista de seguimiento) | General |
| [Ventas netas](#ventas-netas-q2) | ¿De dónde viene la variación de las ventas netas? | Q2 | Comercial |
| [Ticket](#ticket-q3) | ¿Cuánto influyen pedidos, unidades por pedido y precio por unidad? | Q3.A | Comercial |
| [Clientes](#clientes-q3) | ¿Cómo cambió la base de clientes y su comportamiento? | Q3.C | Comercial |
| [Ganancia bruta](#ganancia-bruta-y-margen-bruto-q5) | ¿De dónde viene la caída de la ganancia bruta? | Q5 | Rentabilidad |
| [Cuadrantes](#cuadrantes-de-producto-q6) | ¿Qué productos pierden dinero y por qué? | Q6 | Rentabilidad |

Todas las hojas siguen la misma lógica:

- **Título de la hoja:** una frase dinámica que resume lo que se ve según los filtros elegidos. Es el único lugar con lectura analítica.
- **Títulos y subtítulos de cada visual:** solo describen qué se muestra y en qué unidad. No concluyen nada.
- **Ámbito:** los títulos indican si se está viendo *Total empresa*, un canal, una categoría o una combinación.
- **Filtros:** canal (Online / Físico) y, según la hoja, categoría. Cada hoja aclara qué visuales responden a qué filtro.

<!-- COMPLETAR: captura de una hoja con los filtros marcados, si querés mostrar el patrón general -->

---

## 1.2 Vista ejecutiva

![Vista ejecutiva](img/01_vista_ejecutiva.png)

**Qué responde:** panorama del negocio 2025 vs. 2026, sin entrar en causas.

**Visuales:** <!-- COMPLETAR: 6 tarjetas, evolución mensual con línea de margen, cascada del estado de resultados, matriz de ganancia neta por categoría -->

**Filtros:** <!-- COMPLETAR -->

> Esta hoja es de seguimiento y no corresponde a una consulta de la investigación.

---

## 1.3 Rama comercial

### Ventas netas (Q2)

![Ventas netas](img/02_q2_ventas_netas.png)

**Qué responde:** de dónde viene la variación de las ventas netas entre 2025 y 2026.

**Visuales:** <!-- COMPLETAR: matriz del puente (continuas, nuevas, descontinuadas) y matriz de la identidad unidades × valor de canasta × precio neto a mix -->

**Filtros e interacciones:** <!-- COMPLETAR: canal y categoría -->

**Cómo leerla:** la variación de las ventas continuas se descompone como `(1 + unidades) × (1 + valor de canasta) × (1 + precio neto) − 1`. Los factores se multiplican, no se suman.

### Ticket (Q3)

![Ticket](img/04_q3_ticket.png)

**Qué responde:** <!-- COMPLETAR: ventas = pedidos × UPT × ASP -->

**Visuales:** <!-- COMPLETAR -->

**Filtros e interacciones:** <!-- COMPLETAR -->

### Clientes (Q3)

![Clientes](img/03_q3_clientes.png)

**Qué responde:** cómo cambió la cantidad de clientes y cuánto compra cada uno, separando clientes en su año de alta («Nuevo») de recurrentes.

**Visuales:** 5 tarjetas, cadena de componentes de las ventas (clientes × pedidos por cliente × UPT × ASP), ventas por tipo de cliente, contribución a la variación y matriz de comportamiento por tipo.

**Filtros e interacciones:**

- El canal filtra toda la hoja. Con un canal elegido, la retención se mide *en el canal*.
- El tipo de cliente (Nuevo / Recurrente) filtra la cadena, las columnas apiladas, la contribución y la matriz. **No** modifica las tarjetas ni el título de la hoja.

**Nota de lectura:** «Nuevo» son personas distintas cada año, por lo que su comparación 2025 vs. 2026 no mide la evolución de unos mismos clientes.

---

## 1.4 Rama de rentabilidad

### Ganancia bruta y margen bruto (Q5)

![Ganancia bruta](img/05_q5_ganancia_bruta.png)

**Qué responde:** de dónde viene la caída de la ganancia bruta entre el 1S y el 2S de 2026.

**Visuales:**

- 4 tarjetas con el 2S y su variación vs. el 1S (unidades, ventas netas finales, ganancia bruta y margen bruto).
- Cascada del puente de ganancia bruta: volumen, mezcla de canales, mezcla de productos, precio de lista, descuentos, costo y combinaciones que solo existen en uno de los semestres.
- Variación LFL de precio de lista, precio neto y costo unitario, con la tasa de descuento.
- Contribución a la caída por categoría.
- Matriz de deterioro del margen por categoría.
- Top 10 de productos que más contribuyeron a la caída.

**Filtros e interacciones:**

| Visual | Canal | Categoría |
| :--- | :---: | :---: |
| Tarjetas, título de la hoja, cascada, LFL, tasa de descuento y Top 10 | Filtra | Filtra |
| Contribución por categoría | Filtra | No filtra |
| Matriz por categoría | Filtra | No filtra |

Los dos visuales que comparan categorías no se filtran por categoría: con una sola elegida quedarían con una barra o una fila.

**Cómo leerla:** el puente reconcilia exactamente con la variación de ganancia bruta (residuo 0,00). Con un canal elegido, la mezcla de canales es cero por construcción. Con una categoría elegida, la mezcla de productos es la que ocurre dentro de esa categoría.

**Título de la hoja (Total empresa):** <!-- COMPLETAR: pegar el texto que genera la medida una vez probada -->

### Cuadrantes de producto (Q6)

![Cuadrantes](img/06_q6_cuadrantes.png)

**Qué responde:** <!-- COMPLETAR: foto del 2S y flete, cuadrantes C1–C4 -->

**Visuales:** <!-- COMPLETAR -->

**Filtros e interacciones:** <!-- COMPLETAR -->

---

# 2. Modelo de datos y capa semántica

## 2.1 Origen de los datos

Los datos salen de los modelos finales (marts) de dbt, exportados a formato parquet desde DuckDB. Power BI los lee sin transformaciones adicionales: toda la lógica de negocio está en dbt y en las medidas DAX.

| Tabla | Tipo | Contenido |
| :--- | :--- | :--- |
| `fact_order_items` | Hechos | <!-- COMPLETAR: granularidad, p. ej. una fila por ítem de pedido --> |
| `dim_date` | Dimensión | Calendario. Incluye las columnas calculadas de período y semestre |
| `dim_canal` | Dimensión | Online / Físico |
| `dim_products` | Dimensión | Producto y categoría |
| <!-- COMPLETAR: otras tablas de hechos o dimensiones (p. ej. las de la hoja de Ventas netas) --> | | |
| `Q3_Factores_Clientes` | Auxiliar (desconectada) | Factores de la cadena de ventas, para el gráfico de componentes |
| `Q5_Puente` | Auxiliar (desconectada) | Conceptos del puente de ganancia bruta, en orden de cascada |

## 2.2 Modelo

<!-- COMPLETAR: verificar el diagrama contra la vista Modelo de Power BI y reemplazar por una captura si preferís -->

```mermaid
erDiagram
    dim_date     ||--o{ fact_order_items : "fecha"
    dim_canal    ||--o{ fact_order_items : "canal"
    dim_products ||--o{ fact_order_items : "producto"
```

- **Esquema:** estrella, con filtros que van de las dimensiones hacia los hechos.
- **Cardinalidad:** <!-- COMPLETAR: uno a muchos, dirección del filtro -->
- **Tablas desconectadas:** `Q3_Factores_Clientes` y `Q5_Puente` no tienen relaciones. Sirven solo como eje de un visual, y la medida decide qué valor mostrar en cada fila.

## 2.3 Medidas

Las medidas viven en tablas dedicadas y llevan un prefijo según la hoja:

| Prefijo | Hoja | Archivo |
| :--- | :--- | :--- |
| `Q1` | Vista ejecutiva | <!-- COMPLETAR --> |
| `Q2` | Ventas netas | <!-- COMPLETAR --> |
| `Q3` | Ticket y clientes | [`dax/medidas_q3.dax`](dax/) |
| `Q5` | Ganancia bruta | [`dax/medidas_q5.dax`](dax/) |
| `Q6` | Cuadrantes | [`dax/medidas_q6.dax`](dax/) |

> Los prefijos siguen la numeración de las consultas del README de SQL.

**Formatos:** millones con `$#,0.0,," M"`, porcentajes con `0.00%` y puntos porcentuales con `+0.00" pp";-0.00" pp"`.

**Medidas por tipo:**

| Tipo | Qué hace | Ejemplo |
| :--- | :--- | :--- |
| Base | Suma o cuenta sobre los hechos | `Q3 Pedidos`, `Q3 Ventas Netas` |
| Variación | Compara 2025 vs. 2026 (o 1S vs. 2S) | `Q3 Clientes Activos Var %`, `Q5 Ventas Var %` |
| Puente | Un efecto de la cascada | `Q5 Efecto Costo`, `Q5 Efecto Descuentos` |
| Selector de puente | Devuelve el valor según la fila del eje | `Q5 Monto Puente` |
| Ámbito | Texto con el filtro activo | `Q5 Ámbito`, `Q3 Canal` |
| Título | Texto dinámico de la hoja o de un visual | `Q5 Título Hoja`, `Q3 Título Hoja Clientes` |
| Formato condicional | Devuelve un color en hexadecimal | <!-- COMPLETAR --> |

## 2.4 Decisiones de diseño

- **Un solo lugar para concluir.** Los títulos y subtítulos de los visuales describen; la lectura analítica está solo en el título de la hoja, que cambia con los filtros.
- **Los títulos dependen del filtro.** Una medida de ámbito detecta si hay canal o categoría elegidos y arma el texto (*Total empresa*, *Online*, *Audio · Físico*).
- **Los puentes cierran.** Cada cascada reconcilia con la variación total, sin residuo. Si un filtro la rompe, se revisa la medida.
- **Cada visual muestra lo que dice.** Un visual que compara categorías no se filtra por categoría, y las tarjetas no reaccionan al tipo de cliente, porque ahí la retención no está definida.
- **Columnas calculadas en `dim_date`.** Las de período y semestre van en la dimensión de fechas y no en la tabla de hechos.
- **Barras dentro de una matriz.** La comparación 2025 vs. 2026 de la ganancia neta por categoría usa una medida que devuelve un SVG como imagen. Las medidas con SVG usan `"en-US"` en `FORMAT` para que los decimales sean válidos.
- **Pocos indicadores.** Cada hoja muestra solo lo necesario para responder su pregunta.

## 2.5 Validación contra el README de SQL

Los valores del reporte con *Total empresa* y sin otros filtros se contrastaron con las consultas del README.

| Hoja | Indicador | Power BI | README SQL | ✔ |
| :--- | :--- | :--- | :--- | :---: |
| Clientes | Clientes activos 2025 → 2026 | 62 → 99 (+59,68%) | Q3.C | ✔ |
| Clientes | Retención | 98,39% | Q3.C | ✔ |
| Clientes | Pedidos por cliente | 25,50 → 16,66 (−34,68%) | Q3.C | ✔ |
| Ventas netas | Var. ventas continuas | −46,83% | Q2 | ✔ |
| Ganancia bruta | Variación del margen bruto | −12,07 pp | Q5 | ✔ |
| Ganancia bruta | Costo unitario LFL | +15,48% | Q5 | ✔ |
| Ganancia bruta | Precio neto LFL | +0,21% | Q5 | ✔ |
| Ganancia bruta | Efecto de la mezcla de productos | −$26,40 M | Q5.B | ✔ |
| <!-- COMPLETAR: más filas --> | | | | |

## 2.6 Límites y cómo abrir el reporte

**Límites:**

- Los datos son ficticios (2024–2026) y el 2024 solo se usa como historia de clientes.
- El reporte replica la investigación en SQL, pero no ejecuta las consultas: lee el resultado ya calculado en dbt.
- <!-- COMPLETAR: otros límites que quieras dejar explícitos -->

**Cómo abrirlo:**

1. <!-- COMPLETAR: descargar `reporte.pbix` desde este directorio -->
2. <!-- COMPLETAR: si hay rutas a los parquet, cómo actualizarlas -->
3. <!-- COMPLETAR: configuración regional recomendada, Español (Argentina) -->

**Archivos de este directorio:**

```
powerbi_business_analysis/
├── README.md
├── img/            capturas de cada hoja
├── dax/            medidas por hoja
└── reporte.pbix    <!-- COMPLETAR: si lo subís -->
```
