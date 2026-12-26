---
title: Soluzioni
source: content/A7-commutative-algebra/08-completion-artin-rees/solutions.md
source_hash: "39e95e4f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:acmp-opening
1. Per l'@eq:acmp-four-squares, $182^2 + 1 = 53 \cdot 625$. Quindi $(182 + 625s)^2 + 1 \equiv 625(53 + 364s) \pmod{5^5}$. Serve $53 + 364s \equiv 3 + 4s \equiv 0 \pmod 5$, quindi $s = 3$ e la radice è $182 + 1875 = 2057$.
2. I quadrati modulo $4$ sono $0$ e $1$, e $-1 \equiv 3$. Per $p = 2$ si parte da $1^2 + 1 = 2$. Il coefficiente $2x$ di $s$ è $0$ modulo $2$, quindi l'equazione per $s$ è $1 + 0 \cdot s \equiv 0 \pmod 2$, che non ha soluzioni.
3. No. Se $x^2 = 5$, allora $x \equiv 0 \pmod 5$, quindi $x^2 \equiv 0 \pmod{25}$, ma $5 \not\equiv 0 \pmod{25}$.
:::

::: answer chk:acmp-topology
1. Le differenze sono $28$, $31$ e $81 = 3^4$. Le prime due non sono divisibili per $3$, quindi $80$ è il più vicino.
2. $2 \cdot M_0 = (2)$ non è contenuto in $M_1 = (4)$.
3. Poiché $x + I^2 = \{x\}$, ogni sottoinsieme è aperto. La topologia è discreta.
:::

::: answer chk:acmp-completion
1. Le cifre sono $2, 3, 1$, quindi gli elementi sono $2$, $2 + 3 \cdot 5 = 17$ e $17 + 25 = 42$. Verifica: $3 \cdot 2 = 6 \equiv 1 \pmod 5$, $3 \cdot 17 = 51 \equiv 1 \pmod{25}$ e $3 \cdot 42 = 126 \equiv 1 \pmod{125}$.
2. $1 + x + 2x^3$. Infatti $(1 + 2x + x^2)(1 + x + 2x^3) \equiv 1 + 3x + 3x^2 + 3x^3 \equiv 1 \pmod{x^4}$ su $\mathbb{F}_3$.
3. Rispetto a $(x^2)$ è $k[[x]]$. I quozienti $k[x]/(x^{2n})$ sono un piano sì e uno no della torre di $(x)$, e una successione compatibile è determinata quando si conosce un elemento sì e uno no. Rispetto a $(1)$ è $0$.
:::

::: answer chk:acmp-artin-rees
1. $40 = 2^3 \cdot 5$, quindi $c = 3$ per $I = (2)$ e $c = 1$ per $I = (5)$.
2. I termini di grado più basso $y^2$ hanno grado $2$, quindi $N \cap I^5 = I^3N$ per l'@ex:acmp-artin-rees.
3. I polinomi $\sum_n a_n t^n$ con $x^n \mid a_n$. Con $z = xt$ si ottiene $k[x][z] = k[x, z]$, un anello di polinomi in due variabili, poiché $x$ e $xt$ sono algebricamente indipendenti.
:::

::: answer chk:acmp-exact
1. $2^n(\mathbb{Z}/12) = 4\mathbb{Z}/12$ per $n \ge 2$, quindi il completamento è $\mathbb{Z}/4$. Inoltre $\mathbb{Z}_2 \otimes \mathbb{Z}/12 \cong \mathbb{Z}_2/12\mathbb{Z}_2 = \mathbb{Z}_2/4\mathbb{Z}_2 \cong \mathbb{Z}/4$, poiché $3$ è un elemento invertibile di $\mathbb{Z}_2$.
2. Rispetto a $(5)$: $0 \to \mathbb{Z}_5 \xrightarrow{5} \mathbb{Z}_5 \to \mathbb{Z}/5 \to 0$. Rispetto a $(3)$: $0 \to \mathbb{Z}_3 \xrightarrow{5} \mathbb{Z}_3 \to 0 \to 0$, poiché $3^n(\mathbb{Z}/5) = \mathbb{Z}/5$. Qui $5$ è un elemento invertibile di $\mathbb{Z}_3$.
3. Nel lemma di Artin-Rees, da cui segue che la filtrazione $(N \cap I^nM)$ è stabile.
:::

