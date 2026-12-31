---
title: Esercizi
source: content/P1-probability/12-markov/exercises.md
source_hash: "24d9e1d1"
translator: agent
reviewed_by: ""
---

::: exercise exr:markov-weather-paths {level=1}
Nella catena del meteo dell'@ex:markov-weather, oggi è sereno.

1. Trova la probabilità che i prossimi tre giorni siano nuvoloso, nuvoloso, piovoso.
2. Trova la probabilità che piova tra tre giorni, $P^3(0, 2)$, dalla riga di $P^2$ nell'@ex:markov-weather-two.
3. Trova la probabilità che non piova in nessuno dei prossimi tre giorni.
:::

::: exercise exr:markov-two-state {level=1}
Una catena su $\{0, 1\}$ ha $P(0, 1) = a$ e $P(1, 0) = b$, con $0 < a + b < 2$.

1. Dimostra per induzione che $P^n(0, 0) = \frac{b}{a + b} + \frac{a}{a + b} (1 - a - b)^n$.
2. Trova la legge stazionaria e il limite di $P^n(0, 0)$.
3. Che cosa succede per $a = b = 1$?
:::

::: exercise exr:markov-doubly-stochastic {level=1}
Una matrice di transizione su un insieme finito $S$ è doppiamente stocastica se anche ogni sua colonna ha somma 1. Dimostra che per questa matrice la legge uniforme su $S$ è stazionaria. Un mazzo di carte viene mescolato con una regola che sceglie una permutazione delle carte in modo casuale, con la stessa legge a ogni mescolata. Spiega perché la legge uniforme sulle $52!$ disposizioni del mazzo è stazionaria.
:::

::: exercise exr:markov-classes-find {level=1}
Una catena su $\{1, 2, 3, 4, 5, 6\}$ ha le frecce $1 \to 2$, $2 \to 1$, $2 \to 3$, $3 \to 4$, $4 \to 5$, $5 \to 3$, $5 \to 6$ e $6 \to 6$, ognuna con probabilità positiva, e nessun'altra freccia. Trova le classi di comunicazione, indica quali sono chiuse e trova il periodo di ogni stato.
:::

::: exercise exr:markov-roulette {level=1}
Un giocatore punta un euro sul rosso alla roulette, dove vince con probabilità $p = \frac{18}{37}$. Inizia con 10 euro e si ferma a 0 oppure a 20. Trova la probabilità di rovina e il numero medio di scommesse con la @prop:gamblers-ruin. Confronta con un gioco equo.
:::

::: exercise exr:markov-function {level=2}
Sia $(X_n)$ la catena su $\{1, 2, 3\}$ che si muove $1 \to 2 \to 3 \to 1$ con probabilità 1, partendo dalla legge uniforme. Sia $Y_n = f(X_n)$ con $f(1) = f(2) = a$ e $f(3) = b$. Dimostra che $(Y_n)$ non è una catena di Markov: confronta $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a)$ con $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = b)$.
:::

::: exercise exr:markov-patterns {level=2}
Lancia una moneta equilibrata.

1. Dimostra con l'analisi del primo passo che il numero medio di lanci finché non compare la sequenza testa, croce è 4.
2. Trova il numero medio di lanci finché non compaiono tre teste di fila.
3. Le sequenze HH e HT hanno la stessa probabilità $\frac14$ a ogni coppia di istanti. Spiega a parole perché HH richiede in media più tempo.
:::

::: exercise exr:markov-reflecting-walk {level=2}
Una passeggiata su $\{0, 1, \dots, N\}$ si muove da 0 a 1 con probabilità 1, e da $0 < i < N$ a $i \pm 1$ con probabilità $\frac12$ ognuna. Sia $k_i$ il tempo medio per raggiungere $N$ da $i$. Scrivi le equazioni del primo passo e dimostra che $k_i = N^2 - i^2$. Quindi una passeggiata che parte da 0 richiede in media $N^2$ passi per raggiungere la distanza $N$.
:::

::: exercise exr:markov-period-gcd {level=2}
Uno stato $i$ appartiene a due cicli del grafo di transizione, di lunghezze 3 e 5. La catena non ha altri modi per tornare a $i$ se non percorrendo questi cicli in qualche ordine. Trova il periodo di $i$. Trova l'insieme $R(i)$ e il più piccolo $N$ tale che $n \in R(i)$ per ogni $n \ge N$. Confronta con la maggiorazione $q^2$ dell'@exr:markov-large-returns.
:::

::: exercise exr:markov-biased-walk {level=2}
Sia $(X_n)$ la passeggiata su $\mathbb{Z}$ con $P(i, i + 1) = p$ e $P(i, i - 1) = q = 1 - p$, con $p \ne \frac12$.

