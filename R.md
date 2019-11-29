# Intro til R
Her følger en introduksjon til flere ting i R.

## Generering av tilfeldige tall og Monte-Carlo metoder
R har innebygd funksjoner for å simulere fra mange ulike distribusjoner inkludert normalfordeling (*rnorm*) og uniform (*runif*). Hvis du ønsker å simulere fra en foredling som ikke har innebygd funksjon i R, er en god metode *Inverse Transform Sampling* (se STA510).

### Monte-Carlo integrasjon
Hvis vi har et bestemt integral med en tilsynelatende komplisert integrand er det mulig å tilnærme integralet med Monte-Carlo metoder. Hvis vi ønsker å tilnærme \theta = \int_{a}^{b} f(x)dx, vil \hat{\theta} = (b-a)/m\sum_{i=1}^{m}f(X_i) konvergere i sannsynlighet til \theta. Så ved å sample *m* verdier fra en uniform fordeling kan vi tilnærme integralet.

```R
#Tilnærming av et integral i R, e^x fra 2 til 4

m <- 100000
u <- runif(m, min = 2, max = 4)

theta.hat <- (4-2)*mean(exp(-u))
theta.hat
```

Dette vil alltid konvergere når m øker som følge av store talls lov, men den store utfordringen er at dette ofte tar veldig lang tid, spesielt hvis integralet er i flere dimensjoner. 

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
Standard funksjonen for plotting i R er underlegen *ggplot2*. For å bruke ggplot må dataene være lagret i dataframes.

```R
library(ggplot2)

#Veldig enkelt setup
x <- seq(1,10, 0.1)
Y <- rnorm(length(x)) + 2*sin(x) 

df <- data.frame(x = x, y = Y, f = 2*sin(x))

ggplot()+
  geom_point(data = df, aes(x = x, y = y), color = "orange")+
  geom_line(data = df, aes(x = x, y = f), color = "steelblue")

```

## Hypotesetesting
Det er også mulig å bruke R til å gjøre hypotesetester. Hvis vi ønsker å gjøre en hypotesetest om en variable i en model er signifikant er trolig det letteste å bruke *summary* funksjonen på den aktuelle modellen og se på *z-score*. Det er også mulig å bruke R for å gjøre andre hypotesetester.

### UMP tester (Karlin-Rubin theorem)
Klarer vi å finne en sufficent statistic for en parameter kan vi bruke Karlin-Rubin teoremet for å finne UMP (uniformly most powerful) test.


### Permutasjonstester
Se pensum for STA510

## Optimering og maksimum likelihood
En mye brukt estimator er maksimum likelihood estimatoren. Klarer vi å finne (log) likelihood funksjonen kan vi bruke R til å finne ML estimatene. Disse har flere gode egenskaper (se teori for ML).

```R
#Funksjoner for å finne minima i R

nlm(...)
optim(...) #Denne er som oftest den beste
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