# 📈 Proyecto 6 - Predicción de Ventas

**Autor:** Iván
**Proyecto:** Predicción de ventas mensuales (Series Temporales)

## 📋 ¿Qué hace este proyecto?

Predice cuánto va a vender una tienda en los próximos 6 meses según sus ventas de los últimos 2 años. Como lo que hacen Mercadona o Zara para saber cuánto stock pedir.

## 📊 Datos

- **24 meses de ventas** (2 años)
- Ventas entre 12.000€ y 29.500€ al mes
- Los meses de diciembre (mes 12 y 24) son los que más venden: 26.000€ y 29.500€ por Navidad

## 🤖 Modelo

Usé **Regresión Lineal** para aprender la tendencia de crecimiento.
Esto se llama Series Temporales: predecir el futuro usando el pasado.

## 💡 Predicción real

En el **mes 30 (dentro de 6 meses)** la tienda venderá:

### **25.762 €**

## 🛠️ Herramientas

- Python
- Pandas
- Scikit-learn (LinearRegression)
- Matplotlib
- Google Colab

## ✅ Conclusión

Las ventas tienen tendencia a subir con el tiempo, aunque con subidas y bajadas. Con este modelo la tienda puede saber cuánto va a ganar y preparar el stock y los empleados con antelación.
