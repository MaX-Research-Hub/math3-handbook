---
title: Due condizioni insieme
source: content/S14-linear-functions/06-two-conditions/01-tcs-systems.md
source_hash: "2c71f2af"
translator: agent
reviewed_by: ""
---

Una scuola compra 40 biglietti per uno spettacolo. Un biglietto per uno studente costa 4, un biglietto per un adulto costa 7. La scuola paga in tutto 196. Quanti biglietti di ciascun tipo ha comprato? Ci sono due incognite e due dati. In questa sezione scriviamo i dati come due equazioni e troviamo la coppia di numeri che le soddisfa entrambe.

## Sistemi e loro soluzioni

Un dato su due incognite è un'[[linear-equation-in-two-variables|equazione lineare in due variabili]], e ha molte soluzioni. Per le monete di Mai, il dato «10 monete» è $x + y = 10$. Le coppie $(0, 10)$, $(1, 9)$, $(2, 8)$ e così via sono tutte soluzioni. Un secondo dato ne sceglie una sola tra queste.

::: definition def:tcs-system (Sistema di equazioni) {lean="none: the school name for a finite list of equations in the same unknowns that must hold at the same time, and for a tuple of values that satisfies every equation of the list"}
Un **sistema di equazioni** è un elenco di equazioni nelle stesse incognite, che devono valere tutte contemporaneamente. Una **soluzione di un sistema** è una scelta di valori delle incognite che rende vere tutte le equazioni del sistema.
:::

In questo capitolo un sistema ha due equazioni lineari nelle incognite $x$ e $y$. Una soluzione è quindi una coppia $(x, y)$, che possiamo rappresentare come un punto. Scriviamo le due equazioni una accanto all'altra, come in
$$x + y = 10, \qquad 2x + 5y = 32.$$
Risolvere un sistema significa trovare tutte le sue soluzioni.

::: example ex:tcs-check (Una soluzione)
La coppia $(6, 4)$ è una soluzione del sistema $x + y = 10$, $2x + 5y = 32$. Sostituisci $x = 6$ e $y = 4$ in ciascuna equazione. La prima dà $6 + 4 = 10$, che è vera. La seconda dà $2 \times 6 + 5 \times 4 = 12 + 20 = 32$, anche questa vera.
:::

::: example ex:tcs-not-solution (Due controesempi)
La coppia $(5, 5)$ non è una soluzione dello stesso sistema. Supera la prima verifica, perché $5 + 5 = 10$. Ma $2 \times 5 + 5 \times 5 = 35$, non 32. Anche la coppia $(1, 6)$ non è una soluzione. Supera la seconda verifica, perché $2 + 30 = 32$, ma $1 + 6 = 7$, non 10. Una soluzione deve superare entrambe le verifiche.
:::

## Risolvere con una tabella

Quando un'equazione è $x + y = s$, una tabella permette di trovare la soluzione. Per le monete di Mai, elenca le coppie con $x + y = 10$ e calcola il valore $2x + 5y$ di ciascuna.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $y$ | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| $2x + 5y$ | 50 | 47 | 44 | 41 | 38 | 35 | 32 | 29 | 26 | 23 | 20 |

Il valore 32 compare una sola volta, per $(6, 4)$. L'ultima riga ha una regolarità: a ogni passo verso destra si toglie 3. Un passo trasforma una moneta da 5 in una moneta da 2, quindi il valore diminuisce di $5 - 2 = 3$. La @fig:tcs-steps mostra gli stessi passi sulla retta $x + y = 10$.

::: figure fig:tcs-steps {fig=s14-tcs-steps width=0.6}
Le coppie di numeri naturali con $x + y = 10$, come punti sulla retta. Accanto a ogni punto c'è il suo valore $2x + 5y$. Da un punto al successivo il valore diminuisce di 3, quindi il valore 32 compare in un solo punto, $(6, 4)$.
:::

La regolarità vale per ogni sistema di questo tipo. Questo dà un modo rapido per risolverlo.

