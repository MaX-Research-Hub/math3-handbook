---
title: Processi di ramificazione
source: content/P1-probability/09-generating-functions-and-transforms/03-gf-branching.md
source_hash: "978bdeb6"
translator: agent
reviewed_by: ""
---

Torna ai cognomi dell'inizio del capitolo. Un uomo ha $\xi$ figli, dove $\mathbb{P}(\xi = 0) = \frac14$, $\mathbb{P}(\xi = 1) = \frac14$ e $\mathbb{P}(\xi = 2) = \frac12$. Ogni figlio a sua volta ha figli secondo la stessa legge, in modo indipendente da tutti gli altri. In media un uomo ha $\frac14 + 2 \cdot \frac12 = 1.25$ figli, quindi la dimensione media di una generazione cresce come $1.25^n$. Eppure la famiglia della @fig:gf-branching-tree avrebbe potuto estinguersi subito: con probabilità $\frac14$ il primo uomo non ha figli. Qual è la probabilità che il nome prima o poi si estingua? Lo stesso modello descrive cellule che si dividono o muoiono, neutroni in una reazione a catena e un messaggio che ogni lettore inoltra a un numero casuale di amici.

## Il modello

::: definition def:branching-process (Processo di ramificazione)
Sia $(p_k)_{k \ge 0}$ una funzione di massa su $\{0, 1, 2, \ldots\}$, la legge dei discendenti, con la fgp $G$. Siano $\xi_{n,i}$ per $n \ge 0$ e $i \ge 1$ variabili aleatorie indipendenti con questa legge. Poni $Z_0 = 1$ e
$$ Z_{n+1} = \xi_{n,1} + \xi_{n,2} + \cdots + \xi_{n, Z_n} , \qquad n \ge 0 , $$
con $Z_{n+1} = 0$ quando $Z_n = 0$. La successione $Z_0, Z_1, Z_2, \ldots$ è un **processo di ramificazione**, detto anche processo di Galton-Watson. La **probabilità di estinzione** è
$$ q = \mathbb{P}(Z_n = 0 \text{ per qualche } n) . $$
:::

::: lean def:branching-process
:::

Qui $Z_n$ è la dimensione della generazione $n$, e $\xi_{n,i}$ è il numero di figli dell'$i$-esimo membro della generazione $n$. Scriviamo $\mu = \sum_k k p_k$ per il numero medio di figli, che può essere $+\infty$.

La dimensione $Z_{n+1}$ è una somma aleatoria. Il suo numero di termini $Z_n$ dipende solo dalle variabili $\xi_{m,i}$ con $m < n$, quindi è indipendente dai termini $\xi_{n,1}, \xi_{n,2}, \ldots$. Così la @prop:gf-random-sum si applica con $N = Z_n$ e dà $G_{Z_{n+1}}(s) = G_{Z_n}(G(s))$. Poiché $G_{Z_0}(s) = s$, l'induzione porta alla proposizione seguente.

::: proposition prop:gf-generation-pgf (La funzione generatrice di una generazione)
Sia $G_n$ l'$n$-esima iterata di $G$: $G_0(s) = s$ e $G_{n+1}(s) = G_n(G(s))$. Allora $G_{Z_n} = G_n$ per ogni $n$, e vale anche $G_{n+1} = G(G_n)$. Se $\mu < \infty$, allora $\mathbb{E}[Z_n] = \mu^n$.
:::

::: proof
La prima affermazione è l'induzione qui sopra. La composizione di funzioni è associativa, quindi l'iterata $G \circ G \circ \cdots \circ G$ con $n + 1$ fattori è sia $G_n \circ G$ sia $G \circ G_n$. Per la media, la @prop:gf-random-sum e l'identità di Wald (@thm:wald-identity) danno $\mathbb{E}[Z_{n+1}] = \mathbb{E}[Z_n] \, \mu$, e $\mathbb{E}[Z_0] = 1$.
:::

::: lean prop:gf-generation-pgf
:::

## La probabilità di estinzione

