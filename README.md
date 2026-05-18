# Simulación HMM: Monitoreo Predictivo de Servidores

Este repositorio contiene la implementación de un Modelo Oculto de Markov (HMM) desarrollado en Python para simular y predecir el estado interno de un servidor (Óptimo/Degradado) basándose en las latencias de respuesta de su API HTTP.

## Contenido del Repositorio
* `Simulación HMM.ipynb`: Código fuente de la simulación. Incluye la ejecución documentada y las salidas visuales (tablas y gráficos generados por la simulación).
* `README.md`: Documentación e instrucciones del proyecto.

## Instrucciones de Ejecución

Para auditar o ejecutar esta simulación, no es necesario configurar un entorno local. Puedes hacerlo directamente en la nube:

1. Abre el notebook en Google Colab haciendo clic en el siguiente botón:
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1fBrygd0zaaAMlrwYaBfqSrmYFvtWsAro?usp=sharing)
2. En el entorno de Colab, selecciona **Entorno de ejecución > Ejecutar todo**.
3. El script importará `numpy`, `pandas` y `matplotlib` automáticamente y procesará los 50 ciclos de la cadena de Markov.

## Evidencias de Resultados

Las evidencias exigidas en la rúbrica de evaluación se encuentran documentadas de dos formas en este repositorio:

1. **Evidencia Estática (Notebook):** Al abrir el archivo `.ipynb` directamente aquí en GitHub, podrás visualizar en la parte inferior las tablas de datos y los gráficos resultantes de la última ejecución exitosa del modelo.
2. **Evidencia Dinámica (Video):** En el siguiente enlace se encuentra la demostración en video donde se explica el código paso a paso y se analiza el comportamiento del modelo estocástico:
👉 **[[video ](https://canva.link/2j4cc3ouhrlytzn)]**

## Conclusiones
Como se evidencia en las salidas del notebook, el algoritmo demuestra exitosamente cómo un estado interno 'Degradado' altera drásticamente la distribución estadística de las latencias, generando una concentración de errores tipo Timeout comprobable visualmente.
