---
title: Un prodotto costante
source: content/S9-ratio-and-rate/11-inverse-proportion/02-constant-product.md
source_hash: "6c14f02c"
translator: agent
reviewed_by: ""
---

Un ciclista percorre 120 km da una città all'altra. A 20 km/h il viaggio dura 6 ore. A 40 km/h dura 3 ore. A 60 km/h dura 2 ore. In ogni caso la velocità per il tempo è 120, cioè la distanza. La distanza non cambia se il ciclista va più veloce: si distribuisce su meno ore. La @fig:ivp-trip mostra le velocità e i tempi in una tabella.

::: figure fig:ivp-trip {fig=s9-ivp-trip width=0.9}
Un viaggio di 120 km a quattro velocità. Quando la velocità si moltiplica per un numero (frecce sopra la tabella), il tempo si divide per lo stesso numero (frecce sotto la tabella). La velocità per il tempo è 120 in ogni colonna.
:::

Gli imbianchini, i biscotti e il viaggio seguono lo stesso schema. In ogni storia ci sono due quantità, e il loro prodotto è un totale fisso: 24 ore di lavoro, 12 biscotti, 120 km. Questo schema ha un nome.

## La definizione

::: definition def:ivp-inverse (Proporzionalità inversa) {lean="none: a name for a pattern in a story, which a learner tests on a table of values"}
Due quantità $x$ e $y$, entrambe maggiori di 0, sono **inversamente proporzionali** se il loro prodotto è lo stesso numero $c$ per ogni coppia di valori corrispondenti:
$$x \times y = c.$$
Il numero $c$ è il prodotto costante. Diciamo anche che $x$ e $y$ sono in **proporzionalità inversa**.
:::

Il prodotto costante è il totale della storia. Per gli imbianchini è il lavoro, 24 ore di pittura. Per il viaggio è la distanza, 120 km. Per una scorta di cibo è il cibo, contato in razioni di una persona per un giorno.

Da $x \times y = c$ puoi trovare $y$ per ogni $x$: dividi i due membri per $x$, e ottieni $y = c \div x$. Allo stesso modo, $x = c \div y$. Quindi se conosci il prodotto costante e una delle due quantità, puoi trovare l'altra.

::: example ex:ivp-c-from-pair (Trova il prodotto costante, poi il valore mancante)
Cinque pompe svuotano uno stagno in 12 ore. Tutte le pompe sono uguali. Quanto tempo servono a 6 pompe?

Il prodotto costante è $5 \times 12 = 60$ ore-pompa. È il lavoro che serve per lo stagno. Se lo dividono sei pompe, quindi ognuna lavora $60 \div 6 = 10$ ore. Le 6 pompe svuotano lo stagno in 10 ore.
:::

::: example ex:ivp-not-inverse (Un controesempio: le età di due sorelle)
Ana ha 4 anni e sua sorella ne ha 10. L'anno prossimo avranno 5 e 11 anni, e l'anno dopo 6 e 12. I prodotti sono $4 \times 10 = 40$, $5 \times 11 = 55$ e $6 \times 12 = 72$. Non sono uguali, quindi le età non sono inversamente proporzionali. Qui la differenza resta la stessa: la sorella ha sempre 6 anni in più. Le due età crescono insieme, quindi non è nemmeno una storia in cui una cresce e l'altra diminuisce.
:::

## Raddoppiare e dimezzare

Le frecce della @fig:ivp-trip mostrano una regola. Da 20 km/h a 40 km/h la velocità si moltiplica per 2, e il tempo passa da 6 ore a 3 ore: si divide per 2. Da 40 km/h a 60 km/h la velocità si moltiplica per 1.5, e il tempo passa da 3 a 2 ore: si divide per 1.5.

