---
title: Spazi di schemi in gruppi
source: content/G13-schemes/12-functor-of-points/06-fop-groups.md
source_hash: "30710a84"
translator: agent
reviewed_by: ""
---

## Gruppi per ogni schema di prova

La circonferenza e $\operatorname{GL}_n$ danno un gruppo per ogni anello. I punti degli spazi non formano un gruppo in modo utile, quindi poni il gruppo sul funtore.

::: definition def:fop-group-scheme (Schema di gruppo)
Uno **schema in gruppi** su $S$ è un $S$-schema $G$ con una struttura di gruppo su $G(T)$ per ogni $S$-schema $T$ tale che le applicazioni $G(T) \to G(T')$ siano omomorfismi. Un *omomorfismo di schemi in gruppi* $G \to H$ è un $S$- morfismo tale che tutte le applicazioni $G(T) \to H(T)$ siano omomorfismi di gruppi.
:::

::: lean def:fop-group-scheme
:::

Per il lemma di Yoneda questo equivale a tre morfismi. Le moltiplicazioni $G(T) \times G(T) \to G(T)$ formano un'applicazione naturale dal funtore di $G \times_S G$ a $h_G$ (@eq:fpr-functor-base). Quindi derivano da un unico morfismo $m : G \times_S G \to G$. Gli elementi neutri derivano da un morfismo $e : S \to G$, e gli inversi da un morfismo $G \to G$. Le leggi di gruppo diventano uguaglianze di morfismi, per esempio $m \circ (m \times \operatorname{id}) = m \circ (\operatorname{id} \times m)$. Se $S = \operatorname{Spec} k$, allora per il @thm:fop-rings basta dare i gruppi $G(A)$ per le $k$-algebre $A$. Per $G = \operatorname{Spec} B$ affine, il morfismo $m$ è un omomorfismo $B \to B \otimes_k B$.

::: example ex:fop-groups (Quattro schemi in gruppi)
| Schema di gruppo | Punti in $A$ | Anello | Omomorfismo di $m$ |
| --- | --- | --- | --- |
| $\mathbb{G}_a$ | $A$ con addizione | $k[x]$ | $x \mapsto x \otimes 1 + 1 \otimes x$ |
| $\mathbb{G}_m$ | $A^\times$ | $k[x, x^{-1}]$ | $x \mapsto x \otimes x$ |
| $\operatorname{GL}_n$ | matrici invertibili | $k[x_{ij}, 1/\det]$ | $x_{ij} \mapsto \sum_l x_{il} \otimes x_{lj}$ |
| la circonferenza $C$ | $x^2 + y^2 = 1$ | $k[x, y]/(x^2 + y^2 - 1)$ | $x \mapsto x \otimes x - y \otimes y$, $y \mapsto x \otimes y + y \otimes x$ |

Il determinante è un omomorfismo $\operatorname{GL}_n \to \mathbb{G}_m$. L'applicazione $A^\times \to A^\times$, $a \mapsto a^2$, è un omomorfismo $\mathbb{G}_m \to \mathbb{G}_m$.
:::

::: pitfall pit:fop-point-set (L'insieme dei punti non è un gruppo)
I punti dello spazio $\mathbb{G}_a = \mathbb{A}^1_k$ non hanno un'addizione utile. Un punto di $\mathbb{G}_a \times_k \mathbb{G}_a$ è più di una coppia di punti: sopra la coppia dei due punti generici si trovano il punto generico del piano e i punti generici di infinite curve. Il morfismo $m$ manda il punto generico del piano nel punto generico di $\mathbb{A}^1_k$, ma manda il punto generico della curva $x + y = 0$ nel punto $0$. Quindi una coppia di punti non ha somma.
:::

## Nuclei e radici dell'unità

Per un omomorfismo $f : G \to H$ i gruppi $\ker(G(T) \to H(T))$ sono i valori del prodotto fibrato $G \times_H S$ di $f$ ed $e : S \to H$. Quindi il nucleo di $f$ è a sua volta uno schema in gruppi, la fibra chiusa di $f$ sopra l'elemento neutro se $H$ è separato.

::: definition def:fop-mu (Radici dell'unità) {lean="none: Mathlib has the group of roots of unity of one ring, but not the scheme"}
Sia $n \ge 1$. Lo **schema delle radici $n$-esime dell'unità** $\mu_n$ su $S$ è il nucleo di $\mathbb{G}_m \to \mathbb{G}_m$, $a \mapsto a^n$. Quindi
$$ \mu_n(A) = \{ a \in A : a^n = 1 \} , \qquad \mu_n = \operatorname{Spec} k[x]/(x^n - 1) \quad\text{per } S = \operatorname{Spec} k . $$ {#eq:fop-mu}
:::

L'anello è libero su $k$ con base $1, x, \dots, x^{n - 1}$. Quindi $\mu_n$ è una famiglia piatta di $n$ punti, contati con gradi e multipli. La @fig:fop-mu mostra $\mu_3$ sopra quattro numeri primi.

::: figure fig:fop-mu {fig=g13-fop-mu width=0.95}
Lo schema $\mu_3$ sopra i primi $2$, $3$, $5$ e $7$. Un programma ha fattorizzato $x^3 - 1$. Sopra $2$ e $5$ c'è un punto di grado $1$ e un punto di grado $2$, sopra $3$ c'è un punto triplo, e sopra $7$ ci sono tre punti.
:::

::: example ex:fop-mu-two (Radici quadrate di uno)
Il gruppo $\mu_2(A)$ ha $2, 2, 4, 2$ elementi per $A = \mathbb{Z}/5, \mathbb{Z}/7, \mathbb{Z}/8, \mathbb{Z}/9$. In $\mathbb{Z}/8$ tutte e quattro le classi dispari hanno quadrato $1$. Lo schema $\mu_2 = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 1)$ è l'unione delle due sezioni $x = 1$ e $x = -1$, e esse si incontrano sopra il primo $2$.
:::

Sia $p$ un numero primo e $k$ un anello in cui $p = 0$. Allora $(a + b)^p = a^p + b^p$ in ogni $k$-algebra. Quindi l'*applicazione di Frobenius* $a \mapsto a^p$ è un omomorfismo $\mathbb{G}_a \to \mathbb{G}_a$. Il suo nucleo è
$$ \alpha_p = \operatorname{Spec} k[x]/(x^p) , \qquad \alpha_p(A) = \{ a \in A : a^p = 0 \} . $$ {#eq:fop-alpha}
Se $k$ è un campo, allora $\alpha_p(K)$ è il gruppo banale per ogni campo $K$ su $k$. Un gruppo con un solo elemento sembra noioso, ma lo schema $\alpha_p$ non è $\operatorname{Spec} k$: per esempio $\alpha_p(k[\varepsilon]) \cong k$. Lo schema $\mu_n$ esiste sopra ogni base, ma $\alpha_p$ esiste solo dove $p = 0$.

## Liscio o non liscio

Sopra un campo di caratteristica $p$ lo schema $\mu_p = \operatorname{Spec} k[x]/((x - 1)^p)$ non è ridotto, quindi non è liscio. Lo stesso vale per $\alpha_p$. In caratteristica $0$ questo non può accadere, per un teorema che porta il nome di Cartier.

::: theorem thm:fop-cartier (Cartier) {lean="none: stated here, not proved"}
Sia $k$ un campo di caratteristica $0$ e $G$ uno schema in gruppi localmente di tipo finito su $k$. Allora $G$ è liscio su $k$.
:::

Per una dimostrazione vedi [@stacksproject2026, Tag 047N]. L'idea è che dopo un cambio di base a un chiusura algebrica di $k$ le traslazioni mandano $e$ in ogni altro punto chiuso, quindi il fascio delle differenziali è libero, e in caratteristica $0$ un fascio di differenziali libero dà la liscezza. Quindi un sistema di equazioni polinomiali su $\mathbb{Q}$ le cui soluzioni formano un gruppo in ogni $\mathbb{Q}$-algebra definisce uno schema liscio. Non bisogna calcolare alcuna derivata.

Lo spazio tangente $T_eG$ di uno schema in gruppi su $k$ è uno spazio vettoriale, e per l'@ex:fop-tangent-groups consiste in tutte le matrici per $\operatorname{GL}_n$. Il commutatore delle matrici deriva dal gruppo e rende $T_eG$ un'algebra di Lie (A9).

::: check chk:fop-groups
1. Scrivi l'inverso di $\operatorname{GL}_2$ come omomorfismo dell'anello $k[x_{ij}, 1/\det]$.
2. È $a \mapsto 1 + a$ un omomorfismo $\alpha_2 \to \mu_2$ sopra $\mathbb{F}_2$? Verificalo su $A = \mathbb{F}_2[s, t]/(s^2, t^2)$.
3. Per quali primi $p$ la fibra di $\mu_6$ sopra $p$ è ridotta?
4. Trova $T_1\mu_n$ sopra un campo $k$. Quando non è $0$?
:::
