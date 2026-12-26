---
title: Esercizi
source: content/A7-commutative-algebra/07-principal-ideal-theorem/exercises.md
source_hash: "c98d5cf2"
translator: agent
reviewed_by: ""
---

::: exercise exr:kpit-heights-xyz {level=1}
Sia $k$ un campo. Trova le altezze degli ideali $(x)$ e $(x, y)$ di $k[x, y, z]$, e le dimensioni dei quozienti. Verifica l'@eq:kpit-height-dim.
:::

::: exercise exr:kpit-heights-z {level=1}
Trova l'altezza di $(6)$ in $\mathbb{Z}$ e di $(2, x)$ in $\mathbb{Z}[x]$.
:::

::: exercise exr:kpit-principal-prime {level=1}
Dimostra la @prop:kpit-principal-prime dal @thm:kpit-principal.
:::

::: exercise exr:kpit-avoidance {level=2}
Dimostra la seguente forma più forte della @prop:kpit-avoidance. Siano $I_1, \dots, I_n$ ideali di $A$, tutti primi tranne eventualmente $I_1$ e $I_2$. Se un ideale $I$ è contenuto in $I_1 \cup \dots \cup I_n$, allora è contenuto in un certo $I_j$.
:::

::: exercise exr:kpit-avoidance-fails {level=2}
Sia $A = \mathbb{F}_2[x, y]/(x, y)^2$ e $\mathfrak{m} = (x, y)$. Mostra che $\mathfrak{m}$ è l'unione dei tre ideali $(x)$, $(y)$ e $(x + y)$, e che non è contenuto in nessuno di essi. Quale ipotesi della @prop:kpit-avoidance non è soddisfatta?
:::

::: exercise exr:kpit-local-finite {level=2}
Dimostra il @cor:kpit-local-finite.
:::

::: exercise exr:kpit-height-dim {level=2}
1. Sia $A$ l'anello $k[x, y, z]/(xy, xz)$ localizzato in $(x, y, z)$, e $I = (y, z)$. Trova $\operatorname{ht}(I)$, $\dim A/I$ e $\dim A$, e mostra che la disuguaglianza dell'@eq:kpit-height-dim è stretta.
2. Sia $A$ un dominio locale noetheriano di dimensione $1$. Mostra che vale l'uguaglianza nell'@eq:kpit-height-dim per ogni ideale proprio $I$.
:::

::: exercise exr:kpit-xy-zw {level=2}
Mostra che $xy - zw$ è irriducibile in $k[x, y, z, w]$, e che $(xy - zw)$ è un primo di altezza $1$.
:::

::: exercise exr:kpit-nonzerodivisor {level=3}
Sia $A$ un anello noetheriano e $x \in A$ diverso da $0$, che non è invertibile né divisore dello zero.

1. Sia $\mathfrak{p}$ un primo minimale di $A$. Mostra che ogni elemento non nullo di $\mathfrak{p}$ è un divisore dello zero. Usa il fatto che $\mathfrak{p}A_{\mathfrak{p}}$ è l'unico primo di $A_{\mathfrak{p}}$.
2. Deduci che ogni primo minimale sopra $(x)$ ha altezza esattamente $1$, quindi $\operatorname{ht}((x)) = 1$.
:::

::: exercise exr:kpit-height-quotient {level=3}
Sia $A$ un anello noetheriano, $\mathfrak{p}$ un primo e $x_1, \dots, x_n \in \mathfrak{p}$. Poniamo $I = (x_1, \dots, x_n)$.

1. Per $n = 1$, mostra che $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + 1$. Applica il @thm:kpit-converse a $\mathfrak{p}/I$ in $A/I$, poi il @thm:kpit-height in $A$.
2. Mostra che $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + n$ per induzione su $n$.
:::

::: exercise exr:kpit-converse-ideals {level=3}
Sia $A$ un anello noetheriano e $I$ un ideale proprio con $\operatorname{ht}(I) = n$. Mostra che esistono $x_1, \dots, x_n \in I$ tali che $\operatorname{ht}((x_1, \dots, x_i)) = i$ per ogni $i \le n$. Segui la dimostrazione del @thm:kpit-converse.
:::

::: exercise exr:kpit-ufd {level=3}
Dimostra la @prop:kpit-ufd. Per passare dai primi di altezza $1$ alla fattorizzazione unica, mostra prima che ogni elemento non nullo e non invertibile di un dominio noetheriano è un prodotto di elementi irriducibili.
:::

::: exercise exr:kpit-polynomial-bound {level=3}
Sia $A \neq 0$ un anello, non necessariamente noetheriano.

