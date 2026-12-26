---
title: Soluzioni
source: content/N3-real-analysis/01-metric-spaces/solutions.md
source_hash: "3ee14c75"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ms-distances
1. La differenza è $(3, -4)$, quindi $d_1 = 7$, $d_2 = 5$ e $d_\infty = 4$.
2. L'equazione $|x_1| + |x_2| = \max(|x_1|, |x_2|)$ vale esattamente quando il minore tra $|x_1|$ e $|x_2|$ è 0. Quindi i punti sono quelli dei due assi.
3. Per $(0, 0)$ e $(1, 1)$: $d_\infty = 1$, $d_2 = \sqrt 2$, $d_1 = 2$ e $2 d_\infty = 2$, e $1 \le \sqrt 2 \le 2 \le 2$. In generale $d_1 = 2 d_\infty$ esattamente quando $|x_1 - y_1| = |x_2 - y_2|$, cioè quando il segmento da $x$ a $y$ è parallelo a una diagonale.
:::

::: answer chk:ms-metric-spaces
1. Non è una metrica: $d(0, 2) = 4$, mentre $d(0, 1) + d(1, 2) = 2$.
2. Il prodotto scalare dei due punti è 0, quindi la distanza geodetica è $\arccos 0 = \pi/2$. La corda ha lunghezza $\sqrt{1 + 1} = \sqrt 2 \approx 1.414$, minore di $\pi/2 \approx 1.571$.
3. La metrica del sottospazio è la metrica discreta su $Y$: due punti distinti di $Y$ sono a distanza 1.
:::

::: answer chk:ms-function-spaces
1. $x_k - y_k = \tfrac1k - \tfrac{1}{k+1} = \tfrac{1}{k(k+1)}$, che è massimo per $k = 1$, quindi $d_\infty(x, y) = \tfrac12$. Le somme parziali sono telescopiche e valgono $1 - \tfrac{1}{N+1}$, quindi la somma è 1. Non è una distanza di $\ell^1$ perché $x$ e $y$ non appartengono a $\ell^1$: la serie armonica diverge.
2. $f - g = x - x^2 \ge 0$ su $[0, 1]$, con massimo $\tfrac14$ in $x = \tfrac12$. Quindi $d_\infty(f, g) = \tfrac14$ e $d_1(f, g) = \int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$.
3. $\sum_k (1/\sqrt k)^2 = \sum_k 1/k$ diverge, quindi la successione non appartiene a $\ell^2$. È limitata da 1, quindi appartiene a $\ell^\infty$.
:::

::: answer chk:ms-hamming
1. Le parole differiscono nelle posizioni 1, 2 e 4, quindi $d_H = 3$. La distanza di modifica è 2: cancella la prima lettera per ottenere $\mathtt{0110}$, poi aggiungi $\mathtt{0}$ alla fine. Una modifica non basta: un'inserzione o una cancellazione cambia la lunghezza, e una sostituzione cambia una sola posizione.
2. La tabella, con una riga per ogni prefisso di $\mathtt{abc}$ e una colonna per ogni prefisso di $\mathtt{ca}$:

| | $\varnothing$ | c | a |
| --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 |
| a | 1 | 1 | 1 |
| b | 2 | 2 | 2 |
| c | 3 | 2 | 3 |

Quindi $d_E(\mathtt{abc}, \mathtt{ca}) = 3$.

3. Con $n = 5$ e $e = 1$ il limite dà $6|C| \le 32$, quindi $|C| \le 5$. Il codice $\{\mathtt{00000}, \mathtt{11111}\}$ ha distanza minima $5 \ge 3$, quindi corregge un errore.
:::

::: answer chk:ms-p-adic
1. $360 = 2^3 \cdot 3^2 \cdot 5$, quindi $|360|_2 = \tfrac18$, $|360|_3 = \tfrac19$, $|360|_5 = \tfrac15$ e $|360|_7 = 1$.
2. $\tfrac12 - 5 = -\tfrac92$ e $\tfrac12 - \tfrac1{11} = \tfrac{9}{22}$, quindi entrambe le distanze $3$-adiche sono $\tfrac19$.
3. La palla è l'insieme degli interi $x$ tali che $9$ divide $x - 4$. Tra $-10$ e $10$ questi sono $-5$ e $4$.
:::

