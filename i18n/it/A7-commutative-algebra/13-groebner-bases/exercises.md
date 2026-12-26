---
title: Esercizi
source: content/A7-commutative-algebra/13-groebner-bases/exercises.md
source_hash: "368836f9"
translator: agent
reviewed_by: ""
---

In questi esercizi $k$ è un campo e $P = k[x_1, \dots, x_n]$, con $x_1 > \dots > x_n$ e $x > y > z$ in ogni ordine monomiale, se non è indicato un altro ordine delle variabili.

::: exercise exr:grob-order-quadrics {level=1}
Scrivi i sei monomi di grado $2$ in $x, y, z$ dal più grande al più piccolo in lex, grlex e grevlex. Quali due dei tre elenchi sono uguali, e quali monomi cambiano posto nel terzo?
:::

::: exercise exr:grob-two-remainders {level=1}
Lavora in grlex. Scrivi tutti i passi della divisione di $x^2y + xy^2 + y^2$ per $xy - 1$ e $y^2 - 1$, in entrambi gli ordini dell'elenco. Poi dividi $x^2y^2$ per gli stessi due polinomi in entrambi gli ordini. Trova un elemento di $(xy - 1, y^2 - 1)$ a partire dai due resti di $x^2y^2$.
:::

::: exercise exr:grob-leading {level=1}
Sia $I = (y - x^2, z - x^3)$. Trova i termini direttori dei due generatori in lex e in grlex con $x > y > z$, e in lex con $z > y > x$. In quali casi generano $\operatorname{in}(I)$?
:::

::: exercise exr:grob-well-ordered {level=2}
1. Sia $>$ un ordine totale sui monomi di $P$ con la proprietà 1 della @def:grob-monomial-order. Dimostra che $>$ è un buon ordine esattamente quando $x^\alpha \ge 1$ per ogni monomio $x^\alpha$.
2. In $k[x, y]$ poni $x^ay^b > x^cy^d$ quando $a + b\sqrt{2} > c + d\sqrt{2}$. Dimostra che questo è un ordine monomiale. Dove si colloca $y$ tra le potenze di $x$?
:::

::: exercise exr:grob-unique-remainder {level=2}
Fissa un ordine monomiale e un ideale $I$ di $P$, e sia $W$ il sottospazio vettoriale su $k$ generato dai monomi standard.

1. Dimostra che $P = I \oplus W$, e che il resto modulo $I$ è la proiezione di $P$ su $W$. Quindi è $k$-lineare in $f$. Dimostra anche che $fg$ e il prodotto dei resti di $f$ e $g$ hanno lo stesso resto.
2. Sia $G$ un insieme finito di elementi non nulli di $I$. Supponi che ogni $f \in I$ abbia resto $0$ nella divisione per $G$, per un certo ordine di $G$, che può dipendere da $f$. Dimostra che $G$ è una base di Gröbner di $I$.
:::

::: exercise exr:grob-s-pair {level=2}
Calcola l'S-polinomio di $xy - 1$ e $y^2 - 1$ in lex, e il suo resto nella divisione per i due polinomi. Perché questo mostra che non formano una base di Gröbner dell'ideale che generano? Per quali $a, b \in k$ l'insieme $\{xy - a, y^2 - b\}$ è una base di Gröbner?
:::

::: exercise exr:grob-reduced-example {level=2}
Sia $I = (xy - 1, y^2 - 1)$ in $k[x, y]$ con lex. Dimostra che la base di Gröbner ridotta è $\{x - y, y^2 - 1\}$. Trova $\dim_k k[x, y]/I$, e il resto modulo $I$ di $x^2y + xy^2 + y^2$, di $x + y + 1$ e di $2x + 1$.
:::

::: exercise exr:grob-node {level=2}
Sia $I = (x - t^2 + 1,\ y - t^3 + t)$ in $k[t, x, y]$. Trova la base di Gröbner ridotta in lex con $t > x > y$, e concludi che $I \cap k[x, y] = (x^3 + x^2 - y^2)$. Quali due valori di $t$ danno il nodo della curva $y^2 = x^3 + x^2$, se $2 \ne 0$ in $k$?
:::

::: exercise exr:grob-quotient {level=2}
Sia $I$ un ideale di $P$ e sia $f \in P$ non nullo. Dimostra che $(I : f) = \{g/f : g \in I \cap (f)\}$, e che $h_1/f, \dots, h_s/f$ generano $(I : f)$ se $h_1, \dots, h_s$ generano $I \cap (f)$. Calcola $(I : x)$ e $(I : y)$ per $I = (x^2, xy)$ in $k[x, y]$.
:::

::: exercise exr:grob-division {level=3}
Nel @thm:grob-division i quozienti non sono unici. Siano $f_1, \dots, f_s$ non nulli. Dimostra che per ogni $f \in P$ esiste una scelta unica di $q_1, \dots, q_s, r$ con $f = \sum_i q_i f_i + r$ e con queste due proprietà. Nessun termine di $r$ è divisibile per un $\mathrm{LM}(f_i)$. Per ogni $j < i$, nessun termine di $q_i\,\mathrm{LM}(f_i)$ è divisibile per $\mathrm{LM}(f_j)$. Concludi che i quozienti e il resto nella divisione per un elenco fissato sono $k$-lineari in $f$.
:::

::: exercise exr:grob-criterion {level=3}
Siano $g_1, \dots, g_s \in P$ non nulli, e sia $L_{ij}$ il minimo comune multiplo di $\mathrm{LM}(g_i)$ e $\mathrm{LM}(g_j)$. Chiama la coppia $(i, j)$ *buona* se $S(g_i, g_j) = \sum_l a_l g_l$ con $\mathrm{LM}(a_l g_l) < L_{ij}$ ogni volta che $a_l \ne 0$.

