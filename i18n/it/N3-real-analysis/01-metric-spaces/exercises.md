---
title: Esercizi
source: content/N3-real-analysis/01-metric-spaces/exercises.md
source_hash: "a3253f67"
translator: agent
reviewed_by: ""
---

::: exercise exr:ms-axioms-practice {level=1}
Decidi quali di queste funzioni sono metriche. Per ciascuna che non lo è, indica una proprietà che non vale e fornisci dei punti in cui non vale.

1. $d(x, y) = |x^3 - y^3|$ su $\mathbb{R}$.
2. $d(x, y) = |x - 2y|$ su $\mathbb{R}$.
3. $d(x, y) = \sqrt{|x - y|}$ su $\mathbb{R}$.
4. $d(x, y) = |x_1 - y_1|$ su $\mathbb{R}^2$.
5. $d(x, y) = |\log(x / y)|$ sui numeri reali positivi.
:::

::: exercise exr:ms-sequence-distances {level=1}
Sia $x_k = 2^{1-k}$ e $z_k = (-1)^{k+1} 2^{1-k}$ per $k \ge 1$, così che $x = (1, \tfrac12, \tfrac14, \dots)$ e $z = (1, -\tfrac12, \tfrac14, \dots)$.

1. Calcola $d_1(x, 0)$, $d_2(x, 0)$ e $d_\infty(x, 0)$, dove $0$ è la successione nulla.
2. Calcola $d_1(x, z)$, $d_2(x, z)$ e $d_\infty(x, z)$.
3. Decidi quali degli spazi $\ell^1$, $\ell^2$ e $\ell^\infty$ contengono le successioni $1/k$, $(-1)^k$ e $1/k^2$.
:::

::: exercise exr:ms-hamming-practice {level=1}
1. Calcola $d_H(\mathtt{1100110}, \mathtt{1010101})$ e $d_H(\mathtt{GATTACA}, \mathtt{GACTATA})$.
2. Elenca le parole di $\{0, 1\}^3$ a distanza esattamente 2 da $\mathtt{101}$.
3. Quante parole di $\{0, 1\}^4$ appartengono alla palla chiusa di raggio 2 centrata in $\mathtt{0000}$?
4. Per parole $u$ e $v$ di $\{0, 1\}^n$, sia $u \oplus v$ la parola con un 1 esattamente nelle posizioni in cui $u$ e $v$ differiscono. Dimostra che $d_H(u, v)$ è il numero di uni in $u \oplus v$.
:::

::: exercise exr:ms-p-adic-practice {level=1}
1. Calcola $|\tfrac{3}{40}|_p$ per $p = 2$, $3$, $5$ e $7$, e verifica che il prodotto di questi quattro numeri e $|\tfrac{3}{40}|$ sia 1.
2. Calcola $|2^{10} - 1|_2$, $|2^{10} - 1|_3$ e $|2^{10} - 1|_{11}$.
3. Elenca gli interi $x$ con $0 \le x \le 100$ e $|x - 1|_5 \le \tfrac{1}{25}$.
4. Dimostra che $|n|_p \le 1$ per ogni intero $n$ e ogni primo $p$.
:::

::: exercise exr:ms-truncated-metric {level=2}
Sia $(X, d)$ uno spazio metrico.

1. Dimostra che $d'(x, y) = \min(d(x, y), 1)$ è una metrica su $X$.
2. Dimostra che $d''(x, y) = d(x, y) / (1 + d(x, y))$ è una metrica su $X$. Usa il fatto che $t \mapsto t/(1 + t)$ cresce su $[0, \infty)$, e dimostra che $\frac{a + b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b}$ per $a, b \ge 0$.
3. Dimostra che $X$ è limitato rispetto a $d'$ e a $d''$. Dimostra che $d'$ ha le stesse palle aperte di $d$ per ogni raggio $r \le 1$, ed esprimi ogni palla di $d''$ di raggio $r < 1$ come palla di $d$.
4. Per $X = \mathbb{R}$, dimostra che $d$ e $d'$ non sono confrontabili a meno di fattori come nell'@eq:ms-comparable.
:::

::: exercise exr:ms-quadrilateral {level=2}
Sia $(X, d)$ uno spazio metrico.

1. Dimostra che $|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$ per ogni $x$, $x'$, $y$ e $y'$ in $X$.
2. Dimostra la disuguaglianza poligonale $d(x_0, x_n) \le d(x_0, x_1) + d(x_1, x_2) + \dots + d(x_{n-1}, x_n)$ per induzione su $n$.
3. Deduci la @prop:ms-reverse-triangle dal punto 1.
:::

