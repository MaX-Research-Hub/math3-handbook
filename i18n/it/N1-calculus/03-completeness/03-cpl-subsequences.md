---
title: Sottosuccessioni e teorema di Bolzano-Weierstrass
source: content/N1-calculus/03-completeness/03-cpl-subsequences.md
source_hash: "8f904b26"
translator: agent
reviewed_by: ""
---

La successione $a_n = (-1)^n (1 + 1/n)$ diverge, ma è formata da due parti che convergono. I termini di indice pari sono $\tfrac32, \tfrac54, \tfrac76, \dots$ e tendono a 1. I termini di indice dispari sono $-2, -\tfrac43, -\tfrac65, \dots$ e tendono a $-1$. Una parte di una successione che mantiene l'ordine dei termini è una sottosuccessione.

::: definition def:subsequence (Sottosuccessione)
Sia $(a_n)$ una successione e sia $n_1 < n_2 < n_3 < \dots$ una successione strettamente crescente di interi positivi. La successione $(b_k)$ con $b_k = a_{n_k}$ è una **sottosuccessione** di $(a_n)$.
:::

L'indice di una sottosuccessione è $k$, non $n$. Il termine $b_k$ è il $k$-esimo termine che teniamo, e $n_k$ indica dove si trova nella successione originale. Per i termini pari sopra, $n_k = 2k$ e $b_k = a_{2k} = 1 + 1/(2k)$. Poiché gli $n_k$ sono interi positivi distinti in ordine crescente, per induzione si ottiene
$$ n_k \ge k \quad \text{per ogni } k . $$ {#eq:cpl-nk-ge-k}
La successione $a_1, a_1, a_2, a_2, \dots$ non è una sottosuccessione di $(a_n)$, poiché usa un termine due volte. La successione $a_2, a_1, a_3, a_4, \dots$ non è neppure una sottosuccessione, poiché cambia l'ordine.

## Sottosuccessioni di una successione convergente

::: proposition prop:cpl-subsequence-limit (Le sottosuccessioni conservano il limite)
Se $a_n \to L$, allora ogni sottosuccessione di $(a_n)$ tende anch'essa a $L$.
:::

::: proof
Sia $\varepsilon > 0$ e prendiamo $N$ tale che $\lvert a_n - L \rvert < \varepsilon$ per ogni $n \ge N$. Per $k \ge N$, l'@eq:cpl-nk-ge-k dà $n_k \ge k \ge N$, quindi $\lvert a_{n_k} - L \rvert < \varepsilon$.
:::

::: lean prop:cpl-subsequence-limit
:::

La proposizione dà un criterio rapido per la divergenza. Se due sottosuccessioni hanno limiti diversi, allora la successione non ha limite, altrimenti tenderebbero entrambe a quello. La @fig:cpl-subsequence lo mostra per l'esempio iniziale.

::: figure fig:cpl-subsequence {fig=n1-subsequence width=1}
La successione $a_n = (-1)^n (1 + 1/n)$. I termini pari $b_k = a_{2k}$ (punti pieni) formano una sottosuccessione che tende a 1, e i termini dispari (punti vuoti) formano una sottosuccessione che tende a $-1$. Due sottosuccessioni con limiti diversi mostrano che $(a_n)$ diverge.
:::

::: example ex:cpl-two-subsequences (Divergenza da due sottosuccessioni)
1. $a_n = \cos(n \pi / 3)$. La sottosuccessione $a_{6k} = 1$ tende a 1, e $a_{6k+3} = -1$ tende a $-1$. Quindi $(a_n)$ diverge.
2. $a_n = n^{(-1)^n}$, cioè $1, 2, \tfrac13, 4, \tfrac15, \dots$. I termini dispari tendono a 0, e i termini pari non sono limitati. Quindi $(a_n)$ diverge.
:::

## Il teorema di Bolzano-Weierstrass

Una successione limitata può non convergere. Il teorema seguente dice che ha sempre una parte che converge. Questa è la seconda conseguenza principale della completezza, e nei capitoli successivi la usiamo per dimostrare che una funzione continua su un intervallo chiuso ha un massimo.

::: theorem thm:bolzano-weierstrass (Teorema di Bolzano-Weierstrass)
Ogni successione limitata di numeri reali ha una sottosuccessione convergente.
:::

La prima dimostrazione dimezza un intervallo più volte e poi applica la proprietà degli intervalli incapsulati (@prop:reals-nested-intervals) del Capitolo 1. La @fig:cpl-bisection-bw mostra i passi per una successione.

::: proof
Sia $\lvert a_n \rvert \le M$ per ogni $n$, e sia $I_0 = [-M, M]$. Allora $I_0$ contiene $a_n$ per infiniti valori di $n$, anzi per tutti gli $n$.

Supponiamo che $I_k = [c_k, d_k]$ contenga $a_n$ per infiniti valori di $n$. Lo tagliamo nel punto medio in due metà chiuse. Almeno una metà contiene $a_n$ per infiniti valori di $n$, altrimenti $I_k$ conterrebbe solo un numero finito di termini. Sia $I_{k+1}$ una tale metà, quella sinistra se vanno bene entrambe. Si ottengono così intervalli chiusi
$$ I_0 \supseteq I_1 \supseteq I_2 \supseteq \dots , \qquad d_k - c_k = \frac{2M}{2^k} . $$
Per la @prop:reals-nested-intervals esiste un numero $x$ che appartiene a tutti.

Ora scegliamo gli indici. Sia $n_1$ un indice tale che $a_{n_1} \in I_1$. Quando $n_k$ è stato scelto, $I_{k+1}$ contiene $a_n$ per infiniti valori di $n$, quindi ce n'è uno con $n > n_k$; sia $n_{k+1}$ un tale indice. Allora $n_1 < n_2 < \dots$, e $a_{n_k}$ e $x$ appartengono entrambi a $I_k$, quindi
$$ \lvert a_{n_k} - x \rvert \le d_k - c_k = \frac{2M}{2^k} \le \frac{2M}{k} . $$
Il membro di destra tende a 0, quindi $a_{n_k} \to x$ per il @thm:squeeze.
:::

::: figure fig:cpl-bisection-bw {fig=n1-bisection-bw width=1}
La dimostrazione del @thm:bolzano-weierstrass per $a_n = (-1)^n (\tfrac12 + \tfrac1n)$. Ogni riga è una copia della retta reale, con i termini come tacche grigie. La barra spessa è $I_k$: prima $[-2, 2]$, poi $[-2, 0]$, $[-1, 0]$, $[-1, -\tfrac12]$, $[-\tfrac34, -\tfrac12]$ e $[-\tfrac58, -\tfrac12]$. Il punto pieno è il termine scelto $a_{n_k}$ con $n_k = 1, 3, 5, 7, 9$. Gli intervalli si restringono attorno a $-\tfrac12$.
:::

Nella figura, entrambe le metà di $[-2, 2]$ contengono infiniti termini, i dispari vicino a $-\tfrac12$ e i pari vicino a $\tfrac12$. La regola prende la metà sinistra, e da lì in poi gli intervalli seguono i termini dispari. La dimostrazione non dice come stabilire se una metà contenga infiniti termini. Per una successione data da una formula spesso si può decidere, ma in generale nessun calcolo finito può farlo. Quindi il teorema dimostra che il limite di una sottosuccessione esiste, senza dare un metodo per trovarlo.

## Una seconda dimostrazione, con le vette

La seconda dimostrazione trova una sottosuccessione monotona e poi applica il @thm:monotone-convergence. Funziona per ogni successione, limitata o no.

::: definition def:cpl-peak (Vetta)
Un termine $a_m$ è una **vetta** di $(a_n)$ se $a_m \ge a_n$ per ogni $n > m$.
:::

Pensa ai termini come a torri in fila, e a una persona sulla torre $m$ che guarda verso destra. Il termine è una vetta se nessuna torre successiva è più alta. La @fig:cpl-peak-points mostra una successione con infinite vette e una senza vette.

::: figure fig:cpl-peak-points {fig=n1-peak-points width=1}
Vette. (a) Per $a_n = (2 + (-1)^n)/n$ le vette sono i termini pari $3/n$. Da ogni vetta la vista verso destra (la linea sottile) passa sopra tutti i termini successivi, e le vette formano una sottosuccessione decrescente. (b) Per $b_n = -a_n$ non c'è nessuna vetta. Ogni termine ha dopo di sé un termine maggiore, e la scelta $n_1 = 1$, $n_2 = 3$, $n_3 = 5$, e così via, dà una sottosuccessione crescente (punti pieni).
:::

::: proposition prop:cpl-monotone-subsequence (Ogni successione ha una sottosuccessione monotona)
Ogni successione di numeri reali ha una sottosuccessione monotona.
:::

::: proof
Supponiamo prima che $(a_n)$ abbia infinite vette, con indici $m_1 < m_2 < \dots$. Ciascun $a_{m_k}$ è una vetta e $m_{k+1} > m_k$, quindi $a_{m_k} \ge a_{m_{k+1}}$. Le vette formano una sottosuccessione decrescente.

Supponiamo poi che ci sia solo un numero finito di vette. Sia $n_1$ un indice dopo l'ultima vetta, oppure $n_1 = 1$ se non ci sono vette. Il termine $a_{n_1}$ non è una vetta, quindi esiste un $n_2 > n_1$ con $a_{n_2} > a_{n_1}$. Nemmeno il termine $a_{n_2}$ è una vetta, quindi esiste un $n_3 > n_2$ con $a_{n_3} > a_{n_2}$. Per induzione si ottiene una sottosuccessione strettamente crescente.
:::

Se $(a_n)$ è limitata, la sottosuccessione monotona della @prop:cpl-monotone-subsequence è limitata, e converge per il @thm:monotone-convergence. Questo dimostra il @thm:bolzano-weierstrass per la seconda volta. La prima dimostrazione usava la proprietà degli intervalli incapsulati e la seconda la convergenza monotona, ed entrambe si fondano sulla completezza.

::: check chk:cpl-subsequences
1. La successione $a_3, a_5, a_7, \dots$ è una sottosuccessione di $(a_n)$? E $a_1, a_4, a_9, a_{16}, \dots$? E $a_2, a_2, a_3, a_3, \dots$?
2. Dimostra con due sottosuccessioni che $a_n = \sin(n \pi / 2)$ diverge.
3. Trova le vette di $a_n = 1/n$ e di $a_n = n$.
:::
