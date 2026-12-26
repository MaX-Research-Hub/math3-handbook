---
title: Esercizi
source: content/A6-modules/02-exact-sequences/exercises.md
source_hash: "a89219dc"
translator: agent
reviewed_by: ""
---

::: exercise exr:exsq-z3-exact {level=1}
Dimostra che $0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \xrightarrow{g} \mathbb{Z}/3 \to 0$, con $f(n) = 3n$ e $g(n) = n \bmod 3$, è esatta in ciascuno dei suoi tre posti. Si spezza?
:::

::: exercise exr:exsq-ker-coker {level=1}
Sia $A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ che agisce su $\mathbb{Z}^2$.

1. Trova $\ker A$.
2. Trova la forma normale di Smith di $A$ e il conucleo $\mathbb{Z}^2 / A\mathbb{Z}^2$.
3. Confronta l'ordine del conucleo con $\det A$.
:::

::: exercise exr:exsq-alternating {level=1}
Sia $0 \to V_1 \to V_2 \to \cdots \to V_n \to 0$ una successione esatta di spazi vettoriali di dimensione finita. Spezzala in successioni esatte brevi come nella @sec:exsq-diagrams, e dimostra che $\sum_i (-1)^i \dim V_i = 0$.
:::

::: exercise exr:exsq-commute {level=1}
Siano entrambe le righe di un diagramma uguali a $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$, e siano le applicazioni verticali $a(x) = \alpha x$ e $b(x) = \beta x$ su $\mathbb{Z}$, e qualche $c: \mathbb{Z}/2 \to \mathbb{Z}/2$. Per quali $\alpha$, $\beta$ e $c$ il diagramma commuta?
:::

::: exercise exr:exsq-homology-small {level=1}
Trova l'omologia del complesso $0 \to \mathbb{Z}^2 \xrightarrow{d_1} \mathbb{Z}^2 \to 0$ con $d_1 = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$, con $C_1 = C_0 = \mathbb{Z}^2$.
:::

::: exercise exr:exsq-not-split {level=2}
Sia $k$ un camposu cui $x$ agisce come $0$. Dimostra che $0 \to k \xrightarrow{f} k[x]/(x^2) \xrightarrow{g} k \to 0$, con $f(a) = ax$ e $g(p) = p(0)$, è una successione esatta breve di $k[x]$-moduli che non si spezza. Si spezza come successione di $k$-moduli?
:::

::: exercise exr:exsq-extension-pq {level=2}
Siano $p \neq q$ primi. Dimostra che ogni estensione di $\mathbb{Z}/q$ per $\mathbb{Z}/p$ si spezza. (Suggerimento: scegli $e$ sopra $1$, scrivi $qe = f(c)$, e correggi $e$ con $f(a)$ dove $qa = -c$ in $\mathbb{Z}/p$.) Confronta con la @prop:exsq-zp-extensions.
:::

::: exercise exr:exsq-snake-three {level=2}
Applica il lemma del serpente alla moltiplicazione per $3$ su $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$. Trova i sei termini, il nucleo di $c$ su $\mathbb{Z}/6$, e $\delta(2)$ mediante i quattro passi della @sec:exsq-snake.
:::

::: exercise exr:exsq-index-matrix {level=2}
Trova il nucleo, il conucleo e l'indice di $A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ su $\mathbb{Z}^2$.
:::

::: exercise exr:exsq-four-lemma {level=2}
Prendi il diagramma del @thm:exsq-five.

1. Dimostra che il punto 1 vale con $A_5$, $B_5$ ed $\varepsilon$ rimossi: se le righe di quattro sono esatte, $\alpha$ è suriettiva e $\beta$ e $\delta$ sono iniettive, allora $\gamma$ è iniettiva.
2. Enuncia il risultato gemello per il punto 2, con la prima colonna rimossa.
3. Prendi la riga superiore $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$ e la riga inferiore $\mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z}$, con $\beta = 1$. Dimostra che il diagramma commutativo forza $\gamma = 0$. Quale condizione del punto 1 non vale?
:::

::: exercise exr:exsq-compute-homology {level=2 compute=true}
Un toro si può costruire con un vertice, tre spigoli e due triangoli, e un piano proiettivo con due vertici, tre spigoli e due facce. Le loro matrici di bordo sono
$$ \text{toro: } d_1 = \begin{pmatrix} 0 & 0 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & -1 \end{pmatrix}; \qquad \text{piano: } d_1 = \begin{pmatrix} -1 & 1 & 0 \\ 1 & -1 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & 1 \end{pmatrix}. $$
Verifica che $d_1 d_2 = 0$ e trova $H_0$, $H_1$ e $H_2$ di ciascun complesso mediante la @prop:exsq-homology-smith. Poi scrivi un programma, oppure usa `examples/A6/exact`, che calcoli l'omologia di un complesso di questo tipo, e controlla le tue risposte.
:::