1. Dimostra che $P^{2n}(0, 0) = \binom{2n}{n} (pq)^n \le (4pq)^n$, e che $4pq < 1$.
2. Concludi che la passeggiata è transitoria, con il @thm:recurrence-criterion.
3. Spiega il risultato con la legge forte dei grandi numeri.
:::

::: exercise exr:markov-king {level=2}
Un re si muove su una scacchiera vuota, a ogni passo verso una casella scelta uniformemente tra le sue mosse possibili. Un re in un angolo ha 3 mosse, su un bordo 5 e all'interno 8. Trova la legge stazionaria e il numero medio di mosse perché un re che parte da un angolo ci torni.
:::

::: exercise exr:markov-restart {level=2}
Dimostra la @prop:markov-restart. Scrivi $A$ come unione disgiunta degli eventi $\{X_0 = i_0, \dots, X_m = i_m\}$ con $i_m = i$, e somma @eq:markov-path su questi cammini.
:::

::: exercise exr:markov-large-returns {level=2}
Dimostra il @lem:markov-aperiodic-power. Scrivi prima 1 come combinazione intera $c_1 a_1 + \dots + c_r a_r$ di un numero finito di elementi di $A$, con il @thm:bezout e per induzione su $r$. Poi raggruppa i termini positivi e quelli negativi in $p$ e $q$ con $p - q = 1$, e scrivi ogni $n \ge q^2$ come somma di copie di $p$ e $q$.
:::

::: exercise exr:markov-mean-time-eq {level=2}
Dimostra la parte 2 del @thm:first-step-analysis. Parti da $k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$ (@prop:tail-formula), e per la minimalità segui l'induzione della parte 1.
:::

::: exercise exr:markov-central-binomial {level=2}
Dimostra il @lem:markov-central-binomial. Mostra che $a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$, e confronta il quadrato di ogni fattore con $\frac{2k - 1}{2k + 1}$ e con $\frac{k - 1}{k}$.
:::

::: exercise exr:markov-geometric-tail {level=2}
Dimostra il @lem:markov-geometric-tail. Scegli $m_i$ con $P^{m_i}(i, k) > 0$, sia $m$ il più grande degli $m_i$ e $\varepsilon$ il più piccolo dei $P^{m_i}(i, k)$, e dimostra la maggiorazione su $\mathbb{P}_i(H_k > tm)$ per induzione su $t$ con la @prop:markov-restart. Poi usa la formula della coda e l'analisi del primo passo.
:::

::: exercise exr:markov-tv-formula {level=2}
Dimostra la @prop:markov-tv-formula. Per un evento $B$, confronta $\mu(B) - \nu(B)$ con la somma di $\mu(i) - \nu(i)$ su $B \cap B^*$, e usa il fatto che tutte e due le leggi hanno massa totale 1.
:::

::: exercise exr:markov-lean {level=2 lean=true}
In Mathlib, `Matrix.rowStochastic R n` è l'insieme delle matrici quadrate a elementi non negativi con ogni riga di somma 1, le matrici di transizione della @def:transition-matrix su un insieme finito. È un sottomonoido delle matrici rispetto alla moltiplicazione. Completa le dimostrazioni.

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n := by
  sorry

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n := by
  sorry
