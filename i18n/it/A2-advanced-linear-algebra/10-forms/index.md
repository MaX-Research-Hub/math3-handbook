---
title: Forme bilineari e quadratiche
source: content/A2-advanced-linear-algebra/10-forms/index.md
source_hash: "12bd7793"
translator: agent
reviewed_by: ""
---

Le tre curve della @fig:form-opening sono le soluzioni di $x^2 + y^2 = 1$, di $x^2 - y^2 = 1$ e di $2xy = 1$. Ciascun membro di sinistra è una forma quadratica in $(x, y)$. La seconda e la terza curva hanno la stessa forma, perché $2xy = u^2 - v^2$ con $u = (x + y)/\sqrt2$ e $v = (x - y)/\sqrt2$. La prima è diversa, e nessun cambio di coordinate la trasforma nella seconda. Questo capitolo spiega il perché.

::: figure fig:form-opening {fig=a2-form-opening width=0.95}
Le curve di livello $Q = 1$ (a colori) e $Q = -1$ (in nero, tratteggiata) di tre forme quadratiche. A sinistra: $x^2 + y^2$, per cui la curva $Q = -1$ è vuota. Al centro: $x^2 - y^2$. A destra: $2xy$, che è la forma centrale dopo una rotazione di 45 gradi. Linee grigie: i vettori con $Q = 0$.
:::

In A1 una forma quadratica era $x^{\mathsf T}Ax$ con una matrice reale simmetrica $A$, e il teorema spettrale forniva gli assi principali. Qui eliminiamo due di queste ipotesi. Il campo può essere qualsiasi, e i cambi di base non devono essere ortogonali. Un cambio di base con la matrice $P$ sostituisce $A$ con $P^{\mathsf T}AP$, non con $P^{-1}AP$. Quindi la domanda è: quali matrici sono congruenti, e che cosa non cambia per congruenza? Su $\mathbb{R}$ la risposta è la legge d'inerzia di Sylvester: il numero di quadrati positivi, negativi e nulli. Il capitolo tratta inoltre le forme alternanti, come l'area orientata $u_1v_2 - u_2v_1$, e le forme hermitiane degli spazi complessi.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere la matrice di una forma bilineare in una data base e cambiarla in una matrice congruente;
- trovare una base ortogonale per una forma simmetrica mediante eliminazione simmetrica;
- passare da una forma quadratica alla sua forma bilineare simmetrica quando $1 + 1 \neq 0$;
- determinare il rango e la segnatura di una forma quadratica reale, e usare la legge d'inerzia di Sylvester;
- riconoscere una conica o una superficie quadrica dalla segnatura, e classificare un punto critico tramite l'hessiana;
- trovare una base simplettica per una forma alternante;
- estendere questi fatti alle forme hermitiane.

## Prerequisiti

Da A1 servono le [[quadratic-form|forme quadratiche]], le matrici [[positive-definite|definite positive]] e il [[spectral-decomposition|teorema spettrale]] per le matrici simmetriche. Da questo libro servono i campi e la loro caratteristica (Capitolo 1), lo spazio duale (Capitolo 3) e il teorema spettrale del Capitolo 9 per il legame tra segnatura e autovalori.
