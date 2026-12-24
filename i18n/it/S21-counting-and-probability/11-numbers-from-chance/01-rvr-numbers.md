---
title: "Un numero per ogni esito"
source: content/S21-counting-and-probability/11-numbers-from-chance/01-rvr-numbers.md
source_hash: "103b8164"
translator: agent
reviewed_by: ""
---

Lancia un dado rosso e un dado blu. Lo spazio campionario $\Omega$ del Capitolo 7 ha le 36 coppie $(r, b)$. In molti giochi conta solo un numero: la somma $r + b$. La somma non è un esito. È un numero che calcoliamo dall'esito. L'esito $(2, 5)$ dà la somma 7, e l'esito $(6, 6)$ dà la somma 12.

## Variabili aleatorie

::: definition def:rvr-variable (Variabile aleatoria) {lean="none: the school name for a real function on a finite sample space, a measurable map to the reals in Mathlib"}
Sia $\Omega$ lo spazio campionario di un esperimento. Una **variabile aleatoria** $X$ è una regola che assegna un numero $X(\omega)$ a ogni esito $\omega$ in $\Omega$.
:::

Scriviamo le variabili aleatorie con lettere maiuscole, come $X$, $Y$ e $S$. Per i due dadi, la somma è la variabile aleatoria $S$ con $S(r, b) = r + b$. Altre variabili aleatorie sullo stesso spazio campionario sono il numero maggiore $M(r, b) = \max(r, b)$, la differenza $D(r, b) = |r - b|$ e il numero di sei.

Il nome non è dei migliori. Una variabile aleatoria non è casuale e non è una variabile. È una regola fissa, una funzione su $\Omega$. Solo l'esito è casuale. Ogni volta che lanciamo i dadi, il caso sceglie l'esito $\omega$, e la regola dà il numero $X(\omega)$.

::: example ex:rvr-coins (Quattro monete)
Lancia quattro monete. Lo spazio campionario ha le $2^4 = 16$ stringhe di quattro lettere T (testa) e C (croce), tutte equiprobabili. Sia $X$ il numero di teste. Allora $X(\mathrm{TTCT}) = 3$, $X(\mathrm{CCCC}) = 0$ e $X(\mathrm{TCTC}) = 2$. La variabile aleatoria $Y$, il numero di croci, ha $Y(\omega) = 4 - X(\omega)$ per ogni esito $\omega$.
:::

## Eventi da una variabile aleatoria

Una variabile aleatoria dà nuovi eventi. L'evento «$X = 2$» è l'insieme degli esiti $\omega$ con $X(\omega) = 2$:
$$ \{X = 2\} = \{\omega \in \Omega : X(\omega) = 2\}. $$
Per le quattro monete, è l'insieme $\{\mathrm{TTCC}, \mathrm{TCTC}, \mathrm{TCCT}, \mathrm{CTTC}, \mathrm{CTCT}, \mathrm{CCTT}\}$. Una stringa con 2 teste è una scelta di 2 posti su 4, quindi l'insieme ha $\binom{4}{2} = 6$ elementi, e $P(X = 2) = \frac{6}{16} = \frac{3}{8}$.

Allo stesso modo, «$X \ge 3$» è l'evento $\{\omega : X(\omega) \ge 3\}$, e «$X$ è dispari» è l'evento $\{\omega : X(\omega) \text{ è dispari}\}$. Omettiamo le graffe in una probabilità, e scriviamo $P(X = 2)$ e $P(X \ge 3)$.

::: example ex:rvr-sum (La somma di due dadi)
Per la somma $S$ di due dadi, l'evento $S = 9$ è $\{(3, 6), (4, 5), (5, 4), (6, 3)\}$, quindi $P(S = 9) = \frac{4}{36} = \frac{1}{9}$. L'evento $S \ge 11$ è $\{(5, 6), (6, 5), (6, 6)\}$, quindi $P(S \ge 11) = \frac{3}{36} = \frac{1}{12}$.
:::

## Variabili aleatorie da altre variabili aleatorie

Le variabili aleatorie sullo stesso spazio campionario si possono sommare e moltiplicare, esito per esito. Se $X$ e $Y$ sono variabili aleatorie su $\Omega$, allora $X + Y$ è la variabile aleatoria con valore $X(\omega) + Y(\omega)$ in $\omega$. Allo stesso modo, $3X$, $X - 2$, $X^2$ e $XY$ sono variabili aleatorie. Per i dadi, sia $R(r, b) = r$ il numero sul dado rosso e $B(r, b) = b$ il numero sul dado blu. Allora $S = R + B$.

::: example ex:rvr-game (Un gioco al luna park)
In un banco del luna park si paga 3 per giocare. Il giocatore lancia due dadi e vince 10 se la somma è almeno 10. Sia $W$ la vincita e $G$ il guadagno, cioè la vincita meno il prezzo pagato. Allora $W = 10$ nei 6 esiti con somma 10, 11 o 12, e $W = 0$ negli altri 30 esiti. Il guadagno è la variabile aleatoria $G = W - 3$. Ha valore 7 in 6 esiti e valore $-3$ in 30 esiti.
:::

::: pitfall pit:rvr-value (Un valore non è un esito)
Pia dice: «La somma di due dadi ha 11 valori, da 2 a 12, quindi $P(S = 7) = \frac{1}{11}$.» Gli 11 valori non sono equiprobabili. Il valore 7 viene da 6 dei 36 esiti equiprobabili, e il valore 2 solo da $(1, 1)$. Quindi $P(S = 7) = \frac{6}{36} = \frac{1}{6}$ e $P(S = 2) = \frac{1}{36}$. Per trovare $P(X = x)$, torna agli esiti e somma le probabilità di quelli che danno il valore $x$.
:::

::: check chk:rvr-numbers
1. Si lanciano due dadi, e $D$ è la differenza dei due numeri, il maggiore meno il minore. Trova $D(2, 5)$, $D(4, 4)$ e $D(6, 1)$. Scrivi l'evento $D = 4$ come insieme di esiti.
2. Si lanciano tre monete, e $X$ è il numero di teste meno il numero di croci. Quali valori può assumere $X$? Trova $P(X = 1)$.
3. Un sacchetto ha 3 palline rosse e 2 palline blu. Si estraggono due palline senza reinserimento. Sia $X$ il numero di palline rosse estratte. Elenca gli esiti come coppie ordinate di palline e trova $P(X = 1)$.
4. Nell'@ex:rvr-game, scrivi $G$ come $aW + b$, e trova $P(G > 0)$.
:::
