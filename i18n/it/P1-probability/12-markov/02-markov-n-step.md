---
title: Le probabilità in n passi
source: content/P1-probability/12-markov/02-markov-n-step.md
source_hash: "214a1d5b"
translator: agent
reviewed_by: ""
---

La matrice di transizione dà la legge di un passo. Quanto è probabile la pioggia tra tre giorni, dato il sole oggi? La risposta è una somma sui cammini di lunghezza 3 da sereno a piovoso. Questa sezione mette ordine in queste somme.

Per $n \ge 0$ definiamo i numeri $P^n(i, j)$ con
$$ P^0(i, j) = \begin{cases} 1 & i = j , \\ 0 & i \ne j , \end{cases} \qquad P^{n+1}(i, j) = \sum_{k \in S} P^n(i, k) \, P(k, j) . $$ {#eq:markov-n-step}
Quindi $P^1 = P$. Quando $S$ è numerabile, le somme sono serie a termini non negativi. Per induzione sono al più 1, e la somma di ogni riga di $P^n$ è 1: $\sum_j P^{n+1}(i, j) = \sum_k P^n(i, k) \sum_j P(k, j) = \sum_k P^n(i, k) = 1$. L'ordine delle due somme si può cambiare perché tutti i termini sono non negativi. Quindi $P^n$ è una matrice di transizione.

Sviluppando la formula ricorsiva, $P^n(i, j)$ diventa una somma sui cammini:
$$ P^n(i, j) = \sum_{k_1, \dots, k_{n-1} \in S} P(i, k_1) P(k_1, k_2) \cdots P(k_{n-1}, j) . $$ {#eq:markov-paths}
Ogni termine è il peso di un cammino di lunghezza $n$ da $i$ a $j$ nel grafo di transizione. Un cammino che usa una freccia che non esiste ha peso 0.

::: theorem thm:chapman-kolmogorov (Equazioni di Chapman-Kolmogorov)
Sia $(X_n)$ una catena di Markov con legge iniziale $\mu$ e matrice di transizione $P$.

1. Per ogni $m, n \ge 0$ e per tutti gli stati $i, j$ con $\mathbb{P}(X_m = i) > 0$, $\mathbb{P}(X_{m+n} = j \mid X_m = i) = P^n(i, j)$.
2. La legge di $X_n$ è $\mu P^n$: $\mathbb{P}(X_n = j) = \sum_{i} \mu(i) P^n(i, j)$.
3. Per ogni $m, n \ge 0$ e per tutti gli stati $i, j$,
$$ P^{m+n}(i, j) = \sum_{k \in S} P^m(i, k) \, P^n(k, j) . $$ {#eq:markov-ck}
:::

::: proof
Parte 2. L'evento $\{X_n = j\}$ è unione disgiunta degli eventi $\{X_0 = i, X_1 = k_1, \dots, X_{n-1} = k_{n-1}, X_n = j\}$ su tutti gli $i, k_1, \dots, k_{n-1}$. Somma le loro probabilità dall'@eq:markov-path, e usa l'@eq:markov-paths:
$$ \mathbb{P}(X_n = j) = \sum_i \mu(i) \sum_{k_1, \dots, k_{n-1}} P(i, k_1) \cdots P(k_{n-1}, j) = \sum_i \mu(i) P^n(i, j) . $$

Parte 1. Per la @prop:markov-restart con $A = \{X_m = i\}$, la catena dopo il tempo $m$ è la catena partita da $i$. La Parte 2 per questa catena, con $\mu$ uguale alla massa puntuale in $i$, dà $\mathbb{P}(X_{m+n} = j \mid X_m = i) = \mathbb{P}_i(X_n = j) = P^n(i, j)$.

Parte 3. Dividi ogni cammino di lunghezza $m + n$ da $i$ a $j$ nell'@eq:markov-paths nel suo stato $k$ dopo $m$ passi. I cammini con un dato $k$ contribuiscono con il prodotto della somma sui primi $m$ passi, che è $P^m(i, k)$, e della somma sugli ultimi $n$ passi, che è $P^n(k, j)$.
:::

::: lean thm:chapman-kolmogorov
:::

Sydney Chapman scrisse equazioni di questa forma nel 1928 per il moto delle particelle, e Andrej Kolmogorov le mise alla base della sua teoria dei processi di Markov nel 1931. A parole, @eq:markov-ck dice: per andare da $i$ a $j$ in $m + n$ passi, la catena deve trovarsi da qualche parte al tempo $m$.

::: example ex:markov-weather-two (Due giorni avanti)
Nella catena del meteo, numera gli stati sereno 0, nuvoloso 1, piovoso 2. La riga del sereno in $P^2$ è
$$ P^2(0, j) = \sum_k P(0, k) P(k, j) = 0.7 \, P(0, j) + 0.2 \, P(1, j) + 0.1 \, P(2, j) . $$
Per $j = 0, 1, 2$ si ottiene
$$ 0.49 + 0.06 + 0.02 = 0.57 , \qquad 0.14 + 0.08 + 0.03 = 0.25 , \qquad 0.07 + 0.06 + 0.05 = 0.18 . $$
La pioggia due giorni dopo un giorno di sole ha probabilità 0.18, contro 0.1 per la pioggia il giorno dopo. Un passo in più dà la riga $(0.510, 0.268, 0.222)$ di $P^3$, e dopo 5 passi la riga è $(0.46848, 0.2794, 0.25212)$. La @fig:n-step mostra queste leggi. Si avvicinano alla legge $\left(\frac{21}{46}, \frac{13}{46}, \frac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609)$, e dopo 20 passi coincidono con questa fino a 6 decimali. Le Sezioni 6 e 7 spiegano questo limite.
:::

::: figure fig:n-step {fig=p1-n-step width=1}
La legge del meteo dopo $n$ giorni, partendo dal sereno al giorno 0, per $n = 1, 2, 5, 20$: la riga del sereno in $P^n$, con S, N, P per sereno, nuvoloso, piovoso. I trattini indicano la legge $\frac{1}{46}(21, 13, 12)$. Le barre si avvicinano ai trattini, e a $n = 20$ la massima differenza è sotto $10^{-6}$.
:::

La Parte 2 del teorema è il modo di calcolare la legge di $X_n$ al computer. Non serve calcolare $P^n$. Fai avanzare la legge un passo alla volta: $\mu P^{n+1} = (\mu P^n) P$. Ogni passo legge la matrice una volta sola. Il metodo `Forward` del pacchetto Go fa un passo.

::: pitfall pit:markov-power-entry
L'elemento $P^n(i, j)$ non è la potenza $P(i, j)^n$. Nella catena del meteo, $P(0, 2)^2 = 0.01$, ma $P^2(0, 2) = 0.18$. La potenza $P(i, j)^n$ è la probabilità di un cammino, quello che resta sulla freccia $i \to j$; ha senso solo per $i = j$, come $P(i, i)^n$, la probabilità di restare in $i$ per $n$ passi. L'elemento $P^n(i, j)$ somma tutti i cammini.
:::

## La matrice di transizione come matrice {#sec:markov-matrix-link link=A1}

Questa sezione usa le matrici di A1, e il resto del capitolo non ne dipende. Per uno spazio degli stati finito $S = \{1, \dots, m\}$ i numeri $P(i, j)$ formano una [[matrix|matrice]] $m \times m$ $P$. La formula ricorsiva @eq:markov-n-step è il [[matrix-product|prodotto di matrici]]: $P^{n+1} = P^n P$, quindi $P^n$ è la $n$-esima potenza di $P$, e l'@eq:markov-ck è la regola $P^{m+n} = P^m P^n$. Una legge $\mu$ è un vettore riga, e la legge di $X_n$ è il vettore riga $\mu P^n$.

A1 scrive una catena di Markov con le colonne: la sua [[stochastic-matrix|matrice stocastica]] (@def:stochastic-matrix) ha colonne con somma 1, e il vettore di stato è una colonna $\mathbf{x}_{n+1} = A \mathbf{x}_n$. Le due forme sono trasposte l'una dell'altra: $A = P^{\mathsf T}$. I libri di probabilità usano le righe, come qui, perché un cammino si legge da sinistra a destra.

Due fatti di A1 spiegano il limite nella @fig:n-step. Primo, 1 è un autovalore di ogni matrice stocastica (@thm:stochastic-eigenvalue). Nella forma a righe, il vettore $\mathbf{1}$ di tutti uni soddisfa $P \mathbf{1} = \mathbf{1}$, perché l'elemento $i$ di $P \mathbf{1}$ è la somma di riga $\sum_j P(i, j) = 1$. Secondo, se $P$ ha una base di autovettori, allora la potenza $P^n$ è una somma di termini $\lambda^n$ moltiplicati per matrici fisse. La matrice del meteo ha gli autovalori
$$ 1 , \qquad \lambda_2 = \frac{3 + \sqrt 3}{10} \approx 0.4732 , \qquad \lambda_3 = \frac{3 - \sqrt 3}{10} \approx 0.1268 . $$
Quindi $P^n$ tende alla matrice con la parte dell'autovalore 1, e l'errore cala come $0.4732^n$. Ogni riga del limite è l'autovettore a sinistra $\pi$ con $\pi P = \pi$ e con somma degli elementi uguale a 1. La Sezione 6 trova questo vettore senza matrici, e la Sezione 7 dimostra il limite senza autovalori. La dimostrazione con le matrici richiede gli autovalori di $P$; la dimostrazione con l'accoppiamento funziona per ogni catena finita, irriducibile e aperiodica.

::: check chk:markov-n-step
1. Nella catena dell'@ex:markov-three, calcola $P^2(1, j)$ per $j = 1, 2, 3$.
2. Nella catena del meteo, trova $P^2(2, 0)$, la probabilità di sole due giorni dopo la pioggia.
3. Spiega con l'@eq:markov-ck perché $P^{2n}(i, i) \ge P^n(i, j) P^n(j, i)$ per tutti gli stati $i, j$.
:::
