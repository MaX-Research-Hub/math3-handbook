---
title: Esercizi
source: content/G9-differential-topology/03-intersection-mod-2/exercises.md
source_hash: "9e1c09a5"
translator: agent
reviewed_by: ""
---

::: exercise exr:mint-great-circles {level=1}
Siano $C_1 \neq C_2$ due circonferenze massime su $S^2$.

1. Dimostra che sono trasversali, e trova $C_1 \cdot C_2$ e $C_1 \cdot C_1$.
2. Le loro immagini in $\mathbb{R}P^2$ sono due rette che si incontrano una volta. Perché questo non contraddice la parte 1?
:::

::: exercise exr:mint-circle-plane {level=1}
Quanti punti in comune può avere una circonferenza e un piano in $\mathbb{R}^3$? In quali casi sono trasversali? Confronta con l'@ex:mint-plane-curves.
:::

::: exercise exr:mint-torus-self {level=1}
Sia $f$ un laccio di classe $(2, 1)$ sul toro.

1. Calcola $I_2(f, f)$, e trova un laccio omotopo a $f$ che non incontra $f$, per $f$ rettilineo.
2. Per quali classi $(c, d)$ è il numero di intersezione tra $f$ e un laccio di classe $(c, d)$ uguale a $1$?
3. Quali lacci hanno numero $0$ con ogni laccio?
:::

::: exercise exr:mint-two-colours {level=1}
Una curva chiusa $f \colon S^1 \to \mathbb{R}^2$ è liscia con $f' \neq \mathbf{0}$, e si incontra in un numero finito di punti. Assegna a ogni regione del complementare un colore, rosso o blu, in modo che le due regioni lungo ogni arco della curva abbiano colori diversi. Dimostra che la tua regola funziona.
:::

::: exercise exr:mint-lean-parity {level=1 lean=true}
Dimostra in Lean i due fatti alla base del numero di punti terminali.

