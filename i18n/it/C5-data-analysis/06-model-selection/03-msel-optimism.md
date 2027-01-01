---
title: L'ottimismo dell'errore di addestramento
source: content/C5-data-analysis/06-model-selection/03-msel-optimism.md
source_hash: "3db2b01e"
translator: agent
reviewed_by: ""
---

L'errore di addestramento è troppo piccolo perché ogni valore adattato ha visto la propria risposta. Questa sezione misura di quanto, e trasforma la risposta in una correzione: il Cp di Mallows.

## Errore interno e ottimismo

Tieni fisso il disegno $x_1, \dots, x_n$, e sia $y_i = f(x_i) + \varepsilon_i$, dove gli $\varepsilon_i$ sono non correlati con media 0 e varianza $\sigma^2$. Sia $y^0$ un secondo vettore di risposte negli stessi punti, indipendente da $y$ e con la stessa legge. L'adattamento usa $y$ e dà i valori adattati $\hat y_i = \hat f(x_i)$.

::: definition def:msel-optimism (Ottimismo)
L'errore interno dell'adattamento è
$$ \operatorname{Err}_{\text{in}} = \frac{1}{n} \sum_{i=1}^n E\big[(y^0_i - \hat y_i)^2 \mid y\big] . $$
L'**ottimismo dell'errore di addestramento** è $\operatorname{op} = \operatorname{Err}_{\text{in}} - \overline{\operatorname{err}}$, e la sua media $\omega = E\,\operatorname{op}$ rispetto a $y$ è l'ottimismo atteso.
:::

::: lean def:msel-optimism
:::

L'errore interno chiede nuove risposte nei vecchi punti, non nuovi punti. È l'obiettivo giusto per un disegno fisso, e una buona guida per la scelta di un modello in generale.

