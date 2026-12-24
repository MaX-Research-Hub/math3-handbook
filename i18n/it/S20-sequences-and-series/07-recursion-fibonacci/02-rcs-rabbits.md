---
title: "I conigli di Fibonacci"
source: content/S20-sequences-and-series/07-recursion-fibonacci/02-rcs-rabbits.md
source_hash: "5f608ce5"
translator: agent
reviewed_by: ""
---

Leonardo Pisano, detto Fibonacci, scrisse il suo libro di calcolo, il *Liber abaci*, nel 1202. Il libro fece conoscere ai lettori d'Europa le cifre da 0 a 9 e i metodi per calcolare con queste cifre [@oconnor1998fi]. Tra i suoi molti problemi ce n'è uno sui conigli, che inizia con le parole «Un certo uomo aveva una coppia di conigli in un certo luogo recintato» [@sigler2002, pagine 404 e 405]. La domanda è quella con cui abbiamo aperto il capitolo: quante coppie ci sono dopo un anno?

## Contare le coppie

Contiamo come nella @fig:rcs-opening. Nel mese 1 c'è una coppia giovane. Sia $A_n$ il numero di coppie adulte e $Y_n$ il numero di coppie giovani nel mese $n$, e sia $T_n = A_n + Y_n$ il numero di tutte le coppie. Due fatti danno il passo da un mese al successivo.

1. Ogni coppia adulta genera una coppia giovane, quindi $Y_{n+1} = A_n$.
2. Ogni coppia del mese $n$ è adulta nel mese $n + 1$, quindi $A_{n+1} = A_n + Y_n = T_n$.

| mese $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| coppie adulte $A_n$ | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 |
| coppie giovani $Y_n$ | 1 | 0 | 1 | 1 | 2 | 3 | 5 | 8 |
| tutte le coppie $T_n$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 |

Ora guarda due mesi in avanti. Per i due fatti,
$$ T_{n+2} = A_{n+2} + Y_{n+2} = T_{n+1} + A_{n+1} = T_{n+1} + T_n. $$
A parole: le coppie del mese $n + 2$ sono le coppie del mese $n + 1$, che restano tutte, più le coppie appena nate, una per ogni coppia del mese $n$. Quindi ogni numero nell'ultima riga è la somma dei due numeri che lo precedono.

## I numeri di Fibonacci

::: definition def:rcs-fibonacci (Successione di Fibonacci)
La **successione di Fibonacci** $(F_n)$ è data dalla regola ricorsiva
$$ F_1 = 1, \qquad F_2 = 1, \qquad F_{n+2} = F_{n+1} + F_n \quad \text{per } n \ge 1. $$
I suoi termini sono i numeri di Fibonacci.
:::

A partire dal terzo, ogni numero di Fibonacci è la somma dei due che lo precedono. I primi venti sono

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $F_n$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |
| $n$ | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| $F_n$ | 89 | 144 | 233 | 377 | 610 | 987 | 1597 | 2584 | 4181 | 6765 |

I conigli danno $T_n = F_n$, quindi nel mese 12 ci sono 144 coppie. Leonardo contò in un altro modo. La sua prima coppia poteva avere subito dei piccoli, quindi i suoi conteggi sono 2, 3, 5, 8, e così via. Dopo dodici mesi ha 377 coppie, cioè $F_{14}$. Scrisse i numeri a margine della pagina e spiegò: «abbiamo sommato il primo numero al secondo» [@sigler2002, pagine 404 e 405]. La @fig:rcs-margin mostra il suo elenco.

::: figure fig:rcs-margin {fig=s20-rcs-margin width=0.85}
Il conteggio di Leonardo delle coppie all'inizio e alla fine di ciascuno dei dodici mesi. Ogni numero è la somma dei due numeri che lo precedono. Un arco va da un numero, passando sopra il suo vicino, alla somma dei due: $2 + 3 = 5$, $3 + 5 = 8$, e così via fino a $144 + 233 = 377$.
:::

La regola guarda due passi indietro, quindi ha bisogno di due primi termini. Con due primi termini, la successione è fissata per intero.

::: proposition prop:rcs-two-start (Due termini iniziali e la regola di Fibonacci)
Supponiamo che $(a_n)$ e $(b_n)$ seguano tutte e due la regola $x_{n+2} = x_{n+1} + x_n$ per ogni $n \ge 1$. Se $a_1 = b_1$ e $a_2 = b_2$, allora $a_n = b_n$ per ogni $n \ge 1$.
:::

::: proof
Consideriamo le coppie di termini vicini $(a_n, a_{n+1})$. La regola calcola la coppia successiva $(a_{n+1}, a_{n+2}) = (a_{n+1}, a_{n+1} + a_n)$ da quella precedente, e fa lo stesso per le coppie $(b_n, b_{n+1})$. Le prime coppie sono uguali. Quindi per la @prop:rcs-same-start, applicata alle successioni di coppie, $(a_n, a_{n+1}) = (b_n, b_{n+1})$ per ogni $n$. In particolare $a_n = b_n$.
:::

::: pitfall pit:rcs-one-start (Un solo termine iniziale non basta)
La regola $x_{n+2} = x_{n+1} + x_n$ con solo $x_1 = 1$ non fissa la successione. Con $x_2 = 1$ otteniamo i numeri di Fibonacci, ma con $x_2 = 3$ otteniamo 1, 3, 4, 7, 11, 18, 29, e così via. Sono i numeri di Lucas $L_n$. Una regola che guarda $k$ passi indietro ha bisogno di $k$ primi termini.
:::

La regola funziona anche all'indietro. Da $F_2 = F_1 + F_0$ otteniamo $F_0 = F_2 - F_1 = 0$, e da $F_1 = F_0 + F_{-1}$ otteniamo $F_{-1} = 1$. Spesso è utile iniziare la successione da $F_0 = 0$.

::: check chk:rcs-rabbits
1. Usa la tabella per calcolare $F_{21}$ e $F_{22}$.
2. Una successione ha $a_1 = 2$, $a_2 = 5$ e $a_{n+2} = a_{n+1} + a_n$. Scrivi i suoi primi sei termini.
3. Quante coppie giovani ci sono nel mese 10?
4. Usa la regola all'indietro per calcolare $F_{-2}$ e $F_{-3}$.
:::
