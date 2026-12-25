---
title: Due angoli uguali
source: content/S12-geometry-and-transformations/06-similar-shapes/04-simf-two-angles.md
source_hash: "c2e7bf53"
translator: agent
reviewed_by: ""
---

Per dimostrare che due triangoli sono simili, non dobbiamo trovare l'omotetia e i movimenti. Come per la congruenza nel Capitolo 5, basta un criterio breve. Per i triangoli simili il criterio richiede solo due angoli.

## Il criterio AA

::: theorem thm:simf-aa (Il criterio AA)
Siano $ABC$ e $DEF$ triangoli con
$$
\angle A = \angle D, \qquad \angle B = \angle E.
$$
Allora $ABC \sim DEF$. Quindi $\angle C = \angle F$, e
$$
\frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA}.
$$
:::

Il nome AA significa «angolo, angolo». L'enunciato del @thm:simf-aa è il **criterio AA**. La @fig:simf-aa-proof mostra i due passi della dimostrazione: prima un'omotetia che porta alla dimensione giusta, poi il criterio ALA del Capitolo 5.

::: figure fig:simf-aa-proof {fig=s12-simf-aa-proof width=0.85}
La dimostrazione del criterio AA. L'omotetia da $A$ con fattore di scala $k = DE \div AB$ trasforma $ABC$ in $AB_1C_1$, con $AB_1 = DE$. Allora $AB_1C_1$ e $DEF$ hanno un lato e i due angoli ai suoi estremi uguali, quindi sono congruenti.
:::

::: proof
Sia $k = DE \div AB$. L'omotetia da $A$ con fattore di scala $k$ trasforma $B$ in $B_1$ e $C$ in $C_1$. Allora $AB_1 = k \times AB = DE$.

L'angolo di $AB_1C_1$ in $A$ ha per lati le stesse semirette dell'angolo di $ABC$ in $A$, perché $B_1$ sta sulla semiretta $AB$ e $C_1$ sulla semiretta $AC$. Quindi è uguale a $\angle A$, e quindi a $\angle D$. L'angolo in $B_1$ è uguale a $\angle B$, per la @prop:simf-basic, e quindi a $\angle E$.

Allora $AB_1C_1$ e $DEF$ hanno $AB_1 = DE$ e gli angoli agli estremi di questi lati uguali. Per il @thm:cng-asa, $AB_1C_1 \cong DEF$. Una catena di traslazioni, simmetrie assiali e rotazioni porta $AB_1C_1$ su $DEF$. L'omotetia e poi questa catena portano $ABC$ su $DEF$, quindi $ABC \sim DEF$. Il resto segue dalla @prop:simf-parts.
:::

La somma degli angoli del Capitolo 2 spiega perché due angoli bastano. Se due angoli di un triangolo sono uguali a due angoli di un altro, anche i terzi angoli sono uguali, per il @cor:asum-third-angle. Quindi il criterio AA dice: triangoli con gli stessi tre angoli sono simili. Per due triangoli rettangoli, basta un'altra coppia di angoli uguali.

Confronta con la @sec:simf-similar. Per i quadrilateri, angoli uguali non bastavano per avere figure simili. Per i triangoli sì. Un triangolo non può cambiare forma conservando i suoi angoli, come fa un quadrato che diventa un rettangolo.

## Altezze dalle ombre

Il sole è lontano, quindi i suoi raggi sono paralleli. In un dato istante formano ovunque lo stesso angolo con il terreno piano. La @fig:simf-shadow mostra un albero e un bastone al sole.

::: figure fig:simf-shadow {fig=s12-simf-shadow width=0.85}
Un albero e un bastone su terreno piano nello stesso istante. Il bastone è alto 1.5 m e la sua ombra è lunga 2 m. L'ombra dell'albero è lunga 12 m. I raggi del sole sono paralleli, quindi i due triangoli rettangoli hanno gli stessi angoli.
:::

::: example ex:simf-shadow (L'altezza di un albero)
Un bastone di 1.5 m è piantato in verticale e proietta un'ombra di 2 m. Nello stesso istante l'ombra di un albero è lunga 12 m. Quanto è alto l'albero?

Passo 1. Il bastone e l'albero sono verticali, quindi formano ciascuno un angolo retto con il terreno.

Passo 2. I raggi del sole sono paralleli e il terreno è una trasversale. Quindi gli angoli tra i raggi e il terreno sono angoli corrispondenti, e sono uguali per la @prop:apl-corresponding.

Passo 3. Per il @thm:simf-aa, il triangolo dell'albero e il triangolo del bastone sono simili. Le ombre corrispondono, quindi il fattore di scala è $k = 12 \div 2 = 6$.

Passo 4. L'altezza dell'albero è $6 \times 1.5 = 9$ m.
:::

Puoi anche scrivere tutto con un'unica proporzione. Se $h$ è l'altezza dell'albero, allora
$$
\frac{h}{1.5} = \frac{12}{2}, \qquad h = 1.5 \times 6 = 9.
$$

## La larghezza del fiume

Ora torniamo a Mai e al fiume della pagina iniziale. La @fig:simf-river mostra i suoi quattro bastoni.

::: figure fig:simf-river {fig=s12-simf-river width=0.55}
I bastoni di Mai visti dall'alto. Gli angoli in $A$ e $C$ sono angoli retti, e i due angoli in $B$ sono opposti al vertice. Quindi i triangoli $ABT$ e $CBD$ sono simili, e $AT \div CD = AB \div CB$.
:::

::: example ex:simf-river (Da una sponda all'altra)
Il bastone $A$ è di fronte all'albero $T$. Mai misura $AB = 12$ m, $BC = 4$ m e $CD = 5$ m. Gli angoli in $A$ e $C$ sono angoli retti, e $T$, $B$ e $D$ stanno su una retta. Quanto è largo il fiume?

Passo 1. Gli angoli $ABT$ e $CBD$ sono opposti al vertice, quindi sono uguali per il @thm:apl-vertically-opposite.

Passo 2. Gli angoli in $A$ e $C$ sono angoli retti. Per il @thm:simf-aa, $ABT \sim CBD$.

Passo 3. Il lato $AB$ corrisponde a $CB$, quindi il fattore di scala da $CBD$ ad $ABT$ è $12 \div 4 = 3$.

Passo 4. Il lato $AT$ corrisponde a $CD$, quindi $AT = 3 \times 5 = 15$ m. Il fiume è largo 15 m.
:::

Nel Capitolo 5 un topografo trovò la larghezza di un fiume con due triangoli congruenti. Con quel metodo bisognava allontanarsi dal fiume di un tratto lungo quanto la sua larghezza. Mai si allontana dal fiume di soli 5 m, perché può rendere $BC$ corto e moltiplicare per il fattore di scala.

::: check chk:simf-two-angles
1. Un triangolo ha gli angoli $50^\circ$ e $60^\circ$. Un altro ha gli angoli $60^\circ$ e $70^\circ$. Sono simili?
2. Un palo di 2 m proietta un'ombra di 3 m. Nello stesso istante un edificio proietta un'ombra di 18 m. Quanto è alto l'edificio?
3. Due triangoli rettangoli hanno ciascuno un angolo di $30^\circ$. Sono simili? Perché?
:::
