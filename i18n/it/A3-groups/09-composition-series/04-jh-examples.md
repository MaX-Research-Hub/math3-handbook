---
title: Fattori di composizione di gruppi noti
source: content/A3-groups/09-composition-series/04-jh-examples.md
source_hash: "a260035c"
translator: agent
reviewed_by: ""
---

Per trovare i fattori di composizione di un gruppo, è utile tagliarlo prima lungo un sottogruppo normale.

::: proposition prop:jh-normal-factors (Fattori di un sottogruppo normale e del suo quoziente)
Sia $N$ un sottogruppo normale di un gruppo finito $G$. I fattori di composizione di $G$ sono i fattori di composizione di $N$ insieme a quelli di $G/N$, contati con la loro molteplicità.
:::

::: proof
Prendiamo una serie di composizione $G/N = Q_0 \supseteq Q_1 \supseteq \dots \supseteq Q_k = \{N\}$ di $G/N$ (@prop:jh-existence). Per il teorema di corrispondenza (@thm:hom-correspondence), $Q_i = G_i/N$ per un sottogruppo $G_i$ di $G$ che contiene $N$, con $G_0 = G$ e $G_k = N$. Il teorema di corrispondenza per il gruppo $G_i$ e il suo sottogruppo normale $N$ mostra che $G_{i+1}$ è normale in $G_i$, poiché $G_{i+1}/N$ è normale in $G_i/N$. Il terzo teorema di isomorfismo (@thm:hom-third-isomorphism) dà
$$ G_i / G_{i+1} \cong (G_i/N) / (G_{i+1}/N) = Q_i / Q_{i+1} , $$
che è semplice. Facciamo seguire a $G_0 \supseteq \dots \supseteq G_k = N$ una serie di composizione di $N$. Il risultato è una serie di composizione di $G$ i cui fattori sono quelli di $G/N$ e poi quelli di $N$. Per il @thm:jh-jordan-holder ogni serie di composizione di $G$ ha questi fattori.
:::

::: corollary cor:jh-product-factors (Prodotti)
I fattori di composizione di $G \times H$, per gruppi finiti $G$ e $H$, sono quelli di $G$ insieme a quelli di $H$.
:::

::: proof
La proiezione $(g, h) \mapsto h$ è un omomorfismo di $G \times H$ su $H$ con nucleo $G \times \{e\}$ (@sec:sdp-external). Quindi $G \times \{e\}$ è normale, è isomorfo a $G$, e il quoziente è isomorfo a $H$ per il primo teorema di isomorfismo (@thm:hom-first-isomorphism). Applichiamo la @prop:jh-normal-factors.
:::

## Gruppi ciclici

Sia $n = p_1^{a_1} \cdots p_r^{a_r}$ con primi distinti $p_i$, e poniamo $k = a_1 + \dots + a_r$. Come per $\mathbb{Z}/60$ nell'@ex:jh-z60, una serie di composizione di $\mathbb{Z}/n$ divide l'ordine per un primo a ogni passo. Quindi i fattori di composizione sono i gruppi $\mathbb{Z}/p_i$, ciascuno $a_i$ volte, e la lunghezza di composizione è $k$. Esiste una serie di composizione per ogni ordine dell'elenco dei primi, e quindi ci sono
$$ \frac{k!}{a_1! \, a_2! \cdots a_r!} $$
serie di composizione. Per $n = 60 = 2^2 \cdot 3 \cdot 5$ questo dà $4!/(2! \, 1! \, 1!) = 12$. La @fig:jh-opening ne mostra due.

## Gruppi simmetrici e gruppi alternati

::: example ex:jh-s4 (La serie di composizione di $S_4$)
La @fig:jh-s4-series mostra la serie di composizione
$$ S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\} , $$
con $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$. Qui $A_4$ ha indice 2 in $S_4$, il gruppo $V$ è normale in $A_4$ (@ex:alt-classes-a4) con quoziente di ordine 3, e gli ultimi due passi hanno indice 2. I fattori di composizione di $S_4$ sono $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$. Il programma della @sec:jh-series trova che $A_4$ è l'unico sottogruppo normale massimale di $S_4$, e $V$ l'unico di $A_4$. Quindi $S_4$ ha esattamente tre serie di composizione, una per ogni sottogruppo di ordine 2 di $V$.
:::

::: figure fig:jh-s4-series {fig=a3-jh-s4-series width=0.9}
Una serie di composizione di $S_4$, con i fattori sui passi e gli ordini sotto i sottogruppi. Gli ultimi due passi hanno indice 2 e sono normali nel termine precedente. Il sottogruppo $\langle (1\ 2)(3\ 4) \rangle$ non è normale in $S_4$.
:::

