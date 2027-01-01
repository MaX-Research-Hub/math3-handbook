---
title: Il bootstrap per la previsione
source: content/C5-data-analysis/06-model-selection/07-msel-bootstrap.md
source_hash: "02774a5f"
translator: agent
reviewed_by: ""
---

Questa sezione usa il bootstrap del Capitolo 9 di P2 per stimare un errore di previsione e mostra perché la stima semplice è troppo piccola.

## La stima bootstrap semplice

Un campione bootstrap estrae $n$ righe dalle $n$ righe dei dati a caso con reinserimento (@def:boot-bootstrap-law). Estrai $B$ campioni e sia $\hat f^{*b}$ l'adattamento al campione $b$. La stima bootstrap semplice dell'errore di previsione misura ogni adattamento sulle righe originali:
$$ \widehat{\operatorname{Err}}_{\text{boot}} = \frac{1}{B} \sum_{b=1}^B \frac{1}{n} \sum_{i=1}^n L\big(y_i, \hat f^{*b}(x_i)\big) . $$
Questa stima è troppo piccola. Le righe originali svolgono il ruolo dell'insieme di prova, ma ogni campione bootstrap ne contiene molte e l'adattamento $\hat f^{*b}$ ha visto quelle righe. Quante?

::: proposition prop:msel-bootstrap-distinct (Righe in un campione bootstrap)
In un campione bootstrap di dimensione $n$, una data riga appare con probabilità $1 - (1 - 1/n)^n$. Questa è anche la frazione attesa di righe distinte nel campione e tende a $1 - 1/e \approx 0.632$ al crescere di $n$.
:::

::: proof
Ognuna delle $n$ estrazioni manca la riga $i$ con probabilità $1 - 1/n$, indipendentemente dalle altre. Quindi tutte le estrazioni la mancano con probabilità $(1 - 1/n)^n$. Il numero di righe distinte è la somma delle $n$ indicatrici degli eventi «la riga $i$ compare» e la sua media è $n(1 - (1 - 1/n)^n)$. Infine $n \log(1 - 1/n) \to -1$, poiché $\log(1 - h)/h \to -1$ per $h \to 0$, quindi $(1 - 1/n)^n \to e^{-1}$.
:::

::: lean prop:msel-bootstrap-distinct
:::

La probabilità è 0.75 per $n = 2$, 0.651 per $n = 10$ e 0.632 per $n = 1000$ (@fig:msel-bootstrap). Il test `TestBootstrap` estrae 1000 campioni di dimensione 1000 con il seme 1 e trova che la frazione media di righe distinte dista meno di 0.01 da 0.632. Quindi circa il 63 per cento delle righe nella stima semplice corrisponde a righe che l'adattamento ha già visto.

::: figure fig:msel-bootstrap {fig=c5-msel-bootstrap width=0.85}
La probabilità $1 - (1 - 1/n)^n$ che una data riga compaia in un campione bootstrap di dimensione $n$, al variare di $n$ da 1 a 1000 su scala logaritmica. Scende da 1 per $n = 1$ verso il limite tratteggiato $1 - 1/e = 0.632$.
:::

## Escludere le righe viste

Il bootstrap leave-one-out misura ogni riga solo sui campioni che non la contengono. Sia $C_i$ l'insieme dei campioni $b$ che non contengono la riga $i$. Allora
$$ \widehat{\operatorname{Err}}^{(1)} = \frac{1}{n} \sum_{i=1}^n \frac{1}{\lvert C_i \rvert} \sum_{b \in C_i} L\big(y_i, \hat f^{*b}(x_i)\big) . $$
Ogni riga è ora una vera riga di prova per i suoi adattamenti. Ma ogni adattamento ha usato solo circa $0.632n$ righe distinte, quindi è peggiore di un adattamento a tutte le $n$ righe, e $\widehat{\operatorname{Err}}^{(1)}$ è troppo grande. Lo stimatore .632 di Efron combina le due distorsioni [@efron1983]:
$$ \widehat{\operatorname{Err}}^{(.632)} = 0.368\, \overline{\operatorname{err}} + 0.632\, \widehat{\operatorname{Err}}^{(1)} . $$

## Minimi quadrati sui vini

Adattiamo i minimi quadrati con le undici misure ai 1199 vini di addestramento standardizzati. Estraiamo $B = 200$ campioni bootstrap da SplitMix64 con il seme 9: ogni estrazione prende la riga $\lfloor n u \rfloor$, contata da 0, per un numero uniforme $u$. Le stime bootstrap e due errori con validazione incrociata sono:

| stima | valore |
| --- | --- |
| errore di addestramento $\overline{\operatorname{err}}$ | 0.412 |
| bootstrap semplice | 0.417 |
| bootstrap leave-one-out | 0.427 |
| stimatore .632 | 0.422 |
| validazione incrociata a 10 blocchi, seme 6 | 0.423 |
| validazione incrociata leave-one-out | 0.422 |

L'errore sui 400 vini di prova è 0.436. Il bootstrap semplice si discosta poco dall'errore di addestramento. Lo stimatore .632 è in accordo con entrambi i tipi di validazione incrociata. Tutti sono inferiori a 0.436.

Con dodici parametri e 1199 righe, i minimi quadrati producono poco sovradattamento, quindi ogni stima onesta è vicina all'errore di addestramento. Per adattamenti flessibili il bootstrap semplice può essere di gran lunga troppo piccolo, come mostra la seconda domanda della verifica qui sotto.

::: check chk:msel-bootstrap
1. Si estrae un campione bootstrap dalle 50 automobili di addestramento. Quante automobili distinte contiene approssimativamente?
2. Perché $\widehat{\operatorname{Err}}^{(1)}$ per la regressione del primo vicino ($k = 1$) non è 0, mentre la sua stima bootstrap semplice è piccola?
3. Lo stimatore .632 di un adattamento con $\hat y = y$ è onesto? Calcolalo in termini di $\widehat{\operatorname{Err}}^{(1)}$.
:::
