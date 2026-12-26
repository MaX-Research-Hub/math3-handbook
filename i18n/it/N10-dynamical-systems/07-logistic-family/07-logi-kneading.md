---
title: Successioni di kneading
source: content/N10-dynamical-systems/07-logistic-family/07-logi-kneading.md
source_hash: "384ffd2e"
translator: agent
reviewed_by: ""
---

I cicli superstabili della @sec:logi-feigenbaum, e i periodi che appaiono al crescere di $\mu$, dipendono dall'ordine dei punti lungo l'intervallo e da poco altro. Questa sezione registra quest'ordine con parole di tre lettere. L'idea risale a Metropolis, Stein e Stein [@metropolis1973], che scoprirono che i cicli superstabili di molte famiglie appaiono nello stesso ordine. Milnor e Thurston ne fecero una teoria [@milnor1988].

## Applicazioni unimodali e itinerari

::: definition def:logi-unimodal (Applicazione unimodale)
Un'applicazione continua $f \colon [0, 1] \to [0, 1]$ è un'**applicazione unimodale** se $f(0) = f(1) = 0$ ed esiste un punto $c \in (0, 1)$ tale che $f$ è strettamente crescente su $[0, c]$ e strettamente decrescente su $[c, 1]$. Il punto $c$ è il suo *punto di piega*.
:::

Per $0 < \mu \le 4$ l'applicazione logistica $f_\mu$ è unimodale con $c = \frac12$. Lo è anche l'applicazione a tenda della @prop:orb-tent-logistic, così come $\mu \sin(\pi x)$ per $0 < \mu \le 1$. Un'applicazione unimodale piega l'intervallo una volta: manda $[0, c]$ e $[c, 1]$ sulla stessa immagine $[0, f(c)]$, con la seconda invertita.

