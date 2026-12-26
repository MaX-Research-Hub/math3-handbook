---
title: 'Aggiunti e spettro di un operatore limitato'
source: content/N7-functional-analysis/08-spectrum/index.md
source_hash: "6d659210"
translator: agent
reviewed_by: ""
---

Una matrice quadrata $A$ è invertibile esattamente quando $A x = 0$ solo per $x = 0$. Quindi $z - A$ è invertibile per tutti i numeri complessi $z$ tranne un numero finito, gli autovalori di $A$. Per un operatore $T$ su uno spazio di dimensione infinita, $z - T$ può essere iniettivo ma non avere inverso limitato. L'insieme dei numeri $z$ per cui $z - T$ non ha inverso limitato è lo spettro di $T$. La @fig:sptr-opening lo rappresenta per i quattro operatori del Capitolo 3.

::: figure fig:sptr-opening {fig=n7-sptr-opening width=0.95}
Gli spettri dei quattro operatori del Capitolo 3 nel piano complesso, con la circonferenza unitaria come riferimento. Lo shift a destra $S$ su $\ell^2$: il disco unitario chiuso. La moltiplicazione $M$ su $L^2[0, 1]$: il segmento $[0, 1]$. L'operatore di Volterra $V$: il punto $0$. L'operatore della corda $K$: i punti $1/(n^2 \pi^2)$ per $n = 1, 2, \ldots$, e il loro limite $0$.
:::

I tre operatori $S$, $M$ e $V$ non hanno autovalori, ma ciascuno di essi ha uno spettro non vuoto. Lo spettro di un operatore limitato su uno spazio di Banach complesso $X \ne \{0\}$ è un insieme compatto non vuoto, e il suo modulo massimo è il limite di $\lVert T^n \rVert^{1/n}$. Su uno spazio di Hilbert l'aggiunto $T^*$ aggiunge altra struttura. Un operatore autoaggiunto ha spettro reale, compreso tra l'estremo inferiore e l'estremo superiore di $\langle x, T x \rangle$ sulla sfera unitaria.

## Obiettivi

Dopo questo capitolo potrai:

- costruire l'aggiunto di un operatore limitato su uno spazio di Hilbert e su uno spazio di Banach, e calcolarlo per gli operatori del Capitolo 3;
- determinare lo spettro di un operatore e suddividerlo in spettro puntuale, continuo e residuale;
- dimostrare che lo spettro è compatto e non vuoto, con l'identità della risolvente e i valori medi della risolvente su circonferenze;
- calcolare il raggio spettrale con la formula di Gelfand, e determinare lo spettro di un polinomio in $T$;
- localizzare lo spettro di un operatore autoaggiunto o normale con l'insieme numerico;
- descrivere lo shift come moltiplicazione per $z$ sullo spazio di Hardy, e scomporre una funzione olomorfa limitata con il suo prodotto di Blaschke.

## Prerequisiti

Da A2 ti servono l'aggiunto di una matrice (@thm:cip-adjoint-exists), le matrici autoaggiunte e normali (@thm:cip-self-adjoint-real, @def:spec-normal) e la formula di Gelfand per le matrici (@thm:man-gelfand). Da N2 ti serve il teorema di Green (@thm:green-general), e da N3 la serie di Neumann (@prop:cmap-neumann, @cor:cmap-invertible-open). Da N5 ti servono il teorema di Liouville (@thm:cif-liouville) e i prodotti di Blaschke (@thm:ent-blaschke-condition). Dai capitoli precedenti ti servono il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet), i quattro operatori del Capitolo 3 (@sec:bop-examples), i funzionali normanti del Capitolo 4 (@thm:hahn-norming) e il teorema dell'inverso limitato (@thm:omap-bounded-inverse).

Da questo capitolo in poi gli scalari sono complessi. Gli spazi $L^2[0, 1]$ e $\ell^p$ contengono ora funzioni e successioni complesse, e $V$, $S$, $M$ e $K$ agiscono con le stesse formule. I risultati dei Capitoli 3, 4 e 5 valgono per scalari complessi con le stesse dimostrazioni. Per il teorema di Hahn-Banach la forma complessa è il @thm:hahn-complex, e la forma complessa del @thm:hahn-norming è l'@exr:hahn-complex-real. Il prodotto scalare $\langle x, y \rangle$ è lineare in $y$ e semilineare in $x$, come in A2. Uno spazio di Banach $X$ è complesso e $X \ne \{0\}$, e $I$ è l'identità su $X$. Scriviamo $z - T$ per $z I - T$.
