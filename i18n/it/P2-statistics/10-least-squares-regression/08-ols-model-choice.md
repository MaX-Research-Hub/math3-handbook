---
title: Scegliere un modello
source: content/P2-statistics/10-least-squares-regression/08-ols-model-choice.md
source_hash: "683b0db7"
translator: agent
reviewed_by: ""
---

Un modello più grande si adatta sempre meglio ai dati a disposizione. Un polinomio di grado $n - 1$ passa per tutti gli $n$ punti e ha tutti i residui uguali a 0. Ma un modello serve per dati nuovi, e un modello che segue il rumore dei vecchi dati predice male i dati nuovi. Questa sezione misura quell'errore senza dati nuovi.

## L'errore di addestramento diminuisce

Aggiungere una colonna a $X$ ingrandisce lo spazio delle colonne, e la proiezione su uno spazio più grande è almeno altrettanto vicina a $\mathbf{Y}$. Quindi RSS non aumenta mai quando si aggiunge una colonna (@exr:ols-add-column), e $R^2$ non diminuisce mai. Il residuo quadratico medio $\frac{\operatorname{RSS}}{n}$ si chiama **errore di addestramento**, ed è una pessima guida per scegliere la dimensione di un modello.

La @fig:ols-overfit mostra 15 punti simulati dalla curva $\sin(\pi x)$ con rumore di deviazione standard $0.3$, adattati con polinomi di grado da 0 a 9. L'errore di addestramento diminuisce da $0.48$ al grado 0 a $0.011$ al grado 9. Il polinomio di grado 9 si piega per seguire i singoli punti e, tra loro, oscilla lontano dalla curva. Seguire in questo modo il rumore si chiama **sovradattamento**.

::: figure fig:ols-overfit (Sovradattamento) {fig=p2-ols-overfit width=0.8}
Quindici punti simulati con $y = \sin(\pi x) + 0.3z$. (a) I polinomi dei minimi quadrati di grado 1, 3 e 9. (b) L'errore di addestramento $\frac{\operatorname{RSS}}{n}$ e l'errore di validazione incrociata CV al variare del grado. L'errore di addestramento diminuisce; CV è minimo al grado 3.
:::

## R quadro aggiustato

Una correzione consiste nel dividere ogni somma di quadrati per i propri gradi di libertà. Il **R quadro aggiustato** è
$$ \bar R^2 = 1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)} = 1 - (1 - R^2)\frac{n - 1}{n - p} . $$
Il numeratore è $s^2$, uno stimatore non distorto di $\sigma^2$ quando il modello è valido, e il denominatore è la varianza campionaria degli $Y_i$. Una nuova colonna aumenta $\bar R^2$ solo se riduce $s^2$. Per i dati della @fig:ols-overfit, $\bar R^2$ vale $0.744$ al grado 1 e $0.937$ al grado 3. Ma raggiunge $0.948$ al grado 8, quindi qui non protegge dal sovradattamento. La penalità $\frac{n-1}{n-p}$ è troppo debole quando un modello può seguire i singoli punti.

## Validazione incrociata leave-one-out

Un modo diretto di provare un modello su dati nuovi è metterne da parte alcuni. Escludi un punto, adatta il modello agli altri $n - 1$ e prevedi il punto escluso. Ripeti per ogni punto.

::: definition def:ols-loocv (Validazione incrociata leave-one-out)
Sia $\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$ la previsione di $Y_i$ ottenuta dall'adattamento senza l'osservazione $i$. L'errore di **validazione incrociata** leave-one-out (cioè «lasciane fuori uno») del modello è
$$ \operatorname{CV} = \frac1n\sum_{i=1}^n \big(Y_i - \hat y_{(i)}\big)^2 . $$
:::

::: lean def:ols-loocv
:::

Ogni errore di previsione è onesto: il punto $i$ non ha partecipato alla propria previsione. Mervyn Stone studiò la validazione incrociata nel 1974, sia per scegliere un modello di previsione sia per valutarlo [@stone1974]. La definizione richiede $n$ adattamenti, ma per i minimi quadrati ne basta uno.

::: theorem thm:ols-loocv-shortcut (La scorciatoia per la validazione incrociata leave-one-out)
Se la matrice del disegno, tolta una riga qualsiasi, ha ancora rango $p$, allora
$$ Y_i - \hat y_{(i)} = \frac{e_i}{1 - h_{ii}} , \qquad \operatorname{CV} = \frac1n\sum_{i=1}^n \Big(\frac{e_i}{1 - h_{ii}}\Big)^2 . $$
:::

