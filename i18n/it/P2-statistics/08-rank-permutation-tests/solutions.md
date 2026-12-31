---
title: Soluzioni
source: content/P2-statistics/08-rank-permutation-tests/solutions.md
source_hash: "2500fbcf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:perm-symmetry
1. In ordine i valori sono 0.3, 2.5, 4.0, 7.1, 7.1, e i due valori 7.1 condividono i ranghi 4 e 5. I ranghi sono $2, 4.5, 1, 4.5, 3$.
2. Gli altri tre ranghi possono stare in uno qualsiasi dei $3! = 6$ ordini, quindi la probabilità è $\frac{6}{120} = \frac{1}{20}$.
3. No. Variabili interscambiabili hanno la stessa legge, e $X$ e $2X$ hanno la stessa legge solo se $P(|X| > t) = P(|X| > 2^k t)$ per ogni $k$, e questo impone $X = 0$.
:::

::: answer chk:perm-sign
1. $P(S \ge 10) = \frac{66 + 12 + 1}{4096} = \frac{79}{4096} = 0.019$, quindi il valore p bilaterale è $0.039$.
2. $1 - 2 \cdot \frac{1}{32} = 0.9375$.
3. Una delle dieci differenze è 0. Non porta segno, quindi il test la esclude.
:::

::: answer chk:perm-signed-rank
1. I segni dei ranghi 1 e 2 danno $W^+ = 0, 1, 2, 3$, ognuno con probabilità $\frac14$.
2. I valori assoluti 0.4, 1.5, 2.2, 3.1 hanno i ranghi da 1 a 4, quindi $W^+ = 1 + 3 + 4 = 8$. Le medie di Walsh con $-1.5$ sono $-1.5$, $-0.55$, $0.35$ e $0.8$.
3. La legge sotto l'ipotesi nulla di $W^+$ richiede che i segni siano monete equilibrate indipendenti dalle grandezze $|D_i|$, e questo vale quando la legge di $D$ è simmetrica rispetto a $m_0$. Il test dei segni usa solo i segni, e $P(D > m_0) = \frac12$ vale per qualsiasi legge con mediana $m_0$.
:::

::: answer chk:perm-rank-sum
1. In ordine: 2.0 ($y$), 3.1 ($x$), 4.2 ($y$), 5.4 ($x$), 6.6 ($y$). Quindi $W = 1 + 3 + 5 = 9$ e $U = 2 + 1 = 3$, e $W = U + \frac{3 \cdot 4}{2} = 9$.
2. $E W = \frac{10 \cdot 21}{2} = 105$ e $\operatorname{Var} W = \frac{100 \cdot 21}{12} = 175$, quindi la deviazione standard è $13.2$.
3. Due: $xyyx$ e $yxxy$.
:::

::: answer chk:perm-permutation
1. I gruppi $\{5, 7\}, \{5, 1\}, \{5, 2\}, \{7, 1\}, \{7, 2\}, \{1, 2\}$ danno le differenze $4.5, -1.5, -0.5, 0.5, 1.5, -4.5$. Solo la suddivisione osservata raggiunge 4.5, quindi il valore p è $\frac16$.
2. $\frac{1}{20} = 0.05$.
3. Circa $\sqrt{0.04 \cdot 0.96 / 999} = 0.0062$.
:::

::: answer chk:perm-kruskal
1. $H = \frac{12}{42} \cdot \frac{9 + 49 + 121}{2} - 21 = 25.571 - 21 = 4.571$.
2. Le differenze sono $-1, 1, 0, -1, 1$, quindi $\sum d_i^2 = 4$ e $\rho_s = 1 - \frac{24}{120} = 0.8$.
3. La prima e la seconda coppia, e la quarta e la quinta, sono discordanti. Quindi $D = 2$, $C = 8$ e $\tau = \frac{6}{10} = 0.6$.
:::

::: answer chk:perm-ks
1. $F_1$ vale 0 sotto $u$ e 1 da $u$ in poi. La distanza massima da $F_0(x) = x$ è $u$ al crescere di $x$ fino a $u$, oppure $1 - u$ in $x = u$. Quindi $P(D_1 \le 0.9) = P(0.1 \le U \le 0.9) = 0.8$.
2. $\sqrt{400} \, D_n > 1.36$, cioè $D_n > 0.068$.
3. $F_m(t)$ e $G_n(t)$ contano i valori di ogni campione minori o uguali a $t$. Nei punti del campione complessivo questi conteggi dipendono solo dall'ordine del campione complessivo, e l'estremo superiore è raggiunto in un punto dei dati.
:::

::: answer chk:perm-efficiency
1. Circa $\frac{100}{0.637} = 157$.
2. $f(0) = \frac14$, quindi $4 \sigma^2 f(0)^2 = 4 \cdot \frac{\pi^2}{3} \cdot \frac{1}{16} = \frac{\pi^2}{12} = 0.822$.
3. La disuguaglianza $fh \ge fg$ deve valere ovunque $f > 0$. La densità $f$ può mettere massa fuori da $[-\sqrt5, \sqrt5]$, dove $g < 0 = h$.
:::

