---
title: Non A e le somme di due dadi
source: content/S13-data-and-chance/07-how-likely/04-prb-not.md
source_hash: "fbb6375c"
translator: agent
reviewed_by: ""
---

Leo ha bisogno di un 5 o di un 6 per vincere una partita. La probabilità che vinca è $\tfrac{2}{6} = \tfrac{1}{3}$. Qual è la probabilità che non vinca? Non vince con 1, 2, 3 o 4, quindi è $\tfrac{4}{6} = \tfrac{2}{3}$. Le due probabilità sommate danno 1. In questa sezione dimostriamo che questo succede sempre.

## L'evento «non A»

::: definition def:prb-complement (Evento contrario) {lean="none: the school name for the complement of an event in the finite set of outcomes"}
Prendi un evento A di un esperimento. L'evento «non A» contiene gli esiti che non sono in A. È l'**evento contrario** di A.
:::

Ogni esito è in A oppure in «non A», e mai in entrambi. La @fig:prb-not lo mostra per la partita di Leo.

::: figure fig:prb-not {fig=s13-prb-not width=0.9}
Le sei facce di un dado. L'evento A, un 5 o un 6, contiene le due facce colorate. L'evento contrario, non A, contiene le altre quattro facce. Insieme contengono tutte e sei le facce, e non hanno nessuna faccia in comune.
:::

::: theorem thm:prb-not (La probabilità di non A)
Per ogni evento A di un esperimento con esiti equiprobabili,
$$P(\text{non } A) = 1 - P(A).$$
:::

::: proof
Sia $n$ il numero di tutti gli esiti, e sia $a$ il numero degli esiti in A. Gli altri $n - a$ esiti sono in «non A». Quindi
$$P(\text{non } A) = \frac{n - a}{n} = \frac{n}{n} - \frac{a}{n} = 1 - P(A).$$
:::

Il teorema è utile quando «non A» è più facile da contare di A. Dà anche una verifica: $P(A) + P(\text{non } A)$ deve essere 1.

::: example ex:prb-not-six (Non un 6)
Per un lancio di un dado, $P(\text{6}) = \tfrac{1}{6}$. Quindi $P(\text{non 6}) = 1 - \tfrac{1}{6} = \tfrac{5}{6}$. Possiamo verificare contando: gli esiti 1, 2, 3, 4 e 5 non sono un 6, e ce ne sono 5.
:::

## Eventi senza esiti in comune

Contando allo stesso modo possiamo sommare due probabilità. Prendi un dado, l'evento «un 1» e l'evento «un 5 o un 6». Non hanno nessun esito in comune. L'evento «un 1, un 5 o un 6» contiene $1 + 2 = 3$ esiti, quindi la sua probabilità è $\tfrac{1}{6} + \tfrac{2}{6} = \tfrac{3}{6}$.

::: proposition prop:prb-or (Somma delle probabilità)
Siano A e B eventi di un esperimento con esiti equiprobabili, e supponi che nessun esito sia sia in A sia in B. Allora
$$P(A \text{ oppure } B) = P(A) + P(B).$$
:::

::: proof
Sia $n$ il numero di tutti gli esiti, e siano $a$ e $b$ i numeri degli esiti in A e in B. L'evento «A o B» contiene gli esiti di A e gli esiti di B. Nessun esito è contato due volte, perché nessun esito è in entrambi. Quindi «A o B» contiene $a + b$ esiti, e $P(A \text{ oppure } B) = \dfrac{a + b}{n} = \dfrac{a}{n} + \dfrac{b}{n} = P(A) + P(B)$.
:::

::: example ex:prb-overlap (Un controesempio: pari, o maggiore di 3)
Per un dado, $P(\text{pari}) = \tfrac{3}{6}$ e $P(\text{maggiore di 3}) = \tfrac{3}{6}$. Mai le somma e ottiene $P(\text{pari o maggiore di 3}) = 1$. Ma un 1 non è né pari né maggiore di 3, quindi l'evento non è certo. I due eventi condividono gli esiti 4 e 6, e Mai li conta due volte. L'evento contiene 2, 4, 5 e 6, quindi la sua probabilità è $\tfrac{4}{6} = \tfrac{2}{3}$. La @prop:prb-or richiede eventi senza esiti in comune.
:::

## Le somme di due dadi

Quando lanci due dadi, la somma può essere qualsiasi numero intero da 2 a 12. Queste undici somme non sono equiprobabili. Per trovare le loro probabilità, usiamo gli esiti equiprobabili: le 36 coppie di S8. Pensa a un dado rosso e un dado blu. La coppia (2, 5) significa un 2 sul dado rosso e un 5 sul dado blu, ed è un esito diverso da (5, 2). La @fig:prb-two-dice mostra le 36 coppie con le loro somme.

::: figure fig:prb-two-dice {fig=s13-prb-two-dice width=1}
(a) Le 36 coppie equiprobabili di due dadi, con il primo dado in verticale a sinistra e il secondo in orizzontale in alto. Ogni cella contiene la somma. Le sei celle con la somma 7 sono colorate. (b) Il numero di coppie per ogni somma, da 1 coppia per la somma 2 fino a 6 coppie per la somma 7, e di nuovo giù a 1 coppia per la somma 12.
:::

La somma 7 si ottiene in 6 coppie, quindi $P(\text{somma } 7) = \tfrac{6}{36} = \tfrac{1}{6}$. La somma 2 si ottiene solo con (1, 1), quindi $P(\text{somma } 2) = \tfrac{1}{36}$. La somma 7 è sei volte più probabile della somma 2.

::: example ex:prb-at-least-4 (Una somma di almeno 4)
Si lanciano due dadi. Trova $P(\text{la somma è almeno } 4)$.

Passo 1. L'evento contiene le somme 4, 5, ..., 12. Sono molte celle da contare. L'evento contrario, una somma di 2 o 3, è più piccolo.

Passo 2. Conta l'evento contrario: la somma 2 ha 1 coppia, (1, 1), e la somma 3 ha 2 coppie, (1, 2) e (2, 1). Per la @prop:prb-or, $P(\text{somma 2 o 3}) = \tfrac{1}{36} + \tfrac{2}{36} = \tfrac{3}{36}$.

Passo 3. Usa il @thm:prb-not: $P(\text{somma almeno } 4) = 1 - \tfrac{3}{36} = \tfrac{33}{36} = \tfrac{11}{12}$.
:::

::: pitfall pit:prb-eleven-sums (Undici somme, quindi ciascuna ha probabilità 1 su 11)
Leo dice: «Due dadi danno undici somme, da 2 a 12. Quindi $P(\text{somma } 7) = \tfrac{1}{11}$.» Ma le undici somme non sono equiprobabili: la somma 7 viene da 6 coppie, e la somma 12 da una sola. La regola di Leo darebbe anche $P(\text{somma } 2) = \tfrac{1}{11}$, che è troppo grande. Usa le 36 coppie, che sono equiprobabili.
:::

::: check chk:prb-not
1. Un sacchetto ha 7 gettoni, e 2 sono neri. Trova $P(\text{non nero})$.
2. Si lanciano due dadi. Trova $P(\text{somma } 8)$ e $P(\text{non somma } 8)$.
3. Per un dado, è vero che $P(\text{1 o 2}) = P(\text{1}) + P(\text{2})$? È vero che $P(\text{dispari o minore di 3}) = P(\text{dispari}) + P(\text{minore di 3})$?
4. Si lanciano due dadi. Trova la probabilità che i due dadi mostrino lo stesso numero.
:::
