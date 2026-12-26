---
title: Anelli di frazioni
source: content/A4-rings/03-domains-fractions/07-idom-localization.md
source_hash: "e3114017"
translator: agent
reviewed_by: ""
---

Il campo $\mathbb{Q}$ rende invertibile ogni intero non nullo. Possiamo anche invertire solo alcuni di essi. Le frazioni $a/2^k$ con $a$ e $k \geq 0$ interi formano un anello: una somma o un prodotto di due frazioni così è ancora una frazione di questo tipo. Le frazioni $a/b$ con $b$ dispari formano anch'esse un anello. Questi anelli si collocano tra $\mathbb{Z}$ e $\mathbb{Q}$. Questa sezione offre una prima occhiata alla costruzione, che A7 sviluppa per tutti gli anelli commutativi.

## Insiemi moltiplicativi

Un insieme di denominatori deve essere chiuso rispetto ai prodotti, poiché $\frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st}$.

::: definition def:idom-multiplicative-set (Insieme moltiplicativo)
Sia $R$ un anello commutativo. Un **insieme moltiplicativo** di $R$ è un sottoinsieme $S$ di $R$ tale che $1 \in S$ e $st \in S$ per ogni $s$ e $t$ in $S$.
:::

::: lean def:idom-multiplicative-set
:::

::: example ex:idom-multiplicative-sets (Insiemi moltiplicativi)
1. Le potenze $1, f, f^2, \dots$ di un elemento $f$. Per $f = 2$ in $\mathbb{Z}$ si ottengono i numeri $2^k$.
2. L'insieme $R \setminus \{0\}$, quando $R$ è un dominio d'integrità. Questa è esattamente la definizione di dominio d'integrità.
3. Il complementare $R \setminus P$ di un ideale primo $P$. Contiene $1$ poiché $P \neq R$. Se $s, t \notin P$, allora $st \notin P$, per la definizione di ideale primo.
4. Per un primo $p$, gli interi che $p$ non divide. Questo è il caso $P = p\mathbb{Z}$ dell'esempio precedente.
5. Il gruppo degli elementi invertibili $R^{\times}$.
:::

## L'anello S⁻¹R

Per il resto della sezione, $R$ è un dominio d'integrità e $S$ è un insieme moltiplicativo con $0 \notin S$. Prendiamo i denominatori in $S$, dentro il campo $\operatorname{Frac} R$.

::: definition def:idom-ring-of-fractions (Anello di frazioni)
Sia $R$ un dominio d'integrità e $S$ un insieme moltiplicativo di $R$ con $0 \notin S$. L'**anello di frazioni** di $R$ con denominatori in $S$ è l'insieme
$$ S^{-1}R = \Big\{ \frac{a}{s} : a \in R, \ s \in S \Big\} \subseteq \operatorname{Frac} R . $$
:::

::: lean def:idom-ring-of-fractions
:::

::: proposition prop:idom-ring-of-fractions (Gli anelli di frazioni sono anelli)
L'insieme $S^{-1}R$ è un sottoanello di $\operatorname{Frac} R$ che contiene $R$, e ogni elemento di $S$ è un elemento invertibile di $S^{-1}R$.
:::

::: proof
Contiene $1 = 1/1$, e $a = a/1$ per ogni $a$ in $R$. Per $a/s$ e $b/t$ in $S^{-1}R$,
$$ \frac{a}{s} - \frac{b}{t} = \frac{at - bs}{st}, \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} , $$
e $st \in S$. Quindi $S^{-1}R$ è un sottoanello per la @prop:rng-subring-test. Per $s$ in $S$, $1/s$ appartiene a $S^{-1}R$, e $s \cdot (1/s) = 1$.
:::

::: lean prop:idom-ring-of-fractions
:::

Un anello di frazioni è un dominio d'integrità, come sottoanello di un campo. Il suo campo delle frazioni è di nuovo $\operatorname{Frac} R$, poiché ogni $a/b$ con $b \neq 0$ è un quoziente di $a$ e $b$ in $S^{-1}R$.

::: example ex:idom-rings-of-fractions (Anelli di frazioni)
1. $S = \{1, 2, 4, \dots\}$ in $\mathbb{Z}$ dà l'anello $\mathbb{Z}[\tfrac12]$ delle frazioni $a/2^k$. I suoi elementi invertibili sono i numeri $\pm 2^k$ con $k \in \mathbb{Z}$.
2. $S = \mathbb{Z} \setminus p\mathbb{Z}$ dà l'anello $\mathbb{Z}_{(p)}$ delle frazioni $a/b$ con $p \nmid b$. Per $p = 3$ esso contiene $\tfrac12$ e $\tfrac57$, ma non $\tfrac13$.
3. $S = R \setminus \{0\}$ dà $S^{-1}R = \operatorname{Frac} R$.
4. $S = R^{\times}$ dà $S^{-1}R = R$, poiché $a/u = au^{-1}$ appartiene già a $R$.
5. Per un ideale primo $P$ di $R$, $S = R \setminus P$ dà un anello $R_P$, la localizzazione di $R$ in $P$. Quindi $\mathbb{Z}_{(p)}$ è la localizzazione di $\mathbb{Z}$ in $p\mathbb{Z}$.
:::

