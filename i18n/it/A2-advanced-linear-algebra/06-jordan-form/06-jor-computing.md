---
title: Calcolo della forma di Jordan
source: content/A2-advanced-linear-algebra/06-jordan-form/06-jor-computing.md
source_hash: "168d396d"
translator: agent
reviewed_by: ""
---

Su $\mathbb{Q}$, l'@alg:jor-structure calcola esattamente la forma di Jordan: gli autovalori si trovano scomponendo $\chi_A$, e ogni rango è esatto. In virgola mobile lo stesso approccio non funziona. La forma di Jordan non è una funzione continua della matrice, e una variazione nell'ultima cifra di un elemento può cambiarla.

Prendiamo $A_\varepsilon = \begin{bmatrix} 0 & 1 \\ \varepsilon & 0 \end{bmatrix}$. Per $\varepsilon > 0$ i suoi autovalori sono $\pm \sqrt{\varepsilon}$, distinti, quindi $A_\varepsilon$ è diagonalizzabile con forma di Jordan $\operatorname{diag}(\sqrt{\varepsilon}, -\sqrt{\varepsilon})$. Per $\varepsilon \to 0$ questa forma tende alla matrice nulla. Ma $A_0 = J_2(0)$ non è la matrice nulla né le è simile. Le forme delle $A_\varepsilon$ non tendono alla forma di $A_0$. Gli autovalori si muovono anche rapidamente: una variazione di ampiezza $\varepsilon$ in un elemento li sposta di $\sqrt{\varepsilon}$, che è molto più grande di $\varepsilon$ quando $\varepsilon$ è piccolo. Per un blocco più grande l'effetto è ancora più forte.

::: proposition prop:jor-perturbation (Un blocco di Jordan perturbato) {lean="none: the proof is a computation of the characteristic polynomial by an expansion along the first column, and it is long"}
Sia $n \geq 2$, sia $\varepsilon \neq 0$ e sia $E$ la matrice $n \times n$ con $1$ nell'elemento $(n, 1)$ e $0$ altrove. Allora
$$ \chi_{N_n + \varepsilon E}(x) = x^n - \varepsilon. $$
Quindi gli autovalori di $N_n + \varepsilon E$ sono le $n$ radici $n$-esime complesse di $\varepsilon$, e ciascuna ha valore assoluto $|\varepsilon|^{1/n}$.
:::

::: proof
La matrice $xI - N_n - \varepsilon E$ ha $x$ sulla diagonale, $-1$ subito sopra di essa, $-\varepsilon$ nell'elemento $(n, 1)$ e $0$ altrove. Sviluppiamo il determinante lungo la prima colonna. L'elemento $x$ in posizione $(1, 1)$ ha un minore della stessa forma ma senza l'elemento nell'angolo: la sua matrice è triangolare superiore con determinante $x^{n-1}$. L'elemento $-\varepsilon$ in posizione $(n, 1)$ ha segno $(-1)^{n+1}$ e il suo minore è triangolare inferiore con $-1$ sulla diagonale, quindi vale $(-1)^{n-1}$. Il determinante è $x \cdot x^{n-1} + (-\varepsilon)(-1)^{n+1}(-1)^{n-1} = x^n - \varepsilon$.
:::

Prendiamo $n = 10$ e $\varepsilon = 10^{-10}$. Un elemento cambia di $10^{-10}$ e l'autovalore $0$ di molteplicità $10$ diventa dieci autovalori distinti sulla circonferenza $|z| = 0.1$ (@fig:jor-unstable). La matrice perturbata ha autovalori distinti, quindi la sua forma di Jordan è diagonale, con dieci blocchi di dimensione $1$ al posto di un blocco di dimensione $10$.

::: figure fig:jor-unstable {fig=a2-jor-unstable width=0.85}
Gli autovalori di $N_{10} + \varepsilon E$ nel piano complesso. Per $\varepsilon = 10^{-10}$ stanno sulla circonferenza di raggio $0.1$, e per $\varepsilon = 10^{-5}$ sulla circonferenza di raggio $10^{-1/2} \approx 0.32$. La matrice non perturbata $N_{10}$ ha l'unico autovalore $0$.
:::

Un calcolatore memorizza ogni elemento con un errore relativo di circa $10^{-16}$ in doppia precisione. Per la proposizione, un autovalore in un blocco di Jordan di dimensione $n$ può spostarsi di circa $(10^{-16})^{1/n}$, che è $10^{-8}$ per $n = 2$ e $0.1$ per $n = 16$. Quindi gli autovalori calcolati di una matrice con un grande blocco di Jordan si presentano come un gruppo di valori vicini, non come un singolo valore ripetuto. La matrice $A$ dell'@ex:jor-four ha un blocco di dimensione $3$ e un blocco di dimensione $1$, quindi tre dei suoi autovalori calcolati possono spostarsi di circa $(10^{-16})^{1/3} \approx 5 \cdot 10^{-6}$. Su un certo calcolatore NumPy ha restituito il valore $2$ e tre numeri diversi alla distanza $1.3 \cdot 10^{-5}$ da $2$. I numeri dipendono dalla libreria numerica: su un altro calcolatore la distanza massima era $2.2 \cdot 10^{-8}$. I ranghi calcolati presentano lo stesso problema: un rango è il numero di pivot non nulli, e un pivot di ampiezza $10^{-12}$ potrebbe essere un $0$ arrotondato oppure un numero piccolo ma diverso da $0$.

::: remark rem:jor-generic (Una matrice generica è diagonalizzabile)
La proposizione mostra anche l'altra faccia della questione. Intorno a ogni matrice complessa c'è una matrice con autovalori distinti, e una matrice di questo tipo è diagonalizzabile (@cor:jor-complex e parte 2 del @thm:jor-existence). Quindi le matrici diagonalizzabili sono dense nello spazio delle matrici complesse $n \times n$, e una matrice con elementi casuali è diagonalizzabile con probabilità $1$. La forma di Jordan conta per matrici con struttura, come le matrici compagne, le matrici di operatori differenziali e le matrici di catene di Markov con autovalori ripetuti, non per quelle casuali.
:::

Per questi motivi, il software numerico non calcola la forma di Jordan. Golub e Wilkinson studiarono il problema nel 1976 [@golubwilkinson1976]. La loro conclusione fu che un algoritmo numerico deve decidere, mediante una tolleranza, quali autovalori trattare come uguali, e la risposta dipende da tale tolleranza. In pratica i programmi usano altri due strumenti. La forma di Schur del Capitolo 9 è una forma triangolare ottenuta mediante un cambio di base unitario, ed è stabile in virgola mobile. I valori singolari di A1 misurano quanto una matrice è lontana da una di rango inferiore. La forma di Jordan resta lo strumento giusto per dati esatti e per le dimostrazioni.

::: pitfall pit:jor-numerical (Una forma di Jordan calcolata)
Un programma che calcola gli autovalori in virgola mobile e poi li arrotonda per decidere quali sono uguali può restituire una forma di Jordan errata. Per dati esatti, come una matrice a elementi interi, calcola in aritmetica esatta: scomponi $\chi_A$ su $\mathbb{Q}$ e calcola i ranghi di $(A - \lambda I)^k$ su $\mathbb{Q}$ o sul campo generato da $\lambda$.
:::

::: check chk:jor-computing
Sia $n = 4$ e $\varepsilon = 10^{-8}$. Trova il valore assoluto degli autovalori di $N_4 + \varepsilon E$ e confrontalo con l'ampiezza della variazione di $N_4$.
:::
