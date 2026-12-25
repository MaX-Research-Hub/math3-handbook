---
title: Esercizi
source: content/F6-category-theory/12-sheaves/exercises.md
source_hash: "1c7c2b87"
translator: agent
reviewed_by: ""
---

::: exercise exr:shv-continuous-presheaf {level=1}
Dimostra che le applicazioni continue formano un prefascio di anelli $C$ su $\mathbb{R}$, con omomorfismi di anelli come applicazioni di restrizione. Dimostra che la restrizione $C(\mathbb{R}) \to C((0, 1))$ non è né iniettiva né suriettiva.
:::

::: exercise exr:shv-two-components {level=1}
Sia $X = (0, 1) \cup (2, 3)$ e sia $P$ il prefascio costante su $X$ con valore $\{0, 1\}$. Per il ricoprimento di $X$ formato dai suoi due intervalli, conta le famiglie compatibili e gli elementi di $P(X)$. Quanti elementi ha $P^{\#}(X)$?
:::

::: exercise exr:shv-constant-stalks {level=1}
Dimostra che ogni spiga del fascio costante $\underline{A}$ è $A$, e che due funzioni localmente costanti hanno lo stesso germe in $x$ esattamente quando assumono lo stesso valore in $x$.
:::

::: exercise exr:shv-section-restriction {level=1}
Sia $E \subseteq X$ un sottospazio e $p \colon E \to X$ la sua inclusione. Dimostra che $\Gamma(U, p)$ è un punto quando $U \subseteq E$ ed è vuoto altrimenti, e determina le applicazioni di restrizione. Dimostra che la spiga in $x$ è un punto quando $x$ è un punto interno di $E$, ed è vuoto altrimenti.
:::

::: exercise exr:shv-indiscrete {level=2}
Sia $X$ munito della topologia con $\varnothing$ e $X$ come unici aperti. Dimostra che $F \mapsto F(X)$ è un'equivalenza da $\mathsf{Sh}(X)$ a $\mathsf{Set}$, e calcola le spighe di un fascio.
:::

::: exercise exr:shv-sierpinski-morphisms {level=2}
Dimostra la @prop:shv-sierpinski. Dimostra che un morfismo di fasci sullo spazio di Sierpiński è un quadrato commutativo, e conta a mano gli $8$ fasci su $S$ i cui insiemi hanno $1$ o $2$ elementi.
:::

::: exercise exr:shv-locally-bounded {level=2}
Sia $B'(U)$ l'insieme di tutte le funzioni limitate $U \to \mathbb{R}$, continue o meno. Dimostra che le funzioni localmente limitate, limitate su un aperto intorno a ogni punto, formano un fascio, e che questo è la fascificazione di $B'$. Dai una sezione su $(0, 1)$ che non appartiene a $B'((0, 1))$.
:::

::: exercise exr:shv-skyscraper-image {level=2}
Sia $i \colon \{x\} \to X$ l'inclusione di un punto. Dimostra che $i_\ast A \cong x_\ast A$. Per il prefascio $O$ degli aperti sullo spazio span e $|A| = 2$, conta i morfismi $O \to a_\ast A$ con il @thm:shv-image-adjunction.
:::

::: exercise exr:shv-germ-units {level=2}
la spiga $C_x$ del fascio delle applicazioni continue su $\mathbb{R}$ è un anello. Dimostra che il germe di $f$ è invertibile esattamente quando $f(x) \ne 0$. Deduci che i germi con $f(x) = 0$ formano l'unico ideale massimale di $C_x$.
:::

::: exercise exr:shv-equalizer-ab {level=3}
Sia $F$ un prefascio di gruppi abeliani. Dimostra che $F$ è un fascio esattamente quando, per ogni ricoprimento di ogni aperto $U$, la successione $0 \to F(U) \to \prod F(U_i) \to \prod F(U_i \cap U_j)$ è esatta, con le applicazioni $e$ e $p - q$ dell'@eq:shv-equalizer.
:::

::: exercise exr:shv-separated {level=3}
Dimostra che un prefascio $F$ soddisfa la condizione di località della @def:shv-sheaf esattamente quando ogni applicazione $\eta_U \colon F(U) \to F^{\#}(U)$ è iniettiva.
:::

::: exercise exr:shv-double-cover {level=3}
Sia $p \colon S^1 \to S^1$ l'applicazione $z \mapsto z^2$ della circonferenza goniometrica in $\mathbb{C}$. Dimostra che $p$ è un omeomorfismo locale, e che il suo fascio di sezioni ha $2$ elementi su ogni arco aperto $A \ne S^1$ e nessuno su $S^1$. Deduci che è localmente costante e non costante.
:::

::: exercise exr:shv-polynomial {level=3}
Sia $\mathrm{Pol}(U)$ l'insieme delle funzioni su un aperto $U \subseteq \mathbb{R}$ che sono restrizioni di polinomi. Dimostra che $\mathrm{Pol}$ è un prefascio che soddisfa la località, e che la sua fascificazione è il fascio delle funzioni che sono polinomiali in un intorno di ogni punto. Dimostra che i due coincidono su ogni intervallo aperto e differiscono su $(0, 1) \cup (2, 3)$.
:::

::: exercise exr:shv-images-compose {level=3}
Siano $f \colon X \to Y$ e $g \colon Y \to Z$ continue. Dimostra che $(g \circ f)_\ast = g_\ast \circ f_\ast$ e $(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$. Per l'inclusione $j$ di un aperto $U$, dimostra che $j^{-1} j_\ast F \cong F$.
:::

::: exercise exr:shv-leray {level=4 source=leray1946}
I primi fasci di Leray associano moduli agli insiemi chiusi di uno spazio. Per un chiuso $K \subseteq \mathbb{R}$, dimostra che ogni applicazione continua su $K$ si estende a $\mathbb{R}$, mediante interpolazione lineare sulle lacune limitate. Dimostra che l'applicazione da $\operatorname{colim}_{U \supseteq K} C(U)$ a $C(K)$ è suriettiva, e che non è iniettiva per $K = \{0\}$.
:::

::: exercise exr:shv-godement {level=4 source=godement1958}
Il libro di Godement costruisce la coomologia dei fasci, che misura quanto fallisce l'incollamento nella @prop:shv-exponential. Sia $Q$ il conucleo come prefascio di $\exp$ in quella proposizione. Dimostra che $Q(D) = 0$ per ogni disco aperto $D \subseteq \mathbb{C} \setminus \{0\}$. Per $g \in C(X, \mathbb{C}^\times)$, solleva $t \mapsto g(e^{it})$ lungo $\exp$ a un'applicazione continua $L$ su $[0, 2 \pi]$, e dimostra che $g \mapsto (L(2 \pi) - L(0)) / (2 \pi i)$ induce un isomorfismo $Q(X) \cong \mathbb{Z}$.
:::

::: exercise exr:shv-compute {level=2 compute=true}
Con il pacchetto `sheaf`, elenca i prefasci sullo spazio span i cui insiemi hanno $1$ o $2$ elementi, e verifica che $26$ dei $904$ sono fasci. Spiega il numero $26$ con l'@ex:shv-span. Ripeti per lo spazio di Sierpiński, con $36$ prefasci e $8$ fasci, e per una topologia su $3$ punti a tua scelta.
:::

::: exercise exr:shv-lean {level=2 lean=true}
In Mathlib, un fascio di tipi su uno spazio `X` è un `TopCat.Sheaf (Type) X`, e `Opens.leSupr U i` è l'inclusione di `U i` nell'unione. Dimostra la condizione di località della @def:shv-sheaf con `TopCat.Sheaf.eq_of_locally_eq`.

```lean
import Mathlib.Topology.Sheaves.SheafCondition.UniqueGluing
open CategoryTheory TopologicalSpace Opposite

example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t := by
  sorry
```
:::

::: lean exr:shv-lean
:::

## Parliamone

- La continuità, la derivabilità e la costanza locale sono proprietà locali, mentre la limitatezza non lo è. Trova un'altra condizione sulle funzioni e stabilisci se definisce un fascio.
- Un fascio è un funtore, uno spazio su $X$ e una famiglia di spighe incollate tramite sezioni. Quale delle tre prospettive ha reso più facile ciascuna dimostrazione del capitolo?
- Un piccolo progetto: con il pacchetto `sheaf`, calcola le fascificazioni di prefasci casuali sulle $29$ topologie su $3$ punti, e verifica che ogni applicazione unità $\eta \colon P \to P^{\#}$ sia una biiezione sulle spighe.
