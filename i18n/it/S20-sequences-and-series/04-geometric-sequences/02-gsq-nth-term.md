---
title: "L'n-esimo termine"
source: content/S20-sequences-and-series/04-geometric-sequences/02-gsq-nth-term.md
source_hash: "4f3a2715"
translator: agent
reviewed_by: ""
---

Per passare dal primo termine all'$n$-esimo termine di una progressione geometrica compiamo $n - 1$ passi, e ogni passo moltiplica per $r$. Si ottiene così una formula per ogni termine.

::: theorem thm:gsq-nth (L'n-esimo termine)
La progressione geometrica con primo termine $a_1$ e ragione $r$ ha l'$n$-esimo termine
$$ a_n = a_1 r^{n-1} \quad \text{per ogni } n \ge 1. $$
Più in generale, $a_n = a_m r^{n-m}$ per ogni $m, n \ge 1$.
:::

::: proof
Per $n = 1$ la formula dice $a_1 = a_1 r^0$, che è vero. Se la formula vale per un certo $n$, allora $a_{n+1} = r a_n = r \cdot a_1 r^{n-1} = a_1 r^n$, che è la formula per $n + 1$. Quindi vale per ogni $n$: nel Capitolo 8 questa si chiama dimostrazione per induzione. Per la seconda formula, $a_m r^{n-m} = a_1 r^{m-1} r^{n-m} = a_1 r^{n-1} = a_n$ per le proprietà delle potenze, anche quando $n < m$.
:::

La formula è la regola $Q_n = a b^n$ di S18 (@prop:dbl-formula), con una variante: contiamo i termini a partire da 1, quindi il primo termine ha esponente 0. La @fig:gsq-steps mostra il conteggio dei fattori.

::: figure fig:gsq-steps {fig=s20-gsq-steps width=0.9}
Da $a_1$ a $a_5$ ci sono 4 frecce, ciascuna «per $r$». Quindi $a_5 = a_1 r^4$, e in generale $a_n = a_1 r^{n-1}$.
:::

::: example ex:gsq-terms (Termini dalla formula)
Trova $a_8$ per ciascuna successione. (a) $5, 15, 45, \dots$ (b) $64, -32, 16, \dots$

(a) $a_1 = 5$ e $r = 3$, quindi $a_8 = 5 \cdot 3^7 = 10\,935$.

(b) $a_1 = 64$ e $r = -\frac12$, quindi $a_8 = 64 \cdot \left(-\frac12\right)^7 = -\frac{64}{128} = -\frac12$.
:::

## Una successione da due termini

Due termini fissano una progressione aritmetica. Per una progressione geometrica la risposta dipende dalla distanza tra i due termini.

::: proposition prop:gsq-two-terms (Due termini)
Sia $m < n$, e siano $p \ne 0$ e $q \ne 0$ dei numeri. Una progressione geometrica con $a_m = p$ e $a_n = q$ ha una ragione $r$ con $r^{n-m} = \frac{q}{p}$. Se $n - m$ è dispari, esiste esattamente una progressione di questo tipo. Se $n - m$ è pari, ce ne sono due quando $\frac{q}{p} > 0$, con ragioni $r$ e $-r$, e nessuna quando $\frac{q}{p} < 0$.
:::

::: proof
Per il @thm:gsq-nth, $q = a_n = a_m r^{n-m} = p r^{n-m}$, quindi $r^{n-m} = \frac{q}{p}$. Ogni ragione $r$ che risolve questa equazione dà una successione: il suo primo termine è $a_1 = \frac{p}{r^{m-1}}$, e poi $a_m = p$ e $a_n = p r^{n-m} = q$. Per un esponente dispari $k = n - m$, la funzione $r \mapsto r^k$ è crescente e assume ogni valore reale una sola volta, quindi l'equazione ha esattamente una soluzione. Per un esponente pari, $r^k \ge 0$, e $r^k = (-r)^k$. Quindi non c'è soluzione quando $\frac{q}{p} < 0$, e ci sono due soluzioni $\pm \sqrt[k]{q/p}$ quando $\frac{q}{p} > 0$.
:::

::: example ex:gsq-two-odd (Una distanza dispari)
Una progressione geometrica ha $a_2 = 12$ e $a_5 = -96$. Trova $a_1$ e $r$.

La distanza è $5 - 2 = 3$, quindi $r^3 = \frac{-96}{12} = -8$ e $r = -2$. Allora $a_1 = \frac{12}{-2} = -6$. La successione è $-6, 12, -24, 48, -96, \dots$.
:::

::: example ex:gsq-two-even (Una distanza pari)
Una progressione geometrica ha $a_3 = 18$ e $a_7 = 1458$. Trova la successione.

La distanza è 4, quindi $r^4 = \frac{1458}{18} = 81$, e $r = 3$ oppure $r = -3$. In entrambi i casi $a_1 = \frac{18}{r^2} = 2$. Le due successioni sono $2, 6, 18, 54, 162, \dots$ e $2, -6, 18, -54, 162, \dots$. La @fig:gsq-two-answers mostra entrambe.
:::

::: figure fig:gsq-two-answers {fig=s20-gsq-two-answers width=0.6}
Le due successioni dell'@ex:gsq-two-even, da $n = 1$ a 4. Punti pieni: $r = 3$. Punti vuoti: $r = -3$. Coincidono in $n = 1$ e $n = 3$, e hanno segni opposti in $n = 2$ e $n = 4$.
:::

## Un numero è un termine?

Un numero $x$ è un termine della successione quando $a_1 r^{n-1} = x$ per un numero intero $n \ge 1$.

::: example ex:gsq-is-term (È un termine?)
1536 e 1000 sono termini di $3, 6, 12, 24, \dots$?

Qui $a_n = 3 \cdot 2^{n-1}$. Da $3 \cdot 2^{n-1} = 1536$ si ricava $2^{n-1} = 512 = 2^9$, quindi $n = 10$, e 1536 è il 10º termine. Da $3 \cdot 2^{n-1} = 1000$ si ricava $2^{n-1} = \frac{1000}{3}$, che non è un numero intero. Una potenza $2^k$ con $k \ge 0$ è un numero intero, quindi 1000 non è un termine.
:::

## Il primo termine oltre una soglia

Un [[logarithm|logaritmo]] trova un esponente, quindi ci dice quando i termini di una progressione geometrica superano per la prima volta una soglia.

::: example ex:gsq-million (Oltre un milione)
Qual è il primo termine di $3, 6, 12, \dots$ che supera un milione?

Serve $3 \cdot 2^{n-1} > 10^6$, cioè $2^{n-1} > \frac{10^6}{3}$. Il logaritmo in base 10 è crescente, quindi la disuguaglianza mantiene il suo verso: $(n - 1) \log 2 > 6 - \log 3$. Dividiamo per $\log 2 > 0$: $n - 1 > \frac{6 - \log 3}{\log 2} \approx 18.35$. Il primo numero intero $n$ con $n > 19.35$ è $n = 20$. Verifica: $a_{19} = 3 \cdot 2^{18} = 786\,432$ e $a_{20} = 1\,572\,864$.
:::

Anche per la palla che rimbalza si trova così quando scende sotto 1 cm, ma con un'attenzione in più.

::: example ex:gsq-ball-cm (Sotto 1 cm)
Dopo quale rimbalzo la palla sale meno di 1 cm?

Dopo il rimbalzo $k$ la palla sale di $h_k = 2 \cdot 0.75^k$ m. Serve $2 \cdot 0.75^k < 0.01$, cioè $0.75^k < 0.005$. Prendiamo i logaritmi: $k \log 0.75 < \log 0.005$. Ora $\log 0.75 \approx -0.1249$ è negativo. Dividendo per un numero negativo la disequazione cambia verso: $k > \frac{\log 0.005}{\log 0.75} \approx 18.42$. Quindi il primo è il rimbalzo 19. Verifica: $h_{18} \approx 0.0113$ m e $h_{19} \approx 0.0085$ m.
:::

::: pitfall pit:gsq-log-sign (Il logaritmo di una ragione minore di 1)
Per $0 < r < 1$, $\log r$ è negativo, quindi dividendo per $\log r$ la disequazione cambia verso. Se te lo dimentichi, nell'esempio precedente ottieni $k < 18.42$, come se fossero bassi i primi rimbalzi.
:::

## I logaritmi trasformano i fattori in passi

Il logaritmo trasforma i prodotti in somme. Quindi trasforma una progressione geometrica in una progressione aritmetica.

::: proposition prop:gsq-log (I logaritmi di una progressione geometrica)
Sia $a_n$ una progressione geometrica a termini positivi e di ragione $r$. Allora $\log a_n$ è una progressione aritmetica di ragione $\log r$. Viceversa, se $b_n$ è una progressione aritmetica di ragione $d$, allora $10^{b_n}$ è una progressione geometrica di ragione $10^d$.
:::

::: proof
I termini sono positivi, quindi i logaritmi esistono, e $\log a_{n+1} - \log a_n = \log \frac{a_{n+1}}{a_n} = \log r$ per ogni $n$. Viceversa, $\frac{10^{b_{n+1}}}{10^{b_n}} = 10^{b_{n+1} - b_n} = 10^d$ per ogni $n$, e nessuna potenza di 10 è 0.
:::

La @fig:gsq-log-line lo mostra per $a_n = 3 \cdot 2^{n-1}$. I punti $(n, \log a_n)$ stanno su una retta di pendenza $\log 2 \approx 0.301$, come si è trovato nel Capitolo 2 per ogni progressione aritmetica.

::: figure fig:gsq-log-line {fig=s20-gsq-log-line width=0.65}
I punti $(n, \log a_n)$ per $a_n = 3 \cdot 2^{n-1}$ e $n = 1$ a 20. Si trovano su una retta di pendenza $\log 2 \approx 0.301$, che attraversa il livello $\log 10^6 = 6$ tra $n = 19$ e $n = 20$.
:::

::: check chk:gsq-nth-term
1. Trova $a_6$ per la progressione geometrica $\frac{1}{4}, \frac12, 1, \dots$.
2. Una progressione geometrica ha $a_4 = 40$ e $a_6 = 10$. Trova le possibili ragioni e i corrispondenti primi termini.
3. Una progressione geometrica ha $a_1 = 5$ e $a_3 = -20$. Perché non può esistere?
4. Qual è il primo termine di $1, 1.1, 1.21, \dots$ che supera 100?
:::
