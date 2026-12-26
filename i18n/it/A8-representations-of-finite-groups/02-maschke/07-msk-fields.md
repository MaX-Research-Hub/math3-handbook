---
title: Quando il campo conta
source: content/A8-representations-of-finite-groups/02-maschke/07-msk-fields.md
source_hash: "baf8aa15"
translator: agent
reviewed_by: ""
---

Il teorema di Maschke vale su ogni campo la cui caratteristica non divide $|G|$. Ma le componenti irriducibili dipendono dal campo e su $\mathbb{F}_p$, con $p \mid |G|$, il teorema non vale.

La rotazione $r$ di $120^\circ$ dà una rappresentazione di $C_3$ su $\mathbb{R}^2$. Il suo polinomio caratteristico $x^2 + x + 1$ non ha radici reali, quindi $r$ non ha autovettori reali e $\mathbb{R}^2$ è irriducibile su $\mathbb{R}$. Su $\mathbb{C}$ le radici $\omega$ e $\omega^2$ danno due rette invarianti, generate da $(1, -i)$ e $(1, i)$, come mostra la @fig:msk-real-complex. Il polinomio $x^2 + x + 1$ è irriducibile anche su $\mathbb{Q}$, quindi la matrice intera $\begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ dà una rappresentazione irriducibile di $C_3$ di grado $2$ su $\mathbb{Q}$. Per il teorema cinese dei resti, $\mathbb{Q}[C_3] \cong \mathbb{Q}[x]/(x^3 - 1) \cong \mathbb{Q} \times \mathbb{Q}(\omega)$, e questo piano è il fattore $\mathbb{Q}(\omega)$.

::: figure fig:msk-real-complex {fig=a8-msk-real-complex width=0.95}
A sinistra: la rotazione di $120^\circ$ sposta ogni retta di $\mathbb{R}^2$. A destra: su $\mathbb{C}$ essa ha gli autovalori $\omega$ e $\omega^2$ sulla circonferenza goniometrica, con autovettori $(1, -i)$ e $(1, i)$.
:::

Ora prendiamo il piano del triangolo, con le matrici intere di $S_3$, su campi di caratteristica diversa. La @fig:msk-fields elenca le risposte.

- Caratteristica $0$: $k[S_3] \cong k \times k \times M_2(k)$ per $k = \mathbb{Q}, \mathbb{R}, \mathbb{C}$ (@prop:artw-cs3), e il piano è irriducibile su ciascuno.
- $\mathbb{F}_5$ e $\mathbb{F}_7$: $p \nmid 6$, quindi $k[S_3]$ è semisemplice. Un controllo di tutte le rette mostra che il piano non ha rette invarianti.
- $\mathbb{F}_2$: $2 \mid 6$, quindi $\mathbb{F}_2[S_3]$ non è semisemplice per la @prop:msk-converse. La rappresentazione segno coincide con quella banale, poiché $-1 = 1$. Il piano non ha rette invarianti.
- $\mathbb{F}_3$: il vettore $v_1 - v_2$ è fissato da $r$, poiché $r(v_1 - v_2) = v_2 - v_3 = v_1 + 2v_2 = v_1 - v_2$. Ogni riflessione lo manda nel suo opposto, quindi la sua retta è la rappresentazione segno. È l'unica retta invariante, quindi non ha un complemento invariante. Su $\mathbb{F}_3$ questo piano non è $V_0$: in $V_0$ la retta invariante è quella di $(1, 1, 1)$, che è banale.

::: figure fig:msk-fields {fig=a8-msk-fields width=0.95}
Il piano di $S_3$ su un campo di caratteristica $p$. Per $p = 0, 5, 7$ l'algebra $k[S_3]$ è semisemplice e il piano è irriducibile. Per $p = 2$ il segno coincide con la rappresentazione banale; per $p = 3$ il piano ha una retta invariante senza complemento.
:::

Restano due domande. Su $\mathbb{R}$, una rappresentazione irriducibile può avere $\operatorname{End}_G$ uguale a $\mathbb{R}$, $\mathbb{C}$ o ai quaternioni; il Capitolo 10 le distingue con un criterio sui caratteri. Quando $p$ divide $|G|$, le rappresentazioni su $\mathbb{F}_p$ non sempre si decompongono, e il Capitolo 11 le presenta.

::: check chk:msk-fields
1. La rotazione di $90^\circ$ è irriducibile su $\mathbb{R}$? Su $\mathbb{C}$?
2. Su $\mathbb{F}_3$, quali vettori del piano fissa $s_3$?
3. Su $\mathbb{F}_3$, la rappresentazione segno di $S_3$ differisce da quella banale?
:::
