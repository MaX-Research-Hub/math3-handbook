---
title: Che cosa dice un intervallo
source: content/P2-statistics/05-interval-estimation/01-cint-meaning.md
source_hash: "acb0c4aa"
translator: agent
reviewed_by: ""
---

S22 ha presentato l'intervallo di confidenza come stima più o meno un margine di errore, e P1 gli ha dato una definizione con una probabilità (@def:confidence-interval). Questa sezione riformula la definizione per un modello con un parametro e precisa che cosa significa il livello.

Siano $X = (X_1, \ldots, X_n)$ i dati, con legge $P_\theta$ da un modello $\{P_\theta : \theta \in \Theta\}$. Un intervallo per $\theta$ ha estremi aleatori $L(X)$ e $U(X)$, calcolati dai dati. Quando i dati arrivano, calcoliamo i numeri $L(x)$ e $U(x)$.

::: definition def:cint-confidence-set (Insieme di confidenza)
Sia $0 < \alpha < 1$. Un insieme di confidenza per $\theta$ con livello $1 - \alpha$ è un insieme $C(X) \subseteq \Theta$, calcolato dai dati, tale che
$$ P_\theta\bigl(\theta \in C(X)\bigr) \ge 1 - \alpha \quad \text{per ogni } \theta \in \Theta . $$
Quando $C(X) = [L(X), U(X)]$, si tratta di un [[confidence-interval|intervallo di confidenza]]. Il livello è esatto quando vale l'uguaglianza per ogni $\theta$.
:::

::: lean def:cint-confidence-set
:::

La condizione deve valere per ogni $\theta$, perché non sappiamo quale $\theta$ ha prodotto i dati. Un insieme che copre il valore vero spesso per alcuni $\theta$ e raramente per altri ha come livello il suo caso peggiore.

::: definition def:cint-coverage (Probabilità di copertura)
La **probabilità di copertura** di un insieme di confidenza $C$ è la funzione
$$ \gamma(\theta) = P_\theta\bigl(\theta \in C(X)\bigr), \quad \theta \in \Theta . $$
Il suo estremo inferiore su $\Theta$ è il coefficiente di confidenza di $C$. Un insieme ha livello $1 - \alpha$ esattamente quando il suo coefficiente di confidenza è almeno $1 - \alpha$.
:::

::: lean def:cint-coverage
:::

In $\gamma(\theta)$ lo stesso $\theta$ compare due volte: dà la legge dei dati ed è il punto che l'insieme deve coprire. Per dati continui, spesso possiamo rendere $\gamma$ uguale a $1 - \alpha$ per ogni $\theta$. Per dati discreti, $\gamma$ salta al variare di $\theta$, e la @sec:cint-proportion mostra fino a dove può scendere.

::: example ex:cint-uniform-max (Un intervallo esatto dal massimo)
I cinque numeri di Tom 2.1, 4.7, 0.8, 3.9, 3.2 sono uniformi su $(0, \theta)$ (@ex:mle-uniform). Sia $M = \max_i X_i$. Per $0 < t < 1$, $P_\theta(M \le t\theta) = t^5$, e questo non dipende da $\theta$. Prendi $t = \alpha^{1/5}$. Allora
$$ P_\theta\Bigl(M \le \theta \le \frac{M}{\alpha^{1/5}}\Bigr) = P_\theta(M \ge \alpha^{1/5} \theta) = 1 - \alpha $$
per ogni $\theta$, poiché $M \le \theta$ sempre. Quindi $[M, M \alpha^{-1/5}]$ è un intervallo con livello esatto $1 - \alpha$. Per $\alpha = 0.05$, $\alpha^{1/5} = 0.5493$, e i dati di Tom danno $[4.7, 8.56]$. L'intervallo non è simmetrico rispetto a nessuna stima. Inizia dal valore minimo di $\theta$ che i dati permettono.
:::

## Il livello appartiene al metodo

L'intervallo $[0.70, 2.46]$ dei dati sul sonno è composto da due numeri fissi. Anche la media vera $\mu$ è un numero fisso. Quindi la frase «$\mu$ appartiene a $[0.70, 2.46]$» è vera o falsa, e non ha una probabilità nel modello di questo capitolo. La probabilità 0.95 riguarda l'intervallo aleatorio $[L(X), U(X)]$, prima che i dati arrivino. Se molti studi usano ognuno il metodo, a lungo andare circa il 95% dei loro intervalli contiene il rispettivo valore vero.

::: example ex:cint-hundred (Cento studi)
Nella @fig:cint-hundred-intervals ognuno di 100 studi simulati dà un intervallo al 95%. Gli intervalli coprono la media vera in modo indipendente, ognuno con probabilità 0.95. Quindi il numero di intervalli che mancano $\mu$ ha legge binomiale con $n = 100$ e $p = 0.05$, con media 5 e deviazione standard $\sqrt{100 \cdot 0.05 \cdot 0.95} = 2.18$. Nella figura sono sei, un numero tipico. La probabilità che tutti e 100 gli intervalli coprano è $0.95^{100} = 0.006$. In una lunga relazione con molti intervalli, alcuni mancheranno, e non sappiamo quali. La @sec:cint-simultaneous torna su questo problema.
:::

::: pitfall pit:cint-probability-of-mu (Il livello non è una probabilità per $\mu$)
Quando i dati sono noti, è sbagliato dire «c'è una probabilità del 95% che $\mu$ appartenga a $[0.70, 2.46]$». È sbagliato anche dire «il 95% dei pazienti guadagna tra 0.70 e 2.46 ore», oppure «il 95% degli studi ripetuti dà una media in $[0.70, 2.46]$». L'intervallo riguarda la media $\mu$, non i singoli pazienti, e altri studi danno altri intervalli. Per assegnare una probabilità a $\mu$, noti i dati, serve una legge a priori, che è l'argomento del Capitolo 7.
:::

## Ampiezza e livello

Un livello più alto dà un intervallo più ampio: tutto lo spazio $\Theta$ è un insieme di confidenza con livello 1, ma non serve a niente. A livello fisso, vogliamo un intervallo breve, oppure uno che copra raramente valori falsi di $\theta$. Questi due obiettivi di solito coincidono. L'ampiezza si riduce con la dimensione del campione, approssimativamente come $\frac{1}{\sqrt n}$, quindi con il quadruplo dei dati si dimezza.

Esistono altri modi di interpretare un intervallo. Fisher propose gli intervalli fiduciali nel 1930, e la teoria di Neyman del 1934 e 1937 diede l'interpretazione con il campionamento ripetuto che questo capitolo usa (note). Gli intervalli bayesiani, nel Capitolo 7, portano una probabilità su $\theta$ ma richiedono una legge a priori.

::: check chk:cint-meaning
1. Un metodo dà intervalli al 90%. Dieci studi indipendenti lo usano. Qual è la probabilità che tutti e dieci gli intervalli coprano i rispettivi valori veri?
2. Trova l'intervallo dell'@ex:cint-uniform-max con livello 0.99.
3. Un intervallo ha copertura $\gamma(\theta) = 0.96$ per $\theta < 1$ e $\gamma(\theta) = 0.93$ per $\theta \ge 1$. Qual è il suo coefficiente di confidenza? È un intervallo al 95%?
:::
