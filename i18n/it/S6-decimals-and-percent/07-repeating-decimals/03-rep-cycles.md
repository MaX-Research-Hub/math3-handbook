---
title: Perché le cifre si ripetono
source: content/S6-decimals-and-percent/07-repeating-decimals/03-rep-cycles.md
source_hash: "3c554697"
translator: agent
reviewed_by: ""
---

Per $\frac{1}{3}$, la stessa cifra torna sempre. Altre frazioni ripetono un blocco più lungo. Kim divide 1 per 7 e scrive i resti con un colore diverso. Guarda la @fig:rep-long-seven.

::: figure fig:rep-long-seven {fig=s6-rep-long-seven width=0.42}
La divisione in colonna $1 \div 7$. I resti sono 3, 2, 6, 4, 5 e poi 1. Il resto 1 è il numero con cui Kim ha cominciato.
:::

## Segui i resti

Dopo sei passi, il resto è di nuovo 1. All'inizio Kim aveva 1 unità, cioè 10 decimi. Ora ha 1 milionesimo, cioè 10 parti dieci volte più piccole. Divide di nuovo 10 per 7: il passo è lo stesso, quindi la prossima cifra è di nuovo 1, poi 4, 2, 8, 5 e 7. Così
$$\frac{1}{7} = 0.142857142857\ldots = 0.\overline{142857}.$$

Possiamo disegnare i resti su un cerchio. Guarda la @fig:rep-cycle.

::: figure fig:rep-cycle {fig=s6-rep-cycle width=0.42}
I resti di $1 \div 7$ su un cerchio. Ogni freccia è un passo della divisione in colonna. Il numero sulla freccia è la cifra che quel passo scrive nel quoziente.
:::

Ogni passo va da un resto al successivo. Parti da 1 e gira: le frecce danno le cifre 1, 4, 2, 8, 5, 7, e poi sei di nuovo a 1.

::: proposition prop:rep-repeat (Una divisione in colonna finisce o si ripete)
Dividi un numero naturale per un numero naturale $n$ con la divisione in colonna, e continua oltre la virgola. Allora le cifre del quoziente finiscono oppure si ripetono. Il blocco che si ripete ha al massimo $n - 1$ cifre.
:::

::: proof (Perché funziona)
Dopo aver usato tutte le cifre del numero, ogni passo scrive uno 0 accanto al resto e divide per $n$. Quindi ogni passo dipende solo dal resto che lo precede. Un resto è sempre più piccolo di $n$: è uno tra $0, 1, 2, \ldots, n - 1$. Se un resto è 0, la divisione finisce. Altrimenti ci sono solo $n - 1$ resti che possono comparire. Quindi dopo al massimo $n - 1$ passi, un resto compare per la seconda volta. Da lì in poi, i passi sono gli stessi di prima, quindi le cifre si ripetono. In mezzo c'erano al massimo $n - 1$ passi, quindi il blocco ha al massimo $n - 1$ cifre.
:::

Per $n = 7$, il blocco ha al massimo 6 cifre, e $\frac{1}{7}$ le usa tutte e 6. Per $n = 3$, il blocco ha al massimo 2 cifre, e $\frac{1}{3}$ ne usa solo 1.

## Altri settimi

Il cerchio dà anche gli altri settimi. Per $\frac{2}{7}$, la divisione in colonna comincia da 2. Parti da 2 sul cerchio e gira.

::: example ex:rep-two-sevenths (Due settimi)
Per $\frac{2}{7}$, parti da 2 nella @fig:rep-cycle. Le frecce danno le cifre 2, 8, 5, 7, 1, 4, e poi sei di nuovo a 2. Quindi $\frac{2}{7} = 0.\overline{285714}$. Ha le stesse sei cifre di $\frac{1}{7}$, nello stesso ordine sul cerchio, ma comincia da un punto diverso.
:::

## Quando il blocco comincia più tardi

Il blocco non sempre comincia subito dopo la virgola.

Guarda la divisione in colonna di 1 per 6 nella @fig:rep-sixth.

::: figure fig:rep-sixth {fig=s6-rep-sixth width=0.42}
La divisione in colonna $1 \div 6$. Il primo resto è 4, e poi il resto è di nuovo 4 a ogni passo.
:::

::: example ex:rep-sixth (Un sesto)
Trova $\frac{1}{6}$. 10 decimi diviso 6 fa 1 decimo, resto 4 decimi. 40 centesimi diviso 6 fa 6 centesimi, resto 4 centesimi. Il resto 4 torna, quindi il 6 si ripete. Quindi $\frac{1}{6} = 0.1666\ldots = 0.1\overline{6}$. La barra sta solo sopra il 6, perché l'1 non si ripete. Attento: $0.\overline{16}$ è un altro numero: $0.161616\ldots$
:::

::: example ex:rep-eleventh (Un undicesimo)
Trova $\frac{1}{11}$. 10 decimi diviso 11 fa 0 decimi, resto 10 decimi. 100 centesimi diviso 11 fa 9 centesimi, resto 1 centesimo. Il resto 1 è di nuovo quello di partenza. Quindi $\frac{1}{11} = 0.090909\ldots = 0.\overline{09}$. Il blocco è 09, con due cifre.
:::

::: pitfall pit:rep-stop-early (Non fermarti troppo presto)
Ben divide 1 per 7 e ottiene 0.142. «Nessuna cifra si ripete», dice, «quindi questo decimale non si ripete.» Ma si è fermato dopo tre passi. Il blocco di $\frac{1}{7}$ ha sei cifre. Per trovare il blocco, non guardare le cifre. Guarda i resti, e continua finché un resto non compare per la seconda volta.
:::

::: check chk:rep-cycles
1. Trova $\frac{1}{12}$ con la divisione in colonna. Quale resto torna? Scrivi il decimale con la barra.
2. Usa la @fig:rep-cycle per scrivere $\frac{5}{7}$ come decimale periodico.
3. Quando dividi per 9, qual è il numero massimo di cifre che il blocco può avere?
:::
