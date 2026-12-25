---
title: "Stessa forma, dimensione diversa: similitudine e scala"
source: content/S12-geometry-and-transformations/06-similar-shapes/index.md
source_hash: "189c6947"
translator: agent
reviewed_by: ""
---

Mai è sulla sponda di un fiume. Un albero $T$ cresce sull'altra sponda, e Mai vuole sapere quanto è largo il fiume. Non può attraversarlo e non ha una corda abbastanza lunga. Ha quattro bastoni e un metro.

Pianta il bastone $A$ sulla sua sponda, di fronte all'albero. Cammina 12 m lungo la sponda e lì pianta il bastone $B$. Cammina altri 4 m e pianta il bastone $C$. Poi si allontana dal fiume ad angolo retto e cammina finché il bastone $B$ nasconde l'albero. Lì pianta il bastone $D$ e trova $CD = 5$ m. La @fig:simf-opening mostra i suoi bastoni.

::: figure fig:simf-opening {fig=s12-simf-opening width=0.55}
Il fiume visto dall'alto. Il bastone $A$ è di fronte all'albero $T$. I bastoni $A$, $B$ e $C$ sono sulla sponda, e da $D$ il bastone $B$ nasconde l'albero. La domanda è: quanto vale la larghezza $AT$?
:::

I due triangoli $TAB$ e $DCB$ non hanno la stessa dimensione. Quello piccolo è sulla sponda di Mai, e Mai può misurarlo. Ma hanno la stessa forma, e questo fatto dà la larghezza del fiume. In questo capitolo impari quando due figure hanno la stessa forma, e dimostri un criterio per farlo. Con il criterio, Mai trova la larghezza nella @sec:simf-two-angles.

Nel Capitolo 5 due figure erano congruenti quando traslazioni, simmetrie assiali e rotazioni portavano una figura sull'altra. In questo capitolo aggiungiamo un'altra trasformazione, l'omotetia da un punto, che conserva la forma e cambia la dimensione. Hai incontrato disegni in scala in S9. Ora dimostri perché funzionano.

::: note {for=teachers}
Il capitolo definisce un'omotetia da un centro con un fattore di scala $k$, e chiama due figure simili quando un'omotetia e una catena di isometrie portano una figura sull'altra. Prende un fatto dal Capitolo 4: le isometrie conservano lunghezze e angoli. Il fatto che un'omotetia porta ogni segmento in un segmento parallelo lungo $k$ volte tanto è dimostrato nella @sec:simf-parallel-cut, con le aree dei triangoli, come nel Libro VI di Euclide. Da ciò il capitolo dimostra il criterio AA con il criterio ALA del Capitolo 5, e poi le regole $k^2$ per le aree e $k^3$ per i volumi. L'ultima sezione dimostra che ogni circonferenza ha lo stesso $\pi$, come promesso in S7. Gli errori tipici sono accoppiare i lati in ordine sbagliato, sommare un numero a ogni lato invece di moltiplicare, e moltiplicare un'area per $k$ invece che per $k^2$. Kiselev [@kiselev2006] e Jacobs [@jacobs2003] danno lo stesso ordine di idee, e il corso giapponese per la terza media [@kodaira1992b] ha molti problemi di altezze e distanze.
:::

## Obiettivi

Dopo questo capitolo saprai:

- eseguire un'omotetia da un centro con un fattore di scala, su carta e sulla griglia, e trovare il centro e il fattore di scala di un'omotetia;
- dire quando due figure sono simili, e trovare i lati mancanti di triangoli simili dall'ordine delle lettere;
- dimostrare che una retta parallela a un lato di un triangolo taglia gli altri due lati nello stesso rapporto;
- dimostrare il criterio AA per i triangoli simili, e usarlo per trovare altezze dalle ombre e larghezze dei fiumi;
- spiegare perché le aree cambiano con $k^2$ e i volumi con $k^3$, e dimostrare che ogni circonferenza ha lo stesso $\pi$.

## Prima di cominciare

Dal Capitolo 4 ti servono le [[rigid-motion|isometrie]] e il fatto che conservano lunghezze e angoli (@prop:mov-basic). Dal Capitolo 5 ti servono le [[congruent-figures|figure congruenti]], il [[asa-test|criterio ALA]] (@thm:cng-asa) e i fatti sui lati di un [[parallelogram|parallelogramma]] (@thm:cng-parallelogram). Dal Capitolo 1 ti servono gli [[corresponding-angles|angoli corrispondenti]] e gli [[vertically-opposite-angles|angoli opposti al vertice]], e dal Capitolo 2 la [[angle-sum-of-triangle|somma degli angoli di un triangolo]]. Da S9, Capitolo 10, ti servono il [[scale-factor|fattore di scala]] (@def:scl-factor) e i [[ratio|rapporti]]. Da S7 ti serve l'[[area|area]] di un triangolo, metà del prodotto della base per l'[[height-of-shape|altezza]] (@prop:cutm-triangle), e la lunghezza della [[circumference|circonferenza]].
