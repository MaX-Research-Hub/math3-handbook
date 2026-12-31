---
title: Bernoulli e binomiale
source: content/P1-probability/05-discrete-distributions/01-dl-binomial.md
source_hash: "75fdca01"
translator: agent
reviewed_by: ""
---

Un quiz ha 10 domande, ognuna con quattro risposte, e una sola è quella giusta. Uno studente che non sa niente sceglie una risposta a caso per ogni domanda. Il voto di sufficienza è 5. Qual è la probabilità che lo studente prenda la sufficienza? Ogni domanda è una prova con due risultati, giusta o sbagliata, e la probabilità di una risposta giusta è $\frac14$ ogni volta, qualunque cosa succeda nelle altre domande. Il numero di risposte giuste è una somma di 10 prove di questo tipo. Questa sezione ne dà la distribuzione.

## Una prova

La variabile aleatoria più semplice assume due valori. Chiamiamo successo il valore 1 e insuccesso il valore 0, qualunque sia l'esperimento.

::: definition def:bernoulli (Distribuzione di Bernoulli)
Sia $0 \le p \le 1$. Una variabile aleatoria $X$ ha la **distribuzione di Bernoulli** con parametro $p$ se $\mathbb{P}(X = 1) = p$ e $\mathbb{P}(X = 0) = 1 - p$. Scrivi $X \sim \operatorname{Ber}(p)$.
:::

::: lean def:bernoulli
:::

L'indicatrice $\mathbf{1}_A$ di un evento $A$ con $\mathbb{P}(A) = p$ ha legge $\operatorname{Ber}(p)$, e ogni variabile di Bernoulli è l'indicatrice dell'evento $\{X = 1\}$. Il Capitolo 4 ha calcolato $\mathbb{E}[\mathbf{1}_A] = p$ e $\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$ (@ex:exp-variance-examples). Sono esempi il lancio di una moneta con probabilità $p$ di testa, il sesso di un neonato, e una lampadina che può guastarsi nel primo anno. Ognuno è una prova di Bernoulli, una volta che diciamo quale risultato è il successo.

## Molte prove

Ora ripeti la prova $n$ volte, in modo indipendente. Il Capitolo 2 ha costruito uno spazio di probabilità per questo: nel modello del @thm:cp-coin-tossing gli eventi $H_1, H_2, \ldots$ «successo alla prova $i$» sono mutuamente indipendenti, ognuno con probabilità $p$. Sia $X$ il numero di successi tra le prime $n$ prove.

::: definition def:binomial (Distribuzione binomiale)
Sia $n \ge 1$ un intero e $0 \le p \le 1$. Una variabile aleatoria $X$ ha la **distribuzione binomiale** con parametri $n$ e $p$ se
$$ \mathbb{P}(X = k) = \binom{n}{k} p^k (1 - p)^{n - k}, \qquad k = 0, 1, \ldots, n . $$
Scrivi $X \sim \operatorname{Bin}(n, p)$.
:::

::: lean def:binomial
:::

Il numero di successi in $n$ prove indipendenti, ognuna con probabilità di successo $p$, ha questa legge. Una sequenza di prove con esattamente $k$ successi è una parola di $n$ lettere con $k$ uni. Ognuna di queste parole ha probabilità $p^k (1 - p)^{n-k}$, per indipendenza, e ci sono $\binom{n}{k}$ parole così fatte, una per ogni scelta delle posizioni dei successi. La formula del binomio mostra che la somma delle probabilità è $(p + 1 - p)^n = 1$, quindi la definizione dà una funzione di massa. La legge $\operatorname{Bin}(1, p)$ è $\operatorname{Ber}(p)$.

::: example ex:dl-quiz (Un esempio svolto: il quiz)
Sia $X \sim \operatorname{Bin}(10, \frac14)$ il numero di risposte giuste dello studente che tira a indovinare. Allora
$$ \mathbb{P}(X = 2) = \binom{10}{2} \Big(\frac14\Big)^2 \Big(\frac34\Big)^8 = 45 \cdot \frac{3^8}{4^{10}} \approx 0.282 . $$
La probabilità della sufficienza è $\mathbb{P}(X \ge 5) = \sum_{k=5}^{10} \binom{10}{k} 4^{-k} (\frac34)^{10-k} \approx 0.078$. Quindi uno studente che tira a indovinare arriva alla sufficienza circa una volta su tredici. Il punteggio più probabile è 2, e il punteggio medio è $10 \cdot \frac14 = 2.5$, per il @thm:binomial-mean-variance che segue.
:::

Un controesempio: estrai 10 carte da un mazzo di 52, una dopo l'altra e senza rimetterle nel mazzo, e conta i cuori. Ogni carta è un cuore con probabilità $\frac14$, ma le estrazioni non sono indipendenti: dopo tre cuori, la carta successiva è un cuore con probabilità $\frac{10}{49}$, non $\frac{13}{49}$. Quindi il numero di cuori non è binomiale. La sua legge è ipergeometrica, e la @sec:dl-hypergeometric mostra che è vicina a $\operatorname{Bin}(10, \frac14)$ quando il mazzo è grande.

## Media e varianza

Il conteggio binomiale è una somma di $n$ indicatrici, una per ogni prova. La linearità dà subito la media, $np$, come ha mostrato il Capitolo 4. Qui calcoliamo la media e la varianza dalle probabilità. Il metodo usa un'identità tra coefficienti binomiali, e funziona anche per altre leggi.

