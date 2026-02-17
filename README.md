# 📊 Benford's Law Financial Analyzer

Un script en Python que verifica si el volumen de transacciones de activos financieros (Crypto/Stocks) cumple con la **Ley de Benford**.

## mathematics
La Ley de Benford establece que en muchos conjuntos de datos numéricos de la vida real, el primer dígito significativo es probablemente pequeño. La probabilidad de que un dígito $d$ sea el primero está dada por:

$$P(d) = \log_{10} \left( 1 + \frac{1}{d} \right)$$

Donde $d \in \{1, \dots, 9\}$.

## 🚀 Uso
El script descarga datos financieros reales usando `yfinance` y compara la distribución empírica con la distribución teórica esperada.

Desviaciones significativas pueden sugerir:
- Manipulación del mercado.
- Anomalías en los datos.
- Naturaleza no orgánica del activo.

## 🛠️ Tech Stack
- **Python** (NumPy, Matplotlib)
- **Data Source**: Yahoo Finance API

---
*Created by [TomasUrquiza]
