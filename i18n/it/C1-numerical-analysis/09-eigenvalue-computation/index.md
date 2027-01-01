---
title: Un primo sguardo al calcolo degli autovalori
source: content/C1-numerical-analysis/09-eigenvalue-computation/index.md
source_hash: "852262be"
translator: agent
reviewed_by: ""
---

Prendi la matrice diagonale $\operatorname{diag}(1, 2, \dots, 6)$ e una matrice triangolare superiore con la stessa diagonale e l'elemento 50 ovunque sopra di essa. Le due matrici hanno gli stessi autovalori. Modifica ciascuna di esse con 200 matrici casuali di norma $2 \cdot 10^{-8}$ e calcola di nuovo gli autovalori. La @fig:evc-opening mostra il risultato. Gli autovalori della matrice diagonale si muovono al più di $2 \cdot 10^{-8}$. Quelli della matrice triangolare si muovono fino a $0.3$, sette ordini di grandezza in più. L'algoritmo non ha fatto nulla di sbagliato: il secondo problema è mal condizionato, e questo capitolo misura di quanto.

::: figure fig:evc-opening {fig=c1-evc-opening width=0.95}
Gli autovalori di $A + E$ per 200 matrici complesse casuali $E$ con $\lVert E \rVert_2 = 2 \cdot 10^{-8}$. (a) $A = \operatorname{diag}(1, \dots, 6)$: tutti i 1200 punti si trovano dentro i cerchi piccoli in $1, \dots, 6$. (b) $A$ triangolare superiore con la stessa diagonale e 50 sopra di essa: i punti si allargano in nuvole, ciascuna dentro il cerchio tratteggiato di raggio $\kappa(\lambda) \cdot 2 \cdot 10^{-8}$ che la @prop:evc-condition-first-order prevede.
:::

Il volume A1 ha trovato l'autovalore più grande con il metodo delle potenze, e il volume A2 ha trovato tutti gli autovalori con l'algoritmo QR. Qui esaminiamo questi metodi come li esamina un analista numerico. Ci chiediamo quanto siano sensibili gli autovalori, quanto sia veloce la convergenza di ciascun metodo e perché. Il metodo delle potenze porta all'iterazione inversa e all'iterazione del quoziente di Rayleigh, che converge cubicamente per matrici simmetriche. Eseguire il metodo delle potenze su più vettori contemporaneamente porta all'algoritmo QR. Per matrici tridiagonali simmetriche, le successioni di Sturm trovano un singolo autovalore con la bisezione. Il capitolo termina con tre usi in questo volume: gli zeri di un polinomio nella base delle potenze e nella base di Chebyshev, e i nodi della quadratura di Gauss.

I programmi sono in `examples/C1/eigen/`, e i programmi delle figure in `figs/C1/`.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il numero di condizionamento di un autovalore semplice, e spiegare perché le matrici normali hanno autovalori ben condizionati e i blocchi di Jordan no;
- dimostrare la velocità di convergenza del metodo delle potenze, e la velocità quadratica del suo quoziente di Rayleigh per matrici simmetriche;
- scegliere uno shift per l'iterazione inversa, e dimostrare che l'iterazione del quoziente di Rayleigh converge cubicamente per matrici simmetriche;
- spiegare l'algoritmo QR senza shift come iterazione simultanea, e l'effetto della deflazione e dello shift di Wilkinson;
- contare gli autovalori di una matrice tridiagonale simmetrica minori di un numero con una successione di Sturm, trovare un autovalore con la bisezione, ed eseguire il metodo degli autovalori di Jacobi;
- trovare gli zeri di un polinomio e i nodi e i pesi della quadratura di Gauss come autovalori.

## Prerequisiti

Da A1 servono gli [[eigenvalue|autovalori]] e gli autovettori di una matrice, il metodo delle potenze (@alg:power-method) e l'iterazione inversa (@alg:inverse-iteration), il [[rayleigh-quotient|quoziente di Rayleigh]] (@def:eig-rayleigh), la [[qr-factorization|fattorizzazione QR]] e le [[householder-reflection|riflessioni di Householder]], e la rotazione di Jacobi (@eq:jacobi-angle). Da A2 servono le [[normal-operator|matrici normali]], il teorema di Bauer e Fike (@prop:man-bauer-fike), il [[jordan-block|blocco di Jordan]] perturbato (@prop:jor-perturbation), i corollari di Weyl (@cor:man-weyl) e di Cauchy (@cor:man-interlacing), e l'algoritmo QR su una [[hessenberg-matrix|matrice di Hessenberg]] (@alg:nla-qr). Da questo volume servono le [[tridiagonal-matrix|matrici tridiagonali]] del Capitolo 7, la [[companion-matrix|matrice compagna]] del Capitolo 2, e la quadratura di Gauss del Capitolo 6 (@prop:qdr-golub-welsch).