## Esercizi

::: solution exr:perm-sign-small
1. $P(S \ge 9) = \frac{220 + 66 + 12 + 1}{4096} = \frac{299}{4096} = 0.073$, quindi il valore p bilaterale è $0.146$.
2. $P(S \ge 10) = \frac{79}{4096}$ dà il valore bilaterale $0.039$, mentre $S = 9$ dà $0.146$. Il test rifiuta quando 10 o più giorni favoriscono un percorso, con livello esatto $0.039$.
:::

::: solution exr:perm-rank-sum-small
1. In ordine: 1.8, 2.4 ($x$), 2.9 ($y$), 3.1 ($x$), 3.6, 4.0, 5.2 ($y$). Quindi $W = 3 + 5 + 6 + 7 = 21$, e $U = 4 + 4 + 3 = 11$. Infatti $W = 11 + \frac{4 \cdot 5}{2}$.
2. $W_x = 1 + 2 + 4 = 7$. I sottoinsiemi con somma al più 7 sono $\{1, 2, 3\}$ e $\{1, 2, 4\}$, quindi il valore p è $\frac{2}{35} = 0.057$.
:::

::: solution exr:perm-spearman-five
1. I ranghi di $y$ sono $2, 1, 4, 3, 5$. Le differenze sono $-1, 1, -1, 1, 0$, quindi $\rho_s = 1 - \frac{6 \cdot 4}{120} = 0.8$. Le coppie 1 e 2, e 3 e 4, sono discordanti, quindi $\tau = \frac{8 - 2}{10} = 0.6$.
2. I ranghi non cambiano, quindi $\rho_s$ e $\tau$ restano gli stessi. La correlazione di Pearson scende a $0.756$.
:::

::: solution exr:perm-signed-rank-four
1. $W^+$ è la somma di un sottoinsieme di $\{1, 2, 3, 4\}$. Le somme da 3 a 7 hanno due sottoinsiemi ognuna, per esempio $3 = 3 = 1 + 2$; le altre ne hanno uno.
2. $E W^+ = \frac{80}{16} = 5 = \frac{4 \cdot 5}{4}$ e $E (W^+)^2 = \frac{520}{16} = 32.5$, quindi la varianza è $7.5 = \frac{4 \cdot 5 \cdot 9}{24}$.
3. Il valore p bilaterale minimo è $\frac{2}{16} = 0.125$. In generale è $\frac{2}{2^n}$, che è al più 0.05 a partire da $n = 6$.
:::

::: solution exr:perm-rank-moments
1. $R_i$ è uniforme su $1, \dots, N$, quindi $E R_i = \frac{N+1}{2}$ e $E R_i^2 = \frac{(N+1)(2N+1)}{6}$, da cui $\frac{N^2 - 1}{12}$.
2. La somma è costante, quindi $0 = \operatorname{Var} \sum_i R_i = N \operatorname{Var} R_1 + N(N-1) \operatorname{Cov}(R_1, R_2)$, e $\operatorname{Cov}(R_1, R_2) = -\frac{N+1}{12}$.
3. $W$ è una somma di $n$ ranghi, quindi $E W = \frac{n(N+1)}{2}$ e $\operatorname{Var} W = n \frac{N^2 - 1}{12} - n(n-1) \frac{N+1}{12} = \frac{mn(N+1)}{12}$.
:::

::: solution exr:perm-hodges-lehmann
1. In ordine le medie di Walsh sono $-0.4$, 0.15, 0.35, 0.55, 0.7, 0.9, 0.95, 1.1, 1.1, 1.3, 1.5, 1.5, 1.7, 1.9, 2.3. L'ottava è la stima, 1.1. La media è 1.04 e la mediana 1.1.
2. Solo il valore più piccolo in valore assoluto è negativo, quindi $W^+ = 15 - 1 = 14$. Solo $W^+ = 14$ e $15$ sono altrettanto grandi, quindi il valore p è $\frac{2}{32} = 0.0625$.
:::

::: solution exr:perm-median-interval
1. Per la @prop:perm-sign-interval il livello di confidenza è $1 - 2 P(S \le 3)$ con $S \sim \operatorname{Bin}(15, \frac12)$, e $P(S \le 3) = \frac{576}{32768}$. Questo dà $0.965$. Con $P(S \le 4) = \frac{1941}{32768}$ il secondo intervallo ha $0.882$.
2. Le differenze ordinate danno $[x_{(4)}, x_{(12)}] = [8, 49]$. L'intervallo dei ranghi con segno $[4.0, 41.5]$ ha quasi lo stesso livello di confidenza ed è più corto, perché usa anche le grandezze.
:::

