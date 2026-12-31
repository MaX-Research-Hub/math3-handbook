---
title: La legge e come usarla
source: content/T1-elementary-number-theory/04-reciprocity/01-rcp-statement.md
source_hash: "d9073389"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha calcolato $\left(\frac{a}{p}\right)$ con una sola potenza di $a$. Questo costa circa $2 \log_2 p$ moltiplicazioni modulo $p$ e non ci dice niente sullo schema: per quali primi $p$ il 3 è un quadrato? La @fig:qres-pattern non mostra nessuna regola chiara per righe. La legge di questa sezione dà la regola.

::: theorem thm:rcp-reciprocity (Reciprocità quadratica)
Siano $p$ e $q$ primi dispari distinti. Allora
$$
\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
Quindi $\left(\frac{q}{p}\right) = \left(\frac{p}{q}\right)$ quando $p \equiv 1$ oppure $q \equiv 1 \pmod 4$, e $\left(\frac{q}{p}\right) = -\left(\frac{p}{q}\right)$ quando $p \equiv q \equiv 3 \pmod 4$.
:::

Questo enunciato è la **legge di reciprocità quadratica**. L'esponente $\frac{p-1}{2} \cdot \frac{q-1}{2}$ è dispari esattamente quando tutti e due i fattori sono dispari, cioè quando $p \equiv q \equiv 3 \pmod 4$. Questo dà la seconda forma. La @sec:rcp-lattice e la @sec:rcp-gauss-proof dimostrano la legge in due modi. Qui la usiamo. La @fig:rcp-table mostra i simboli $\left(\frac{p}{q}\right)$ per i primi minori di 50: la tabella è simmetrica, tranne nelle coppie di primi $\equiv 3 \pmod 4$, dove cambia segno.

::: figure fig:rcp-table {fig=t1-rcp-table width=0.75}
Il simbolo $\left(\frac{p}{q}\right)$ per i primi dispari $p$ (riga) e $q$ (colonna) minori di 50: un quadrato scuro per $+1$, uno chiaro per $-1$. Rispetto alla diagonale la tabella è simmetrica e mantiene i suoi valori, tranne nelle celle con $p \equiv q \equiv 3 \pmod 4$ (in colore), dove cambiano.
:::

Una forma abbreviata è spesso utile. Per un primo dispari $q$ poni $q^* = (-1)^{(q-1)/2} q$, così che $q^* = q$ per $q \equiv 1 \pmod 4$ e $q^* = -q$ per $q \equiv 3 \pmod 4$. Allora $q^* \equiv 1 \pmod 4$ in tutti e due i casi, e
$$
\left(\frac{q^*}{p}\right) = \left(\frac{-1}{p}\right)^{\frac{q-1}{2}} \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \left(\frac{q}{p}\right) = \left(\frac{p}{q}\right).
$$

## Fare i conti con la legge

Per calcolare $\left(\frac{a}{p}\right)$, riduci $a$ modulo $p$, fattorizzalo e usa la @prop:qres-multiplicative. I fattori $-1$ e $2$ sono dati dal @thm:qres-supplements. Per ogni fattore primo dispari $q$, la legge sostituisce $\left(\frac{q}{p}\right)$ con $\pm\left(\frac{p}{q}\right)$, e $p$ si può ridurre modulo $q$, che è più piccolo. Ripeti finché i numeri non sono piccoli.

::: example ex:rcp-219
219 è un quadrato modulo il primo 383? Qui $219 = 3 \cdot 73$. Poiché $383 \equiv 3 \pmod 4$ e $3 \equiv 3 \pmod 4$, la legge dà
$$
\left(\frac{3}{383}\right) = -\left(\frac{383}{3}\right) = -\left(\frac{2}{3}\right) = 1.
$$
Poiché $73 \equiv 1 \pmod 4$, e $383 = 5 \cdot 73 + 18$,
$$
\left(\frac{73}{383}\right) = \left(\frac{383}{73}\right) = \left(\frac{18}{73}\right) = \left(\frac{2}{73}\right)\left(\frac{3}{73}\right)^2 = 1,
$$
dato che $73 \equiv 1 \pmod 8$. Quindi $\left(\frac{219}{383}\right) = 1$ e 219 è un quadrato modulo 383. La legge non dice quale numero sia la sua radice; l'algoritmo di Tonelli-Shanks ne trova una.
:::

