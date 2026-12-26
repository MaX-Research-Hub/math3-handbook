---
title: Sistemi di radici
source: content/A9-lie-algebras/07-root-systems/index.md
source_hash: "425a18f4"
translator: agent
reviewed_by: ""
---

Prendi un insieme finito di vettori nel piano e fai avere a ogni vettore uno specchio: la retta per $0$ ortogonale a esso. Supponi che ogni specchio mandi l'insieme in sé stesso e che sposti ogni vettore dell'insieme di un multiplo intero del vettore a cui appartiene. Supponi inoltre che l'insieme non sia contenuto in un'unica retta e che una retta per $0$ contenga al più due dei vettori. Quanti insiemi di questo tipo esistono? Ce ne sono quattro, a meno di applicazioni lineari che conservano questi interi (@fig:rsys-opening).

::: figure fig:rsys-opening {fig=a9-rsys-opening width=1}
I quattro sistemi di radici di rango $2$: (a) $A_1 \times A_1$ con $4$ radici, (b) $A_2$ con $6$, (c) $B_2$ con $8$, (d) $G_2$ con $12$. In (c) e (d) le radici lunghe sono disegnate in nero. Tutte le altre radici sono disegnate a colori.
:::

Il Capitolo 6 ha trovato tali insiemi all'interno delle algebre di Lie semisemplici. Questo capitolo dimentica le algebre e studia gli insiemi di vettori mediante la geometria del piano e la geometria euclidea. La dimensione può essere qualsiasi. Scopriamo che un numero limitato di vettori, le radici semplici, determina tutti gli altri. Alla fine torniamo alle algebre: un'algebra semisemplice è semplice esattamente quando il suo insieme di radici non si spezza in due parti ortogonali.

## Obiettivi

Dopo questo capitolo saprai:

- verificare gli assiomi di un sistema di radici per un dato insieme di vettori;
- determinare l'angolo e il rapporto tra le lunghezze di due radici a partire da due interi;
- dimostrare che esistono esattamente quattro sistemi di radici di rango $2$;
- trovare le radici positive e le radici semplici che appartengono a un vettore, e dimostrare che le radici semplici formano una base;
- mettere in corrispondenza le basi con le camere di Weyl;
- costruire tutte le radici positive a partire dalle radici semplici e calcolare le loro altezze;
- decomporre un sistema di radici in parti irriducibili e decidere se un'algebra di Lie semisemplice è semplice a partire dalle sue radici;
- scrivere i sistemi di radici $A_n$, $B_n$, $C_n$ e $D_n$ con una base per ciascuno.

## Prerequisiti

Dal Capitolo 6 servono le [[lie-algebra-root|radici]] di un'algebra semisemplice, le coradici, lo spazio euclideo delle radici (@thm:rtsp-euclidean) e la tabella della @prop:rtsp-classical-roots. La Sezione 7.8 usa gli ideali di un'algebra semisemplice del Capitolo 4. Da «Algebra lineare» servono i [[inner-product|prodotti scalari]] e i [[householder-reflection|riflessioni di Householder]] (Capitolo 10). Da «Dimostrazioni» servono le [[equivalence-relation|relazioni di equivalenza]] e i [[hasse-diagram|diagrammi di Hasse]] (Capitolo 6). Le dimostrazioni nelle Sezioni da 7.3 a 7.7 non usano algebre di Lie.

## Convenzioni

Uno spazio euclideo è uno spazio vettoriale reale $E$ di dimensione finita munito di un prodotto scalare $(\,\cdot\,, \cdot\,)$, e supponiamo $E \neq 0$. La lunghezza di $v \in E$ è $\sqrt{(v, v)}$. In $\mathbb{R}^n$ usiamo il prodotto scalare standard e $\varepsilon_1, \dots, \varepsilon_n$ è la base standard. Per $v \in E$ e un $\alpha \in E$ non nullo scriviamo
$$ \langle v, \alpha \rangle = \frac{2(v, \alpha)}{(\alpha, \alpha)} . $$ {#eq:rsys-pairing}
Questo è il simbolo del Capitolo 6. È lineare nella prima variabile e non nella seconda. Non cambia quando moltiplichiamo il prodotto scalare per un numero positivo.
