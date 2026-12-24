---
title: "L'n-esimo termine"
source: content/S20-sequences-and-series/02-arithmetic-sequences/02-ari-nth-term.md
source_hash: "9ea5b685"
translator: agent
reviewed_by: ""
---

Per trovare la trentesima fila del teatro non abbiamo percorso le file una per una. Abbiamo contato i passi dalla prima alla trentesima fila e li abbiamo aggiunti in una volta. Questa idea dà una formula per ogni termine di una progressione aritmetica.

## La formula

::: proposition prop:ari-nth (L'n-esimo termine)
Sia $a_1, a_2, \dots$ una progressione aritmetica con ragione $d$. Allora per ogni $n \ge 1$,
$$ a_n = a_1 + (n - 1)d. $$
:::

::: proof
Scriviamo $a_n - a_1$ come somma delle differenze tra termini consecutivi:
$$ a_n - a_1 = (a_2 - a_1) + (a_3 - a_2) + \dots + (a_n - a_{n-1}). $$
A destra, ogni termine tranne $a_1$ e $a_n$ compare una volta con segno più e una volta con segno meno, quindi si annullano. Il secondo membro ha $n - 1$ differenze e ognuna vale $d$. Quindi $a_n - a_1 = (n - 1)d$. Per $n = 1$ la somma è vuota ed entrambi i membri valgono 0.
:::

Il fattore è $n - 1$ e non $n$: dal primo termine all'$n$-esimo termine ci sono $n - 1$ passi. La @fig:ari-staircase lo mostra con delle barre.

::: figure fig:ari-staircase {fig=s20-ari-staircase width=0.75}
I termini $3, 5, 7, 9, 11, 13$ con $a_1 = 3$ e $d = 2$. Ogni barra è il primo termine con $n - 1$ blocchi di altezza $d$ sopra. La sesta barra ha 5 blocchi, quindi $a_6 = 3 + 5 \cdot 2 = 13$.
:::

Per il teatro, $a_1 = 20$ e $d = 2$, quindi la fila $n$ ha $a_n = 20 + 2(n - 1) = 2n + 18$ sedili. Per le case dell'@ex:ari-houses, $a_n = 6 + 5(n - 1) = 5n + 1$. Sviluppando $a_1 + (n - 1)d$ si ottiene $dn + (a_1 - d)$. Questa è la regola generale della progressione nel senso di S8.

## Questo numero è un termine?

Un numero $x$ è un termine della progressione quando $a_1 + (n - 1)d = x$ per un numero intero $n \ge 1$. Risolviamo questa equazione lineare rispetto a $n$ e osserviamo la soluzione.

::: example ex:ari-is-term (Righe con 50 e 51 sedili)
La riga $n$ del teatro ha $2n + 18$ sedili. Da $2n + 18 = 50$ si ottiene $n = 16$, quindi la riga 16 ha 50 sedili. Da $2n + 18 = 51$ si ottiene $n = 16.5$. Nessun numero di riga è 16.5, quindi nessuna riga ha 51 sedili. Tutte le righe hanno un numero pari di sedili.
:::

::: example ex:ari-term-403
403 è un termine di $7, 11, 15, \dots$? E 500?

Qui $a_n = 7 + 4(n - 1) = 4n + 3$. Da $4n + 3 = 403$ si ottiene $n = 100$, quindi 403 è il 100° termine. Da $4n + 3 = 500$ si ottiene $n = 124.25$, che non è un numero intero. Quindi 500 non è un termine. Si vede anche dai resti: ogni termine dà resto 3 nella divisione per 4, mentre 500 dà resto 0.
:::

## Due termini fissano la progressione

Spesso non conosciamo $a_1$ e $d$, ma conosciamo due termini. Lo stesso ragionamento della @prop:ari-nth, applicato ai passi dal termine $m$ al termine $n$, dà il risultato seguente.

::: proposition prop:ari-two-terms (Da due termini)
In una progressione aritmetica con ragione $d$, per ogni $m, n \ge 1$,
$$ a_n = a_m + (n - m)d. $$
Quindi se $m \ne n$, allora $d = \dfrac{a_n - a_m}{n - m}$.
:::

::: proof
Per la @prop:ari-nth, $a_n - a_m = \left(a_1 + (n - 1)d\right) - \left(a_1 + (m - 1)d\right) = (n - m)d$. Se $m \ne n$, dividiamo per $n - m$.
:::

::: example ex:ari-two-terms (Trovare la progressione)
Il 4º termine di una progressione aritmetica è 17 e il 10º termine è 35. Trova $a_1$, $d$ e $a_n$.

Dal termine 4 al termine 10 ci sono 6 passi, quindi $d = \frac{35 - 17}{10 - 4} = \frac{18}{6} = 3$. Tornando di 3 passi da $a_4$ si ottiene $a_1 = 17 - 3 \cdot 3 = 8$, come nella @fig:ari-two-terms. Quindi $a_n = 8 + 3(n - 1) = 3n + 5$. Verifica: $a_{10} = 35$.
:::

::: figure fig:ari-two-terms {fig=s20-ari-two-terms width=1}
I termini dati $a_4 = 17$ e $a_{10} = 35$ (punti pieni). I 6 salti uguali tra loro sono ciascuno di 3, e tornando di 3 salti da $a_4$ si ottiene $a_1 = 8$.
:::

## Quanti termini?

Quanti numeri ci sono nell'elenco $13, 17, 21, \dots, 405$? Un elenco così è una progressione aritmetica finita. Parte da $p$, avanza di $d$ e si ferma a $q$.

::: proposition prop:ari-count (Contare i termini)
Sia $d \ne 0$. Se l'elenco $p, p + d, p + 2d, \dots, q$ è una progressione aritmetica che parte da $p$ e finisce a $q$, allora ha
$$ \frac{q - p}{d} + 1 \text{ termini.} $$
:::

::: proof
Sia l'elenco composta da $k$ termini. Il suo ultimo termine è il termine $k$-esimo, quindi $q = p + (k - 1)d$ per la @prop:ari-nth. Allora $k - 1 = \frac{q - p}{d}$ e $k = \frac{q - p}{d} + 1$.
:::

Per $13, 17, \dots, 405$ si ottiene $\frac{405 - 13}{4} + 1 = 98 + 1 = 99$ termini. Il numero $\frac{q - p}{d}$ conta gli intervalli tra i termini, e i termini sono uno in più degli intervalli. La @fig:ari-fence mostra lo stesso fatto con una staccionata.

::: figure fig:ari-fence {fig=s20-ari-fence width=0.85}
Una staccionata di 50 m con un palo ogni 10 m, dall'inizio alla fine. I pali sono nelle posizioni $0, 10, 20, 30, 40, 50$: 5 intervalli, ma 6 pali.
:::

::: pitfall pit:ari-off-by-one (L'errore di uno)
Quante pagine ci sono dalla pagina 23 alla pagina 57 di un libro, contando entrambe? La risposta $57 - 23 = 34$ è sbagliata. Conta gli intervalli tra le pagine. Le pagine sono $23, 24, \dots, 57$, e per la @prop:ari-count si ottiene $\frac{57 - 23}{1} + 1 = 35$. Si chiama errore del palo della staccionata, come nella @fig:ari-fence.
:::

::: example ex:ari-multiples-of-7 (Multipli di 7)
Quanti numeri di tre cifre sono multipli di 7?

Il più piccolo è $105 = 7 \cdot 15$ e il più grande è $994 = 7 \cdot 142$. I multipli formano l'elenco $105, 112, \dots, 994$ con $d = 7$. Ha $\frac{994 - 105}{7} + 1 = 127 + 1 = 128$ termini. Lo stesso conteggio si ottiene dai fattori: $15, 16, \dots, 142$ sono $142 - 15 + 1 = 128$ numeri.
:::

::: check chk:ari-nth-term
1. Trova $a_{25}$ per la progressione aritmetica $-6, -1, 4, 9, \dots$.
2. Una progressione aritmetica ha $a_3 = 10$ e $a_7 = 30$. Trova $a_1$, $d$ e $a_{20}$.
3. 200 è un termine di $2, 9, 16, 23, \dots$? E 205?
4. Quanti termini ha l'elenco $100, 97, 94, \dots, 1$?
:::
