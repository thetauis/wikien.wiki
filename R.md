# Intro til R
Her følger en introduksjon til flere ting i R. Her antas det kjennskap til hvordan R håndterer data i vektorer og data frames. De fleste funksjonene som blir brukt her er hentet fra ulike biblioteker

[Søkemotor for ekstra CRAN pakker](https://rseek.org/)

Disclaimer: Det er mulig at det er feil i det som står skrevet her.

## Generering av tilfeldige tall og Monte-Carlo metoder
R har innebygd funksjoner for å simulere fra mange ulike distribusjoner inkludert normalfordeling (*rnorm*) og uniform (*runif*). Hvis du ønsker å simulere fra en foredling som ikke har innebygd funksjon i R, er en god metode *Inverse Transform Sampling* (se pensum for STA510).

### Monte-Carlo integrasjon
Hvis vi har et bestemt integral med en tilsynelatende komplisert integrand er det mulig å tilnærme integralet med Monte-Carlo metoder. Hvis vi ønsker å tilnærme \theta = \int_{a}^{b} f(x)dx, vil \hat{\theta} = (b-a)/m\sum_{i=1}^{m}f(X_i) konvergere i sannsynlighet til \theta. Så ved å sample *m* verdier fra en uniform fordeling kan vi tilnærme integralet.

```R
#Tilnærming av et integral i R, e^-x fra 2 til 4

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

For og lage enkle lineære modeller bruker vi *lm* funksjonen.
```R
data(mtcars) #Bruker et standard dataset
head(mtcars)

                   mpg cyl disp  hp drat    wt  qsec vs am gear carb
Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1

```
Basert på disse dataene, kan vi lage flere ulike modeller. Ofte vil vi være interessert i en model basert på alle dataene

```R
model_full <- lm(mpg~., data = mtcars) #For full model use "." as formula 
summary(model_full) #Gir sammendrag av modellen
```

Eventuelt kan vi også bruke en glm. Denne gir også mulighet til å implementere regresjon med ulike link funksjoner og responser som ikke nødvendigvis er normalfordelte.

```R
model <- glm(mpg~., data = mtcars, family = "binomial")
```
Med *family = "gaussian"* får vi vanlig lineær regresjon, og *family = "binomial"* gir logistikk regresjon. Det er også mulig å bruke andre familier (men må være en del av eksponensialfamilen?) [liste over familier for glm](https://www.rdocumentation.org/packages/stats/versions/3.6.1/topics/family). Husk at for å bruke disse må responsvariablene være iid.
[glm documentation](https://www.rdocumentation.org/packages/stats/versions/3.6.1/topics/glm) 

## Bedre plottebibliotek
Standard funksjonen for plotting i R er underlegen *ggplot2*. ggplot henter alle data fra dataframes. For å starte et plot skriver vi følgende kode i R.

```R
library(ggplot2)
ggplot()+
```
Dette vi initialisere et "ggplot enviroment" som vi kan lage plottet over. Vi inkluderer "+" på slutten for å indikere at plottet vil inneholde flere elementer.

Hvis vi kun ønsker å plotte linjer og punkter kan det gjøres på denne måten.
```R
library(ggplot2)

#Veldig enkelt setup, så vi har et resultat og vise til
x <- seq(1,10, 0.1)
Y <- rnorm(length(x)) + 2*sin(x) 

df <- data.frame(x = x, y = Y, f = 2*sin(x))

ggplot()+
  geom_point(data = df, aes(x = x, y = y), color = "orange")+
  geom_line(data = df, aes(x = x, y = f), color = "steelblue")
```
Resultatet blir da følgende

![](https://github.com/pedernv/stuff/blob/master/example1.png)

"geom_point()" lager alle punktene, og "geom_line()" lager linjen. Vi legger merke til at strukturen er den samme for begge. Vi starter med "data = df", som viser at dataene vi baserer plottet på er hentet fra data framen *df*. Videre har vi *aes()*. Denne funksjonen spesifiserer hva som skal plottes langs x-aksen og y-aksen, og vi gir den navn fra dataframen spesifisert, så løser *ggplot* resten.

Det er også mulig å utvide og legge til navn på aksene og plottet
```R
library(ggplot2)

#Veldig enkelt setup, så vi har et resultat og vise til
x <- seq(1,10, 0.1)
Y <- rnorm(length(x)) + 2*sin(x) 

df <- data.frame(x = x, y = Y, f = 2*sin(x))

ggplot()+
  geom_point(data = df, aes(x = x, y = y), color = "orange")+
  geom_line(data = df, aes(x = x, y = f), color = "steelblue")+
  xlab("Navn på x-aksen")+
  ylab("Navn på y-aksen")

```

Ikke dårlig, men ggplot kan gjøre så mye mer. ggplot er veldig greit å bruke hvis vi ønsker å legge flere linjer i samme plot. Her følger et eksempel på hva som er mulig å gjøre. Tilsvarende ville trolig vært mye vanskeligere å få til med standard plottebiblioteket i R. Ikke legg for mye vekt på hva de ulike linjene betyr, dette er ment som demo (og litt fordi jeg er veldig fornøyd med resultatet). Fra koden ser vi at vært element begynner med en "geom_", som er standard for ggplot2. Et enkelt google søk vil vise mye av det andre som er mulig med ggplot2, hvis en er interessert i å se hva annet som er mulig
```R
#Eksempel på hva som er mulig
ggplot()+
  geom_line(data = df_5, aes(x = ks, y = MSE, colour = "Avg. misclassified in\n each fold for 5-fold CV"))+
  geom_line(data = df_test, aes(x = ks, y = MSE, colour = "Misclassified on test set"))+
  geom_line(data = df_loo, aes(x = ks, y = MSE, colour ="Avg. misclassified in\n each fold for LOO CV"))+
  geom_hline(yintercept = test_error_5, linetype = "dashed")+
  geom_text(aes( 150, test_error_5, label = "Five fold test error, k = 23", vjust = 1.1), size = 3)+
  geom_hline(yintercept = test_error_loo, linetype = "dashed")+
  geom_text(aes( 150, test_error_loo, label = "Leave one out test error, k = 48", vjust = -1.05), size = 3)+
  xlab("Number of neighbors")+
  ylab("Misclassification rate")+
  scale_colour_manual(name = "Method", values = c("Avg. misclassified in\n each fold for 5-fold CV"="steelblue",
  "Avg. misclassified in\n each fold for LOO CV"="greenyellow", "Misclassified on test set"="orange"))
```
![](https://github.com/pedernv/stuff/blob/master/kNN.PNG)
# Noe mer avansert R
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

Hvis vi har hvis vi har *n* iid gamma(a,b) r.v's, er det ikke alltid rett frem å finne ML estimatorene analytisk (det inneholder en digamma). Vi kan dog finne den i R.

```R
#Vi kan skrive den negative log-likelihooden til disse dataene på denne måten
ll_gamma <- function(theta, x = x){
  a <- theta[1]
  b <- theta[2]
  
  n <- length(x)
  x_sum <- sum(x)
  x_log_sum<- sum(log(x))
  
  ll <- n*log(b**a/gamma(a))+(a-1)*x_log_sum-b*x_sum
  return(-ll) #legger in "-" fordi vi finner minima
}

#Gitt at vi har disse observasjonene
x <- rgamma(1000, shape = 1, rate = 2)

#Da kan vi finne observasjonene på denne måte
gamma_mle <- optim(par= c(1,1), ll_gamma, x = x, hessian = T)
gamma_mle #Vil inneholde ML estimatene

#Inkluderer hessian = T for ¨å få med fisher informasjonen, den vil være nyttig hvis vi ønsker å lage konfidensintervaller
```
Dette er en metode for å finne ML estimatene basert på dataene. Disse vil konvergere til de faktiske parameterne, gitt det faktisk er en underliggende gamma fordeling

### EM-algoritmer
TBA

## Andre metoder
Andre metoder for klassifikasjon og regresjon, og hvordan implementere de i R.

### kNN
k nearest neighbors, kNN, er en metode som brukes for prediksjon som baseres på hva vi vet om de nærliggende observasjonene til punktet vi er interessert i. Detaljene på hvordan kNN fungerer vil ikke bli beskrevet her, men finnes på wikipedia. Det viktigste er at verdien i et punkt er et gjennomsnitt av de k nærmeste naboene. Det finnes en ferdig kNN funksjon i R (jeg tror den er i et av standard bibliotekene).k er her en såkalt tuning parameter, og vi må bestemme den før vi gjør noe mer. Denne kan bestemmes ved cross-validation.

```R
library(class)

#Cross validation for number of neighbors, based on 0-1 error
knn_cv <- function(X = data, n = nfolds, k = k, follow = F, s = 1){
  if(n<=1) stop("Number of folds <= 1")
  if(nrow(X) < n) stop("More folds than data")
  foldsize <- floor(nrow(X)/n)
  folds <- list()
  
  #For generalizing, need responses in the last column
  c <- ncol(X)
  set.seed(s) #for conistency/ debugging
  for(i in 1:n){
    index <- sample(1:nrow(X), replace = F, size = foldsize)
    folds[[i]] <- X[index,]
    
    X <- X[-index,]
  }
  
  #Remaining data gets added onto the fold
  if(nrow(X)%%n != 0){
    for(i in 1:nrow(X)%%n){
      folds[[i]] <- rbind(folds[[i]],X[i,])
    } 
  }
  
  cv_train_l <- list()
  cv_test_l <- list()
  
  for(i in 1:n){
    if(follow == T) print(i)
    cv_train_l[[i]] <- do.call("rbind",folds[-i])
    cv_test_l[[i]] <- folds[[i]]
  }
  #Compute average MSE for each k
  error_k <- list()
  
  
  for(j in 1:length(k)){
    #Compute MSE for each fold combination
    error_infold <- list()
    if(follow == T) print(j)
      
    for(i in 1:n){
        
      cv_train <- cv_train_l[[i]]
      cv_test <- cv_test_l[[i]]
        
      tmp <- knn(train = cv_train[,-c], test = cv_test[,-c], cl = cv_train[,c], k = k[j])
      error_infold[[i]] <- ifelse(tmp == cv_test[,c], 0, 1)
       
    }
      
    error_k[[j]] <- mean(unlist(error_infold))
  }
  return(error_k)
}
```

Det er dette som er den store utfordringen med kNN, se [her](https://www.rdocumentation.org/packages/class/versions/7.3-15/topics/knn) for dokumentasjonen for kNN funksjonen.


### Ridge og Lasso
Ridge og lasso er betinget regresjon, på godt norsk. Vi tar utgangspunkt i vanlig lineær regresjon, og betingeheten kommer fra at vi legger en en begrensing på summen av regresjonsparametrene. Disse metodene kombineres også i elastic net. Disse er ferdig implementer for oss i R med *glmnet* biblioteket. 

```R
library(glmnet)
library(glmnetUtils)
```
### Bagging
I Bagging, eller bootstrap aggregating, tar vi å fitter trær på bootstrap samples og aggregerer resultatene fra alle trærne.

For å lage trær i R
```R
library(rpart)
```

### Boosting
En annen metode for prediksjon
Ideen bak boosting er "wisdom of the crowds". Vi begynner med en svak predikator, som fremdeles er bedre enn ren gjetting, som f.eks. et tre med en split (stump). Så vil vi iterativt bruke resultatene fra de svake predikatorene der vi gir mer vekt til observasjoner som er feilklassifisert.

```R
library(JOUSBoost)
library(mboost)
```
### Nevrale Net
Nevrale nettverk er veldig i mote, men tar ofte lang tid å trene.

```R
library(nnet)
library(neuralnet) 
```

### Spline Interpolation
En vanlig metode i regresjons problemstillinger er lineær regresjon, og GLM, som er nevnt over. Et alternativ er Generalized Additive Models, GAMs. Et spesialtilfelle her er splines, som effektivt er stykkevis kontinuerlig polynomer.

## Statistikk og sannsynlighet 2 (STA500)
### Markov chains
```R
install.packages("markovchain")
install.packages("diagram")
library(markovchain) 
library(shape)
library(diagram)
```