::: exercise exr:ms-ball-diameters {level=2}
1. Nel piano, calcola il diametro di ciascuna delle tre palle unitarie chiuse di $d_1$, $d_2$ e $d_\infty$ centrate nell'origine, misurato in ciascuna delle tre metriche. Disponi i nove numeri in una tabella.
2. Dimostra che $\operatorname{diam} \overline{B}(x, r) \le 2r$ in ogni spazio metrico.
3. Dimostra che la palla chiusa $\overline{B}(0, r)$ di $\ell^\infty$ ha diametro esattamente $2r$, e fornisci uno spazio metrico e una palla chiusa di raggio 1 con diametro 0.
:::

::: exercise exr:ms-railway {level=2}
Sia $P$ l'origine del piano e $\lVert x \rVert$ la lunghezza euclidea. Poniamo $d(x, y) = \lVert x - y \rVert$ quando $P$, $x$ e $y$ stanno su una retta, e $d(x, y) = \lVert x \rVert + \lVert y \rVert$ altrimenti.

1. Dimostra che $\lVert x - y \rVert \le d(x, y) \le \lVert x \rVert + \lVert y \rVert$ per ogni $x$ e $y$.
2. Dimostra che $d$ è una metrica. Nella disuguaglianza triangolare $d(x, z) \le d(x, y) + d(y, z)$, tratta il caso in cui $P$, $x$ e $z$ stanno su una retta, poi il caso in cui non vi stanno.
3. Sia $x \ne P$. Descrivi la palla $B(x, r)$ per $r \le \lVert x \rVert$ e per $r > \lVert x \rVert$, e descrivi la palla $B(P, r)$.
:::

::: exercise exr:ms-chord-arc {level=2}
Siano $u$ e $w$ punti della sfera unitaria $S^2$, e sia $\theta = d(u, w)$ la loro distanza geodetica.

1. Dimostra che $\lVert u - w \rVert = 2 \sin(\theta / 2)$, dove $\lVert u - w \rVert$ è la lunghezza della corda.
2. Deduci che $\tfrac{2}{\pi}\, \theta \le \lVert u - w \rVert \le \theta$, così che le due metriche su $S^2$ sono confrontabili a meno di fattori come nell'@eq:ms-comparable.
3. Calcola il diametro di $S^2$ in ciascuna delle due metriche.
:::

::: exercise exr:ms-isometry-practice {level=2}
1. Dimostra che ogni biiezione di un insieme in sé è un'isometria rispetto alla metrica discreta.
2. Dimostra che ogni immersione isometrica di uno spazio metrico finito in sé è suriettiva.
3. Dimostra che le applicazioni di $\{0, 1\}^n$ che permutano le posizioni, e le applicazioni che invertono i bit in un insieme fissato di posizioni, sono isometrie rispetto alla distanza di Hamming. Trova le 8 isometrie di $\{0, 1\}^2$ che derivano da queste applicazioni e dalle loro composizioni.
:::

::: exercise exr:ms-edit-compute {level=2 compute=true}
Usa il pacchetto Go `examples/N3/editdist`, o scrivi il tuo programma, per questi esercizi.

1. Calcola $d_E(\mathtt{intention}, \mathtt{execution})$ e $d_E(\mathtt{sunday}, \mathtt{saturday})$.
2. Estendi il programma in modo che restituisca anche un elenco minimo di modifiche. Parti dalla casella $D(m, n)$, torna ogni volta a una casella dalla quale l'@eq:ms-edit-recursion prende il suo minimo, e registra la modifica di ogni passo. Stampa un elenco per le due coppie del punto 1.
3. Modifica il programma in modo che conservi solo due righe della tabella alla volta, e che usi memoria proporzionale a $n$. Perché questa versione non fornisce direttamente l'elenco del punto 2?
:::

::: exercise exr:ms-hamming-lean {level=2 lean=true}
In Mathlib, `hammingDist x y` è la distanza di Hamming di due funzioni `x y : ι → β` su un tipo finito `ι`; una parola di lunghezza $n$ sull'alfabeto $\{0, 1\}$ è una funzione `Fin n → Bool`. Dimostra in Lean la disuguaglianza triangolare e la simmetria della distanza di Hamming per queste parole, e il fatto che $d_H(u, u) = 0$.
:::

::: lean exr:ms-hamming-lean
:::

::: exercise exr:ms-lp-spaces {level=3}
Sia $1 < p < \infty$, e sia $q$ dato da $\tfrac1p + \tfrac1q = 1$. Per una successione reale $x$ poni $\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$, e sia $\ell^p$ l'insieme delle successioni con $\lVert x \rVert_p$ finito.

