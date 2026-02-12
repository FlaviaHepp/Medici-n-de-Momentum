# 📈Medición de Momentum

Identificación de Activos en Zona de Sobrecompra (RSI)

## 📌Descripción

Este proyecto identifica acciones que se encuentran en zona de sobrecompra utilizando el indicador técnico RSI de 14 períodos (RSI_14).

Se considera que un activo está en sobrecompra cuando su RSI supera el umbral de 70, lo que suele indicar:
- Exceso de presión compradora
- Mayor probabilidad de pausa, corrección o reversión
- Riesgo elevado para nuevas entradas largas

El análisis se realiza exclusivamente sobre la fecha más reciente disponible, por lo que está orientado a decisiones de trading actuales.

## 🧠Insight clave

- ¿Qué acciones presentan señales de sobrecompra extrema en el mercado hoy?

Estas señales no implican necesariamente una reversión inmediata, pero sí alertan sobre:
- Momentum potencialmente agotado
- Riesgo asimétrico desfavorable
- Necesidad de confirmación adicional antes de nuevas compras

## 📊Valor de negocio

Este análisis es útil para:

- Gestión de riesgo
Evitar entrar en activos con momentum excesivamente extendido.

- Toma de ganancias
Identificar candidatos para reducción o cierre de posiciones largas.

- Estrategias contrarias
Detectar activos donde buscar señales de reversión o divergencias.

- Screening de mercado
Obtener una vista rápida del “calor” del mercado actual.

## 🗂️Estructura de datos requerida

- indicadores_tecnicos
- ticker_id
- fecha
- rsi_14

## ⚙️Lógica del análisis

Filtro de momentum

Se seleccionan únicamente los activos con:
- RSI_14 > 70


*Estado actual del mercado*

Se restringe el análisis a la fecha más reciente disponible, asegurando relevancia operativa.

*Ordenamiento*

Los resultados se ordenan por RSI descendente para priorizar los casos más extremos.

## 📈Interpretación de resultados

- RSI muy alto (80+)
- Sobrecompra extrema
- Alto riesgo de corrección violenta
- RSI entre 70 y 80
- Momentum fuerte pero vulnerable
- Requiere confirmación con volumen, tendencia o volatilidad

Este listado no es una señal de venta automática, sino una alerta de condición de mercado.

## 🚀Posibles extensiones

Combinar RSI con:
- Divergencias de precio
- Kurtosis (riesgo de cola)
- Volumen decreciente
- Comparar sobrecompra por sector
- Medir persistencia del RSI alto (días consecutivos)
- Integrarlo como filtro previo a estrategias long-only

## 🧪Notas técnicas

Se recomienda indexar:

indicadores_tecnicos (ticker_id, fecha)

*El umbral de RSI (70) puede ajustarse según el activo o mercado.*

*Ideal como bloque base dentro de un sistema de señales más complejo.*

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.
