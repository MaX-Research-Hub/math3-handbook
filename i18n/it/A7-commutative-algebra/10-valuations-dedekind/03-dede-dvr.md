---
title: Anelli di valutazione discreta
source: content/A7-commutative-algebra/10-valuations-dedekind/03-dede-dvr.md
source_hash: "e355e831"
translator: agent
reviewed_by: ""
---

Quando il gruppo dei valori è $\mathbb{Z}$, un elemento dell'anello di valutazione è il prodotto di un elemento invertibile per una potenza di un elemento fissato. Questa sezione mostra che tali anelli compaiono ogni volta che un dominio locale noetheriano di dimensione $1$ è integralmente chiuso.

::: definition def:dede-dvr (Anello di valutazione discreta)
Un **anello di valutazione discreta**, o **DVR**, è l'anello di valutazione $V = \{\alpha \in K : v(\alpha) \ge 0\}$ di una valutazione discreta $v$ su un campo $K$.
:::

::: lean def:dede-dvr
:::

::: definition def:dede-uniformizer (Uniformizzante)
Sia $V$ un DVR con valutazione discreta $v$. Un **uniformizzante** di $V$, chiamato anche **parametro uniformizzante**, è un elemento $\pi \in V$ con $v(\pi) = 1$.
:::

::: lean def:dede-uniformizer
:::

Per il punto 3 della @prop:dede-value-group, l'anello $V$ determina $v$, poiché l'unico automorfismo del gruppo ordinato $\mathbb{Z}$ è l'identità. Un campo non è un DVR. Il gruppo dei valori è $\mathbb{Z}$ e non $0$, quindi $v$ assume il valore $-1$. Così $V \ne K$, mentre $K$ è il campo delle frazioni di $V$.