1. Dimostra la disuguaglianza di Young $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ per $a, b \ge 0$. Un metodo: fissa $b > 0$ e trova il minimo del secondo membro meno quello di sinistra come funzione di $a$.
2. Dimostra la disuguaglianza di Hölder $\sum_k |x_k y_k| \le \lVert x \rVert_p \lVert y \rVert_q$ per $x \in \ell^p$ e $y \in \ell^q$. Riconduciti al caso $\lVert x \rVert_p = \lVert y \rVert_q = 1$ e applica il punto 1 a ogni termine.
3. Dimostra la disuguaglianza di Minkowski $\lVert x + y \rVert_p \le \lVert x \rVert_p + \lVert y \rVert_p$ per $x, y \in \ell^p$. Scrivi $|x_k + y_k|^p \le |x_k|\, |x_k + y_k|^{p-1} + |y_k|\, |x_k + y_k|^{p-1}$, somma su $k \le N$, e applica il punto 2 alle somme finite.
4. Concludi che $d_p(x, y) = \lVert x - y \rVert_p$ è una metrica su $\ell^p$. Insieme a $\ell^1$ e $\ell^\infty$, ciò fornisce uno spazio metrico $\ell^p$ per ogni $1 \le p \le \infty$.
5. Dimostra che $\ell^p \subseteq \ell^r$ e $\lVert x \rVert_r \le \lVert x \rVert_p$ per $1 \le p \le r \le \infty$. Parti dal caso $\lVert x \rVert_p = 1$, dove $|x_k| \le 1$ per ogni $k$.
:::

::: exercise exr:ms-sequence-ultrametric {level=3}
Sia $\Omega$ l'insieme delle successioni $x = (x_1, x_2, \dots)$ con ogni $x_k$ uguale a 0 o 1. Per $x \ne y$ poni $d(x, y) = 2^{-m}$, dove $m$ è il più piccolo $k$ tale che $x_k \ne y_k$, e poni $d(x, x) = 0$.

1. Dimostra che $d$ è un'ultrametrica su $\Omega$, con $d(x, y) \le \tfrac12$.
2. Sia $m \ge 1$. Dimostra che la palla chiusa $\overline{B}(x, 2^{-m})$ è l'insieme delle successioni che coincidono con $x$ nei primi $m - 1$ termini. Dimostra che è l'unione di due palle chiuse disgiunte di raggio $2^{-m-1}$, e disegna le palle come un albero binario, come nella @fig:ms-p-adic-tree.
3. Sia $f(x) = \sum_k 2x_k / 3^k$. Dimostra che $3^{-m} \le |f(x) - f(y)| \le 3^{1-m}$ quando $d(x, y) = 2^{-m}$. Deduci che $f$ è iniettiva.
4. Dimostra che la metrica indotta da $\ell^\infty$ su $\Omega$ è la metrica discreta.
:::

::: exercise exr:ms-indel-distance {level=3}
Per stringhe $s$ e $t$, sia $L(s, t)$ la massima lunghezza di una sottosuccessione comune. Questa è una stringa le cui lettere compaiono in $s$ in ordine, non necessariamente consecutive, e anche in $t$ in ordine. Sia $d_{ID}(s, t)$ il numero minimo di inserimenti e cancellazioni, senza sostituzioni, che trasforma $s$ in $t$.

1. Dimostra che $d_{ID}(s, t) = m + n - 2 L(s, t)$, dove $m$ e $n$ sono le lunghezze di $s$ e $t$.
2. Dimostra che $d_{ID}$ è una metrica su $\Sigma^*$.
3. Dimostra che $d_E \le d_{ID} \le 2\, d_E$, e trova stringhe con $d_{ID} = 2\, d_E \ne 0$.
4. Scrivi la ricorsione per $d_{ID}$ che corrisponde all'@eq:ms-edit-recursion, e calcola $d_{ID}(\mathtt{flaw}, \mathtt{lawn})$.
:::

::: exercise exr:ms-hamming-perfect {level=3}
Per una parola $x = x_1 x_2 \dots x_7$ di $\{0, 1\}^7$, calcola i tre bit
$$ s_1 = x_1 + x_3 + x_5 + x_7 , \quad s_2 = x_2 + x_3 + x_6 + x_7 , \quad s_3 = x_4 + x_5 + x_6 + x_7 , $$
ciascuno preso modulo 2. La posizione $i$ compare in $s_j$ esattamente quando la cifra binaria di $i$ di valore $2^{j-1}$ è 1. Sia $C$ l'insieme delle parole con $s_1 = s_2 = s_3 = 0$.

