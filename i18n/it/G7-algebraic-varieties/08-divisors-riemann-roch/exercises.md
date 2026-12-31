---
title: Esercizi
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/exercises.md
source_hash: "69aba3ed"
translator: agent
reviewed_by: ""
---

::: exercise exr:cdiv-line-function {level=1}
Sia $f = (t^2 - 1)/t^3$ su $\mathbb{P}^1$.

1. Trova $\operatorname{div} f$ se $\operatorname{char} k \ne 2$, e se $\operatorname{char} k = 2$.
2. Quali funzioni $g \in k(t)$ hanno divisore $2\operatorname{div} f + [0] - [\infty]$?
:::

::: exercise exr:cdiv-line-spaces {level=1}
Sia $D$ un divisore su $\mathbb{P}^1$. Trova una base di $L(D)$ e dimostra che $l(D) = \max(0, \deg D + 1)$. Non usare un teorema sul genere.
:::

::: exercise exr:cdiv-quintic {level=1}
Sia $C$ una curva piana liscia di grado $5$, e sia $H$ una sezione con una retta. Per il @thm:cdiv-plane-genus il genere è $6$, e $2H$ è un divisore canonico.

1. Trova $l(mH)$ per ogni $m \in \mathbb{Z}$, contando le forme e mediante il teorema di Riemann-Roch.
2. Per ogni $p \in C$ trova una funzione su $C$ di grado $4$ mediante due rette per $p$.
:::

::: exercise exr:cdiv-line-differentials {level=1}
Sia $t$ la coordinata di $\mathbb{P}^1$, in qualsiasi caratteristica.

1. Trova il divisore di $dt$. Dimostra che ogni differenziale razionale non nullo su $\mathbb{P}^1$ ha un polo.
2. Trova tutti i differenziali razionali che hanno al più poli semplici in $0$, $1$ e $\infty$ e nessun altro polo.
:::

::: exercise exr:cdiv-inequivalent {level=2}
Sia $C$ una curva proiettiva liscia di genere $g \ge 1$. Per il @cor:cdiv-one-pole due punti distinti di $C$ non sono mai linearmente equivalenti. Invece somme e multipli di punti possono essere equivalenti.

1. Siano $p, q, r$ tre punti distinti di $C$ con $p + q \sim 2r$. Dimostra che $k(C)$ è un'estensione di grado $2$ di un campo $k(f)$, e che $r$ è un punto di ramificazione di $f$.
2. Sia $\operatorname{char} k = 0$, e siano $p \ne q$ punti di $C$ con $np \sim nq$ per un qualche $n \ge 1$. Scegli $f$ con $\operatorname{div} f = np - nq$. Dimostra che $n \ge 2$, e che la somma di $e_s - 1$ su tutti i punti $s \ne p, q$ è $2g$ per il morfismo $f$.
:::

::: exercise exr:cdiv-two-projections {level=2}
Sia $C$ la curva proiettiva $y^2 = x^3 - x$ con $\operatorname{char} k \ne 2$. La funzione $x$ è un morfismo $C \to \mathbb{P}^1$ di grado $2$ con i quattro punti di diramazione $0, 1, -1, \infty$, come nell'@ex:cdiv-double-covering.

1. Anche la funzione $y$ è un morfismo $C \to \mathbb{P}^1$. Trovane il grado, i punti di diramazione e tutti gli indici di ramificazione. Il risultato dipende dal fatto che $\operatorname{char} k = 3$ oppure no.
2. Verifica l'@eq:cdiv-hurwitz per $y$ in caratteristica $0$. Vale per $y$ in caratteristica $3$?
:::

::: exercise exr:cdiv-bound {level=2}
Dimostra la @prop:cdiv-bound: se $\deg D \ge -1$, allora $l(D) \le \deg D + 1$, e $l(D)$ è finito per ogni $D$. Poi dimostra: se $l(D) = \deg D + 1$ vale per un divisore $D$ con $\deg D \ge 1$, allora $C \cong \mathbb{P}^1$.
:::

::: exercise exr:cdiv-third-point {level=2}
1. Sia $C$ la curva $y^2 = x^3 - x$, $\operatorname{char} k \ne 2$, e sia $q = (a, b)$ un punto di $C$ con $a \ne 0$. Trova il terzo punto $r$ sulla retta per $p = (0, 0)$ e $q$. Per quali $q$ si ha $r = q$?
2. Sia $C$ una cubica piana liscia qualsiasi. Siano $p, q \in C$, e sia $r$ il terzo punto sulla loro retta, con la retta tangente se $p = q$. Dimostra che $|p + q|$ è formato dai divisori $p' + q'$ per cui $p' + q' + r$ è una sezione con una retta.
:::

