---
title: Esercizi
source: content/A7-commutative-algebra/04-primary-decomposition/exercises.md
source_hash: "9c1c4d92"
translator: agent
reviewed_by: ""
---

::: exercise exr:pdec-integers {level=1}
Trova una decomposizione primaria minimale di $(12)$ in $\mathbb{Z}$ e di $(x^3 - x^2)$ in $k[x]$. In ogni caso elenca i radicali e indica quali sono immersi.
:::

::: exercise exr:pdec-ass-z12 {level=1}
Trova l'annullatore di ciascuna delle dodici classi di $\mathbb{Z}/12$ e verifica che $\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$. Poi dimostra che $\operatorname{Ass} \mathbb{Z}/n$ è l'insieme degli $(p)$ con $p$ fattore primo di $n$, per ogni $n \ge 2$.
:::

::: exercise exr:pdec-not-power {level=1}
Dimostra che $(x^2, y)$ è primario in $k[x, y]$ e che non è una potenza di un ideale primo.
:::

::: exercise exr:pdec-maximal-radical {level=2}
Dimostra in dettaglio la @prop:pdec-maximal-radical.

1. Dimostra che un anello con esattamente un ideale primo ha solo elementi invertibili o nilpotenti.
2. Deduci la proposizione e dimostra che $(p^n, x)$ è $(p, x)$-primario in $\mathbb{Z}[x]$ per un primo $p$ e $n \ge 1$.
3. Dimostra che $(x^2)$ è primario in $k[x, y]$, con un radicale che non è massimale. Quindi il viceversa della proposizione non vale.
:::

::: exercise exr:pdec-power-not-primary {level=2}
Completa i passaggi della dimostrazione della @prop:pdec-power-not-primary, con $A = k[x, y, z]/(xy - z^2)$.

1. Dimostra che le classi dei monomi $x^a y^b$ e $x^a y^b z$ formano una base di $A$ su $k$. Deduci che $A$ è graduato e che $x \notin \mathfrak{p}^2$.
2. Dimostra che $A/\mathfrak{p} \cong k[y]$ e $A/(x) \cong k[y, z]/(z^2)$.
3. Dimostra che ogni divisore dello zero di $k[y, z]/(z^2)$ appartiene a $(z)$ e che $(x)$ è $\mathfrak{p}$-primario.
:::

::: exercise exr:pdec-staircase {level=2}
Sia $I = (x^2, xy, y^3)$ in $A = k[x, y]$.

1. Dimostra che $I = (x^2, y) \cap (x, y^3)$ e che $(x^2, y)$ e $(x, y^3)$ sono ideali irriducibili.
2. Dimostra che $I = (x^2, y) \cap (x + y^2, y^3)$ e che $(x + y^2, y^3)$ è irriducibile.
3. Che cosa c'è di unico nelle decomposizioni di $I$, primaria e irriducibile?
:::

::: exercise exr:pdec-ass-axes {level=2}
Trova $\operatorname{Ass}$ di $k[x, y]/(xy)$ e di $k[x, y]/(x^2, xy)$ come moduli su $k[x, y]$. Per ogni primo, dai una classe con quell'annullatore. Descrivi i divisori dello zero di ciascun anello.
:::

::: exercise exr:pdec-symbolic-square {level=2}
Sia $A = k[x, y, z]/(xy - z^2)$ e $\mathfrak{p} = (x, z)$. Dimostra che $x \in \mathfrak{p}^{(2)}$ e $x \notin \mathfrak{p}^2$. Deduci che $\mathfrak{p}^{(2)} = (x)$. Dimostra inoltre che $z \notin \mathfrak{p}^{(2)}$.
:::

::: exercise exr:pdec-variables {level=2}
Sia $A = k[x_1, \dots, x_n]$ e $\mathfrak{p} = (x_1, \dots, x_r)$ con $1 \le r \le n$. Dimostra che $\mathfrak{p}^m$ è $\mathfrak{p}$-primario per ogni $m \ge 1$ e deduci che $\mathfrak{p}^{(m)} = \mathfrak{p}^m$. Segui la dimostrazione del punto 1 del @lem:pdec-monomial-pieces.
:::

::: exercise exr:pdec-first-uniqueness {level=3}
Scrivi la dimostrazione del @thm:pdec-first-uniqueness.

1. Dimostra che $(I : x) = \bigcap_i (\mathfrak{q}_i : x)$ e che il radicale di un'intersezione finita di ideali è l'intersezione dei radicali.
2. Dimostra che un primo che contiene un'intersezione finita di ideali ne contiene uno.
3. Dimostra che $(x) = (x) \cap (x, y)$ in $k[x, y]$ e che $(x, y)$ non è il radicale di nessun $((x) : a)$. Quale condizione della @def:pdec-minimal-decomposition non è soddisfatta?
:::

