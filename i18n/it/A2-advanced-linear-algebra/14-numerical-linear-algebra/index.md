---
title: Algebra lineare numerica e sguardo in avanti
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/index.md
source_hash: "00252c0e"
translator: agent
reviewed_by: ""
---

Nessun programma calcola gli autovalori di una matrice $1000 \times 1000$ a partire dal suo polinomio caratteristico. Le radici di un polinomio di grado elevato si spostano molto quando i suoi coefficienti cambiano nell'ultima cifra, e per il teorema di Abel nessuna formula le dà in un numero finito di passi. I metodi che funzionano sui calcolatori sono iterazioni che usano solo prodotti, rotazioni e riflessioni, e lavorano in virgola mobile. La @fig:nla-opening mostra uno dei più usati, l'algoritmo QR, all'opera.

::: figure fig:nla-opening {fig=a2-nla-opening width=0.95}
Gli elementi di una matrice di Hessenberg superiore $H_k$ di ordine 6 dopo $k$ passi QR, con gli autovalori $32, 16, 8, 4, 2, 1$. Un quadrato più scuro indica un elemento più grande, e i quadrati contornati sono sulla sottodiagonale. Ogni passo divide l'elemento sottodiagonale $(i + 1, i)$ per circa $\lambda_i / \lambda_{i + 1} = 2$, quindi $H_k$ tende a una matrice triangolare con gli autovalori sulla diagonale.
:::

Questo capitolo è una breve escursione nel campo e chiude il libro. Prima fissiamo un modello di aritmetica in virgola mobile e chiediamo cosa può promettere un buon algoritmo: una risposta calcolata che è la risposta esatta per dati leggermente modificati. Poi studiamo tre famiglie di metodi. L'algoritmo QR calcola tutti gli autovalori di una matrice densa. I metodi di Krylov usano solo prodotti $Av$, quindi funzionano per le grandi matrici sparse della scienza e dell'ingegneria. I metodi randomizzati trovano la parte principale di una grande matrice da pochi campioni casuali. L'ultima sezione presenta i volumi che proseguono A2.

## Obiettivi

Dopo questo capitolo saprai:

- esporre il modello di aritmetica in virgola mobile e limitare l'errore di arrotondamento di un prodotto scalare;
- distinguere l'errore in avanti dall'errore all'indietro e giudicare un algoritmo dal suo errore all'indietro e dal numero di condizionamento;
- ridurre una matrice a forma di Hessenberg ed eseguire l'algoritmo QR con shift;
- costruire un sottospazio di Krylov con i metodi di Arnoldi e Lanczos, e risolvere un sistema definito positivo con il metodo del gradiente coniugato con una stima dell'errore;
- trovare una SVD approssimata di una grande matrice con campionamento casuale;
- scegliere il prossimo volume da leggere dopo A2.

## Prerequisiti

Da N1 servono i numeri in virgola mobile e la stima di arrotondamento $\operatorname{fl}(x) = x(1 + \delta)$, $\lvert \delta \rvert \le u$ (@def:num-float, @prop:num-rounding, @rem:num-ieee). Da A1 servono l'[[round-off-error|errore di arrotondamento]] e il [[partial-pivoting|pivoting parziale]], le fattorizzazioni LU e QR (@alg:lu, @thm:qr), le riflessioni di Householder (@def:householder-reflection, @alg:householder-qr) e il metodo delle potenze (@alg:power-method, @prop:power-method). Servono anche le matrici [[positive-definite|definita positiva]] (@def:positive-definite) e la SVD con il teorema di Eckart e Young (@thm:svd, @thm:eckart-young).

Dal Capitolo 13 servono le norme operatore, il numero di condizionamento di un sistema lineare e l'errore all'indietro di una soluzione (@thm:man-perturbation, @prop:man-backward-error), e l'interlacciamento degli autovalori (@cor:man-interlacing).
