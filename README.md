# Análisis Térmico de Intercambiador de Calor Casco y Tubos (Modelo TP-D4) 🌡️⚙️

<img width="1632" height="813" alt="image" src="https://github.com/user-attachments/assets/e4ca1288-5bf3-4e7c-8449-2b3b44c7fa66" />

<img width="1041" height="755" alt="image" src="https://github.com/user-attachments/assets/80ddb7ec-e615-4b3a-894a-3c554c2d59d9" />

<img width="991" height="868" alt="image" src="https://github.com/user-attachments/assets/a3c845ca-a9dc-42dc-933a-de580dc253e7" />

<img width="803" height="793" alt="image" src="https://github.com/user-attachments/assets/cce37e96-914d-4944-920f-9e5bca21a907" />




Este repositorio contiene la memoria de cálculo detallada y la plantilla automatizada en **PTC Mathcad Prime 10** para el análisis térmico de un intercambiador de calor de coraza y tubos comercial (**Serie D, Modelo TP-D4**).

El proyecto valida el rendimiento térmico de un enfriador de aceite hidráulico utilizando correlaciones empíricas rigurosas, sirviendo como una herramienta reutilizable para ingeniería de detalle y académica.

## 📋 Descripción del Proyecto

El objetivo es determinar el coeficiente global de transferencia de calor ($U$) y validar las temperaturas de salida de los fluidos (Aceite y Agua) para el intercambiador **Pilan® TP-D4**. Se modela un escenario real de enfriamiento de aceite hidráulico (ISO VG 46) utilizando agua como fluido refrigerante.

El cálculo compara dos metodologías de diseño para asegurar la consistencia de los resultados:
1.  **Método LMTD** (Diferencia de Temperatura Media Logarítmica).
2.  **Método $\varepsilon$-NTU** (Efectividad - Número de Unidades de Transferencia).

## 🔧 Especificaciones Técnicas del Equipo (TP-D4)

[cite_start]Basado en la ficha técnica del fabricante[cite: 1, 2, 10]:

| Parámetro | Valor | Descripción |
| :--- | :--- | :--- |
| **Tipo** | Casco y Tubos (Shell & Tube) | [cite_start]1 paso por carcasa, 3 pasos por tubos [cite: 4] |
| **Material Tubos** | Cobre | Alta conductividad térmica ($k \approx 401 W/m\cdot K$) |
| **Número de Tubos** | 125 | [cite_start]Disposición triangular (60°) escalonada [cite: 67, 75] |
| **Diámetro Carcasa** | [cite_start]162 mm | [cite: 10] |
| **Área de Transferencia** | 3.601 $m^2$ | Calculada en base a longitud efectiva |

## 🚀 Metodología de Cálculo

Este proyecto destaca por el uso de correlaciones avanzadas para obtener coeficientes convectivos precisos, superando las aproximaciones básicas de libros de texto.

### 1. Coeficiente Convectivo Externo (Lado Casco - Aceite)
Se modeló como flujo cruzado sobre un banco de tubos escalonados.
* [cite_start]**Correlación utilizada:** **Zhukauskas**[cite: 101].
* *Justificación:* Ideal para $Re < 2 \times 10^5$ y $Pr > 0.7$, considerando correcciones por número de filas ($C_1, C_2$).

### 2. Coeficiente Convectivo Interno (Lado Tubos - Agua)
Se analizó el flujo interno turbulento dentro de los 125 tubos.
* [cite_start]**Correlación utilizada:** **Gnielinski**[cite: 132].
* *Justificación:* Proporciona mayor precisión que Dittus-Boelter para regímenes de transición y turbulentos ($3000 < Re < 5 \times 10^6$), considerando la rugosidad y el factor de fricción de Darcy.

### 3. Validación de Resultados
El script de Mathcad resuelve iterativamente:
* Cálculo de resistencias térmicas (ensuciamiento, conducción, convección).
* Determinación del $U_{global}$.
* Cálculo del calor real ($Q_{real}$) mediante la efectividad del intercambiador ($\varepsilon$).

## 📂 Contenido del Repositorio

* `Calculo_Intercambiador_TPD4.mcdx`: **Archivo principal**. Hoja de cálculo editable en Mathcad Prime 10.
* `Datasheets/`: Carpeta con la ficha técnica original del fabricante (Serie D).
* `Docs/`: Exportación en PDF de los cálculos para visualización rápida sin software.

## 💻 Requisitos y Uso

Para editar o adaptar la plantilla:
1.  Necesitas **PTC Mathcad Prime 10** o superior.
2.  Descarga el archivo `.mcdx`.
3.  Las variables de entrada (Input Data) están resaltadas en amarillo (flujos másicos, temperaturas de entrada).
4.  El documento recalculará automáticamente:
    * Propiedades termofísicas (interpoladas).
    * Números adimensionales ($Re, Nu, Pr$).
    * Calor disipado y temperaturas finales.

> **Nota:** Esta plantilla puede adaptarse fácilmente para otros modelos de la serie (TP-D2, TP-D5, etc.) simplemente actualizando las dimensiones geométricas ($L, D_{shell}, N_{tubos}$) en la sección de "Parámetros Geométricos".

## 👤 Autor

**Jossimmar Barturen**
*Ingeniero Mecánico Eléctrico | Especialista en Termodinámica y CFD*

Este proyecto demuestra la aplicación de teoría avanzada de transferencia de calor en equipos industriales reales. Si tienes dudas sobre los cálculos o las correlaciones usadas, ¡abre un *issue* o contáctame!

---
*Referencias: Incropera, F. P., & DeWitt, D. P. "Fundamentals of Heat and Mass Transfer".*
