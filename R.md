# Intro til R

## Generering av tilfeldige tall og Monte-Carlo metoder
R har innebygd funksjoner for å simulere fra mange ulike distribusjoner inkludert normalfordeling (*rnorm*) og uniform (*runif*). Hvis du ønsker å simulere fra en foredling som ikke har innebygd funksjon i R, er en god metode *Inverse Transform Sampling* (se STA510).

### Monte-Carlo integrasjon

TBA

### Bootstrap
Bootstrap er en metode for å simulere at vi har mer data en det vi virkelig har. I bootstrap metoder lager vi *B* nye datasett ved å sample fra det originale datasettet med tilbake legging. Vi kan da bruke de bootstrap samplene til å gjøre inferens på parametere i den opprinnelige fordelingen. Det er også mulig å bruke bootstrap til å finne ideelle tuning parametere, som et alternativ til cross-validation. Det vi da gjør er å se på gjennomsnittlig out-of-sample error over alle bootstrap samples, under f.eks. mean square loss, for hver mulige verdi av tuning parameteren, og velger den med lavest feil.

```R
#Creating a bootstrap sample
B <- 100 #Number of bootstrapsamples
X <- rnorm(100)

bootstrapsamples <- list()

for(i in 1:B){
bootstrapsamples[[i]] <- sample(x = X, size = length(X), replace = T)
}
```

### MCMC
TBA

## Lineære modeller

```R
model <- lm(Y~., data = data)

summary(model)
```
Eventuelt kan vi også bruke en glm. Denne gir også mulighet til å implementere regresjon med ulike link funksjoner og responser som ikke nødvendigvis er normalfordelte.

```R
model <- glm(Y~., data = data, family = "binomial")
```
Med *family = "gaussian"* får vi vanlig lineær regresjon, og *family = "binomial"* gir logistikk regresjon. Det er også mulig å bruke andre familier (men må være en del av eksponensialfamilen?) [liste over familier for glm](https://www.rdocumentation.org/packages/stats/versions/3.6.1/topics/family). Husk at for å bruke disse må responsvariablene være iid.
[glm documentation](https://www.rdocumentation.org/packages/stats/versions/3.6.1/topics/glm) 

## Bedre plottebibliotek
Standard funksjonen for plotting i R er underlegen *ggplot2*. 

```R
library(ggplot2)

```

## Andre metoder
Andre metoder for klassifikasjon og regresjon, og hvordan implementere de i R

### kNN
TBA
### Ridge og Lasso
Penalized regression
### Bagging
TBA
### Boosting
En annen metode for prediksjon
Ideen bak boosting er "wisdom of the crowds". Vi begynner med en svak predikator, som fremdeles er bedre enn ren gjetting, som f.eks. et tre med en split (stump). Så vil vi iterativt bruke resultatene fra de svake predikatorene der vi gir mer vekt til observasjoner som er feilklassifisert.

```R
library(JOUSBoost)
```
### Nevrale Net
Nevrale nettverk er veldig i mote, men tar ofte lang tid å trene.

```R
library(nnet)
library(neuralnet
```