::: proposition prop:ivp-double-half (Una si moltiplica, l'altra si divide)
Siano $x$ e $y$ inversamente proporzionali. Se $x$ si moltiplica per un numero $n$ maggiore di 0, allora $y$ si divide per $n$. In particolare, se $x$ raddoppia, allora $y$ si dimezza.
:::

::: proof
Sia $c$ il prodotto costante, quindi $x \times y = c$. Il nuovo valore di $x$ è $n \times x$, e moltiplicato per il nuovo valore di $y$ deve dare lo stesso prodotto $c$. Quindi il nuovo $y$ è $c \div (n \times x)$. Ora proviamo con il numero $y \div n$: $(n \times x) \times (y \div n) = x \times y = c$, perché moltiplicare per $n$ e dividere per $n$ si annullano. C'è un solo numero che dà il prodotto $c$ con $n \times x$, quindi il nuovo $y$ è $y \div n$.
:::

La dimostrazione usa il prodotto. Puoi vedere la regola anche con l'area di un rettangolo. Nella figura della pagina iniziale del capitolo ogni quadratino è un imbianchino che lavora per un'ora. Allora la squadra è un rettangolo: il numero di imbianchini è la sua larghezza, il numero di ore è la sua altezza, e il lavoro è la sua area.

Taglia il rettangolo 4 per 6 in una metà superiore e una inferiore, come nella @fig:ivp-double-half. Ogni metà è larga 4 e alta 3. Metti le due metà una accanto all'altra. Il nuovo rettangolo è largo 8 e alto 3. I quadratini sono gli stessi, quindi l'area è sempre 24. La larghezza è raddoppiata e l'altezza si è dimezzata. Nella storia: 8 imbianchini fanno lo stesso lavoro di 4 in metà tempo.

::: figure fig:ivp-double-half {fig=s9-ivp-double-half width=0.9}
Raddoppiare la larghezza dimezza l'altezza. (a) Un rettangolo largo 4 quadratini e alto 6 quadratini, tagliato lungo la linea tratteggiata in due metà. (b) Le due metà una accanto all'altra: larghe 8 quadratini e alte 3 quadratini. Nessun quadratino si perde o si aggiunge, quindi l'area è 24 in tutti e due i casi.
:::

## Un esempio svolto

::: example ex:ivp-worked-product (Una tabella da completare)
Le quantità $x$ e $y$ sono inversamente proporzionali. Completa la tabella.

| $x$ | 2 | 3 | 5 | ? |
| --- | --- | --- | --- | --- |
| $y$ | 15 | ? | ? | 1 |

Passo 1. Trova una coppia completa. Nella prima colonna $x = 2$ e $y = 15$.

Passo 2. Trova il prodotto costante: $c = 2 \times 15 = 30$.

Passo 3. Per $x = 3$: $y = 30 \div 3 = 10$. Per $x = 5$: $y = 30 \div 5 = 6$.

Passo 4. Per $y = 1$: $x = 30 \div 1 = 30$.

Passo 5. Controlla ogni colonna: $2 \times 15$, $3 \times 10$, $5 \times 6$ e $30 \times 1$ danno tutti 30.
:::

::: pitfall pit:ivp-direct-method (Il metodo diretto in una storia inversa)
«4 imbianchini impiegano 6 ore. Quindi 8 imbianchini ne impiegano 12.» Chi risponde così raddoppia il tempo perché sono raddoppiati gli imbianchini. È la regola della proporzionalità diretta. Qui con più imbianchini ci vuole meno tempo, quindi il tempo deve diminuire. Prima di calcolare, di' a parole se la risposta deve essere maggiore o minore. Poi trova il prodotto costante: $4 \times 6 = 24$ e $24 \div 8 = 3$ ore.
:::

::: check chk:ivp-product
1. Le quantità $x$ e $y$ sono inversamente proporzionali, e $y = 8$ quando $x = 6$. Trova $y$ quando $x = 4$, $x = 12$ e $x = 16$.
2. Un'auto impiega 3 ore per un viaggio a 80 km/h. Quanto tempo impiega a 60 km/h? Qual è il prodotto costante e che cosa significa nella storia?
3. Disegna un rettangolo di 3 per 8 quadratini. Taglialo e ricomponi i pezzi in un rettangolo di 6 per 4. Quale regola di questa sezione mostra?
:::