Sia $\pi$ un uniformizzante e $\alpha \in K^\times$ con $v(\alpha) = n$. Allora $v(\alpha\pi^{-n}) = 0$, quindi
$$ \alpha = u\pi^n \quad\text{con } u \in V^\times \text{ e } n = v(\alpha) , $$ {#eq:dede-unit-power}
e $\alpha$ determina $n$ e $u$. In particolare $(\pi)$ è l'ideale massimale e gli uniformizzanti sono i generatori dell'ideale massimale.

Sia $I$ un ideale non nullo di $V$ e sia $n$ il valore minimo dei suoi elementi non nulli. Per l'@eq:dede-unit-power $I$ contiene $\pi^n$ e ogni elemento di $I$ è un multiplo di $\pi^n$. Quindi $I = (\pi^n)$. Dunque un DVR è un dominio a ideali principali. È noetheriano, i suoi ideali primi sono $0$ e $(\pi)$ e la sua dimensione è $1$.

::: example ex:dede-dvrs (Tre anelli di valutazione discreta)
- $\mathbb{Z}_{(p)}$ è il DVR di $v_p$ su $\mathbb{Q}$, con uniformizzante $p$.
- $k[x]_{(x)}$ è il DVR dell'ordine in $0$ su $k(x)$, con uniformizzante $x$. Per $c \in k$ l'anello $k[x]_{(x - c)}$ è il DVR dell'ordine in $c$.
- $k[[x]]$ è un DVR con uniformizzante $x$. Una serie non nulla è $x^nu$ con $u(0) \ne 0$, e $u$ è invertibile (@exr:dede-power-series).
:::

Quindi gli ideali non nulli di un DVR formano un'unica catena, come mostra la @fig:dede-dvr per $k[[x]]$. Nel teorema principale questa proprietà serve per un anello di cui si conosce solo un generatore dell'ideale massimale, senza una valutazione.

::: lemma lem:dede-powers (Anello locale con ideale massimale principale)
Sia $A$ un dominio noetheriano locale il cui ideale massimale è $\mathfrak{m} = (\pi)$ con $\pi \ne 0$. Allora ogni elemento non nullo $a \in A$ è della forma $u\pi^n$ per un elemento invertibile $u$ e un intero $n \ge 0$, entrambi determinati da $a$. Gli ideali non nulli di $A$ sono gli ideali $(\pi^n) = \mathfrak{m}^n$ con $n \ge 0$, e sono tutti distinti tra loro.
:::

::: proof
Mostriamo prima che $a \ne 0$ non può appartenere a tutti gli $\mathfrak{m}^n$. Supponiamo che $a = \pi^nb_n$ con $b_n \in A$ per ogni $n \ge 0$. Allora $\pi^nb_n = \pi^{n+1}b_{n+1}$, quindi $b_n = \pi b_{n+1}$. La catena crescente $(b_0) \subseteq (b_1) \subseteq \cdots$ si arresta, quindi $b_{n+1} = cb_n$ per un certo $n$ e un certo $c \in A$. Dunque $b_{n+1} = c\pi b_{n+1}$. Poiché $b_{n+1} \ne 0$, si ottiene $1 = c\pi$, che è falso.

Ora sia $n$ il più grande intero tale che $a \in \mathfrak{m}^n$, e scriviamo $a = u\pi^n$. Allora $u \notin \mathfrak{m}$, quindi $u$ è invertibile. Se $u\pi^n = w\pi^m$ con $w$ elemento invertibile e $m \ge n$, allora $\pi^{m-n}$ è invertibile, quindi $m = n$ e $w = u$.

Come per un DVR, un ideale non nullo è $(\pi^n)$, dove $n$ è il più piccolo esponente tra i suoi elementi non nulli. Questi ideali sono diversi tra loro, poiché $\pi^n \in (\pi^m)$ solo per $n \ge m$.
:::

::: lean lem:dede-powers
:::

::: figure fig:dede-dvr {fig=a7-dede-dvr width=0.8}
Gli ideali di $k[[x]]$. Formano un'unica catena, $(1) \supset (x) \supset (x^2) \supset (x^3) \supset \cdots \supset 0$, e ogni quoziente tra potenze consecutive ha dimensione $1$ su $k$. L'anello ha due primi, l'ideale massimale $(x)$ e $0$, indicati con un cerchietto intorno al punto.
:::

## Il teorema principale

::: theorem thm:dede-dvr (Caratterizzazioni di un DVR)
Sia $A$ un dominio locale noetheriano di dimensione $1$ con ideale massimale $\mathfrak{m}$. Le seguenti condizioni sono equivalenti.

1. $A$ è un anello di valutazione discreta.
2. $A$ è integralmente chiuso.
3. $\mathfrak{m}$ è un ideale principale.
4. Ogni ideale non nullo di $A$ è una potenza $\mathfrak{m}^n$ con $n \ge 0$.
:::

::: proof
Poiché $\dim A = 1$, $\mathfrak{m} \ne 0$ e gli unici primi sono $0$ e $\mathfrak{m}$. Sia $K$ il campo delle frazioni.

*1 implica 2.* Un anello di valutazione è integralmente chiuso, per la @prop:dede-valuation-local.

*2 implica 3.* L'idea è trovare $\beta \in K$ con $\beta\mathfrak{m} = A$. Prendiamo un $a \in \mathfrak{m}$ non nullo. L'unico primo che contiene $a$ è $\mathfrak{m}$, quindi $\operatorname{rad}((a)) = \mathfrak{m}$, e $\mathfrak{m}^n \subseteq (a)$ per un certo $n \ge 1$ (@prop:nart-radical-power). Prendiamo $n$ il più piccolo possibile. Allora esiste $b \in \mathfrak{m}^{n-1}$ con $b \notin (a)$. Poniamo $\beta = b/a$. Allora $\beta \notin A$, e $\beta\mathfrak{m} \subseteq A$ perché $b\mathfrak{m} \subseteq \mathfrak{m}^n \subseteq (a)$.

Quindi $\beta\mathfrak{m}$ è un ideale di $A$. Supponiamo che $\beta\mathfrak{m} \subseteq \mathfrak{m}$. Allora $\mathfrak{m}$ è un modulo su $A[\beta]$. È finitamente generato su $A$, poiché $A$ è noetheriano. È fedele, essendo un sottoinsieme non nullo del campo $K$. Per il @thm:intx-integral-criteria, $\beta$ è intero su $A$, quindi $\beta \in A$: una contraddizione. Dunque $\beta\mathfrak{m} = A$. Quindi $\beta \neq 0$ e $\mathfrak{m} = \beta^{-1}A$, che è generato da $\beta^{-1} \in \mathfrak{m}$.

*3 implica 4.* È il @lem:dede-powers.

*4 implica 1.* Se $\mathfrak{m} = \mathfrak{m}^2$, allora $\mathfrak{m} = 0$ per il lemma di Nakayama (@thm:jrad-nakayama), il che è falso. Prendiamo $\pi \in \mathfrak{m}$ con $\pi \notin \mathfrak{m}^2$. Per 4, $(\pi) = \mathfrak{m}^n$ per un certo $n$. Poiché $\pi$ non è invertibile, $n \ge 1$, e $n \ge 2$ è escluso dalla scelta di $\pi$. Quindi $\mathfrak{m} = (\pi)$, e il @lem:dede-powers si applica. Per $a = u\pi^n$ non nullo in $A$ poniamo $v(a) = n$. Allora $v(ab) = v(a) + v(b)$, e $a, b \in (\pi^n)$ dà $a + b \in (\pi^n)$. Quindi $v(a/b) = v(a) - v(b)$ è ben definita ed è una valutazione su $K$, con $v(\pi) = 1$. Un elemento $u\pi^n$ di $K$ con $u \in A^\times$ e $n \in \mathbb{Z}$ appartiene ad $A$ esattamente quando $n \ge 0$. Infatti, se $n < 0$ e $u\pi^n \in A$, allora $\pi^{-1} = u^{-1}\pi^{-n-1} \cdot u\pi^n \in A$, il che è falso, poiché $\pi$ non è invertibile. Quindi $A$ è l'anello di $v$.
:::

::: lean thm:dede-dvr
:::

I passaggi da 3 a 1 usano solo che $\mathfrak{m}$ è principale e non nullo. Perciò un anello di valutazione noetheriano $V$ che non è un campo è un DVR: il suo ideale massimale è finitamente generato, quindi è principale per la @prop:dede-valuation-local.

::: example ex:dede-cusp (Le ipotesi sono necessarie)
- *La cuspide.* Sia $R = k[x^2, x^3]$, $\mathfrak{n} = (x^2, x^3)$ e $A = R_{\mathfrak{n}}$. Questo è un dominio locale noetheriano di dimensione $1$, poiché $R \subset k[x]$ è intero. Non è un DVR: $x = x^3/x^2$ è intero su $A$ ma non appartiene ad $A$. Se $x = f/s$ con $f, s \in R$ e $s(0) \ne 0$, allora $f = sx$ ha il termine in $x$ non nullo, e nessun elemento di $R$ lo ha. Per l'ideale massimale servono due generatori, perché $\mathfrak{n}/\mathfrak{n}^2$ ha per base $x^2, x^3$ su $k$.
- *Dimensione $2$.* L'anello $k[x, y]_{(x, y)}$ è noetheriano, locale e integralmente chiuso, e non è un DVR.
- *Non noetheriano.* L'anello di valutazione dell'@ex:dede-lex ha l'ideale massimale principale $(y)$, e non è un DVR.
:::

::: check chk:dede-dvr
1. Quali elementi di $\mathbb{Z}_{(3)}$ sono uniformizzanti: $3$, $6$, $18$, $3/2$, $12/5$?
2. In $k[[x]]$, trova $n$ tale che $(x^2 + x^5, x^3) = (x^n)$.
3. Perché $0$ non è una potenza dell'ideale massimale in un DVR?
:::