::: proposition prop:tcs-steps (Sistemi con x + y = s)
Siano $a$, $b$, $c$ e $s$ numeri con $a \neq b$. Il sistema
$$x + y = s, \qquad ax + by = c$$
ha esattamente una soluzione:
$$x = \frac{c - bs}{a - b}, \qquad y = s - x.$$
:::

::: proof
Una coppia $(x, y)$ è una soluzione della prima equazione esattamente quando $y = s - x$. Per una coppia di questo tipo,
$$ax + by = ax + b(s - x) = (a - b)x + bs.$$
Quindi la coppia è una soluzione del sistema esattamente quando $y = s - x$ e $(a - b)x + bs = c$. La seconda condizione è un'equazione lineare in una sola incognita. Poiché $a - b \neq 0$, ha esattamente una soluzione, $x = \frac{c - bs}{a - b}$, come in S11. Allora $y = s - x$ dà un unico valore di $y$. Quindi il sistema ha esattamente una soluzione.
:::

La dimostrazione spiega anche la tabella. Quando $x$ aumenta di 1, il valore $(a - b)x + bs$ varia di $a - b$, sempre della stessa quantità a ogni passo. Il valore $bs$ è il punto di partenza della tabella, per $x = 0$. Il Capitolo 7 trasforma l'idea di questa dimostrazione in un metodo per ogni sistema.

::: example ex:tcs-tickets (I biglietti per lo spettacolo)
La scuola compra 40 biglietti, a 4 per uno studente e 7 per un adulto, e paga 196. Trova il numero di biglietti di ciascun tipo.

Passo 1. Dai un nome alle incognite. Sia $x$ il numero di biglietti per studenti e $y$ il numero di biglietti per adulti.

Passo 2. Scrivi un'equazione per ogni dato: $x + y = 40$ e $4x + 7y = 196$.

Passo 3. Ragiona con la tabella. Se tutti i 40 biglietti fossero per studenti, costerebbero $4 \times 40 = 160$. Ogni biglietto per un adulto al posto di un biglietto per uno studente aggiunge $7 - 4 = 3$. La scuola ha pagato $196 - 160 = 36$ in più, quindi ci sono $36 \div 3 = 12$ biglietti per adulti.

Passo 4. Usa la @prop:tcs-steps per confermare: $x = \frac{196 - 7 \times 40}{4 - 7} = \frac{-84}{-3} = 28$, e $y = 40 - 28 = 12$.

Passo 5. Verifica in entrambe le equazioni: $28 + 12 = 40$ e $4 \times 28 + 7 \times 12 = 112 + 84 = 196$. La scuola ha comprato 28 biglietti per studenti e 12 biglietti per adulti.
:::

Quando $a = b$, la proposizione non si applica. Allora $ax + by = a(x + y) = as$ per ogni coppia con $x + y = s$. Se $c = as$, ogni coppia della prima retta risolve il sistema. Se $c \neq as$, nessuna coppia lo risolve. La Sezione 3 studia questi due casi.

::: pitfall pit:tcs-one-test (Una sola verifica non basta)
Lan dice che $(1, 6)$ risolve il sistema di Mai, perché $2 \times 1 + 5 \times 6 = 32$. Ha controllato solo la seconda equazione. La prima non funziona: $1 + 6 = 7$, non 10. Sostituisci sempre la coppia in ogni equazione del sistema. Una coppia che supera una sola verifica è una soluzione di quella equazione, non del sistema.
:::

::: check chk:tcs-systems
1. Quale tra le coppie $(3, 4)$, $(4, 3)$, $(5, 2)$ e $(8, -1)$ è una soluzione del sistema $x + y = 7$, $x - y = 1$?
2. Due numeri hanno somma 20 e differenza 6. Scrivi un sistema per loro e trova i numeri.
3. Hoa ha 12 monete da 1 e da 2, per un valore totale di 19. Scrivi un sistema e usa la @prop:tcs-steps per trovare il numero di monete di ciascun tipo.
4. Spiega perché il sistema $x + y = 5$, $3x + 3y = 15$ ha più di una soluzione.
:::
