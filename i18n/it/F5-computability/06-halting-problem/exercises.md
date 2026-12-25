---
title: Esercizi
source: content/F5-computability/06-halting-problem/exercises.md
source_hash: "2aeb1a60"
translator: agent
reviewed_by: ""
---

::: exercise exr:halt-index-short {level=1}
Trova il numero del programma $\mathrm{dec}(1, 3), \mathrm{inc}(0)$ e la funzione di un argomento che calcola. Poi trova il programma $P_{100}$ e la sua funzione.
:::

::: exercise exr:halt-first-partial {level=1}
Usando la @fig:halt-numbering, dimostra che $\varphi_e$ è totale per ogni $e < 20$. Qual è il più piccolo $e$ con $W_e \ne \mathbb{N}$?
:::

::: exercise exr:halt-universal-loop {level=2}
Segui l'interprete dell'@alg:halt-universal su $P_{22} = \mathrm{dec}(0, 1)$ e l'ingresso $0$. Dai le prime tre righe $(\ell, c, G)$ della sua traccia e spiega perché non si ferma mai.
:::

::: exercise exr:halt-zero-input {level=2}
Dimostra che $\{ e : \varphi_e(0) \downarrow \}$ non è decidibile. Usa il teorema s-m-n per costruire da $e$ un programma che ignora il proprio ingresso ed esegue $P_e$ su $e$.
:::

::: exercise exr:halt-total-set {level=2}
Usa la funzione $g(a) = s^1_1(e, a)$ della @sec:halt-smn per dimostrare che $\{ e : \varphi_e \text{ totale} \}$ non è decidibile.
:::

::: exercise exr:halt-k-range {level=2}
Dimostra che $K$ è l'immagine di una funzione calcolabile totale. Usa l'@alg:halt-dovetail e il fatto che $K$ è infinito.
:::

::: exercise exr:halt-s-blank {level=3}
1. Dimostra che se $S$ fosse calcolabile, sarebbe decidibile stabilire se una macchina di Turing nella forma della @def:turm-busy-beaver si ferma su nastro vuoto.
2. Dimostra che questo problema non è decidibile: da $e$, costruisci una macchina di Turing che si ferma su nastro vuoto esattamente quando $P_e$ si ferma su $e$, usando il @thm:turm-equivalence e il @thm:halt-smn.
:::

::: exercise exr:halt-two-values {level=3}
Sia $\psi(e) = 1$ se $\varphi_e(e) = 0$, sia $\psi(e) = 0$ se $\varphi_e(e)$ è definito e diverso da $0$, e sia $\psi(e)$ non definito negli altri casi. Dimostra che $\psi$ è una funzione calcolabile parziale e non ha estensioni calcolabili totali. Quindi anche una funzione a valori in $\{ 0, 1 \}$ può non averne nessuna.
:::

::: exercise exr:halt-smn-length {level=3}
Dimostra che $s^m_n(e, a)$ è iniettiva in $a$ per $e$, $m$ e $n$ fissi, e che $s^m_n(e, a) > e$. Concludi di nuovo che ogni funzione calcolabile ha infiniti indici.
:::

::: exercise exr:halt-turing1937 {level=4 source=turing1937}
La Sezione 8 dell'articolo di Turing dimostra che nessuna macchina decide se un'altra macchina è *libera da cerchi*, cioè se stampa infinite cifre. Leggi il ragionamento. Spiega perché usa macchine libere da cerchi e non macchine che si fermano, e in che modo la macchina diagonale dell'articolo corrisponda a $D$ nel @thm:halt-halting.
:::

::: exercise exr:halt-rado1962 {level=4 source=rado1962}
L'articolo di Radó dimostra che $\Sigma$ non è calcolabile. Dai una breve dimostrazione di questo fatto più debole. Supponiamo che $\Sigma$ sia calcolabile, prendi una macchina con $C$ stati che calcola $x \mapsto \Sigma(2x) + 1$, metti davanti ad essa $\mathrm{Wr}_x$ del @thm:halt-busy-beaver e scegli bene $x$.
:::

::: exercise exr:halt-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/univ`, con `go test ./F5/univ` da `examples`, oppure un tuo programma.

1. Esegui `Universal` sul numero di Mult del Capitolo 1 per $x, y \le 3$, e confronta le uscite e il numero di giri con i passi di un'esecuzione diretta.
2. Esegui `Dovetail` su $P_{56}$ per $20$ fasi. Quali ingressi sono elencati e in quali fasi?
3. Costruisci $s^1_1(e_{\mathrm{Mult}}, 3)$ con `Smn` e verifica che calcoli $3y$ per $y \le 10$.
:::

::: exercise exr:halt-lean {level=2 lean=true}
In Lean con Mathlib, dimostra `¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom` a partire da `ComputablePred.halting_problem`. Poi leggi gli enunciati di `ComputablePred.halting_problem_re` e `Nat.Partrec.Code.eval_part`, e di' quali risultati di questo capitolo corrispondono.
:::

::: lean exr:halt-lean
:::
