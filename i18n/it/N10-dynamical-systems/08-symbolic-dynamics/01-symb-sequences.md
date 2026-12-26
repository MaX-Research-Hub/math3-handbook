---
title: Spazi di successioni
source: content/N10-dynamical-systems/08-symbolic-dynamics/01-symb-sequences.md
source_hash: "53739c6f"
translator: agent
reviewed_by: ""
---

I nomi nel primo esempio sono successioni infinite di simboli. Questa sezione fa dell'insieme di tutte le successioni di questo tipo uno spazio metrico. Due successioni sono vicine quando coincidono in un lungo blocco iniziale, e lo spazio si rivela una copia dell'insieme di Cantor.

## Successioni di simboli

Fissa un intero $N \ge 2$ e l'alfabeto $\{ 0, 1, \ldots, N - 1 \}$. Una *parola* di lunghezza $n$ è una stringa finita $w = w_0 w_1 \ldots w_{n-1}$ di simboli, e una *successione* è una stringa infinita $s = s_0 s_1 s_2 \ldots$, indicizzata da $0$. Sia $\delta(a, b)$ uguale a $0$ quando $a = b$ e $1$ altrimenti.

::: definition def:symb-sequence-space (Lo spazio delle successioni)
Lo **spazio delle successioni** $\Sigma_N$ è l'insieme di tutte le successioni $s = s_0 s_1 s_2 \ldots$ con $s_i \in \{ 0, 1, \ldots, N - 1 \}$, munito della distanza
$$ d(s, t) = \sum_{i = 0}^{\infty} \frac{\delta(s_i, t_i)}{2^i} . $$ {#eq:symb-metric}
:::

La serie converge, e $0 \le d(s, t) \le 2$. Come insieme, $\Sigma_2$ è il cubo di Cantor $\{ 0, 1 \}^{\mathbb{N}}$ della @def:tych-cantor-cube. La distanza dell'@eq:symb-metric è il doppio della metrica prodotto (@eq:cpt-product-metric), costruita sulla metrica discreta $\delta$ di ogni fattore, con gli indici spostati di uno. Quindi è una metrica, e una successione di punti di $\Sigma_N$ converge se e solo se ogni coordinata converge, cioè quando ogni coordinata è costante da un certo indice in poi. Per esempio, i punti $t^{(k)} = 0^k 1 1 1 \ldots$, con $k$ zeri iniziali, convergono a $000\ldots$, poiché $d(t^{(k)}, 000\ldots) = 2^{1 - k}$.

La metrica dà più peso alla prima differenza. Se $s$ e $t$ differiscono per la prima volta in posizione $n$, allora
$$ \frac{1}{2^n} \le d(s, t) \le \sum_{i \ge n} \frac{1}{2^i} = \frac{1}{2^{n-1}} . $$
Quindi la prima posizione in cui due successioni differiscono determina la loro distanza a meno di un fattore $2$.

## Cilindri

Gli insiemi di successioni che iniziano con una data parola hanno il ruolo degli intervalli della retta.

::: definition def:symb-cylinder (Cilindro)
Sia $w = w_0 \ldots w_{n-1}$ una parola di lunghezza $n \ge 1$. L'**insieme cilindro** di $w$ è
$$ [w] = \{ s \in \Sigma_N : s_i = w_i \text{ per } 0 \le i < n \} . $$
:::

I cilindri di lunghezza $n$ scompongono $\Sigma_N$ in $N^n$ pezzi disgiunti, e ciascuno si scompone in $N$ cilindri di lunghezza $n + 1$. Per $s \in \Sigma_N$, scrivi $[s_0 \ldots s_{n-1}]$ per il cilindro di lunghezza $n$ che contiene $s$.

::: proposition prop:symb-cylinders (Cilindri e palle)
Siano $s, t \in \Sigma_N$ e $n \ge 1$.

1. Se $s_i = t_i$ per ogni $i < n$, allora $d(s, t) \le 2^{-(n-1)}$. Se $d(s, t) < 2^{-(n-1)}$, allora $s_i = t_i$ per ogni $i < n$.
2. La palla aperta di raggio $2^{-(n-1)}$ centrata in $s$ è contenuta nel cilindro $[s_0 \ldots s_{n-1}]$, e il cilindro è contenuto nella palla chiusa dello stesso raggio.
3. Ogni cilindro è aperto e chiuso, e i cilindri formano una base della topologia di $\Sigma_N$.
:::

::: proof
La parte 1 è la stima sopra: se la prima differenza è nella posizione $m < n$, allora $d(s, t) \ge 2^{-m} \ge 2^{-(n-1)}$. La parte 2 riformula la parte 1. Per la parte 3, un punto $t \in [w]$ con $w$ di lunghezza $n$ ha la palla di raggio $2^{-(n-1)}$ di centro $t$ contenuta in $[w]$, per la parte 2, quindi $[w]$ è aperto. Il suo complementare è l'unione degli altri cilindri di lunghezza $n$, che sono aperti, quindi $[w]$ è chiuso. Ogni palla aperta attorno a $s$ contiene un cilindro $[s_0 \ldots s_{n-1}]$ con $n$ grande, per la parte 2, quindi i cilindri formano una base.
:::

La @fig:symb-cylinders disegna i cilindri di $\Sigma_2$ come pezzi dell'insieme di Cantor, con l'applicazione del @thm:tych-cantor-cube.

::: figure fig:symb-cylinders {fig=n10-symb-cylinders panels=1 width=0.8}
I cilindri di $\Sigma_2$ di lunghezze $n = 1, 2, 3, 4$, disegnati come le loro immagini secondo $h(s) = \sum_k 2 s_k 3^{-(k+1)}$. Il cilindro $[w]$ va alla parte dell'insieme di Cantor nell'intervallo di lunghezza $3^{-n}$ le cui cifre ternarie sono $2w$. I cilindri che contengono la successione $s = 01101001\ldots$ sono in colore; sono annidati, uno per riga. Due successioni nello stesso cilindro di lunghezza $n$ distano al più $2^{-(n-1)}$ rispetto all'@eq:symb-metric.
:::

## Lo spazio delle successioni è un insieme di Cantor

Un punto di uno spazio metrico è isolato se qualche palla centrata in quel punto non contiene altri punti. Uno spazio è totalmente disconnesso se i suoi unici sottoinsiemi connessi sono l'insieme vuoto e i punti singoli.

::: proposition prop:symb-cantor (Lo spazio delle successioni)
Lo spazio $\Sigma_N$ è compatto, non ha punti isolati ed è totalmente disconnesso. L'applicazione
$$ h(s) = \sum_{k = 0}^{\infty} \frac{2 s_k}{3^{k+1}} $$
è un omeomorfismo da $\Sigma_2$ sull'insieme di Cantor $C$, e manda ogni cilindro $[w]$ su $C \cap I_w$, dove $I_w$ è l'intervallo della @prop:cpt-cantor-digits con le cifre $2 w_0, \ldots, 2 w_{n-1}$.
:::

::: proof
Ogni fattore $\{ 0, \ldots, N - 1 \}$ è finito, quindi compatto, e $\Sigma_N$ è compatto per il @thm:cpt-countable-product, poiché la sua metrica è il doppio della metrica prodotto. Sia $s \in \Sigma_N$ e $n \ge 0$, e sia $t$ diverso da $s$ solo in posizione $n$. Allora $d(s, t) = 2^{-n}$, quindi ogni palla centrata in $s$ contiene altri punti, e $s$ non è isolato.

Sia $s \ne t$, e sia $n$ una posizione in cui differiscono. Il cilindro $U = [s_0 \ldots s_n]$ è aperto e chiuso per la @prop:symb-cylinders, contiene $s$ e non $t$. Un insieme $Y$ che contiene $s$ e $t$ è l'unione degli insiemi disgiunti $Y \cap U$ e $Y \setminus U$, aperti in $Y$ e non vuoti. Quindi $Y$ non è connesso, e $\Sigma_N$ è totalmente disconnesso.

L'enunciato su $h$ è il @thm:tych-cantor-cube, insieme alla @prop:cpt-cantor-digits: le successioni in $[w]$ vanno ai numeri di $C$ le cui prime $n$ cifre ternarie sono $2 w_0, \ldots, 2 w_{n-1}$.
:::

Lo stesso ragionamento vale con le cifre $0, 2, \ldots, 2N - 2$ in base $2N - 1$. Quindi $\Sigma_N$ è omeomorfo a un sottoinsieme di $[0, 1]$ costruito come l'insieme di Cantor, conservando $N$ intervalli uguali su $2N - 1$ a ogni stadio. Un teorema di Brouwer dice che ogni spazio metrico compatto, totalmente disconnesso e senza punti isolati è omeomorfo all'insieme di Cantor. Quindi ogni $\Sigma_N$ è una copia di $C$. Per $N = 4$ un omeomorfismo diretto scrive ogni simbolo con due cifre binarie (@exr:symb-distance).

::: check chk:symb-sequences
1. Calcola $d(s, t)$ per $s = 0101\,0000\ldots$ e $t = 0110\,0000\ldots$ in $\Sigma_2$, tutte e due uguali a $0$ dalla posizione $4$ in poi.
2. Quale cilindro di lunghezza $3$ contiene la palla di raggio $\frac14$ centrata in $s = 1011\ldots$?
3. Dimostra che l'insieme delle successioni con $s_0 = s_1$ è aperto e chiuso in $\Sigma_2$.
:::
