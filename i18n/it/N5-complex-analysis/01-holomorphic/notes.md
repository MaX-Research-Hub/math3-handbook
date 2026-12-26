---
title: Note
source: content/N5-complex-analysis/01-holomorphic/notes.md
source_hash: "41ca7cb4"
translator: agent
reviewed_by: ""
---

## Storia

Caspar Wessel, un topografo norvegese, lesse una memoria all'Accademia reale danese nel 1797 in cui rappresentava i numeri complessi come segmenti orientati del piano. Moltiplicava due segmenti moltiplicando le loro lunghezze e sommando i loro angoli, come nella @prop:hol-polar-product [@wessel1799]. La memoria rimase sconosciuta fuori dalla Danimarca per un secolo. Jean-Robert Argand pubblicò la stessa idea in un piccolo libro del 1806 senza che vi comparisse il suo nome [@argand1806]. Gauss usò i punti del piano per i numeri complessi nel suo lavoro sui residui biquadratici. Nell'annuncio del 1831 spiegò i numeri $a + bi$ come punti di un reticolo e diede loro il nome di numeri complessi [@gauss1831].

Le equazioni del @thm:hol-cauchy-riemann compaiono nel lavoro di d'Alembert ed Eulero sui fluidi e sugli integrali, e Cauchy le usò nel suo studio degli integrali con estremi complessi. Riemann prese quelle equazioni come definizione di una funzione di variabile complessa nella sua tesi del 1851. Mostrò che una funzione di questo tipo conserva gli angoli, e la studiò attraverso le parti reale e immaginaria, che soddisfano l'equazione di Laplace [@riemann1851]. La condizione del @thm:hol-cr-sufficient, con derivate parziali continue, è quella che sta nella maggior parte dei libri. Looman chiese nel 1923 che cosa resta quando si conosce solo l'esistenza delle derivate parziali, e diede l'esempio dell'@exr:hol-looman [@looman1923]. Hurwitz dimostrò nel 1898 che un prodotto con $|xy| = |x||y|$ esiste su $\mathbb{R}^n$ solo per $n = 1, 2, 4, 8$ [@hurwitz1898]. I quaternioni e gli ottioni danno prodotti di questo tipo per $n = 4$ e $n = 8$, e l'@exr:hol-no-three dimostra il caso $n = 3$.

## Dove porta

Il Capitolo 2 definisce l'esponenziale, il seno e il coseno di un numero complesso tramite serie di potenze e dimostra che $e^{i\theta} = \cos\theta + i\sin\theta$. Trova il logaritmo sul piano tagliato lungo l'asse reale negativo, dove la @prop:hol-arg-continuous dà la sua parte immaginaria. Il Capitolo 3 integra funzioni olomorfe lungo curve. Il Capitolo 4 dimostra che le funzioni olomorfe hanno derivate di ogni ordine, quindi le derivate seconde del @cor:hol-harmonic-parts esistono sempre. Il Capitolo 8 parte da quel corollario e risolve il problema di Dirichlet nel disco. Il Capitolo 9 usa la sfera di Riemann per le trasformazioni di Möbius, che l'@exr:hol-inversion-sphere introduce con $1/z$. N15 studia funzioni di più variabili complesse, dove le equazioni di Cauchy-Riemann valgono in ciascuna variabile.

## Altri libri

[@ahlfors1979, Capitolo 1] tratta i numeri complessi, la sfera e la geometria del piano, e [@ahlfors1979, Capitolo 2] tratta le funzioni analitiche e le equazioni di Cauchy-Riemann. [@steinshakarchi2003, Capitolo 1] copre gli stessi argomenti in meno pagine e prosegue con le serie di potenze. [@needham2023] rappresenta la derivata complessa come una piccola rotazione e dilatazione, come nella @fig:hol-small-square, e usa queste figure per tutto il libro. In Mathlib i numeri complessi sono `Complex`, con `Complex.normSq`, `Complex.mul_conj` e `Complex.conj_conj`. Il modulo è la norma, con `norm_mul` e `norm_add_le`. L'argomento principale è `Complex.arg`, con `Complex.neg_pi_lt_arg`, `Complex.arg_le_pi` e `Complex.norm_mul_exp_arg_mul_I`. Il piano esteso è `OnePoint ℂ`, e `onePointEquivSphereOfFinrankEq` e `stereographic'` danno la sfera e la proiezione. La derivata complessa è `HasDerivAt` e `DifferentiableAt`, e `HasDerivAt.real_of_complex` e `HasDerivAt.complexToReal_fderiv` danno la derivata reale del @thm:hol-cauchy-riemann. Le funzioni olomorfe e intere sono `DifferentiableOn` e `Differentiable`, e `conformalAt_iff_differentiableAt_or_differentiableAt_comp_conj` afferma che un'applicazione che conserva gli angoli è olomorfa o antiolomorfa. Mathlib non ha una forma del @thm:hol-cr-sufficient né del @thm:hol-stereographic-circles [@mathlib2026].
