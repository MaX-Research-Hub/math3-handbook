---
title: Soluzioni
source: content/A4-rings/09-pid-modules/solutions.md
source_hash: "48e9d519"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:snf-two-forms
1. $xI - A = \operatorname{diag}(x - 2, x - 2)$ è già in forma normale di Smith, poiché $x - 2$ divide $x - 2$. Presenta $\mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2)$, che è $\mathbb{Q}^2$ con $x$ che agisce come moltiplicazione per $2$, il modulo $V_A$.
2. Il massimo comune divisore degli elementi è $2$ e il determinante è $36 - 16 = 20$, quindi la forma è $\operatorname{diag}(2, 10)$. Il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/10$, di ordine $20$.
3. Sottraiamo $3$ volte la riga $1$ dalla riga $2$, il che dà $\begin{pmatrix} 1 & 2 \\ 0 & -2 \end{pmatrix}$. Sottraiamo $2$ volte la colonna $1$ dalla colonna $2$ e moltiplichiamo la riga $2$ per $-1$. Questo dà $\operatorname{diag}(1, 2)$. Su $\mathbb{Q}$ entrambe le matrici sono invertibili e una matrice invertibile $B$ soddisfa $B^{-1} B I = I$. Su $\mathbb{Z}$, matrici equivalenti hanno determinanti che differiscono per un elemento invertibile $\pm 1$. I determinanti $-2$ e $2$ non sono $\pm 1$, quindi nessuna delle due matrici è equivalente a $I$.
:::

::: answer chk:snf-submodules
1. Le ultime componenti dei vettori di $N$ formano tutto $\mathbb{Z}$, poiché $(-3, 0, 1) \in N$. I vettori di $N$ con ultima componente $0$ sono gli $(a, b, 0)$ con $a + 2b = 0$, e le loro seconde componenti formano $\mathbb{Z}$, con $(-2, 1, 0)$. I vettori con le ultime due componenti $0$ sono solo $0$. Quindi $(-2, 1, 0)$ e $(-3, 0, 1)$ formano una base e il rango è $2$.
2. Sì. L'ideale è $(x - 1)$, poiché $x - 1$ divide $x^2 - 1$. Un ideale principale non nullo $(a)$ di un dominio è libero con base $a$, poiché $ra = 0$ implica $r = 0$.
3. Il sottomodulo $2\mathbb{Z} \oplus \mathbb{Z}$ ha rango $2$ e indice $2$. Il sottomodulo $\mathbb{Z}(1, 1)$ ha rango $1$.
:::

::: answer chk:snf-smith
1. Qui $g = 2 = 1 \cdot 10 + (-2) \cdot 4$, quindi $s = 1$, $t = -2$ e $U = \begin{pmatrix} 1 & -2 \\ -2 & 5 \end{pmatrix}$. Allora $\det U = 5 - 4 = 1$ e $U(10, 4) = (10 - 8, -20 + 20) = (2, 0)$.
2. L'angolo $2$ divide il resto della prima riga e della prima colonna, che sono $0$, ma non l'elemento $3$. Il passo 4 della dimostrazione aggiunge la riga $2$ alla riga $1$, il che dà $\begin{pmatrix} 2 & 3 \\ 0 & 3 \end{pmatrix}$. Un passo di Bézout sulle colonne mette il massimo comune divisore $1$ nell'angolo. Il risultato è $\operatorname{diag}(1, 6)$, poiché il determinante resta $6$ a meno del segno.
3. Gli elementi hanno massimo comune divisore $\Delta_1 = 1$. I minori $2 \times 2$ sono $60$, $90$ e $60$, con massimo comune divisore $\Delta_2 = 30$. Quindi la forma è $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 30 & 0 \end{pmatrix}$.
4. Il determinante di $xI - A$ è il polinomio caratteristico $\chi_A$, che è monico di grado $n$ e quindi non è $0$. Il prodotto degli elementi diagonali della forma normale di Smith è $\det(P(xI - A)Q)$, che è $\chi_A$ moltiplicato per un elemento invertibile. Quindi nessun elemento diagonale è $0$.
:::

