---
title: Sistemi lineari a coefficienti costanti ed esponenziale di matrice
source: content/N4-ordinary-differential-equations/02-linear-systems/index.md
source_hash: "1df2c1c6"
translator: agent
reviewed_by: ""
---

Due masse uguali sono appese a molle uguali, e una molla debole le accoppia. Tira verso il basso la prima massa e lasciala andare. La prima massa oscilla, e la sua oscillazione si spegne lentamente mentre la seconda massa comincia a oscillare. Dopo un po' di tempo la prima massa è quasi in quiete e la seconda oscilla a piena ampiezza. Poi il moto passa di nuovo alla prima. La @fig:lsys-opening mostra le due posizioni in funzione del tempo. Il sistema è lineare: ogni accelerazione è una combinazione fissa delle posizioni. Un cambio di variabili lo trasforma in due molle che non interagiscono, la somma e la differenza delle posizioni, con frequenze leggermente diverse. Il lento scambio del moto è la differenza delle due frequenze.

::: figure fig:lsys-opening {fig=n4-lsys-opening width=0.9}
Due masse accoppiate da una molla debole, con $x_1'' = -x_1 + 0.1(x_2 - x_1)$ e $x_2'' = -x_2 - 0.1(x_2 - x_1)$. A $t = 0$ la prima massa è in $1$ e la seconda in $0$, entrambe in quiete. (a) La posizione $x_1$ della prima massa. (b) La posizione $x_2$ della seconda. Le curve tratteggiate sono gli inviluppi $\pm\cos(\delta t)$ e $\pm\sin(\delta t)$ con $\delta = (\sqrt{1.2} - 1)/2$.
:::

In questo capitolo risolviamo tutti i sistemi lineari $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ con matrice costante $A$. A1 e A2 hanno fornito gli strumenti: l'esponenziale $e^{tA}$, gli autovalori e la forma di Jordan. Qui diventano una teoria delle equazioni differenziali. L'esponenziale risolve il sistema senza termine noto, e un integrale con $e^{(t - s)A}$ aggiunge l'effetto del termine noto. Nel piano, la traccia e il determinante di $A$ determinano l'aspetto di tutte le soluzioni. Un'equazione di ordine $n$ a coefficienti costanti è un sistema travestito, quindi le sue soluzioni sono somme di termini $t^k e^{\lambda t}$, e una forza periodica vicino a una frequenza naturale produce risonanza. La trasformata di Laplace trasforma gli stessi problemi in algebra.

I sistemi lineari sono anche il primo passo per quelli non lineari. Vicino a un equilibrio un sistema non lineare assomiglia alla sua parte lineare, e il Capitolo 9 mostra quando i ritratti di questo capitolo lo descrivono.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un'equazione di ordine $n$ come sistema del primo ordine, e impostare i sistemi di molle, circuiti e masse accoppiate;
- dimostrare che $e^{tA}\mathbf{x}_0$ è l'unica soluzione di $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x}(0) = \mathbf{x}_0$;
- calcolare $e^{tA}$ dagli autovettori, dalla forma di Jordan e con il metodo di Putzer;
- tracciare il ritratto di fase di un sistema piano e ricavarne il tipo dalla traccia e dal determinante;
- risolvere un sistema forzato con la variazione delle costanti, e determinarne la risposta a un gradino e a una forza periodica;
- scrivere la soluzione generale di un'equazione lineare di ordine $n$, trovare una soluzione particolare con il metodo dei coefficienti indeterminati e calcolare la curva di risonanza di una molla;
- risolvere un problema di Cauchy con la trasformata di Laplace.

## Prerequisiti

Da A1, dal Capitolo 9 ti servono l'esponenziale di matrice e le sue prime proprietà (@def:matrix-exponential, @thm:exp-diagonal, @thm:linear-ode), e il criterio di stabilità tramite traccia e determinante (@cor:dyn-trace-det). Da A2 ti servono il teorema di Cayley-Hamilton (@thm:minp-cayley-hamilton), l'esponenziale di un blocco di Jordan (@thm:jor-exp-block) e la forma di Jordan reale (@thm:jor-real). Da N1 ti servono il prodotto di Cauchy di serie assolutamente convergenti (@thm:cauchy-product) e gli integrali impropri, e da N2 il teorema di Fubini (@thm:fubini-region). Da N3 ti serve che lo spazio delle matrici con la norma operatore è completo. Il Capitolo 1 ha dato le soluzioni delle equazioni lineari del primo ordine, che sono il caso $n = 1$.
