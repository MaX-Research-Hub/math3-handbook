---
title: "La somma di una progressione geometrica"
source: content/S20-sequences-and-series/05-geometric-sums/01-gsm-formula.md
source_hash: "e1a4e4a8"
translator: agent
reviewed_by: ""
---

Un'antica somma di una progressione geometrica è il Problema 79 del papiro Rhind. Lo scriba egizio Ahmose copiò questo rotolo di problemi intorno al 1650 a.C. da uno scritto più antico [@chace1927, p. 1]. Il Problema 79 elenca cinque parole con cinque numeri in una colonna: case 7, gatti 49, topi 343, farro 2401, hekat 16807. Poi li somma, e il totale è 19607 [@chace1927, p. 112]. La @fig:gsm-rhind mostra una lettura delle parole.

::: figure fig:gsm-rhind {fig=s20-gsm-rhind width=0.95}
Una lettura del Problema 79. Ci sono 7 case, ogni casa ha 7 gatti, ogni gatto mangia 7 topi, ogni topo mangerebbe 7 spighe di farro e ogni spiga dà 7 misure (hekat) di grano. La figura segue una casa, un gatto e un topo. In ogni livello ce ne sono 7 volte quelli del livello precedente.
:::

Ogni numero nell'elenco è 7 volte il numero che lo precede, quindi l'elenco è una [[geometric-sequence|progressione geometrica]] con primo termine 7 e [[common-ratio|ragione]] 7. Chace spiega le parole con questa lettura, ma lo scriba somma insieme case, gatti e grano. A lui interessano i numeri. In questa sezione troviamo una formula breve per una somma di questo tipo.

## La formula

::: definition def:gsm-geometric-series (Serie geometrica)
Una **serie geometrica** è la somma dei primi $n$ termini di una progressione geometrica:
$$ S_n = a + ar + ar^2 + \dots + ar^{n-1}. $$
Il primo termine è $a$, la ragione è $r$, e l'ultimo termine è $ar^{n-1}$. L'esponente dell'ultimo termine è $n - 1$, cioè uno in meno del numero dei termini.
:::

In S18 hai dimostrato la somma $1 + m + m^2 + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}$ per $m \ne 1$ (la @prop:cmpd-sum). Una serie geometrica è $a$ volte una somma di questo tipo.

::: theorem thm:gsm-sum (La somma di una serie geometrica)
Siano $a$ e $r$ dei numeri e sia $n \ge 1$ un numero intero. Se $r \ne 1$, allora
$$ a + ar + \dots + ar^{n-1} = a \cdot \frac{r^n - 1}{r - 1} = a \cdot \frac{1 - r^n}{1 - r}. $$
Se $r = 1$, allora la somma è $na$.
:::

::: proof
Raccogliamo $a$ da ogni termine: $S_n = a\left(1 + r + \dots + r^{n-1}\right)$. Per $r \ne 1$, la @prop:cmpd-sum con $m = r$ dà la prima forma. Moltiplichiamo il numeratore e il denominatore della frazione per $-1$ per ottenere la seconda forma. Per $r = 1$ tutti gli $n$ termini sono uguali ad $a$, quindi la somma è $na$.
:::

La dimostrazione in S18 moltiplica la somma per la ragione e sottrae. La @fig:gsm-shift mostra perché questo funziona. I termini di $rS_n$ sono i termini di $S_n$ spostati di una posizione verso destra. Tutti i termini si semplificano tranne l'ultimo termine di $rS_n$ e il primo termine di $S_n$, quindi $rS_n - S_n = ar^n - a$.

::: figure fig:gsm-shift {fig=s20-gsm-shift width=0.95}
La somma $S_5 = 3 + 6 + 12 + 24 + 48$ nella riga superiore, e $2S_5$ nella riga inferiore. Ogni termine di $2S_5$ è il termine successivo di $S_5$, quindi le due righe hanno quattro termini in comune. Quando sottraiamo, restano solo $96$ e $3$, e $2S_5 - S_5 = 96 - 3 = 93$.
:::

A parole: la somma è il primo termine, moltiplicato per la ragione elevata al numero dei termini meno 1, diviso per la ragione meno 1. Usa la forma con $r^n - 1$ quando $r > 1$, e la forma con $1 - r^n$ quando $r < 1$. Così il numeratore e il denominatore sono entrambi positivi.

::: example ex:gsm-rhind (I numeri dello scriba)
Per il Problema 79, $a = 7$, $r = 7$ e $n = 5$. Quindi la somma è $7 \cdot \frac{7^5 - 1}{6} = 7 \cdot \frac{16\,806}{6} = 7 \cdot 2801 = 19\,607$.