::: answer chk:snf-stacked
1. I vettori $(2, 3)$ e $(1, 1)$ formano una base di $\mathbb{Z}^2$, poiché $\det \begin{pmatrix} 2 & 1 \\ 3 & 1 \end{pmatrix} = -1$. I vettori $e_1 = (2, 3)$ e $6e_2 = (6, 6)$ appartengono a $N$. Viceversa $(2, 0) = -2e_1 + 6e_2$ e $(0, 3) = 3e_1 - 6e_2$. Quindi $e_1$ e $6e_2$ generano $N$ e sono indipendenti, quindi formano una base di $N$.
2. Qualsiasi base $e_1, e_2$ di $\mathbb{Z}^2$ funziona con $d_1 = d_2 = 2$: i vettori $2e_1$ e $2e_2$ formano una base di $2\mathbb{Z}^2$, poiché un vettore appartiene a $2\mathbb{Z}^2$ esattamente quando entrambe le sue coordinate nella base $e_1, e_2$ sono pari.
3. Per il @cor:snf-quotient-of-stacked con $r = n$, $\mathbb{Z}^n / N \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$, che ha $|d_1 \cdots d_n|$ elementi.
:::

::: answer chk:snf-invariant
1. Le potenze di primi sono $2, 3$ da $6$, poi $2, 5$ da $10$, e $3, 5$ da $15$. Ogni primo compare due volte con esponente $1$, quindi i fattori invarianti sono $30, 30$.
2. La matrice è già in forma normale di Smith, poiché $x$ divide $x(x - 1)$. I fattori invarianti sono $x$ e $x(x - 1)$, e $\operatorname{Ann}(M) = (x(x - 1))$ per la @prop:snf-annihilator.
3. I fattori invarianti sono $2, 12$, quindi l'annullatore è $12\mathbb{Z}$. L'elemento $(1, 1)$ ha ordine $\operatorname{lcm}(4, 6) = 12$, quindi il suo annullatore è anch'esso $12\mathbb{Z}$.
:::

::: answer chk:snf-elementary
1. Qui $12 = 4 \cdot 3$ e $18 = 2 \cdot 9$, quindi i divisori elementari sono $2, 4, 3, 9$. I fattori invarianti sono $2 \cdot 3 = 6$ e $4 \cdot 9 = 36$.
2. Il fattore invariante massimo prende la potenza massima di ogni primo: $8 \cdot 9 = 72$. Poi $4 \cdot 3 = 12$, poi $2$. Quindi i fattori sono $2, 12, 72$ e l'ordine è $2 \cdot 12 \cdot 72 = 1728 = 2 \cdot 4 \cdot 8 \cdot 3 \cdot 9$.
3. $x^3 - x = x(x - 1)(x + 1)$ con tre fattori coprimi, quindi i divisori elementari sono $x$, $x - 1$ e $x + 1$.
:::

::: answer chk:snf-uniqueness
1. Sì. Entrambi hanno i divisori elementari $2, 3, 4$.
2. Le potenze di $2$ sono $8$ e $2$, righe di $3$ e $1$ caselle. Quindi $c_1(2) = 2$, $c_2(2) = 1$, $c_3(2) = 1$ e $c_1(3) = 1$.
3. $T/3T$ è $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ per il primo gruppo e $\mathbb{Z}/3$ per il secondo. Le dimensioni $2$ e $1$ su $\mathbb{F}_3$ sono diverse, quindi i gruppi non sono isomorfi.
:::

::: answer chk:snf-corollaries
1. $\mathbb{Z}/10 \oplus \mathbb{Z}/21$ è ciclico, poiché $\gcd(10, 21) = 1$. $\mathbb{Z}/10 \oplus \mathbb{Z}/15$ non lo è, poiché $\gcd(10, 15) = 5$. $\mathbb{Z} \oplus \mathbb{Z}/2$ non lo è, poiché $s + t = 2$.
2. La parte di torsione ha divisori elementari $2, 4, 3, 9$ e fattori invarianti $6, 36$. Con la parte libera, $s + t = 1 + 2 = 3$ generatori.
3. $F = \mathbb{Z}(1, 0)$ e $F = \mathbb{Z}(1, 1)$. Ciascuno è libero di rango $1$, interseca $0 \oplus \mathbb{Z}/2$ solo in $0$ e insieme a questo genera $M$.
:::