L'*itinerario* di un punto $x$ è la successione $A(x) = A_0 A_1 A_2 \ldots$ con
$$ A_k = \begin{cases} L & \text{se } f^k(x) < c , \\ C & \text{se } f^k(x) = c , \\ R & \text{se } f^k(x) > c . \end{cases} $$ {#eq:logi-itinerary}
Se $f^k(x) = c$, l'itinerario si ferma alla lettera $C$, poiché l'orbita di $c$ ha un nome suo.

::: definition def:logi-kneading (Successione di kneading)
La **successione di kneading** $K(f)$ di un'applicazione unimodale $f$ è l'itinerario $A(f(c))$ del valore critico $f(c)$.
:::

Per esempio, per $\mu = s_1 = 1 + \sqrt5$ l'orbita di $\frac12$ è un $2$-ciclo, $f(\frac12) > \frac12$ e $f^2(\frac12) = \frac12$, quindi $K(f_{s_1}) = RC$. Per $\mu = 4$ l'orbita di $\frac12$ è $\frac12, 1, 0, 0, \ldots$, quindi $K(f_4) = RLLL\ldots$. Un parametro superstabile di periodo $m$ ha una successione di kneading di $m$ lettere che termina con $C$.

## L'ordine degli itinerari

Il ramo $R$ inverte l'ordine dei punti, e gli itinerari sono ordinati in modo da tenerne conto. Ordiniamo le lettere per $L < C < R$.

::: definition def:logi-parity-order (Ordine lessicografico con parità)
Siano $A \ne B$ due itinerari e sia $k$ il primo indice con $A_k \ne B_k$. Allora $A \prec B$ se la parte comune $A_0 \ldots A_{k-1}$ contiene un numero pari di lettere $R$ e $A_k < B_k$, oppure se ne contiene un numero dispari e $A_k > B_k$.
:::

Per esempio, $RLR\ldots \prec RLL\ldots$: la parte comune $RL$ contiene una lettera $R$, quindi la terza lettera maggiore dà la parola minore.

::: proposition prop:logi-itinerary-order (Gli itinerari sono monotoni)
Sia $f$ unimodale e sia $x < y$. Allora $A(x) \preceq A(y)$.
:::

::: proof
Se $A(x) = A(y)$ non c'è niente da dimostrare. Altrimenti sia $k$ il primo indice con $A_k(x) \ne A_k(y)$. Dimostriamo per induzione su $i \le k$ che $f^i$ è strettamente monotona su $[x, y]$, crescente se e solo se $A_0 \ldots A_{i-1}$ ha un numero pari di lettere $R$. Per $i = 0$ la tesi vale. Sia $i < k$. Poiché $f^i$ è strettamente monotona, $f^i(x) \ne f^i(y)$, quindi la lettera comune $A_i$ non è $C$. Così $f^i(x)$ e $f^i(y)$ stanno dalla stessa parte di $c$, e lo stesso vale per l'intervallo che li congiunge, cioè $f^i([x, y])$. Da quella parte $f$ è strettamente crescente per la lettera $L$ e strettamente decrescente per $R$, e questo dà la tesi per $i + 1$.

Ora supponi che la parte comune abbia un numero pari di lettere $R$. Allora $f^k(x) < f^k(y)$, quindi $A_k(x) \le A_k(y)$ e, poiché le lettere differiscono, $A_k(x) < A_k(y)$. Questo significa $A(x) \prec A(y)$. Se il numero è dispari, $f^k(x) > f^k(y)$ e $A_k(x) > A_k(y)$, e di nuovo $A(x) \prec A(y)$.
:::

Ogni punto $y$ dell'intervallo soddisfa $f(y) \le f(c)$, quindi $A(f(y)) \preceq K(f)$ per la proposizione. L'itinerario $A(f^k(y))$ è $A(y)$ con le prime $k$ lettere eliminate. Così ogni itinerario, con almeno una lettera rimossa, è al più $K(f)$. La successione di kneading è il più grande itinerario che l'applicazione permette dopo un passo, e vincola tutti gli altri. Nella teoria di Milnor e Thurston la successione di kneading determina gran parte della combinatoria dell'applicazione [@milnor1988].

## Il kneading nella famiglia logistica

La @fig:logi-kneading mostra le prime dodici lettere di $K(f_\mu)$ per $2.9 \le \mu \le 4$. Una lettera può cambiare solo dove $f_\mu^k(\frac12) = \frac12$, cioè in un parametro superstabile, poiché $f_\mu^k(\frac12)$ dipende in modo continuo da $\mu$.

::: figure fig:logi-kneading {fig=n10-logi-kneading panels=1 width=1.0}
La successione di kneading di $f_\mu$ per $2.9 \le \mu \le 4$. La riga $k$, contata dall'alto, mostra da quale parte di $\frac12$ sta $f_\mu^k(\frac12)$: $R$ in colore, $L$ in chiaro. Sono segnati i parametri superstabili $s_1$, $s_2$, $s_3$ della cascata e il parametro superstabile di periodo tre. La prima riga è $R$ ovunque, poiché $f_\mu(\frac12) = \frac{\mu}{4} > \frac12$ per $\mu > 2$.
:::

::: theorem thm:logi-monotone-kneading (Monotonia del kneading)
Al crescere di $\mu$ da $2$ a $4$, la successione di kneading $K(f_\mu)$ non decresce nell'ordine della @def:logi-parity-order. L'insieme dei periodi di $f_\mu$ può solo crescere con $\mu$.
:::

Il teorema è dovuto a Milnor e Thurston [@milnor1988]. La loro dimostrazione usa l'analisi complessa e noi non la riportiamo. L'enunciato non vale per alcune altre famiglie unimodali, in cui i cicli possono apparire e poi scomparire di nuovo.

Insieme al @thm:logi-sharkovskii, il teorema ordina la prima comparsa di ciascun periodo. L'insieme dei periodi di $f_\mu$ è una coda dell'ordine di Sharkovskii, e la coda cresce con $\mu$. Così appaiono prima i periodi $1, 2, 4, 8, \ldots$, nella cascata. Vengono poi i periodi $2^a m$ con $a \ge 1$ e $m \ge 3$ dispari, prima quelli con la potenza $2^a$ più grande, e per ultimi i periodi dispari, dal più grande al più piccolo. Il periodo $3$ appare per ultimo, a $\mu = 1 + \sqrt8$.

Le parole superstabili della cascata seguono una regola. Scrivi la successione di kneading in $s_n$ come $W_n C$, così $W_1 = R$, $W_2 = RLR$ e $W_3 = RLRRRLR$. Allora
$$ W_{n+1} = W_n \, x \, W_n , $$ {#eq:logi-doubling-word}
dove la lettera $x \in \{ L, R \}$ è scelta in modo che $W_n x$ contenga un numero dispari di lettere $R$. Per $W_1 = R$ la lettera è $x = L$, e per $W_2 = RLR$ è $x = R$. La parola in $s_4$ è $RLRRRLRLRLRRRLRC$, e il programma dell'@alg:logi-superstable lo conferma. Il ciclo superstabile di periodo $3$, a $\mu = 3.8319$, ha la parola $RLC$. La stessa regola, partendo da $W = RL$, dà $RLLRLC$, la parola del ciclo superstabile di periodo $6$ nella finestra di periodo tre, a $\mu = 3.8446$.

La successione di kneading porta anche oltre $\mu = 4$. Per $\mu > 4$ l'applicazione manda un intervallo centrale fuori da $[0, 1]$, i punti che restano formano un insieme di Cantor, e ogni successione di $L$ e $R$ è l'itinerario di uno e un solo punto. Il Capitolo 8 studia applicazioni di questo tipo con lo shift sulle successioni.

::: check chk:logi-kneading
1. Quale è maggiore nell'ordine della @def:logi-parity-order, $RRL\ldots$ oppure $RRR\ldots$? E $RLLR\ldots$ oppure $RLLL\ldots$?
2. Dimostra che $K(f_\mu) = RRR\ldots$ per $2 < \mu \le 3$.
3. Usa l'@eq:logi-doubling-word per trovare $W_4$ da $W_3$.
:::
