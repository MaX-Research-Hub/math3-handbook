---
title: Funzioni armoniche e il problema di Dirichlet nel disco
source: content/N5-complex-analysis/08-harmonic/index.md
source_hash: "cfa0350c"
translator: agent
reviewed_by: ""
---

Riscalda una sottile piastra metallica a forma di disco. Mantieni un arco del bordo alla temperatura $1$ e il resto del bordo a $0$, e attendi. La temperatura $u$ si assesta su uno stato stazionario. Nello stato stazionario ogni punto ha la temperatura media dei punti attorno a esso, e $u$ è una [[harmonic-function|funzione armonica]]: $\Delta u = 0$ dentro il disco. Il problema è trovare $u$ a partire dai suoi valori sul bordo. La @fig:harm-opening mostra la soluzione.

::: figure fig:harm-opening {fig=n5-harm-opening width=0.5}
La temperatura stazionaria $u$ nel disco unitario quando l'arco $0 < \theta < 2\pi/3$ del bordo è mantenuto a $1$ e il resto del bordo a $0$. Le curve sono le curve di livello $u = 0.1, 0.2, \dots, 0.9$. Ciascuna è un arco di circonferenza passante per gli estremi $1$ e $e^{2\pi i/3}$ dell'arco caldo. Al centro, $u(0) = 1/3$, la frazione di bordo che è calda.
:::

Questo è il problema di Dirichlet: trovare una funzione armonica in una regione, con valori assegnati sul bordo. L'analisi complessa lo risolve per il disco. Il motivo è che le funzioni armoniche nel piano sono le parti reali delle funzioni olomorfe. La prima sezione lo dimostra per le regioni semplicemente connesse e mostra che non vale per $\log |z|$ nel piano privato dell'origine.

Dalla formula integrale di Cauchy si ottiene la proprietà del valor medio: il valore al centro di un disco è la media dei valori sul suo bordo. Da ciò segue il principio di massimo e con esso l'unicità della soluzione. La formula del valor medio ha una forma pesata per ogni punto del disco. Il peso è il nucleo di Poisson, e la formula con questo peso è l'integrale di Poisson. Fornisce la soluzione del problema di Dirichlet nel disco per ogni funzione continua sul bordo.

Le ultime tre sezioni traggono conseguenze. La disuguaglianza di Harnack stima una funzione armonica positiva su un disco con il suo valore al centro. Una funzione continua con la proprietà del valor medio è armonica, e ciò porta al principio di riflessione di Schwarz. L'ultima sezione passa alla fisica: temperature, potenziali elettrici e il flusso di un fluido attorno a un disco.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un coniugato armonico di una funzione armonica e stabilire quando esiste;
- usare la proprietà del valor medio e il principio di massimo per dimostrare l'unicità per il problema di Dirichlet;
- risolvere il problema di Dirichlet nel disco con l'integrale di Poisson e trovare una funzione olomorfa a partire dalla sua parte reale;
- usare la disuguaglianza di Harnack e il principio di riflessione;
- descrivere un flusso piano mediante un potenziale complesso;
- calcolare l'integrale di Poisson con il metodo dei trapezi e confrontarlo con un rilassamento su una griglia.

## Prerequisiti

Da N2 servono il [[laplacian|laplaciano]] e le funzioni armoniche (@def:harmonic), con il laplaciano in coordinate polari (@eq:hder-polar-laplacian). Da N3 serve che una funzione continua periodica è limite uniforme di polinomi trigonometrici (@cor:sw-trigonometric). Dal Capitolo 1 servono le [[cauchy-riemann-equations|equazioni di Cauchy-Riemann]] (@thm:hol-cr-sufficient, @cor:hol-harmonic-parts). Dal Capitolo 3 servono le primitive su una [[simply-connected-region|regione semplicemente connessa]] (@thm:cint-simply-connected) e gli integrali lungo circonferenze (@prop:cint-circle-powers). Dal Capitolo 4 servono la [[cauchy-integral-formula|formula integrale di Cauchy]], i coefficienti di Taylor (@eq:cif-coefficients), gli integrali con un parametro olomorfo (@prop:cif-integral-holomorphic) e il [[identity-theorem|teorema d'identità]].