Per $n \geq 5$ gli unici sottogruppi normali di $S_n$ sono $\{e\}$, $A_n$ e $S_n$ (@cor:alt-normal-sn), e $A_n$ è semplice (@thm:alt-an-simple). Quindi $S_n \supseteq A_n \supseteq \{e\}$ è l'unica serie di composizione di $S_n$, e i suoi fattori sono $\mathbb{Z}/2$ e $A_n$. Un gruppo può essere grande e avere comunque una serie di composizione breve: $S_5$ ha ordine 120 e lunghezza di composizione 2.

## Gruppi diedrali

Le rotazioni $\langle r \rangle$ formano un sottogruppo di indice 2 in $D_n$, quindi sono normali, con $D_n / \langle r \rangle \cong \mathbb{Z}/2$. Per la @prop:jh-normal-factors i fattori di composizione di $D_n$ sono $\mathbb{Z}/2$ e quelli di $\langle r \rangle \cong \mathbb{Z}/n$. Per $D_6$, di ordine 12, sono $\mathbb{Z}/2$, $\mathbb{Z}/2$ e $\mathbb{Z}/3$.

## Gruppi di ordine potenza di un primo

::: proposition prop:jh-p-group-series (Serie di un $p$-gruppo)
Sia $G$ un gruppo di ordine $p^n$ con $p$ primo. Esistono sottogruppi normali
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
di $G$ con $|G_i| = p^{n-i}$. In particolare, ogni fattore di composizione di $G$ è $\mathbb{Z}/p$.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ non c'è nulla da dimostrare. Sia $n \geq 1$. Il centro $Z(G)$ ha più di un elemento (@prop:act-p-group-center), e il suo ordine è una potenza di $p$, quindi per il teorema di Cauchy (@thm:act-cauchy) esso contiene un elemento $z$ di ordine $p$. Il sottogruppo $N = \langle z \rangle$ è normale in $G$, poiché $z$ commuta con ogni elemento. Il quoziente $G/N$ ha ordine $p^{n-1}$. Per l'ipotesi induttiva esso ha sottogruppi normali $G/N = Q_0 \supseteq \dots \supseteq Q_{n-1} = \{N\}$ con $|Q_i| = p^{n-1-i}$. Per il teorema di corrispondenza, $Q_i = G_i/N$ per un sottogruppo normale $G_i$ di $G$ che contiene $N$, e $|G_i| = p \cdot |Q_i| = p^{n-i}$. Poniamo $G_n = \{e\}$. Ogni fattore ha ordine $p$, quindi è $\mathbb{Z}/p$, che è semplice.
:::

Per $D_4$, di ordine 8, la dimostrazione parte dal centro $\langle r^2 \rangle$, e può dare la serie della @fig:jh-p-group-series. Tutti e tre i passi sono normali in $D_4$, non solo nel termine precedente.

::: figure fig:jh-p-group-series {fig=a3-jh-p-group-series width=0.9}
La serie $D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$ di sottogruppi normali di $D_4$, come scatole una dentro l'altra attorno ai suoi otto elementi. Ogni passo ha indice 2. Il sottogruppo $\langle r^2 \rangle$ è il centro di $D_4$.
:::

## I fattori non determinano il gruppo

La @fig:jh-factor-bars mostra che gruppi diversi possono avere gli stessi fattori di composizione. I gruppi $S_4$ e $\mathbb{Z}/24$ hanno entrambi i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$, e ogni gruppo di ordine 8 ha i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$ per la @prop:jh-p-group-series. I fattori di composizione sono i pezzi di un gruppo, e il modo in cui si incastrano è un'informazione in più. Trovare tutti i gruppi con dati fattori è il problema delle estensioni della @sec:sdp-extensions.

::: figure fig:jh-factor-bars {fig=a3-jh-factor-bars width=0.95}
I fattori di composizione di otto gruppi, come barre impilate. L'altezza di un blocco è $\log_2$ dell'ordine del fattore, quindi l'altezza di una barra è $\log_2 |G|$, e l'ordine $|G|$ è indicato in cima. I gruppi $S_4$ e $\mathbb{Z}/24$ hanno gli stessi fattori, e così anche $Q_8$, $D_4$ e $\mathbb{Z}/8$.
:::

::: check chk:jh-examples
1. Trova i fattori di composizione di $D_5$ e di $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$.
2. Quante serie di composizione ha $\mathbb{Z}/72$?
3. Trova i fattori di composizione di $A_4 \times \mathbb{Z}/5$ e di $S_5 \times S_3$.
:::
