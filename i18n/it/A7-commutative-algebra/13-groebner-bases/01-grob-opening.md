---
title: Una divisione che dipende dall'ordine
source: content/A7-commutative-algebra/13-groebner-bases/01-grob-opening.md
source_hash: "b6b653a0"
translator: agent
reviewed_by: ""
---

In questo capitolo $k$ è un campo e $P = k[x_1, \dots, x_n]$ con $n \ge 1$. Negli esempi le variabili sono $x, y, z$, ordinate con $x > y > z$. Come in A4, Capitolo 11, un *monomio* è un prodotto $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ con $\alpha \in \mathbb{N}^n$, con coefficiente $1$. Un *termine* è $c x^\alpha$ con $c \in k$ non nullo. Un esempio con coefficienti diversi da $0$ e $\pm 1$ è su $\mathbb{Q}$, se il testo non dice altro.

## Una variabile

In $k[x]$ ogni ideale ha un generatore $g$. Se $g \ne 0$, la divisione dà $f = qg + r$ con $r = 0$ oppure $\deg r < \deg g$. Il resto $r$ è unico, e $f \in (g)$ esattamente quando $r = 0$. Ogni passo della divisione elimina il termine direttore di ciò che resta di $f$.

## Due variabili

Sia $f = x^2y + xy^2 + y^2$, e dividiamolo per $f_1 = xy - 1$ e $f_2 = y^2 - 1$ in $k[x, y]$. Confrontiamo prima i gradi, poi la potenza di $x$. Quindi $xy$ è il termine direttore di $f_1$, e $y^2$ è il termine direttore di $f_2$. Come nella @fig:grob-opening, usiamo $f_1$ ogni volta che il suo termine direttore divide il termine direttore di ciò che resta, e $f_2$ altrimenti. Se nessuno dei due divide, il termine direttore passa al resto. Tre sottrazioni danno
$$ f = (x + y)(xy - 1) + 1 \cdot (y^2 - 1) + (x + y + 1) . $$ {#eq:grob-first}
Con $f_2$ per primo, il termine $xy^2$ va a $f_2$, e il risultato è
$$ f = (x + 1)(y^2 - 1) + x(xy - 1) + (2x + 1) . $$ {#eq:grob-second}
Entrambi i resti non contengono multipli di $xy$ o di $y^2$, quindi nessuna delle due divisioni può continuare.

Che cosa non va? Sottraiamo le due equazioni. La differenza dei resti è $y - x$, e appartiene a $I = (xy - 1, y^2 - 1)$. Infatti
$$ x - y = y(xy - 1) - x(y^2 - 1) . $$ {#eq:grob-hidden}
Il termine direttore $x$ di questo elemento non è divisibile per $xy$ né per $y^2$. Quindi la divisione non si accorge che $x - y$ appartiene a $I$, e lascia come resto proprio $x - y$.

La soluzione è aggiungere $x - y$ all'elenco. Con $x - y$ e $y^2 - 1$ il resto di $f$ è $2y + 1$, in entrambi gli ordini dei due divisori. In questo capitolo vediamo perché, e come trovare gli elementi mancanti per un ideale qualsiasi.

::: check chk:grob-opening
1. Verifica l'@eq:grob-second moltiplicando.
2. Dividi $f = x^2y + xy^2 + y^2$ per $x - y$ e $y^2 - 1$, e trova il resto $2y + 1$.
3. $2x + 1$ appartiene all'ideale $(xy - 1, y^2 - 1)$ di $\mathbb{Q}[x, y]$? Usa i punti dove entrambi i generatori sono $0$.
:::
