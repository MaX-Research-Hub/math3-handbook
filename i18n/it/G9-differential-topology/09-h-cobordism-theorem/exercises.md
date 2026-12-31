---
title: Esercizi
source: content/G9-differential-topology/09-h-cobordism-theorem/exercises.md
source_hash: "27c5e0e1"
translator: agent
reviewed_by: ""
---

::: exercise exr:hcob-count {level=1}
Sia $W$ un h-cobordismo con $c_\lambda$ manici di indice $\lambda$ relativi a $V$.

1. Dimostra che $\sum_\lambda (-1)^\lambda c_\lambda = 0$.
2. Sia $\dim W = 6$ e siano tutti gli indici compresi tra $2$ e $4$. Quali ranghi hanno $D_3$ e $D_4$?
3. Siano tutti i manici di indice $3$ o $4$. Che cosa sai di $c_3$, $c_4$ e $D_4$?
:::

::: exercise exr:hcob-one-five {level=1}
Due manici di indice $\lambda$ e due manici di indice $(\lambda+1)$ hanno matrice $D_{\lambda+1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$.

1. Quali scorrimenti la portano alla matrice identità?
2. Scrivi $P$ e $P^{-1}$ come nell'@eq:hcob-basis.
3. Supponi che esista anche un manico di indice $\lambda + 2$. Qual è la sua colonna in $D_{\lambda+2}$?
:::

::: exercise exr:hcob-dimensions {level=1}
1. Sia $P$ una varietà di dimensione $6$ che contiene due sfere incorporate di dimensioni $r \leq s$ con $r + s = 6$. Per quali valori di $r$ e $s$ puoi usare il @thm:hcob-whitney-trick, e con quale condizione sui gruppi fondamentali?
2. Sia $\dim W = 6$ e $\lambda = 2$. Quali dimensioni hanno il livello $N_2$, le sfere di attaccamento del 3-manico e le sfere di cintura del 2-manico?
3. Quale ipotesi del trucco non è soddisfatta per $\dim W = 6$ e $\lambda = 3$?
:::

::: exercise exr:hcob-cylinder-pair {level=1}
Prendi l'anello $S^1 \times [0, 1]$ con $V = S^1 \times 0$. Disegna una decomposizione con una coppia che si cancella di indici $0$ e $1$, e una con una coppia di indici $1$ e $2$. Segna la sfera di attaccamento, la sfera di cintura e il loro punto comune in tutti e due i disegni, e scrivi le matrici.
:::

::: exercise exr:hcob-three-slides {level=2}
1. Porta $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ alla matrice identità con tre scorrimenti, ognuno con uno dei segni $\pm 1$.
2. Dimostra che nessun elenco di scorrimenti porta $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ alla matrice identità. Fallo con gli scorrimenti e un cambio di orientazione.
3. Che cosa fanno gli scorrimenti della parte 1 sulla base $e_1$, $e_2$ di $C_{\lambda+1}$?
:::

::: exercise exr:hcob-other-side {level=2}
Sia $W$ una varietà compatta orientata con $\partial W = V \sqcup V'$ e $H_*(W, V) = 0$.

1. Dimostra con il @thm:hndl-duality che $H_*(W, V') = 0$.
2. Dimostra lo stesso con le matrici di una decomposizione in manici e della sua duale.
3. Completa la dimostrazione dell'equivalenza delle condizioni 2 e 3 nella @prop:hcob-homology-form.
:::

::: exercise exr:hcob-contractible {level=2}
Sia $M$ una varietà compatta orientata di dimensione $n$, con $n \geq 2$, con l'omologia di un punto.

1. Dimostra che $\partial M$ non è vuoto.
2. Dimostra che $\partial M$ ha l'omologia di $S^{n-1}$.
3. Sia $n = 3$. Dimostra che ogni componente di $\partial M$ è una sfera e che ce n'è una sola.
:::

::: exercise exr:hcob-minus-disc {level=2}
Sia $\Sigma$ una sfera di omotopia di dimensione $n \geq 3$ e sia $f \colon D^n \to \Sigma$ un embedding liscio. Dimostra che $M = \Sigma \setminus f(\operatorname{int} D^n)$ è semplicemente connessa e ha l'omologia di un punto.
:::

::: exercise exr:hcob-linear-gluing {level=2}
Incolla due dischi lungo il loro bordo con un diffeomorfismo $\varphi$ di $S^{n-1}$.

1. Sia $\varphi$ la restrizione di un'applicazione ortogonale. Dimostra che $D^n \cup_\varphi D^n$ è diffeomorfo a $S^n$.
2. Dimostra lo stesso se $\varphi$ è la restrizione di un diffeomorfismo di $D^n$.
3. Siano $\varphi$ e $\psi$ diffeomorfismi di $S^{n-1}$ e sia $\psi$ isotopo all'identità. Dimostra che $D^n \cup_{\varphi\psi} D^n \cong D^n \cup_\varphi D^n$.
:::

::: exercise exr:hcob-four-handles {level=3}
Sia $M$ una varietà compatta, connessa e semplicemente connessa di dimensione 6 con i gruppi di omologia di $S^3 \times S^3$. Dimostra che $M$ ammette una decomposizione in quattro manici, di indici $0$, $3$, $3$ e $6$.

*Suggerimento.* Togli due dischi. La dimostrazione del teorema dell'h-cobordismo usa solo un gruppo di omologia per ogni indice che rimuove.
:::

::: exercise exr:hcob-slice-exterior {level=3}
Sia $\Delta \subset D^{n+3}$ un disco liscio di dimensione $n + 1$, con $n \geq 1$, che incontra $S^{n+2} = \partial D^{n+3}$ in modo trasversale esattamente nel suo bordo $K \cong S^n$. Sia $X$ il complementare di un tubo aperto sottile attorno a $\Delta$ in $D^{n+3}$, e $Y = X \cap S^{n+2}$ il complementare del tubo attorno a $K$.

1. Dimostra che $X$ ha l'omologia di una circonferenza. Quale circonferenza genera $H_1(X)$?
2. Dimostra che $Y$ ha anch'essa l'omologia di una circonferenza e che $H_*(X, Y) = 0$.

*Suggerimento.* Calcola $H_*(D^{n+3}, X)$ per escissione. Il fibrato normale di un disco è banale.
:::

::: exercise exr:hcob-surface-curves {level=3}
Sia $F$ una superficie chiusa orientata di genere $2$ e $M \subset F$ una circonferenza che la taglia in due parti $F_1$ e $F_2$ di genere $1$. Trova una circonferenza $N \subset F$ che incontra $M$ trasversalmente in due punti con segni opposti, tale che nessuna isotopia di $F$ allontani $M$ da $N$. Quale ipotesi del trucco di Whitney manca oltre a quelle dimensionali?

*Suggerimento.* Considera la classe di $N$ in $H_1(F) = H_1(F_1) \oplus H_1(F_2)$.
:::

::: exercise exr:hcob-schoenflies {level=3}
Sia $S \subset S^n$ una sottovarietà liscia diffeomorfa a $S^{n-1}$, con $n \geq 6$. Dimostra che $S$ taglia $S^n$ in due parti e che la chiusura di ogni parte è diffeomorfa a $D^n$.

*Suggerimento.* Usa il teorema di van Kampen e la successione di Mayer e Vietoris per le due parti, poi il @thm:hcob-disc.
:::

::: exercise exr:hcob-no-one-handles {level=3}
Sia $M$ una varietà chiusa, semplicemente connessa, di dimensione $n \geq 5$.

1. Dimostra che $M$ ammette una decomposizione in manici con uno 0-manico, un $n$-manico e tutti gli altri di indice compreso tra $2$ e $n - 2$.
2. Sia $n = 5$. Dimostra che il numero di 2-manici e quello di 3-manici in questa decomposizione sono uguali, e che $H_2(M)$ è il cokerele di una matrice quadrata.
3. Dimostra viceversa che una varietà compatta con una decomposizione come nella parte 1 è semplicemente connessa.

*Suggerimento.* Togli due dischi e usa la @prop:hcob-index-0-1.
:::

::: exercise exr:hcob-with-boundary {level=4 source=kosinski1993}
Gli estremi di un h-cobordismo possono avere un bordo. Sia $W$ una varietà compatta con angoli il cui bordo è $V \cup Q \cup V'$. Qui $Q \cong \partial V \times [0, 1]$ incontra $V$ in $\partial V \times 0$ e $V'$ in $\partial V' = \partial V \times 1$. Supponi che $W$, $V$ e $V'$ siano semplicemente connesse, che $H_*(W, V) = 0$ e che $\dim W \geq 6$. Dimostra che il diffeomorfismo $Q \cong \partial V \times [0, 1]$ si prolunga a un diffeomorfismo $W \cong V \times [0, 1]$. Ripercorri la dimostrazione di questo capitolo e indica che cosa cambia. Il bordo $\partial V$ deve essere connesso?
:::

::: exercise exr:hcob-mazur {level=4 source=mazur1961}
Sia $K$ una circonferenza in $S^1 \times S^2 = \partial(S^1 \times D^3)$ omotopa a $S^1 \times \mathrm{pt}$. Attacca un 2-manico a $S^1 \times D^3$ lungo $K$ con un certo framing, e chiama il risultato $M$.

1. Dimostra che $M$ è contraibile e che $\partial M$ ha l'omologia di $S^3$.
2. Dimostra che $M \cong D^4$ se $K = S^1 \times \mathrm{pt}$, per ogni framing.
3. Mazur trova una circonferenza $K$ tale che $\pi_1(\partial M)$ non sia banale. Leggi la sua costruzione e disegna $K$. Concludi che $M$ non è omeomorfo a $D^4$.
4. Dimostra che $M \times [0, 1] \cong D^5$ per ogni $K$.
:::

::: exercise exr:hcob-random-matrices {level=2 compute=true}
Prendi 500 matrici casuali di determinante $1$ e di dimensione da $2$ a $8$. Scrivi ognuna di dimensione $c$ come prodotto di $6c$ matrici elementari casuali $I \pm E_{ij}$. Portale alla matrice identità con l'@alg:hcob-reduce e controlla gli elenchi con l'@alg:hcob-check. Come dipende il numero di righe dalla dimensione? Quanto grandi diventano gli elementi nel processo?
:::

::: exercise exr:hcob-lean-matrices {level=2 lean=true}
Dimostra in Lean che le due matrici elementari $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ generano il gruppo delle matrici intere $2 \times 2$ di determinante $1$. Quindi gli scorrimenti bastano per la dimensione $2$. Mathlib sa che le matrici `S` e `T` lo generano.

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  sorry

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  sorry
```
:::

## Approfondimento

- Il teorema dell'h-cobordismo afferma che la varietà è un cilindro. Non dice quali scorrimenti lo dimostrino. Quali passi della dimostrazione può fare un computer e quali richiedono qualcosa in più delle matrici?
- In dimensione $3$ la congettura di Poincaré era il caso difficile, in dimensione alta fu risolta quarant'anni prima. Spiega a un amico perché più dimensioni possono rendere un problema più facile.
- «L'omologia decide tutto per le varietà semplicemente connesse.» Trova l'enunciato esatto che è vero e un esempio che smentisce la frase così com'è.

*Progetto.* Leggi le Sezioni 5-9 delle lezioni di Milnor [@milnor1965b]. Fai una tabella dei suoi passi accanto ai passi di questo capitolo. Dove usa un campo di tipo gradiente e dove noi usiamo un'applicazione di attaccamento?
