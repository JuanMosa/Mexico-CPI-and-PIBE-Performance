# Mexico's IPC and State GDP (PIBE) Performance by Presidential Administration

## Project Objective

Analyze the performance of the **IPC** (Índice de Precios y Cotizaciones, the main stock market index of the Mexican Stock Exchange, BMV) and see how it reacted in each presidential administration from 1994 onward.

While working on it, I added a second analysis: the **GDP growth of each state (PIBE)** in each presidential administration, to see how every state performed differently.

> **PIBE** = *Producto Interno Bruto Estatal* (state GDP). It is different from the national GDP (PIB), because it lets me compare each state separately.

## Dashboard

[View the interactive dashboard on Tableau Public](https://public.tableau.com/views/MexicosEconomicPerformancebyPresidentalAdministration/Dashboard1)

## Data Sources

- **IPC (`^MXX`):** daily closing prices from Yahoo Finance, downloaded with the `yfinance` library (December 1994 to June 2026).
- **PIBE per state:** public data from INEGI, in millions of pesos at 2018 prices (1980–2024; 2023 is revised and 2024 is preliminary).
  [INEGI – Tabulados](https://www.inegi.org.mx/app/tabulados/default.aspx?pr=19&vr=1&in=1&tp=20&wr=1&cno=1&idrt=3260&opc=p)

## Tools

- Python (Pandas, yfinance) in Google Colab
- Tableau Public

## Process

**IPC**
1. Downloaded the IPC prices with `yfinance`.
2. Cleaned the data: reset the multi-index columns, dropped the High, Low, Open and Volume columns, and renamed the columns.
3. Created a function that assigns each date to a presidential administration (Zedillo, Fox, Calderón, Peña Nieto, AMLO and Sheinbaum) and added it as a new column.

**PIBE per state**
1. Read the INEGI Excel file and removed the title rows and the header rows that were not data.
2. Converted the "Concepto" row into the column names.
3. Reshaped the table from wide format (one column per year) to long format (one row per state and year) with `melt`.
4. Cleaned the Year column (removed the "R" and "P" marks of 2023 and 2024 and converted it to integer), removed extra spaces in the state names, and removed the national total ("Estados Unidos Mexicanos").
5. Assigned each year to a presidential administration with a function.
6. Calculated the GDP growth of each state in each administration:
   `(last year − first year) / first year × 100`

## Output Files

- `IPC_And_MXPresidents Analysis.csv`: IPC prices with the presidential administration.
- `PIBE_per_state Analysis.csv`: state GDP in long format.
- `growth_by_president_state.csv`: GDP growth by state and presidential administration.
- `IPC_PIBE_Mexico.ipynb`: the full code.

## Example of What the Data Shows

In the AMLO administration (2019–2024), the GDP of **Campeche** fell about 12.7%, while the GDP of **Chiapas** grew about 11.7%, which shows how different the economic performance of each state was. These results come from the growth calculation described above.

## Notes and Limitations

- Administrations are defined by **calendar years** (for example, 2019–2024), although real terms begin on December 1.
- Growth is measured from the **first to the last year** of each administration, so the change from the previous year to the first year is not included.
- PIBE years before 1995 are labeled "No data" because they do not belong to any administration analyzed.
- The 2023 PIBE figures are revised and 2024 figures are preliminary (INEGI).

## Author

**Juan Antonio Moreno Sanchez** – Ingeniero Financiero | Data Analyst
[GitHub](https://github.com/JuanMosa) · morsanjuan@gmail.com
