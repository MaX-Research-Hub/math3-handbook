---
title: Esercizi
source: content/A7-commutative-algebra/08-completion-artin-rees/exercises.md
source_hash: "f10a0b9b"
translator: agent
reviewed_by: ""
---

::: exercise exr:acmp-roots {level=1}
Trova tutte le soluzioni di $x^2 \equiv -1$ modulo $5$, $25$ e $125$, e disegnale come un albero. Perché ce ne sono due a ogni livello?
:::

::: exercise exr:acmp-geometric {level=1}
Mostra che $1 - x$ è un elemento invertibile di $k[[x]]$, e scrivi la sua inversa. Poi trova l'inversa di $1 - 2x$.
:::

::: exercise exr:acmp-six {level=1}
Mostra che $\bigcap_{n \ge 0} (6)^n = 0$ in $\mathbb{Z}$, prima guardando la grandezza dei numeri e poi con il @thm:acmp-krull-intersection.
:::

::: exercise exr:acmp-kx {level=2}
Dimostra la @prop:acmp-power-series per $k[x]$ e $(x)$ con tutti i dettagli: scrivi l'applicazione $k[[x]] \to \varprojlim k[x]/(x^n)$, e mostra che è un omomorfismo di anelli biettivo. Mostra che gli elementi fuori da $(x)$ sono invertibili, e che ogni ideale non nullo è $(x^n)$ per un certo $n$.
:::

::: exercise exr:acmp-rees-noetherian {level=2}
1. Dimostra la @prop:acmp-rees-noetherian senza guardare il testo.
2. Sia $A = k[x, y]$ e $I = (x, y)$. Mostra che $A[It] \cong k[x, y, u, v]/(xv - yu)$, con $u \mapsto xt$ e $v \mapsto yt$.
:::

::: exercise exr:acmp-z-six {level=2}
Mostra che il completamento di $\mathbb{Z}$ rispetto a $(6)$ è $\mathbb{Z}_2 \times \mathbb{Z}_3$. Trova le prime due cifre, in base $6$, di un elemento $e \neq 0, 1$ con $e^2 = e$.
:::

::: exercise exr:acmp-nilpotent {level=2}
Sia $I$ un ideale nilpotente di $A$. Mostra che $\hat{M} = M$ per ogni $A$-modulo $M$. Deduci che ogni anello locale artiniano è un anello locale completo.
:::

::: exercise exr:acmp-local {level=2}
1. Dimostra la @prop:acmp-local, e mostra che $A \to \hat{A}$ induce un isomorfismo $A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$ tra i campi residui, dove $\hat{\mathfrak{m}}$ è l'ideale massimale di $\hat{A}$.
2. Mostra che $\mathbb{Z}$ e $\mathbb{Z}_{(p)}$ hanno lo stesso completamento rispetto a $p$.
:::

::: exercise exr:acmp-radical {level=2}
Sia $A$ un anello $I$-adicamente completo.

1. Mostra che $1 + a$ è invertibile per ogni $a \in I$. Deduci che $I$ è contenuto nel radicale di Jacobson di $A$.
2. Mostra che $a \in A$ è invertibile esattamente quando la sua classe in $A/I$ è invertibile.
3. Trova l'inversa di $1 + 5$ in $\mathbb{Z}_5$ come serie, e le sue prime tre cifre.
:::

::: exercise exr:acmp-zp-power-series {level=2}
Considera l'omomorfismo di anelli $\varphi : \mathbb{Z}[[x]] \to \mathbb{Z}_p$ con $x \mapsto p$.

1. Mostra che $\varphi$ è suriettivo.
2. Sia $f = \sum a_nx^n$ con $\varphi(f) = 0$. Mostra che $p^{n+1}$ divide $a_0 + a_1p + \dots + a_np^n$, e deduci che $f$ è un multiplo di $x - p$. Quindi $\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$.
:::

::: exercise exr:acmp-artin-rees {level=3}
Dimostra il @thm:acmp-artin-rees per passi.

1. Mostra che $M^* = \bigoplus I^nM\,t^n$ è generato su $A[It]$ da generatori di $M$.
2. Mostra che $N^* = \bigoplus (N \cap I^nM)\,t^n$ è un $A[It]$-modulo finitamente generato con generatori omogenei.
3. Sia $c$ il grado massimo di questi generatori. Dimostra l'@eq:acmp-artin-rees.
4. Trova il minimo $c$ per $M = A = k[x, y]$, $I = (x)$, e $N = (y)$, $N = (xy)$, $N = (x^2, y)$.
:::