::: answer chk:acmp-noetherian
1. $50 = 2 \cdot 5^2$, quindi $\operatorname{in}(50)$ è la classe di $50$ in $(25)/(125)$, che è $2x^2$ in $\mathbb{F}_5[x]$. Per $f = y^2 - x^2 - x^3$ è $y^2 - x^2$.
2. Per $\mathfrak{a} = (x)$, $\operatorname{in}(x) = x$ in grado $1$, e $x \cdot x = 0$. Quindi $\operatorname{in}(x)^2 = 0$.
3. È $k[[x, y]]/(xy)$ per l'@ex:acmp-quotient. È noetheriano per il @thm:acmp-noetherian. Non è un dominio d'integrità, poiché $xy = 0$ con $x, y \neq 0$.
:::

::: answer chk:acmp-krull-intersection
1. $I^n = (4)$ per $n \ge 2$, quindi l'intersezione è $(4) = \{0, 4, 8\}$. Serve $r \in (2)$ con $4(1 - r) \equiv 0 \pmod{12}$, per esempio $r = 4$.
2. $M \cong k[x]/(x^3) \times k[x]/(x - 1)$. Sul primo fattore $x$ è nilpotente, e sul secondo $x$ agisce come $1$. Quindi l'intersezione è il secondo fattore, il sottomodulo generato da $x^3$.
3. Per il punto 3 del @cor:acmp-embeds, $J_1 = J_1\hat{A} \cap A = J_2\hat{A} \cap A = J_2$.
:::

::: answer chk:acmp-hensel
1. $6$ e $11$. Entrambi sono $1$ modulo $5$, e $x^2 - 6$ e $x^2 - 11$ hanno la radice semplice $1$. I quadrati modulo $5$ sono $0, 1, 4$, quindi $2$ non è un quadrato.
2. $f(1) = -5$ e $f'(1) = 3$, con $3 \cdot 17 = 51 \equiv 1 \pmod{25}$. Quindi la radice è $1 + 5 \cdot 17 = 86 \equiv 11 \pmod{25}$. Verifica: $11^3 = 1331 = 53 \cdot 25 + 6$.
3. Quattro. Modulo $5$ tutti i numeri $1, 2, 3, 4$ sono radici, e lì $4x^3 \not\equiv 0$, quindi ciascuna si solleva a una radice. Ogni radice si riduce a una di queste, quindi non ce ne sono altre. Sono $1$, $i$, $-i$ e $-1$ per la radice $i \equiv 2$ di $x^2 + 1$.
:::

## Esercizi

::: solution exr:acmp-roots
Modulo $5$ le soluzioni sono $2$ e $3$, modulo $25$ sono $7$ e $18$, e modulo $125$ sono $57$ e $68$. Una soluzione modulo $5^{n+1}$ si riduce a una soluzione modulo $5^n$. Viceversa, supponiamo che $x^2 + 1 = 5^nc$ con $n \ge 1$. Allora $(x + 5^ns)^2 + 1 \equiv 5^n(c + 2xs) \pmod{5^{n+1}}$, e $2x$ è primo con $5$. Dunque esattamente un valore di $s$ modulo $5$ funziona, e ogni soluzione ha un solo prolungamento. L'albero ha due cammini, $2, 7, 57$ e $3, 18, 68$.
:::

::: solution exr:acmp-geometric
In $(1 - x)(1 + x + x^2 + \cdots)$ il termine noto è $1$, e per $n \ge 1$ il coefficiente di $x^n$ è $1 - 1 = 0$. Quindi l'inversa è $\sum x^n$. Allo stesso modo $(1 - 2x)\sum 2^nx^n = 1$, poiché il coefficiente di $x^n$ è $2^n - 2 \cdot 2^{n-1} = 0$.
:::

::: solution exr:acmp-six
Ogni elemento non nullo di $(6^n)$ ha valore assoluto almeno $6^n$. Un elemento non nullo $a$ con $|a| < 6^n$ non appartiene quindi a $(6^n)$, e l'intersezione è $0$. Per il teorema: $\mathbb{Z}$ è un dominio noetheriano e $(6) \neq \mathbb{Z}$, quindi si applica il punto 3.
:::