::: exercise exr:cdiv-genus-two {level=2}
Sia $C$ una curva di genere $2$.

1. Dimostra che $C$ ammette un morfismo di grado $2$ su $\mathbb{P}^1$.
2. Dimostra che è unico: se $f_1$ e $f_2$ sono funzioni di grado $2$ su $C$, allora $f_2 = (a + bf_1)/(c + df_1)$ con $a, b, c, d \in k$.
3. Quanti punti di diramazione ha in caratteristica $0$?
:::

::: exercise exr:cdiv-embedding {level=3}
Dimostra la @prop:cdiv-embedding. *Suggerimento:* usa le funzioni in $L(D - p)$ che non stanno in $L(D - p - q)$, e il @lem:cdiv-closed-embedding.
:::

::: exercise exr:cdiv-genus-one-cubic {level=3}
Sia $C$ una curva di genere $1$ e $O \in C$. Usa solo i numeri $l(nO)$ e i risultati fino alla Sezione 8.7.

1. Dimostra che esistono funzioni $x$ e $y$ con poli solo in $O$, di ordine $2$ e $3$ rispettivamente, tali che
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 , \qquad a_i \in k . $$ {#eq:cdiv-weierstrass}
2. Dimostra che $[1 : x : y]$ è un isomorfismo da $C$ alla cubica piana con questa equazione.
3. Sia $\operatorname{char} k \ne 2$. Dimostra che $C$ è isomorfa alla chiusura proiettiva di una curva $y^2 = h(x)$, dove $h$ ha grado $3$ e solo radici semplici.
:::

::: exercise exr:cdiv-cubic-classes {level=3}
Sia $C$ una curva di genere $1$ e $O \in C$.

1. Dimostra che $p \mapsto [p - O]$ è una biiezione da $C$ a $\operatorname{Cl}^0(C)$. Così $C$ acquista la struttura di gruppo abeliano con elemento zero $O$.
2. Sia $C$ una cubica piana liscia, e sia $3O$ una sezione con una retta. Dimostra che $p + q + r = 0$ in questo gruppo esattamente quando il divisore $p + q + r$ è una sezione con una retta.
3. Sia $C$ la curva $y^2 = x^3 - x$ con $\operatorname{char} k \ne 2$ e $O = [0 : 1 : 0]$. Trova $-p$ per $p = (a, b)$, e tutti i $p$ con $p + p = 0$.
:::

::: exercise exr:cdiv-lueroth {level=3}
Siano $C$ e $C'$ curve proiettive lisce di genere $g$ e $g'$.

1. Sia $g \ge 1$. Dimostra che nessun morfismo $C \to \mathbb{P}^1$ ha grado $1$, in qualsiasi caratteristica.
2. Sia $\operatorname{char} k = 0$, e sia $C \to C'$ un morfismo non costante. Dimostra che $g \ge g'$. Quindi non esiste un morfismo non costante da $\mathbb{P}^1$ a una curva di genere positivo.
3. Sia $\operatorname{char} k = 0$, e sia $M$ un campo con $k \subsetneq M \subseteq k(t)$. Dimostra che $M = k(s)$ per un qualche $s \in k(t)$.
:::

::: exercise exr:cdiv-gaps {level=3}
Sia $C$ di genere $g$ e $p \in C$. Un numero $n \ge 1$ è una *lacuna* in $p$ se nessuna funzione su $C$ ha un polo di ordine $n$ in $p$ e nessun altro polo.

1. Dimostra che esistono esattamente $g$ lacune in $p$ e che sono tutte al più $2g - 1$.
2. Sia $C$ una quartica piana liscia e supponi che la retta tangente in $p$ incontri $C$ in $p$ con molteplicità $m \in \{ 2, 3, 4 \}$. Trova le lacune in $p$ per ogni valore di $m$.
:::

::: exercise exr:cdiv-clifford {level=4 source=hartshorne1977}
Sia $K$ un divisore canonico su una curva di genere $g$. Sia $D$ un divisore con $l(D) \ge 1$ e $l(K - D) \ge 1$. Dimostra la disuguaglianza di Clifford $l(D) \le \frac{1}{2}\deg D + 1$.

1. Dimostra che $([f], [f']) \mapsto [ff']$ è un morfismo da $\mathbb{P}^r \times \mathbb{P}^s$ a $\mathbb{P}^{g - 1}$, dove $r = l(D) - 1$ e $s = l(K - D) - 1$. Dimostra che le sue fibre sono finite.
2. Deduci che $l(D) + l(K - D) \le g + 1$, e dimostra la disuguaglianza.
3. Sia $\operatorname{char} k \ne 2$, e sia $C$ il modello liscio di $y^2 = h(x)$, dove $h$ ha grado $2m + 1 \ge 3$ e solo radici semplici. Dimostra che la disuguaglianza è un'uguaglianza per $D = 2jO$ con $0 \le j \le m - 1$.
:::

::: exercise exr:cdiv-tate {level=4 source=tate1968}
In questo esercizio dimostri il teorema dei residui in qualsiasi caratteristica. Sia $V$ uno spazio vettoriale su $k(C)$ e $A \subseteq V$ un sottospazio su $k$. Chiamiamo $A$ *stabile* se $(fA + A)/A$ ha dimensione finita su $k$ per ogni $f \in k(C)$. Scegli una proiezione $k$-lineare $\pi : V \to A$ e poni $T_f(a) = \pi(fa)$ per $a \in A$. Un'applicazione lineare $X : A \to A$ con immagine di dimensione finita ha una traccia: è la traccia di $X$ su qualsiasi sottospazio di dimensione finita che contiene l'immagine.

1. Dimostra che $[T_f, T_g] = T_fT_g - T_gT_f$ ha immagine di dimensione finita. Poni $R_A(f, g) = \operatorname{Tr}[T_f, T_g]$, e dimostra che non dipende da $\pi$. Dimostra che $R_A = R_{A'}$ per $A \subseteq A'$ stabili con $\dim_k A'/A < \infty$.
2. Siano $A$ e $B$ stabili. Dimostra che $A \cap B$ e $A + B$ sono stabili, e che $R_A + R_B = R_{A \cap B} + R_{A + B}$.
3. Sia $V = k(C)$, $A = \mathcal{O}_{C,p}$, e sia $t$ un uniformizzante in $p$. Dimostra che $R_A(f, g)$ è il coefficiente di $t^{-1}$ nella serie di Laurent di $f \, dg/dt$. *Suggerimento:* prima tratta il caso $f = t^i$ e $g = t^j$.
4. Deduci che il residuo nella @def:cdiv-residue non dipende da $t$ in qualsiasi caratteristica.
5. Sia $V = \mathcal{R}$, $A = \mathcal{R}(0)$ e $B = k(C)$. Dimostra che $\sum_p\operatorname{Res}_p\omega = 0$ per ogni differenziale razionale $\omega$.
:::

::: exercise exr:cdiv-count-points {level=2 compute=true}
Sia $p > 3$ un primo. Per $a, b \in \mathbb{F}_p$ sia $n(a, b)$ il numero dei punti di $y^2 = x^3 + ax + b$ con coordinate in $\mathbb{F}_p$, insieme al punto $O$.

1. Scrivi un programma che calcoli $n(a, b)$ per tutte le cubiche lisce di questa forma su $\mathbb{F}_{13}$. Quante volte si presenta ogni numero? Quanto si allontanano i numeri da $p + 1 = 14$?
2. Dimostra che ci sono $p^2 - p$ coppie $(a, b)$ con una cubica liscia.
3. Sia $c \in \mathbb{F}_p$ non quadrato. Dimostra che $n(a, b) + n(c^2a, c^3b) = 2p + 2$. Che cosa ci dice questo sulla tabella e al valore medio?
:::

::: exercise exr:cdiv-lean {level=2 lean=true}
Sia $R$ un anello di valutazione discreta con campo delle frazioni $M$, e sia $t$ un uniformizzante. Dimostra che ogni $f \in M$ non nullo è un'unità di $R$ moltiplicata per una potenza $t^n$ con $n \in \mathbb{Z}$. Poi formalizzalo in Lean. In Mathlib un uniformizzante è un elemento irriducibile, e `IsDiscreteValuationRing.eq_unit_mul_pow_irreducible` tratta gli elementi di `R`.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché una funzione su $y^2 = x^3 - x$ non può avere un polo semplice e nessun altro polo, mentre una funzione sulla retta può farlo.
- Discuti con il tuo gruppo: il genere è stato definito qui come difetto, come conteggio delle condizioni sulle parti polari, e come dimensione di uno spazio di differenziali. Quale delle tre sceglieresti per calcolare il genere di una curva data?
- Spiega con parole tue l'idea principale: perché compare un secondo spazio di funzioni, $L(K - D)$, in una formula per la dimensione di $L(D)$?
- Progetto: prendi le curve $y^2 = x^5 + ax + b$ su $\mathbb{F}_p$ per alcuni primi piccoli e conta i loro punti come nell'@exr:cdiv-count-points, insieme al punto $O$. Come si confronta la distanza da $p + 1$ rispetto alle cubiche?
