---
title: Rappresentazioni di SU(2) e SO(3)
source: content/G12-lie-groups/06-representations-su2/index.md
source_hash: "9062031b"
translator: agent
reviewed_by: ""
---

Un corpo solido viene deformato leggermente. In ogni punto la variazione di forma è una forma quadratica nelle tre coordinate, $Q = ax^2 + by^2 + cz^2 + 2dyz + 2ezx + 2fxy$, con sei coefficienti. Ruotando gli assi cambiano tutti e sei i numeri, ma non si mescolano in modo arbitrario. La somma $a + b + c$ resta invariata e al primo ordine misura la variazione di volume. Il resto della forma, $Q - \frac13(a + b + c)(x^2 + y^2 + z^2)$, ha cinque coefficienti liberi, e questi si mescolano solo tra loro (@fig:sutw-opening).

::: figure fig:sutw-opening {fig=g12-sutw-opening width=1.0}
L'ellissoide $\frac32x^2 + y^2 + \frac12z^2 = 1$ e le due parti della sua forma quadratica. La prima parte è $x^2 + y^2 + z^2$, che nessuna rotazione modifica. La seconda parte è $\frac12(x^2 - z^2)$ con traccia $0$. Sulla parte ombreggiata della sfera essa è positiva.
:::

Quindi sei numeri si spezzano in uno e cinque. I cinque si possono spezzare ancora? La Sezione 6.1 mostra che non è possibile. Poni allora la domanda generale. Le rotazioni agiscono su uno spazio vettoriale, per esempio su forme cubiche o su funzioni su una sfera. In quali pezzi minimi si spezza lo spazio?

La Sezione 6.3 elenca tutte le rappresentazioni irriducibili di $SU(2)$ e $SO(3)$: ce n'è una per ogni dimensione, o per ogni dimensione dispari. La Sezione 6.4 ricava i pezzi di una rappresentazione da una funzione, il suo carattere. Poi spezziamo i prodotti tensoriali e le funzioni sulla sfera, e calcoliamo le matrici. La sezione Link restringe le rappresentazioni ai gruppi finiti di A8.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare un carattere e ricavarne le parti irriducibili;
- spezzare un prodotto tensoriale;
- spezzare un polinomio su $\mathbb{R}^3$ in parti armoniche;
- calcolare la matrice di una rotazione in ogni rappresentazione irriducibile;
- stabilire se una rappresentazione è di tipo reale, complesso o quaternionico.

## Prerequisiti

Capitoli 1, 2 e 5. Da G4 Capitolo 12: l'applicazione $SU(2) \to SO(3)$. Da A9 Capitolo 2: i moduli irriducibili di $\mathfrak{sl}_2$. Da N3 Capitolo 14: il teorema di Stone-Weierstrass.
