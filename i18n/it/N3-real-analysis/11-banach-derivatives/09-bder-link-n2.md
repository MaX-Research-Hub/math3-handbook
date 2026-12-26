---
title: "Link: derivate in $\\mathbb{R}^n$"
source: content/N3-real-analysis/11-banach-derivatives/09-bder-link-n2.md
source_hash: "b548e1a7"
translator: agent
reviewed_by: ""
---

Questa sezione confronta i risultati del capitolo con quelli per le applicazioni tra spazi $\mathbb{R}^n$, dimostrati prima in N2. I capitoli successivi non ne dipendono.

## Matrici jacobiane e teorema della funzione inversa in $\mathbb{R}^n$ {#sec:bder-jacobian link=N2}

N2 definisce la [[total-derivative|derivata totale]] di un'applicazione $f \colon U \to \mathbb{R}^m$ con $U \subseteq \mathbb{R}^n$ aperto (@def:total-derivative), dimostra che è unica (@thm:total-derivative-unique) e la rappresenta con la [[jacobian-matrix|matrice jacobiana]] delle derivate parziali (@def:jacobian-matrix, @thm:jacobian-represents-derivative). Ogni applicazione lineare di $\mathbb{R}^n$ è limitata e tutte le norme sono equivalenti, quindi la derivata totale coincide con la derivata di Fréchet della @def:bder-frechet per qualsiasi scelta di norme. La [[directional-derivative|derivata direzionale]] di N2 (@def:directional-derivative) è quella della @sec:bder-gateaux. In $\mathbb{R}^n$ una derivata di Gâteaux è un'applicazione lineare data dalle derivate parziali. La funzione della @prop:bder-gateaux-not-frechet ne ha una, ma non ha derivata totale.

N2 chiama [[class-c1-rn|di classe $C^1$]] un'applicazione con derivate parziali continue (@def:class-c1-rn) e dimostra che è differenziabile (@thm:c1-implies-differentiable). In $\mathbb{R}^n$ la norma operatore di una matrice è equivalente al massimo dei suoi elementi, quindi questa classe coincide con quella della @def:bder-c1. La regola della catena (@thm:chain-rule-rn) è la forma matriciale del @thm:bder-chain-rule. La disuguaglianza del valor medio (@thm:mean-value-inequality) e il criterio della derivata nulla (@prop:zero-derivative-constant-rn) sono i casi $X = \mathbb{R}^n$ del @thm:bder-mean-value e della @prop:bder-zero-derivative.

N2 dimostra il teorema della funzione inversa (@thm:inverse-function) con il principio delle contrazioni in $\mathbb{R}^n$ (@thm:contraction-rn) e ricava la costante della contrazione da una stima della derivata (@prop:inv-derivative-contraction). La dimostrazione del @thm:bder-inverse-function è la stessa, con uno spazio di Banach al posto di $\mathbb{R}^n$. Due punti cambiano. La derivata deve avere un'inversa limitata, cosa automatica per una matrice invertibile. Inoltre l'apertura dell'insieme degli operatori invertibili deriva dalla serie di Neumann, poiché il determinante non è disponibile. Un'applicazione di classe $C^1$ con inversa locale di classe $C^1$ è un diffeomorfismo locale nel senso di N2 (@def:local-diffeomorphism). Il teorema delle funzioni implicite (@thm:implicit-function) e il metodo di Newton in $\mathbb{R}^n$ (@thm:newton-rn) sono i casi in dimensione finita del @thm:bder-implicit-function e del @thm:bder-newton.