::: exercise exr:pdec-zero-divisors {level=3}
1. Dimostra il @thm:pdec-zero-divisors e mostra che $\operatorname{Ass} M$ non è vuoto per $M \neq 0$ quando $A$ è noetheriano.
2. Sia $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$. Dimostra che $A$ ha esattamente un primo, $\mathfrak{m} = (x_1, x_2, \dots)$, e che nessun elemento di $A$ ha annullatore $\mathfrak{m}$.
3. Deduci che $\operatorname{Ass}_A A$ è vuoto e che entrambe le conclusioni del punto 1 non valgono per $M = A$.
:::

::: exercise exr:pdec-second-uniqueness {level=3}
Sia $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ una decomposizione primaria minimale con radicali $\mathfrak{p}_i$. Chiama un insieme $\Sigma$ di questi radicali isolato se $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ e $\mathfrak{p}_i \in \Sigma$ implicano $\mathfrak{p}_j \in \Sigma$.

1. Scansamento dei primi: dimostra che un ideale contenuto in un'unione finita di primi è contenuto in uno di essi.
2. Sia $S = A \setminus \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$. Dimostra che $S$ è moltiplicativo e che $\mathfrak{p}_j \cap S = \emptyset$ esattamente quando $\mathfrak{p}_j \in \Sigma$.
3. Dimostra che $\bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i = \{a \in A : sa \in I \text{ per un certo } s \in S\}$. Deduci il @thm:pdec-second-uniqueness e trova gli insiemi isolati per $(x^2, xy)$.
:::

::: exercise exr:pdec-monomial {level=3}
1. Dimostra la @prop:pdec-monomial e mostra con un esempio che non vale quando $u$ e $v$ condividono una variabile.
2. Decomponi $(xy, xz, yz)$ in $k[x, y, z]$ a mano e verifica l'@eq:pdec-three-lines intersecando i tre primi.
3. Dimostra che la decomposizione è minimale e che ogni primo di essa è isolato.
:::

::: exercise exr:pdec-monomial-witness {level=3}
Sia $I$ un ideale monomiale di $A = k[x_1, \dots, x_n]$ e $L$ il minimo comune multiplo dei suoi generatori minimali.

1. Dimostra che ogni primo associato di $A/I$ ha la forma $(I : m)$ per un monomio $m$. Usa l'@eq:pdec-split, il @lem:pdec-monomial-pieces e la dimostrazione della @prop:pdec-ass-decomposition.
2. Dimostra che $m$ può essere scelto in modo che divida $L$. Confronta $(I : m)$ con $(I : m')$, dove $m'$ limita ogni esponente di $m$ a quello di $L$.
3. Deduci che $\operatorname{Ass}(A/I)$ è l'insieme dei primi tra gli $(I : m)$ per i monomi, in numero finito, $m$ che dividono $L$.
:::

::: exercise exr:pdec-lasker {level=4 source=lasker1905}
Lasker dimostrò che ogni ideale di un anello di polinomi a coefficienti complessi o interi è un'intersezione finita di ideali primari. Lo stesso vale su ogni campo.

1. Deduci questo dal teorema della base di Hilbert e dal @thm:noeth-lasker-noether.
2. Una definizione più antica chiama un ideale $\mathfrak{q} \neq A$ primario se $JK \subseteq \mathfrak{q}$ e $J \not\subseteq \mathfrak{q}$ implicano $K \subseteq \operatorname{rad}(\mathfrak{q})$, per tutti gli ideali $J$ e $K$. Dimostra che coincide con la definizione della @def:noeth-primary.
3. In $\mathbb{Z}[x]$, dimostra che $(4, 2x) = (2) \cap (4, x)$ è una decomposizione primaria minimale e trova il suo primo immerso.
:::

::: exercise exr:pdec-macaulay {level=4 source=macaulay1916}
Macaulay chiamò un ideale non misto quando tutte le sue componenti primarie hanno la stessa dimensione. In particolare un ideale non misto non ha primi immersi.

1. Dimostra che $(x^2, xy)$ in $k[x, y]$ ha un primo immerso, quindi non è non misto.
2. Sia $f \in k[x_1, \dots, x_n]$ né $0$ né un elemento invertibile, con la scomposizione $f = c f_1^{e_1} \cdots f_r^{e_r}$ in fattori irriducibili distinti. Dimostra che $(f) = (f_1^{e_1}) \cap \dots \cap (f_r^{e_r})$ è una decomposizione primaria minimale senza primi immersi.
3. Dimostra che $(xy, xz) = (x) \cap (y, z)$ in $k[x, y, z]$. Non ha primi immersi. Perché non è non misto nel senso di Macaulay?
:::

::: exercise exr:pdec-compute {level=2 compute=true}
Esegui l'@alg:pdec-monomial e l'@alg:pdec-associated su $I = (x^3, x^2 y, x y^2 z, z^2)$ in $k[x, y, z]$. Verifica che $I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$ e che $\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$, con $(x, y, z)$ immerso. Trova un monomio $m$ tale che $(I : m) = (x, y, z)$.
:::

::: exercise exr:pdec-lean {level=2 lean=true}
In Mathlib un ideale primario è `Ideal.IsPrimary`. Dimostra che il suo radicale è primo.

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  sorry
```
:::