::: answer chk:snf-abelian
1. $72 = 2^3 \cdot 3^2$. Ci sono $3$ scelte per la parte di ordine $8$ e $2$ per la parte di ordine $9$, quindi $6$ gruppi.
2. $\sigma(6) = 1 + 2 + 3 + 6 = 12$. Tutti i quozienti sono ciclici, poiché $6$ non ha fattori quadrati.
3. Sì, con $a = 2$, $b = 2$ e $d = 4$, poiché $0 \leq 2 < 4$. Qui $\gcd(2, 2, 4) = 2$, quindi $d_1 = 2$ e $d_2 = 8/2 = 4$. Il quoziente è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$.
:::

## Esercizi

::: solution exr:snf-two-by-two
1. $\Delta_1 = 3$ e $\det = 36 - 54 = -18$, quindi la forma è $\operatorname{diag}(3, 6)$ e il gruppo è $\mathbb{Z}/3 \oplus \mathbb{Z}/6$.
2. $\Delta_1 = 2$ e $\det = 56 - 60 = -4$, quindi la forma è $\operatorname{diag}(2, 2)$ e il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/2$.
3. $\Delta_1 = 1$ e $\det = 35$, quindi la forma è $\operatorname{diag}(1, 35)$ e il gruppo è $\mathbb{Z}/35$. Questo è il teorema cinese dei resti: $\mathbb{Z}/5 \oplus \mathbb{Z}/7 \cong \mathbb{Z}/35$.
:::

::: solution exr:snf-z4-z6-z9
1. Le potenze di primi sono $4$, poi $2$ e $3$, poi $9$. Quindi i divisori elementari sono $2, 4, 3, 9$ e i fattori invarianti sono $2 \cdot 3 = 6$ e $4 \cdot 9 = 36$.
2. $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ ha divisori elementari $4, 3, 2, 9$, lo stesso elenco. Quindi i gruppi sono isomorfi per il @thm:snf-uniqueness.
:::

::: solution exr:snf-order-60
$60 = 2^2 \cdot 3 \cdot 5$. La parte di ordine $4$ è $\mathbb{Z}/4$ oppure $\mathbb{Z}/2 \oplus \mathbb{Z}/2$. Quindi ci sono due gruppi: $\mathbb{Z}/60$, con divisori elementari $4, 3, 5$, e $\mathbb{Z}/2 \oplus \mathbb{Z}/30$, con divisori elementari $2, 2, 3, 5$.
:::

::: solution exr:snf-cyclic-sums
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/35 \cong \mathbb{Z}/210$ è ciclico, poiché $\gcd(6, 35) = 1$. $\mathbb{Z}/6 \oplus \mathbb{Z}/9 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/18$ non lo è, poiché $\gcd(6, 9) = 3$.
2. Ciclico. I polinomi $x^2 + 1$ e $x - 1$ sono coprimi, quindi la somma è $\mathbb{Q}[x]/((x^2 + 1)(x - 1))$ per la @prop:snf-crt-split.
3. Non ciclico. I fattori invarianti sono $x - 1, x - 1$, quindi $t = 2$ e si applica il @cor:snf-cyclic-test.
:::

::: solution exr:snf-order-360
$360 = 2^3 \cdot 3^2 \cdot 5$. La parte di ordine $8$ ha divisori elementari $8$, oppure $2, 4$, oppure $2, 2, 2$. La parte di ordine $9$ ha $9$, oppure $3, 3$. Questo dà $6$ gruppi, con fattori invarianti
$$ 360; \quad 3, 120; \quad 2, 180; \quad 6, 60; \quad 2, 2, 90; \quad 2, 6, 30 . $$
Solo il primo è ciclico.
:::

::: solution exr:snf-qx-two
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$ ha l'elemento $-1$, quindi $\Delta_1 = 1$ e $\det = (x - 1)^2$. La forma è $\operatorname{diag}(1, (x - 1)^2)$ e $V_A \cong \mathbb{Q}[x]/((x - 1)^2)$ è ciclico.
2. $xI - A = \begin{pmatrix} x & 1 \\ -1 & x \end{pmatrix}$ ha $\Delta_1 = 1$ e $\det = x^2 + 1$. La forma è $\operatorname{diag}(1, x^2 + 1)$ e $V_A \cong \mathbb{Q}[x]/(x^2 + 1)$.
3. $xI - A = \operatorname{diag}(x - 2, x - 3)$. Gli elementi hanno massimo comune divisore $1$ e $\det = (x - 2)(x - 3)$. La forma è $\operatorname{diag}(1, (x - 2)(x - 3))$ e $V_A \cong \mathbb{Q}[x]/((x - 2)(x - 3)) \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$. La matrice è diagonale, ma il modulo è ciclico.
:::