::: proof
La prima formula è la seconda parte del @lem:ols-delete-one. Eleva al quadrato, somma su $i$ e dividi per $n$.
:::

::: lean thm:ols-loocv-shortcut
:::

La scorciatoia mostra come la validazione incrociata penalizza il sovradattamento. Il residuo $e_i$ è piccolo per un punto con un valore di leva grande, perché l'adattamento lo segue, e il fattore $\frac{1}{1 - h_{ii}}$ compensa. In un polinomio di grado elevato, i valori di leva agli estremi tendono a 1; nella @fig:ols-overfit il valore di leva massimo è $0.55$ al grado 3 e $0.999$ al grado 9.

::: algorithm alg:ols-loocv (Validazione incrociata leave-one-out con la scorciatoia)
In ingresso: una matrice del disegno $X$ di rango $p$ e una risposta $\mathbf{y}$. In uscita: l'errore CV.

1. Fattorizza $X = Q_1R$ con la QR di Householder (@alg:ols-qr) e risolvi $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$.
2. Calcola i residui $e_i = y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}$ e i valori di leva $h_{ii}$, cioè i quadrati delle lunghezze delle righe di $Q_1$.
3. Restituisci $\frac1n\sum_i \big(\frac{e_i}{1 - h_{ii}}\big)^2$.
:::

Nel pacchetto `examples/P2/regress`, `Fit` esegue i primi due passi e il metodo `LOOCV` del modello adattato esegue il terzo:

```go file=examples/P2/regress/regress.go region=loocv
sum := 0.0
for i, e := range m.Resid {
    d := e / (1 - m.Hat[i]) // the error of the fit without point i
    sum += d * d
}
return sum / float64(m.N)
```

Un test del pacchetto lo verifica confrontandolo con `BruteLOOCV`, che riadatta il modello $n$ volte.

::: example ex:ols-spring-cv (Validazione incrociata per la molla)
Per la molla, i residui sono $-0.2, -0.1, 1.0, -0.9, 0.2$ e i valori di leva sono $0.6, 0.3, 0.2, 0.3, 0.6$. Gli errori di previsione senza ogni punto sono $-0.5, -0.143, 1.25, -1.286, 0.5$, e $\operatorname{CV} = 0.747$. L'errore di addestramento è $\frac{1.9}{5} = 0.38$, circa la metà. I punti estremi hanno residui piccoli ma errori di previsione grandi, perché la retta li segue.
:::

Nella @fig:ols-overfit, CV scende al suo valore minimo $0.045$ al grado 3 e sale a $0.87$ al grado 9. Non cresce in modo monotono: al grado 8 vale $0.107$, e ci ricorda che anche CV è una stima rumorosa. La validazione incrociata sceglie anche il $\lambda$ della regressione ridge, con la matrice cappello $X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$ al posto di $H$.

## Ricampionamento

Quando gli errori non sono normali, il ricampionamento stima la legge di $\hat{\boldsymbol{\beta}}$ a partire dai dati. Nel bootstrap delle coppie, si estraggono a caso con reinserimento $n$ righe di $(X, \mathbf{y})$, si riadatta e si ripete molte volte; la dispersione dei coefficienti riadattati stima i loro errori standard. Nel bootstrap dei residui, si mantiene $X$ fissa e si formano nuove risposte $\hat{\mathbf{y}} + \mathbf{e}^*$, dove $\mathbf{e}^*$ estrae con reinserimento $n$ residui. Il primo metodo permette varianze diverse; il secondo richiede varianze uguali. Il Capitolo 9 tratta il bootstrap in generale.

::: pitfall pit:ols-select-then-test (Gli intervalli dopo aver scelto un modello sono troppo corti)
Supponi di scegliere le colonne di un modello guardando i dati. Se poi calcoli gli intervalli della @sec:ols-inference come se il modello fosse stato fissato in anticipo, gli intervalli sono troppo corti. La ricerca ha già favorito le colonne i cui coefficienti sembrano grandi per caso. Scrivi come è stato scelto il modello, oppure provalo su dati che la scelta non ha usato.
:::

::: check chk:ols-model-choice
1. Un modello ha $n = 40$, $p = 5$ e $R^2 = 0.60$. Trova $\bar R^2$.
2. Un punto ha residuo $0.3$ e valore di leva $0.9$. Qual è il suo errore di previsione quando viene escluso?
3. Perché CV è sempre almeno l'errore di addestramento $\frac{\operatorname{RSS}}{n}$?
:::
