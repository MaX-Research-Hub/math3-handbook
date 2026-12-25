---
title: Categorie chiuse
source: content/F6-category-theory/10-monoidal-closed/06-mcc-closed.md
source_hash: "65b5a690"
translator: agent
reviewed_by: ""
---

In $\mathsf{Set}$ un'applicazione $X \times A \to B$ è la stessa cosa di un'applicazione $X \to B^A$ (@prop:adj-exponential). Questa sezione chiede la stessa proprietà in una categoria monoidale: il funtore $- \otimes A$ deve avere un aggiunto destro.

## L'Hom interno

::: definition def:mcc-closed (Categoria monoidale chiusa)
Una categoria monoidale $\mathcal{C}$ è una **categoria monoidale chiusa** quando per ogni oggetto $A$ il funtore $- \otimes A \colon \mathcal{C} \to \mathcal{C}$ ha un aggiunto destro $[A, -]$. Esistono quindi biiezioni
$$ \mathcal{C}(X \otimes A, Y) \cong \mathcal{C}(X, [A, Y]) , $$ {#eq:mcc-closed}
naturali in $X$ e $Y$. L'oggetto $[A, Y]$ è l'**Hom interno** di $A$ e $Y$. La counità dell'aggiunzione è la valutazione $\operatorname{ev} \colon [A, Y] \otimes A \to Y$.
:::

::: lean def:mcc-closed
:::

Per il @thm:adj-unique l'aggiunto destro è unico a meno di un unico isomorfismo, quindi essere chiusa è una proprietà di una categoria monoidale. Per un morfismo $u \colon A' \to A$, la trasposta di $\operatorname{ev} \circ (1_{[A, Y]} \otimes u) \colon [A, Y] \otimes A' \to Y$ è un morfismo $[A, Y] \to [A', Y]$. Quindi l'Hom interno è un funtore $\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{C}$, come il funtore Hom. Mathlib chiede invece un aggiunto destro di $A \otimes -$. In una categoria monoidale simmetrica l'intreccio trasforma una forma nell'altra.

::: theorem thm:mcc-vect-closed (Gli spazi vettoriali sono chiusi)
Sia $K$ un campo. La categoria monoidale $(\mathsf{Vect}_K, \otimes, K)$ è chiusa, con $[V, W] = \operatorname{Hom}(V, W)$, lo spazio delle applicazioni lineari, e con $\operatorname{ev}(f \otimes v) = f(v)$.
:::

