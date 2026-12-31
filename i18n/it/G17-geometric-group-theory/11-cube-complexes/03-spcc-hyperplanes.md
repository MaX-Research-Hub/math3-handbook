---
title: Iperpiani
source: content/G17-geometric-group-theory/11-cube-complexes/03-spcc-hyperplanes.md
source_hash: "d601f3e0"
translator: agent
reviewed_by: ""
---

In un cubo ogni lato ha dei lati paralleli. Li seguiamo da un cubo all'altro.

Due lati orientati sono *opposti* in un quadrato se sono lati opposti con la stessa direzione. Due lati orientati $e$ e $e'$ di $X$ sono *paralleli* se esiste una successione $e = e_0, e_1, \dots, e_k = e'$ in cui $e_{i-1}$ e $e_i$ sono opposti in un quadrato di $X$. Un *mezzo cubo* di $[0, 1]^n$ è l'insieme dei punti con $x_i = \frac12$ per un dato $i$. È un cubo di dimensione $n - 1$ e incontra i lati nella direzione $i$ nei loro punti medi.

::: definition def:spcc-hyperplane (Iperpiano)
Sia $e$ un lato di $X$. L'**iperpiano di un complesso cubico** $X$ *duale* a $e$ è l'unione di tutti i mezzi cubi dei cubi di $X$ che incontrano un lato parallelo a $e$ o a $\bar e$. Due iperpiani $H \neq K$ si *incrociano* se qualche quadrato ha un lato duale a $H$ e il lato successivo duale a $K$. Un iperpiano *si auto-incrocia* se qualche quadrato ha due lati consecutivi duali a questo iperpiano. Un iperpiano *è bilatero* se nessun suo lato orientato duale è parallelo al suo inverso.
:::

Due direzioni qualsiasi di un cubo generano un quadrato, quindi i quadrati vedono tutti gli incroci. Anche un iperpiano è formato da cubi incollati. Un cammino di lati *attraversa* $H$ ogni volta che passa per un lato duale a $H$.

::: example ex:spcc-klein (Toro e bottiglia di Klein)
1. Il toro con la parola $a\,b\,a^{-1}b^{-1}$ ha due iperpiani, uno duale ad $a$ e uno duale a $b$. Ognuno è una circonferenza e si incrociano.
2. Nella bottiglia di Klein con la parola $a\,a\,b\,b$ il primo lato è opposto al terzo e le due direzioni lungo il bordo sono contrarie. Quindi $a$ è parallelo a $\bar b$, e il secondo e il quarto lato danno lo stesso risultato. C'è un solo iperpiano. È bilatero, poiché $a$ è parallelo solo a $\bar b$. Si auto-incrocia, poiché i primi due lati del quadrato sono tutti e due duali a questo iperpiano.
:::

In uno spazio semplicemente connesso un iperpiano non può tornare a se stesso.

::: theorem thm:spcc-hyperplanes (Sageev)
Sia $X$ un complesso cubico semplicemente connesso a curvatura non positiva.

1. Nessun iperpiano si auto-incrocia, ogni iperpiano è bilatero e $X \setminus H$ ha esattamente due componenti per ogni iperpiano $H$.
2. Un cammino di lati ha la lunghezza minima tra tutti i cammini di lati con gli stessi estremi esattamente quando attraversa ogni iperpiano al più una volta.
:::

Enunciamo questo teorema senza dimostrazione. È dovuto a Sageev [@sageev1995], e un'altra dimostrazione si trova in [@farley2016, Theorem 1.1 and Proposition 5.5]. Quindi il numero di lati di un cammino minimo da $x$ a $y$ è il numero di iperpiani che separano $x$ da $y$ (@fig:spcc-hyperplanes). Negli alberi e nei prodotti di due alberi esiste una dimostrazione breve.

::: figure fig:spcc-hyperplanes {fig=g17-spcc-hyperplanes width=0.95}
Un complesso cubico semplicemente connesso di dimensione $2$ e i suoi iperpiani (linee colorate). Il cammino spesso lungo i lati da $x$ a $y$ ha $7$ lati e attraversa $7$ iperpiani diversi, quindi è il più breve possibile. Il cammino tratteggiato ha $9$ lati e attraversa un iperpiano due volte.
:::

::: proposition prop:spcc-trees (Alberi e prodotti di due alberi)
Il @thm:spcc-hyperplanes vale se $X$ è un albero e se $X = T_1 \times T_2$ per due alberi.
:::

::: proof
Sia $X$ un albero. Non ci sono quadrati, quindi l'iperpiano duale a un lato $e$ è il suo punto medio. Senza questo punto l'albero si divide in due componenti. Un cammino di lati senza ritorni $e\bar e$ è l'unico con i suoi estremi. Non attraversa nessun lato due volte ed è minimo. Un cammino con un ritorno non è minimo e attraversa due volte il punto medio di $e$.

Sia $X = T_1 \times T_2$. I quadrati sono i prodotti $e \times f$ di un lato $e$ di $T_1$ e un lato $f$ di $T_2$. In un quadrato così $e \times \{y\}$ ed $e \times \{y'\}$ sono opposti per i due estremi $y, y'$ di $f$. Poiché $T_2$ è connesso, i lati paralleli al lato orientato $e \times \{y\}$ sono i lati $e \times \{z\}$ con la stessa direzione, per tutti i vertici $z$ di $T_2$. Sia $m_e$ il punto medio di $e$. Quindi gli iperpiani sono gli insiemi $\{m_e\} \times T_2$ e $T_1 \times \{m_f\}$. Ognuno è bilatero e nessuno si auto-incrocia. Il complementare di $\{m_e\} \times T_2$ è $(T_1 \setminus m_e) \times T_2$ e ha due componenti.

Sia $p$ un cammino di lati da $(x, y)$ a $(x', y')$. I lati di $p$ nella direzione di $T_1$ formano un cammino di lati $p_1$ da $x$ a $x'$ in $T_1$. Gli altri formano un cammino $p_2$ da $y$ a $y'$ in $T_2$. La lunghezza di $p$ è la somma delle lunghezze di $p_1$ e $p_2$, e $p_1$, $p_2$ possono essere due cammini qualsiasi con questi estremi. Quindi $p$ è minimo esattamente quando $p_1$ e $p_2$ sono minimi. Per la prima parte questo vale esattamente quando $p_1$ attraversa ogni lato $e$ al più una volta e $p_2$ attraversa ogni $f$ al più una volta. Ma $p$ attraversa $\{m_e\} \times T_2$ tante volte quante $p_1$ attraversa $e$.
:::

Gli iperpiani portano anche dai gruppi ai complessi cubici. Sia $G$ un gruppo finitamente generato con un sottogruppo $H$ tale che qualche intorno di $H$ taglia il grafo di Cayley di $G$ in due parti grandi. Sageev ha costruito da questi sottogruppi un complesso cubico CAT(0) su cui $G$ agisce, in cui i traslati dei tagli diventano iperpiani [@sageev1995]. La Sezione 11.7 usa un complesso di questo tipo.

::: check chk:spcc-hyperplanes
1. Il piano $\mathbb{R}^2$ con vertici in $\mathbb{Z}^2$ è un prodotto di due alberi. Quali sono i suoi iperpiani e quanti separano $(0, 0)$ da $(3, -2)$?
2. Un nastro di Möbius è un quadrato con la parola $a\,b\,a\,c$. Trova i suoi iperpiani. Quale non è bilatero?
:::
