---
title: 'Il teorema di Hahn-Banach'
source: content/N7-functional-analysis/04-hahn-banach/index.md
source_hash: "01f73c9a"
translator: agent
reviewed_by: ""
---

Nel piano, sia $M$ il primo asse e sia $f(t, 0) = t$. Per ciascuna delle norme $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$ si ha $\lVert (t, 0) \rVert = |t|$, quindi $f$ ha norma $1$ su $M$. Quali funzionali $F(x, y) = x + c y$ su tutto il piano estendono $f$ con la stessa norma $1$? La risposta dipende dalla norma. La @fig:hahn-opening lo mostra.

::: figure fig:hahn-opening {fig=n7-hahn-opening width=0.95}
Le palle unitarie di $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$, e le rette $x + c y = 1$ passanti per $(1, 0)$ che lasciano la palla da una sola parte. Per $\lVert \cdot \rVert_1$ ogni $c \in [-1, 1]$ dà una retta di questo tipo. Per le altre due norme va bene solo $c = 0$. Le rette grigie sono $c = \pm\frac12$.
:::

Il funzionale $F$ ha norma $1$ esattamente quando la retta $F = 1$ tocca la palla unitaria in $(1, 0)$ e non la taglia. Se la palla ha uno spigolo in quel punto, i valori di $c$ formano un intero segmento. In ogni caso c'è almeno un'estensione.

In questo capitolo dimostriamo che un'estensione con la stessa norma esiste sempre, su ogni sottospazio di ogni spazio normato. Questo è il teorema di Hahn-Banach. Ha una forma analitica, che estende un funzionale al di sotto di un funzionale sublineare, e una forma geometrica, che separa due insiemi convessi con un iperpiano chiuso. Le due forme danno gran parte della dualità dei capitoli successivi. Mostrano che uno spazio normato ha abbastanza funzionali da separare i suoi punti, che ogni spazio si immerge isometricamente nel suo biduale e che $\ell^\infty$ ha un funzionale che non viene da $\ell^1$.

## Obiettivi

Dopo questo capitolo potrai:

- trovare tutte le estensioni di un funzionale con la stessa norma in uno spazio di dimensione finita, con l'intervallo dell'estensione di un passo;
- dimostrare il teorema di Hahn-Banach con il lemma di Zorn, e senza questo lemma in uno spazio separabile;
- trovare un funzionale normante per un vettore, e calcolare la distanza da un sottospazio chiuso a partire dal suo annullatore;
- immergere isometricamente uno spazio normato nel suo biduale, e ottenere il completamento come chiusura dell'immagine;
- calcolare il funzionale di Minkowski di un insieme convesso, e separare due insiemi convessi con un iperpiano chiuso;
- costruire un limite di Banach, e usarlo per mostrare che il duale di $\ell^\infty$ è più grande di $\ell^1$.

## Prerequisiti

Da A2 ti servono il lemma di Zorn (@thm:fld-zorn), gli spazi duali e l'applicazione di valutazione nel biduale (@def:dual-space, @def:dual-evaluation-map), e gli annullatori (@def:dual-annihilator). Da N3 ti servono gli spazi normati, le applicazioni lineari limitate e la norma operatore (@def:nsp-normed-space, @def:nsp-bounded-operator, @def:nsp-operator-norm). Ti servono anche i fatti sulla dimensione finita del @cor:nsp-finite-dim. Dal Capitolo 1 ti servono gli spazi $\ell^p$, $c$ e $c_0$, il completamento (@thm:bsp-completion) e i sottospazi complementati (@def:bsp-complemented). Dal Capitolo 3 ti servono il duale $X^*$ di uno spazio normato (@def:bop-dual) e i duali di $\ell^1$, $\ell^p$ e $c_0$.

Gli scalari sono reali, come nei capitoli precedenti, tranne nella parte della Sezione 4.2 sugli spazi complessi. Su uno spazio normato, «funzionale» vuol dire funzionale lineare, e quando è limitato lo diciamo.
