
# Hourly data of energy supply and demand curves. 

This repository contains hourly data on supply and demand curves in the Spanish day-ahead electricity market (years 2021 and 2022). 
Source: https://www.omie.es/es/market-results/daily/daily-market/aggragate-suply-curves?
The data were used in the paper "A sustainable electricity market design: Application to the Iberian market",
Andrés Dorado Galatoire, Fernando Núñez, Ángel Arcos-Vargas (2024). Journal of Cleaner Production, 480, 144032. https://doi.org/10.1016/j.jclepro.2024.144032

## How to cite this project 

If you use this project in your work, please cite it as: 
Fernando Núñez, Ángel Arcos-Vargas (2024). Database on hourly electricity supply and demand curves in the Spanish wholesale market: 2021-2022 (Version 1.0). https://github.com/fnunezh-US/Day-ahead-OMIE/tree/main

The STATA files yr2021.dta (16,541,930 observations) and yr2022.dta (17,080,002 observations) contains information on each point of the energy supply and demand curves (hourly curves). Both curves are constructed cumulatively using those prices at which bids to buy (demand) or sell (supply) energy are made. The notation used is as follows:

1. Date
2. HourDay: Hour of the day
3. EqPrice: Equilibrium price (MWh)
4. EqEnerg: Equilibrium quantity (MWh)
5. BidPrice: Bid price (purchase or sale)
6. SupplyCurve: Hourly energy supply curve
7. DemandCurve: Hourly energy demand curve

Link to data: https://drive.google.com/file/d/1kGM0mDRWJyuBQfoIaQ6vCHSmoqZQJY8a/view?usp=drive_link

This publication is part of the project **PID2020-116433RB-I00**, 
funded by **Ministerio de Ciencia e Innovación, Government of Spain**.
Título: Modelos, Herramientas y Escenarios hacia un Sistema Eléctrico Libre de Carbono.
Main researches: José Luis Martínez Ramos / Ángel Arcos Vargas.
Type of Project/Aid: Plan Estatal 2017-2020 Retos - Proyectos I+D+i.
Reference: PID2020-116433RB-I00.
Start date: 01-09-2021.
Ende date: 31-08-2024