Una volta che $Z_n = 0$, tutte le generazioni successive sono vuote. Quindi gli eventi $\{Z_n = 0\}$ crescono con $n$, e la loro unione è l'evento di estinzione. Per la continuità della probabilità (@thm:continuity-of-probability),
$$ q = \lim_{n \to \infty} \mathbb{P}(Z_n = 0) = \lim_{n \to \infty} G_n(0) . $$
Scriviamo $q_n = G_n(0)$ per la probabilità che la famiglia sia estinta alla generazione $n$. Allora $q_0 = 0$ e $q_{n+1} = G(G_n(0)) = G(q_n)$. Quindi i numeri $q_n$ si ottengono iterando $G$ a partire da 0.

::: example ex:gf-extinction-example (Esempio: una famiglia con al massimo due figli)
Per la legge dell'inizio, $G(s) = \frac14 + \frac14 s + \frac12 s^2$. L'iterazione dà
$$ q_1 = 0.25, \quad q_2 = 0.3438, \quad q_3 = 0.3950, \quad q_4 = 0.4268, \quad q_5 = 0.4478, \quad \ldots $$
I numeri crescono e sembrano avvicinarsi a $\frac12$. I punti fissi di $G$ risolvono $\frac14 + \frac14 s + \frac12 s^2 = s$, cioè $2s^2 - 3s + 1 = 0$, quindi $s = \frac12$ oppure $s = 1$. Il teorema successivo mostra che $q$ è quello minore: il nome si estingue con probabilità $\frac12$.
:::

La @fig:gf-extinction-fixed-point disegna l'iterazione. Ogni passo sale fino al grafico di $G$ e poi si sposta orizzontalmente verso la diagonale. I passi si fermano al primo punto in cui il grafico incontra la diagonale.

::: figure fig:gf-extinction-fixed-point {fig=p1-extinction-fixed-point width=1}
La probabilità di estinzione come punto fisso. (a) La fgp $G(s) = \frac14 + \frac14 s + \frac12 s^2$ e la diagonale. La scala da $s = 0$ dà $q_1 = G(0)$, $q_2 = G(q_1)$, e così via, e sale fino al punto fisso minimo $q = \frac12$. (b) I numeri $q_n = \mathbb{P}(Z_n = 0)$ per tre leggi di discendenza di Poisson. Per le medie 0.8 e 1 tendono a 1, lentamente quando la media è 1. Per la media 1.5 tendono a $q \approx 0.417$.
:::

::: theorem thm:extinction-probability (Probabilità di estinzione)
Sia $Z_0, Z_1, \ldots$ un processo di ramificazione con fgp $G$ e media $\mu \in [0, \infty]$, e sia $p_1 < 1$.

1. La probabilità di estinzione $q$ è la soluzione più piccola di $G(s) = s$ in $[0, 1]$.
2. $q = 1$ se $\mu \le 1$, e $q < 1$ se $\mu > 1$.
:::

::: proof
Parte 1. I numeri $q_n$ crescono verso $q$, e $G$ è continua su $[0, 1]$ (@prop:gf-pgf-properties). Quindi $q = \lim q_{n+1} = \lim G(q_n) = G(q)$, e $q$ è un punto fisso. Sia $r \in [0, 1]$ un punto fisso qualsiasi. Allora $q_0 = 0 \le r$. Se $q_n \le r$, allora $q_{n+1} = G(q_n) \le G(r) = r$, perché $G$ è crescente. Per induzione $q_n \le r$ per ogni $n$, quindi $q \le r$.

Parte 2. Sia $h(s) = G(s) - s$ su $[0, 1]$, quindi $h(1) = 0$ e $h(0) = p_0 \ge 0$. I punti fissi di $G$ sono gli zeri di $h$.

Supponi prima che $p_0 + p_1 = 1$. Allora $G(s) = p_0 + p_1 s$ e $\mu = p_1 < 1$. Poiché $p_0 = 1 - p_1 > 0$, l'equazione $p_0 + p_1 s = s$ ha l'unica soluzione $s = 1$. Quindi $q = 1$.

Ora supponi che $p_k > 0$ per qualche $k \ge 2$. Allora $G''(s) > 0$ per $0 < s < 1$, quindi $G'$ è strettamente crescente su $[0, 1)$, e $G'(s)$ cresce verso $\mu$ per $s \to 1$ (@prop:gf-pgf-moments). La funzione $h$ è continua su $[0, 1]$ e derivabile su $(0, 1)$, con $h' = G' - 1$.