1. Mostra che una catena di primi di $A[x]$ contiene al più due primi con la stessa contrazione in $A$. Usa il @thm:lclz-fibre.
2. Deduci $\dim A + 1 \le \dim A[x] \le 2 \dim A + 1$.
3. In quale punto della dimostrazione del @thm:kpit-polynomial si usa che $A$ è noetheriano?
:::

::: exercise exr:kpit-nagata {level=4 source=nagata1962}
Dimostra in passi le affermazioni sull'anello di Nagata $B = S^{-1}A$ della @sec:kpit-examples.

1. Sia $J$ un ideale di $A$ contenuto in $\bigcup_i \mathfrak{p}_i$. Mostra che $J$ è contenuto in un certo $\mathfrak{p}_i$. Prendi $f \neq 0$ in $J$, e lavora nell'anello di polinomi nelle variabili, in numero finito, che compaiono in $f$ e in alcuni altri elementi di $J$.
2. Deduci che gli ideali massimali di $B$ sono i $\mathfrak{p}_i B$, e che un elemento non nullo di $B$ appartiene a un numero finito di essi.
3. Mostra che $B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$ è una localizzazione di un anello di polinomi in $i$ variabili su un campo. Quindi è noetheriano di dimensione $i$.
4. Sia $R$ un anello in cui ogni anello locale $R_{\mathfrak{m}}$ in un ideale massimale è noetheriano, e ogni elemento non nullo appartiene a un numero finito di ideali massimali. Mostra che $R$ è noetheriano. Concludi che $B$ è noetheriano con $\dim B = \infty$.
:::

::: exercise exr:kpit-not-noetherian {level=3}
Sia $k$ un campo, $K = k(t)$, $D = k[t]_{(t)}$, e $A = \{ f \in K[s] : f(0) \in D \}$.

1. Mostra che $\mathfrak{q} = sK[s]$ e $\mathfrak{m} = \{ f \in A : f(0) \in tD \}$ sono primi di $A$, e che $\mathfrak{m}$ è massimale.
2. Mostra che $\mathfrak{m} = tA$. Quindi $\mathfrak{m}$ è minimale sopra un ideale principale, mentre $(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$ dà $\operatorname{ht}(\mathfrak{m}) \ge 2$.
3. Quale ipotesi del @thm:kpit-principal non è soddisfatta? Trova una catena ascendente di ideali di $A$ che non si arresta.
:::

::: exercise exr:kpit-krull-argument {level=4 source=beachyweakley1984}
Il ragionamento sulle potenze simboliche del @thm:kpit-principal richiede meno dell'ipotesi che l'anello sia noetheriano. Sia $(A, \mathfrak{m})$ un anello locale, non necessariamente noetheriano, e $x \in \mathfrak{m}$ tale che $A/(x)$ abbia lunghezza finita come $A$-modulo. Sia $\mathfrak{q} \subsetneq \mathfrak{m}$ un primo tale che $\mathfrak{q}^{(n)}$ sia finitamente generato per infiniti $n$.

1. Mostra che $x \notin \mathfrak{q}$, e che esiste $N$ tale che $\mathfrak{q}^{(n)} + (x) = \mathfrak{q}^{(n + 1)} + (x)$ per ogni $n \ge N$.
2. Mostra che $\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$ per ogni $n \ge N$ con $\mathfrak{q}^{(n)}$ finitamente generato.
3. Deduci che $\operatorname{ht}(\mathfrak{q}) = 0$.
4. Deduci il @thm:kpit-principal. Per l'anello $A$ dell'@exr:kpit-not-noetherian localizzato in $\mathfrak{m}$, deduci che solo un numero finito di potenze simboliche di $\mathfrak{q}A_{\mathfrak{m}}$ sono finitamente generate.
:::

::: exercise exr:kpit-compute {level=2 compute=true}
Esegui l'@alg:kpit-monomial-height su $(xy, xz)$ e su $(xy, yz, xz)$ in $k[x, y, z]$. Elenca i primi minimali e le altezze, e descrivi gli insiemi degli zeri. Poi esegui l'@alg:kpit-minors sulla matrice con righe $(x, y, z, w)$ e $(y, z, w, v)$, e conta i minori.
:::

::: exercise exr:kpit-lean {level=2 lean=true}
In Mathlib l'altezza di un ideale è `Ideal.height`, e i primi minimali sopra $I$ sono `I.minimalPrimes`. Dimostra il teorema dell'ideale principale.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 := by
  sorry
```
:::