::: solution exr:acmp-kx
Mandiamo $f = \sum a_nx^n$ nella successione dei troncamenti $f_m = \sum_{n < m} a_nx^n$ in $k[x]/(x^m)$. Questa successione è compatibile. I coefficienti di grado inferiore a $m$ di $f + g$ e $fg$ sono quelli di $f_m + g_m$ e $f_mg_m$, quindi si tratta di un omomorfismo di anelli. È iniettivo, poiché $f_{n+1}$ determina $a_n$. È suriettivo: in una successione compatibile, il rappresentante di grado inferiore a $m + 1$ estende quello di grado inferiore a $m$ di un termine $a_mx^m$, e $\sum a_mx^m$ va nella successione data.

Sia $f$ esterno a $(x)$, quindi $a_0 \neq 0$. L'equazione $fg = 1$ dà $b_0 = a_0^{-1}$ e $a_0b_n = -\sum_{i=1}^{n} a_ib_{n-i}$ per i coefficienti $b_n$ di $g$, e questo li determina. Dunque $f$ è invertibile. Ogni $f$ non nullo è della forma $x^nv$ con $n$ il più piccolo indice tale che $a_n \neq 0$ e $v$ invertibile. Se $J \neq 0$ è un ideale e $n$ è il più piccolo esponente che compare in $J$, allora $x^n \in J$, e tutti gli elementi di $J$ sono multipli di $x^n$. Quindi $J = (x^n)$.
:::

::: solution exr:acmp-rees-noetherian
1. Poiché $A$ è noetheriano, $I = (a_1, \dots, a_s)$. Ogni elemento di $I^nt^n$ è una somma di prodotti di $n$ elementi $a_it$, con coefficienti in $A$. Quindi l'applicazione $x_i \mapsto a_it$ è suriettiva da $A[x_1, \dots, x_s]$ ad $A[It]$. L'anello dei polinomi è noetheriano per il teorema della base di Hilbert, e lo sono anche i suoi quozienti.
2. L'applicazione $\varphi : k[x, y, u, v] \to A[It]$ con $u \mapsto xt$ e $v \mapsto yt$ è suriettiva, poiché $I = (x, y)$. Manda $xv - yu$ in $xyt - yxt = 0$. Modulo $xv - yu$ possiamo sostituire ogni prodotto $xv$ con $yu$, e questo processo termina, dato che l'esponente di $x$ diminuisce. Quindi ogni classe è una combinazione di monomi $x^ay^bu^c$ e di monomi $y^bu^cv^d$ con $d \ge 1$. Le loro immagini sono
$$ x^{a+c}y^bt^c \qquad \text{e} \qquad x^cy^{b+d}t^{c+d} . $$
Nel primo tipo l'esponente di $x$ è almeno uguale all'esponente di $t$, nel secondo tipo è minore. In ciascun tipo gli esponenti $a, b, c$ oppure $b, c, d$ si possono leggere direttamente. Quindi queste immagini sono monomi distinti e risultano linearmente indipendenti. Una combinazione che va in $0$ è dunque $0$, e il nucleo è $(xv - yu)$.
:::

::: solution exr:acmp-z-six
Per il teorema cinese dei resti (@thm:rcrt-crt) $\mathbb{Z}/6^n \cong \mathbb{Z}/2^n \times \mathbb{Z}/3^n$, e questi isomorfismi commutano con le riduzioni. Quindi il limite è $\varprojlim \mathbb{Z}/2^n \times \varprojlim \mathbb{Z}/3^n = \mathbb{Z}_2 \times \mathbb{Z}_3$. Gli idempotenti sono $(0, 0)$, $(1, 1)$, $(1, 0)$ e $(0, 1)$. L'elemento $(1, 0)$ è $1$ modulo $4$ e $0$ modulo $9$, quindi è $9$ modulo $36$. Poiché $9 = 3 + 1 \cdot 6$, le sue cifre sono $3, 1$. L'elemento $(0, 1)$ è $1 - 9 \equiv 28 = 4 + 4 \cdot 6$, con cifre $4, 4$. Verifica: $9^2 = 81 = 2 \cdot 36 + 9$ e $28^2 = 784 = 21 \cdot 36 + 28$.
:::

