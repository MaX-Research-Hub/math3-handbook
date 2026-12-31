---
title: Il gruppo SL(3, Z)
source: content/G17-geometric-group-theory/08-property-t/06-kazh-sl3.md
source_hash: "c38913ff"
translator: agent
reviewed_by: ""
---

$SL(3, \mathbb{Z})$ contiene copie di $\mathbb{Z}^2$, e una copia di $SL(2, \mathbb{Z})$ agisce su ognuna di esse. Nessuno di questi due gruppi ha la proprietà (T). Ma insieme costringono ogni vettore quasi invariante a essere vicino a un vettore fissato da $\mathbb{Z}^2$. Tre copie di questo tipo controllano poi tutto $SL(3, \mathbb{Z})$.

## Proprietà (T) relativa

::: definition def:kazh-relative (Proprietà (T) relativa)
Sia $N$ un sottogruppo normale di $G$. La coppia $(G, N)$ ha la **proprietà (T) relativa** se esistono un insieme finito $S \subseteq G$ e un $\varepsilon > 0$ con la seguente proprietà: ogni rappresentazione unitaria di $G$ con un vettore $(S, \varepsilon)$-invariante ha un vettore $\neq 0$ fissato da $N$. Allora $(S, \varepsilon)$ è una *coppia di Kazhdan di $(G, N)$*.
:::

Per $N = G$ ottieni la proprietà (T). Il @lem:kazh-near vale anche qui, con la proiezione $P$ sullo spazio $\mathcal{H}^N$ dei vettori fissati da $N$, e con $g \in N$ nella seconda disuguaglianza. La dimostrazione è la stessa, poiché $\pi(g)\mathcal{H}^N = \mathcal{H}^{gNg^{-1}} = \mathcal{H}^N$.

Il gruppo $SL(2, \mathbb{Z})$ agisce sui vettori colonna di $\mathbb{Z}^2$. In $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ il prodotto è $(m, g)(m', g') = (m + gm', gg')$, e $gmg^{-1} = gm$ per $m \in \mathbb{Z}^2$. Sia $e_1 = \binom10$, $e_2 = \binom01$ e
$$ u = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \qquad l = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix} . $$

::: theorem thm:kazh-relative (La griglia del piano e SL(2, Z))
Sia $S = \{ e_1, e_2, u, l \}$. Allora $(S, \frac15)$ è una coppia di Kazhdan di $(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}), \mathbb{Z}^2)$. Quindi questa coppia ha la proprietà (T) relativa.
:::

La proprietà di questa coppia è un risultato di Burger. Seguiamo Shalom, che dà il numero $\frac1{10}$ [@shalom1999, Teorema 2.1].

## Una misura sul toro

I caratteri di $\mathbb{Z}^2$ sono le applicazioni $m \mapsto e(m \cdot \theta)$ con $e(x) = e^{2\pi ix}$, per $\theta$ nel toro $\mathbb{T}^2 = \mathbb{R}^2/\mathbb{Z}^2$.

