---
title: I gruppi di fregio e i diciassette gruppi cristallografici piani
source: content/G2-classical-geometry/04-wallpaper-groups/index.md
source_hash: "774cc3b1"
translator: agent
reviewed_by: ""
---

Osserva la @fig:wpg-opening. Una piccola figura si ripete su tutto il piano. Puoi far coincidere il motivo con sé stesso facendolo scorrere in due direzioni, e puoi anche ruotarlo di un angolo retto attorno a ciascun punto nero. Alcune rette fungono da specchi. Lungo altre rette il motivo coincide con sé stesso dopo una riflessione seguita da una traslazione.

::: figure fig:wpg-opening {fig=g2-wpg-opening width=0.5}
Un motivo con gruppo p4g. Il motivo coincide con sé stesso tramite una rotazione di un quarto di giro attorno a ciascun punto nero e tramite una rotazione di un mezzo giro attorno a ciascun punto bianco. Le linee piene sono specchi. Lungo ciascuna linea tratteggiata, una riflessione seguita da una traslazione di mezzo passo porta il motivo in sé stesso. Nessuno specchio passa per un punto nero.
:::

I movimenti che portano un motivo in sé stesso formano un gruppo. In questo capitolo determiniamo tutti i gruppi che possono comparire. Per un motivo che si ripete in una sola direzione, come in un fregio, ce ne sono sette. Per un motivo che si ripete in due direzioni, come in una carta da parati, ce ne sono diciassette.

Gli strumenti sono pochi. Le parti lineari dei movimenti formano un gruppo finito di matrici ortogonali, il gruppo puntuale. Le traslazioni formano un reticolo, e il gruppo puntuale manda il reticolo in sé stesso. Una rotazione che manda un reticolo in sé stesso ha ordine 1, 2, 3, 4 oppure 6. Poi il conteggio è un attento studio dei casi.

## Obiettivi

Dopo questo capitolo saprai:

- determinare il sottogruppo delle traslazioni e il gruppo puntuale di un gruppo di movimenti del piano;
- dimostrare che un sottogruppo discreto di $\mathbb{R}^2$ è $\{0\}$, un gruppo ciclico o un reticolo piano;
- dare il nome ai sette gruppi di fregio e determinare il gruppo di un fregio;
- ridurre una base di un reticolo piano e determinare il tipo del reticolo;
- dimostrare che una rotazione che lascia invariato un reticolo ha ordine 1, 2, 3, 4 oppure 6;
- dimostrare che i gruppi cristallografici piani sono esattamente diciassette;
- determinare il gruppo di un motivo con uno schema di domande e darne la firma dell'orbifold;
- calcolare con un computer il gruppo di un motivo e una base ridotta.

## Prerequisiti

Da A1 servono le [[orthogonal-matrix|matrici ortogonali]] e la [[trace|traccia]] di una matrice. Da A3 servono gli [[group-homomorphism|omomorfismi]], i [[normal-subgroup|sottogruppi normali]] e i [[quotient-group|gruppi quoziente]] con il primo teorema di omomorfismo (@thm:hom-first-isomorphism), i [[dihedral-group|gruppi diedrali]] (@def:grp-dihedral), le [[group-action|azioni di gruppo]] (@def:act-action), il [[semidirect-product|prodotto semidiretto]] (@def:sdp-semidirect) e i [[free-abelian-group|gruppi abeliani liberi]] (@def:fab-free-abelian). Da S12 servono le [[translation|traslazioni]], le [[rotation-about-a-point|rotazioni]] e le [[reflection-in-a-line|riflessioni]].

Dal Capitolo 2 usiamo tre fatti. Ogni isometria del piano ha la forma $x \mapsto Ax + b$ con $A$ in $\mathrm{O}(2)$ (@thm:ipl-affine). È una traslazione, una rotazione, una riflessione o una glissoriflessione (@thm:ipl-chasles). Un gruppo finito di isometrie è ciclico o diedrale (@thm:ipl-leonardo).