Il metodo richiede i fattori di $a$. La @sec:rcp-jacobi elimina questa necessità con il simbolo di Jacobi.

## Quali primi hanno $a$ come quadrato

La legge trasforma una domanda su $p$ modulo molti numeri in una domanda su $p$ modulo un solo numero.

::: proposition prop:rcp-three-five (Quando 3 e 5 sono quadrati)
Sia $p$ un primo.

1. Per $p > 3$, $\left(\frac{3}{p}\right) = 1$ esattamente quando $p \equiv \pm 1 \pmod{12}$.
2. Per $p \neq 2, 5$, $\left(\frac{5}{p}\right) = 1$ esattamente quando $p \equiv \pm 1 \pmod 5$.
:::

::: proof
1. Poiché $3^* = -3$, $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$, che è 1 esattamente quando $p \equiv 1 \pmod 3$. Allora $\left(\frac{3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{p}{3}\right)$. Questo vale 1 quando $p \equiv 1 \pmod 4$ e $p \equiv 1 \pmod 3$, oppure $p \equiv 3 \pmod 4$ e $p \equiv 2 \pmod 3$. Per il teorema cinese dei resti questi sono $p \equiv 1$ e $p \equiv 11 \pmod{12}$.
2. Poiché $5 \equiv 1 \pmod 4$, $\left(\frac{5}{p}\right) = \left(\frac{p}{5}\right)$. I quadrati modulo 5 sono 1 e 4.
:::

Lo stesso ragionamento funziona per ogni $a$. Scrivi $a$ come $\pm 2^e q_1 \cdots q_r$ con primi dispari $q_i$. Il fattore $\left(\frac{\pm 1}{p}\right)$ dipende da $p$ modulo 4, il fattore $\left(\frac{2}{p}\right)$ da $p$ modulo 8, e $\left(\frac{q_i}{p}\right) = \left(\frac{-1}{p}\right)^{(q_i-1)/2} \left(\frac{p}{q_i}\right)$ da $p$ modulo $4 q_i$. Quindi $\left(\frac{a}{p}\right)$ dipende solo dalla classe di $p$ modulo $4|a|$. Eulero trovò la legge in questa forma, a partire da tabelle dei primi che dividono $x^2 - a$.

## Storia

Eulero trovò la legge da tabelle negli anni Quaranta del Settecento e la enunciò in un articolo stampato nel 1783. Legendre la enunciò nel 1785, e con il suo simbolo nell'*Essai* del 1798 [@legendre1798]. Le sue dimostrazioni supponevano fatti sui primi in progressioni aritmetiche che non riusciva a dimostrare. Gauss trovò la legge da solo, quando era ancora studente. La dimostrò l'8 aprile 1796, all'età di diciotto anni, e la stampò nelle sue *Disquisitiones Arithmeticae* del 1801 [@gauss1801], dove la chiamò teorema fondamentale. Diede una seconda dimostrazione nello stesso libro, e altre sei negli anni successivi.

La @fig:rcp-history mostra alcune di queste dimostrazioni. La dimostrazione di Eisenstein del 1844 [@eisenstein1844] è quella con i punti a coordinate intere nella @sec:rcp-lattice. La dimostrazione con le somme di Gauss nella @sec:rcp-gauss-proof segue l'idea della quarta e della sesta dimostrazione di Gauss. Il libro di Lemmermeyer del 2000 elenca 196 dimostrazioni pubblicate [@lemmermeyer2000], e il suo elenco nel 2015 aveva superato le 300. Molte sono poco diverse tra loro, ma la legge continua ad attrarre nuove idee. Le sue generalizzazioni a potenze superiori e ai campi di numeri portano alla teoria dei campi di classi del XX secolo.

::: figure fig:rcp-history {fig=t1-rcp-history width=0.95}
Una cronologia della legge di reciprocità quadratica, dall'enunciato di Eulero al censimento delle dimostrazioni di Lemmermeyer.
:::

::: check chk:rcp-statement
1. Calcola $\left(\frac{13}{17}\right)$, $\left(\frac{7}{19}\right)$ e $\left(\frac{-46}{17}\right)$ con la legge.
2. 30 è un quadrato modulo il primo 71?
3. Per quali primi $p$ il numero $-3$ è un quadrato modulo $p$? Dai la risposta come classe di $p$.
:::
