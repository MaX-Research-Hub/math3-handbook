---
title: Ricorrenze non lineari
source: content/D1-discrete-mathematics/06-recurrence-relations/06-nonlinear.md
source_hash: "42ead142"
translator: agent
reviewed_by: ""
---

Molte ricorrenze che nascono nei conteggi e nello studio degli algoritmi non sono lineari a coefficienti costanti. Per queste non esiste un metodo generale. Questa sezione mostra tre idee che spesso aiutano: cambiare la successione in modo che la regola diventi lineare, cambiare l'indice e non fidarsi di una congettura basata sui primi termini.

## Un cambio di successione

::: example ex:rec-squaring (Elevamento a quadrato)
Sia $a_0 = 2$ e $a_{n+1} = a_n^2$. I termini sono $2, 4, 16, 256, 65536, \dots$ e crescono molto più in fretta di qualsiasi potenza $r^n$. Poni $b_n = \log_2 a_n$. Allora $b_{n+1} = 2 b_n$ e $b_0 = 1$, quindi $b_n = 2^n$ e $a_n = 2^{2^n}$.
:::

::: example ex:rec-reciprocal (Un reciproco)
Sia $a_0 = 1$ e $a_{n+1} = \frac{a_n}{1 + a_n}$. I termini sono $1, \frac12, \frac13, \frac14, \dots$, il che suggerisce una formula. La sostituzione $b_n = 1/a_n$ la dimostra: $b_{n+1} = \frac{1 + a_n}{a_n} = b_n + 1$, quindi $b_n = n + 1$ e $a_n = \frac{1}{n+1}$. I termini non sono mai nulli, poiché ogni $a_n$ è positivo per induzione, quindi $b_n$ è definito.
:::

In entrambi gli esempi una funzione dei termini soddisfa una regola lineare. Trovare una funzione di questo tipo è questione di esperienza. L'@exr:rec-squaring-lucas fornisce un terzo esempio, in cui il cambio giusto usa il rapporto aureo.

## Un cambio di indice

Alcuni algoritmi risolvono un problema di dimensione $n$ risolvendo due problemi di dimensione $n/2$ e combinando le risposte. L'ordinamento per fusione è un esempio: ordina ciascuna metà di una lista e fondi le due metà ordinate in al più $n$ passi. Se $M(n)$ è il numero di passi per una lista di $n$ elementi, allora
$$ M(n) = 2 M(n/2) + n , \qquad M(1) = 0 , $$
per $n$ potenza di 2. Questa non è una ricorrenza nel senso del presente capitolo, poiché $M(n)$ dipende da $M(n/2)$ e non da $M(n - 1)$.

::: example ex:rec-merge (Divide et impera)
Poni $n = 2^j$ e $m_j = M(2^j)$. Allora $m_j = 2 m_{j-1} + 2^j$ e $m_0 = 0$, una regola lineare in $j$. Il termine aggiuntivo $2^j$ ha $s = 2$, una radice di $x - 2$ con moltiplicità 1, quindi la @prop:rec-particular dice di provare con $c j 2^j$. La regola richiede $c j 2^j = 2c(j - 1) 2^{j-1} + 2^j$, quindi $c = 1$. Allora $m_j = (b + j) 2^j$ e $m_0 = 0$ dà $b = 0$. Perciò
$$ M(n) = n \log_2 n \qquad \text{per } n = 1, 2, 4, 8, \dots $$
:::

La regola generale $T(n) = a T(n/b) + f(n)$ di questi algoritmi, e la sua soluzione per ogni $n$ e non solo per potenze di $b$, è l'oggetto del Capitolo 16.

## Regole con molti termini

Le regole viste finora risalgono di un numero fisso di posti. Alcune regole usano tutti i termini precedenti. I numeri di Catalan del Capitolo 7 soddisfano
$$ C_0 = 1 , \qquad C_{n+1} = C_0 C_n + C_1 C_{n-1} + \dots + C_n C_0 , $$
una somma di prodotti. I primi termini sono $1, 1, 2, 5, 14, 42$. Nessun cambio di successione rende lineare questa regola, ma una funzione generatrice la risolve, e il Capitolo 7 trova $C_n = \frac{1}{n+1} \binom{2n}{n}$. Anche le ricorrenze con coefficienti dipendenti da $n$, come $D_n = (n - 1)(D_{n-1} + D_{n-2})$ per le dismutazioni del Capitolo 5, richiedono altri strumenti, e il Capitolo 7 le tratta con una funzione generatrice esponenziale.

## Congetture

Per risolvere una ricorrenza per congettura, calcoliamo i primi termini, indoviniamo una formula e la dimostriamo per induzione. La dimostrazione non è facoltativa, come mostra l'esempio seguente.

::: pitfall pit:rec-guess
Poni $n$ punti su una circonferenza, unisci ciascuno di essi a tutti gli altri con una corda e scegli i punti in modo che non ci siano tre corde passanti per uno stesso punto interno. In quante regioni le corde dividono il disco? Per $n = 1, 2, 3, 4, 5$ i conteggi sono $1, 2, 4, 8, 16$, e la congettura $2^{n-1}$ è allettante. Ma per $n = 6$ ci sono 31 regioni. Il conteggio corretto è $1 + \binom{n}{2} + \binom{n}{4}$, che coincide con $2^{n-1}$ solo per $n \le 5$. Pochi termini non dimostrano mai una formula. La dimostra una ricorrenza, oppure un conteggio che spieghi ogni termine.
:::

::: check chk:rec-nonlinear
1. Risolvi $a_{n+1} = a_n^3$ con $a_0 = 2$.
2. Usa la sostituzione $b_n = 1/a_n$ per risolvere $a_{n+1} = \frac{a_n}{1 + 2a_n}$ con $a_0 = 1$.
3. Risolvi $M(n) = 2M(n/2) + 1$ con $M(1) = 0$, per $n$ potenza di 2.
:::
