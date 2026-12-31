---
title: Esercizi
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/exercises.md
source_hash: "84084672"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:mrat-conic {level=1}
Dimostra che $[s : t] \mapsto [s^2 : st : t^2]$ è un isomorfismo da $\mathbb{P}^1$ alla conica $xz = y^2$ in $\mathbb{P}^2$, in ogni caratteristica. Scrivi l'inversa con due formule. Una di esse definisce l'inversa su tutta la conica?
:::

::: exercise exr:mrat-cusp-domain {level=1}
Sia $Y = V(y^2 - x^3) \subseteq \mathbb{A}^2$. Trova il dominio di definizione della funzione razionale $y/x$ su $Y$. $(y/x)^2$ è definita in più punti?
:::

::: exercise exr:mrat-segre-image {level=1}
Sia $\sigma$ l'embedding di Segre di $\mathbb{P}^1 \times \mathbb{P}^1$ in $\mathbb{P}^3$ con immagine $xw = yz$. Trova le equazioni delle immagini di $\{ [1 : 2] \} \times \mathbb{P}^1$, di $\mathbb{P}^1 \times \{ [1 : 2] \}$ e della diagonale. Quali di esse sono rette?
:::

::: exercise exr:mrat-node-inverse {level=1}
L'applicazione $\varphi(t) = (t^2 - 1, t^3 - t)$ va da $\mathbb{A}^1$ alla cubica nodale $C = V(y^2 - x^3 - x^2)$. Trova un'applicazione razionale $C \dashrightarrow \mathbb{A}^1$ che sia inversa di $\varphi$. Sia $\operatorname{char} k \ne 2$. Dimostra che questa inversa non è definita in $(0, 0)$.
:::

::: exercise exr:mrat-line-minus-point {level=2}
Dimostra che $\mathbb{A}^1 \setminus \{ 0 \}$ è affine e non isomorfo a $\mathbb{A}^1$. Poi trova tutti gli isomorfismi da $\mathbb{A}^1 \setminus \{ 0 \}$ a se stesso.
:::

::: exercise exr:mrat-line-to-affine {level=2}
Non usare il @thm:mrat-complete in questo esercizio.

1. Dimostra che ogni funzione regolare su $\mathbb{P}^1$ è costante. Usa le sue restrizioni ai due pezzi affini standard.
2. Concludi che ogni morfismo da $\mathbb{P}^1$ a una varietà affine è costante.
3. Dimostra che ogni morfismo da $\mathbb{P}^n$ a una varietà affine è costante.
:::

::: exercise exr:mrat-graph {level=2}
Dimostra la @prop:mrat-graph.
:::

::: exercise exr:mrat-cremona-line {level=2}
Sia $\kappa$ la trasformazione di Cremona quadratica, e sia $L$ la retta $ax + by + cz = 0$ in $\mathbb{P}^2$. Trova l'immagine di $L \cap \operatorname{dom} \kappa$ e la sua chiusura in questi casi: $abc \ne 0$; esattamente uno tra $a, b, c$ è $0$; esattamente due di essi sono $0$. Quali rette hanno una retta come chiusura della loro immagine?
:::

::: exercise exr:mrat-complement {level=2}
Sia $F$ una forma non nulla di grado $d \ge 1$ in $S = k[x_0, \dots, x_n]$, e sia $X = \mathbb{P}^n \setminus V(F)$.

1. Sia $n = 2$ e $F = xy - z^2$. Per l'@eq:mrat-hyperplane-section, $\nu_2$ manda $X$ in un sottoinsieme chiuso di $\mathbb{P}^5 \setminus H_F \cong \mathbb{A}^5$. Scegli coordinate su questo $\mathbb{A}^5$, scrivile come funzioni su $X$, e trova le equazioni del sottoinsieme chiuso.
2. Dimostra che le funzioni regolari su $X$ sono i quozienti $G/F^m$ con $m \ge 0$ e $G$ una forma di grado $md$.
3. Sia $n \ge 1$ e $F = x_0x_1$. Dimostra che $X$ non è isomorfo a $\mathbb{A}^n$.
:::

::: exercise exr:mrat-quadric-plane {level=3}
1. Siano $F, G \in k[x, y, z]$ forme di gradi $m, n \ge 1$. Dimostra che $V(F, G) \subseteq \mathbb{P}^2$ non è vuoto. Suggerimento: supponi che sia vuoto e stima la dimensione della parte di grado $d$ dell'ideale $(F, G)$ per $d$ grande.
2. Dimostra che $\mathbb{P}^1 \times \mathbb{P}^1$ e $\mathbb{P}^2$ sono birazionali.
3. Dimostra che $\mathbb{P}^1 \times \mathbb{P}^1$ e $\mathbb{P}^2$ non sono isomorfi.
:::

::: exercise exr:mrat-to-affine {level=3}
Dimostra la @prop:mrat-to-affine.
:::

::: exercise exr:mrat-curve-extend {level=3}
1. Sia $X \subseteq \mathbb{P}^m$ una varietà proiettiva. Dimostra che ogni applicazione razionale $\mathbb{P}^1 \dashrightarrow X$ è un morfismo, cioè il suo dominio è $\mathbb{P}^1$.
2. Dimostra che questo è falso per $\mathbb{P}^2$ al posto di $\mathbb{P}^1$, e per $\mathbb{A}^1$ al posto di $X$.
:::

::: exercise exr:mrat-pgl2 {level=3}
Dimostra che ogni isomorfismo da $\mathbb{P}^1$ a se stesso ha la forma $[s : t] \mapsto [as + bt : cs + et]$ con $ae - bc \ne 0$. Non usare l'@exr:mrat-pgln.
:::

