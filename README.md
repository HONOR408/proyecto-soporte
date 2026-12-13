# Análisis de tickets de soporte
Datos sintéticos, creados para práctica.

## Pregunta
¿Qué canal y categoría de atención presentan mayores tiempos de resolución y menor satisfacción del cliente, cómo se relacionan ambas variables y dónde se concentran los casos atípicos por agente? Este análisis ayuda a decidir dónde reforzar la capacidad operativa, revisar procesos lentos y auditar registros inusuales.

## Limpieza (qué hiciste y por qué)
El archivo original tenía **248 filas y 7 columnas**. Se aplicaron las siguientes decisiones en orden:
1. **Duplicados:** Eliminé **8 filas idénticas** con `drop_duplicates()` (quedando 240 filas) para no contar dos veces el mismo ticket.
2. **Canales:** Limpié espacios y unifiqué mayúsculas con `.str.strip().str.capitalize()` en **14 filas** sucias (como `"CHAT"` o `" Telefono"`), dejando exactamente 3 canales limpios (`Telefono`, `Chat` y `Correo`).
3. **Minutos como texto:** Convertí `minutos_resolucion` a número con `pd.to_numeric(..., errors="coerce")`, transformando **3 registros** con el texto `"sin dato"` en `NaN`.
4. **Nulos:** Eliminé las **7 filas** sin tiempo de resolución válido con `dropna(subset=["minutos_resolucion"])` (quedando **233 filas**), ya que sin ese dato no se pueden medir demoras. En cambio, conservé las **10 filas** con `NaN` en `satisfaccion` porque tienen tiempos válidos y pandas omite los nulos al promediar.
5. **Atípicos:** Identifiqué **4 tickets atípicos** por canal mediante la regla `1.5 × RIQ` y los marqué en la columna `atipico = True` sin borrarlos, para poder analizar tanto con mediana como comparando con y sin valores extremos.

## Hallazgos (con cifras)
* **Correo es el canal más lento y peor calificado:** Tiene una mediana de **49.0 minutos** (promedio **50.40 min**) y satisfacción promedio de **1.84**, frente a **Teléfono** (mediana **25.0 min**, satisfacción **3.31**) y **Chat** (mediana **16.0 min**, satisfacción **4.01**).
* **Concentración por categoría:** Los tiempos más altos se concentran en **Correo - Soporte técnico** (mediana **55.5 min**, satisfacción **1.10**) y **Correo - Facturación** (mediana **49.0 min**, satisfacción **1.72**), mientras que **Consultas** se resuelve rápido en todos los canales (**8.0 a 24.0 min**).
* **Asociación tiempo-satisfacción:** Al excluir los 4 atípicos, la correlación entre minutos y satisfacción pasa de **-0.29** a **-0.87** a nivel general, y se mantiene negativa dentro de cada canal (**Correo: -0.82**, **Teléfono: -0.76**, **Chat: -0.47**).
* **Atípicos por agente:** Los **4 casos extremos** (entre 252 y 426 minutos) se ubican en **Agente_04 (2 casos)**, **Agente_05 (1 caso)** y **Agente_02 (1 caso)**.

## Recomendaciones
1. **Reforzar y estandarizar respuestas en Correo (Soporte técnico y Facturación):** Crear plantillas de respuesta rápida y asignar apoyo adicional en el canal **Correo** para los casos de Soporte técnico y Facturación. *Métrica de éxito:* reducir la mediana de resolución de **Correo** de **49.0 min a menos de 30.0 min** y subir su satisfacción promedio de **1.84 a más de 3.0** en el próximo trimestre.
2. **Auditar registros atípicos y alertas de tiempo por agente:** Revisar los tickets que superan el límite superior por canal (como los **4 casos de 252 a 426 minutos** en **Agente_04, Agente_05 y Agente_02**) para corregir posibles errores de cierre en el sistema y escalar casos antes de superar los 60 minutos. *Métrica de éxito:* reducir a **0** los tickets atípicos por error de registro y bajar la tasa de casos fuera de rango del **1.7 % (4 de 233) a menos del 0.5 %**.

## Límites del análisis
* **Datos sintéticos y muestra moderada:** Son 233 registros útiles de práctica, por lo que los resultados orientan decisiones pero requieren validación con mayor volumen histórico real.
* **Asociación no implica causalidad:** La correlación negativa entre minutos y satisfacción muestra asociación, no prueba por sí sola que el tiempo sea la única causa (pueden influir la complejidad no medida del problema o las características propias de cada canal).
* **Posibles errores de registro en atípicos:** Existen tickets extremos (como 426 minutos con calificación 4) que requieren verificación operativa antes de tomar medidas sobre agentes individuales.