::: solution exr:snf-stacked-basis
La matrice con colonne $(3, 1)$ e $(1, 3)$ ha $\Delta_1 = 1$ e $\det = 8$, quindi $d_1 = 1$ e $d_2 = 8$. Prendiamo $e_1 = (1, 3)$ e $e_2 = (0, 1)$. Formano una base di $\mathbb{Z}^2$, poiché $\det \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix} = 1$. I vettori $e_1 = (1, 3)$ e $8e_2 = (0, 8)$ appartengono a $N$, poiché $(0, 8) = 3 \cdot (1, 3) - (3, 1)$. Viceversa $(1, 3) = e_1$ e $(3, 1) = 3e_1 - 8e_2$. Quindi $e_1$ e $8e_2$ formano una base di $N$, e $\mathbb{Z}^2 / N \cong \mathbb{Z}/8$ per il @cor:snf-quotient-of-stacked.
:::

::: solution exr:snf-z3-quotient
Gli elementi hanno massimo comune divisore $\Delta_1 = 2$. Un'esecuzione dell'@alg:snf-smith dà $D = \operatorname{diag}(2, 6, 12)$. Quindi $\mathbb{Z}^3 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/12$, con i divisori elementari $2, 2, 4, 3, 3$. L'ordine è $2 \cdot 6 \cdot 12 = 144$, e lo sviluppo per cofattori lungo la prima riga dà $\det A = 2(-96 + 48) - 4(96 - 120) + 4(24 - 60) = -144$.
:::

::: solution exr:snf-index-p
1. Il gruppo $\mathbb{Z}^n / N$ ha ordine $p$, quindi $p$ annulla ciascuno dei suoi elementi per il teorema di Lagrange. Quindi $pv \in N$ per ogni $v$ e $p\mathbb{Z}^n \subseteq N$. Un gruppo di ordine primo è ciclico, quindi $\mathbb{Z}^n / N \cong \mathbb{Z}/p$.
2. Per il punto 1 e il teorema di corrispondenza, i sottogruppi di indice $p$ corrispondono ai sottogruppi di indice $p$ di $\mathbb{Z}^n / p\mathbb{Z}^n = \mathbb{F}_p^n$. Un sottogruppo di $\mathbb{F}_p^n$ è chiuso rispetto alla moltiplicazione per gli scalari $0, 1, \dots, p - 1$, quindi è un sottospazio, e indice $p$ significa dimensione $n - 1$. Un sottospazio di questo tipo è il nucleo di una forma lineare non nulla, e due forme hanno lo stesso nucleo esattamente quando una è un multiplo non nullo dell'altra. Ci sono $p^n - 1$ forme non nulle e $p - 1$ scalari non nulli, quindi ci sono $(p^n - 1)/(p - 1)$ sottospazi.
3. Per $n = 2$ il conteggio è $p + 1 = \sigma(p)$.
:::

::: solution exr:snf-not-pid
Supponiamo $P \begin{pmatrix} 2 & x \end{pmatrix} Q = \begin{pmatrix} d & 0 \end{pmatrix}$ con $P$ elemento invertibile di $R$ e $Q$ matrice invertibile. L'elemento $d$ è una combinazione di $2$ e $x$, quindi $d \in (2, x)$. Inoltre $\begin{pmatrix} 2 & x \end{pmatrix} = P^{-1} \begin{pmatrix} d & 0 \end{pmatrix} Q^{-1}$, quindi $2$ e $x$ sono multipli di $d$. Quindi $(2, x) = (d)$. Ma $d \mid 2$ obbliga $d$ a essere una costante, $\pm 1$ o $\pm 2$, e da $d \mid x$ segue allora $d = \pm 1$. Allora $1 \in (2, x)$. Questo è falso: ogni elemento $2f + xg$ ha un termine noto pari.
:::

