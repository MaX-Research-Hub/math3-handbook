---
title: Storie con la parte e l'intero
source: content/S5-fractions/11-fraction-stories/02-part-whole-stories.md
source_hash: "099e3db2"
translator: agent
reviewed_by: ""
---

In molte storie c'è un intero e una sua parte. La storia ci dice due di queste tre cose: l'intero, la frazione e la parte. Noi troviamo la terza. Nella @sec:read-draw-work-check conoscevamo l'intero e trovavamo la parte. Ora troviamo l'intero.

## Trova l'intero

In una classe, $\frac{2}{3}$ degli alunni sono bambine. Ci sono 18 bambine. Quanti alunni ci sono nella classe?

Il denominatore è 3, quindi la barra della classe ha 3 unità. Le bambine sono 2 unità. Scriviamo 18 sotto le 2 unità colorate e «?» sopra la barra intera. Guarda la @fig:fst-find-whole.

::: figure fig:fst-find-whole {fig=s5-story-find-whole width=0.7}
La classe come 3 unità uguali. Le 2 unità colorate sono le 18 bambine, quindi ogni unità vale 9.
:::

Due unità sono 18 alunni, quindi 1 unità è $18 \div 2 = 9$ alunni. La classe è 3 unità, quindi ha $3 \times 9 = 27$ alunni. Verifica: $\frac{2}{3}$ di 27 è $2 \times 9 = 18$. Nella classe ci sono 27 alunni.

Possiamo dire tutto in una riga: dividi la parte per il numeratore e moltiplica per il denominatore.

::: proposition prop:fst-whole-from-part (Trova l'intero da una parte)
Se $\frac{a}{b}$ di un numero è $p$, allora il numero è $p \div a \times b$.
:::

::: proof (Perché funziona)
Disegna il numero come una barra di $b$ unità uguali. La frazione $\frac{a}{b}$ del numero è $a$ di queste unità, e la storia dice che è $p$. Quindi un'unità è $p \div a$. La barra intera è $b$ unità, quindi il numero è $(p \div a) \times b$. Nella @fig:fst-find-whole, $a = 2$, $b = 3$ e $p = 18$, quindi il numero è $18 \div 2 \times 3 = 27$.
:::

La regola è la divisione del Capitolo 10: il numero è $p \div \frac{a}{b} = p \times \frac{b}{a}$. La barra mostra perché funziona. Ma in una storia, disegna prima la barra. Ti mostra quale numero è $p$.

## Trova l'intero dal resto

A volte la storia dà la parte che resta. Lan ha delle perline. I $\frac{3}{7}$ delle perline sono rossi, e le altre 28 perline sono blu. Quante perline ha?

Disegna una barra di 7 unità e colora 3 unità per le perline rosse. Le perline blu sono le altre 4 unità. Scrivi 28 sotto queste unità. Guarda la @fig:fst-rest.

::: figure fig:fst-rest {fig=s5-story-rest width=0.9}
Le perline di Lan come 7 unità uguali. Le 3 unità colorate sono rosse. Le altre 4 unità sono le 28 perline blu.
:::

Quattro unità sono 28 perline, quindi 1 unità è $28 \div 4 = 7$ perline. La barra è 7 unità, quindi Lan ha $7 \times 7 = 49$ perline. Verifica: $\frac{3}{7}$ di 49 è 21 perline rosse, e $49 - 21 = 28$ perline blu. Lan ha 49 perline.

::: pitfall pit:fst-wrong-part (Quale parte è il numero?)
Nella storia delle perline di Lan, 28 è la parte blu, non quella rossa. La parte blu è $\frac{4}{7}$ delle perline. Se scrivi 28 sotto le 3 unità rosse, la risposta è sbagliata. Prima di scrivere un numero su una barra, chiediti: a quali unità si riferisce questo numero?
:::

::: example ex:fst-time (Una parte di un'ora)
Ben ha fatto i compiti per 45 minuti. Sono $\frac{3}{4}$ di un'ora. Verifica con una barra. Un'ora è 60 minuti. Una barra di 4 unità per 60 minuti ha 15 minuti in ogni unità. Tre unità sono 45 minuti. Quindi 45 minuti sono $\frac{3}{4}$ di un'ora.
:::

::: check chk:fst-part-whole
1. Ben ha letto $\frac{3}{5}$ del suo libro. Ha letto 60 pagine. Quante pagine ci sono nel libro?
2. $\frac{1}{4}$ degli alberi in un parco sono vecchi. Gli altri 36 alberi sono giovani. Quanti alberi ci sono nel parco?
3. Usa la @prop:fst-whole-from-part: $\frac{5}{6}$ di un numero è 40. Qual è il numero?
:::