::: exercise exr:mrat-resultant {level=3}
Siano $m, n \ge 1$. Una coppia di forme binarie $F = \sum a_is^{m - i}t^i$ e $G = \sum b_js^{n - j}t^j$ è un punto di $\mathbb{A}^{m + n + 2}$. Sia $R$ l'insieme delle coppie che hanno uno zero comune in $\mathbb{P}^1$.

1. Dimostra con il @thm:mrat-complete che $R$ è chiuso.
2. Sia $\operatorname{Res}(F, G)$ il determinante dell'applicazione lineare $S_{n - 1} \times S_{m - 1} \to S_{m + n - 1}$, $(A, B) \mapsto AF + BG$, nelle basi dei monomi. Dimostra che $R$ è l'ipersuperficie $\operatorname{Res} = 0$, anche per coppie con $a_0 = 0$ o $b_0 = 0$.
3. Confronta $\operatorname{Res}$ con il risultante di due polinomi in A5 (@def:splf-resultant). Che cosa può mancare nel risultante di $F(s, 1)$ e $G(s, 1)$?
:::

::: exercise exr:mrat-pgln {level=4 source=harris1992}
1. Sia $\varphi : \mathbb{P}^n \dashrightarrow \mathbb{P}^m$ un'applicazione razionale. Dimostra che esistono forme $F_0, \dots, F_m$ dello stesso grado e senza fattore comune che danno $\varphi$ su un aperto non vuoto, e che sono uniche a meno di una costante comune. Dimostra che $\operatorname{dom} \varphi$ è l'insieme dove non tutte si annullano.
2. Dimostra che ogni isomorfismo da $\mathbb{P}^n$ a se stesso è dato da una matrice invertibile, quindi che il gruppo di questi isomorfismi è $\mathrm{PGL}_{n + 1}(k)$.
:::

::: exercise exr:mrat-cubic-threefold {level=4 source=clemensgriffiths1972}
Sia $\operatorname{char} k \ne 2$, e sia $X = V(F) \subseteq \mathbb{P}^4$ un'ipersuperficie cubica *liscia*: la forma $F$ di grado $3$ e le sue cinque derivate parziali non hanno uno zero comune. Supponi che $X$ contenga una retta $L$. (Ogni ipersuperficie cubica di $\mathbb{P}^4$ contiene rette.) Dimostra che $X$ è unirazionale, con questi passi.

1. Dimostra che $X$ è irriducibile e non contiene piani.
2. Scegli coordinate $[s : t : y]$ con $y = (y_1, y_2, y_3)$ tali che $L$ sia data da $y = 0$. Dimostra che
$$ F = a s^2 + b st + c t^2 + d s + e t + f , $$ {#eq:mrat-threefold}
dove $a, b, c$ sono forme lineari in $y$, $d, e$ sono forme di grado $2$, e $f$ è una forma di grado $3$. Dimostra che $\ell_p = as^2 + bst + ct^2$ non è mai la forma nulla in $y$, qualunque sia $p = [s : t] \in L$.
3. Sia $p \in L$ e $\ell_p(y) = 0$ con $y \ne 0$. Dimostra che una retta per $p$ e un punto $[u : v : y]$ incontra $X$ in $p$ almeno due volte, e trova il suo terzo punto comune con $X$. Costruisci un'applicazione razionale $\mathbb{A}^4 \dashrightarrow X$ a partire da questo.
4. Un piano che contiene $L$ incontra $X$ in $L$ e in una conica. Dimostra che questa conica è irriducibile per almeno un piano.
5. Dimostra che l'applicazione del passo 3 è dominante.
:::

::: exercise exr:mrat-quadric-f7 {level=2 compute=true}
Scrivi un programma per le applicazioni $\pi$ e $\rho$ dell'@eq:mrat-segre-plane su $\mathbb{F}_7$. Per ogni punto del piano, elenca i punti della quadrica $xw = yz$ che $\pi$ manda lì, e la sua immagine con $\rho$. In quali punti le applicazioni non sono una biiezione? Verifica i numeri a mano.
:::

::: exercise exr:mrat-segre-lean {level=2 lean=true}
Dimostra che l'applicazione di Segre di $\mathbb{P}^1 \times \mathbb{P}^1$ è iniettiva, in coordinate su un campo qualsiasi: se $a'_ib'_j = c\,a_ib_j$ per tutti $i, j \in \{ 0, 1 \}$ con $c \ne 0$ e vettori non nulli $a, a', b, b'$, allora $a'$ è un multiplo non nullo di $a$. Poi dimostralo in Lean.

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché una funzione senza poli su $\mathbb{P}^1$ è costante, mentre $\mathbb{A}^1$ ha molte funzioni di questo tipo. Dove usi il punto all'infinito?
- Discuti con il tuo gruppo: un morfismo ha un valore in ogni punto, mentre un'applicazione razionale può mancare in alcuni punti. Trova esempi in cui una seconda formula dà il valore mancante, ed esempi in cui nessuna formula può farlo. Come dimostri il secondo caso?
- Spiega l'idea principale con parole tue: perché il campo delle funzioni razionali conosce quasi tutto su una varietà, e che cosa dimentica? Usa la retta, la circonferenza e la cubica cuspidale.
- Progetto: scegli una quadrica con un punto razionale, per esempio l'iperboloide $x^2 + y^2 = z^2 + 1$. Scrivi un programma che elenchi punti razionali su di essa usando l'@alg:mrat-param, e disegnali. Mostra agli altri il disegno e tre punti che possono verificare a mano.
