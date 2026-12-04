# 🏨 Sistema de Gestión Financiera — Hotel Selva Norte

## Vista previa del dashboard

![Demostración del Sistema de Gestión Financiera Hotelera](hotelFinanciero.gif)

Dashboard web interactivo que desarrollé para la gestión, el control y el análisis financiero de un establecimiento hotelero.

En este proyecto integré información administrativa y financiera proveniente de diferentes registros, transformándola en indicadores, gráficos y reportes que facilitan el seguimiento de los movimientos económicos y la toma de decisiones.

El desarrollo utiliza información ficticia correspondiente al período enero-diciembre de 2026 y tiene fines educativos y de demostración.

---

## 📌 Sobre el proyecto

Desarrollé esta aplicación con el objetivo de centralizar y facilitar el seguimiento de la información financiera de un establecimiento hotelero.

A través de sus diferentes módulos, trabajé sobre el análisis de ingresos y egresos, el control de la disponibilidad de fondos, las cuentas por pagar y por cobrar, la conciliación bancaria y la estructura de costos.

También incorporé filtros por período, visualizaciones dinámicas y generación de informes en PDF orientados a la presentación de resultados para Gerencia.

## 🎯 Objetivos

- Implementar un sistema de control de flujo de fondos.
- Analizar los ingresos, egresos y resultados netos.
- Realizar el seguimiento de los saldos financieros.
- Controlar las cuentas por pagar y sus vencimientos.
- Gestionar las cuentas por cobrar y los importes pendientes.
- Analizar la estructura y distribución de los costos.
- Identificar diferencias mediante la conciliación bancaria.
- Generar informes financieros para apoyar la toma de decisiones.

## ⚙️ Funcionalidades principales

### 1. Resumen financiero
Desarrollé un panel de indicadores generales para obtener una visión rápida de la situación económica del establecimiento.

### 2. Flujo de fondos
Incorporé el seguimiento de ingresos, egresos y resultados netos, junto con su evolución mensual.

### 3. Estructura de costos
Implementé visualizaciones para analizar la composición de los egresos e identificar los principales conceptos de costos.

### 4. Cuentas por pagar
Desarrollé un módulo para consultar facturas, pagos realizados, saldos pendientes y vencimientos de proveedores.

### 5. Cuentas por cobrar
Incorporé el seguimiento de la facturación, los cobros recibidos y los importes pendientes.

### 6. Conciliación bancaria
Implementé controles para comparar los saldos registrados internamente con los informados por el banco e identificar diferencias.

### 7. Informes para Gerencia
Incorporé la generación de reportes financieros en formato PDF para facilitar la presentación y revisión de los resultados.

### 8. Filtros por período
Desarrollé filtros para consultar la información financiera según el mes seleccionado.

## 📊 Indicadores del conjunto de prueba

A partir de los registros utilizados, obtuve los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Movimientos registrados | 144 |
| Total de ingresos | $36.760.928 |
| Total de egresos | $23.557.034 |
| Resultado neto | $13.203.894 |
| Saldo inicial | $15.000.000 |
| Saldo según registros | $28.203.894 |
| Cuentas por pagar pendientes | $16.526.500 |
| Cuentas por cobrar pendientes | $23.735.000 |

Estos indicadores me permitieron analizar el comportamiento de los movimientos financieros y evaluar la relación entre ingresos, egresos y obligaciones pendientes.

## 🧹 Preparación y validación de datos

Organicé la información financiera en un libro de Excel compuesto por diferentes hojas de trabajo, destinadas al registro de las operaciones administrativas y financieras.

Para facilitar la actualización y el control de los datos, desarrollé un notebook en Jupyter que permite:

- Verificar la existencia de las hojas esperadas.
- Controlar la estructura de las columnas.
- Validar fechas e importes.
- Detectar registros duplicados.
- Generar un reporte de validación.
- Conservar el archivo original sin modificar automáticamente los registros.

Posteriormente, integré la lectura de los datos en la aplicación mediante SheetJS (XLSX), utilizando la información para alimentar los diferentes módulos del dashboard.

Este proceso me permitió separar la preparación y validación de los datos de su presentación en la aplicación web.

## 🗂️ Estructura del proyecto

```text
HOTEL-SELVA-NORTE/
│
├── index.html
├── style.css
│
├── js/
│   ├── app.js
│   ├── excel.js
│   ├── informe.js
│   ├── cuentas_por_pagar.js
│   ├── cuentas_por_cobrar.js
│   │
│   └── graficos/
│       ├── flujo.js
│       ├── analisis_financiero.js
│       └── estructura_costos.js
│
├── assets/
│   └── img/
│
└── README.md
```

Organicé el código en módulos para separar la lógica principal de la aplicación, la lectura de datos, la gestión de cuentas y la generación de gráficos.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de la aplicación.
- **CSS3:** diseño y estilos visuales.
- **JavaScript:** lógica de funcionamiento y procesamiento de datos.
- **SheetJS (XLSX):** lectura de archivos Excel.
- **Chart.js:** visualización de indicadores y gráficos.
- **DataTables:** presentación y consulta de tablas.
- **jsPDF:** generación de informes en PDF.
- **Jupyter Notebook:** actualización y validación de datos.
- **Python:** controles y procesamiento de información en el notebook.

## 📌 Consideraciones

Los datos utilizados son ficticios y fueron elaborados con fines educativos y de demostración.

Los indicadores reflejan exclusivamente la información contenida en el conjunto de prueba. El resultado neto representa la diferencia entre los ingresos y egresos registrados y no debe interpretarse por sí solo como utilidad contable.

La diferencia de conciliación bancaria corresponde a un movimiento registrado internamente que se encontraba pendiente de débito bancario.

---

## 👩‍💻 Autora -Gladys Ramos

Proyecto desarrollado por mí  como práctica de integración entre gestión administrativa hotelera, control financiero y análisis de datos.
