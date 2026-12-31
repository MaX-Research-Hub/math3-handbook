---
title: Curve del piano con punti scoppiati
source: content/G7-algebraic-varieties/09-blowing-up/08-blw-classes.md
source_hash: "ac8c9a83"
translator: agent
reviewed_by: ""
---

## La classe di una curva

Siano $p_1, \dots, p_r$ punti distinti di $\mathbb{P}^2$ e sia $\sigma : S \to \mathbb{P}^2$ lo scoppiamento in questi punti, con le curve eccezionali $E_1, \dots, E_r$. Una curva irriducibile su $S$ è una delle $E_i$ oppure la trasformata stretta di una curva piana irriducibile. Ammettiamo le molteplicità come per le curve piane. Quindi una *curva su $S$* è una somma finita di curve irriducibili con coefficienti $\ge 0$, non tutti nulli. La trasformata stretta di una forma $F$ è la somma delle trasformate strette dei suoi fattori irriducibili, ognuna tante volte quante compare.

::: definition def:blw-class (Classe di una curva) {lean="none: Mathlib has no strict transforms of plane curves on a blown-up plane, so their classes in Z^(r + 1) have no statement there"}
Sia $F$ una curva piana di grado $d$ con le molteplicità $m_i = m_{p_i}(F)$. La **classe su un piano scoppiato** della sua trasformata stretta è $(d; m_1, \dots, m_r) \in \mathbb{Z}^{r + 1}$. La classe di $E_i$ è $(0; 0, \dots, -1, \dots, 0)$ con $-1$ in posizione $i$. La classe di una somma di curve è la somma delle classi. Per due classi poni
$$ (d; m_1, \dots, m_r) \cdot (d'; m_1', \dots, m_r') = dd' - \sum_{i = 1}^r m_im_i' . $$ {#eq:blw-form}
Il *numero di autointersezione* di una curva è il valore di questo prodotto per la sua classe con se stessa.
:::

Tutto è coerente, poiché i gradi e le molteplicità si sommano in un prodotto di forme. La classe di $E_i$ è scelta in modo che la trasformata totale abbia una classe semplice. Contiene $E_i$ con la molteplicità $m_i$ (@exr:blw-total), quindi la sua classe è
$$ (d; m_1, \dots, m_r) + \sum_i m_i(0; 0, \dots, -1, \dots, 0) = (d; 0, \dots, 0) . $$ {#eq:blw-total-class}

Intorno a ogni punto $q$ di $S$ una curva $C$ su $S$ ha un'equazione $f$ in coordinate locali di un piano (@cor:blw-smooth-surface). Per due curve $C$ e $D$ con equazioni $f$ e $g$ intorno a $q$ poni $i_q(C, D) = \dim_k \mathcal{O}_{S, q}/(f, g)$, come nel piano.

::: theorem thm:blw-classes (Punti comuni e classi) {lean="none: Mathlib has no curves on a blown-up plane with their intersection numbers, so the formula with the classes has no statement there"}
Siano $C$ e $D$ curve su $S$ senza componenti comuni. Allora
$$ \sum_{q \in S}i_q(C, D) = [C] \cdot [D] , $$ {#eq:blw-classes}
dove $[C]$ e $[D]$ sono le classi. In particolare $[C] \cdot [D] \ge 0$, ed è $0$ esattamente quando $C$ e $D$ sono disgiunte.
:::

::: proof
Tutti e due i membri sono additivi in $C$ e in $D$ (@thm:bzt-rules). Quindi siano $C$ e $D$ irriducibili.

*Due trasformate strette.* Supponi che $C$ e $D$ vengano dalle forme $F$ e $G$ di gradi $d$ e $d'$. Fuori dalle curve $E_i$ l'applicazione $\sigma$ è un isomorfismo. Per l'@eq:blw-noether-step la somma degli $i_q(C, D)$ su $q \in E_i$ è $i_{p_i}(F, G) - m_im_i'$. Questo vale anche se $m_i$ o $m_i'$ è $0$. Il teorema di Bézout (@thm:bzt-bezout) dà
$$ \sum_{q \in S}i_q(C, D) = \sum_{p \in \mathbb{P}^2}i_p(F, G) - \sum_i m_im_i' = dd' - \sum_i m_im_i' . $$

*Una trasformata stretta e $E_i$.* Il prodotto delle classi è $m_i$. Se $m_i = 0$, le curve sono disgiunte. Altrimenti prendiamo $p_i$ come origine di coordinate tale che $x = 0$ non sia una retta tangente a $F$. Nella prima carta $E_i$ ha equazione $x = 0$. Per il @lem:blw-ring la somma dei numeri $\dim \mathcal{O}_q/x\mathcal{O}_q$ è $\dim \mathcal{O}_1/x\mathcal{O}_1 = m_i$.

*Due curve eccezionali.* $E_i$ ed $E_j$ con $i \ne j$ sono disgiunte, e il prodotto delle loro classi è $0$.
:::

## Curve negative

La curva $E_i$ ha numero di autointersezione $-1$.

::: corollary cor:blw-negative (Curve che non possono muoversi) {lean="none: Mathlib has no curves on a blown-up plane with their classes, so this corollary has no statement there"}
Sia $C$ una curva irriducibile su $S$ con $[C] \cdot [C] < 0$. Allora $C$ è l'unica curva su $S$ con classe $[C]$.
:::

::: proof
Sia $D$ una curva con $[D] = [C]$. Allora $[C] \cdot [D] < 0$, quindi $C$ e $D$ hanno una componente comune, che è $C$. Quindi $D = C + D'$, dove $D'$ è $0$ oppure una curva di classe $0$. Una curva di grado $0$ è una somma $\sum n_iE_i$ con classe $(0; -n_1, \dots, -n_r)$. Quindi $D' = 0$.
:::

::: example ex:blw-hexagon (L'esagono)
Scoppiamo i tre punti coordinati come nella @prop:blw-cremona. La retta $x = 0$ passa per $p_2$ e $p_3$, quindi $L_1$ ha classe $(1; 0, 1, 1)$. Allo stesso modo $L_2$ ha $(1; 1, 0, 1)$ e $L_3$ ha $(1; 1, 1, 0)$. Tutti e sei i lati dell'esagono della @fig:blw-cremona hanno numero di autointersezione $-1$. Il prodotto di due lati diversi è $1$ per i lati vicini, per esempio $L_1 \cdot E_2 = 1$, e $0$ negli altri casi, per esempio $L_1 \cdot L_2 = 1 - 1 = 0$.
:::

Prendi sei punti del piano, mai tre allineati e non tutti su una conica. Danno $27$ curve con numero $-1$: le $6$ curve $E_i$, le $15$ rette per due dei punti e le $6$ coniche per cinque di questi. Nel Capitolo 11 diventano le $27$ rette di una superficie cubica.

## Oltre le curve

Una superficie può essere singolare lungo un'intera curva, quindi gli scoppiamenti di punti non bastano per la sua risoluzione. Si può anche scoppiare lungo una sottovarietà liscia. Il teorema di Hironaka [@hironaka1964] vale in tutte le dimensioni. Sia $X$ una varietà proiettiva irriducibile su un campo di caratteristica $0$. Allora esistono una varietà proiettiva liscia $X'$ e un morfismo birazionale $X' \to X$ che è un isomorfismo sui punti lisci di $X$. È una composizione di scoppiamenti lungo sottovarietà lisce. Non dimostriamo né usiamo questo teorema.

::: check chk:blw-classes
1. Calcola il numero di autointersezione della trasformata stretta di una cubica nodale, se scoppiamo il suo nodo.
2. Sia $r = 1$. Dimostra che le rette per $p_1$ danno curve disgiunte su $S$ con numero di autointersezione $0$.
3. Due coniche passano per gli stessi quattro punti $p_1, \dots, p_4$, e scoppiamo questi punti. Quanti punti comuni hanno le trasformate strette?
:::