::: answer chk:ms-balls
1. La palla è l'insieme degli $x$ con $|\arctan x| < 1$, cioè l'intervallo aperto $(-\tan 1, \tan 1) \approx (-1.557, 1.557)$.
2. Le tre distanze tra i punti sono $3$, $4$ e la distanza tra $(3, 0)$ e $(0, 4)$, che è 7 per $d_1$, 5 per $d_2$ e 4 per $d_\infty$. Quindi i diametri sono 7, 5 e 4.
3. Ogni punto $a$ con $\lVert a \rVert \le 1$ ha $\lVert (3, 4) - a \rVert \ge 5 - \lVert a \rVert \ge 4$ per la @prop:ms-reverse-triangle, con uguaglianza in $a = (\tfrac35, \tfrac45)$. Questo punto appartiene alla circonferenza e al disco, quindi entrambe le distanze sono 4.
:::

::: answer chk:ms-isometries
1. No: $|2x - 2y| = 2|x - y|$. La seconda applicazione non è un'immersione isometrica neppure lei, poiché non è iniettiva: $0$ e $2\pi$ hanno la stessa immagine.
2. Le distanze nei fattori sono $a = 3$ e $b = d_H(\mathtt{000}, \mathtt{110}) = 2$. Quindi $d_1 = 5$, $d_2 = \sqrt{13}$ e $d_\infty = 3$.
3. $d_2 \le d_1$ per l'@eq:ms-plane-comparison, quindi $c = 1$ funziona. Per il @lem:ms-cauchy-schwarz-sums, $|s| + |t| \le \sqrt 2 \sqrt{s^2 + t^2}$, quindi $C = \sqrt 2$ funziona. Per i punti $(0, 0)$ e $(1, 1)$, $d_1 = 2 = \sqrt 2 \, d_2$, quindi nessun $C$ più piccolo funziona.
:::

## Esercizi

::: solution exr:ms-axioms-practice
1. Una metrica, per l'@ex:ms-metric-from-injection, poiché $x \mapsto x^3$ è iniettiva.
2. Non è una metrica: $d(1, \tfrac12) = 0$ benché $1 \ne \tfrac12$. Anche la simmetria non vale: $d(1, 0) = 1$ e $d(0, 1) = 2$.
3. Una metrica. Positività e simmetria sono immediate. Per la disuguaglianza triangolare, $\sqrt{a + b} \le \sqrt a + \sqrt b$ per $a, b \ge 0$, poiché il quadrato del secondo membro è $a + b + 2\sqrt{ab}$. Quindi $\sqrt{|x - z|} \le \sqrt{|x - y| + |y - z|} \le \sqrt{|x - y|} + \sqrt{|y - z|}$.
4. Non è una metrica: $d((0, 0), (0, 1)) = 0$ per due punti distinti.
5. Una metrica, per l'@ex:ms-metric-from-injection, poiché $|\log(x/y)| = |\log x - \log y|$ e $\log$ è iniettiva.
:::

::: solution exr:ms-sequence-distances
1. $d_1(x, 0) = \sum_{k \ge 1} 2^{1-k} = 2$, $d_2(x, 0) = (\sum_k 4^{1-k})^{1/2} = (4/3)^{1/2} = 2/\sqrt 3$, e $d_\infty(x, 0) = 1$.
2. $x_k - z_k$ è 0 per $k$ dispari e $2^{2-k}$ per $k$ pari, quindi le differenze sono $1, \tfrac14, \tfrac1{16}, \dots$ nelle posizioni $2, 4, 6, \dots$. Così $d_1(x, z) = \tfrac43$, $d_2(x, z) = (\tfrac{16}{15})^{1/2} = 4/\sqrt{15}$ e $d_\infty(x, z) = 1$.
3. $1/k$ appartiene a $\ell^2$ e $\ell^\infty$ ma non a $\ell^1$. $(-1)^k$ appartiene solo a $\ell^\infty$. $1/k^2$ appartiene a tutti e tre.
:::