```

Poi spiega quale enunciato del capitolo esprime il secondo esempio, e perché il primo esempio è il passo della sua induzione.
:::

::: lean exr:markov-lean
:::

::: exercise exr:markov-pagerank-compute {level=2 compute=true}
Usa le funzioni `Google` e `PowerIteration` di `examples/P1/markov` sul web dell'@ex:markov-pagerank con il fattore di smorzamento $d = 0.5$, $0.85$ e $0.99$ e la tolleranza $10^{-12}$. Scrivi il PageRank e il numero di passi per ogni $d$. Come cambiano i valori delle pagine 3, 4 e 5 al crescere di $d$, e perché?
:::

::: exercise exr:markov-return-compute {level=2 compute=true}
Usa la funzione `ReturnFraction` di `examples/P1/markov` per stimare la probabilità che la passeggiata aleatoria semplice su $\mathbb{Z}^d$ torni a 0 entro $10^4$ passi, per $d = 1, 2, 3$, con $10^4$ passeggiate. Confronta con le probabilità di ritorno 1, 1 e $0.3405$. Per $d = 1$, confronta la frazione di passeggiate senza ritorno con $a_{5000} = \binom{10000}{5000} 2^{-10000}$.
:::

::: exercise exr:markov-excursions {level=3}
Sia $(X_n)$ una catena irriducibile ricorrente che parte da $k$, e siano $\tau_1 < \tau_2 < \cdots$ gli istanti $n \ge 1$ delle sue visite a $k$. Sia $L_1 = \tau_1$ e $L_r = \tau_r - \tau_{r-1}$ per $r \ge 2$. Dimostra con la @prop:markov-restart che per tutti i numeri interi positivi $l_1, \dots, l_r$,
$$ \mathbb{P}_k(L_1 = l_1, \dots, L_r = l_r) = \prod_{s=1}^{r} \mathbb{P}_k(T_k = l_s) . $$
Quindi le lunghezze delle escursioni sono indipendenti, ognuna con la legge di $T_k$. Questo è il passo che la dimostrazione del @thm:markov-ergodic lascia a te.
:::

::: exercise exr:markov-coupling-glue {level=3}
Nella dimostrazione del @thm:markov-convergence, sia $Z_n = Y_n$ per $n < T$ e $Z_n = X_n$ per $n \ge T$.

1. Mostra che $(Z_n)$ è una catena di Markov con matrice di transizione $P$ e legge iniziale $\nu$. Suggerimento: dato il passato della coppia fino all'istante $n$, lo stato successivo di $Z$ ha legge $P(Z_n, \cdot)$, sia per $T \le n$ sia per $T > n$.
2. Deduci $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ dal @lem:coupling-inequality.
:::

::: exercise exr:markov-pagerank-rate {level=3}
Sia $G$ la matrice del PageRank con fattore di smorzamento $d$ su $m$ pagine. Scrivi $G = (1 - d) U + d Q$, dove ogni riga di $U$ è la legge uniforme e $Q$ è la matrice del navigatore che segue solo i link, con una riga uniforme per una pagina senza link.

1. Mostra che $\mu U = \nu U$ per due leggi qualsiasi $\mu$ e $\nu$, quindi $\mu G - \nu G = d (\mu - \nu) Q$.
2. Mostra che $\sum_j |(\mu - \nu) Q (j)| \le \sum_i |\mu(i) - \nu(i)|$ per ogni matrice di transizione $Q$.
3. Concludi che $d_{TV}(\mu G^n, \pi) \le d^n$, dove $\pi$ è il PageRank.
:::

::: exercise exr:markov-tree-reversible {level=3}
Sia $P$ una matrice di transizione irriducibile su un insieme finito con $P(i, j) > 0$ esattamente quando $P(j, i) > 0$. Supponi che il grafo con un arco $ij$ per ogni coppia di questo tipo con $i \ne j$ sia un albero. Dimostra che la catena è reversibile. Suggerimento: fissa una radice $r$, poni $\pi(r) = 1$, e definisci $\pi$ lungo l'unico cammino da $r$ a ogni vertice con l'@eq:markov-detailed-balance. Poi normalizza.
:::

::: exercise exr:markov-polya-three {level=4 source=polya1921}
Questo esercizio completa la dimostrazione del @thm:polya-recurrence per $d = 3$. Sia $Q_n$ il più grande dei numeri $\frac{n!}{i! \, j! \, k!} 3^{-n}$ al variare di $i + j + k = n$.

1. Mostra che il valore massimo è raggiunto quando $i$, $j$, $k$ differiscono al più di 1. Suggerimento: se $i \ge j + 2$, confronta i termini per $(i, j, k)$ e $(i - 1, j + 1, k)$.
2. Usa la formula di Stirling (@thm:stirling) per mostrare che $Q_n \le \frac{c}{n}$ per una costante $c$ e ogni $n \ge 1$.
3. Concludi che $\sum_n P^{2n}(0, 0) < \infty$ per la passeggiata su $\mathbb{Z}^3$.
4. Pólya dimostrò anche che la passeggiata su $\mathbb{Z}^d$ è transitoria per ogni $d \ge 3$. Adatta l'argomento a $\mathbb{Z}^4$.
:::

## Parliamone

1. In un gioco da tavolo muovi la pedina con il lancio di un dado. La posizione della pedina è una catena di Markov? E in un gioco di carte dove le carte giocate non vengono rimesse nel mazzo?
2. La catena del meteo non è reversibile. Il tempo reale è reversibile? Come sarebbe un film del cielo visto all'indietro?
3. Il PageRank afferma che una pagina è importante se ha link da pagine importanti. Questa definizione è circolare? Come risolve il problema la legge stazionaria?
4. Un giocatore in un gioco equo contro un casinò ricco va in rovina con probabilità 1, eppure la sua somma media resta al valore iniziale. Come possono essere vere tutte e due le cose?