::: proof
Per la proprietà universale del prodotto tensoriale (@thm:tp-universal), le applicazioni lineari $U \otimes V \to W$ corrispondono alle applicazioni bilineari $\beta \colon U \times V \to W$, tramite $h \mapsto (u, v) \mapsto h(u \otimes v)$. Un'applicazione $\beta$ è bilineare esattamente quando ogni $\beta(u, -)$ è lineare e $u \mapsto \beta(u, -)$ è un'applicazione lineare $U \to \operatorname{Hom}(V, W)$. La biiezione composta è
$$ \varphi(h)(u)(v) = h(u \otimes v) . $$
Per le applicazioni lineari $a \colon U' \to U$ e $k \colon W \to W'$, sia $\varphi(k \circ h \circ (a \otimes 1_V))(u')(v)$ sia $(k \circ \varphi(h)(a(u')))(v)$ valgono $k(h(a(u') \otimes v))$. Questa è l'@eq:adj-natural, quindi $\varphi$ è un'aggiunzione. La sua counità è $\varphi^{-1}(1_{\operatorname{Hom}(V, W)})$, l'applicazione $f \otimes v \mapsto f(v)$.
:::

::: lean thm:mcc-vect-closed
:::

La stessa dimostrazione funziona per i gruppi abeliani con $\operatorname{Hom}(A, B)$ e per i moduli su un anello commutativo. La @fig:mcc-evaluation mostra la valutazione per $\mathbb{Q}^2$ come matrice.

::: figure fig:mcc-evaluation {fig=f6-mcc-evaluation width=0.95}
Il morfismo di valutazione di un oggetto esponenziale in $\mathsf{Set}$ e dell'Hom interno in $\mathsf{Vect}_{\mathbb{Q}}$. (a) L'applicazione $\operatorname{ev} \colon Z^Y \times Y \to Z$ con $Y = \{0, 1\}$ e $Z = \{0, 1\}$. Una riga è un'applicazione $g \colon Y \to Z$, scritta come la coppia $(g(0), g(1))$, e l'elemento nella colonna $y$ è $\operatorname{ev}(g, y) = g(y)$. (b) L'applicazione lineare $\operatorname{ev} \colon \operatorname{Hom}(\mathbb{Q}^2, \mathbb{Q}^2) \otimes \mathbb{Q}^2 \to \mathbb{Q}^2$ come matrice $2 \times 8$. Il vettore di base $E_{ij} \otimes e_k$ va in $e_i$ quando $j = k$ e in $0$ altrimenti, dove $E_{ij}$ è l'unità di matrice. Il programma verifica che $\operatorname{ev}(A \otimes v) = A v$ per tutte le matrici intere $A$ e i vettori $v$ con elementi da $-2$ a $2$. Verifica in $\mathsf{Set}$ che $f = \operatorname{ev} \circ (\hat{f} \times 1_Y)$ per tutte le $16$ applicazioni $f \colon Y \times Y \to Z$.
:::

Non ogni categoria monoidale è chiusa. In $(\mathsf{Set}, +, \varnothing)$ il funtore $- + A$ sarebbe un aggiunto sinistro, e un aggiunto sinistro conserva i colimiti (@thm:adj-preserves-limits), come l'oggetto iniziale. Ma $\varnothing + A \cong A$ non è iniziale quando $A$ non è vuoto.

Un insieme parzialmente ordinato con un elemento massimo $1$ e gli estremi inferiori $a \wedge b$ è una categoria monoidale, poiché in un insieme parzialmente ordinato tutti i diagrammi commutano. È chiusa quando per ogni $a$ e $b$ esiste un elemento $a \Rightarrow b$ tale che
$$ c \wedge a \le b \iff c \le (a \Rightarrow b) . $$
Se l'insieme parzialmente ordinato ha anche estremi superiori finiti, è un'algebra di Heyting. In un'algebra di Boole $a \Rightarrow b = \neg a \vee b$. Gli insiemi aperti di uno spazio formano un'algebra di Heyting, in cui $U \Rightarrow V$ è l'interno di $(X \setminus U) \cup V$.

## Categorie cartesiane chiuse

In $\mathsf{Set}$ e in un'algebra di Heyting il prodotto tensoriale è il prodotto. Questo caso ha un nome proprio.

::: definition def:mcc-cartesian-closed (Categoria cartesiana chiusa)
Una categoria $\mathcal{C}$ con prodotti finiti è una **categoria cartesiana chiusa** quando per ogni oggetto $A$ il funtore $- \times A$ ha un aggiunto destro. Il suo valore $B^A$ in un oggetto $B$ è l'**oggetto esponenziale**, e la counità è $\operatorname{ev} \colon B^A \times A \to B$. Esplicitamente, per ogni morfismo $f \colon X \times A \to B$ esiste esattamente un morfismo $\hat{f} \colon X \to B^A$ tale che
$$ \operatorname{ev} \circ (\hat{f} \times 1_A) = f . $$ {#eq:mcc-transpose}
:::

::: lean def:mcc-cartesian-closed
:::

La forma esplicita è duale della forma della freccia universale dell'aggiunzione (@thm:adj-universal-arrows). Quindi una categoria cartesiana chiusa è una categoria monoidale chiusa il cui prodotto tensoriale è il prodotto.

::: theorem thm:mcc-set-ccc (Gli insiemi sono cartesiani chiusi)
La categoria $\mathsf{Set}$ è cartesiana chiusa, con $B^A$ l'insieme di tutte le applicazioni $A \to B$ e $\operatorname{ev}(g, a) = g(a)$.
:::

::: proof
Il punto 1 della @prop:adj-exponential dà l'aggiunzione $- \times A \dashv (-)^A$ tramite $f \mapsto \hat{f}$, dove $\hat{f}(x)(a) = f(x, a)$. Per l'@eq:adj-transpose la sua counità è la trasposta di $1_{B^A}$, l'applicazione $(g, a) \mapsto g(a)$.
:::

::: lean thm:mcc-set-ccc
:::

L'@exr:mcc-prove-set-ccc verifica l'@eq:mcc-transpose sugli elementi. Un computer memorizza un'applicazione tra insiemi finiti come la tabella dei suoi valori, e l'algoritmo passa da una tabella all'altra.

::: algorithm alg:mcc-curry (Currificare e tornare indietro)
1. sia $f$ la tabella di un'applicazione $X \times Y \to Z$, con $f(x, y)$ nella posizione $x |Y| + y$
2. per ogni $x$ in $X$
3. | sia $\hat{f}(x)$ il codice $\sum_y f(x, y) |Z|^y$ dell'applicazione $y \mapsto f(x, y)$
4. restituisci $\hat{f}$; per l'inversa, elenca $\operatorname{ev}(g(x), y)$ per tutti gli $x$ e $y$
:::

::: lean alg:mcc-curry
:::

```go file=examples/F6/monoidal/monoidal.go region=curry
g := make([]int, nx)
for x := 0; x < nx; x++ {
    g[x] = Code(f[x*ny:(x+1)*ny], nz) // the map y ↦ f(x, y), as an element of Z^Y
}
```

Il codice è il numero $g(0) + g(1) |Z| + g(2) |Z|^2 + \dots$, quindi $Z^Y$ è l'insieme $\{0, \dots, |Z|^{|Y|} - 1\}$. I test verificano che `Curry` è inversa di `Uncurry` sulle $81$ applicazioni della @fig:mcc-curry.

La categoria $\mathsf{Cat}$ delle categorie piccole è cartesiana chiusa. L'esponenziale $\mathcal{B}^{\mathcal{A}}$ è la categoria di funtori $[\mathcal{A}, \mathcal{B}]$ (@def:fnt-functor-category), con $\operatorname{ev}(F, a) = F(a)$ (@exr:mcc-cat-ccc).

## Prefasci

I prefasci su una categoria piccola $\mathcal{C}$ (@def:yon-presheaf) sono il terzo esempio. I loro prodotti si calcolano in ogni oggetto (@thm:lim-pointwise). Supponiamo che un esponenziale $G^F$ esista. Per il lemma di Yoneda (@thm:yon-lemma) e l'aggiunzione,
$$ G^F(c) \cong \operatorname{Nat}(y(c), G^F) \cong \operatorname{Nat}(y(c) \times F, G) . $$
Quindi esiste un solo candidato.

::: theorem thm:mcc-presheaf-ccc (I prefasci sono cartesiani chiusi)
Sia $\mathcal{C}$ una categoria piccola. La categoria dei prefasci su $\mathcal{C}$ è cartesiana chiusa, con $G^F(c) = \operatorname{Nat}(y(c) \times F, G)$ e $\operatorname{ev}_c(\theta, s) = \theta_c(1_c, s)$. Un morfismo $u \colon c' \to c$ agisce su $G^F$ tramite $\theta \mapsto \theta \circ (y(u) \times 1_F)$.
:::

::: proof
Per $x \in X(c)$, sia $\tilde{x} \colon y(c) \to X$ la trasformazione naturale con $\tilde{x}_c(1_c) = x$ (@thm:yon-lemma). Per $h \colon X \times F \to G$, sia $\hat{h}_c(x) = h \circ (\tilde{x} \times 1_F)$. Per $g \colon X \to G^F$, sia $\check{g}_c(x, s) = g_c(x)_c(1_c, s)$. Le due applicazioni sono inverse l'una dell'altra, per il lemma di Yoneda, e $\check{g} = \operatorname{ev} \circ (g \times 1_F)$. L'@exr:mcc-prove-presheaf verifica i dettagli.
:::

::: lean thm:mcc-presheaf-ccc
:::

Per $\mathcal{C}$ con un oggetto e un morfismo, si ritrova $\mathsf{Set}$. Per un gruppo $H$ visto come categoria, un prefascio è un'azione destra $x \mapsto x h$ di $H$ su un insieme. La regola $h \cdot x = x h^{-1}$ la trasforma in un'azione sinistra, quindi i prefasci sono gli $H$-insiemi. L'esponenziale di due $H$-insiemi è l'insieme di tutte le applicazioni tra loro, e $h$ agisce su un'applicazione $f$ tramite $x \mapsto h f(h^{-1} x)$.

## Spazi

La categoria $\mathsf{Top}$ non è cartesiana chiusa. La dimostrazione usa l'applicazione quoziente $q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$ che contrae gli interi in un singolo punto $\ast$. È il coequalizzatore dell'inclusione $\mathbb{Z} \to \mathbb{R}$ e dell'applicazione costante $0$ (@ex:lim-coequalizers).

::: proposition prop:mcc-top-not-ccc (Gli spazi non sono cartesiani chiusi) {lean="none: the proof that the product of the quotient map with the identity of the rationals is not a quotient map builds an explicit open set that is a union of fibres, which is long"}
Il funtore $- \times \mathbb{Q} \colon \mathsf{Top} \to \mathsf{Top}$ non ha un aggiunto destro, poiché $q \times 1_{\mathbb{Q}}$ non è un'applicazione quoziente.
:::

::: proof
Un aggiunto sinistro conserva i coequalizzatori (@thm:adj-preserves-limits). Quindi se $- \times \mathbb{Q}$ avesse un aggiunto destro, $q \times 1$ sarebbe un coequalizzatore in $\mathsf{Top}$, e quindi un'applicazione quoziente per l'@ex:lim-coequalizers. Basta trovare un insieme aperto $U \subseteq \mathbb{R} \times \mathbb{Q}$ che sia un'unione di fibre di $q \times 1$ e la cui immagine non sia aperta. Sia $c_n = \sqrt{2} / (2 n)$ per $n \ge 1$, un numero irrazionale, e sia
$$ U_n = \{ (x, y) : |x - n| < 1/4 \text{ e } |x - n| < |y - c_n| \} , \qquad U = ((-\infty, 1/2) \times \mathbb{Q}) \cup \bigcup_{n \ge 1} U_n . $$
Ogni $(n, y)$ con $y$ razionale è in $U_n$, poiché $y \ne c_n$. Quindi $U$ contiene $\mathbb{Z} \times \mathbb{Q}$, e $U$ è un'unione di fibre. È aperto, poiché lo definiscono disuguaglianze strette.

L'immagine contiene $(\ast, 0)$. Se fosse aperta, conterrebbe un insieme $V \times ((-\delta, \delta) \cap \mathbb{Q})$ con $V$ aperto e $\ast \in V$. Allora $q^{-1}(V)$ è aperto e contiene ogni intero $n$, quindi contiene un intervallo $(n - \varepsilon_n, n + \varepsilon_n)$. Scegliamo $n$ con $c_n < \delta / 2$, e scegliamo un razionale $y$ con $|y - c_n|$ minore di $\varepsilon_n$, $1/4$ e $\delta / 2$. Poniamo $x = n + |y - c_n|$.

Allora $x \in q^{-1}(V)$ e $|y| < \delta$, quindi $(q(x), y)$ è nell'immagine. Ma $x$ non è un intero, quindi $(x, y)$ stesso deve stare in $U$. Non sta in $U_n$, poiché $|x - n| = |y - c_n|$. Non sta in $U_m$ per $m \ne n$, né in $(-\infty, 1/2) \times \mathbb{Q}$, poiché $x \in (n, n + 1/4)$. Questa contraddizione mostra che l'immagine non è aperta.
:::

La @fig:mcc-not-ccc disegna $U$ vicino a quattro interi.

::: figure fig:mcc-not-ccc {fig=f6-mcc-not-ccc width=0.95}
Il prodotto di un'applicazione quoziente con $\mathbb{Q}$ non è necessariamente un'applicazione quoziente, a grandi linee. (a) L'applicazione quoziente $q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$ che contrae gli interi in un singolo punto $\ast$. Lo spazio $\mathbb{R}/\mathbb{Z}$ è una somma wedge di circonferenze, una per ogni intervallo $[n, n + 1]$. (b) Un insieme aperto $U$ di $\mathbb{R} \times \mathbb{Q}$ che contiene $\mathbb{Z} \times \mathbb{Q}$, disegnato per $n = 1, 2, 3, 4$. Vicino a $\{n\} \times \mathbb{Q}$ l'insieme $U$ è la regione $|x - n| < |y - c_n|$ con $c_n = \sqrt{2}/(2n)$, stretta all'altezza irrazionale $c_n$. L'insieme $U$ è un'unione di fibre di $q \times 1$, ma la sua immagine non è aperta vicino a $(\ast, 0)$: ogni banda $|y| < \delta$ contiene punti $(x, y)$ con $|y - c_n| \le |x - n| < 1/4$, che sono fuori da $U$. Il programma verifica con aritmetica razionale esatta che $U$ contiene $\{n\} \times \mathbb{Q}$ a determinate altezze, e trova punti di questo tipo fuori da $U$ per $\delta = 1/2^k$ con $k$ fino a $6$.
:::

Alcuni spazi hanno comunque un esponenziale, per la legge esponenziale di G1.

::: proposition prop:mcc-exponential-law (Gli spazi localmente compatti sono esponenziabili)
Sia $A$ uno spazio di Hausdorff localmente compatto. Allora $- \times A \colon \mathsf{Top} \to \mathsf{Top}$ ha l'aggiunto destro $C(A, -)$, con la topologia compatto-aperta, e la sua counità è l'applicazione di valutazione.
:::

::: proof
Questo è il punto 2 della @prop:adj-exponential, che si basa sul @thm:fsp-exponential-law. La counità manda $(g, a)$ in $g(a)$, ed è continua per il @thm:fsp-evaluation.
:::

::: lean prop:mcc-exponential-law
:::

Per ottenere una categoria cartesiana chiusa di spazi, i topologi sostituiscono $\mathsf{Top}$ con gli spazi compattamente generati dell'@exr:lim-compactly-generated, con un prodotto modificato.

## I prodotti si distribuiscono sulle somme

::: proposition prop:mcc-distributive (Distributività)
Sia $\mathcal{C}$ una categoria cartesiana chiusa con coprodotti finiti. Allora il morfismo $(A \times C) + (B \times C) \to (A + B) \times C$ dato da $i_1 \times 1_C$ e $i_2 \times 1_C$ è un isomorfismo, e $0 \times C$ è un oggetto iniziale.
:::

::: proof
Il funtore $- \times C$ è un aggiunto sinistro, quindi conserva i coprodotti e gli oggetti iniziali (@thm:adj-preserves-limits). Quindi $(A + B) \times C$ con $i_1 \times 1_C$ e $i_2 \times 1_C$ è un coprodotto di $A \times C$ e $B \times C$. Il morfismo dell'enunciato confronta due coprodotti, quindi è un isomorfismo.
:::

::: lean prop:mcc-distributive
:::

In una categoria con un oggetto nullo $0$, l'oggetto terminale è $0$, quindi $C \cong 0 \times C$, e $0 \times C$ sarebbe iniziale. Quindi $\mathsf{Vect}_K$, $\mathsf{Ab}$ e $\mathsf{Grp}$ non sono cartesiane chiuse. Gli spazi vettoriali sono chiusi per $\otimes$, ma non per il prodotto $\oplus$.

::: check chk:mcc-closed
1. Sia $h \colon K^2 \otimes K^2 \to K$ l'applicazione lineare con $h(u \otimes v) = u_1 v_1 + u_2 v_2$. Trova la sua trasposta $\varphi(h) \colon K^2 \to \operatorname{Hom}(K^2, K)$.
2. Sia $f \colon \{0, 1, 2\} \times \{0, 1\} \to \{0, 1, 2\}$ definita da $f(x, a) = x + a \bmod 3$. Scrivi $\hat{f}(x)$ come una coppia per ogni $x$.
3. Nell'algebra di Heyting degli insiemi aperti di $\mathbb{R}$, trova $U \Rightarrow \varnothing$ per $U = (0, \infty)$, e verifica che $U \cup (U \Rightarrow \varnothing) \ne \mathbb{R}$.
:::