1. In un grafo finito in cui ogni vertice ha grado $1$ o $2$, il numero di vertici di grado $1$ è pari.
2. Un numero finito di intervalli chiusi disgiunti $[a_i, b_i]$ con $a_i < b_i$ ha un numero pari di punti terminali.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  sorry

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  sorry
```
:::

::: exercise exr:mint-homotopy-point {level=2}
Sia $X$ compatta senza bordo, $\dim X = \dim N$, e sia $y$ un valore regolare delle applicazioni lisce omotope $g_0, g_1 \colon X \to N$.

1. Dimostra la parte 1 del @thm:mint-homotopy per $Z = \{y\}$ senza il @cor:trnv-fixed-boundary. Sposta il punto $y$ invece dell'omotopia, usando il @lem:pou-stack e il teorema di Sard.
2. Per $X = S^1$, $N = \mathbb{R}$ e $y = 0$ trova un'omotopia liscia $G$ tale che $0$ sia un valore regolare di $g_0$ e $g_1$, ma $G^{-1}(0)$ non sia una varietà.
:::

::: exercise exr:mint-core-complement {level=2}
1. Dimostra che il complementare del nucleo nel nastro di Möbius $E_1$ è connesso.
2. Sia $C$ una curva a un lato in una superficie connessa $N$. Dimostra che $N \setminus C$ è connesso.
:::

::: exercise exr:mint-mobius-sphere {level=2}
1. Sia $S \subset S^3$ una superficie compatta senza bordo. Supponi che $S$ contenga una curva a un lato $C$. Spingi $C$ lungo il fibrato normale di $S$ in $S^3$ fino a ottenere un laccio che incontra $S$ esattamente una volta, e ricava una contraddizione. Non usare il @thm:mint-separation.
2. Dimostra che $S^1 \times S^2$ ha una sottovarietà che è una bottiglia di Klein.
:::

::: exercise exr:mint-loops {level=2}
Sia $N$ una superficie senza bordo, e siano $f, g \colon S^1 \to N$ lacci con $I_2(f, g) = 1$. Dimostra:

1. né $f$ né $g$ è omotopo a un'applicazione costante;
2. non esiste un laccio $h$ tale che $f$ sia omotopo a $z \mapsto h(z^2)$.
:::

::: exercise exr:mint-no-antipode {level=2}
Sia $n \geq 1$ e sia $f \colon S^n \to S^n$ continua con $f(\mathbf{x}) \neq -\mathbf{x}$ per ogni $\mathbf{x}$. Dimostra che $\deg_2 f = 1$. Vale anche il viceversa?
:::

::: exercise exr:mint-antipodal {level=2}
Sia $n \geq 1$. Dimostra che l'applicazione antipodale di $S^n$ non è omotopa a un'applicazione costante. Deduci che ogni applicazione continua $f \colon S^n \to S^n$ con $\deg_2 f = 0$ ha un punto con $f(\mathbf{x}) = \mathbf{x}$ e un punto con $f(\mathbf{x}) = -\mathbf{x}$.
:::

::: exercise exr:mint-square-root {level=2}
Sia $m \geq 2$ un intero. Dimostra che non esiste un'applicazione continua $s \colon S^1 \to S^1$ con $s(z)^m = z$ per ogni $z$ se $m$ è pari. Che cosa dà l'argomento per $m = 3$?
:::

::: exercise exr:mint-ray-torus {level=2 compute=true}
Sia $T$ il toro formato da tutti i punti con $(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$. Dividi il quadrato dei due angoli in $n \times k$ rettangoli e ognuno di essi in due triangoli. Si ottiene una maglia chiusa i cui vertici stanno su $T$.

1. Prendi $10000$ punti casuali nella scatola $|x|, |y| \leq 3.2$, $|z| \leq 1.2$. Confronta la risposta dell'@alg:mint-ray-parity con il segno di $(\sqrt{x^2 + y^2} - 2)^2 + z^2 - 1$, per le maglie $12 \times 6$, $24 \times 12$ e $48 \times 24$. Quanti punti differiscono?
2. La maglia non è il toro. Trova un $\delta$ per ogni maglia tale che le due risposte debbano coincidere in ogni punto la cui distanza da $T$ è maggiore di $\delta$, e dimostralo.
:::

::: exercise exr:mint-diagonal-euler {level=3}
Sia $M$ una varietà compatta senza bordo di dimensione $1$ o $2$, con la diagonale $\Delta \subset M \times M$. Dimostra che $\Delta \cdot \Delta \equiv \chi(M) \pmod 2$. Per una superficie prendi una triangolazione liscia, e su ogni triangolo con coordinate baricentriche $b_0, b_1, b_2$ il campo vettoriale con
$$ \dot b_i = b_i (b_i - b_0^2 - b_1^2 - b_2^2) . $$
:::

::: exercise exr:mint-projective-boundary {level=3}
Sia $n \geq 2$ pari. Dimostra che $\mathbb{R}P^n$ non è il bordo di una varietà compatta. Supponi che $\mathbb{R}P^n = \partial W$, incolla due copie di $W$ lungo il bordo, e usa la @prop:pdual-odd-euler. Che cosa succede per $n = 1$ e $n = 3$?
:::

::: exercise exr:mint-odd-polynomial {level=3}
1. Deduci dalla @prop:mint-bezout che un polinomio a coefficienti reali di grado dispari ha una radice reale.
2. Siano $q_1, \dots, q_n$ polinomi a coefficienti reali in $n$ variabili di gradi dispari $d_1, \dots, d_n$. Supponi che le parti omogenee di grado massimo abbiano solo $\mathbf{0}$ come zero comune in $\mathbb{R}^n$. Dimostra che $q_1, \dots, q_n$ hanno uno zero comune in $\mathbb{R}^n$.
3. Dimostra con un esempio che la condizione sulle parti di grado massimo è necessaria.
:::

::: exercise exr:mint-lusternik {level=3}
1. Sia $S^2 = F_1 \cup F_2 \cup F_3$ con insiemi chiusi $F_i$. Dimostra che uno di essi contiene due punti antipodali. Enuncia e dimostra lo stesso risultato per $S^n$ e $n + 1$ insiemi chiusi.
2. Copri $S^2$ con quattro insiemi chiusi tali che nessuno contenga due punti antipodali.
:::

::: exercise exr:mint-necklace {level=4 source=matousek2003}
Una collana aperta ha grani di $m$ colori, con un numero pari di grani per ogni colore. Due ladri vogliono tagliarla tra i grani e dividersi i pezzi in modo che tutti e due ricevano lo stesso numero di grani di ogni colore. Dimostra che $m$ tagli bastano. Prima consenti tagli attraverso i grani: un punto $\mathbf{x} \in S^m$ dà $m + 1$ pezzi delle lunghezze $x_0^2, \dots, x_m^2$ (per una collana di lunghezza $1$), e i segni dei $x_j$ determinano i proprietari.
:::

## Approfondimento

- Un amico disegna una lunga curva chiusa aggrovigliata e mette una moneta da qualche parte. Puoi appoggiare un solo bastoncino rigido sulla carta. Come fai a scoprire se la moneta è dentro? Che cosa fai se il bastoncino tocca la curva o sta su un incrocio?
- Taglia un nastro di Möbius di carta lungo il nucleo, e poi un anello lungo il suo nucleo. Quanti pezzi ottieni? Spiega tutti e due i risultati con $C \cdot C$.
- Un panino ha pane, formaggio e prosciutto. Quale parte dell'enunciato sulla suddivisione a metà cambia se consenti un taglio piegato, per esempio due semipiani con un bordo comune? Quanti insiemi speri di dividere a metà? Da' una ragione e indica che cosa servirebbe per una dimostrazione.

*Progetto.* Scrivi un programma per poligoni nel piano che colora le regioni di una curva chiusa come nella @fig:mint-winding, pixel per pixel, con il test del raggio. Confronta il tempo e gli errori della spinta esatta con quelli dei numeri in virgola mobile, per un poligono con vertici sui pixel.