::: theorem thm:binomial-mean-variance (Media e varianza della legge binomiale)
Se $X \sim \operatorname{Bin}(n, p)$, allora $\mathbb{E}[X] = np$ e $\operatorname{Var}(X) = np(1 - p)$.
:::

::: proof
Per $1 \le k \le n$ si ha $k \binom{n}{k} = n \binom{n-1}{k-1}$, poiché tutti e due i membri contano i modi di scegliere una squadra di $k$ persone tra $n$, e nella squadra un capitano. Quindi, con $j = k - 1$,
$$ \mathbb{E}[X] = \sum_{k=1}^{n} n \binom{n-1}{k-1} p^k (1-p)^{n-k} = np \sum_{j=0}^{n-1} \binom{n-1}{j} p^j (1-p)^{n-1-j} = np , $$
perché l'ultima somma è il totale delle probabilità di $\operatorname{Bin}(n - 1, p)$. Allo stesso modo $k(k-1) \binom{n}{k} = n(n-1) \binom{n-2}{k-2}$ per $2 \le k \le n$, e gli stessi passaggi danno $\mathbb{E}[X(X-1)] = n(n-1) p^2$. (Per $n = 1$ tutti e due i membri sono 0.) Quindi, per la @prop:variance-formula,
$$ \operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2 = n(n-1)p^2 + np - n^2 p^2 = np(1 - p) . $$
:::

::: lean thm:binomial-mean-variance
:::

La deviazione standard $\sqrt{np(1-p)}$ cresce come $\sqrt{n}$, mentre la media cresce come $n$. Quindi la frazione $X/n$ dei successi ha media $p$ e deviazione standard $\sqrt{p(1-p)/n}$, che tende a 0. Questo è il primo segno della legge dei grandi numeri del Capitolo 10.

## La forma

La @fig:dl-binomial-shapes mostra funzioni di massa binomiali. Per $p = \frac12$ le barre sono simmetriche rispetto a $\frac{n}{2}$, poiché $\binom{n}{k} = \binom{n}{n-k}$. Per $p$ piccolo la massa si concentra vicino a 0 e la coda destra è lunga. Al crescere di $n$ le barre si allargano come $\sqrt{n}$ e prendono la forma di una campana. Il Capitolo 11 spiega la campana.

::: figure fig:dl-binomial-shapes {fig=p1-binomial-shapes width=1}
Funzioni di massa di probabilità binomiali. (a) $n = 10$ con $p = 0.1$, $0.5$ e $0.8$: la massa si sposta a destra al crescere di $p$, e la moda è $\lfloor (n+1)p \rfloor$. (b) $p = 0.3$ con $n = 10$, $30$ e $100$, come punti uniti da segmenti: le probabilità si allargano e prendono la forma di una campana attorno a $np$.
:::

::: proposition prop:dl-binomial-mode (Le probabilità binomiali crescono, poi decrescono)
Sia $X \sim \operatorname{Bin}(n, p)$ con $0 < p < 1$, e sia $b(k) = \mathbb{P}(X = k)$. Allora $b(k + 1) > b(k)$ quando $k < (n + 1)p - 1$, e $b(k+1) < b(k)$ quando $k > (n + 1)p - 1$. Quindi $b$ è massima in $k = \lfloor (n + 1) p \rfloor$, e anche in $(n+1)p - 1$ quando $(n+1)p$ è un intero.
:::

::: proof
Per $0 \le k < n$,
$$ \frac{b(k + 1)}{b(k)} = \frac{\binom{n}{k+1}}{\binom{n}{k}} \cdot \frac{p}{1 - p} = \frac{(n - k) \, p}{(k + 1)(1 - p)} . $$
Questo rapporto è maggiore di 1 esattamente quando $(n - k) p > (k + 1)(1 - p)$, cioè quando $k < (n+1)p - 1$. Quindi i valori crescono finché $k < (n+1)p - 1$ e decrescono dopo. Il valore massimo è nel primo $k$ con $k \ge (n+1)p - 1$, che è $\lceil (n+1)p - 1 \rceil$. Questo coincide con $\lfloor (n+1)p \rfloor$ quando $(n+1)p$ non è un intero. Quando lo è, il rapporto in $k = (n+1)p - 1$ è 1, e sia $k$ sia $k + 1$ danno il valore massimo.
:::

::: lean prop:dl-binomial-mode
:::

Per il quiz, $(n + 1)p = \frac{11}{4}$, quindi la moda è 2, come abbiamo trovato nell'@ex:dl-quiz.

::: pitfall pit:dl-binomial-conditions (Controlla le due condizioni)
Un conteggio è binomiale solo se le prove sono indipendenti e la probabilità di successo è la stessa a ogni prova. Il numero di giorni di pioggia in una settimana non soddisfa la prima condizione, perché la pioggia tende a durare. Il numero di teste nel lancio di 10 monete diverse non soddisfa la seconda, se le monete non danno testa con la stessa probabilità. La media di una somma di indicatrici è comunque la somma delle medie, per linearità, ma le probabilità e la varianza cambiano.
:::

::: check chk:dl-binomial
1. Si lancia un dado equilibrato 6 volte. Calcola la probabilità di ottenere esattamente due sei, e il numero medio di sei.
2. Quale è più probabile: almeno un sei in 4 lanci di un dado, oppure almeno un doppio sei in 24 lanci di due dadi?
3. Sia $X \sim \operatorname{Bin}(n, p)$. Dimostra che $n - X \sim \operatorname{Bin}(n, 1 - p)$.
:::
