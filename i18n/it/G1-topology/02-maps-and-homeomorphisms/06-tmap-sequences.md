---
title: Successioni e continuità
source: content/G1-topology/02-maps-and-homeomorphisms/06-tmap-sequences.md
source_hash: "6843fa7a"
translator: agent
reviewed_by: ""
---

In uno spazio metrico un'applicazione è continua esattamente quando conserva i limiti delle successioni (@prop:mcont-sequential). In uno spazio topologico ne resta vera metà.

::: proposition prop:tmap-sequential (Le applicazioni continue conservano i limiti)
Sia $f \colon X \to Y$ continua in $x$, e sia $x_n \to x$ in $X$ (@def:tsp-convergence). Allora $f(x_n) \to f(x)$.
:::

::: proof
Sia $V$ un intorno di $f(x)$. Esiste un intorno $U$ di $x$ tale che $f(U) \subseteq V$. Esiste un $N$ tale che $x_n \in U$ per $n \ge N$, e allora $f(x_n) \in V$ per $n \ge N$.
:::

::: lean prop:tmap-sequential
:::

Il viceversa non vale. La sua dimostrazione in N3 usa le palle di raggio $1/n$ attorno a un punto, una famiglia numerabile di intorni che si restringono al punto. In alcuni spazi una famiglia così non esiste.

::: example ex:tmap-cocountable (Un'applicazione che conserva i limiti e non è continua)
Sia $\mathbb{R}_c$ l'insieme $\mathbb{R}$ con la topologia conumerabile, e sia $\mathbb{R}_d$ l'insieme $\mathbb{R}$ con la topologia discreta. Per la @prop:tsp-cocountable-sequences, una successione converge a $x$ in $\mathbb{R}_c$ esattamente quando $x_n = x$ per ogni $n$ a partire da un certo indice. In $\mathbb{R}_d$ vale lo stesso, poiché $\{ x \}$ è un intorno di $x$. Quindi l'applicazione identità $\mathbb{R}_c \to \mathbb{R}_d$ conserva tutti i limiti. Non è continua: $\{ 0 \}$ è aperto in $\mathbb{R}_d$, ma non è aperto in $\mathbb{R}_c$, poiché il suo complementare non è numerabile.
:::

La @fig:tmap-sequential mostra perché la successione $x_n = 1/n$ non converge a $0$ in $\mathbb{R}_c$: l'insieme di tutti i punti diversi dagli $x_n$ è aperto, contiene $0$ e non contiene nessuno degli $x_n$.

::: figure fig:tmap-sequential {fig=g1-tmap-sequential width=0.95}
In alto: la retta conumerabile. L'insieme spesso $U = \mathbb{R} \setminus \{ x_1, x_2, \dots \}$ è aperto e contiene $0$, quindi $x_n = 1/n$ non converge a $0$. In basso: la retta discreta, dove $\{ 0 \}$ è aperto. L'identità conserva i limiti, e la controimmagine di $\{ 0 \}$ non è aperta.
:::

Da qui si aprono due strade. Il Capitolo 6 mostra che il viceversa vale quando ogni punto ha una famiglia numerabile di intorni che basta a controllare la convergenza, come in uno spazio metrico. Il Capitolo 8 sostituisce le successioni con le reti, che sono indicizzate da un insieme qualsiasi con un ordine diretto, e con le reti il viceversa vale in ogni spazio.

::: check chk:tmap-sequences
1. Dai a $X$ la topologia discreta. Quali successioni di $X$ convergono? Dimostra che ogni applicazione da $X$ a uno spazio qualsiasi conserva i limiti delle successioni.
2. Dimostra che un'applicazione da $\mathbb{R}_c$ a uno spazio qualsiasi conserva i limiti delle successioni.
:::
