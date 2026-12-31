---
title: Esercizi
source: content/G9-differential-topology/07-handle-decompositions/exercises.md
source_hash: "6754605d"
translator: agent
reviewed_by: ""
---

::: exercise exr:hndl-annulus-mobius {level=1}
1. Trova decomposizioni in manici con il minor numero di manici per l'anello $S^1 \times [0, 1]$ e per il nastro di Möbius.
2. Trova decomposizioni di questo tipo dell'anello relative a un bordo, e relative a tutti e due i bordi.
:::

::: exercise exr:hndl-extreme-index {level=1}
Descrivi la sfera di attaccamento e la sfera di cintura di un manico di indice $0$ e di un manico di indice $n$. Che cosa accade in tutti e due i casi al numero di componenti del bordo superiore? Che cosa c'è di speciale per $n = 1$?
:::

::: exercise exr:hndl-count {level=1}
Sia $c_\lambda$ il numero di manici in una decomposizione.

1. Una 3-varietà chiusa e connessa ammette una decomposizione con uno 0-manico, cinque 1-manici e un 3-manico. Quanti 2-manici ci sono?
2. Una 4-varietà chiusa ammette una decomposizione con uno 0-manico, $b$ manici di indice $2$ e un 4-manico. Trova $\chi$ e tutti i gruppi di omologia.
3. Qual è il minor numero di manici di una superficie chiusa orientabile di genere $g$?
:::

::: exercise exr:hndl-dual-projective {level=1}
Prendi la decomposizione di $\mathbb{R}P^2$ con un manico di ogni indice $0$, $1$, $2$.

1. Descrivi la decomposizione duale e le sue matrici.
2. Inserisci le matrici nell'@eq:hndl-dual-matrix. Perché la formula non funziona? Per quali coefficienti vale?
:::

::: exercise exr:hndl-sphere-product {level=2}
Siano $p, q \geq 1$.

1. Trova una decomposizione di $S^p \times S^q$ con quattro manici, di indici $0$, $p$, $q$ e $p + q$. Quali sono le sfere di attaccamento dei due manici intermedie, e come stanno nel bordo $S^{p+q-1}$ dello 0-manico?
2. Dimostra che tutte le matrici $D_\lambda$ di questa decomposizione sono nulle, e trova l'omologia.
:::

::: exercise exr:hndl-torus-slope {level=2}
Incolla un 2-manico al toro solido $V = S^1 \times D^2$ lungo una curva retta del toro $\partial V$ che percorre $p \geq 0$ volte la direzione di $V$ e $q$ volte la direzione del meridiano, con $p$ e $q$ coprimi. Chiama il risultato $W$.

1. Dimostra che $\partial W$ è una sfera.
2. Calcola $\pi_1(W)$ e $H_2(W)$.
3. Dimostra che $W$ è una palla per $p = 1$. Descrivi $W$ per $p = 0$ e per $p \geq 2$ in termini di una varietà chiusa.
:::

::: exercise exr:hndl-surface-one-disc {level=2}
Dimostra la @prop:hndl-one-zero-handle per le superfici chiuse e connesse senza il testo. Disegna una figura per ogni passo: un disco con una striscia che porta a un altro disco, il grafo di tutti i dischi e strisce, e la stessa cosa vista dall'alto.
:::

::: exercise exr:hndl-simply-connected {level=2}
1. Dimostra con il @thm:hndl-surfaces che una superficie chiusa e connessa con gruppo fondamentale banale è diffeomorfa a $S^2$.
2. Sia $F$ una superficie compatta, connessa e con bordo non vuoto, e sia $\pi_1(F)$ banale. Dimostra che $F$ è diffeomorfa a $D^2$.
:::

::: exercise exr:hndl-boundary-sum {level=2}
Siano $W$ e $W'$ varietà compatte, connesse e orientabili di dimensione $4k$ con bordo, con $k \geq 1$. Dimostra che la forma di intersezione della somma connessa sul bordo $W \natural W'$ è la somma ortogonale $Q_W \oplus Q_{W'}$, e che $\sigma(W \natural W') = \sigma(W) + \sigma(W')$. Quale link con framing dà $W_L \natural W_{L'}$?
:::

::: exercise exr:hndl-free-group {level=2}
1. Una varietà compatta e connessa $W$ di dimensione $n \geq 2$ ammette una decomposizione con uno 0-manico e $g$ manici di indice $1$. Dimostra che $\pi_1(W)$ è libero con $g$ generatori.
2. Dimostra che il toro spesso $T^2 \times [0, 1]$ e le 3-varietà chiuse non ammettono decomposizioni di questo tipo.
:::

::: exercise exr:hndl-lens-sum {level=2}
Sia $M = L(p, q) \# L(p', q')$ con $p, p' \geq 2$.

1. Trova una decomposizione di $M$ con uno 0-manico e un 3-manico, le sue matrici e la sua omologia.
2. Sia $p = 2$ e $p' = 3$. Trova una successione di operazioni sulle colonne e sulle righe del tipo dell'@eq:hndl-slide-action che trasformi $D_2$ in una matrice con elementi $1$ e $6$. Confronta l'omologia di $M$ con quella di $L(6, 1)$.
3. Sono $M$ e $L(6, 1)$ omotopicamente equivalenti?
:::

::: exercise exr:hndl-heegaard-genus {level=3}
1. Dimostra che ogni 3-varietà chiusa e connessa, orientabile o meno, ha $\chi = 0$. Usa una superficie che la separi.
2. Sia $M$ una varietà con uno spezzamento di Heegaard di genere $g$. Dimostra che $\pi_1(M)$ ha $g$ generatori. Quindi $g \geq 3$ per il toro $T^3$.
3. Trova uno spezzamento di Heegaard di $T^3$ di genere $3$.
:::