::: exercise exr:acmp-exact {level=3}
Dimostra il @thm:acmp-exact per passi.

1. Ricava le successioni dell'@eq:acmp-level-n, e dimostra il @lem:acmp-limit.
2. Usa il @thm:acmp-artin-rees per completare la dimostrazione.
3. Le successioni $0 \to p^n\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$ formano torri. Calcola i tre limiti. Quale condizione del @lem:acmp-limit non è soddisfatta?
:::

::: exercise exr:acmp-krull {level=3}
Dimostra il @thm:acmp-krull-intersection per passi.

1. Usa il @thm:acmp-artin-rees per mostrare che $N = \bigcap I^nM$ soddisfa $IN = N$.
2. Dimostra i punti da 1 a 3 del teorema.
3. Sia $A = k[x]/(x^2 - x)$ e $I = (x)$. Trova $N$ per $M = A$, un $r$ come nel punto 1, e $\hat{A}$.
:::

::: exercise exr:acmp-hensel {level=3}
1. Dimostra l'@eq:acmp-taylor per un polinomio su un anello commutativo qualsiasi.
2. Dimostra la @prop:acmp-hensel, con l'unicità.
3. Trova a mano la radice di $x^2 - 2$ modulo $7^3$ che è $3$ modulo $7$.
4. Sia $p$ dispari e $a \in \mathbb{Z}$ primo con $p$. Mostra che $a$ è un quadrato in $\mathbb{Z}_p$ esattamente quando è un quadrato modulo $p$. Mostra che $5$ è un quadrato modulo $2$ e modulo $4$, ma non in $\mathbb{Z}_2$.
:::

::: exercise exr:acmp-cohen {level=4 source=cohen1946}
Sia $A$ un anello locale noetheriano completo il cui campo residuo $k$ ha caratteristica $0$. Dimostra che $A \cong k[[x_1, \dots, x_n]]/J$, dove $\mathfrak{m} = (a_1, \dots, a_n)$.

1. Mostra che $A$ contiene $\mathbb{Q}$, e che esiste un sottocampo massimale $K$ per il lemma di Zorn.
2. Mostra che $k$ è algebrico sull'immagine di $K$. Solleva un elemento trascendente.
3. Mostra che $K \to k$ è suriettiva. Solleva la radice di un polinomio minimo con la @prop:acmp-hensel.
4. Mostra che $x_i \mapsto a_i$ definisce un omomorfismo di anelli suriettivo $K[[x_1, \dots, x_n]] \to A$.
:::

::: exercise exr:acmp-rees {level=4 source=rees1956}
Rees dimostrò il lemma e il teorema dell'intersezione passando per un anello più grande. Sia $A$ noetheriano, $I$ un ideale, $u = t^{-1}$, e $S = A[It, u] \subseteq A[t, t^{-1}]$.

1. Mostra che $S$ è noetheriano, che $u$ non è un divisore dello zero in $S$, e che $u^nS \cap A = I^n$ per $n \ge 0$.
2. Sia $u$ un elemento di un anello noetheriano $S$ che non è divisore dello zero, e $r \in \bigcap u^nS$. Scrivi $r = u^ns_n$, e mostra che gli ideali $(s_1) \subseteq (s_2) \subseteq \cdots$ formano una catena. Deduci che $r = bur$ per un opportuno $b \in S$.
3. Deduci che per $r \in \bigcap I^n$ si ha $r = ar$ con un opportuno $a \in I$.
4. Sia $J$ un ideale di $A$. Applica il teorema della base a $JA[t, t^{-1}] \cap S$, e dimostra l'@eq:acmp-artin-rees per $M = A$ e $N = J$.
:::

::: exercise exr:acmp-compute {level=2 compute=true}
Esegui l'@alg:acmp-newton su $f = x^2 + 1$, $p = 5$ e $a = 2$ per $n = 2, \dots, 6$. Poi calcola le prime sei cifre della radice con l'@alg:acmp-digits (con $b = 1$), e confronta. Quante volte bisogna calcolare $f$ nel caso $n = 1000$?
:::

::: exercise exr:acmp-lean {level=2 lean=true}
Dimostra il teorema dell'intersezione di Krull per un anello locale noetheriano con Mathlib.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ := by
  sorry
```
:::