1. Dimostra che $C$ ha 16 parole: i bit $x_3$, $x_5$, $x_6$ e $x_7$ possono essere scelti liberamente, ed essi determinano gli altri.
2. Con $\oplus$ come nell'@exr:ms-hamming-practice, dimostra che $c \oplus c'$ appartiene a $C$ per $c, c' \in C$. Deduci che la distanza minima di $C$ è il numero minimo di uni in una parola di codice non nulla.
3. Dimostra che nessuna parola con uno o due uni appartiene a $C$, e trova una parola di codice con tre uni. Quindi la distanza minima è 3.
4. Dimostra che $C$ raggiunge il limite di impacchettamento del @thm:ms-packing-bound con $e = 1$, così che ogni parola di $\{0, 1\}^7$ è a distanza 1 al più da esattamente una parola di codice.
5. Dimostra che se si inverte un bit di una parola di codice, nella posizione $i$, allora $s_1 + 2s_2 + 4s_3 = i$ per la parola ricevuta. Correggi la parola ricevuta $\mathtt{1111010}$.
:::

::: exercise exr:ms-kuratowski {level=4 source=kuratowski1935}
Sia $(X, d)$ uno spazio metrico, e fissa un punto $a \in X$. Per ogni $x \in X$ definisci la funzione $f_x \colon X \to \mathbb{R}$ ponendo $f_x(z) = d(z, x) - d(z, a)$.

1. Dimostra che $|f_x(z)| \le d(x, a)$ per ogni $z$, così che $f_x \in B(X)$.
2. Dimostra che $d_\infty(f_x, f_y) = d(x, y)$ per ogni $x, y \in X$. Per la disuguaglianza inferiore, prendi $z = y$.
3. Concludi che $x \mapsto f_x$ è un'immersione isometrica di $X$ in $B(X)$ con la distanza uniforme.
4. Dimostra che quando $X$ è limitato, l'applicazione più semplice $x \mapsto d(\cdot, x)$ è anch'essa un'immersione isometrica di $X$ in $B(X)$.
5. Deduci che ogni spazio metrico con $n$ punti è isometrico a un sottospazio di $\mathbb{R}^n$ con la metrica $d_\infty$.
:::

::: exercise exr:ms-ostrowski {level=4 source=ostrowski1916}
Un valore assoluto su $\mathbb{Q}$ è una funzione $x \mapsto \lVert x \rVert$ da $\mathbb{Q}$ a $[0, \infty)$ con $\lVert x \rVert = 0$ solo per $x = 0$, $\lVert xy \rVert = \lVert x \rVert \lVert y \rVert$, e $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$. Il valore assoluto banale è 1 per ogni $x \ne 0$. Dimostra che ogni altro valore assoluto è $|x|^\alpha$ con $0 < \alpha \le 1$, oppure $|x|_p^\alpha$ per un primo $p$ e un opportuno $\alpha > 0$.

1. Dimostra che $\lVert 1 \rVert = \lVert -1 \rVert = 1$ e $\lVert n \rVert \le n$ per ogni intero $n \ge 1$. Deduci che il valore assoluto è determinato dai suoi valori sugli interi $n \ge 2$.
2. Siano $m, n \ge 2$ interi. Scrivi $m^k$ in base $n$ e dimostra che $\lVert m \rVert^k \le (1 + k \log m / \log n)\, n \max(1, \lVert n \rVert)^{k \log m / \log n}$. Prendi la radice $k$-esima e fai tendere $k$ a $\infty$ per ottenere $\lVert m \rVert \le \max(1, \lVert n \rVert)^{\log m / \log n}$.
3. Supponi $\lVert n_0 \rVert > 1$ per un intero $n_0$. Dimostra che $\lVert n \rVert > 1$ per ogni $n \ge 2$, e poi che $\lVert n \rVert^{1/\log n}$ non dipende da $n$. Concludi che $\lVert x \rVert = |x|^\alpha$, e dimostra che $\alpha \le 1$ da $\lVert 2 \rVert \le 2$.
4. Supponi $\lVert n \rVert \le 1$ per ogni intero $n$. Espandi $(x + y)^k$ mediante il teorema binomiale per dimostrare che $\lVert x + y \rVert \le \max(\lVert x \rVert, \lVert y \rVert)$. Dimostra che gli interi $n$ con $\lVert n \rVert < 1$ sono i multipli di un primo $p$, e concludi che $\lVert x \rVert = |x|_p^\alpha$ con $\lVert p \rVert = p^{-\alpha}$.
:::