::: solution exr:ms-hamming-practice
1. Le prime due parole differiscono nelle posizioni 2, 3, 6 e 7, quindi la distanza è 4. $\mathtt{GATTACA}$ e $\mathtt{GACTATA}$ differiscono nelle posizioni 3 e 6, quindi la distanza è 2.
2. Cambia due delle tre posizioni: $\mathtt{011}$, $\mathtt{110}$ e $\mathtt{000}$.
3. $\binom40 + \binom41 + \binom42 = 1 + 4 + 6 = 11$.
4. La posizione $i$ di $u \oplus v$ è 1 esattamente quando $u_i \ne v_i$, quindi gli uni di $u \oplus v$ contrassegnano le posizioni che $d_H$ conta.
:::

::: solution exr:ms-p-adic-practice
1. $\tfrac{3}{40} = \tfrac{3}{2^3 \cdot 5}$, quindi i valori sono $8$, $\tfrac13$, $5$ e $1$. Il prodotto con $\tfrac{3}{40}$ è $8 \cdot \tfrac13 \cdot 5 \cdot \tfrac{3}{40} = 1$.
2. $2^{10} - 1 = 1023 = 3 \cdot 11 \cdot 31$. Quindi $|1023|_2 = 1$, $|1023|_3 = \tfrac13$ e $|1023|_{11} = \tfrac1{11}$.
3. La condizione dice che $25$ divide $x - 1$: gli interi sono $1$, $26$, $51$ e $76$.
4. Per $n \ne 0$, $v_p(n) \ge 0$ è l'esponente di $p$ in $n$, quindi $|n|_p = p^{-v_p(n)} \le 1$; e $|0|_p = 0$.
:::

::: solution exr:ms-truncated-metric
1. Se $d(x, y) \ge 1$ oppure $d(y, z) \ge 1$, il secondo membro della disuguaglianza triangolare è almeno $1 \ge d'(x, z)$. Altrimenti è $d(x, y) + d(y, z) \ge d(x, z) \ge d'(x, z)$.
2. $\varphi(t) = t/(1 + t) = 1 - 1/(1 + t)$ è crescente, quindi $\varphi(d(x, z)) \le \varphi(d(x, y) + d(y, z))$, e
$$ \frac{a + b}{1 + a + b} = \frac{a}{1 + a + b} + \frac{b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b} . $$
3. Entrambe le metriche sono al più 1. Per $r \le 1$, $\min(d, 1) < r$ esattamente quando $d < r$. Per $r < 1$, $d/(1 + d) < r$ esattamente quando $d < r/(1 - r)$.
4. $|x - y| \le C \min(|x - y|, 1)$ non vale per $|x - y| > C$.
:::

::: solution exr:ms-quadrilateral
1. Per la disuguaglianza triangolare, $d(x, y) \le d(x, x') + d(x', y') + d(y', y)$, quindi $d(x, y) - d(x', y') \le d(x, x') + d(y, y')$. Scambiando i ruoli di $(x, y)$ e $(x', y')$ si ottiene il limite per $d(x', y') - d(x, y)$.
2. Per $n = 1$ non c'è nulla da dimostrare. Se la disuguaglianza vale per $n$ punti dopo $x_0$, allora $d(x_0, x_{n+1}) \le d(x_0, x_n) + d(x_n, x_{n+1})$ per la disuguaglianza triangolare, e l'ipotesi induttiva limita $d(x_0, x_n)$.
3. Poni $x' = x$ e $y' = z$ nel punto 1, e rinomina: $|d(x, y) - d(x, z)| \le d(y, z)$.
:::

::: solution exr:ms-ball-diameters
1. Scriviamo $D$, $E$ e $S$ per le palle unitarie chiuse di $d_1$, $d_2$ e $d_\infty$.

| Palla | $d_1$ | $d_2$ | $d_\infty$ |
| --- | --- | --- | --- |
| $D$ | 2 | 2 | 2 |
| $E$ | $2\sqrt2$ | 2 | 2 |
| $S$ | 4 | $2\sqrt2$ | 2 |

I valori sono raggiunti da $(\pm 1, 0)$ per $D$, da $\pm(1/\sqrt2, 1/\sqrt2)$ e $(\pm 1, 0)$ per $E$, e da $\pm(1, 1)$ per $S$; l'@eq:ms-plane-comparison dà i limiti superiori.

2. $d(y, z) \le d(y, x) + d(x, z) \le 2r$.
3. Le successioni $\pm(r, 0, 0, \dots)$ sono a distanza $2r$. Nel sottospazio $\{0, 5\}$ di $\mathbb{R}$, $\overline{B}(0, 1) = \{0\}$.
:::