Sia $\mu \le 1$, e sia $0 \le s < 1$. Per il teorema del valore medio (@thm:mean-value) esiste $c \in (s, 1)$ tale che $h(1) - h(s) = h'(c)(1 - s)$. Qui $G'(c) < \mu \le 1$, quindi $h'(c) < 0$ e $h(s) > h(1) = 0$. Quindi $h$ non ha zeri in $[0, 1)$, e $q = 1$.

Sia $\mu > 1$. Scegli $s_0 < 1$ con $G'(s_0) > 1$, e sia $s_0 < s < 1$. Il teorema del valore medio dà $c \in (s, 1)$ con $h(1) - h(s) = h'(c)(1 - s)$, e $h'(c) > G'(s_0) - 1 > 0$. Quindi $h(s) < 0$. Poiché $h(0) \ge 0$, il teorema dei valori intermedi (@thm:intermediate-value) dà uno zero di $h$ in $[0, s]$. Quindi $G$ ha un punto fisso inferiore a 1, e $q < 1$ per la parte 1.
:::

::: lean thm:extinction-probability
:::

Il caso $p_1 = 1$ è escluso perché è banale: ogni uomo ha esattamente un figlio, $Z_n = 1$ per ogni $n$, e $q = 0$ anche se $\mu = 1$. Per la legge dell'inizio $\mu = 1.25 > 1$, e il teorema conferma $q = \frac12$.

## Simulazione

Il teorema si può controllare con una simulazione. Eseguiamo il processo molte volte e contiamo le esecuzioni che si estinguono. Un'esecuzione non può durare all'infinito, quindi la interrompiamo dopo $n$ generazioni, o prima se la generazione raggiunge una dimensione $M$. Una generazione grande ha poca probabilità di estinguersi: ognuna delle sue $M$ linee si estingue in modo indipendente, quindi la probabilità è $q^M$.

::: algorithm alg:branching (Frequenza di estinzione di un processo di ramificazione)
1. data la legge di discendenza $p_0, \ldots, p_m$, un numero $n$ di generazioni, un limite $M$ e un numero $N$ di esecuzioni
2. poni $e = 0$
3. ripeti $N$ volte
4. | poni $z = 1$
5. | per $g = 1, \ldots, n$, finché $0 < z < M$
6. | | estrai $z$ valori dalla legge di discendenza e poni $z$ uguale alla loro somma
7. | se $z = 0$ allora aggiungi 1 a $e$
8. restituisci $e / N$, la frazione di esecuzioni estinte
:::

::: lean alg:branching
:::

La versione Go estrae ogni valore per inversione: confronta un numero uniforme con le somme parziali $p_0, p_0 + p_1, \ldots$ della legge.

```go file=examples/P1/branching/branching.go region=simulate
z := 1
for g := 1; g <= gens && z > 0 && z < maxSize; g++ {
    next := 0
    for i := 0; i < z; i++ {
        next += p.Draw(rng) // the children of member i
    }
    z = next
}
if z == 0 {
    extinct++
}
```

Il pacchetto calcola anche $q$ come limite di $q_{k+1} = G(q_k)$ da $q_0 = 0$. Per la legge dell'introduzione, con $n = 100$, $M = 1000$ e $N = 10000$ esecuzioni, la frazione di esecuzioni estinte è 0.5026, contro $q = \frac12$. L'@exr:gf-branching-compute ti chiede di eseguirlo per altre leggi.

::: pitfall pit:gf-critical (Una media di 1 non mantiene stabile una popolazione)
Se ogni membro ha in media un figlio, allora $\mathbb{E}[Z_n] = 1$ per ogni $n$. Viene spontaneo concludere che la popolazione resta vicino alla sua dimensione iniziale. Ma per il @thm:extinction-probability la popolazione si estingue con probabilità 1 quando $p_1 < 1$. La media resta 1 perché le rare famiglie che sopravvivono diventano grandi.
:::

::: check chk:gf-branching
1. Ogni cellula si divide in due cellule con probabilità $\frac12$ e muore con probabilità $\frac12$. Calcola $\mu$ e la probabilità di estinzione.
2. La legge di discendenza è $\operatorname{Bin}(2, \frac34)$. Calcola la probabilità di estinzione.
3. Un processo inizia con tre membri invece di uno, e ognuno avvia la propria famiglia indipendente con la stessa legge di discendenza. Perché la probabilità di estinzione è $q^3$?
:::