::: solution exr:acmp-nilpotent
Sia $I^m = 0$. Per $n \ge m$ si ha $M/I^nM = M$, e le applicazioni tra questi quozienti sono l'identità. Una successione compatibile soddisfa $x_n = x_m$ per $n \ge m$, e $x_n$ per $n < m$ è la classe di $x_m$. Quindi l'applicazione $x \mapsto (x \bmod I^nM)_n$ è biiettiva. In un anello locale artiniano l'ideale massimale è il solo ideale primo, quindi è il radicale di $0$, e una sua potenza è $0$ (@prop:nart-radical-power, poiché un anello artiniano è noetheriano). Dunque l'anello è $\mathfrak{m}$-adicamente completo.
:::

::: solution exr:acmp-local
1. L'applicazione $\hat{A} \to A/\mathfrak{m}$, $(a_n) \mapsto a_1$, è suriettiva con nucleo $\hat{\mathfrak{m}}$, un ideale massimale. Se $a_1 \neq 0$, allora nessun $a_n$ sta in $\mathfrak{m}/\mathfrak{m}^n$. Un primo di $A/\mathfrak{m}^n$ deriva da un primo di $A$ che contiene $\mathfrak{m}^n$, quindi contiene $\mathfrak{m}$ e coincide con esso. Dunque $A/\mathfrak{m}^n$ è locale e $a_n$ è invertibile. La riduzione di $a_{n+1}^{-1}$ è un inverso di $a_n$, quindi è $a_n^{-1}$. Quindi $(a_n^{-1})$ sta in $\hat{A}$ e $(a_n)$ è invertibile. Perciò $\hat{\mathfrak{m}}$ è l'unico ideale massimale. La composizione $A \to \hat{A} \to A/\mathfrak{m}$ è la proiezione al quoziente, quindi $A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$ è un isomorfismo. Se $\mathfrak{m}$ è finitamente generato, allora la @prop:acmp-complete dà $\hat{\mathfrak{m}} = \mathfrak{m}\hat{A}$ e la completezza di $\hat{A}$ rispetto a questo ideale.
2. L'applicazione $\mathbb{Z}/p^n \to \mathbb{Z}_{(p)}/p^n\mathbb{Z}_{(p)}$ è iniettiva: se $a = p^nb/s$ con $p \nmid s$, allora $p^n \mid sa$, quindi $p^n \mid a$. È suriettiva: dato $b/s$, scegliamo $s'$ con $ss' \equiv 1 \pmod{p^n}$; allora $b/s - bs' = b(1 - ss')/s \in p^n\mathbb{Z}_{(p)}$. Questi isomorfismi sono compatibili, quindi i limiti coincidono.
:::

::: solution exr:acmp-radical
1. La somma $b = \sum_{n \ge 0} (-a)^n$ ha termini in $I^n$, quindi esiste in $A$. Modulo $I^n$ si ha $(1 + a)b \equiv (1 + a)\sum_{j < n} (-a)^j = 1 - (-a)^n \equiv 1$. Dunque $(1 + a)b - 1 \in \bigcap I^n = 0$. Per $a \in I$ e $x \in A$ l'elemento $1 - xa$ è invertibile, quindi $a$ appartiene al radicale di Jacobson (@thm:jrad-characterizations).
2. Se $ab = 1 + c$ con $c \in I$, allora $ab$ è invertibile per il punto 1, e quindi anche $a$. Viceversa l'omomorfismo di anelli $A \to A/I$ manda elementi invertibili in elementi invertibili.
3. $1/6 = 1 - 5 + 25 - 125 + \cdots$. Modulo $125$ vale $21$, e $6 \cdot 21 = 126$. Poiché $21 = 1 + 4 \cdot 5 + 0 \cdot 25$, le cifre sono $1, 4, 0$.
:::

::: solution exr:acmp-zp-power-series
L'applicazione $\varphi$ manda $\sum a_nx^n$ nella somma convergente $\sum a_np^n$.

1. Un intero $p$-adico con cifre $c_n$ è $\varphi(\sum c_nx^n)$.
2. Sia $S_n = a_0 + a_1p + \dots + a_np^n$. Allora $S_n \equiv \varphi(f) = 0$ modulo $p^{n+1}\mathbb{Z}_p$. Un intero la cui classe in $\mathbb{Z}/p^{n+1}$ è $0$ è divisibile per $p^{n+1}$, quindi $g_n = -S_n/p^{n+1}$ è un intero. Poniamo $g = \sum g_nx^n$. Il termine noto di $(x - p)g$ è $-pg_0 = S_0 = a_0$. Per $n \ge 1$ il coefficiente di $x^n$ è
$$ g_{n-1} - pg_n = \frac{-S_{n-1} + S_n}{p^n} = a_n . $$
Quindi $f = (x - p)g$. Il nucleo di $\varphi$ è $(x - p)$ e $\varphi$ è suriettiva.
:::

::: solution exr:acmp-artin-rees
1. Siano $m_1, \dots, m_q$ dei generatori di $M$. Allora $I^nMt^n$ è formato dalle somme $\sum_i a_im_it^n$ con $a_i \in I^n$, e $a_im_it^n = (a_it^n)m_i$. Quindi $m_1, \dots, m_q$, in grado $0$, generano $M^*$.
2. Se $m \in N \cap I^nM$ e $a \in I^i$, allora $am \in N \cap I^{n+i}M$, quindi $N^*$ è un sottomodulo di $M^*$. Per la @prop:acmp-rees-noetherian $A[It]$ è noetheriano, dunque $N^*$ è finitamente generato. Ogni componente di un elemento di $N^*$ appartiene a $N^*$, quindi le componenti, in numero finito, dei generatori generano $N^*$.
3. Siano $y_jt^{d_j}$ i generatori, con $d_j \le c$ e $y_j \in N \cap I^{d_j}M$. Sia $n \ge c$ e $y \in N \cap I^nM$. Confrontiamo i termini di grado $n$ in $yt^n = \sum_j b_j \cdot y_jt^{d_j}$. Possiamo prendere $b_j = a_jt^{n - d_j}$ con $a_j \in I^{n-d_j} = I^{n-c}I^{c-d_j}$. Poiché $I^{c-d_j}y_j \subseteq N \cap I^cM$, si ottiene $y = \sum a_jy_j \in I^{n-c}(N \cap I^cM)$. L'altra inclusione segue da $I^{n-c}I^cM = I^nM$.
4. Per $N = (y)$: $x^n \mid yg$ esattamente quando $x^n \mid g$. Quindi $N \cap I^n = I^nN$, e $c = 0$. Per $N = (xy)$ e $n \ge 1$: $N \cap I^n = (x^ny) = I^{n-1}N$. Quindi $c = 1$ funziona, mentre $c = 0$ non funziona, poiché $N \cap I = N \neq IN$. Per $N = (x^2, y)$: $N \cap I = (x^2, xy)$, perché $xg \in (x^2, y)$ esattamente quando $g \in (x, y)$, e $N \cap I^n = (x^n)$ per $n \ge 2$. Quindi $c = 2$ funziona, ma $c = 1$ non funziona, poiché $I(N \cap I) = (x^3, x^2y) \neq (x^2)$.
:::

::: solution exr:acmp-exact
1. Con $L = M/N$ si ha $I^nL = (I^nM + N)/N$. Quindi $M/I^nM \to L/I^nL = M/(I^nM + N)$ è suriettiva con nucleo $(I^nM + N)/I^nM \cong N/(N \cap I^nM)$. Per il lemma, $\varprojlim P_n$ è il nucleo, poiché una successione $(q_n)$ va in $0$ esattamente quando ogni $q_n$ va in $0$. Sia $(r_n)$ compatibile. Supponiamo che $q_0, \dots, q_n$ siano compatibili e stiano sopra $r_0, \dots, r_n$. Prendiamo $q'$ sopra $r_{n+1}$. La sua immagine in $Q_n$ e $q_n$ stanno entrambe sopra $r_n$, quindi $q_n$ meno questa immagine è l'immagine di un certo $p \in P_n$. Scegliamo $p' \in P_{n+1}$ sopra $p$ e poniamo $q_{n+1} = q' + p'$. Sta sopra $r_{n+1}$ e va in $q_n$.
2. Le applicazioni $N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$ sono suriettive, quindi il lemma dà una successione esatta con primo termine $\varprojlim N/(N \cap I^nM)$. Per l'@eq:acmp-sandwich, $I^nN \subseteq N \cap I^nM$ e $N \cap I^{n+c}M \subseteq I^nN$. Quindi il @lem:acmp-compare mostra che il primo termine è $\hat{N}$.
3. La prima torre ha le inclusioni $p^{n+1}\mathbb{Z} \to p^n\mathbb{Z}$ come applicazioni, quindi il suo limite è $\bigcap p^n\mathbb{Z} = 0$. La seconda è costante, con limite $\mathbb{Z}$. La terza ha limite $\mathbb{Z}_p$. L'applicazione $\mathbb{Z} \to \mathbb{Z}_p$ non è suriettiva. Per esempio manca $1/(1 - p)$ se $p \neq 2$, e $1/3$ se $p = 2$. La condizione che non vale è che $P_{n+1} \to P_n$ sia suriettiva.
:::

::: solution exr:acmp-krull
1. Sia $c$ come nell'@eq:acmp-artin-rees. Poiché $N \subseteq I^nM$ per ogni $n$, si ha $N = N \cap I^{c+1}M = I(N \cap I^cM) = IN$.
2. $N$ è finitamente generato, poiché $A$ è noetheriano. Con $N = (y_1, \dots, y_q)$ e $y_i = \sum_j p_{ij}y_j$, $p_{ij} \in I$, moltiplichiamo le relazioni per l'aggiunta di $1 - (p_{ij})$. Il determinante $\delta = \det(1 - (p_{ij}))$ annulla ogni $y_j$, e $\delta \equiv 1 \pmod I$. Quindi $r = 1 - \delta \in I$ soddisfa $(1 - r)N = 0$. Quindi ogni $x \in N$ soddisfa $(1 - r)x = 0$. Viceversa, se $x = ax$ con $a \in I$, allora $x = a^nx \in I^nM$ per ogni $n$, quindi $x \in N$. Se $I$ è contenuto nel radicale di Jacobson, allora $1 - r$ è invertibile, quindi $N = 0$. In un anello locale ogni ideale $I \neq A$ è contenuto nell'ideale massimale, che è il radicale di Jacobson. Se $A$ è un dominio, $M = A$ e $I \neq A$, allora $1 - r \neq 0$, poiché $1 \notin I$. Quindi $(1 - r)N = 0$ dà $N = 0$.
3. Qui $x^2 = x$, quindi $I^n = I$ per $n \ge 1$, e $N = I = (x)$. L'elemento $r = x$ soddisfa $(1 - x)x = 0$. Il completamento è $\hat{A} = A/I = k$. Infatti $A \cong k \times k$, e il completamento conserva il fattore in cui $x = 0$.
:::

::: solution exr:acmp-hensel
1. Per linearità basta considerare $f = x^j$. Il teorema binomiale dà $(a + h)^j = a^j + ja^{j-1}h + h^2\sum_{i \ge 2} \binom{j}{i}a^{j-i}h^{i-2}$ e i coefficienti binomiali sono interi.
2. La successione di Newton $a_{n+1} = a_n - f(a_n)/f'(a_n)$ con $a_0 = a$ soddisfa $a_n \equiv a \pmod{\mathfrak{m}}$ e $f(a_n) \in \mathfrak{m}^{2^n}$, per induzione. Infatti $f'(a_n) \equiv f'(a)$ è invertibile, il passo $h$ appartiene a $\mathfrak{m}^{2^n}$ e il punto 1 lascia solo $gh^2 \in \mathfrak{m}^{2^{n+1}}$. Poiché $A$ è completo, la successione ha un limite $b$ con $b - a_n \in \mathfrak{m}^{2^n}$ e $f(b) \in \bigcap \mathfrak{m}^{2^n} = 0$. Se $b'$ fosse una seconda radice con $b' \equiv b \pmod{\mathfrak{m}}$, allora per $h = b' - b$ il punto 1 darebbe $0 = h(f'(b) + gh)$ con un elemento invertibile tra parentesi. Quindi $h = 0$.
3. $f(3) = 7$ e $f'(3) = 6 \equiv -1 \pmod 7$. Quindi modulo $49$ la radice è $3 + 7 = 10$. Poi $f(10) = 98 = 2 \cdot 49$ e $f'(10) = 20 \equiv -1 \pmod 7$. Quindi modulo $343$ la radice è $10 + 2 \cdot 49 = 108$. Verifica: $108^2 - 2 = 11662 = 34 \cdot 343$.
4. Un quadrato in $\mathbb{Z}_p$ è un quadrato modulo $p$. Viceversa sia $a \equiv b^2 \pmod p$. Allora $p \nmid b$ e $f = x^2 - a$ soddisfa $f(b) \equiv 0$ e $f'(b) = 2b \not\equiv 0 \pmod p$, poiché $p$ è dispari. Quindi $f$ ha una radice in $\mathbb{Z}_p$. Per $p = 2$: $5 \equiv 1$ è un quadrato modulo $2$ e modulo $4$. I quadrati dei numeri dispari sono $1$ modulo $8$, e $5 \not\equiv 1 \pmod 8$, quindi $5$ non è un quadrato modulo $8$, dunque non in $\mathbb{Z}_2$.
:::

::: solution exr:acmp-cohen
1. Un intero non nullo ha immagine non nulla in $k$, quindi sta fuori da $\mathfrak{m}$ ed è un elemento invertibile di $A$. Dunque $\mathbb{Q} \subseteq A$. L'unione di una catena di sottocampi è un sottocampo, quindi per il lemma di Zorn esiste un sottocampo massimale $K$. L'applicazione $K \to k$ è iniettiva. Sia $\bar{K}$ la sua immagine.
2. Supponiamo che $\bar{u} \in k$ sia trascendente su $\bar{K}$ e sia $u \in A$ un sollevamento. Per un $P \in K[X]$ non nullo, l'immagine di $P(u)$ in $k$ è $\bar{P}(\bar{u}) \neq 0$, quindi $P(u)$ è un elemento invertibile di $A$. Allora $A$ contiene il campo delle frazioni di $K[u]$, un sottocampo più grande di $K$. Questo contraddice la scelta di $K$.
3. Sia $\bar{u} \in k$. Per il punto 2 ha un polinomio minimo $\bar{f}$ su $\bar{K}$. Sia $f \in K[X]$ il polinomio monico che gli corrisponde. In caratteristica $0$ il polinomio irriducibile $\bar{f}$ è separabile, quindi $\bar{f}'(\bar{u}) \neq 0$. Per un sollevamento $u$ di $\bar{u}$ ciò significa che $f(u) \in \mathfrak{m}$ e $f'(u) \notin \mathfrak{m}$. Per la @prop:acmp-hensel esiste un $b \in A$ con $f(b) = 0$ e $b \equiv u \pmod{\mathfrak{m}}$. Poiché $f$ è irriducibile su $K$, $K[X]/(f)$ è un campo isomorfo a $K[b]$. Dunque $K[b]$ è un sottocampo di $A$ che contiene $K$, e per massimalità $K[b] = K$. Allora $b \in K$ ha immagine $\bar{u}$. Quindi $K \to k$ è un isomorfismo.
4. Sia $F = \sum c_\alpha x^\alpha$ con $c_\alpha \in K$. La parte di grado $m$ assume un valore in $\mathfrak{m}^m$ in $x_i = a_i$, quindi la somma di questi valori esiste nell'anello completo $A$. Modulo $\mathfrak{m}^m$ contano solo i termini di grado minore di $m$, quindi l'applicazione rispetta somme e prodotti. Per la suriettività sia $a \in A$. Poiché $K \to A/\mathfrak{m}$ è suriettiva, $A = K + \mathfrak{m}$. Un elemento di $\mathfrak{m}^m$ è una somma di prodotti $b\,a_1^{\alpha_1} \cdots a_n^{\alpha_n}$ con $b \in A$ e $\alpha_1 + \dots + \alpha_n = m$. Scrivendo $b \in K + \mathfrak{m}$, si vede che esso è $G_m(a_1, \dots, a_n)$ modulo $\mathfrak{m}^{m+1}$ per una forma $G_m$ di grado $m$ su $K$. Partendo da $a$, scegliamo uno dopo l'altro $G_0, G_1, \dots$ con $a - \sum_{j \le m} G_j(a_1, \dots, a_n) \in \mathfrak{m}^{m+1}$. Allora $\sum G_j$ va in $a$, poiché $\bigcap \mathfrak{m}^m = 0$. Se $J$ è il nucleo, da $K \cong k$ si ottiene $A \cong k[[x_1, \dots, x_n]]/J$.
:::

::: solution exr:acmp-rees
1. Se $I = (a_1, \dots, a_s)$, allora $S$ è generato su $A$ da $a_1t, \dots, a_st$ e $u$, quindi è un quoziente di un anello di polinomi su $A$ ed è noetheriano. In $A[t, t^{-1}]$ l'elemento $u$ è invertibile, quindi non è un divisore dello zero nel sottoanello $S$. Gli elementi di $S$ sono le somme $\sum_i a_it^i$ su interi $i$, con $a_i \in I^i$ e $I^i = A$ per $i \le 0$. Un elemento di $A$, in grado $0$, appartiene a $u^nS$ esattamente quando è $u^n \cdot at^n$ con $a \in I^n$. Quindi $u^nS \cap A = I^n$.
2. Da $r = u^ns_n = u^{n+1}s_{n+1}$ si ottiene $s_n = us_{n+1}$, poiché $u$ non è un divisore dello zero. Quindi $(s_n) \subseteq (s_{n+1})$. La catena si arresta, quindi $s_{n+1} = bs_n$ per un certo $n$ e un certo $b \in S$. Allora $s_n = ubs_n$, e $r = u^ns_n = ub\,u^ns_n = bur$.
3. Sia $r \in \bigcap I^n$. Per il punto 1, $r \in \bigcap u^nS$, quindi $r = bur$ con $b \in S$ per il punto 2. Sia $at$ la parte di $b$ di grado $1$, con $a \in I$. La parte di grado $0$ di $bur$ è $at \cdot u \cdot r = ar$. Quindi $r = ar$.
4. L'insieme $B = JA[t, t^{-1}] \cap S$ è formato dalle somme $\sum a_it^i$ con $a_i \in J \cap I^i$. È un ideale di $S$, quindi è finitamente generato. Le parti omogenee dei suoi elementi vi appartengono, quindi ha generatori omogenei $y_jt^{d_j}$, $j = 1, \dots, q$, con $y_j \in J \cap I^{d_j}$. Sia $c \ge 0$ maggiore o uguale di tutti i $d_j$. Per $n \ge c$ e $y \in J \cap I^n$, confrontiamo le parti di grado $n$ in $yt^n = \sum b_jy_jt^{d_j}$. Si ottiene $y = \sum a_jy_j$ con $a_j \in I^{n - d_j}$. Per $d_j \ge 0$ si ha $I^{n-d_j} = I^{n-c}I^{c-d_j}$ e $I^{c-d_j}y_j \subseteq J \cap I^c$. Per $d_j < 0$ si ha $I^{n-d_j} \subseteq I^n = I^{n-c}I^c$ e $I^cy_j \subseteq J \cap I^c$. Quindi $J \cap I^n \subseteq I^{n-c}(J \cap I^c)$, e l'altra inclusione vale poiché $I^{n-c}I^c = I^n$.
:::

::: solution exr:acmp-compute
I risultati sono $7$, $57$, $182$, $2057$ e $14557$. Le cifre di $14557$ sono $2, 1, 2, 1, 3, 4$, poiché $14557 = 2 + 5 + 2 \cdot 25 + 125 + 3 \cdot 625 + 4 \cdot 3125$, e i risultati più corti sono le somme parziali $7$, $57$, $182$ e $2057$. Per $n = 1000$ il numero $e$ assume i valori $1, 2, 4, \dots, 512, 1000$. Si tratta di dieci passi dell'algoritmo, e in ciascuno si calcolano una volta $f$ e $f'$.
:::

::: solution exr:acmp-lean
Mathlib contiene il teorema per gli anelli locali.

import Mathlib

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ :=
  I.iInf_pow_eq_bot_of_isLocalRing h
```
:::