::: solution exr:ms-railway
1. Su una retta per $P$, $d(x, y) = \lVert x - y \rVert \le \lVert x \rVert + \lVert y \rVert$. Altrimenti $d(x, y) = \lVert x \rVert + \lVert y \rVert \ge \lVert x - y \rVert$.
2. Il punto 1 dà la positività, e la simmetria è chiara. Se $P$, $x$ e $z$ stanno su una retta, $d(x, z) = \lVert x - z \rVert \le \lVert x - y \rVert + \lVert y - z \rVert \le d(x, y) + d(y, z)$. Altrimenti, $d(x, z) = \lVert x \rVert + \lVert z \rVert$. Per $y = P$ il secondo membro è lo stesso. Per $y \ne P$, $y$ non sta su una delle due rette, diciamo quella per $x$. Allora $d(x, y) = \lVert x \rVert + \lVert y \rVert$ e $d(y, z) \ge \lVert z \rVert - \lVert y \rVert$.
3. Un punto $y$ fuori dalla retta per $P$ e $x$ appartiene a $B(x, r)$ esattamente quando $\lVert y \rVert < r - \lVert x \rVert$. Per $r \le \lVert x \rVert$ la palla è il segmento aperto della retta con centro $x$ e lunghezza $2r$; per $r > \lVert x \rVert$ è questo segmento e il disco aperto di raggio $r - \lVert x \rVert$ con centro in $P$. La palla $B(P, r)$ è il disco euclideo.
:::

::: solution exr:ms-chord-arc
1. $\lVert u - w \rVert^2 = \lVert u \rVert^2 - 2 u \cdot w + \lVert w \rVert^2 = 2 - 2\cos\theta = 4 \sin^2(\theta/2)$, e $\sin(\theta/2) \ge 0$ per $\theta \in [0, \pi]$.
2. Per $0 \le t \le \pi/2$, $\tfrac{2}{\pi} t \le \sin t \le t$: lì il seno è concavo, quindi il suo grafico sta sopra la corda da $(0, 0)$ a $(\pi/2, 1)$ e sotto la tangente in 0. Poni $t = \theta/2$ e moltiplica per 2.
3. I punti antipodi $u$ e $-u$ danno i valori massimi: il diametro è $\pi$ per la distanza geodetica e 2 per la corda.
:::

::: solution exr:ms-isometry-practice
1. Una biiezione $f$ soddisfa $f(x) = f(y)$ esattamente quando $x = y$, quindi $d(f(x), f(y)) = d(x, y)$ per la metrica discreta, e $f$ è suriettiva.
2. Un'immersione isometrica è iniettiva, e un'applicazione iniettiva di un insieme finito in se stesso è suriettiva.
3. Una permutazione delle posizioni trasforma le posizioni in cui $u$ e $v$ differiscono nelle posizioni in cui le immagini differiscono, quindi ne conserva il numero. Invertire i bit in un insieme fissato di posizioni modifica entrambe le parole nelle stesse posizioni, quindi mantiene le posizioni in cui coincidono. Per $n = 2$ ci sono 2 permutazioni e 4 insiemi di posizioni, e le 8 composizioni sono applicazioni diverse. Sono le 8 simmetrie del quadrato con vertici $\mathtt{00}$, $\mathtt{10}$, $\mathtt{11}$ e $\mathtt{01}$.
:::

::: solution exr:ms-edit-compute
1. Il programma stampa $d_E(\mathtt{intention}, \mathtt{execution}) = 5$ e $d_E(\mathtt{sunday}, \mathtt{saturday}) = 3$.
2. Alla casella $(i, j)$, passa a $(i - 1, j - 1)$ se il primo termine dell'@eq:ms-edit-recursion dà il minimo, e registra una sostituzione se $a_i \ne b_j$. Altrimenti passa a $(i - 1, j)$ con una cancellazione, oppure a $(i, j - 1)$ con un'inserzione. Inverti l'elenco alla fine. Con questo ordine di test il programma trova cinque sostituzioni per la prima coppia, $\mathtt{inten} \to \mathtt{execu}$, e per la seconda coppia le inserzioni di $\mathtt{a}$ e $\mathtt{t}$ dopo la $\mathtt{s}$ e la sostituzione $\mathtt{n} \to \mathtt{r}$.
3. La riga $i$ richiede solo la riga $i - 1$, quindi bastano due vettori di lunghezza $n + 1$. I passi a ritroso del punto 2 richiedono l'intera tabella.
:::

