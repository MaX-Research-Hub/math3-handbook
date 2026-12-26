---
title: La fedele piattezza
source: content/A7-commutative-algebra/12-flatness/05-flt-faithful.md
source_hash: "db1dbbb2"
translator: agent
reviewed_by: ""
---

L'applicazione $\mathbb{Z} \to \mathbb{Q}$ è piatta, ma con il prodotto tensoriale per $\mathbb{Q}$ si perde molto: $\mathbb{Z}/n \otimes \mathbb{Q} = 0$ per ogni $n \ge 1$. Sugli spettri, $\operatorname{Spec} \mathbb{Q}$ è un solo punto, che va in $(0)$, e si perdono tutti i punti chiusi di $\operatorname{Spec} \mathbb{Z}$ (@fig:flt-faithful). In questa sezione vediamo che le due perdite sono la stessa cosa.

::: figure fig:flt-faithful {fig=a7-flt-faithful width=0.9}
L'applicazione $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$. Il punto $(0)$ va nel punto generico $(0)$, disegnato come punto pieno. I punti chiusi $(2), (3), (5), \dots$, disegnati vuoti, non sono nell'immagine.
:::

## Cambiare l'anello

Sia $\varphi : A \to B$ un omomorfismo di anelli, $X$ un $B$-modulo e $M$ un $A$-modulo. Allora
$$ X \otimes_B (B \otimes_A M) \cong X \otimes_A M, \qquad x \otimes (b \otimes m) \mapsto xb \otimes m , $$ {#eq:flt-cancel}
con inversa $x \otimes m \mapsto x \otimes (1 \otimes m)$. Allo stesso modo $(N \otimes_A B) \otimes_B X \cong N \otimes_A X$ per un $A$-modulo $N$. Entrambi gli isomorfismi sono compatibili con le applicazioni tra $X$, $M$ e $N$. Un omomorfismo $\varphi : A \to B$ di anelli locali è locale quando $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$, come nella @sec:kpit-fibres.

::: proposition prop:flt-base-change (Piattezza e cambiamento di base)
Sia $\varphi : A \to B$ un omomorfismo di anelli.

1. Se $M$ è un $A$-modulo piatto, allora $B \otimes_A M$ è un $B$-modulo piatto. Quindi se $A \to C$ è un omomorfismo di anelli piatto, allora $B \to B \otimes_A C$ è piatto.
2. Se $\varphi$ è piatto e $X$ è un $B$-modulo piatto, allora $X$ è un $A$-modulo piatto. Quindi una composizione di omomorfismi di anelli piatti è piatta.
3. Se $\varphi$ è piatto, $\mathfrak{q}$ è un primo di $B$ e $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$, allora l'omomorfismo locale $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ è piatto.
:::

::: proof
1. Sia $X' \to X$ un'iniezione di $B$-moduli. Per l'@eq:flt-cancel, prendendo il prodotto tensoriale con $B \otimes_A M$ su $B$ si ottiene $X' \otimes_A M \to X \otimes_A M$, che è iniettiva.
2. Sia $N' \to N$ un'iniezione di $A$-moduli. Allora $N' \otimes_A B \to N \otimes_A B$ è un'iniezione di $B$-moduli, e prendendo il prodotto tensoriale con $X$ su $B$ si ottiene l'applicazione iniettiva $N' \otimes_A X \to N \otimes_A X$.
3. La localizzazione $B \to B_{\mathfrak{q}}$ è piatta, quindi $B_{\mathfrak{q}}$ è un $A$-modulo piatto per il punto 2. Per il punto 1, $A_{\mathfrak{p}} \otimes_A B_{\mathfrak{q}}$ è piatto su $A_{\mathfrak{p}}$. È $B_{\mathfrak{q}}$ localizzato nell'immagine di $A \setminus \mathfrak{p}$, i cui elementi sono già invertibili in $B_{\mathfrak{q}}$, quindi è $B_{\mathfrak{q}}$.
:::

::: lean prop:flt-base-change
:::

## Moduli fedelmente piatti

::: definition def:flt-faithfully-flat (Modulo fedelmente piatto)
Un $A$-modulo $M$ è un **modulo fedelmente piatto** quando è piatto e $N \otimes_A M \neq 0$ per ogni $A$-modulo $N \ne 0$. Un omomorfismo di anelli $A \to B$ è fedelmente piatto quando $B$ è un $A$-modulo fedelmente piatto.
:::

::: lean def:flt-faithfully-flat
:::

Un modulo libero $A^{(J)}$ con $J \ne \emptyset$ è fedelmente piatto, poiché $N \otimes_A A^{(J)} \cong N^{(J)}$. Quindi $A \to A[x]$ è fedelmente piatto. Il modulo nullo è piatto su ogni anello, ed è fedelmente piatto solo sull'anello nullo.

::: proposition prop:flt-faithful-module (Criteri di fedele piattezza)
Per un $A$-modulo piatto $M$ le condizioni seguenti sono equivalenti.

1. $M$ è fedelmente piatto.
2. $\mathfrak{m}M \neq M$ per ogni ideale massimale $\mathfrak{m}$ di $A$.
3. Una successione $N' \xrightarrow{f} N \xrightarrow{g} N''$ di $A$-moduli è esatta in $N$ ogni volta che $N' \otimes_A M \to N \otimes_A M \to N'' \otimes_A M$ è esatta.
:::

::: proof
*1 implica 2.* $M/\mathfrak{m}M \cong A/\mathfrak{m} \otimes_A M \ne 0$.

*2 implica 1.* Sia $n \neq 0$ un elemento di $N$, e sia $I \neq A$ l'ideale di tutti gli $a$ con $an = 0$. Allora $A/I \cong An \subseteq N$. Scegliamo un ideale massimale $\mathfrak{m} \supseteq I$. Allora $IM \subseteq \mathfrak{m}M \ne M$, quindi $An \otimes_A M \cong M/IM \neq 0$. Poiché $M$ è piatto, questo modulo si immerge in $N \otimes_A M$.

*1 implica 3.* Poiché $M$ è piatto, il prodotto tensoriale con $M$ conserva nuclei, immagini e quozienti. L'immagine $H$ di $gf$ soddisfa $H \otimes_A M \cong \operatorname{im}(gf \otimes 1) = 0$, quindi $H = 0$ e $\operatorname{im} f \subseteq \ker g$. Allora $(\ker g/\operatorname{im} f) \otimes_A M \cong \ker(g \otimes 1)/\operatorname{im}(f \otimes 1) = 0$, quindi $\ker g = \operatorname{im} f$.

*3 implica 1.* Se $N \otimes_A M = 0$, allora $0 \to N \to 0$ diventa esatta dopo il prodotto tensoriale con $M$. Quindi è esatta, e $N = 0$.
:::

::: lean prop:flt-faithful-module
:::

Per gli omomorfismi di anelli, la fedele piattezza è una proprietà dell'applicazione tra spettri.

::: theorem thm:flt-faithful (Omomorfismi di anelli fedelmente piatti)
Per un omomorfismo di anelli piatto $\varphi : A \to B$ le condizioni seguenti sono equivalenti.

1. $\varphi$ è fedelmente piatto.
2. $\mathfrak{m}B \ne B$ per ogni ideale massimale $\mathfrak{m}$ di $A$.
3. $\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$ è suriettiva.
:::

::: proof
I punti 1 e 2 sono equivalenti per la @prop:flt-faithful-module.

*1 implica 3.* Sia $\mathfrak{p}$ un primo di $A$. Poiché $k(\mathfrak{p}) \neq 0$, l'anello $B \otimes_A k(\mathfrak{p})$ non è nullo, quindi ha un ideale primo. Per il @thm:lclz-fibre questo dà un primo di $B$ sopra $\mathfrak{p}$.

*3 implica 2.* Sia $\mathfrak{q}$ un primo di $B$ sopra $\mathfrak{m}$. Allora $\mathfrak{m}B \subseteq \mathfrak{q} \neq B$.
:::

::: lean thm:flt-faithful
:::

::: corollary cor:flt-local-faithful (Omomorfismi locali piatti)
Un omomorfismo locale piatto $A \to B$ di anelli locali è fedelmente piatto, quindi $\operatorname{Spec} B \to \operatorname{Spec} A$ è suriettiva.
:::

::: proof
Siano $\mathfrak{m}$ e $\mathfrak{n}$ gli ideali massimali. Allora $\mathfrak{m}B \subseteq \mathfrak{n} \neq B$, e $\mathfrak{m}$ è l'unico ideale massimale di $A$. Quindi vale il punto 2 del @thm:flt-faithful.
:::

::: lean cor:flt-local-faithful
:::

Dal corollario ricaveremo il going down. Il suo viceversa è nell'@exr:flt-local-faithful.

::: example ex:flt-faithful (Omomorfismi da $\mathbb{Z}$)
1. $\mathbb{Z} \to \mathbb{Q}$ è piatto, e $p\mathbb{Q} = \mathbb{Q}$ per ogni primo $p$. Quindi non è fedelmente piatto, come mostra la @fig:flt-faithful.
2. $\mathbb{Z} \to \mathbb{Z}[\frac12] \times \mathbb{Z}[\frac13]$ è piatto. L'immagine dello spettro è $D(2) \cup D(3) = \operatorname{Spec}\mathbb{Z}$, quindi è fedelmente piatto. Nessuno dei due fattori $\mathbb{Z}[\frac12]$ e $\mathbb{Z}[\frac13]$ da solo lo è.
3. $\mathbb{Z} \to \mathbb{Z}[i]$ è fedelmente piatto, poiché $\mathbb{Z}[i]$ è libero di rango $2$. Quindi sopra ogni primo $p$ c'è un primo di $\mathbb{Z}[i]$, che in questo caso è il @thm:intx-lying-over.
4. $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}/2$ è suriettiva sugli spettri ma non è fedelmente piatto, perché non è piatto. Il teorema riguarda solo gli omomorfismi piatti.
:::

