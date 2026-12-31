---
title: "Collegamento: che cosa aggiungono gli schemi"
source: content/G7-algebraic-varieties/12-spaces-with-functions/09-vspc-link-g13.md
source_hash: "cfc50a05"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi continua con G13 Teoria degli schemi. Non contiene dimostrazioni, e nient'altro nel libro dipende da questa sezione.

## Tre cose che una varietà non vede {#sec:vspc-g13-link}

La regola che assegna a ogni insieme aperto $U$ l'anello $\mathcal{O}_X(U)$, con le condizioni di restrizione e sui pezzi locali, è un *fascio* di funzioni su $X$. F6 Teoria delle categorie definisce i fasci in generale, e i loro elementi non devono essere funzioni. Uno *schema*, oggetto di G13, è uno spazio dotato di un fascio di anelli incollato a partire da pezzi affini. I pezzi sono gli spettri $\operatorname{Spec} A$ di anelli, con la topologia che conosciamo da A7 (@def:prsp-spectrum). Ci sono tre differenze rispetto a una varietà.

*Più punti.* I punti di $\operatorname{Spec} A$ sono tutti gli ideali primi di $A$. I punti di una varietà sono quelli massimali (@prop:avar-closed-points). Una curva in una superficie è allora anche un punto della superficie, e una varietà irriducibile ha un punto la cui chiusura è tutta la varietà.

*Più funzioni.* L'anello $A$ può avere elementi nilpotenti. Sia $\operatorname{char} k \ne 2$ e considera l'applicazione $\varphi : \mathbb{A}^1 \to \mathbb{A}^1$, $x \mapsto x^2$. La sua fibra sopra $a$ ha equazione $x^2 = a$, e l'anello naturale per la fibra è $k[x]/(x^2 - a)$, di dimensione $2$ su $k$. Per $a \ne 0$ questo è l'anello $k \times k$ di due punti. Per $a = 0$ è $k[x]/(x^2)$. Come varietà la fibra sopra $0$ è un punto con anello $k$, e il numero $2$ si perde. Come schema è un punto con anello $k[x]/(x^2)$, un punto di molteplicità $2$ (@fig:vspc-scheme). La funzione $x$ su questo schema ha valore $0$ nell'unico punto, ma non è $0$. Quindi una funzione non è più determinata dai suoi valori.

*Anelli base più generali.* Al posto di $k[X]$ si può ammettere qualsiasi anello commutativo. Lo spazio $\operatorname{Spec} \mathbb{Z}$ ha un punto per ogni numero primo e un punto per l'ideale $0$, e un numero $n$ è una funzione su questo spazio, con valore $n \bmod p$ in $p$. L'equazione $y^2 = x^3 - x$ definisce uno spazio su $\operatorname{Spec} \mathbb{Z}$, le cui parti sopra i punti $p$ sono le curve modulo $p$.

::: figure fig:vspc-scheme {fig=g7-vspc-scheme width=0.95}
La parabola $a = x^2$ e le sue fibre. Sopra $a \ne 0$ ci sono due punti. Sopra $a = 0$ una varietà vede un punto con anello $k$, mentre uno schema vede un punto con anello $k[x]/(x^2)$ di dimensione $2$. La freccia rappresenta la funzione $x$ con $x^2 = 0$.
:::

Il metodo resta lo stesso. Uno schema si incolla come nel @thm:vspc-gluing, un'applicazione verso uno schema affine è un omomorfismo di anelli come nella @prop:vspc-to-affine, e gli schemi separati hanno diagonale chiusa.