::: solution exr:ms-hamming-lean
Mathlib dimostra i tre fatti per ogni famiglia di tipi, quindi valgono per le parole `Fin n → Bool`:

```lean
example (n : ℕ) (x y z : Fin n → Bool) :
    hammingDist x z ≤ hammingDist x y + hammingDist y z :=
  hammingDist_triangle x y z

example (n : ℕ) (x y : Fin n → Bool) :
    hammingDist x y = hammingDist y x :=
  hammingDist_comm x y

example (n : ℕ) (x : Fin n → Bool) : hammingDist x x = 0 :=
  hammingDist_self x
```
:::

::: hint exr:ms-lp-spaces
1. Per $b > 0$, la funzione $g(a) = a^p/p + b^q/q - ab$ ha $g'(a) = a^{p-1} - b$, quindi il suo minimo è in $a_0 = b^{1/(p-1)}$. Lì $a_0^p = a_0 b = b^q$, quindi $g(a_0) = b^q(\tfrac1p + \tfrac1q - 1) = 0$.
2. Entrambi i membri vengono moltiplicati per lo stesso fattore quando si riscala, quindi puoi supporre $\lVert x \rVert_p = \lVert y \rVert_q = 1$. Il punto 1 dà $\sum_k |x_k y_k| \le \tfrac1p + \tfrac1q = 1$.
3. Con $S_N = \sum_{k \le N} |x_k + y_k|^p$ e $(p - 1)q = p$, il punto 2 dà $S_N \le (\lVert x \rVert_p + \lVert y \rVert_p) S_N^{1/q}$. Dividi per $S_N^{1/q}$ e fai tendere $N$ a $\infty$.
4. Applica il punto 3 a $x - y$ e $y - z$.
5. Per $\lVert x \rVert_p = 1$, ogni $|x_k| \le 1$, quindi $|x_k|^r \le |x_k|^p$ e $\sum_k |x_k|^r \le 1$.
:::