::: solution exr:snf-subgroups-q
1. Siano $a_1/b_1, \dots, a_k/b_k$ generatori di $H \subseteq \mathbb{Q}$ e sia $b = b_1 \cdots b_k$. Allora $H \subseteq \frac{1}{b}\mathbb{Z}$ e $q \mapsto bq$ è un isomorfismo $\frac{1}{b}\mathbb{Z} \to \mathbb{Z}$. Un sottogruppo di $\mathbb{Z}$ è ciclico, quindi $H$ è ciclico.
2. Se $\mathbb{Q}$ fosse finitamente generato, sarebbe ciclico per il punto 1, $\mathbb{Q} = \mathbb{Z}q$ con $q \neq 0$. Ma $q/2$ non è un multiplo intero di $q$.
3. Se $nq = 0$ con $n \neq 0$, allora $q = 0$. Quindi $\mathbb{Q}$ non ha torsione. L'ipotesi che manca è che $\mathbb{Q}$ sia finitamente generato.
:::

::: solution exr:snf-unimodular-row
Sia $a = \begin{pmatrix} a_1 & \dots & a_n \end{pmatrix}$. Per il @thm:snf-smith esiste un elemento invertibile $u$ e una matrice $Q$ invertibile con $uaQ = \begin{pmatrix} d & 0 & \dots & 0 \end{pmatrix}$. Per la @prop:snf-minors, $d \sim \Delta_1 = 1$, quindi $d$ è un elemento invertibile. Quindi $a = w \cdot (\text{riga } 1 \text{ di } Q^{-1})$ con l'elemento invertibile $w = u^{-1}d$. Moltiplichiamo la prima riga di $Q^{-1}$ per $w$. Il risultato ha prima riga $a$ e determinante $w \det Q^{-1}$, che è un elemento invertibile.

Per $(6, 10, 15)$ la matrice
$$ \begin{pmatrix} 6 & 10 & 15 \\ 1 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix} $$
funziona: lo sviluppo per cofattori lungo la terza riga dà $\det = -(6 - 15) + 2(6 - 10) = 9 - 8 = 1$.
:::

::: solution exr:snf-hom-count
1. Un omomorfismo da una somma diretta è determinato dalle sue restrizioni agli addendi, che possono essere omomorfismi qualsiasi. Un omomorfismo in una somma diretta è determinato dalle sue coordinate, che possono essere omomorfismi qualsiasi. Quindi $\operatorname{Hom}(G, H)$ è in biiezione con le famiglie di applicazioni $\mathbb{Z}/m_i \to \mathbb{Z}/n_j$. Per la @prop:modh-hom-cyclic ce ne sono $\gcd(m_i, n_j)$ per ogni coppia.
2. $\gcd(4, 6) \gcd(4, 8) \gcd(6, 6) \gcd(6, 8) = 2 \cdot 4 \cdot 6 \cdot 2 = 96$.
3. Scriviamo $G$ tramite i suoi divisori elementari. Per $q = p^k$, solo gli addendi di ordine potenza di $p$ danno fattori diversi da $1$. Un addendo $\mathbb{Z}/p^e$ dà $p^{\min(k, e)}$. Quindi $|\operatorname{Hom}(\mathbb{Z}/p^k, G)| = p^{c_1 + \dots + c_k}$, dove $c_j = c_j(p)$ è il numero di caselle nella colonna $j$ della @fig:snf-young. I conteggi per $k = 1, 2, \dots$ danno tutti i $c_k(p)$, e questi danno i divisori elementari, come nella dimostrazione del @thm:snf-uniqueness. Quindi $G \cong G'$.
:::

::: solution exr:snf-sublattice-count
1. Se $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$, l'applicazione quoziente seguita dall'isomorfismo è suriettiva con nucleo $N$. Viceversa, una $f$ suriettiva con nucleo $N$ dà $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$. Se $f$ e $g$ sono suriettive con lo stesso nucleo $N$, inducono isomorfismi $\bar f, \bar g: \mathbb{Z}^2/N \to \mathbb{Z}/n$, e $g = \alpha \circ f$ con l'automorfismo $\alpha = \bar g \circ \bar f^{-1}$. Poiché $f$ è suriettiva, $\alpha$ diverse danno $\alpha \circ f$ diverse.
2. Un omomorfismo $f$ è determinato da $(f(e_1), f(e_2)) = (x, y) \in (\mathbb{Z}/n)^2$ ed è suriettivo quando $x$ e $y$ generano $\mathbb{Z}/n$, cioè quando $\gcd(x, y, n) = 1$. Per il teorema cinese dei resti il conteggio è moltiplicativo in $n$. Per $n = p^k$ $x$ e $y$ non devono essere entrambi multipli di $p$, e quindi restano $p^{2k} - p^{2k - 2} = p^{2k}(1 - 1/p^2)$ coppie.
3. $\mathbb{Z}/n$ ha $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ automorfismi, uno per ogni elemento invertibile. Ogni sottogruppo è il nucleo di esattamente $\varphi(n)$ applicazioni suriettive, quindi il conteggio è $n^2 \prod (1 - 1/p^2) / (n \prod (1 - 1/p)) = n \prod_{p \mid n} (1 + 1/p)$. Per $n = 4$ questo è $4 \cdot 3/2 = 6$, i sei sottogruppi dell'@ex:snf-index-four con quoziente $\mathbb{Z}/4$.
:::

