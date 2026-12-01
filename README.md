# México-fuel-prices-analyst
##### | Gabriel Varela Tavares | Data Analyst | Python | SQL
## Historical analysis of fuel prices in Mexico (2017–2026) and 2027 forecasting using Python, inflation data, and SARIMAX.
### Introduction / Introducción

---EN

This project was born out of curiosity to explore, understand, and characterize the behavior of fuel prices in Mexico, motivated by the recent rise in fuel prices. It has no political agenda; rather, it is part of an effort to uncover the truth behind these price fluctuations.
With today's computational tools, we can explore aspects of this issue beyond what is presented in the news media and examine how international events influence the Mexican economy.
The work you are about to read uses unaltered data obtained from official sources, allowing readers to independently access the original datasets and reproduce the analysis.
This study includes data transformation and local data storage, followed by Exploratory Data Analysis (EDA). Finally, it presents forecasts of monthly inflation for 2027, along with projected prices for Regular (Magna), Premium gasoline, and Diesel throughout 2027, using the SARIMAX time-series forecasting model.


--ESP

Este trabajo se realizó partiendo de la curiosidad por conocer, comprender y caracterizar el comportamiento de los precios de los combustibles en México, derivada de la reciente alza en los precios de los combustibles. No se tiene fines políticos, sino como parte de la búsqueda de la verdad detrás de ellos. 
Con las herramientas informáticas actuales podemos acceder a otra parte del tema que los espacios informativos nos cuentan y cómo otros eventos internacionales influyen dentro de la economía mexicana. 
El trabajo que estás a punto de leer contiene datos sin alteraciones extraídos de fuentes oficiales por lo que puedes buscarlos y reproducir el análisis. 
Este breve análisis contiene una transformación de datos y almacenamiento local de la información como también un análisis exploratorio de datos (EDA) y finalizamos con una predicción sobre la inflación 2027 al mismo tiempo que la predicción de los precios de las gasolinas regular-magna, premium y diésel para el año 2027 con el modelo estadístico de series temporales SARIMAX.

### Project Objectives

In this job aims to analize changes in fuel prices at gas stations in México from january 2017 to october 2026, focusing on three types of fuels, "Regular" gasoline, "Premium" gasonline and "Diésel". Additionally, the project examines fuel prices adjusted for inflation and explores how international political and economics events may influence fuel prices in México.

### Research Questions

This leads to the following reserch questions:

1. How did fuel prices change from month to month?
2. How much did fuel prices  change between January 2017 and October 2026?
3. What external factors might habe influenced fuel prices in México?
4. Is it possible to forecast monthly fuel prices for 2027?
5. How does the SARIMAX statistical forecasting model use historical data and projected inflation to estimate fuel prices for 2027?

### Data Sources

This project uses two datasets obtained from official Mexican government sources.

**1. Historical Fuel Prices — Comisión Nacional de Energía (CNE)**

