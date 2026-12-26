---
title: Riepilogo
source: content/N7-functional-analysis/11-banach-algebras/summary.md
source_hash: "a1448e4f"
translator: agent
reviewed_by: ""
---

- Le serie di Fourier assolutamente convergenti formano l'algebra di Wiener $W$, e $\lVert f g \rVert_W \le \lVert f \rVert_W \lVert g \rVert_W$ (@eq:gelf-product). I coefficienti di $1/(2 + \cos t)$ sono $(-r)^{|n|} / \sqrt3$ con $r = 2 - \sqrt3$ (@eq:gelf-two-plus-cos).
- Un'algebra di Banach ha un prodotto con $\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$ (@def:gelf-banach-algebra). I suoi elementi invertibili formano un insieme aperto (@prop:gelf-units-open). Ogni spettro è compatto e non vuoto (@prop:gelf-spectrum), con la formula di Gelfand per $r(a)$ (@prop:gelf-radius). Un'algebra di Banach con divisione è $\mathbb{C}$ (@thm:gelf-mazur).
- I caratteri hanno norma $1$ (@lem:gelf-character-norm). I loro nuclei sono gli ideali massimali, e $a$ è invertibile esattamente quando nessun carattere si annulla in $a$ (@prop:gelf-maximal). Lo spazio dei caratteri è compatto (@thm:gelf-compact-space). Per $C(K)$ è $K$ (@prop:gelf-ck-characters), per $\ell^1(\mathbb{Z})$ è la circonferenza (@prop:gelf-l1-characters), e per $\ell^1(\mathbb{N})$ e $\mathcal{A}(\mathbb{D})$ è il disco chiuso (@prop:gelf-disc).
- La trasformata di Gelfand è un omomorfismo in $C(\Delta(A))$, $\hat{a}$ ha immagine $\sigma(a)$, e $\lVert \hat{a} \rVert_\infty = r(a)$ (@thm:gelf-transform). Per $\ell^1(\mathbb{Z})$ è la serie di Fourier, e questo dà il lemma di Wiener (@thm:gelf-wiener). I coefficienti di $1/f$ si calcolano con la FFT (@alg:gelf-inverse).
- In una C\*-algebra, $\lVert a^* a \rVert = \lVert a \rVert^2$ (@def:gelf-c-star). Gli elementi autoaggiunti hanno spettri reali, e $r(a) = \lVert a \rVert$ per $a$ normale (@prop:gelf-self-adjoint-real). Una C\*-algebra commutativa con unità è $C(\Delta(A))$ (@thm:gelf-naimark).
- Per un operatore normale $T \in B(H)$ esiste una e una sola applicazione isometrica $f \mapsto f(T)$ da $C(\sigma(T))$ su $C^*(T)$ che rispetta le operazioni e manda $z$ in $T$ (@thm:gelf-functional-calculus). Soddisfa $\sigma(f(T)) = f(\sigma(T))$ (@prop:gelf-spectral-mapping). Dà la radice quadrata di un operatore positivo e la decomposizione polare (@prop:gelf-square-root).
- Per $g \in C[0, 1]$, $M_g = g(M)$ e $\sigma(M_g) = g([0, 1])$ (@cor:gelf-multiplication). I caratteri di $L^1(\mathbb{R})$ sono i valori della trasformata di Fourier. Il teorema tauberiano di Wiener, con $\zeta(1 + i t) \ne 0$, dà il teorema dei numeri primi.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W$ | l'algebra di Wiener delle serie di Fourier assolutamente convergenti | @sec:gelf-examples |
| $\ell^1(\mathbb{Z})$ | le successioni sommabili su $\mathbb{Z}$, con il prodotto di convoluzione | @sec:gelf-algebras |
| $\mathcal{A}(\mathbb{D})$ | l'algebra del disco | @sec:gelf-algebras |
| $\mathbb{T}$ | il gruppo dei numeri complessi di modulo $1$ | @sec:gelf-algebras |
| $\Delta(A)$ | lo spazio dei caratteri di un'algebra di Banach commutativa $A$ | @sec:gelf-characters |
| $\hat{a}$ | la trasformata di Gelfand di $a$ | @sec:gelf-transform |
| $a^*$ | l'involuzione di un'algebra di Banach con involuzione applicata a $a$ | @sec:gelf-c-star |
| $C^*(T)$ | la C\*-algebra generata da $T$ | @sec:gelf-c-star |
| $f(T)$ | il calcolo funzionale continuo di un operatore normale $T$ | @sec:gelf-functional-calculus |
| $\sqrt{T}$ | la radice quadrata positiva di un operatore positivo $T$ | @sec:gelf-functional-calculus |