::: hint exr:ms-sequence-ultrametric
1. Siano $m$ e $m'$ le prime posizioni in cui $x, y$ e $y, z$ differiscono rispettivamente. Prima della posizione $\min(m, m')$ tutte e tre le successioni coincidono, quindi $d(x, z) \le 2^{-\min(m, m')} = \max(d(x, y), d(y, z))$.
2. $d(x, y) \le 2^{-m}$ significa che $x$ e $y$ non differiscono prima della posizione $m$, quindi i primi $m - 1$ termini coincidono. Il termine $m$ divide la palla in due palle di raggio $2^{-m-1}$.
3. Se $m$ è la prima posizione di differenza, $f(x) - f(y) = \pm 2 \cdot 3^{-m} + \sum_{k > m} 2(x_k - y_k) 3^{-k}$, e la somma ha valore assoluto al più $3^{-m}$.
4. Due successioni 0-1 distinte differiscono di 1 in qualche posizione e di al più 1 in ogni posizione.
:::

::: hint exr:ms-indel-distance
1. In un elenco minimo nessuna lettera inserita viene poi cancellata. Le lettere di $s$ che non vengono mai cancellate formano una sottosuccessione comune di lunghezza $\ell \le L$, e l'elenco ha $(m - \ell) + (n - \ell)$ modifiche. Viceversa, conserva una sottosuccessione comune di lunghezza massima, e cancella e inserisci il resto.
2. Segui la dimostrazione del @thm:ms-edit-distance.
3. Una sostituzione è una cancellazione e un'inserzione. Per $\mathtt{a}$ e $\mathtt{b}$, $d_E = 1$ e $d_{ID} = 2$.
4. $D(i, j) = D(i - 1, j - 1)$ quando $a_i = b_j$, e $\min(D(i - 1, j), D(i, j - 1)) + 1$ altrimenti. Per $\mathtt{flaw}$ e $\mathtt{lawn}$, $L = 3$ e $d_{ID} = 2$.
:::

::: solution exr:ms-hamming-perfect
1. $x_1$ compare solo in $s_1$, $x_2$ solo in $s_2$ e $x_4$ solo in $s_3$, quindi le equazioni li determinano a partire da $x_3$, $x_5$, $x_6$ e $x_7$.
2. Ciascun $s_j$ di $c \oplus c'$ è la somma modulo 2 di quelli di $c$ e $c'$. Per l'@exr:ms-hamming-practice, $d_H(c, c')$ è il numero di uni di $c \oplus c'$, e $d_H(c, \mathtt{0000000})$ è il numero di uni di $c$.
3. Un singolo uno nella posizione $i$ dà $s_1 + 2s_2 + 4s_3 = i \ne 0$. Gli uni nelle posizioni $i \ne j$ danno le cifre binarie di $i$ e $j$ sommate modulo 2, che non è zero. La parola $\mathtt{1110000}$ appartiene a $C$.
4. $16 \cdot (1 + 7) = 2^7$, e i 16 insiemi disgiunti $S_c$ contengono in totale 128 parole.
5. Invertire il bit $i$ aggiunge le cifre binarie di $i$ a $(s_1, s_2, s_3)$. Per $\mathtt{1111010}$, $(s_1, s_2, s_3) = (0, 1, 0)$, quindi $i = 2$ e la parola di codice è $\mathtt{1011010}$.
:::

::: hint exr:ms-kuratowski
1. Per la @prop:ms-reverse-triangle, $|d(z, x) - d(z, a)| \le d(x, a)$.
2. $|f_x(z) - f_y(z)| = |d(z, x) - d(z, y)| \le d(x, y)$, con uguaglianza in $z = y$.
3. Punti 1 e 2.
4. Lo stesso ragionamento senza $a$.
5. Per $X = \{x_1, \dots, x_n\}$, $B(X)$ è $\mathbb{R}^n$ con $d_\infty$, e il punto 4 manda $x$ in $(d(x_1, x), \dots, d(x_n, x))$.
:::

::: hint exr:ms-ostrowski
1. $\lVert 1 \rVert^2 = \lVert 1 \rVert \ne 0$ dà $\lVert 1 \rVert = 1$, e $\lVert -1 \rVert^2 = \lVert 1 \rVert$. Poi $\lVert n \rVert \le n \lVert 1 \rVert$ per la disuguaglianza triangolare, e $\lVert a/b \rVert = \lVert a \rVert / \lVert b \rVert$.
2. Scrivi $m^k = \sum_{i=0}^{L} a_i n^i$ con cifre $0 \le a_i < n$ e $n^L \le m^k$, quindi $L \le k \log m / \log n$. Allora $\lVert m \rVert^k \le \sum_i \lVert a_i \rVert \lVert n \rVert^i \le (L + 1)\, n \max(1, \lVert n \rVert)^L$. La radice $k$-esima di $(1 + k \log m / \log n)\, n$ tende a 1.
3. Il punto 2 con $m = n_0$ dà $1 < \lVert n_0 \rVert \le \max(1, \lVert n \rVert)^{\log n_0 / \log n}$, quindi $\lVert n \rVert > 1$. Poi il punto 2 dà $\lVert m \rVert^{1/\log m} \le \lVert n \rVert^{1/\log n}$, e scambiando $m$ e $n$ si ottiene l'uguaglianza. Chiama questo valore comune $e^\alpha$ con $\alpha > 0$, quindi $\lVert n \rVert = n^\alpha$. Allora $2^\alpha = \lVert 1 + 1 \rVert \le 2$.
4. $\lVert x + y \rVert^k \le \sum_{i=0}^{k} \lVert \tbinom{k}{i} \rVert \lVert x \rVert^i \lVert y \rVert^{k-i} \le (k + 1) \max(\lVert x \rVert, \lVert y \rVert)^k$; prendi le radici $k$-esime e fai tendere $k$ a $\infty$. Gli interi con $\lVert n \rVert < 1$ sono chiusi per somma e per prodotto per interi, e contengono un intero non nullo, altrimenti il valore assoluto sarebbe banale. Quindi sono i multipli del loro minore elemento positivo $p$. Se $p = ab$ con $1 < a, b < p$, allora $\lVert a \rVert = \lVert b \rVert = 1$ e $\lVert p \rVert = 1$, il che è falso; quindi $p$ è primo. Scrivi $n = p^k m$ con $p \nmid m$: allora $\lVert m \rVert = 1$ e $\lVert n \rVert = \lVert p \rVert^k = |n|_p^\alpha$.
:::