::: theorem thm:msel-optimism (L'ottimismo è una covarianza)
Se ogni $\hat y_i$ ha un secondo momento finito, allora
$$ \omega = \frac{2}{n} \sum_{i=1}^n \operatorname{Cov}(\hat y_i, y_i) . $$ {#eq:msel-optimism}
:::

::: proof
Poni $f_i = f(x_i)$. Poiché $y^0_i - f_i$ ha media 0 ed è indipendente da $\hat y_i$,
$$ E(y^0_i - \hat y_i)^2 = E(y^0_i - f_i)^2 + E(f_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 . $$
Per la vecchia risposta, $y_i - \hat y_i = \varepsilon_i + (f_i - \hat y_i)$, quindi
$$ E(y_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 - 2 E(\varepsilon_i \hat y_i) . $$
Poiché $E\varepsilon_i = 0$, $E(\varepsilon_i \hat y_i) = \operatorname{Cov}(\varepsilon_i, \hat y_i) = \operatorname{Cov}(y_i, \hat y_i)$. Sottrai la seconda equazione dalla prima, somma su $i$ e dividi per $n$.
:::

::: lean thm:msel-optimism
:::

Più un adattamento segue $y_i$, maggiore è la covarianza di $\hat y_i$ con $y_i$, e maggiore è l'ottimismo. Un adattamento che ignora $y$ ha $\omega = 0$.

## Lisciatori lineari e gradi di libertà

Per un lisciatore lineare nei punti del disegno, $\hat y = S y$, dove la matrice $S$, $n \times n$, dipende dal disegno ma non da $y$. La matrice cappello dei minimi quadrati è un esempio, e la matrice $H_\lambda$ della regressione ridge è un altro.

::: proposition prop:msel-smoother-optimism (Ottimismo di un lisciatore lineare)
Se $\hat y = S y$ con una matrice fissa $S$, allora $\omega = 2\sigma^2 \operatorname{tr}(S)/n$.
:::

::: proof
La covarianza di $y$ è $\sigma^2 I$, quindi $\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \operatorname{Cov}(y_j, y_i) = \sigma^2 S_{ii}$. Somma su $i$ e usa il @thm:msel-optimism.
:::

::: lean prop:msel-smoother-optimism
:::

Quindi la traccia di $S$ conta quanti parametri usa un adattamento lineare. Per i minimi quadrati con $p$ colonne è $p$. Per la regressione ridge è il numero effettivo di gradi di libertà della @def:rgl-effective-df. L'@eq:msel-optimism estende il conteggio a qualsiasi adattamento, come $\operatorname{df} = \sum_i \operatorname{Cov}(\hat y_i, y_i)/\sigma^2$.

## Il Cp di Mallows

::: definition def:msel-cp (Cp di Mallows)
Sia $\hat y = Sy$ un lisciatore lineare, e sia $\hat\sigma^2$ una stima di $\sigma^2$. Il **Cp di Mallows** è
$$ C_p = \overline{\operatorname{err}} + \frac{2\hat\sigma^2}{n} \operatorname{tr} S . $$ {#eq:msel-cp}
:::

::: lean def:msel-cp
:::

Mallows scrisse il criterio come $\operatorname{RSS}/\hat\sigma^2 - n + 2p$ con $p = \operatorname{tr} S$. Questo è $n/\hat\sigma^2$ volte il Cp qui sopra, meno $n$, quindi entrambe le forme scelgono lo stesso modello.

::: theorem thm:msel-cp-unbiased (Il Cp è non distorto)
Se $\hat y = Sy$ con una matrice fissa $S$ e $E\hat\sigma^2 = \sigma^2$, allora $E\,C_p = E\,\operatorname{Err}_{\text{in}}$.
:::

::: proof
Per la definizione di ottimismo, $E\,\operatorname{Err}_{\text{in}} = E\,\overline{\operatorname{err}} + \omega$. Per la @prop:msel-smoother-optimism, $\omega = 2\sigma^2 \operatorname{tr}(S)/n = E\big[2\hat\sigma^2 \operatorname{tr}(S)/n\big]$, poiché $\operatorname{tr} S$ è un numero fisso.
:::

::: lean thm:msel-cp-unbiased
:::

Il teorema chiede solo la media di $\hat\sigma^2$. In un modello lineare questo vale per il modello più grande sotto studio: $\hat\sigma^2 = \operatorname{RSS}/(n - p)$ di quel modello ha media $\sigma^2$, e lo usiamo per tutti i modelli più piccoli.

Verifichiamo il teorema sul disegno simulato della @sec:msel-bias-variance con il polinomio di grado 5 e il $\sigma^2 = 0.25$ noto. Dal seme 5 estraiamo 2000 coppie di vettori di risposte $y$ e $y^0$. Sulle coppie, la media di $C_p$ è 0.279 e l'errore medio su $y^0$ è 0.281. L'errore standard della differenza media è 0.0017, quindi i due valori concordano entro l'errore di simulazione. Il test `TestCpSimulation` lo verifica.

## Regressione ridge dei vini

Il Capitolo 4 ha adattato la regressione ridge ai 1199 vini di addestramento, [[standardized-data|standardizzati]] come nella @def:dmx-standardized del Capitolo 1, e li ha valutati sui 400 vini di prova. L'intercetta $\bar y$ è anch'essa un parametro adattato, quindi la traccia del lisciatore è $1 + \operatorname{df}(\lambda)$. Con $\hat\sigma^2 = 0.416$ dai minimi quadrati con le undici misure, la @fig:msel-optimism segue i tre errori lungo i pesi $\lambda = 10^{k/20}$, $k = -40, \dots, 120$.

::: figure fig:msel-optimism {fig=c5-msel-optimism width=0.85}
Regressione ridge dei 1199 vini di addestramento: l'errore di addestramento, l'errore di prova sui 400 vini di prova e il Cp di Mallows rispetto ai gradi di libertà effettivi. L'errore di addestramento cala fino ai minimi quadrati. Il Cp resta vicino all'errore di prova ed è minimo a $\operatorname{df} = 10.2$.
:::

A $\lambda = 10^6$ l'adattamento è quasi $\bar y$: l'errore di addestramento è 0.656 e l'errore di prova 0.634. A $\lambda = 10^{-2}$ l'adattamento è quasi quello dei minimi quadrati, con l'errore di prova 0.436, che è 0.024 sopra l'errore di addestramento. Questo scarto è esterno al campione, perché i vini di prova sono punti nuovi. Il valore $2\hat\sigma^2 \cdot 12/1199 = 0.008$ è l'ottimismo interno, per nuove risposte nelle stesse righe, quindi i due numeri misurano cose diverse.

Il Cp è minimo a $\lambda = 35.5$ con $\operatorname{df} = 10.2$. Lì vale 0.420, l'errore di addestramento è 0.412 e l'errore di prova 0.433. Questa è la scelta della @sec:rgl-choose. Il conteggio dell'intercetta aggiunge la costante $2\hat\sigma^2/n$ al Cp, quindi non sposta il punto di minimo. L'errore di prova minimo lungo il percorso, 0.430 a $\operatorname{df} = 8.07$, è fuori portata di qualsiasi regola onesta, perché usa l'insieme di prova.

::: check chk:msel-optimism
1. Un adattamento pone $\hat y = y$. Quali sono il suo errore di addestramento, la sua traccia e il suo ottimismo?
2. Perché il @thm:msel-cp-unbiased non vale per il lasso con il numero di coefficienti non nulli al posto di $\operatorname{tr} S$, almeno per la dimostrazione data qui?
3. Il Cp di due modelli differisce di 0.001 con $n = 1199$ e $\hat\sigma^2 = 0.416$. Preferiresti il modello con il Cp più piccolo?
:::