::: lemma lem:kazh-measure (La misura di un vettore)
Sia $\pi$ una rappresentazione unitaria di $\mathbb{Z}^2$ su $\mathcal{H}$ e sia $P$ la proiezione sui suoi vettori fissi. Per ogni $v \in \mathcal{H}$ esiste esattamente una misura di Borel finita $\mu_v$ su $\mathbb{T}^2$ tale che
$$ \langle \pi(m)v, v \rangle = \int_{\mathbb{T}^2} e(m \cdot \theta) \, d\mu_v(\theta) \qquad \text{per ogni } m \in \mathbb{Z}^2 . $$ {#eq:kazh-measure}

1. $\mu_v(\mathbb{T}^2) = \|v\|^2$ e $\mu_v(\{ 0 \}) = \|Pv\|^2$.
2. Se $\|v\| = \|w\| = 1$, allora $|\mu_v(E) - \mu_w(E)| \leq \|v - w\|$ per ogni insieme di Borel $E$.
:::

::: proof
*La misura.* Sia $\mathcal{A}$ la chiusura in norma delle combinazioni lineari degli operatori $\pi(m)$. È una C\*-algebra commutativa con unità. Un carattere $\chi$ di $\mathcal{A}$ è determinato dai numeri $\chi(\pi(e_1))$ e $\chi(\pi(e_2))$. Questi numeri hanno valore assoluto $1$, poiché $\chi$ rispetta gli aggiunti (@thm:gelf-naimark). Quindi ottieni un'applicazione continua iniettiva dallo spazio compatto $\Delta(\mathcal{A})$ (@thm:gelf-compact-space) a $\mathbb{T}^2$, ed è un omeomorfismo su un insieme chiuso $X \subseteq \mathbb{T}^2$ (@thm:tcpt-homeomorphism). Per il @thm:gelf-naimark ogni funzione continua $f$ su $\mathbb{T}^2$, ristretta a $X$, corrisponde a un operatore $\pi(f) \in \mathcal{A}$. L'applicazione $f \mapsto \pi(f)$ rispetta somme, prodotti e coniugazione, $\|\pi(f)\| \leq \sup|f|$, e $\theta \mapsto e(m \cdot \theta)$ va in $\pi(m)$.

Se $f \geq 0$, allora $f = h^2$ con $h$ reale, e $\langle \pi(f)v, v \rangle = \|\pi(h)v\|^2 \geq 0$. Quindi per il @thm:rmk-riesz esiste una misura $\mu_v$ tale che
$$ \langle \pi(f)v, v \rangle = \int f \, d\mu_v \qquad \text{per ogni funzione continua } f \colon \mathbb{T}^2 \to \mathbb{C} . $$ {#eq:kazh-functional}
È l'unica con l'@eq:kazh-measure, poiché le combinazioni delle funzioni $e(m \cdot \theta)$ sono dense in $C(\mathbb{T}^2)$ (@thm:sw-complex). Inoltre, gli integrali delle funzioni continue determinano una misura di Borel finita su $\mathbb{T}^2$ (@thm:rmk-regular).

*Punto 1.* La prima formula è il caso $m = 0$. Sia $f_n(\theta)$ la media di $e(m \cdot \theta)$ sugli $n^2$ punti $m$ della scatola $\{ 0, \dots, n-1 \}^2$. Per la formula della somma geometrica, $f_n(\theta) \to 0$ per $\theta \neq 0$, e $f_n(0) = 1$. Inoltre $|f_n| \leq 1$. Sia $v_n = \pi(f_n)v$, la media dei vettori $\pi(m)v$ sulla scatola. Per l'@eq:kazh-functional e il @thm:mct-dominated
$$ \|v_n - v_k\|^2 = \int |f_n - f_k|^2 \, d\mu_v \to 0 , \qquad \|v_n\|^2 = \int |f_n|^2 \, d\mu_v \to \mu_v(\{ 0 \}) . $$
Quindi $v_n$ ha un limite $z$. Uno spostamento della scatola lungo $e_j$ cambia $n$ dei suoi punti, quindi $\|\pi(e_j)v_n - v_n\| \leq \frac2n\|v\|$, e $z$ è fisso. La proiezione $P$ commuta con tutti i $\pi(m)$, quindi $Pv_n = Pv$, e $z = Pz = Pv$.

*Punto 2.* Sia $f$ continua con $0 \leq f \leq 1$ e sia $B = \pi(f - \frac12)$. Allora $B$ è autoaggiunto e $\|B\| \leq \frac12$. Poiché $\|v\| = \|w\|$, la costante $\frac12$ si cancella, e
$$ \int f \, d\mu_v - \int f \, d\mu_w = \langle Bv, v \rangle - \langle Bw, w \rangle = \operatorname{Re}\langle B(v - w), v + w \rangle . $$
Il valore assoluto è al più $\frac12\|v - w\| \cdot \|v + w\| \leq \|v - w\|$. La funzione indicatrice di $E$ è limite di queste funzioni $f$ in $L^1(\mu_v + \mu_w)$ (@thm:rmk-cc-dense, con troncamento a $0$ e $1$).
:::

In una rappresentazione $\pi$ di $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ si ha per $g \in SL(2, \mathbb{Z})$
$$ \langle \pi(m)\pi(g)v, \pi(g)v \rangle = \langle \pi(g^{-1}m)v, v \rangle = \int e\big( m \cdot (g^{-1})^{\mathsf T}\theta \big) \, d\mu_v(\theta) , $$
e $(g^{-1})^{\mathsf T}\theta \in E$ significa $\theta \in g^{\mathsf T}E$. Quindi il gruppo trasforma la misura con le matrici trasposte:
$$ \mu_{\pi(g)v}(E) = \mu_v(g^{\mathsf T}E) . $$ {#eq:kazh-transpose}
Nota che $u^{\mathsf T} = l$ e $l^{\mathsf T} = u$. Se $v$ è quasi invariante, lo è anche $\mu_v$ rispetto a $u$ e $l$. Ma vicino a $0$ queste due matrici allontanano i punti del piano.

::: proof
(dimostrazione del @thm:kazh-relative) Supponi che una rappresentazione abbia un vettore unitario $v$ tale che ogni elemento di $S$ lo sposti di meno di $\varepsilon = \frac15$, e che $\mathbb{Z}^2$ non fissi nessun vettore $\neq 0$. Sia $\mu = \mu_v$. Allora $\mu(\mathbb{T}^2) = 1$ e $\mu(\{ 0 \}) = 0$.

*La maggior parte della misura è vicina a $0$.* Rappresenta i punti di $\mathbb{T}^2$ come $\theta = (x, y)$ con $x, y \in (-\frac12, \frac12]$. Per l'@eq:kazh-functional
$$ \int |e(x) - 1|^2 \, d\mu = \|\pi(e_1)v - v\|^2 < \varepsilon^2 . $$
Qui $|e(x) - 1|^2 = 4\sin^2\pi x \geq 2$ se $|x| \geq \frac14$. Quindi $\mu(|x| \geq \frac14) \leq \frac12\varepsilon^2$, e lo stesso vale per $y$. Sia $Q$ il quadrato $|x|, |y| < \frac14$. La misura del suo complementare è al più $\varepsilon^2$.

*Quattro settori.* Dividi il piano privato di $0$ in due settori doppi (@fig:kazh-torus):
$$ \begin{aligned} W_+ &= \{ x > 0,\ y \geq 0 \} \cup \{ x < 0,\ y \leq 0 \} , \\ W_- &= \{ x \leq 0,\ y > 0 \} \cup \{ x \geq 0,\ y < 0 \} . \end{aligned} $$
Sia $E_\pm = W_\pm \cap Q$. Su $Q$ le matrici $u$ e $l$ e le loro inverse hanno coordinate in valore assoluto minori di $\frac12$. Quindi qui possiamo calcolare nel piano. Per $(x, y) \in E_+$ con $x > 0$, $y \geq 0$ l'immagine $u(x, y) = (x + y, y)$ ha una prima coordinata maggiore della seconda, e $l(x, y) = (x, x + y)$ ha una seconda coordinata almeno grande quanto la prima. Tutte e due stanno in $W_+$, e l'altra metà di $E_+$ è l'immagine di questa con $-1$. Quindi $uE_+$ e $lE_+$ sono sottoinsiemi disgiunti di $W_+$. Sia $r_\pm$ la misura della parte di $W_\pm$ che sta fuori da $Q$. Allora
$$ \mu(uE_+) + \mu(lE_+) \leq \mu(E_+) + r_+ . $$
Per l'@eq:kazh-transpose $\mu(uE_+) = \mu_{\pi(l)v}(E_+)$, e questa è almeno $\mu(E_+) - \varepsilon$ per il @lem:kazh-measure. Lo stesso vale per $lE_+$. In tutto
$$ 2\mu(E_+) - 2\varepsilon \leq \mu(E_+) + r_+ , \qquad \text{quindi} \qquad \mu(E_+) \leq 2\varepsilon + r_+ . $$
Per $E_-$ usa $u^{-1}(x, y) = (x - y, y)$ e $l^{-1}(x, y) = (x, y - x)$. Per $x \leq 0$, $y > 0$ la prima immagine ha $|x - y| \geq |y|$, e la seconda ha $|y - x| > |x|$. Quindi le immagini sono sottoinsiemi disgiunti di $W_-$, e $\mu(E_-) \leq 2\varepsilon + r_-$.

*La contraddizione.* Il toro privato di $0$ è l'unione di $E_+$, $E_-$ e del complementare di $Q$, e $r_+ + r_- \leq \varepsilon^2$. Quindi
$$ 1 = \mu(\mathbb{T}^2 \setminus \{ 0 \}) \leq (2\varepsilon + r_+) + (2\varepsilon + r_-) + \varepsilon^2 \leq 4\varepsilon + 2\varepsilon^2 . $$
Ma per $\varepsilon = \frac15$ il secondo membro vale $0.88$.
:::

::: figure fig:kazh-torus {fig=g17-kazh-torus width=1.0}
A sinistra: i due settori doppi nel quadrato $Q$. Al centro: le immagini di $E_+$ con $u$ e $l$ sono disgiunte e restano in $W_+$. A destra: le immagini di $E_-$ con $u^{-1}$ e $l^{-1}$ sono disgiunte e restano in $W_-$. Il quadrato tratteggiato ha lato $1$.
:::

L'@exr:kazh-explicit migliora il numero $\frac15$ e lo porta a $\sin 15^\circ = 0.2588$.

## Tre copie

La *matrice elementare* $e_{ij}$ con $i \neq j$ ha l'elemento $1$ sulla diagonale e in posizione $(i, j)$, e $0$ altrove. La potenza $e_{ij}^k$ ha l'elemento $k$ in questa posizione.

Per ogni colonna $j$, le due matrici $e_{ij}$ con $i \neq j$ generano un gruppo $N_j \cong \mathbb{Z}^2$. Le matrici di $SL(3, \mathbb{Z})$ che cambiano solo le altre due coordinate formano un gruppo $H_j \cong SL(2, \mathbb{Z})$. Per $j = 3$ i prodotti sono
$$ \begin{pmatrix} g & m \\ 0 & 1 \end{pmatrix} \begin{pmatrix} g' & m' \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} gg' & m + gm' \\ 0 & 1 \end{pmatrix} . $$
Quindi $N_3H_3 \cong \mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$, e $e_{13}, e_{23}, e_{12}, e_{21}$ corrispondono a $e_1, e_2, u, l$. Con un altro ordine delle coordinate otteniamo lo stesso per le colonne $1$ e $2$ (@fig:kazh-matrices). Ogni matrice elementare sta in un gruppo $N_j$, e i generatori delle tre copie sono le sei matrici elementari.

::: figure fig:kazh-matrices {fig=g17-kazh-matrices width=0.95}
Le tre copie di $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ in $SL(3, \mathbb{Z})$. Le posizioni più scure nella colonna $j$ sono quelle di $N_j$, le più chiare sono quelle di $H_j$.
:::

::: definition def:kazh-bounded-generation (Generazione limitata)
Un gruppo $G$ ha la **generazione limitata** se esistono sottogruppi ciclici $C_1, \dots, C_k$ di $G$, non necessariamente distinti, tali che $G = C_1C_2 \cdots C_k$.
:::

Per esempio $\mathbb{Z}^n$ ha questa proprietà. Il gruppo libero $F_2$ e $SL(2, \mathbb{Z})$ non ce l'hanno [@bekka2008, Sezione 4.1]. Per matrici di dimensione maggiore esiste un teorema di Carter e Keller, che enunciamo senza dimostrazione.

::: theorem thm:kazh-carter-keller (Carter e Keller, enunciato)
Ogni matrice di $SL(3, \mathbb{Z})$ è un prodotto di al più $48$ potenze $e_{ij}^k$ di matrici elementari.
:::

Una dimostrazione con questo numero è in [@bekka2008, Teorema 4.1.3]. L'algoritmo di Euclide non lo dà, poiché il numero dei suoi passi non è limitato.

::: theorem thm:kazh-sl3 (SL(3, Z) ha la proprietà (T))
Sia $S$ l'insieme delle sei matrici elementari. Allora $(S, \frac{1}{480})$ è una coppia di Kazhdan di $SL(3, \mathbb{Z})$.
:::

::: proof
Sia $\pi$ una rappresentazione unitaria con un vettore unitario $v$ che ogni $e_{ij}$ sposta di meno di $\frac{1}{480}$. Scegli $\delta < \frac{1}{96}$ tale che tutte spostino $v$ di al più $\delta \cdot \frac15$. Restringi $\pi$ a $N_jH_j$. Per il @thm:kazh-relative e il @lem:kazh-near per la coppia $(N_jH_j, N_j)$, ogni elemento di $N_j$ sposta $v$ di al più $2\delta$. Quindi per ogni $i \neq j$ e per *ogni* $k \in \mathbb{Z}$
$$ \| \pi(e_{ij}^k)v - v \| \leq 2\delta < \frac{1}{48} . $$
Poiché $\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$, ogni $g \in SL(3, \mathbb{Z})$ sposta $v$ di al più $96\delta < 1$ (@thm:kazh-carter-keller). Quindi $\pi$ ha un vettore fisso $\neq 0$ per il @cor:kazh-bounded.
:::

Questo è il metodo di Shalom. Il numero $\frac{1}{480} = 0.0021$ è lontano dal valore vero: una dimostrazione al calcolatore dà $0.3001$ per le stesse sei matrici [@kalubanowak2018].

::: check chk:kazh-sl3
1. Quale misura $\mu_v$ corrisponde a un vettore $v$ fissato da $\mathbb{Z}^2$? E a un autovettore con $\pi(m)v = e(m \cdot \theta_0)v$?
2. In che punto la dimostrazione del @thm:kazh-relative non vale più se togli $l$?
3. Scrivi la matrice $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ come prodotto di $u$ e $l$. In quale settore doppio manda $E_+$?
:::
