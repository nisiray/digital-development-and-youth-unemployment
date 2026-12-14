![Project Banner](Screenshots/cover.svg)

# Digital Development and Youth Unemployment

![R](https://img.shields.io/badge/R-276DC3?style=flat)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat)
![Econometrics](https://img.shields.io/badge/Econometrics-4479A1?style=flat)
![Panel Data](https://img.shields.io/badge/Panel_Data-555555?style=flat)

## Project Overview

This project investigates the relationship between digital development and youth unemployment in high-income and upper-middle-income countries using panel data from 2014 to 2023.

The analysis combines panel data regression and binary outcome models to examine whether greater digital access is associated with lower youth unemployment, while accounting for economic, educational and demographic factors.

## Objectives

• Analyse the relationship between internet usage and youth unemployment rates.

• Evaluate the influence of economic, educational and demographic factors.

• Estimate the probability of achieving a low youth unemployment rate.

• Compare alternative econometric models and evaluate model assumptions.

• Identify limitations affecting the reliability of the findings.

## Tools and Technologies

R &emsp;&emsp;&emsp; Microsoft Excel

Panel Data Regression &emsp;&emsp;&emsp; Hypothesis Testing &emsp;&emsp;&emsp; Econometric Modelling

Logit Regression &emsp;&emsp;&emsp; Probit Regression &emsp;&emsp;&emsp; Model Diagnostics

## Dataset Overview

| Attribute | Description |
|---|---|
| Data Source | World Bank – World Development Indicators (WDI) |
| Period | 2014–2023 |
| Observations | 620 |
| Data Type | Panel Data |
| Country Groups | High-income and upper-middle-income countries |
| Dependent Variable | Youth unemployment rate |
| Main Explanatory Variable | Individuals using the internet (% of population) |
| Control Variables | Mobile cellular subscriptions, GDP per capita, tertiary school enrolment and urban population |
| Binary Outcome | 1 if youth unemployment is 14.9% or below; 0 otherwise |

## Methodology

1. Collection and preparation of panel data from the World Bank.
2. Exploratory data analysis and examination of descriptive statistics.
3. Development of Pooled OLS, Fixed Effects and Random Effects models.
4. Model selection using panel model specification tests and the Hausman test.
5. Evaluation of multicollinearity, heteroscedasticity, omitted variable bias and functional form misspecification.
6. Application of robust standard errors to account for heteroscedasticity.
7. Development of Linear Probability, Logit and Probit models for the binary outcome.
8. Comparison of classification accuracy, AIC and BIC, followed by interpretation of results.

## Project Preview

### Main Research Question
![Main Research Question](Screenshots/1.png)

### Continuous Dependent Variable
![Continuous Dependent Variable](Screenshots/2.png)

### Random Effects Model
![Random Effects Model](Screenshots/3.png)

### Binary Dependent Variable
![Binary Dependent Variable](Screenshots/4.png)

### Binary Outcome Models
![Binary Outcome Models](Screenshots/5.png)

### Model Comparison
![Model Comparison](Screenshots/6.png)

## Key Findings

- Analysed 620 observations covering the period from 2014 to 2023.
- Youth unemployment rates ranged from 0.30% to 65.45%, indicating substantial variation across countries.
- The Hausman test returned a p-value of 0.4725, supporting the selection of the Random Effects model over the Fixed Effects model.
- The Random Effects model achieved an R² of 0.16484 and was statistically significant overall (p < 0.001).
- Internet usage and GDP per capita showed statistically significant negative associations with youth unemployment in the initial Random Effects model.
- After applying robust standard errors, internet usage became statistically insignificant, while GDP per capita remained significant.
- Both Logit and Probit models achieved approximately 94.7% classification accuracy.
- The Probit model was selected based on its slightly lower AIC and BIC values.
- GDP per capita emerged as a key explanatory factor, suggesting that economic development may be associated with both digital access and lower youth unemployment.

## Limitations and Future Research

- Heteroscedasticity and potential omitted variable bias were identified in the regression analysis.
- Functional form misspecification remained unresolved despite alternative model specifications.
- Major economic disruptions during the study period may have influenced youth unemployment.
- The dataset ends in 2023 and does not capture more recent developments.
- Future research could incorporate additional explanatory variables, more recent data and alternative model specifications.

The findings indicate an association between digital development and youth unemployment but do not establish that digital development alone causes lower unemployment.

## Project Files

| Resource | Link |
|---|---|
| Research Presentation | [View PDF](Presentation/1785427454033.pdf) |

## Data Sources

- World Bank – [World Development Indicators (WDI)](https://databank.worldbank.org/source/world-development-indicators)
- World Bank – [Worldwide Governance Indicators (WGI)](https://www.worldbank.org/en/publication/worldwide-governance-indicators) – Referenced in the omitted variable bias analysis.

## Contributors

**Group 02**

1. Abepala M.D.S.
2. Athapaththu S.A.
3. Koswatta S.M.N.Y.
4. Nethusahan W.D.
5. Sathsara H.A.S.
6. Zaka M.Z.A.

## Academic Context

Completed as an econometric research project as part of the Bachelor of Business Science (Hons) degree at the University of Moratuwa.
