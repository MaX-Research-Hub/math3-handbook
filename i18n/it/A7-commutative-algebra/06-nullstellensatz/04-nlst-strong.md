---
title: Il Nullstellensatz forte
source: content/A7-commutative-algebra/06-nullstellensatz/04-nlst-strong.md
source_hash: "72a41f22"
translator: agent
reviewed_by: ""
---

Quali polinomi si annullano su $V(J)$? Come in A4, $I(X)$ è l'ideale dei polinomi che si annullano in ogni punto di $X \subseteq k^n$. In questa sezione $P = k[x_1, \dots, x_n]$, e $V(J)$ è un insieme di punti di $k^n$, non di primi.

Se $f^N \in J$ per un certo $N \geq 1$, allora $f(a)^N = 0$ in ogni $a \in V(J)$, quindi $f(a) = 0$. Dunque
$$ \operatorname{rad}(J) \subseteq I(V(J)) $$ {#eq:nlst-easy-inclusion}
su ogni campo. Per esempio, sia $J = (x^2 + y^2 - 1, y - 1)$, una circonferenza e una retta tangente. Allora
$$ x^2 = (x^2 + y^2 - 1) - (y + 1)(y - 1) \in J , $$
quindi $x \in \operatorname{rad}(J)$. La retta e la circonferenza si incontrano solo in $(0, 1)$, dove $x$ si annulla. Ma $x \notin J$, poiché $J = (x^2, y - 1)$. Il contatto doppio tra la retta e la circonferenza è registrato in $J$ e si perde in $V(J)$.

## Una variabile in più

Per decidere se $f$ appartiene a $\operatorname{rad}(J)$, c'è un metodo dovuto a Rabinowitsch [@rabinowitsch1930]. Si aggiunge una nuova variabile $t$ e l'equazione $tf = 1$. In un punto $a \in V(J)$ con $f(a) \neq 0$ questa equazione ha la soluzione $t = 1/f(a)$. Se $f$ si annulla su $V(J)$, il sistema ingrandito non ha soluzioni. Il passaggio da $J$ all'ideale $(J, 1 - tf)$ di $P[t]$ è il **trucco di Rabinowitsch**.

::: lemma lem:nlst-rabinowitsch (Appartenenza al radicale)
Siano $k$ un campo qualsiasi, $J$ un ideale di $P$ e $f \in P$. Allora $f \in \operatorname{rad}(J)$ esattamente quando $1$ appartiene all'ideale $(J, 1 - tf)$ di $P[t]$.
:::

::: proof
Se $f^N \in J$, allora
$$ 1 = t^N f^N + (1 - t^N f^N) , $$
e $1 - tf$ divide $1 - (tf)^N$. Quindi $1 \in (J, 1 - tf)$.

Viceversa, sia $1 = \sum_i g_i f_i + h\,(1 - tf)$ con $f_i \in J$ e $g_i, h \in P[t]$. Se $f = 0$, allora $f \in \operatorname{rad}(J)$. Sia dunque $f \neq 0$. Sostituiamo $t = 1/f$, il che è un omomorfismo da $P[t]$ a $P[1/f] \subseteq k(x_1, \dots, x_n)$. L'ultimo termine diventa $0$, e
$$ 1 = \sum_i g_i(x_1, \dots, x_n, 1/f)\, f_i . $$
Sia $N$ almeno il grado in $t$ di ogni $g_i$. Moltiplicando per $f^N$ si eliminano i denominatori. Quindi $f^N = \sum_i G_i f_i$ con $G_i = f^N g_i(x_1, \dots, x_n, 1/f) \in P$, e $f^N \in J$.
:::

::: lean lem:nlst-rabinowitsch
:::

In termini algebrici la superficie $tf = 1$ della @fig:nlst-rabinowitsch è l'isomorfismo $P[t]/(1 - tf) \cong P[1/f]$ della @prop:lclz-away-quotient.

::: figure fig:nlst-rabinowitsch {fig=a7-nlst-rabinowitsch width=0.75}
Il trucco di Rabinowitsch per $f = x$ sul piano con coordinate $x$ e $y$. Sopra ogni punto con $f \neq 0$ c'è un punto della superficie $t f = 1$, all'altezza $t = 1/f$. La superficie non ha punti sopra la retta $f = 0$, e sale o scende senza limite quando ci si avvicina a questa retta.
:::

## Il teorema

::: theorem thm:nlst-strong (Nullstellensatz forte)
Sia $k$ un campo algebricamente chiuso e $J$ un ideale di $P = k[x_1, \dots, x_n]$. Allora
$$ I(V(J)) = \operatorname{rad}(J) . $$
In altre parole, se $f$ si annulla in ogni zero comune di $J$, allora $f^N \in J$ per un certo $N \geq 1$.
:::

::: proof
Un'inclusione è l'@eq:nlst-easy-inclusion. Sia $f \in I(V(J))$. Supponiamo che $(a, c) \in k^n \times k$ sia uno zero dell'ideale $(J, 1 - tf)$ di $P[t]$. Allora $a \in V(J)$, quindi $f(a) = 0$, e $1 - c f(a) = 1 \neq 0$, una contraddizione. Quindi questo ideale non ha zeri in $k^{n+1}$. Per il punto 2 del @thm:nlst-weak contiene $1$. Per il @lem:nlst-rabinowitsch, $f \in \operatorname{rad}(J)$.
:::

::: lean thm:nlst-strong
:::

Il teorema non vale su $\mathbb{R}$, per esempio per $J = (x^2 + y^2 + 1)$, dove $V(J) = \emptyset$. Per ogni campo $k$ vale in una forma modificata. Se $f \in P$ si annulla in ogni zero di $J$ in $\overline{k}^n$, allora $f \in \operatorname{rad}(J)$. La dimostrazione è la stessa, con il punto 2 del @cor:nlst-any-field al posto del @thm:nlst-weak.

Per il @cor:prsp-radical-primes, $\operatorname{rad}(J)$ è l'intersezione di tutti i primi che contengono $J$. Qui bastano gli ideali massimali $\mathfrak{m}_a$ con $a \in V(J)$.

## Ideali e varietà

::: proposition prop:nlst-varieties (Ideali radicali e varietà affini)
Sia $k$ un campo algebricamente chiuso e $P = k[x_1, \dots, x_n]$. Le applicazioni $X \mapsto I(X)$ e $J \mapsto V(J)$ sono biiezioni, una inversa dell'altra, tra le varietà affini $X \subseteq k^n$ e gli ideali radicali $J$ di $P$. Invertono le inclusioni. Con queste biiezioni:

1. le varietà irriducibili corrispondono agli ideali primi;
2. i punti corrispondono agli ideali massimali.
:::

::: proof
Sia $X = V(S)$. Allora $S \subseteq I(X)$, quindi $V(I(X)) \subseteq V(S) = X$, e $X \subseteq V(I(X))$ vale per definizione. L'ideale $I(X)$ è radicale, poiché $f(a)^N = 0$ implica $f(a) = 0$ in $k$. Se $J$ è un ideale radicale, allora $I(V(J)) = \operatorname{rad}(J) = J$ per il @thm:nlst-strong. Quindi le applicazioni sono inverse l'una dell'altra. Entrambe invertono le inclusioni, per definizione.

1. Sia $X$ irriducibile. Allora $X \neq \emptyset$, quindi $1 \notin I(X)$. Sia $fg \in I(X)$. Allora $X$ è l'unione delle varietà $X \cap V(f)$ e $X \cap V(g)$, quindi una di esse è $X$. Quindi $f \in I(X)$ oppure $g \in I(X)$, e $I(X)$ è primo. Viceversa, sia $I(X)$ primo. Allora $X \neq \emptyset$. Supponiamo che $X = W_1 \cup W_2$ con varietà $W_1, W_2 \neq X$. Allora $I(W_i) \neq I(X)$, quindi esiste $f_i \in I(W_i)$ fuori da $I(X)$. Il prodotto $f_1 f_2$ si annulla su $W_1$ e su $W_2$, quindi $f_1 f_2 \in I(X)$, il che contraddice il fatto che $I(X)$ sia primo.
2. Questo è il punto 1 del @thm:nlst-weak. Un ideale massimale è primo, quindi è radicale.
:::

::: lean prop:nlst-varieties
:::

Su ogni campo, $X \mapsto I(X)$ è iniettiva, e $X$ è irriducibile esattamente quando $I(X)$ è primo, con lo stesso ragionamento. La @fig:nlst-dictionary mostra quattro voci di questo dizionario.

::: figure fig:nlst-dictionary {fig=a7-nlst-dictionary width=0.85}
Quattro ideali radicali di $k[x, y]$ e le loro varietà, per $k$ algebricamente chiuso. A sinistra gli ideali crescono dal basso verso l'alto. A destra le varietà si restringono dal piano all'insieme vuoto. I primi tre ideali sono primi e le loro varietà sono irriducibili. Il terzo è massimale, e la sua varietà è un punto.
:::

A4 scriveva ogni varietà come unione finita di varietà irriducibili (@prop:noeth-components). Per $X = V(J)$ la proposizione fa corrispondere alle sue componenti i primi minimali sopra $J$, i primi isolati della @prop:pdec-isolated-minimal, e $\operatorname{rad}(J)$ è la loro intersezione. Questo è coerente con il @cor:prsp-minimal-components. Un primo immerso di $J$ (@def:pdec-embedded-prime) non corrisponde a nessuna componente.

## L'anello delle coordinate

::: definition def:nlst-coordinate-ring (Anello delle coordinate)
Siano $k$ un campo e $X \subseteq k^n$ una varietà affine. L'**anello delle coordinate** di $X$ è
$$ k[X] = k[x_1, \dots, x_n]/I(X) . $$
:::

::: lean def:nlst-coordinate-ring
:::

Due polinomi hanno la stessa classe in $k[X]$ esattamente quando assumono gli stessi valori su $X$. Quindi $k[X]$ è l'anello delle funzioni $X \to k$ date da polinomi. Le classi di $x_1, \dots, x_n$ sono le funzioni coordinate, e lo generano. L'anello $k[X]$ è un'algebra affine ridotta, ed è un dominio esattamente quando $X$ è irriducibile.

Ora sia $k$ algebricamente chiuso. Ogni algebra affine ridotta $A$ è un anello delle coordinate. Infatti $A \cong P/J$ con $J$ radicale, e $J = I(V(J))$, quindi $A \cong k[V(J)]$. Gli ideali massimali di $k[X]$ sono le immagini degli ideali massimali $\mathfrak{m}_a \supseteq I(X)$, cioè degli $\mathfrak{m}_a$ con $a \in X$. Quindi i punti di $X$ sono gli ideali massimali di $k[X]$.

::: example ex:nlst-coordinate-rings
Sia $k$ algebricamente chiuso.

1. La parabola $y = x^2$ ha anello delle coordinate $k[x, y]/(y - x^2) \cong k[x]$, lo stesso di una retta.
2. L'iperbole $xy = 1$ ha anello delle coordinate $k[x, y]/(xy - 1) \cong k[x, 1/x]$. Non è isomorfo a $k[x]$ come $k$-algebra, poiché ha elementi invertibili che non sono costanti.
3. La cuspide $y^2 = x^3$ ha anello delle coordinate $k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$, per l'@exr:intx-cusp-curve. È un dominio, quindi la cuspide è irriducibile.
4. I due assi $xy = 0$ hanno anello delle coordinate $k[x, y]/(xy)$, che non è un dominio.

In ogni caso l'ideale è generato da un polinomio senza fattori ripetuti. Nel dominio a fattorizzazione unica $k[x, y]$ un tale ideale è radicale, quindi è $I(X)$ per il Nullstellensatz forte.
:::

Un omomorfismo $\varphi : k[Y] \to k[X]$ di $k$-algebre dà un'applicazione $X \to Y$ nella direzione opposta, $\mathfrak{n} \mapsto \varphi^{-1}(\mathfrak{n})$, per il punto 2 della @prop:nlst-residue-fields. Se $Y \subseteq k^r$ e $\varphi$ manda la classe di $y_j$ in $p_j$, è l'applicazione $a \mapsto (p_1(a), \dots, p_r(a))$. La sezione seguente usa questo fatto per $Y = k^r$.

::: check chk:nlst-strong
1. Trova $I(V(J))$ per $J = (x^2 y^3)$ in $\mathbb{C}[x, y]$.
2. Usa l'identità $1 = t^2 x^2 + (1 + tx)(1 - tx)$ per mostrare che $x$ appartiene al radicale di $J = (x^2 + y^2 - 1, y - 1)$. Da dove viene l'esponente $2$ in $x^2 \in J$?
3. Sia $k$ algebricamente chiuso, e siano $f, g \in k[x, y]$ irriducibili con $V(f) = V(g)$. Dimostra che $g = cf$ per una costante $c \neq 0$.
:::