Il papiro trova anche il totale come $2801 \cdot 7$ [@chace1927, p. 112]. Il fattore 2801 è la somma $1 + 7 + 49 + 343 + 2401$, e sette volte questa somma è la serie del problema. Non sappiamo come lo scriba abbia trovato 2801.
:::

## Conta prima i termini

La formula richiede il numero di termini $n$. L'ultimo termine $ar^{n-1}$ ti dice quanto vale $n$: trova la potenza di $r$ che vi compare, e aggiungi 1.

::: example ex:gsm-count (La somma $3 + 6 + 12 + \dots + 1536$)
La ragione è 2 e $\frac{1536}{3} = 512 = 2^9$. Quindi l'ultimo termine è $3 \cdot 2^9$, e ci sono $9 + 1 = 10$ termini. La somma è
$$ 3 \cdot \frac{2^{10} - 1}{2 - 1} = 3 \cdot 1023 = 3069. $$
:::

::: pitfall pit:gsm-count (L'esponente non è il numero dei termini)
Tom vede $1536 = 3 \cdot 2^9$ e mette $n = 9$ nella formula. Ottiene $3(2^9 - 1) = 1533$, che lascia fuori l'ultimo termine 1536. Il primo termine è $3 \cdot 2^0$, quindi le potenze vanno da 0 a 9, e sono 10. Prova la regola su una somma breve: $3 + 6 = 9$ ha ultimo termine $3 \cdot 2^1$ e due termini, e $3(2^2 - 1) = 9$.
:::

## Come crescono le somme

Le somme $S_1, S_2, S_3, \dots$ di una progressione geometrica formano una nuova successione. La @fig:gsm-sums confronta due casi. Per $r = 2$ le somme $1, 3, 7, 15, \dots$ raddoppiano e crescono senza fine. Per $r = \frac12$ le somme $1, 1.5, 1.75, 1.875, \dots$ crescono anche loro, ma restano sotto 2. La formula mostra perché: $S_n = 2\left(1 - \frac{1}{2^n}\right)$, e la parentesi è minore di 1. Il Capitolo 11 chiede che cosa succede quando sommiamo tutti i termini di una successione così.

::: figure fig:gsm-sums {fig=s20-gsm-sums width=0.9}
Le somme $S_n$ da $n = 1$ a 6. (a) La successione $1, 2, 4, \dots$ con ragione 2: le somme $2^n - 1$ crescono sempre più in fretta. (b) La successione $1, \frac12, \frac14, \dots$ con ragione $\frac12$: le somme $2 - \frac{1}{2^{n-1}}$ si avvicinano alla linea tratteggiata a 2 e restano sotto.
:::

Per una progressione aritmetica le somme seguono una regola di secondo grado (la @prop:gau-quadratic). Per una progressione geometrica seguono una regola con una potenza.

::: proposition prop:gsm-sums-rule (Le somme di una progressione geometrica)
Siano $r \ne 0$ e $r \ne 1$.

1. Le somme della progressione geometrica con primo termine $a$ e ragione $r$ sono $S_n = c\left(r^n - 1\right)$, con $c = \frac{a}{r - 1}$.
2. Viceversa, sia $c \ne 0$. Se le somme di una successione sono $S_n = c\left(r^n - 1\right)$ per ogni $n \ge 1$, allora la successione è geometrica, con primo termine $c(r - 1)$ e ragione $r$.
:::

::: proof
La parte 1 è il @thm:gsm-sum. Per la parte 2, il primo termine è $a_1 = S_1 = c(r - 1)$. Per $n \ge 2$ ricaviamo ogni termine da due somme, come nel Capitolo 3:
$$ a_n = S_n - S_{n-1} = c\left(r^n - r^{n-1}\right) = c(r - 1)r^{n-1}. $$
Questo vale anche per $n = 1$. Quindi $a_n = a_1 r^{n-1}$ con $a_1 = c(r - 1) \ne 0$, e la successione è geometrica con ragione $r$.
:::

Per esempio, se $S_n = 5\left(3^n - 1\right)$, allora $a_1 = 10$ e $r = 3$, e la successione è $10, 30, 90, \dots$. Verifica: $S_2 = 5 \cdot 8 = 40 = 10 + 30$.

::: check chk:gsm-formula
1. Calcola $2 + 10 + 50 + \dots + 2 \cdot 5^7$. Quanti termini ci sono?
2. Una serie geometrica ha $a = 4$, $r = 3$ e $S_n = 4372$. Trova $n$.
3. Le somme di una successione sono $S_n = 2^{n+1} - 2$. Trova $a_1$ e la ragione.
:::
