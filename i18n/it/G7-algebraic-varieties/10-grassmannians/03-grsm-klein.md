---
title: La quadrica di Klein
source: content/G7-algebraic-varieties/10-grassmannians/03-grsm-klein.md
source_hash: "b737af6a"
translator: agent
reviewed_by: ""
---

Per le rette di $\mathbb{P}^3$ ci sono sei coordinate e un'equazione. Quindi la geometria delle rette nello spazio è la geometria dei punti su una quadrica in $\mathbb{P}^5$.

## Quando due rette si incontrano?

Sia $L$ la retta per $[u]$ e $[v]$, e sia $L'$ la retta per $[u']$ e $[v']$. Hanno un punto comune esattamente quando i quattro vettori in $k^4$ sono linearmente dipendenti. Sviluppa quindi il determinante con righe $u, v, u', v'$ rispetto alle sue prime due righe. Con le coordinate di Plücker $p$ di $L$ e $p'$ di $L'$ otteniamo
$$ \det(u, v, u', v') = p_{01}p'_{23} - p_{02}p'_{13} + p_{03}p'_{12} + p_{12}p'_{03} - p_{13}p'_{02} + p_{23}p'_{01} . $$ {#eq:grsm-bilinear}
Scriviamo $B(p, p')$ per il secondo membro, per due vettori qualsiasi $p, p' \in k^6$. Sia $Q(p) = p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12}$ la forma della relazione di Plücker. Le due sono legate da
$$ B(p, p') = Q(p + p') - Q(p) - Q(p') , \qquad B(p, p) = 2Q(p) . $$ {#eq:grsm-polar}
Quindi $B$ è la forma bilineare simmetrica associata a $Q$. Se la caratteristica è $2$, allora $B(p, p) = 0$ per ogni $p$. Per questo motivo non dividiamo per $2$ e teniamo separate $Q$ e $B$.

::: proposition prop:grsm-klein (La quadrica di Klein)
1. $\mathrm{Gr}(2, 4) = V(Q) \subset \mathbb{P}^5$, e $V(Q)$ è un'ipersuperficie liscia di dimensione $4$, in ogni caratteristica.
2. Due rette $L$ e $L'$ di $\mathbb{P}^3$ con coordinate di Plücker $p$ e $p'$ si incontrano o coincidono se e solo se $B(p, p') = 0$.
3. Per un punto $a$ e un piano $h$ di $\mathbb{P}^3$ sia $\Pi_a$ l'insieme delle rette per $a$ e $\Pi_h$ l'insieme delle rette in $h$. Questi insiemi sono piani di $\mathbb{P}^5$ che stanno in $V(Q)$, e ogni piano che sta in $V(Q)$ è uno di questi.
:::

::: lean prop:grsm-klein
:::

L'ipersuperficie $V(Q)$ è la **quadrica di Klein**. La dimostrazione della parte 3 mostra anche quali rette di $\mathbb{P}^5$ ci stanno. Per un punto $a$ su un piano $h$ il *fascio* $(a, h)$ è l'insieme $\Pi_a \cap \Pi_h$ delle rette per $a$ in $h$. La @fig:grsm-klein mostra un fascio e la @fig:grsm-planes i due tipi di piani.

::: figure fig:grsm-klein {fig=g7-grsm-klein width=0.92}
I punti della quadrica di Klein, disegnati come una superficie a sinistra, sono rette dello spazio a destra. I punti $p$ e $q$ sono su una retta contenuta nella quadrica, quindi le rette $p$ e $q$ dello spazio si incontrano. I punti del segmento che li unisce sono rette di uno stesso fascio. I punti $p$ e $r$ non sono uniti da una retta della quadrica, e le rette sono sghembe. La vera quadrica ha dimensione $4$; al suo posto il disegno mostra una superficie.
:::

::: proof
1. L'equazione è il @thm:grsm-embedding. Le derivate parziali di $Q$ sono le sei coordinate a meno di segno e ordine, per esempio $\partial Q/\partial p_{02} = -p_{13}$. Non hanno uno zero comune in $\mathbb{P}^5$. Quindi $Q$ è una forma liscia, e $V(Q)$ è una varietà liscia di dimensione pura $4$ (@prop:tspc-smooth-form).
2. Questa è l'@eq:grsm-bilinear: il determinante è $0$ esattamente quando i due piani $\langle u, v \rangle$ e $\langle u', v' \rangle$ di $k^4$ hanno un vettore comune diverso da $0$.
3. *Sono piani.* Sia $a = [w]$. L'applicazione lineare $k^4 \to \Lambda^2 k^4$, $x \mapsto w \wedge x$, ha nucleo $\langle w \rangle$, quindi la sua immagine ha dimensione $3$. I punti dell'immagine sono le rette per $a$. Per $h = \mathbb{P}(H)$ con $\dim H = 3$, lo spazio $\Lambda^2 H$ ha dimensione $3$, e tutti i suoi vettori sono decomponibili per il @thm:wedge-decomposable. Quindi i suoi punti sono le rette in $h$.

   *Non ce ne sono altre.* Sia $E \subset V(Q)$ un piano, e siano $p, q$ due punti distinti di $E$. Allora $Q$ vale $0$ in $p$, in $q$ e in $p + q$, quindi $B(p, q) = 0$ per l'@eq:grsm-polar. Quindi due rette qualsiasi della famiglia $E$ si incontrano. Fissa due rette distinte $p$ e $q$ di $E$. Sia $a$ il loro punto comune e $h$ il piano che le contiene, con $a = [w]$, $p = w \wedge x$ e $q = w \wedge y$. I punti $sp + tq = w \wedge (sx + ty)$ sono le rette del fascio $(a, h)$. Quindi la retta di $\mathbb{P}^5$ per $p$ e $q$ è un fascio.

   Ora sia $l \in E$ una retta fuori da questo fascio. Incontra $p$ e $q$. O passa per $a$, oppure incontra $p$ e $q$ in due punti distinti e sta in $h$. Nel primo caso $p, q, l$ stanno nel piano $\Pi_a$. Generano il piano $E$, quindi $E = \Pi_a$. Nel secondo caso $E = \Pi_h$ nello stesso modo.
:::

::: figure fig:grsm-planes {fig=g7-grsm-planes width=0.9}
I due tipi di piani nella quadrica di Klein. A sinistra, le rette per un punto $a$. A destra, le rette in un piano $h$. In ogni famiglia due rette qualsiasi si incontrano, e ogni famiglia è un piano proiettivo di rette.
:::

Quindi la quadrica di Klein contiene due famiglie di piani, una per i punti e una per i piani di $\mathbb{P}^3$. Due piani distinti della stessa famiglia hanno esattamente un punto comune: per due punti distinti $a \ne b$ passa una sola retta, e due piani distinti $h \ne h'$ si incontrano in una retta. Due piani $\Pi_a$ e $\Pi_h$ di famiglie diverse sono disgiunti se $a \notin h$. Se $a \in h$, la loro intersezione è un fascio, una retta di $\mathbb{P}^5$.

## Le rette che incontrano una retta data

::: example ex:grsm-four-equations (Di nuovo le quattro rette)
Riprendiamo l'@ex:grsm-golden. Le coordinate di $\mathbb{P}^3$ sono $x_0 = u_0$, $x_1 = u_1$, $x_2 = v_0$, $x_3 = v_1$. La matrice $A$ abbia righe $(a, b)$ e $(c, d)$. La retta $L_4 : u = Av$ passa per $[a : c : 1 : 0]$ e $[b : d : 0 : 1]$. Le coordinate di Plücker, nell'ordine $p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}$, sono
$$ L_1 : (0, 0, 0, 0, 0, 1) , \quad L_2 : (1, 0, 0, 0, 0, 0) , \quad L_3 : (1, 0, 1, -1, 0, 1) , \quad L_4 : (ad - bc, -b, a, -d, c, 1) . $$
Per la @prop:grsm-klein una retta $p$ incontra $L_1$ se e solo se $p_{01} = 0$, incontra $L_2$ se e solo se $p_{23} = 0$, e allora incontra $L_3$ se e solo se $p_{03} = p_{12}$. Quindi le trasversali delle prime tre rette sono i punti della conica
$$ p_{01} = p_{23} = 0 , \qquad p_{03} = p_{12} , \qquad p_{02}p_{13} = p_{03}^2 . $$
La retta $T_{(s, t)}$ dell'@eq:grsm-transversal è il punto $p_{02} = s^2$, $p_{03} = p_{12} = st$, $p_{13} = t^2$ di questa conica. La condizione per $L_4$ diventa
$$ -c\,s^2 + (a - d)\,st + b\,t^2 = 0 . $$
Questa è una forma di grado $2$ in $s$ e $t$. Per la matrice del rapporto aureo vale $-s^2 + st + t^2$, di nuovo con gli zeri $s/t = \varphi$ e $s/t = 1 - \varphi$.
:::

Per una retta fissata $L$ con coordinate $p$, la condizione $B(p, x) = 0$ è un'equazione lineare in $x$, e non è identicamente nulla. Quindi le rette che incontrano $L$ formano l'intersezione della quadrica di Klein con un iperpiano di $\mathbb{P}^5$. Questo iperpiano contiene il punto $p$ stesso. Le derivate di $Q$ in $p$ sono i coefficienti della forma lineare $B(p, x)$. Quindi l'iperpiano è lo spazio tangente proiettivo della quadrica in $p$ (@def:tspc-projective). L'@exr:grsm-cone mostra che l'intersezione ha un solo punto singolare, $p$.

::: check chk:grsm-klein
1. Esistono le rette con coordinate $(1, 0, 0, 0, 1, 0)$ e $(0, 0, 1, 0, 1, 0)$, nell'ordine dell'@ex:grsm-four-equations? Si incontrano?
2. Tre rette di $\mathbb{P}^3$ si incontrano a due a due. Dimostra che passano per un punto oppure stanno in un piano.
3. Quanti piani della quadrica di Klein contengono un suo punto dato, e che cosa significano per la retta nello spazio?
:::