- **Dataset:** Average daily and monthly fuel prices at service stations in Mexico.
- **Period:** January 2017 – October 2026.
- **Frequency:** Daily observations, subsequently aggregated into monthly averages.
- **Variables:** Date, Regular gasoline price, Premium gasoline price, and diesel price.
- **Unit:** Mexican pesos per liter (MXN/L).
- **Original format:** Excel (.xlsx).
- **Source:** [Official fuel price information — CRE/CNE](https://www.gob.mx/cne/articulos/consulta-de-datos-abiertos).

**2. Inflation Data — Instituto Nacional de Estadística y Geografía (INEGI)**

- **Dataset:** National Consumer Price Index (INPC), monthly inflation series.
- **Period:** January 2017 – October 2026.
- **Frequency:** Monthly.
- **Variable:** Monthly percentage change in the general consumer price index.
- **Unit:** Percentage (%).
- **Original format:** CSV.
- **Source:** [INEGI — Monthly Inflation](https://inegi.org.mx/app/indicesdeprecios/Estructura.aspx?ST=Inflaci%C3%B3n+Mensual&T=%C3%8Dndices+de+Precios+al+Consumidor&idEstructura=112001700020).

Both datasets were used to examine historical fuel price trends, calculate inflation-adjusted prices, and develop statistical forecasts for 2027.

### Methodology

The data were analyzed using Python. The main libraries and tools used to develop this analysis were:

1. **pandas:** Used for data extraction, transformation, and loading from locally stored files. It was also used to perform Exploratory Data Analysis (EDA) and identify patterns and characteristics in fuel price changes.
2. **NumPy:** Used to perform mathematical and numerical operations.
3. **Matplotlib:** Used to visualize the data and present the results obtained from the analysis.
4. **scikit-learn:** Used to evaluate the accuracy of the forecasting models through metrics such as Mean Absolute Error (MAE).
5. **statsmodels:** Used to develop the SARIMAX statistical forecasting models, analyze time-series behavior, and generate monthly inflation and fuel price forecasts for 2027.

### Exploratory Data Analysis (EDA)

The project began with data extraction from official government websites. The data were then transformed into a pandas DataFrame to facilitate data processing and analysis.
The first step was to visualize the historical data through plots to understand how fuel prices evolved in Mexico from January 2017 to October 2026. Therefore, this analysis could be updated to incorporate new observations and evaluate potential changes in the results.
The results show that nominal fuel prices generally increased between 2017 and 2026. However, a significant decline in fuel prices was observed during the COVID-19 pandemic period in 2020.

![Historical Fuel Prices](images/evolucion_precios_promedio.png)

Subsequently, the monthly average fuel prices were calculated for the entire study period and plotted to identify potential convergence points among the fuel price trends. The minimum and maximum annual percentage changes in fuel prices were calculated to examine the magnitude of price fluctuations. The results show that price increases were more frequent than decreases across the three fuel types during the study period.

![Maximum and minimum annual percentage changes in fuel prices](images/min_max_precios.png)

Between January 1, 2017, and October 31, 2026, nominal fuel prices increased across all three fuel types in Mexico. Premium gasoline recorded the largest percentage increase (60.76%), followed by diesel (58.27%) and Regular gasoline (48.16%).
These results represent nominal price changes between two specific dates and do not account for inflation.

#### Nominal Fuel Price Changes (2017–2026)

| Fuel Type | Difference (MXN/L) | Increase (%) | Initial Price (MXN/L) | Initial Date | Final Price (MXN/L) | Final Date |
|:----------|-------------------:|-------------:|----------------------:|:-------------|--------------------:|:-----------|
| Regular Gasoline | 7.70 | 48.16% | 15.99 | 2017-01-01 | 23.69 | 2026-10-31 |
| Premium Gasoline | 10.81 | 60.76% | 17.79 | 2017-01-01 | 28.60 | 2026-10-31 |
| Diesel | 9.93 | 58.27% | 17.04 | 2017-01-01 | 26.97 | 2026-10-31 |

Over time, Regular and Premium gasoline prices generally followed similar upward trends. However, from 2025 onward, the price gap between the two fuels began to widen, becoming particularly pronounced in 2026, with Premium gasoline experiencing the larger price increase.

![Regular and Premium changes in fuel prices](images/diferencia_precios.png)

Throughout this analysis, a significant decline in fuel prices was observed during the COVID-19 pandemic in 2020. This behavior coincided with the economic disruptions associated with the pandemic. Furthermore, 2020 recorded the highest annual volatility in fuel prices during the 2017–2025 study period.

![Volatility in fuel annual prices](images/volatilidad.png)

The following chart shows how fuel prices changed during 2019, 2020, and 2021. While price movements were relatively gradual in 2019 and 2021, sharp price fluctuations were observed in 2020, helping to explain the higher volatility recorded that year.
Volatility does not indicate whether fuel prices increase or decrease; rather, it reflects the degree of variability in price changes, regardless of their direction.

![Fuel annual prices](images/media_precios_pandemia.png)

### Inflation-adjusted Prices

After adjusting fuel prices for inflation, the results reveal different trends across the three fuel types.

Although nominal prices increased between January 2017 and October 2026, Regular gasoline experienced a **5.76% decrease in its real price**. In contrast, Premium gasoline and diesel recorded real price increases of **2.22% and 0.65%**, respectively.

These findings demonstrate the importance of distinguishing between nominal and inflation-adjusted prices when analyzing historical fuel price trends.

#### Inflation-Adjusted Fuel Prices (2017–2026)

| Fuel Type | Jan. 2017 Nominal (MXN/L) | Jan. 2017 Real (MXN/L) | Oct. 2026 Nominal / Real (MXN/L) | Real Price Change (%) |
|:----------|--------------------------:|-----------------------:|---------------------------------:|----------------------:|
| Regular Gasoline | 16.01 | 25.14 | 23.69 | -5.76% |
| Premium Gasoline | 17.81 | 27.98 | 28.60 | +2.22% |
| Diesel | 17.07 | 26.81 | 26.99 | +0.65% |

*Note: Real prices are expressed in October 2026 Mexican pesos using an inflation index reconstructed from INEGI monthly inflation rates. The comparison uses monthly average prices for January 2017 and October 2026.*

The following chart, titled "Gasolina Regular: Precio Nominal vs. Real," shows how Regular gasoline prices have changed over time.
The blue line represents nominal fuel prices, while the orange line shows inflation-adjusted prices expressed in October 2026 Mexican pesos. This comparison allows us to understand how the real value of gasoline prices has evolved over the study period.
In addition, the black dashed vertical line marks the beginning of the Mexican government's fuel price stabilization agreement in 2025, which aims to keep Regular gasoline prices below 24 MXN per liter at participating gas stations.
However, this agreement does not necessarily mean that all gasoline prices are permanently regulated or that government support is provided only when prices exceed 24 MXN per liter. The observed price stability may be associated with this policy, but the chart alone cannot establish a causal relationship.

![Regular fuel prices](images/regular_nominal_real.png)

### Forecasting with SARIMAX

In this section, the analysis shifts from historical data exploration to forecasting, aiming to provide new insights into fuel price behavior and to understand how price increases and decreases may be associated with inflation.
Additionally, the study explores whether monthly inflation itself can be forecast and whether these inflation projections can be used to estimate fuel prices for 2027 using the SARIMAX statistical forecasting model.


#### Forecasting Inflation with SARIMAX

Historical inflation data were analyzed to understand how inflation has evolved over time. As discussed in the previous section, the comparison between nominal and inflation-adjusted fuel prices revealed important differences, highlighting the role of inflation in understanding price behavior.
Building on these findings, the historical inflation data were used to develop a forecasting model for 2027. For this purpose, SARIMAX, a statistical time-series forecasting model, was employed.
To evaluate its predictive performance, the model was first trained using historical data from 2017 to 2024. It was then used to forecast monthly inflation from January 2025 to October 2026, allowing its predictions to be compared with the inflation rates actually observed during that period.
The following chart illustrates this comparison. The blue line represents the observed monthly inflation rates, while the orange line shows the corresponding SARIMAX forecasts.
Additionally, the black dashed vertical line marks the escalation of the conflict involving Iran and the disruption of maritime traffic through the Strait of Hormuz in late February 2026. These events introduced uncertainty into international energy markets and provide relevant geopolitical context for interpreting the economic conditions of that period.

![Inflation](images/inflacion_mensual.png)

#### Forecasting Reguar and Premium prices with SARIMAX

To assess the reliability of the SARIMAX model, the same methodology used for inflation forecasting was applied to estimate Regular and Premium gasoline prices.
The following charts illustrate the behavior of both fuel types by comparing observed prices with model predictions. The black dashed vertical line marks the beginning of the forecasting period, while the orange line represents observed nominal prices and the green dashed line shows the estimated gasoline prices.
It is also important to recall that, in late February 2026, an international conflict contributed to a sharp increase in fuel prices, highlighting the influence of geopolitical events on energy markets.

**Regular Gasoline**

![Regular Gasoline Forecast](images/pronostico_regular.png)

**Premium Gasoline**

![Premium Gasoline Forecast](images/pronostico_premium.png)


### Results and Discussion

#### 1. Regular Gasoline Price Forecast

Building on the historical analysis of fuel prices and inflation, this section presents the estimated behavior of gasoline prices throughout 2027.
The forecasting process was carried out in two stages. First, monthly inflation was projected using the SARIMAX statistical model. These inflation estimates were then incorporated as an external variable into a second SARIMAX model to forecast future fuel prices.
For Regular gasoline, the results suggest that nominal prices may remain relatively stable throughout 2027, fluctuating around **23.50 MXN per liter**. This projection reflects the historical patterns identified by the model, including the price behavior observed through October 2026.

![Regular Gasoline Forecast 2027](images/resultados_regular.png)

#### 2. Regular Gasoline: 95% Forecast Interval

The light-blue shaded area surrounding the forecast represents the model's **95% forecast interval**, which illustrates the uncertainty associated with future price estimates.
As the forecasting horizon extends further into 2027, the interval becomes wider, reflecting greater uncertainty about future prices.
This interval should not be interpreted as a guarantee that gasoline prices will remain within these boundaries. Instead, it represents a statistical estimate based on the model's assumptions and the projected inflation values.

![regular Gasoline Forecast_2027](images/resultados_regular_confianza.png)


#### 3. Premium Gasoline Price Forecast

Similarly, the historical behavior of Premium gasoline was analyzed using the SARIMAX model, incorporating the previously estimated monthly inflation rates for 2027.
Unlike Regular gasoline, Premium experienced a substantial price increase during 2026. Nevertheless, after incorporating the latest available observations, the model projects that Premium gasoline prices may stabilize at approximately **28.40 MXN per liter** throughout 2027.
This result suggests that, under the historical patterns captured by the model, the sharp increase observed in 2026 is not expected to continue at the same rate during the forecasting period.

![Premium Gasoline Forecast 2027](images/resultados_premium.png)


#### 4. Premium Gasoline: 95% Forecast Interval

As with Regular gasoline, the Premium forecast includes a 95% forecast interval, represented by the light-blue shaded area.
This interval provides a range of potential price outcomes under the statistical assumptions of the SARIMAX model. Its gradual expansion over time reflects increasing uncertainty as predictions extend further into the future.
Although the central forecast suggests relatively stable prices, actual market conditions may cause future observations to differ from these estimates.

![Premium Gasoline Forecast](images/resultados_premium_confianza.png)

#### Forecast Limitations and Economic Considerations

These forecasts should not be interpreted as guaranteed future prices. They represent statistical projections based on historical fuel prices and estimated inflation, rather than predictions of future geopolitical or economic events.
If international energy markets remain relatively stable and no major disruptions occur, fuel prices could follow trajectories similar to those estimated by the models.
However, improvements in economic conditions, energy supply, or transportation costs could contribute to lower fuel prices. Conversely, armed conflicts, disruptions to international trade routes, or interruptions in fuel production could place upward pressure on prices.
These events may affect Mexico even when the country is not directly involved in the conflicts, particularly through changes in international energy prices and supply chains.
Therefore, the forecasts should be understood as **conditional estimates based on the information available through October 2026**, rather than definitive predictions of economic conditions in 2027.

Furthermore, the forecast intervals do not fully account for uncertainty in the inflation projections used as inputs. Unexpected economic or geopolitical events could lead to outcomes beyond the estimated ranges.























