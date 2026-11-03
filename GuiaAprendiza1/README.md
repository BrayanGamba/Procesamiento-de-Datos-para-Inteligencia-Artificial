# Proyecto Integrador – Valor de mercado de jugadores de la Bundesliga

Guía de aprendizaje Nº 1 · Procesamiento de Datos para Modelos de Inteligencia Artificial · SENA, Trimestre II

## Contenido

| Carpeta o archivo | Descripción |
|---|---|
| `Proyecto_Integrador_Bundesliga.ipynb` | Notebook de Google Colab: limpieza, EDA y consultas SQL (ya ejecutado) |
| `datasets/bundesliga_player.csv` | Dataset original (Kaggle, autor Oles04) |
| `resultados/` | Dataset limpio, diccionario de variables y resultados de cada consulta SQL (CSV) |
| `figuras/` | Gráficos del EDA y de las consultas |
| Reporte (documento APA) | Documento único con la solución de las actividades (agregar aquí el archivo exportado) |

## Cómo ejecutarlo

1. Abra `Proyecto_Integrador_Bundesliga.ipynb` en Google Colab.
2. Ejecute las celdas en orden. Si el CSV no está en el entorno, la primera celda pedirá subirlo (`datasets/bundesliga_player.csv`).
3. Los resultados se guardan en `resultados/` y los gráficos en `figuras/`.

## Preguntas de negocio

1. ¿Qué clubes y qué posiciones concentran el mayor valor de mercado de la liga?
2. ¿A qué edad se alcanza el mayor valor y cuánto se aleja el valor actual del máximo histórico?
3. ¿Qué clubes tienen más valor en jugadores con contrato que vence en 2023?

## Supuestos

- `price` y `max_price` están en millones de euros (por confirmar en la ficha del dataset).
- La fecha de captura se estima en enero de 2023 (última fecha de ingreso a un club).
- Las comparaciones entre clubes usan solo el primer equipo (se excluyen filiales y juveniles).
