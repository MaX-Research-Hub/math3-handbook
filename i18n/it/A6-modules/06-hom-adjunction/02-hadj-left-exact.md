---
title: Esattezza a sinistra
source: content/A6-modules/06-hom-adjunction/02-hadj-left-exact.md
source_hash: "66ca509d"
translator: agent
reviewed_by: ""
---

## Un esempio in due modi

Applichiamo $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/2, -)$ alla successione esatta $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{\pi} \mathbb{Z}/2 \to 0$ dell'@ex:exsq-two. Per la @prop:hadj-cyclic-hom, $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ e $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$. La nuova successione è
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0 , $$
che è esatta tranne che in $\mathbb{Z}/2$: l'identità di $\mathbb{Z}/2$ non si fattorizza attraverso $\pi$.

Ora applichiamo $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Z})$. Le frecce si invertono, e $\operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \cong \mathbb{Z}$ con $h \mapsto h(1)$. L'applicazione $2^*$ manda $h$ in $h \circ 2 = 2h$, quindi la nuova successione è
$$ 0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0 , $$
che è esatta tranne nell'ultimo $\mathbb{Z}$. La @fig:hadj-left-exact mostra entrambi i risultati. In ogni caso l'esattezza resta nei primi due posti e viene meno nel terzo.

::: figure fig:hadj-left-exact (La successione dopo due operazioni) {fig=a6-hadj-left-exact width=0.95}
La successione $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dopo due operazioni. In alto: dopo $\operatorname{Hom}(\mathbb{Z}/2, -)$, i gruppi sono $0$, $0$ e $\mathbb{Z}/2$, e l'ultima applicazione in $\mathbb{Z}/2$ non è suriettiva. In basso: dopo $\operatorname{Hom}(-, \mathbb{Z})$, le frecce si invertono, i gruppi sono $0$, $\mathbb{Z}$ e $\mathbb{Z}$, e la moltiplicazione per $2$ non copre i numeri dispari. I punti in cui l'esattezza viene meno sono contrassegnati.
:::

::: theorem thm:hadj-left-exact (Hom è esatto a sinistra)
Siano $M$ e $N$ due $R$-moduli sinistri.

1. Se $0 \to A \xrightarrow{f} B \xrightarrow{g} C$ è esatta, allora $0 \to \operatorname{Hom}_R(M, A) \xrightarrow{f_*} \operatorname{Hom}_R(M, B) \xrightarrow{g_*} \operatorname{Hom}_R(M, C)$ è esatta.
2. Se $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ è esatta, allora $0 \to \operatorname{Hom}_R(C, N) \xrightarrow{g^*} \operatorname{Hom}_R(B, N) \xrightarrow{f^*} \operatorname{Hom}_R(A, N)$ è esatta.
:::

::: proof
1. Se $fh = 0$, allora $h = 0$, poiché $f$ è iniettiva. Inoltre, $g_* f_* = (gf)_* = 0$. Sia $h: M \to B$ con $gh = 0$. Allora $h(M) \subseteq \ker g = f(A)$. Poiché $f$ è una biiezione da $A$ su $f(A)$, $h' = f^{-1}h$ è un'applicazione $R$-lineare $M \to A$ con $fh' = h$.

2. Se $hg = 0$, allora $h = 0$, poiché $g$ è suriettiva. Inoltre, $f^* g^* = (gf)^* = 0$. Sia $h: B \to N$ con $hf = 0$. Allora $h$ è $0$ su $f(A) = \ker g$. Per il @thm:modh-isomorphism-theorems, $g$ induce un isomorfismo $\bar g: B/\ker g \to C$, e $h$ induce $\bar h: B/\ker g \to N$. Quindi $h = h'g$ con $h' = \bar h \bar g^{-1}$.
:::

::: lean thm:hadj-left-exact
:::

In parole, $\operatorname{Hom}(M, -)$ conserva i nuclei, e $\operatorname{Hom}(-, N)$ trasforma i conuclei in nuclei. L'esempio mostra che $\operatorname{Hom}(M, -)$ non sempre conserva le applicazioni suriettive, e che $\operatorname{Hom}(-, N)$ non sempre trasforma le applicazioni iniettive in suriettive.

## Moduli proiettivi

La definizione di modulo proiettivo (@def:proj-projective) afferma che $p_*: \operatorname{Hom}(P, B) \to \operatorname{Hom}(P, C)$ è suriettiva per ogni applicazione suriettiva $p: B \to C$. Con il @thm:hadj-left-exact questa è un'affermazione sulle successioni esatte.

::: theorem thm:hadj-projective (Proiettività tramite Hom)
Per un $R$-modulo sinistro $P$ sono equivalenti:

1. $P$ è proiettivo.
2. Per ogni omomorfismo suriettivo $p: B \to C$, l'applicazione $p_*: \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C)$ è suriettiva.
3. Per ogni successione esatta breve $0 \to A \to B \to C \to 0$, la successione $0 \to \operatorname{Hom}_R(P, A) \to \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C) \to 0$ è esatta.
:::

::: proof
Per $f \in \operatorname{Hom}(P, C)$, un'applicazione $g$ con $pg = f$ è un elemento di $\operatorname{Hom}(P, B)$ con $p_*(g) = f$. Quindi il punto 2 è la @def:proj-projective. Per il @thm:hadj-left-exact, il punto 2 implica il punto 3. Viceversa, per un'applicazione suriettiva $p: B \to C$ la successione $0 \to \ker p \to B \to C \to 0$ è esatta, e il punto 3 rende $p_*$ suriettiva.
:::

::: lean thm:hadj-projective
:::

Nel @thm:hadj-projective, il punto 2 è la proprietà di sollevamento della @def:proj-projective, e il punto 3 è nuovo. Quindi con le quattro forme del @thm:proj-equivalent ci sono ora cinque forme di proiettività. L'esempio all'inizio mostra ancora una volta che $\mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}$. Su $\mathbb{Z}/6$, $\mathbb{Z}/2$ è proiettivo (@prop:proj-crt-summands). Per l'applicazione suriettiva $\mathbb{Z}/6 \to \mathbb{Z}/2$, la @prop:hadj-cyclic-hom dà $\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/6) \cong \{0, 3\}$ e $\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$, e l'applicazione manda $3$ in $1$, quindi è suriettiva. Il Capitolo 7 studia i moduli $N$ per i quali $\operatorname{Hom}(-, N)$ conserva l'esattezza delle successioni, i moduli iniettivi.

::: check chk:hadj-left-exact
1. Applica $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/3, -)$ a $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$. Dove viene meno l'esattezza?
2. Applica $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Q})$ a $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$. Il risultato è esatto?
3. Sia $p: \mathbb{Z} \to \mathbb{Z}/4$ la riduzione. Dimostra che $p_*: \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/4)$ non è suriettiva.
:::
