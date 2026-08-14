# MLY1101 - Taller 1

**Nombre:** IgnacioCerda 
**Sección:** 001V MLY1101

**Pregunta u objetivo:** ¿Qué información puede obtenerse sobre las banderas, la geografía, la economía y el clima de los países y ciudades del mundo?

---

**API 1:** countries.dev — https://countries.dev/ (geografía, demografía y banderas: capital, región, población, área, idiomas, imagen de la bandera; reemplaza a restcountries.com v3.1, que fue deprecado)
**API 2:** World Bank Indicators API — https://api.worldbank.org/v2/ (economía: PIB per cápita por país)
**API 3:** Open-Meteo — https://open-meteo.com/ (clima actual: temperatura, humedad y viento en ~215 ciudades del mundo, combinando su API de geocodificación y su API de pronóstico)

**Registros API 1:** ~250 (countries.dev — total de países disponibles en la API)
**Registros API 2:** mínimo 200 (World Bank Indicators API, PIB per cápita, año 2023, con paginación)
**Registros API 3:** mínimo 200 (Open-Meteo, clima actual de ~215 ciudades consultadas)

*(Los números exactos quedan impresos en el notebook al ejecutarlo, ya que dependen del estado actual de cada API.)*

---

## Contenido del repositorio

```
MLY1101-Taller1-ApellidoNombre/
│
├── MLY1101_001V_T01_ApellidoNombre.ipynb   # Notebook con la extracción de las 3 APIs
├── dataset_api_1.csv                       # Dataset countries.dev (geografía/demografía/banderas)
├── dataset_api_2.csv                       # Dataset World Bank (PIB per cápita)
├── dataset_api_3.csv                       # Dataset Open-Meteo (clima actual por ciudad)
└── README.md
```

## Cómo reproducir los resultados

1. Abrir el notebook `MLY1101_001V_T01_ApellidoNombre.ipynb` en Google Colab.
2. Ir a **Entorno de ejecución → Ejecutar todas**.
3. El notebook vuelve a generar automáticamente los 3 archivos `dataset_api_*.csv`, sin necesidad de modificaciones manuales ni API keys.

Los 3 datasets se generan de forma **independiente**: no se integran, cruzan ni concatenan entre sí.
