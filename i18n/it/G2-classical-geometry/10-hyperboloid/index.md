---
title: Il modello dell'iperboloide e il gruppo di Lorentz
source: content/G2-classical-geometry/10-hyperboloid/index.md
source_hash: "e8b90fed"
translator: agent
reviewed_by: ""
---

La sfera unitaria del Capitolo 7 è l'insieme dei vettori $x$ di $\mathbb{R}^3$ con $x_1^2 + x_2^2 + x_3^2 = 1$. Cambia un segno e risolvi invece $x_1^2 + x_2^2 - x_3^2 = -1$. Le soluzioni formano un iperboloide a due falde, e la sua falda superiore è mostrata nella @fig:hyb-opening. Su questa falda costruiamo un piano in cui una retta ha molte parallele per un punto.

::: figure fig:hyb-opening {fig=g2-hyb-opening width=0.8}
La falda superiore dell'iperboloide $x_1^2 + x_2^2 - x_3^2 = -1$ dentro il cono di luce $x_1^2 + x_2^2 = x_3^2$. I lati del triangolo $PQR$ sono tagliati dalla falda mediante piani per $0$, come i lati di un triangolo sferico sono tagliati nella sfera.
:::

La costruzione ricalca quella della sfera. La forma di Lorentz $x_1 y_1 + x_2 y_2 - x_3 y_3$ prende il posto del prodotto scalare, le rette sono tagliate da piani per $0$, e i moti sono le matrici che conservano la forma. La maggior parte delle dimostrazioni del Capitolo 7 funziona di nuovo con $\cosh$ e $\sinh$ al posto di $\cos$ e $\sin$.

Il risultato è il piano iperbolico $\mathbf{H}^2$. Soddisfa tutti gli assiomi di un piano di Hilbert tranne l'assioma di Playfair, quindi il postulato delle parallele non segue dagli altri. La somma degli angoli di ogni triangolo è minore di $\pi$. Concludiamo con un pacchetto Go che i Capitoli 11 e 12 usano di nuovo.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare con la forma di Lorentz, le distanze e le rette nel modello dell'iperboloide;
- verificare se una matrice appartiene a $\mathrm{O}^+(2,1)$, e dimostrare che queste matrici sono le isometrie di $\mathbf{H}^2$;
- scrivere ogni isometria come prodotto di al massimo tre riflessioni, e classificarla tramite la sua traccia;
- risolvere un triangolo iperbolico, e dimostrare che la somma dei suoi angoli è minore di $\pi$;
- trovare le rette per un punto che non incontrano una retta data, e calcolare l'angolo di parallelismo;
- spiegare perché il postulato delle parallele è indipendente dagli altri assiomi di un piano di Hilbert.

## Prerequisiti

Da A2 servono le forme bilineari simmetriche (@def:form-bilinear), la segnatura (@def:form-signature) e la legge d'inerzia di Sylvester (@thm:form-sylvester). Da A1 servono il prodotto vettoriale (@def:cross-product) e le matrici ortogonali (@def:orthogonal-matrix). Da N1 servono $\cosh$ e $\sinh$ (@def:cosh, @def:sinh), e da A3 le azioni di gruppo (@def:act-action). Dal Capitolo 1 servono gli assiomi di un piano di Hilbert (@def:hax-hilbert-plane). Il Capitolo 7 è il modello per tutto il capitolo, soprattutto la @sec:sph-isometries e la @sec:sph-trigonometry.