::: solution exr:perm-two-sample-three
1. Ogni valore di $x$ supera ogni valore di $y$, quindi nessun'altra suddivisione dei 6 valori dà una differenza $\bar x - \bar y$ maggiore. Il valore p unilaterale è $\frac{1}{20}$, e quello bilaterale è $\frac{2}{20} = 0.1$, dalla suddivisione osservata e dalla sua immagine speculare.
2. I ranghi di $x$ sono 4, 5, 6, la somma dei ranghi massima, quindi i valori p coincidono. Ogni suddivisione e la sua immagine speculare danno lo stesso $|\bar x - \bar y|$, quindi almeno 2 delle 20 suddivisioni sono sempre pari o superiori al valore osservato.
:::

::: solution exr:perm-kw-two-groups
1. Il primo membro è $\sum_i R_i - N \frac{N+1}{2} = 0$.
2. Con $W = n_2 \bar R_2$, la parte 1 dà $n_2 (\bar R_2 - \frac{N+1}{2}) = W - E W = -n_1 (\bar R_1 - \frac{N+1}{2})$. Quindi $\sum_i n_i (\bar R_i - \frac{N+1}{2})^2 = (W - E W)^2 (\frac{1}{n_1} + \frac{1}{n_2}) = \frac{N (W - EW)^2}{mn}$, e $H = \frac{12 (W - EW)^2}{mn(N+1)}$.
:::

::: solution exr:perm-ks-small
1. Gli ordini $xxyy$ e $yyxx$ danno $D = 1$; gli altri 4 danno $D = \frac12$. Quindi $P(D_{2,2} = 1) = \frac13$ e $P(D_{2,2} = \frac12) = \frac23$.
2. $D_{3,3} = 1$ solo per $xxxyyy$ e $yyyxxx$. $D_{3,3} = \frac13$ quando i due conteggi non differiscono mai più di 1 lungo l'ordine; ci sono 8 ordini di questo tipo. I restanti 10 danno $\frac23$.
:::

::: solution exr:perm-compute
1. I valori di $c$ sono 3, 8, 25 e 52, con $P(W^+ \le c) = 0.020, 0.024, 0.024, 0.024$. I valori normali sono 4.0, 8.3, 25.5 e 52.5, quindi l'approssimazione normale è vicina al valore esatto a partire da $n = 10$.
2. Per $U$ i valori sono 2, 13 e 23, con probabilità $0.016, 0.025, 0.022$. I valori normali sono 3.1, 13.3 e 24.1.
3. Una simulazione ha dato $0.0515$, entro l'errore Monte Carlo $\sqrt{0.05 \cdot 0.95 / 2000} = 0.005$ da 0.05, come prevede la @prop:perm-monte-carlo-valid.
:::

::: hint exr:perm-spearman-null
I ranghi hanno media $\frac{n+1}{2}$ e varianza $\frac{n^2 - 1}{12}$, da cui la formula della parte 1. Fissato $R$, il vettore $S$ è ancora uniforme. Nel punto 2 sviluppa la varianza come doppia somma e usa la covarianza $-\frac{n+1}{12}$ per $j \ne i$. Nel punto 3, $0.809 \cdot 3 = 2.43$ dà il valore p bilaterale normale $0.015$.
:::

::: hint exr:perm-randomized-level
$\gamma = \frac{0.05 \cdot 512 - 20}{72} = \frac{7}{90} = 0.078$. In generale, scegli il taglio con $P(\text{oltre}) \le \alpha < P(\text{almeno oltre})$ e poni $\gamma = \frac{\alpha - P(\text{oltre})}{P(\text{al taglio})}$.
:::

::: hint exr:perm-are-laplace
Laplace: $\sigma^2 = 2$, $f(0) = \frac12$, $\int f^2 = \frac14$. Uniforme: $\sigma^2 = \frac1{12}$, $f(0) = 1$, $\int f^2 = 1$. Logistica: $12 \cdot \frac{\pi^2}{3} \cdot \frac{1}{36} = \frac{\pi^2}{9} = 1.097$.
:::

::: hint exr:perm-wilcoxon1945
Manda ogni rango $r$ in $2n + 1 - r$. Ci sono 4 sottoinsiemi con somma al più 17 e 12 con somma al più 19, su 252, quindi i valori p sono $0.016$ e $0.048$. Per la parte 3, sostituire i ranghi di un gruppo di valori uguali con la loro media mantiene la somma e riduce la somma dei quadrati degli scarti.
:::

::: hint exr:perm-mann-whitney
Se il valore massimo è un $Y$, supera tutti gli $m$ valori $X_i$ e aggiunge $m$ a $U$. Per la parte 2 usa $E U = \frac mN E U_{m-1,n} + \frac nN (m + E U_{m,n-1})$ e lo stesso per $E U^2$.
:::

::: hint exr:perm-hodges-lehmann-source
Tutti i termini di $f_c^2$ sono non negativi, e $\int \varphi^2 = \frac{1}{2\sqrt\pi}$. La varianza è $1 - \varepsilon + \varepsilon c^2$. Nel punto 3 dividi l'@eq:perm-are-wilcoxon per la @prop:perm-are-sign: il rapporto è $\frac32$ per la legge normale e 3 per la legge uniforme.
:::
