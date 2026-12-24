---
title: "Il termine centrale"
source: content/S20-sequences-and-series/04-geometric-sequences/04-gsq-middle.md
source_hash: "8293a24d"
translator: agent
reviewed_by: ""
---

In una progressione aritmetica ogni termine è la media dei suoi due vicini. In una progressione geometrica c'è una [[mean|media]] di un altro tipo.

## La media geometrica

::: proposition prop:gsq-middle (Il quadrato del termine centrale)
Siano $a$, $b$, $c$ numeri diversi da 0. Allora $a, b, c$ sono tre termini consecutivi di una progressione geometrica esattamente quando $b^2 = ac$. Se $a$, $b$, $c$ sono positivi, questo significa che $b = \sqrt{ac}$.
:::

::: proof
Se $a, b, c$ sono termini consecutivi con ragione $r$, allora $b = ar$ e $c = ar^2$, quindi $b^2 = a^2 r^2 = a \cdot ar^2 = ac$. Viceversa, sia $b^2 = ac$ e poniamo $r = \frac{b}{a}$. Allora $ar = b$ e $br = \frac{b^2}{a} = \frac{ac}{a} = c$. Quindi $a, b, c$ sono tre termini consecutivi con ragione $r$. Per numeri positivi, $b^2 = ac$ e $b > 0$ danno $b = \sqrt{ac}$.
:::

Il numero $\sqrt{ac}$ è la [[geometric-mean|media geometrica]] di $a$ e $c$ di S17. Quindi in una progressione geometrica a termini positivi, ogni termine è la media geometrica dei suoi vicini, e questo spiega il nome. È il lato del quadrato che ha la stessa area di un rettangolo $a$ per $c$: un rettangolo 4 per 9 e un quadrato 6 per 6 hanno entrambi area 36.

Il libro VIII degli *Elementi* di Euclide dimostra che tra due numeri quadrati c'è un medio proporzionale [@joyce1996viii11]. Con le nostre parole: per numeri interi $c$ e $d$, i numeri $c^2$, $cd$, $d^2$ formano una progressione geometrica con ragione $\frac{d}{c}$.

::: pitfall pit:gsq-opposite (Segni diversi, nessuna media)
Non esiste una progressione geometrica $-2, b, 8$. Richiederebbe $b^2 = -16$. Quando i termini esterni hanno lo stesso segno, ci sono due termini centrali possibili: per $2, b, 8$ vanno bene sia $b = 4$ sia $b = -4$.
:::

La proposizione ha una versione per termini più distanti, come la @prop:ari-pairs del Capitolo 2.

::: proposition prop:gsq-pairs (Prodotti uguali)
Sia $a_n$ una progressione geometrica. Se $k + l = m + n$, allora $a_k a_l = a_m a_n$.
:::

::: proof
Per il @thm:gsq-nth, $a_k a_l = a_1 r^{k-1} \cdot a_1 r^{l-1} = a_1^2 r^{k + l - 2}$. Allo stesso modo $a_m a_n = a_1^2 r^{m + n - 2}$. Gli esponenti sono uguali perché $k + l = m + n$.
:::

Ad esempio, in $2, 6, 18, 54, 162$ si ha $a_1 a_5 = a_2 a_4 = a_3^2 = 324$.

## Inserire medie geometriche

Nel Capitolo 2 abbiamo inserito tra due numeri altri numeri a passi uguali. Qui usiamo fattori uguali.

::: proposition prop:gsq-insert (Inserire medie geometriche)
Siano $a > 0$ e $b > 0$, e sia $k \ge 1$ un numero intero. Con $r = \left(\frac{b}{a}\right)^{1/(k+1)}$, i numeri
$$ a, \; ar, \; ar^2, \; \dots, \; ar^k, \; b $$
formano una progressione geometrica. Ci sono $k$ termini tra $a$ e $b$, ed è l'unica progressione di questo tipo a termini positivi.
:::