::: exercise exr:exsq-lean-exact {level=2 lean=true}
In Mathlib, `Function.Exact f g` afferma che l'immagine di `f` è l'insieme degli elementi che `g` manda a $0$. Dimostra che la moltiplicazione per $3$ seguita dalla riduzione $\mathbb{Z} \to \mathbb{Z}/3$ è esatta al termine centrale.

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  sorry
```

(Suggerimento: `ZMod.intCast_zmod_eq_zero_iff_dvd` trasforma `(n : ZMod 3) = 0` in `(3 : ℤ) ∣ n`.)
:::

::: exercise exr:exsq-five-onto {level=3}
Dimostra il punto 2 del @thm:exsq-five: se $\beta$ e $\delta$ sono suriettive e $\varepsilon$ è iniettiva, allora $\gamma$ è suriettiva. Parti da $u \in B_3$ e $g_3(u) = \delta(v)$, e traccia ogni passo delil tuo inseguimento su una copia della @fig:exsq-five-chase.
:::

::: exercise exr:exsq-snake-ends {level=3}
Completa la dimostrazione del @thm:exsq-snake. Dimostra che @eq:exsq-snake è esatta in $\ker b$ e in $\operatorname{coker} b$, che $\ker a \to \ker b$ è iniettiva quando $f$ lo è, e che $\operatorname{coker} b \to \operatorname{coker} c$ è suriettiva quando $g'$ lo è.
:::

::: exercise exr:exsq-extensions-z4 {level=3}
Classifica le estensioni $0 \to \mathbb{Z}/2 \to E \to \mathbb{Z}/4 \to 0$ a meno di equivalenza. (Suggerimento: scegli $e$ sopra $1$ e scrivi $4e = f(c)$, come nella dimostrazione della @prop:exsq-zp-extensions.) Quante classi ci sono, e quali moduli $E$ compaiono?
:::

::: exercise exr:exsq-index-det {level=3}
Sia $A$ una matrice a coefficienti interi $n \times n$ con $\det A \neq 0$.

1. Dimostra che $A$ è iniettiva su $\mathbb{Z}^n$ e che $|\mathbb{Z}^n / A\mathbb{Z}^n| = |\det A|$. (Suggerimento: usa la forma normale di Smith $PAQ = D$.)
2. Deduci che $i(A) = |\det A|$.
3. Usa il @thm:exsq-index-product per dimostrare $|\det AB| = |\det A| \, |\det B|$ per tali matrici.
:::

::: exercise exr:exsq-three-by-three {level=4 source=maclane1963}
Prendi un diagramma commutativo di nove moduli $A_j$, $B_j$, $C_j$ per $j = 1, 2, 3$, in tre righe $A$, $B$ e $C$, dove ogni colonna $0 \to A_j \to B_j \to C_j \to 0$ è esatta breve.

1. Supponi che le righe $B$ e $C$ siano esatte brevi. Applica il lemma del serpente all'applicazione dalla riga $B$ alla riga $C$ data dalle colonne, e dimostra che la riga $0 \to A_1 \to A_2 \to A_3 \to 0$ è esatta. Verifica che le applicazioni della successione del serpente siano le applicazioni della riga $A$.
2. Supponi che le righe $A$ e $B$ siano esatte brevi. Dimostra con un inseguimento che la riga $C$ è esatta breve.
:::

::: exercise exr:exsq-mod-two {level=4 source=cartaneilenberg1956}
Sia $C$ un complesso di $\mathbb{Z}$-moduli liberi, e per un gruppo abeliano $M$ sia $M[2]$ l'insieme degli $m \in M$ con $2m = 0$.

1. Dimostra che $0 \to C \xrightarrow{2} C \to C / 2C \to 0$ è una successione esatta breve di complessi.
2. Usa il @thm:exsq-long-exact per ottenere le successioni esatte $0 \to H_k(C) / 2H_k(C) \to H_k(C/2C) \to H_{k-1}(C)[2] \to 0$.
3. Per il piano proiettivo dell'@exr:exsq-compute-homology, deduci che $H_0$, $H_1$ e $H_2$ di $C/2C$ hanno ciascuno dimensione $1$ su $\mathbb{F}_2$. Verifica ciò dai ranghi di $d_1$ e $d_2$ modulo $2$.
:::
