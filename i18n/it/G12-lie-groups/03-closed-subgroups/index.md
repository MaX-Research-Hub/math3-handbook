---
title: Sottogruppi chiusi e spazi omogenei
source: content/G12-lie-groups/03-closed-subgroups/index.md
source_hash: "52311974"
translator: agent
reviewed_by: ""
---

Percorri una retta su un toro. Se la pendenza è $2/3$, torni al punto di partenza dopo un tempo finito. Se la pendenza è $\sqrt 2$, non torni mai indietro, ma ti avvicini al punto di partenza quanto vuoi, sempre di nuovo. La @fig:gsub-opening mostra i due percorsi.

::: figure fig:gsub-opening {fig=g12-gsub-opening width=1.0}
Due rette per $(0, 0)$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$, disegnate come un quadrato con i lati opposti incollati. (a) La retta di pendenza $2/3$ si chiude. È una circonferenza di lunghezza $\sqrt{13}$. (b) La retta di pendenza $\sqrt 2$ per $0 \le t \le 29$. I punti segnati sul lato sinistro hanno altezza $n\sqrt 2$ modulo $1$ per $n = 5$, $12$ e $29$.
:::

Tutte e due le rette sono sottogruppi del toro. La prima è una circonferenza al suo interno. La seconda è una curva liscia, ma nessun ingrandimento attorno al punto di partenza la mostra come un'unica curva. La differenza decide quali sottogruppi sono sottovarietà del gruppo di Lie e quali quozienti sono varietà. Il criterio è una condizione: il sottogruppo deve essere chiuso.

La Sezione 3.1 studia le due rette. La Sezione 3.2 dimostra che un sottogruppo chiuso di un gruppo di Lie è un gruppo di Lie, e la Sezione 3.3 descrive i sottogruppi che non sono chiusi. La Sezione 3.4 rende una varietà l'insieme delle classi laterali di un sottogruppo chiuso. Nella Sezione 3.5 ogni orbita è una varietà di questo tipo, e riferimenti, sottospazi e bandiere ne sono esempi. Un gruppo è un fibrato sul suo quoziente (Sezione 3.6), e una successione esatta confronta i loro gruppi fondamentali. La Sezione 3.7 la usa per $SU(n)$, $U(n)$, $Sp(n)$ e $SO(n)$. La Sezione 3.8 scompone un gruppo di matrici in un gruppo compatto e uno spazio vettoriale, e la Sezione 3.9 calcola.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un sottogruppo di un gruppo di Lie è una sottovarietà regolare, e trovare la sua algebra di Lie;
- usare la struttura liscia di $G/H$ e determinarne la dimensione;
- descrivere un'orbita come quoziente e determinarne la dimensione dall'algebra di Lie;
- calcolare gruppi fondamentali e componenti con la successione esatta di $H \subseteq G \to G/H$;
- trovare il sottogruppo compatto massimale di un gruppo di matrici definito da equazioni;
- calcolare il fattore polare di una matrice, con una stima dell'errore.

## Prerequisiti

Dal Capitolo 1: i gruppi classici, le componenti e $\operatorname{Ad}$. Dal Capitolo 2: l'applicazione esponenziale e i primi termini della formula di Baker-Campbell-Hausdorff. Da G4: Capitolo 12, submersioni e carte a fette. Da G5: il gruppo fondamentale. Da A2: la decomposizione polare nel Capitolo 9.