::: proof
La successione ha ragione $r$ a ogni passo fino ad $ar^k$, e $ar^k \cdot r = ar^{k+1} = a \cdot \frac{b}{a} = b$. Quindi anche l'ultimo passo ha ragione $r$. Se un'altra progressione geometrica a termini positivi va da $a$ a $b$ in $k + 1$ passi, la sua ragione $s > 0$ soddisfa $as^{k+1} = b$. Allora $s^{k+1} = r^{k+1}$ e $s = r$, perché la funzione $x \mapsto x^{k+1}$ è crescente per $x > 0$.
:::

::: example ex:gsq-insert (Tre medie)
Inserisci tre numeri tra 2 e 162 in modo che formino una progressione geometrica.

Servono 4 passi, quindi $r^4 = \frac{162}{2} = 81$ e $r = 3$. I numeri sono 6, 18 e 54. Con una ragione negativa, $r = -3$ dà $-6$, 18 e $-54$ come seconda soluzione. La @fig:gsq-insert le confronta con le tre medie aritmetiche 42, 82 e 122.
:::

::: figure fig:gsq-insert {fig=s20-gsq-insert width=1}
Tre numeri tra 2 e 162. Sopra la retta: le medie aritmetiche 42, 82, 122, con intervalli uguali. Sotto la retta: le medie geometriche 6, 18, 54, con intervalli che si moltiplicano per 3.
:::

## Le due medie a confronto

La media di due numeri positivi è maggiore o uguale alla loro media geometrica, per la @prop:mm-mean di S15: $\frac{a + c}{2} \ge \sqrt{ac}$, con uguaglianza esattamente quando $a = c$. La @fig:gsq-semicircle mostra un'antica rappresentazione di questo fatto.

::: figure fig:gsq-semicircle {fig=s20-gsq-semicircle width=0.55}
Una semicirconferenza con il diametro di lunghezza $a + c$, qui con $a = 4$ e $c = 9$. Il raggio è la media $\frac{a + c}{2} = 6.5$. La semicorda nel punto che divide il diametro in $a$ e $c$ ha lunghezza $\sqrt{ac} = 6$. Non è mai più lunga di un raggio.
:::

Perché la semicorda è $\sqrt{ac}$? Il triangolo che ha il diametro come lato e un vertice sulla semicirconferenza ha un angolo retto in quel vertice (il @cor:cir-semicircle di S16). La semicorda è l'altezza di questo triangolo rettangolo relativa all'ipotenusa, quindi il suo quadrato è $ac$ per il @thm:pyt-altitude di S16.

Per una progressione geometrica, la disuguaglianza afferma che un termine centrale è al massimo la media dei suoi vicini.

::: proposition prop:gsq-below-mean (Sotto la media dei vicini)
Sia $a_n$ una progressione geometrica a termini positivi. Allora $a_n \le \frac{a_{n-1} + a_{n+1}}{2}$ per ogni $n \ge 2$, con uguaglianza solo quando la ragione è 1.
:::

::: proof
Per la @prop:gsq-middle, $a_n = \sqrt{a_{n-1} a_{n+1}}$. Per la @prop:mm-mean, questo è al massimo $\frac{a_{n-1} + a_{n+1}}{2}$, con uguaglianza esattamente quando $a_{n-1} = a_{n+1}$. Per termini positivi questo significa $r^2 = 1$, quindi $r = 1$.
:::

Quindi i punti $(n, a_n)$ di una progressione geometrica positiva si incurvano verso l'alto: ogni punto sta sul segmento che unisce i suoi vicini, oppure sotto.

::: check chk:gsq-middle
1. Trova il numero positivo $x$ tale che $3, x, 27$ sia una progressione geometrica.
2. Esiste una progressione geometrica $5, x, -20$? Esiste una progressione $-5, x, -20$?
3. In una progressione geometrica $a_2 a_9 = 50$. Trova $a_4 a_7$ e $a_1 a_{10}$.
4. Inserisci due numeri tra 5 e 40 in modo che formino una progressione geometrica a termini positivi.
:::
