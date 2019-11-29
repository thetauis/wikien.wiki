# Intro til R

## Generering av tilfeldige tall og Monte-Carlo metoder

## Lineære modeller

```R
model <- lm(Y~., data = data)

summary(model)
```
Eventuelt kan vi også bruke en glm. Denne gir også mulighet til å implementere regresjon med ulike link funksjoner.

## Bedre plottebibliotek
Standard funksjonen for plotting i R er underlegen *ggplot2*. 

```R
library(ggplot2)

```

## Andre metoder
Andre metoder for klassifikasjon og regresjon, og hvordan implementere de i R

### kNN

### Ridge og Lasso

### Bagging

### Boosting
En annen metode for prediksjon
Ideen bak boosting er "wisdom of the crowds". Vi begynner med en svak predikator, som fremdeles er bedre enn ren gjetting, som f.eks. et tre med en split (stump). Så vil vi iterativt bruke resultatene fra de svake predikatorene der vi gir mer vekt til observasjoner som er feilklassifisert.

```R
library(JOUSBoost)
```
### Nevrale Net