::: solution exr:snf-smith1861
Smith lavora con i determinanti delle sottomatrici quadrate di ogni ordine e con i loro massimi comuni divisori. I suoi invarianti della matrice sono i quozienti di questi massimi comuni divisori, i nostri $d_k = \Delta_k / \Delta_{k-1}$ della @prop:snf-minors. Dimostra che un cambiamento unimodulare su ciascun lato porta la matrice a una forma diagonale con questi invarianti. La dimostrazione del @thm:snf-smith in questo capitolo usa il passo di Bézout e la lunghezza $\ell(a)$, quindi funziona su ogni dominio a ideali principali. Su $\mathbb{Z}$ i due argomenti condividono un fatto: i massimi comuni divisori dei minori non cambiano sotto cambiamenti invertibili di righe e colonne.
:::

::: solution exr:snf-frobenius1879
Frobenius chiama i quozienti $d_k = \Delta_k / \Delta_{k-1}$ i divisori elementari (Elementartheiler) della matrice. In questo capitolo questi sono i fattori invarianti, e i divisori elementari sono le potenze di primi che li compongono, come nel lavoro di Weierstrass sulle matrici di polinomi. Frobenius dimostra che i $\Delta_k$ non cambiano sotto cambiamenti invertibili di righe e colonne, quindi matrici equivalenti hanno gli stessi fattori invarianti, e che la forma diagonale dà il viceversa. La dimostrazione del @thm:snf-uniqueness invece associa gli invarianti al modulo $R^n / \operatorname{im} A$, e questo comprende anche presentazioni di dimensioni diverse.
:::

::: solution exr:snf-kaplansky1949
1. Su un dominio a ideali principali, il @thm:snf-smith porta ogni matrice alla forma normale di Smith, che è diagonale con $d_1 \mid d_2 \mid \dots$. Quindi un dominio a ideali principali è un anello a divisori elementari.
2. Siano $a, b \in R$. La matrice $\begin{pmatrix} a & b \end{pmatrix}$ è equivalente a $\begin{pmatrix} d & 0 \end{pmatrix}$. Come nella soluzione dell'@exr:snf-not-pid, $d$ è una combinazione di $a$ e $b$, e $a$ e $b$ sono multipli di $d$. Quindi $(a, b) = (d)$ è principale.
:::

::: solution exr:snf-compute
1. La forma normale di Smith della matrice dei massimi comuni divisori $6 \times 6$ è $\operatorname{diag}(1, 1, 2, 2, 2, 4)$. Il prodotto è $32 = 1 \cdot 1 \cdot 2 \cdot 2 \cdot 4 \cdot 2$, il prodotto di $\varphi(1), \dots, \varphi(6)$.
2. Per $8 \times 8$ la forma è $\operatorname{diag}(1, 1, 2, 2, 2, 2, 4, 12)$, con prodotto $768 = \varphi(1) \cdots \varphi(8)$. I primi fattori invarianti restano gli stessi, e gli ultimi cambiano.
3. In un esperimento con $20000$ matrici casuali, $19600$ avevano $\det A \neq 0$ e $17911$ di queste, circa $0{,}914$, hanno dato un quoziente ciclico. Per la @prop:snf-minors il quoziente è ciclico esattamente quando i quattro elementi hanno massimo comune divisore $1$. La stima è un po' inferiore a $0{,}924$, poiché gli elementi sono piccoli. Con elementi da $-1000$ a $1000$ lo stesso conteggio dà circa $0{,}925$.
:::
