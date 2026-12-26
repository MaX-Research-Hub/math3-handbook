---
title: Note
source: content/A2-advanced-linear-algebra/07-rational-form/notes.md
source_hash: "46333514"
translator: agent
reviewed_by: ""
---

## Storia

Henry Smith trovò la forma diagonale di una matrice a interi nel 1861 [@smith1861]. Studiò sistemi di equazioni lineari a coefficienti interi. Dimostrò che le operazioni per righe e per colonne su $\mathbb{Z}$ portano ogni matrice a interi a una matrice diagonale in cui ogni elemento divide il successivo, e che questi elementi sono quozienti dei MCD dei minori.

Ferdinand Georg Frobenius compì gli stessi passi sui polinomi nel 1879 [@frobenius1879]. Li applicò alla matrice $xI - A$ e chiamò gli elementi diagonali i fattori invarianti. Dimostrò che $A$ e $B$ sono simili esattamente quando $xI - A$ e $xI - B$ sono equivalenti, e scrisse la forma normale con blocchi compagni. Molti libri chiamano questa forma la forma normale di Frobenius. L'aggettivo «razionale» indica che la forma richiede solo le operazioni razionali del campo, senza radici di polinomi.

I divisori elementari sono più antichi. Karl Weierstrass li usò nel 1868 per fasci di forme bilineari sui numeri complessi [@weierstrass1868], come dicono le note al Capitolo 6. Frobenius mostrò come essi derivino dai fattori invarianti su ogni campo.

Il punto di vista dei moduli arrivò dopo. Emmy Noether e la sua scuola interpretarono uno spazio vettoriale con un operatore come un modulo su $F[x]$, e dimostrarono il teorema di struttura per i moduli su un dominio a ideali principali [@noether1927]. Da questo punto di vista la forma razionale, la forma di Jordan e la classificazione dei gruppi abeliani finiti sono tre casi di un unico teorema. La maggior parte dei libri moderni di algebra lo adotta [@lang2002].

## Dove porta questo capitolo

A4 dimostra il teorema di struttura per i moduli finitamente generati su un dominio a ideali principali, nel Capitolo 9. Il suo primo esempio è il modulo $V_T$ di questo capitolo. La forma di Smith su $\mathbb{Z}$ dell'@exr:rcf-smith-integers classifica i gruppi abeliani finiti in A3. In C1, le radici di un polinomio $p$ sono gli autovalori della sua matrice compagna $C(p)$, e i programmi calcolano le radici in questo modo. Il Capitolo 9 di questo libro dà la forma di Schur, la forma che i programmi numerici usano al posto della forma di Jordan e della forma razionale.

## Altri libri

[@hoffmankunze1971, Capitolo 7] dimostra la forma razionale con il teorema di decomposizione ciclica e gli spazi ammissibili, e ne ricava i fattori invarianti. [@roman2008, Capitolo 7] lavora con moduli su $F[x]$ fin dall'inizio, come fa questo capitolo. [@lang2002, Capitolo XIV] dà il teorema di struttura su un dominio a ideali principali e lo applica alle matrici. [@hornjohnson2013, Sezione 3.3] tratta la matrice compagna e il polinomio minimo per matrici complesse. In mathlib il teorema di struttura per i moduli su un dominio a ideali principali si trova in `Mathlib/Algebra/Module/PID.lean` [@mathlib2026].
