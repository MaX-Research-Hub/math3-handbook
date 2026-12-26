---
title: I teoremi della funzione inversa e delle funzioni implicite
source: content/N2-multivariable-calculus/08-inverse-implicit/index.md
source_hash: "2289d38a"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare di $\mathbb{R}^n$ in sé è invertibile esattamente quando il suo determinante non è zero. Un'applicazione differenziabile assomiglia a un'applicazione lineare su piccola scala: vicino a un punto $\mathbf{a}$, l'applicazione $\mathbf{f}$ è vicina all'applicazione affine $\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$. Ci si aspetta quindi che $\mathbf{f}$ sia invertibile vicino a $\mathbf{a}$ quando la matrice $D\mathbf{f}(\mathbf{a})$ è invertibile. La @fig:inv-ift-grid mostra questo per l'applicazione che eleva al quadrato un numero complesso: una piccola griglia vicino a $\mathbf{a}$ viene mandata su una griglia curva. Questa griglia curva è vicina all'immagine della stessa griglia tramite l'approssimazione lineare.

::: figure fig:inv-ift-grid {fig=n2-ift-grid width=0.95}
L'applicazione $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ vicino a $\mathbf{a} = (1, 0.5)$. (a) Una griglia quadrata attorno a $\mathbf{a}$. (b) La sua immagine tramite $\mathbf{f}$, una griglia curva attorno a $\mathbf{f}(\mathbf{a}) = (0.75, 1)$, sopra l'immagine della stessa griglia tramite l'approssimazione affine $\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$ (tratteggiata). Vicino a $\mathbf{f}(\mathbf{a})$ le due griglie quasi coincidono.
:::

Il teorema della funzione inversa rende precisa questa aspettativa. La sua dimostrazione richiede uno strumento per risolvere equazioni, e noi prendiamo il teorema delle contrazioni di N1 e lo portiamo in $\mathbb{R}^n$. La dimostrazione fornisce anche un metodo: trova la soluzione di $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ come limite di una successione.

Il teorema delle funzioni implicite risponde a una domanda correlata. Quando un'equazione $F(x, y) = 0$ definisce $y$ come funzione di $x$? La circonferenza $x^2 + y^2 = 1$ è il grafico di $\sqrt{1 - x^2}$ vicino a $(0.6, 0.8)$, ma vicino a $(1, 0)$ non è il grafico di nessuna funzione di $x$. Il teorema afferma che la derivata parziale $F_y$ decide: dove non è zero, l'equazione definisce $y$ come funzione differenziabile di $x$. In più variabili, $m$ equazioni in $n$ incognite definiscono $m$ delle incognite come funzioni delle altre, quando il blocco $m \times m$ giusto della matrice jacobiana è invertibile. Allora un insieme di livello è, vicino a ciascun suo punto, il grafico di una funzione, e il suo spazio tangente è il nucleo di una matrice.

L'ultima sezione trasforma l'idea di linearità locale in un algoritmo. Il metodo di Newton risolve un sistema di $n$ equazioni in $n$ incognite tramite una successione di sistemi lineari, e vicino a una soluzione il numero di cifre corrette raddoppia a ogni passo.

## Obiettivi

Dopo questo capitolo sai:

- decidere tramite il determinante jacobiano se un'applicazione è invertibile vicino a un punto, e calcolare la derivata dell'inversa locale;
- spiegare perché un'applicazione può essere invertibile vicino a ogni punto del suo dominio senza essere iniettiva;
- usare il teorema delle contrazioni in $\mathbb{R}^n$ per risolvere equazioni e per stimare l'errore di un'approssimazione;
- dimostrare il teorema della funzione inversa con una contrazione, e dedurne il teorema delle funzioni implicite;
- decidere quali variabili un'equazione o un sistema definisce come funzioni delle altre, e calcolare le derivate di queste funzioni implicite;
- riconoscere i valori regolari, e descrivere lo spazio tangente di un insieme di livello come nucleo di una matrice jacobiana;
- risolvere sistemi di equazioni non lineari con il metodo di Newton, e spiegare la sua convergenza quadratica.

## Prerequisiti

Dal Capitolo 1 serve la norma operatore (@def:operator-norm, @prop:rn-operator-norm-rules). Dal Capitolo 2 servono gli insiemi aperti e chiusi, e la completezza di $\mathbb{R}^n$ (@def:open-set, @def:closed-set, @prop:top-cauchy-complete, @prop:top-closed-sequences). Dai Capitoli 4 e 5 servono la derivata totale, la matrice jacobiana, la classe $C^1$, la regola della catena e la disuguaglianza del valor medio (@def:total-derivative, @def:jacobian-matrix, @def:class-c1-rn, @thm:chain-rule-rn, @thm:mean-value-inequality). Da N1 servono il teorema delle contrazioni e il metodo di Newton in una variabile (@thm:contraction-fixed-point, @alg:newton). Da A1 servono le matrici invertibili, il nucleo e la fattorizzazione LU (@thm:invertible-matrix, @def:kernel, @alg:lu).
