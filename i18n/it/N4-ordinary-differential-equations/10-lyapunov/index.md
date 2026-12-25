---
title: "Stabilità e funzioni di Ljapunov"
source: content/N4-ordinary-differential-equations/10-lyapunov/index.md
source_hash: "44579017"
translator: agent
reviewed_by: ""
---

Un pendolo con attrito oscilla avanti e indietro con ampiezza sempre minore, fino a fermarsi appeso verso il basso. Non possiamo risolvere la sua equazione, ma possiamo capire perché si ferma: l'attrito sottrae energia, e l'unico stato di energia minima è la quiete in basso, come mostra la @fig:lyap-opening. In questo capitolo trasformiamo questo ragionamento in un metodo. Una funzione che decresce lungo le soluzioni vicino a un equilibrio dimostra che l'equilibrio è stabile, e spesso che attrae le soluzioni vicine.

::: figure fig:lyap-opening {fig=n4-lyap-opening width=1.0}
Il pendolo smorzato $x_1' = x_2$, $x_2' = -\sin x_1 - \frac14 x_2$ a partire dal punto $(0, 1.9)$. A sinistra: l'orbita (in colore) e le curve di livello $E = 0.25, 0.75, 1.25, 1.75$ dell'energia $E = \frac12 x_2^2 + 1 - \cos x_1$. A destra: $E$ lungo la soluzione. Poiché $\dot E = -\frac14 x_2^2$, l'energia decresce, ed è piatta per un istante ogni volta che l'orbita attraversa l'asse $x_1$.
:::

Aleksandr Ljapunov introdusse queste funzioni nella sua tesi del 1892 [@lyapunov1992]. Il Capitolo 9 decide la stabilità con la linearizzazione, quando gli autovalori non stanno sull'asse immaginario. Il metodo di Ljapunov funziona anche quando vi stanno, e dà regioni nel bacino di attrazione di un equilibrio, non solo piccoli intorni. Il principio di invarianza di LaSalle [@lasalle1960] dimostra l'attrazione quando la funzione decresce solo debolmente, come per il pendolo.

## Obiettivi

Dopo questo capitolo saprai:

- definire equilibri stabili, asintoticamente stabili e instabili, e classificarli per sistemi lineari nel piano;
- calcolare la derivata $\dot V$ lungo le soluzioni, e dimostrare stabilità e stabilità asintotica con una funzione di Ljapunov;
- trovare una regione nel bacino di attrazione a partire da un insieme di sottolivello, e stimare il bacino su una griglia;
- risolvere l'equazione di Ljapunov $A^{\mathsf T} P + PA = -Q$, e usarla per dimostrare la stabilità asintotica tramite la linearizzazione;
- dimostrare il principio di invarianza di LaSalle e usarlo quando $\dot V$ si annulla su un insieme più grande dell'equilibrio;
- usare la funzione $V$ di un sistema gradiente e l'hamiltoniana $H$ di un sistema hamiltoniano per decidere la stabilità;
- dimostrare l'instabilità con il teorema di Chetaev.

## Prerequisiti

Dal Capitolo 3 servono il flusso (@def:exu-flow) e la sua proprietà di gruppo (@thm:exu-flow), gli insiemi invarianti (@def:exu-invariant), i primi integrali (@def:exu-first-integral) e il fatto che una soluzione massimale limitata esiste per ogni tempo (@thm:exu-blowup). Dal Capitolo 4 serve che il flusso è continuo (@prop:dep-flow-continuous), e dal Capitolo 2 l'esponenziale di matrice e la classificazione dei sistemi lineari nel piano (@thm:lsys-classification). Da A1 servono le matrici definite positive e i loro criteri (@thm:positive-definite-tests). Da N2 servono la regola della catena e il criterio della seconda derivata (@thm:second-derivative-test-rn). Il Capitolo 9 aiuta ma non è necessario: citiamo a parole il suo teorema sugli equilibri attrattivi.
