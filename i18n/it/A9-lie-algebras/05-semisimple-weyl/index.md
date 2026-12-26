---
title: Algebre semisemplici e teorema di completa riducibilità di Weyl
source: content/A9-lie-algebras/05-semisimple-weyl/index.md
source_hash: "7ec381e6"
translator: agent
reviewed_by: ""
---

Su ogni modulo $V(m)$ di $\mathfrak{sl}_2$ del Capitolo 2, l'elemento $h$ agisce tramite una matrice diagonale e $e$ tramite una nilpotente (@fig:ssla-opening). Le matrici dipendono dal modulo, ma non i due tipi. Inoltre, ogni modulo di $\mathfrak{sl}_2$ di dimensione finita su $\mathbb{C}$ si scompone in moduli $V(m)$ (@prop:sltw-complete-reducibility).

::: figure fig:ssla-opening {fig=a9-ssla-opening width=0.8}
Le matrici di $h$ ed $e$ su $V(3)$ nella base $v_0, v_1, v_2, v_3$. La matrice di $h$ è diagonale. La matrice di $e$ ha i suoi tre elementi non nulli sopra la diagonale, quindi vi si ha $e^4 = 0$.
:::

Questo capitolo mostra che entrambi i fatti valgono per ogni algebra di Lie semisemplice su $\mathbb{C}$. Ogni elemento è la somma di una parte semisemplice e una parte nilpotente, e ogni modulo di dimensione finita rispetta questa somma. Ogni tale modulo è una somma diretta di moduli irriducibili. Questo secondo fatto è il teorema di Weyl, e la sua dimostrazione usa un operatore, l'elemento di Casimir.

## Obiettivi

Dopo questo capitolo saprai:

- determinare la decomposizione di Jordan astratta di un elemento di un'algebra di Lie semisemplice;
- calcolare la base duale di una base rispetto a una forma di traccia, e l'elemento di Casimir di un modulo;
- dimostrare che l'elemento di Casimir commuta con l'azione, e determinare il numero con cui agisce su un modulo irriducibile;
- dimostrare il teorema di Weyl, prima per un sottomodulo di codimensione $1$ e poi per ogni sottomodulo;
- dimostrare che una rappresentazione trasforma le parti semisemplici in parti semisemplici e le parti nilpotenti in parti nilpotenti;
- dimostrare il primo lemma di Whitehead, e scomporre un modulo di $\mathfrak{sl}_2$ nelle sue componenti isotipiche;
- fornire moduli privi di complemento quando manca un'ipotesi del teorema.

## Prerequisiti

Dal Capitolo 1 servono i [[lie-module|moduli]], i [[irreducible-lie-module|moduli irriducibili]] e le [[lie-derivation|derivazioni]]. Dal Capitolo 2 servono i moduli $V(m)$ di $\mathfrak{sl}_2$, che ricordiamo qui sotto. Dal Capitolo 3 servono le [[semisimple-lie-algebra|algebre di Lie semisemplici]]. Dal Capitolo 4 servono la [[trace-form|forma di traccia]], la [[killing-form|forma di Killing]], entrambi i criteri di Cartan, e il teorema secondo cui tutte le derivazioni di un'algebra semisemplice sono interne. Da «Algebra lineare avanzata» servono le basi duali (Capitolo 3) e la [[jordan-chevalley-decomposition|decomposizione di Jordan-Chevalley]] (Capitolo 5). Da «Moduli» servono i [[semisimple-module|moduli semisemplici]] e il [[schur-lemma|lemma di Schur]] (Capitolo 10).

## Convenzioni

Ogni algebra di Lie e ogni modulo ha dimensione finita, salvo diversa indicazione. Il campo è $\mathbb{C}$ nei risultati principali, e ogni enunciato specifica il proprio campo. Un modulo è detto banale quando $L$ vi agisce come $0$. Un complemento di un sottomodulo $W$ di $V$ è sempre un sottomodulo $U$ con $V = W \oplus U$.

Per $m \ge 0$, il modulo $V(m)$ di $\mathfrak{sl}_2$ ha la base $v_0, \dots, v_m$ con $v_i = f^iv_0/i!$ e
$$ hv_i = (m - 2i)v_i, \qquad ev_i = (m - i + 1)v_{i-1}, \qquad fv_i = (i + 1)v_{i+1}, $$ {#eq:ssla-vm}
dove $v_{-1} = v_{m+1} = 0$. Per il @thm:sltw-classification questi moduli sono irriducibili, e su $\mathbb{C}$ ogni modulo irriducibile di $\mathfrak{sl}_2$ di dimensione finita è isomorfo a esattamente uno di essi. $V(0)$ è il modulo banale $\mathbb{C}$, $V(1)$ è $\mathbb{C}^2$ e $V(2)$ è il modulo aggiunto.
