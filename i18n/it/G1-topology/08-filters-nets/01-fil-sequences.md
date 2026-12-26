---
title: Dove le successioni non bastano
source: content/G1-topology/08-filters-nets/01-fil-sequences.md
source_hash: "0420d18c"
translator: agent
reviewed_by: ""
---

In uno spazio metrico un punto appartiene alla chiusura di un insieme $A$ esattamente quando una successione di punti di $A$ converge a quel punto. In uno spazio primo numerabile questo resta vero (@thm:sax-sequence-lemma). Due spazi dei capitoli precedenti mostrano che in generale non è così.

Il primo è la retta conumerabile $\mathbb{R}_c$. Per la @prop:tsp-cocountable-sequences una successione converge in $\mathbb{R}_c$ solo quando è costante a partire da un certo indice. Quindi una successione di punti di $[0, 1]$ può convergere solo a un punto di $[0, 1]$. Ma la chiusura di $[0, 1]$ è $\mathbb{R}$, poiché ogni insieme aperto non vuoto ha complementare numerabile e quindi incontra $[0, 1]$. Nell'@ex:tmap-cocountable lo stesso fatto ha dato un'applicazione che conserva i limiti di tutte le successioni ma non è continua.

Il secondo spazio è $[0, \omega_1]$, gli ordinali fino al primo ordinale non numerabile incluso, con la topologia d'ordine (@def:tsp-order-topology). I suoi punti minori di $\omega_1$ formano lo spazio $[0, \omega_1)$ dell'@ex:tsp-omega-one.

::: proposition prop:fil-omega-one (Il punto $\omega_1$)
In $[0, \omega_1]$ il punto $\omega_1$ appartiene alla chiusura di $[0, \omega_1)$, e nessuna successione di punti di $[0, \omega_1)$ converge a $\omega_1$.
:::

::: proof
Un insieme aperto che contiene $\omega_1$ contiene un intervallo $(\alpha, \omega_1]$ con $\alpha < \omega_1$. Questo intervallo contiene l'ordinale numerabile $\alpha + 1$. Quindi ogni intorno aperto di $\omega_1$ incontra $[0, \omega_1)$, e $\omega_1$ appartiene alla chiusura per la @prop:tsp-closure-limit-points.

Sia $(\alpha_n)$ una successione di ordinali numerabili. Il cardinale $\omega_1 = \aleph_0^+$ è regolare per il @thm:cof-successor-regular, e l'insieme $\{ \alpha_n : n \in \mathbb{N} \}$ è numerabile. Quindi il @lem:cof-bounded dà un $\gamma < \omega_1$ con $\alpha_n < \gamma$ per ogni $n$. L'insieme aperto $(\gamma, \omega_1]$ contiene $\omega_1$ e nessun termine della successione. Quindi la successione non converge a $\omega_1$.
:::

La @fig:fil-omega-one illustra la dimostrazione. Una successione di ordinali numerabili resta sotto un maggiorante numerabile, e l'intervallo sopra questo maggiorante è un intorno di $\omega_1$ dove la successione non entra mai. Lo stesso maggiorante mostra che $[0, \omega_1]$ non è primo numerabile in $\omega_1$ (@exr:sax-well-ordered-1c).

::: figure fig:fil-omega-one {fig=g1-fil-omega-one width=0.9}
Gli ordinali fino a $\omega_1$, disegnati su una retta non in scala. Una successione $(\alpha_n)$ di ordinali numerabili ha un maggiorante $\gamma < \omega_1$. L'intorno $(\gamma, \omega_1]$ di $\omega_1$, in colore, non contiene nessun termine della successione, anche se contiene una quantità non numerabile di ordinali numerabili.
:::

Gli spazi in cui le successioni bastano per riconoscere gli insiemi chiusi hanno un nome.

::: definition def:fil-sequential-space (Spazio sequenziale)
Un insieme $A$ di uno spazio $X$ è *sequenzialmente chiuso* quando contiene ogni limite di ogni successione convergente di punti di $A$. Lo spazio $X$ è uno **spazio sequenziale** quando ogni insieme sequenzialmente chiuso di $X$ è chiuso.
:::

::: lean def:fil-sequential-space
:::

Un insieme chiuso $A$ è sequenzialmente chiuso. Se $x_n \to x$ con ogni $x_n \in A$ e $x \notin A$, allora l'insieme aperto $X \setminus A$ è un intorno di $x$, e nessun $x_n$ gli appartiene. Quindi in uno spazio sequenziale gli insiemi chiusi sono esattamente gli insiemi sequenzialmente chiusi.

::: proposition prop:fil-first-countable-sequential (Gli spazi primo numerabili sono sequenziali)
Ogni spazio primo numerabile è uno spazio sequenziale.
:::

::: proof
Sia $A$ un insieme sequenzialmente chiuso e sia $x \in \overline{A}$. Per la parte 1 del @thm:sax-sequence-lemma una successione di punti di $A$ converge a $x$. Quindi $x \in A$ e $A = \overline{A}$ è chiuso.
:::

::: lean prop:fil-first-countable-sequential
:::

Quindi ogni spazio metrico è uno spazio sequenziale, così come la retta di Sorgenfrey. I due spazi qui sopra non sono sequenziali. In $\mathbb{R}_c$ l'insieme $[0, 1]$ è sequenzialmente chiuso ma non chiuso. In $[0, \omega_1]$ l'insieme $[0, \omega_1)$ è sequenzialmente chiuso, poiché per la @prop:fil-omega-one nessuna successione di suoi punti ha limite $\omega_1$, e non è chiuso.

In uno spazio sequenziale le successioni bastano anche per la continuità. Sia $f \colon X \to Y$ un'applicazione tale che da $x_n \to x$ segue $f(x_n) \to f(x)$, e sia $C$ chiuso in $Y$. Se $x_n \to x$ con $f(x_n) \in C$, allora $f(x_n) \to f(x)$, e $f(x) \in C$ poiché $C$ è sequenzialmente chiuso. Quindi $f^{-1}(C)$ è sequenzialmente chiuso, quindi chiuso, e $f$ è continua.

Uno spazio sequenziale può non essere primo numerabile. Lo spazio di Arens dell'@exr:fil-arens è sequenziale, e un suo punto non ha una base di intorni numerabile. Gli spazi sequenziali sono quindi una classe più ampia, ma non comprendono tutti gli spazi. Per raggiungere $\omega_1$ dall'insieme abbiamo bisogno di un insieme di indici lungo quanto $[0, \omega_1)$ e, in generale, grande quanto la famiglia degli intorni di un punto. La prossima sezione tratta questi insiemi di indici.

::: check chk:fil-sequences
1. In $[0, \omega_1]$, la successione $\alpha_n = n$ converge? Se sì, a quale limite?
2. $[0, \omega_1)$ è uno spazio sequenziale?
3. Sia $X$ uno spazio indiscreto con due punti o più. Quali insiemi di $X$ sono sequenzialmente chiusi? $X$ è uno spazio sequenziale?
:::