1. Dimostra che una coppia è buona se $S(g_i, g_j)$ ha una rappresentazione standard. Dimostra che $\{g_1, \dots, g_s\}$ è una base di Gröbner di $(g_1, \dots, g_s)$ se tutte le coppie sono buone.
2. Supponi che $\mathrm{LM}(g_l)$ divida $L_{ij}$, e che le coppie $(i, l)$ e $(l, j)$ siano buone. Dimostra che $(i, j)$ è buona. Per i cinque polinomi $g_1, \dots, g_5$ della @fig:grob-buchberger, trova cinque coppie che non serve controllare.
:::

::: exercise exr:grob-reduced {level=3}
1. Sia $G$ una base di Gröbner di $I$. Rimuovi prima un elemento $g$ ogni volta che $\mathrm{LM}(g)$ è divisibile per $\mathrm{LM}(g')$ per un altro $g' \in G$. Poi sostituisci gli elementi uno dopo l'altro con i loro resti nella divisione per gli altri, e rendili monici. Dimostra che il risultato è la base di Gröbner ridotta.
2. Stabilisci se $(y - x^2, z - x^3)$ e $(x^2 - y, xy - z)$ sono uguali in $k[x, y, z]$.
3. Sia $K$ un campo che contiene $k$, e sia $IK$ l'ideale di $K[x_1, \dots, x_n]$ generato da $I$. Dimostra che $I$ e $IK$ hanno la stessa base di Gröbner ridotta, e che $IK \cap P = I$.
:::

::: exercise exr:grob-elimination {level=3}
Sia $0 < l < n$. Un ordine monomiale su $P$ ha la *proprietà di eliminazione* per $l$ se ogni monomio che contiene una delle variabili $x_1, \dots, x_l$ è maggiore di ogni monomio in $x_{l + 1}, \dots, x_n$.

1. Dimostra che il @thm:grob-elimination vale per un ordine di questo tipo e per questo $l$.
2. Confronta prima il grado totale in $x_1, \dots, x_l$, e in caso di uguaglianza usa grevlex. Dimostra che questo è un ordine monomiale con la proprietà di eliminazione per $l$.
3. L'ideale $(y - x^2, z - x^3)$ ha base di Gröbner ridotta $\{x^2 - y, xy - z, y^2 - xz\}$ in grevlex con $x > y > z$. Dimostralo, e confronta i suoi elementi in $k[y, z]$ con l'ideale $I_1$.
:::

::: exercise exr:grob-finite {level=3}
Sia $G$ una base di Gröbner di un ideale $I \ne P$.

1. Dimostra che $P/I$ ha dimensione finita su $k$ esattamente quando per ogni $i$ una certa potenza di $x_i$ è il monomio direttore di un elemento di $G$.
2. In questo caso dimostra che $I$ ha al più $\dim_k P/I$ zeri in $\overline{k}^n$. Per $m$ punti distinti trova polinomi su $\overline{k}$ che valgono $1$ in uno di essi e $0$ negli altri.
3. Trova gli zeri di $(x^3 - y^2, xy^2 - x)$ in $\overline{k}^2$, e confronta il loro numero con la dimensione $8$ della @fig:grob-staircase. Supponi che $6 \ne 0$ in $k$.
:::

::: exercise exr:grob-buchberger-thesis {level=4 source=buchberger1965}
Leggi come nelle Sezioni 5 e 6 della tesi di Buchberger si passa da tutti i prodotti di monomi alle coppie di generatori, e quali coppie si possono saltare.

1. Dimostra la sua regola: se $\mathrm{LM}(f)$ e $\mathrm{LM}(g)$ non hanno variabili in comune, allora $S(f, g)$ ha una rappresentazione standard per $f$ e $g$.
2. Il primo esempio della tesi è l'ideale $(x^2 - 2y + x,\ xz - z,\ z^2 - 2z + y)$ di $\mathbb{Q}[x, y, z]$, con altri nomi per le variabili. Esegui l'algoritmo in grlex, ed elenca le coppie che la regola salta. Trova la base di Gröbner ridotta e una base di $\mathbb{Q}[x, y, z]/I$.
:::

::: exercise exr:grob-mayr-meyer {level=4 source=mayrmeyer1982}
1. Per $n \ge 2$ e $d \ge 2$ sia $I = (x_1 - x_2^d,\ x_2 - x_3^d,\ \dots,\ x_{n - 1} - x_n^d)$. Trova le basi di Gröbner ridotte in lex e in grevlex, e il grado massimo in ciascun caso.
2. Il grado nel punto 1 è esponenziale in $n$. Leggi come Mayr e Meyer ottengono gradi doppiamente esponenziali in $n$. Confronta la loro limitazione inferiore con la limitazione superiore dell'@eq:nlst-hermann.
:::

::: exercise exr:grob-compute {level=2 compute=true}
Scrivi un programma per l'algoritmo di Buchberger con coefficienti razionali. Calcola la base di Gröbner ridotta di $(y - x^2, z - x^3)$ in lex con $x > y > z$, e confrontala con l'@eq:grob-cubic-lex. Poi calcolala in lex con $z > y > x$. Spiega perché le due basi hanno grandezze così diverse.
:::

::: exercise exr:grob-lean {level=2 lean=true}
Dimostra il @thm:grob-division in Lean con Mathlib. In Mathlib `m.degree f` è l'esponente di $\mathrm{LM}(f)$ per l'ordine monomiale `m`, ed è $0$ per $f = 0$. Il simbolo `≼[m]` confronta gli esponenti nell'ordine `m`, e `≤` sugli esponenti significa che un monomio divide l'altro.

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  sorry
```
:::
