---
title: "Coni e sfere"
source: content/S12-geometry-and-transformations/12-cones-and-spheres/index.md
source_hash: "b994ada9"
translator: agent
reviewed_by: ""
---

A una fiera, Minh vende succo di frutta in due tipi di bicchieri di carta. Uno è un bicchiere tondo con fondo piatto. L'altro è un cono che sta in piedi sulla punta dentro un supporto. Entrambi i bicchieri sono larghi 6 cm in alto e alti 9 cm, come nella @fig:cone-opening.

::: figure fig:cone-opening {fig=s12-cone-opening width=0.6}
Due bicchieri di carta con la stessa larghezza 6 cm e la stessa altezza 9 cm. Il cono sta in piedi sulla punta. Il bicchiere tondo ha il fondo piatto.
:::

Minh travasa il succo di un bicchiere tondo nei bicchieri a cono. Quanti coni riempie? Il cono sembra grande quanto il bicchiere visto di lato, così alcuni rispondono «uno». Altri rispondono «due», perché il cono è stretto in fondo. In questo capitolo trovi la risposta esatta e vedi perché è un numero intero.

Nel Capitolo 11 hai trovato il volume di un prisma e di un cilindro: l'area della base per l'altezza. Una piramide e un cono hanno una base, ma si restringono fino a un punto. Una sfera non ha base. In questo capitolo trovi i volumi di questi tre solidi con il principio di Cavalieri. Poi trovi l'area della superficie curva di un cono e di una sfera. Lungo la strada incontri due vecchie scoperte di Archimede, che era così orgoglioso di una di esse che la voleva sulla sua tomba.

::: note {for=teachers}
Il capitolo estende il Capitolo 11 dai prismi e dai cilindri alle piramidi, ai coni e alle sfere. La regola $V = \frac{1}{3}Bh$ per una piramide è resa plausibile con la sabbia e con tre piramidi che formano un cubo. Poi si dimostra come in Euclide: un prisma triangolare viene tagliato in tre piramidi di uguale volume, e il principio di Cavalieri porta il risultato a tutte le piramidi e al cono. Il fatto che un taglio parallelo alla base sia una copia ridotta della base è spiegato con il fattore di scala di S9; una dimostrazione completa usa le figure simili del Capitolo 6. Il volume di una sfera segue l'idea di Archimede: una semisfera e un cilindro con un cono tolto hanno sezioni di area uguale. Questo passo usa il teorema di Pitagora del Capitolo 9 (@thm:pyth-theorem). L'area $4\pi r^2$ di una sfera si ricava dal suo volume con piramidi sottili, che è un ragionamento plausibile, non una dimostrazione. Attenzione a tre errori abituali. Gli studenti dimenticano il fattore $\frac{1}{3}$, confondono l'altezza di un cono con il suo apotema, ed elevano al quadrato il raggio di una sfera invece di elevarlo al cubo. Jacobs [@jacobs2003] e il libro giapponese per la prima media [@kodaira1992] trattano gli stessi solidi.
:::

## Obiettivi

Dopo questo capitolo saprai:

- nominare la base, il vertice e l'altezza di una piramide e di un cono;
- spiegare perché una piramide ha volume $V = \frac{1}{3}Bh$, e usare la regola;
- trovare il volume $V = \frac{1}{3}\pi r^2 h$ di un cono, e un'altezza o un raggio mancante;
- trovare l'apotema di un cono, disegnare il suo sviluppo piano e calcolare la sua area della superficie;
- spiegare come Archimede trovò il volume $V = \frac{4}{3}\pi r^3$ di una sfera, e calcolare i volumi di sfere e semisfere;
- trovare l'area della superficie $4\pi r^2$ di una sfera, e trovare il raggio di una sfera dal suo volume con una radice cubica.

## Prima di cominciare

Dal Capitolo 11 ti servono le [[cross-section|sezioni]] di un solido, il [[volume-of-prism|volume di un prisma]], il [[cavalieri-principle|principio di Cavalieri]] e il [[volume-of-cylinder|volume di un cilindro]] $\pi r^2 h$. Da S1 e da S7 ti servono i solidi [[pyramid|piramide]], [[cone|cono]] e [[sphere|sfera]], lo [[net|sviluppo]] di un solido e la sua [[surface-area-of-solid|area della superficie]]. Da S7, Capitoli 8 e 9, ti servono la [[circumference|circonferenza]] $2\pi r$, l'area $\pi r^2$ di un cerchio e l'area di un [[sector|settore]]. Da S9 ti serve il [[scale-factor|fattore di scala]]: una copia con fattore di scala $k$ ha area $k \times k$ volte quella dell'originale. Dal Capitolo 7 ti servono la [[square-root|radice quadrata]] e la [[cube-root|radice cubica]]. Ti serve anche il teorema di Pitagora, $a^2 + b^2 = c^2$ per un triangolo rettangolo con cateti $a$ e $b$ e ipotenusa $c$. Il Capitolo 9 lo dimostra (@thm:pyth-theorem).