::: exercise exr:hndl-hopf-attaching {level=3}
Sia $p_2 = [0, 0, 1] \in \mathbb{C}P^2$ e sia $W$ lo spazio $\mathbb{C}P^2$ privato di una piccola palla aperta intorno a $p_2$.

1. Dimostra che $W$ ammette la retta $\mathbb{C}P^1 = \{ z_2 = 0 \}$ come retratto per deformazione. Dimostra che l'applicazione di attaccamento del 4-manico, composta con il retratto, è l'applicazione di Hopf $h \colon S^3 \to \mathbb{C}P^1$, $h(z_0, z_1) = [z_0, z_1]$.
2. Considera l'applicazione di attaccamento $\varphi_1$ del 2-manico nell'@eq:hndl-unknot-framing, $\varphi_1(z, y)$ con $y$ fissato. Dimostra che queste circonferenze sono fibre di $h$. Quindi due fibre qualsiasi di $h$ sono legate una volta.
3. Dimostra che $h$ non è omotopa a un'applicazione costante.
:::

::: exercise exr:hndl-surgery-product {level=3}
Siano $p \geq 0$ e $q \geq 1$, e sia $S^p \times D^q \subset S^{p+q}$ il tubo standard della sfera $S^p \subset \mathbb{R}^{p+1} \times 0$.

1. Dimostra che la chirurgia su di essa dà $S^{p+1} \times S^{q-1}$.
2. Incolla una palla alla traccia lungo $S^{p+q} \times 0$. Quale varietà si ottiene?
3. Sia $A \colon S^p \to \mathrm{SO}(q)$ una funzione liscia e usa il framing $(x, y) \mapsto (x, A(x)y)$. Dimostra che il risultato della chirurgia è lo spazio totale di un fibrato su $S^{p+1}$ con fibra $S^{q-1}$.
:::

::: exercise exr:hndl-unimodular {level=3}
1. Dimostra che ogni matrice simmetrica a interi $Q$ è la matrice di allacciamento di un link con framing.
2. Per quali $Q$ il bordo della 4-varietà ha l'omologia di $S^3$? Trova tutte queste matrici con due righe.
3. Trova un link con framing con due componenti, con numero di allacciamento $1$ e framing $n_1$, $n_2$, per ogni gruppo ciclico finito come $H_1(\partial W_L)$.
:::

::: exercise exr:hndl-poincare-sphere {level=4 source=gompfstipsicz1999}
Sia $M = \partial W$ il bordo della 4-varietà dell'@ex:hndl-e8. Sia $P$ una sfera $S^2$ privata di tre dischi aperti.

1. Dimostra che $M$ è l'unione di $P \times S^1$ e di tre tori solidi $T_1$, $T_2$, $T_3$. Dimostra che la classe della circonferenza $t = x \times S^1$ è $\pm 2$, $\pm 3$ e $\pm 5$ volte un generatore in $H_1(T_1)$, $H_1(T_2)$ e $H_1(T_3)$.
2. Trova uno spezzamento di Heegaard di $M$ di genere $2$. (Unisci $T_1$ e $T_2$ con un tubo.)
3. Dimostra che $\pi_1(M)$ ammette un omomorfismo suriettivo sul gruppo alternato $A_5$. Quindi $M$ ha l'omologia di $S^3$, ma non è omotopicamente equivalente a $S^3$.
:::

::: exercise exr:hndl-random-links {level=2 compute=true}
Scegli $100$ matrici simmetriche casuali con quattro righe e con elementi compresi tra $-s$ e $s$. Per l'@exr:hndl-unimodular ognuna di esse appartiene a un link con framing con quattro componenti.

1. Calcola $H_1$ del bordo per ogni matrice, con l'@alg:hndl-homology. Verifica l'ordine di ogni gruppo finito con il determinante.
2. Per $s = 1$ e $s = 3$ conta i gruppi finiti e i gruppi banali. Per $s = 1$ calcola anche la quota esatta sul totale di tutte le matrici. Che cosa ti aspetti per $s$ grande?
:::

::: exercise exr:hndl-lean-matrices {level=2 lean=true}
Dimostra due fatti algebrici in Lean. Se il determinante di una matrice a interi $A$ è $\pm 1$, allora ogni vettore a interi è della forma $Aw$ per un vettore a interi $w$, quindi il conucleo è $0$. Per un complesso finito di spazi vettoriali a dimensione finita su $\mathbb{Q}$, la somma alternata delle dimensioni è uguale a quella dell'omologia. Nel codice lo spazio `C (k + 1)` occupa il posto $k$, il complesso termina al posto $n$, e le applicazioni a tutti e due gli estremi sono $0$.

```lean
example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  sorry

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  sorry
```
:::

## Approfondimenti

- Un amico dice: «Le matrici mi dicono tutto sulla varietà.» Quali esempi di questo capitolo mostrano che è sbagliato? Che cosa ti dicono le matrici, e che cosa c'è solo nelle figure?
- Ritaglia una striscia di carta lunga, falle fare alcuni giri completi e incolla le estremità. Come puoi misurare il numero di giri con un filo lungo il bordo? Che relazione ha questo numero con un framing?
- Hai una palla di creta, alcuni bastoncini di creta e alcune piastre. In che ordine costruiresti un toro cavo, e in che ordine lo farebbe un vasaio? Confronta i due ordini con l'ordine dei manici per indice.

*Progetto.* Scegli una piccola casa o un pezzo di una macchina e descrivi la sua superficie come bordo di un solido con manici. Conta gli 0-manici, gli 1-manici e i 2-manici del solido, e calcola il genere di ogni superficie di bordo a partire da questi numeri. Poi scrivi le matrici, esegui il programma della @sec:hndl-computing e confronta l'omologia con quello che vedi.
