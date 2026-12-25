---
title: Esercizi
source: content/F5-computability/07-reductions/exercises.md
source_hash: "1e6b9e4e"
translator: agent
reviewed_by: ""
---

::: exercise exr:rice-index-sets {level=1}
Quali di questi insiemi sono insiemi di indici: $\{ e : \varphi_e(3) = 5 \}$, $\{ e : P_e \text{ ha } 10 \text{ istruzioni} \}$, $\{ e : W_e \text{ è finito} \}$? Quali di essi sono decidibili?
:::

::: exercise exr:rice-pcp-small {level=1}
Trova una corrispondenza per $\frac{1}{111}, \frac{10111}{10}, \frac{10}{0}$. Dimostra che $\frac{ab}{aba}, \frac{ba}{b}$ non ammette corrispondenze.
:::

::: exercise exr:rice-decidable-reduces {level=1}
Sia $A$ decidibile e $\emptyset \ne B \ne \mathbb{N}$. Dimostra che $A \le_m B$. Concludi che $A \le_m K$.
:::

::: exercise exr:rice-one-matrix {level=2}
Dimostra che la mortalità di una singola matrice $3 \times 3$ $A$ è decidibile: $A^k = 0$ per un certo $k$ esattamente quando $A^3 = 0$.
:::

::: exercise exr:rice-constant {level=2}
Dimostra due volte che $\{ e : \varphi_e \text{ è totale e costante} \}$ non è decidibile: una volta con la funzione $g$ della @sec:rice-programs e una volta con il @thm:rice-rice.
:::

::: exercise exr:rice-pcp-bound {level=2}
Dimostra che nessuna funzione $b$ totale ha questa proprietà: ogni istanza del problema di corrispondenza di Post con una corrispondenza, scritta con $n$ lettere, ha una corrispondenza di al massimo $b(n)$ tessere.
:::

::: exercise exr:rice-semi-thue {level=2}
Dimostra senza il ragionamento di Post che la domanda «è $x \Rightarrow^* y$?» per un sistema semi-Thue non è decidibile.
:::

::: exercise exr:rice-satisfiable {level=2}
Dimostra che nessun programma decide se un enunciato del primo ordine ammette un modello, e che nessun programma elenca gli enunciati che ne ammettono uno. Usa il @thm:rice-church e la @prop:henk-listable.
:::

::: exercise exr:rice-k-complete {level=3}
Sia $A = W_a$ per un certo $a$. Dimostra che $A \le_1 K$. Usa il teorema s-m-n come nella @prop:rice-k-k0.
:::

::: exercise exr:rice-rice1953 {level=4 source=rice1953}
Rice enunciò il suo teorema per classi $\mathcal{C}$ di insiemi: l'insieme $\{ e : W_e \in \mathcal{C} \}$ è decidibile solo se è $\emptyset$ o $\mathbb{N}$. Deduci questo dal @thm:rice-rice. Poi dai una classe $\mathcal{C}$ per cui la dimostrazione dà $K \le_1 \mathbb{N} \setminus \{ e : W_e \in \mathcal{C} \}$.
:::

::: exercise exr:rice-post1946 {level=4 source=post1946}
Post dimostrò il suo teorema per tessere su due lettere. Deduci questo dal @thm:rice-pcp: codifica le lettere $c_1, \dots, c_m$ come le parole $0 1^i$ e mostra che l'istanza codificata ha una corrispondenza esattamente quando ce l'ha quella originale.
:::

::: exercise exr:rice-compute {level=2 compute=true}
Usa il pacchetto `examples/F5/reduce`.

1. Esegui `Search` sull'istanza della @fig:rice-pcp, e sulle sue prime tre tessere con un limite di $30$.
2. Costruisci `FromTM` per l'alacre castoro con due stati sul nastro vuoto. Verifica che ha $18$ tessere e che `Search` con la prima tessera fissa trova una corrispondenza di $35$ tessere. Taglia la sua parola alle lettere $\#$ e confronta i blocchi con la traccia dell'esecuzione.
3. Applica `ToPCP` e cerca di nuovo. Quante tessere e quante lettere ha la corrispondenza?
4. Esegui `Derive` su `ThueFromTM` da $[A]$ e conta i passi.
:::

::: exercise exr:rice-lean {level=2 lean=true}
Dimostra in Lean che la proprietà «il codice restituisce $0$ sull'ingresso $0$» non è calcolabile: `¬ComputablePred fun c : Nat.Partrec.Code => (0 : ℕ) ∈ c.eval 0`. Usa `ComputablePred.rice₂` con i codici `Code.zero` e `Code.succ`.
:::

::: lean exr:rice-lean
:::