Un omomorfismo fedelmente piatto non perde nulla. Se $\varphi : A \to B$ è fedelmente piatto e $N$ è un $A$-modulo, allora $N \to N \otimes_A B$, $n \mapsto n \otimes 1$, è iniettiva. Per la @prop:flt-faithful-module basta verificare questo dopo il prodotto tensoriale con $B$. L'applicazione $n \otimes b \mapsto n \otimes 1 \otimes b$ ha l'inversa sinistra $n \otimes c \otimes b \mapsto n \otimes cb$, quindi è iniettiva. Per $N = A/I$ questo dice che
$$ \varphi^{-1}(IB) = I \quad \text{per ogni ideale } I \text{ di } A . $$ {#eq:flt-contract}
In particolare $\varphi$ è iniettiva. Inoltre, un sistema lineare $Px = c$ su $A$ che ha una soluzione in $B$ ne ha una in $A$. Per una matrice $P$ di tipo $m \times n$ prendiamo $N = A^m/PA^n$. La classe di $c$ diventa $0$ in $N \otimes_A B = B^m/PB^n$, quindi è $0$ in $N$.

::: check chk:flt-faithful
1. $\mathbb{Z} \to \mathbb{Z}_{(2)}$ è fedelmente piatto? Quali primi perde?
2. Sia $f \in A$. Quando $A \to A_f$ è fedelmente piatto?
3. L'applicazione $\mathbb{Z} \to \mathbb{Q}$ è piatta e iniettiva. Dimostra che per essa l'@eq:flt-contract non vale.
:::