La @fig:idom-tower mostra $\mathbb{Z}_{(3)}$ tra $\mathbb{Z}$ e $\mathbb{Q}$, accanto a due domini d'integrità e ai loro campi delle frazioni. La @fig:idom-localization mostra le frazioni di $\mathbb{Z}_{(3)}$ con denominatori piccoli.

::: figure fig:idom-tower {fig=a4-idom-tower width=0.9}
A sinistra: $\mathbb{Z} \subset \mathbb{Z}_{(3)} \subset \mathbb{Q}$. Al centro: $\mathbb{Z}[i] \subset \mathbb{Q}(i)$. A destra: $F[x] \subset F(x)$. Ogni casella contiene un elemento che l'anello sottostante non contiene. Le caselle ombreggiate sono campi.
:::

::: figure fig:idom-localization {fig=a4-idom-localization width=0.9}
Le frazioni $a/b$ in $[0, 2]$ ridotte ai minimi termini, con denominatore $b = 1, \dots, 9$ nella riga $b$. I punti pieni appartengono a $\mathbb{Z}_{(3)}$. I punti vuoti, nelle righe $b = 3, 6, 9$, non vi appartengono.
:::

## L'anello Z_(p)

L'anello $\mathbb{Z}_{(p)}$ è l'anello di frazioni più semplice dopo $\mathbb{Q}$. I suoi ideali sono facili da elencare. Ogni elemento non nullo di $\mathbb{Z}_{(p)}$ ha la forma $a/b$ ridotta ai minimi termini, con $p \nmid b$. Possiamo scrivere $a = p^k a'$ con $k \geq 0$ e $p \nmid a'$, e allora
$$ \frac{a}{b} = p^k \cdot \frac{a'}{b} . $$ {#eq:idom-zp-form}
Il secondo fattore è un elemento invertibile di $\mathbb{Z}_{(p)}$, con inverso $b/a'$.

::: proposition prop:idom-local (L'anello Z_(p) ha un unico ideale massimale)
Sia $p$ un numero primo. Gli elementi invertibili di $\mathbb{Z}_{(p)}$ sono le frazioni $a/b$ ridotte ai minimi termini con $p \nmid a$. L'insieme $M = p\mathbb{Z}_{(p)}$ degli elementi non invertibili è un ideale, ed è l'unico ideale massimale di $\mathbb{Z}_{(p)}$.
:::

::: proof
Se $p \nmid a$, allora $b/a$ appartiene a $\mathbb{Z}_{(p)}$, ed è l'inverso di $a/b$. Se $p \mid a$ e $(a/b)(c/e) = 1$ con $p \nmid e$, allora $ac = be$, quindi $p$ divide $be$, e per il lemma di Euclide $p \mid b$ oppure $p \mid e$. Questo è falso. Quindi gli elementi non invertibili sono $0$ e gli elementi con $k \geq 1$ nell'@eq:idom-zp-form, che formano l'insieme $M = p\mathbb{Z}_{(p)}$. Questo insieme è un ideale principale. Un ideale $I \neq \mathbb{Z}_{(p)}$ non contiene alcun elemento invertibile, quindi $I \subseteq M$. Quindi $M$ è massimale, e ogni ideale diverso dall'anello intero è contenuto in $M$. Quindi $M$ è l'unico ideale massimale.
:::

::: lean prop:idom-local
:::

Un anello commutativo con un unico ideale massimale si dice locale. La localizzazione $R_P$ è sempre locale, con ideale massimale $P R_P$, come mostra A7. L'@exr:idom-zp-ideals mostra che gli ideali di $\mathbb{Z}_{(p)}$ formano la catena
$$ \mathbb{Z}_{(p)} \supset p\mathbb{Z}_{(p)} \supset p^2\mathbb{Z}_{(p)} \supset \dots \supset (0) . $$
In $\mathbb{Z}$ ogni primo dà un ideale massimale. In $\mathbb{Z}_{(p)}$ gli altri primi sono diventati elementi invertibili, e solo $p$ resta. La localizzazione tiene un primo e dimentica gli altri. Ecco perché A7 la usa per studiare un anello un primo alla volta.

::: check chk:idom-localization
1. Quali tra gli insiemi $\{1, 3, 9, 27, \dots\}$, $\{1\} \cup 2\mathbb{Z}$, gli interi dispari e $\{1, 2, 3\}$ sono insiemi moltiplicativi di $\mathbb{Z}$?
2. $\tfrac{10}{21}$ appartiene a $\mathbb{Z}_{(3)}$? A $\mathbb{Z}_{(5)}$? È un elemento invertibile di uno di questi anelli?
3. Scrivi $\tfrac{18}{5}$ nella forma $p^k u$ dell'@eq:idom-zp-form in $\mathbb{Z}_{(3)}$.
:::
