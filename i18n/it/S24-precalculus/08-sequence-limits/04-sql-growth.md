---
title: "Crescere senza fine, e successioni crescenti"
source: content/S24-precalculus/08-sequence-limits/04-sql-growth.md
source_hash: "8abdd6e6"
translator: agent
reviewed_by: ""
---

Alcune successioni non hanno limite perché superano ogni valore, come i numeri che si ottengono premendo il tasto del quadrato a partire da 1.1. Eppure anche loro vanno da qualche parte, e possiamo dire dove. Poi confrontiamo la velocità con cui crescono, e dimostriamo il teorema che risolve il gioco della calcolatrice: una successione crescente che resta sotto un certo valore ha un limite.

## Tendere all'infinito

::: definition def:sql-infinity (Tendere all'infinito)
Una successione $a_n$ **tende all'infinito** se per ogni soglia $M$ esiste un numero intero $N$ tale che
$$ a_n > M \quad \text{per ogni } n \ge N. $$
Scriviamo $a_n \to \infty$ oppure $\lim_{n \to \infty} a_n = \infty$. Allo stesso modo, $a_n \to -\infty$ se per ogni $M$ i termini sono minori di $M$ da un certo indice in poi.
:::

Una successione che tende all'infinito è comunque divergente: $\infty$ non è un numero, e la definizione della @sec:sql-tends non le si applica. Il gioco è lo stesso di prima, con una soglia al posto di una fascia. Un giocatore indica una soglia $M$, alta quanto vuole, e l'altro deve rispondere con un $N$ a partire dal quale tutti i termini le stanno sopra.

::: example ex:sql-sqrt-infinity (Radici, potenze e logaritmi crescono senza fine)
Per $a_n = \sqrt n$ e una soglia $M > 0$, $\sqrt n > M$ esattamente quando $n > M^2$. Quindi $N = M^2 + 1$ va bene quando $M$ è intero, come nella @fig:sql-infinity. Per $a_n = \log_2 n$, $\log_2 n > M$ esattamente quando $n > 2^M$, quindi anche il logaritmo tende all'infinito, benché raggiunga $M = 30$ solo dopo un miliardo di termini. Per $b > 1$, il @thm:gsq-size di S20 dice che $b^n \to \infty$.
:::

::: figure fig:sql-infinity {fig=s24-sql-infinity width=0.9}
I termini $\sqrt{n}$ e la soglia $M = 5$. Ogni termine da $N = 26$ in poi è sopra la soglia. La soglia $M = 10$ richiede $N = 101$.
:::

::: proposition prop:sql-reciprocal (Grande e piccolo)
Sia $a_n > 0$ per ogni $n$. Allora $a_n \to \infty$ esattamente quando $\frac{1}{a_n} \to 0$.
:::

::: proof
Per $M > 0$ e $\varepsilon = \frac1M$, le disuguaglianze $a_n > M$ e $\frac{1}{a_n} < \varepsilon$ dicono la stessa cosa. Quindi un $N$ che funziona per una funziona anche per l'altra.
:::

::: pitfall pit:sql-unbounded (Essere illimitata non vuol dire tendere all'infinito)
La successione $0, 2, 0, 4, 0, 6, \dots$, con $a_n = n$ per $n$ pari e $a_n = 0$ per $n$ dispari, non è limitata. Ma non tende all'infinito, poiché torna continuamente a 0. La definizione richiede che tutti i termini da un certo indice in poi siano sopra la soglia, non solo alcuni.
:::

## La scala di crescita

Le successioni $\log_2 n$, $n^2$, $2^n$ e $n!$ tendono tutte all'infinito, ma a velocità diverse. Per $n = 20$ valgono circa 4.3, 400, un milione e $2.4 \cdot 10^{18}$. Diciamo che $b_n$ *cresce più rapidamente di* $a_n$ quando $\frac{a_n}{b_n} \to 0$. Per dimostrare enunciati di questo tipo usiamo il quoziente tra due termini consecutivi.

::: proposition prop:sql-ratio (Il criterio del rapporto per le successioni)
Sia $a_n > 0$ per ogni $n$, e supponiamo che $\frac{a_{n+1}}{a_n} \to \rho$ con $\rho < 1$. Allora $a_n \to 0$.
:::

::: proof
Sia $q = \frac{1 + \rho}{2}$, così che $\rho < q < 1$. Con la tolleranza $q - \rho$, esiste un $m$ tale che $\frac{a_{n+1}}{a_n} < q$ per ogni $n \ge m$. Allora $a_{m+1} < q\,a_m$, $a_{m+2} < q^2 a_m$, e per induzione $0 < a_n < a_m q^{n-m}$ per $n > m$. Il secondo membro è una costante per $q^n$, che tende a 0. Il teorema del confronto @thm:sql-squeeze dà $a_n \to 0$.
:::

Il criterio confronta la successione con una successione geometrica. Non dice nulla quando $\rho = 1$: i rapporti di $\frac1n$ e di $1$ tendono entrambi a 1, e solo la prima tende a 0.

::: proposition prop:sql-ladder (La scala di crescita)
Sia $k \ge 1$ un numero intero e $b > 1$. Allora
$$ \frac{\log_2 n}{n} \to 0, \qquad \frac{n^k}{b^n} \to 0, \qquad \frac{b^n}{n!} \to 0, \qquad \frac{n!}{n^n} \to 0. $$
Quindi, tra $\log_2 n$, $n^k$, $b^n$, $n!$ e $n^n$, ciascuna cresce più rapidamente della precedente.
:::

::: proof
Per $a_n = \frac{n^k}{b^n}$ il rapporto è $\frac{a_{n+1}}{a_n} = \frac{1}{b}\left(1 + \frac1n\right)^k$. Per le regole, $\left(1 + \frac1n\right)^k \to 1$, quindi il rapporto tende a $\frac1b < 1$, e la @prop:sql-ratio si applica.

Per $a_n = \frac{b^n}{n!}$ il rapporto è $\frac{b}{n + 1}$, che tende a $0 < 1$.

Per $a_n = \frac{n!}{n^n}$ il rapporto è
$$ \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{\left(1 + \frac1n\right)^n} \le \frac12, $$
poiché $\left(1 + \frac1n\right)^n \ge 1 + n \cdot \frac1n = 2$ per la @prop:dbl-bernoulli. Quindi $a_{n+1} \le \frac12 a_n$, e $0 < a_n \le \left(\frac12\right)^{n-1} a_1$ tende a 0.

Per il logaritmo, sia $k$ il numero intero con $2^k \le n < 2^{k+1}$. Allora $k \le \log_2 n < k + 1$, quindi
$$ 0 \le \frac{\log_2 n}{n} < \frac{k + 1}{2^k} = 2 \cdot \frac{k + 1}{2^{k+1}}. $$
Per il secondo limite con $b = 2$, il secondo membro è minore di ogni $\varepsilon$ dato quando $k$ è abbastanza grande, diciamo $k \ge K$. Ogni $n \ge 2^K$ ha $k \ge K$, quindi $\frac{\log_2 n}{n} < \varepsilon$ per questi $n$.
:::

La @fig:sql-growth mostra la scala di crescita per $n \le 20$. L'ordine vale solo da un certo indice in poi: $n^{10}$ è maggiore di $2^n$ per ogni $n$ da 2 a 58, e $2^n$ la supera, per sempre, solo da $n = 59$. È di nuovo l'errore del @pit:sql-table. La successione $\frac{1000^n}{n!}$ di quell'esempio tende a 0 per il rapporto $\frac{1000}{n + 1}$, ma il suo rapporto scende sotto 1 solo da $n = 1000$.

::: figure fig:sql-growth {fig=s24-sql-growth width=0.9}
La scala di crescita su scala logaritmica, per $n = 1, \dots, 20$. Una successione geometrica come $2^n$ su questa scala sta su una retta. Le potenze di $n$ si piegano verso il basso, e $n!$ si piega verso l'alto.
:::

## Successioni crescenti e limitate

Per molte successioni non c'è una formula per il limite. Per queste ci serve un modo di dimostrare che un limite esiste senza dire qual è. Il teorema seguente è il più utile. Una successione è *crescente* se $a_n \le a_{n+1}$ per ogni $n$, come in S20, ed è *limitata superiormente* se esiste un numero $B$ con $a_n \le B$ per ogni $n$.

::: theorem thm:sql-monotone (Crescente e limitata)
Una successione crescente che è limitata superiormente ha un limite. Una successione decrescente che è limitata inferiormente ha un limite.
:::

::: proof
Sia $a_n$ crescente con $a_n \le B$ per ogni $n$. Costruiamo intervalli chiusi per bisezione, come nella @fig:sql-bisection. Partiamo da $[l_0, u_0] = [a_1, B]$. Ogni intervallo avrà due proprietà: almeno un termine è maggiore o uguale al suo estremo sinistro, e nessun termine è maggiore del suo estremo destro. Il primo intervallo le ha, grazie ad $a_1$ e a $B$.

Dato $[l_k, u_k]$, sia $m$ il suo punto medio. Se qualche termine è maggiore o uguale a $m$, prendiamo $[l_{k+1}, u_{k+1}] = [m, u_k]$. Altrimenti prendiamo $[l_k, m]$. In entrambi i casi il nuovo intervallo conserva le due proprietà. Ogni intervallo è contenuto nel precedente, e il $k$-esimo ha ampiezza $\frac{B - a_1}{2^k}$, che tende a 0. Per la completezza dei numeri reali (@rem:rexp-complete), esattamente un numero $L$ appartiene a tutti gli intervalli.

Dimostriamo che $a_n \to L$. Sia $\varepsilon > 0$, e scegliamo $k$ con $\frac{B - a_1}{2^k} < \varepsilon$. Almeno un termine $a_M$ è maggiore o uguale a $l_k$. Poiché la successione cresce, $a_n \ge a_M \ge l_k$ per ogni $n \ge M$, e $a_n \le u_k$ per la seconda proprietà. Quindi sia $a_n$ sia $L$ appartengono a $[l_k, u_k]$, e $|a_n - L| \le u_k - l_k < \varepsilon$ per $n \ge M$.

Se $a_n$ è decrescente e limitata inferiormente, allora $-a_n$ è crescente e limitata superiormente. Ha un limite, e per la parte 2 del @thm:sql-rules lo ha anche $a_n$.
:::

::: figure fig:sql-bisection {fig=s24-sql-bisection width=0.9}
La dimostrazione per $a_n = 2 - \frac1n$ con la limitazione superiore $B = 3$. Nessun termine raggiunge 2, quindi gli intervalli scelti sono $[1, 3]$, $[1, 2]$, $[1.5, 2]$, $[1.75, 2]$ e $[1.875, 2]$. Si stringono attorno al limite 2.
:::

Il teorema si appoggia alla completezza dei numeri reali, come aveva fatto S18. Nei numeri razionali non funziona: i termini della regola di Erone sono frazioni, decrescono da $x_1$ in poi, e restano sopra 1, ma nessuna frazione è il loro limite.

## Il gioco della calcolatrice, risolto

::: proposition prop:sql-cos (Il tasto del coseno)
Sia $x_0$ un numero reale qualsiasi e sia $x_{n+1} = \cos x_n$. Allora la successione tende all'unico numero $L$ tale che $\cos L = L$, e $L = 0.739\,085\ldots$
:::

::: proof
Per $a$ e $b$ in $[0, 1]$, la dimostrazione della @prop:sql-inside dà
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le \sin 1 \cdot |a - b|, $$
poiché $\frac{a + b}{2}$ appartiene a $[0, 1]$, dove il seno cresce ed è al massimo $\sin 1 = 0.841\ldots$ Inoltre il coseno decresce su $[0, 1]$ e porta questo intervallo in $[\cos 1, 1] = [0.540\ldots, 1]$.

Anzitutto sia $x_0 = 1$. Allora tutti i termini appartengono a $[0, 1]$. Poiché $x_2 = 0.857\ldots < x_0$, il coseno dà $x_3 > x_1$, e, applicandolo ancora, $x_4 < x_2$. Per induzione i termini di indice pari decrescono e quelli di indice dispari crescono. Per il @thm:sql-monotone gli uni hanno un limite $A$ e gli altri un limite $B$. Per la @prop:sql-inside, $B = \cos A$ e $A = \cos B$. Allora $|A - B| \le \sin 1 \cdot |A - B|$ con $\sin 1 < 1$, quindi $A = B$. Chiamiamo $L$ questo numero. Allora $\cos L = L$, e tutti i termini tendono a $L$.

Ora sia $x_0$ un numero qualsiasi. Allora $x_1$ appartiene a $[-1, 1]$ e $x_2 = \cos x_1$ appartiene a $[\cos 1, 1]$. Da $n = 2$ in poi, tutti i termini appartengono a $[0, 1]$, e
$$ |x_{n+1} - L| = |\cos x_n - \cos L| \le \sin 1 \cdot |x_n - L|. $$
Quindi $|x_n - L| \le (\sin 1)^{n-2}\,|x_2 - L|$, che tende a 0. Se inoltre $\cos L' = L'$, il valore iniziale $x_0 = L'$ dà la successione costante $L'$, che deve tendere a $L$, quindi $L' = L$.
:::

La dimostrazione spiega anche la velocità della calcolatrice. Vicino a $L$ ogni pressione moltiplica l'errore per circa $\sin L = 0.67$, quindi dieci pressioni aggiungono solo due cifre circa. La regola di Erone, dove le cifre raddoppiano, è molto più veloce.

::: check chk:sql-growth
1. Per $a_n = n^2 - 10n$, trova un $N$ tale che $a_n > 1000$ per ogni $n \ge N$.
2. Usa il criterio del rapporto per dimostrare che $\frac{n^3}{3^n} \to 0$.
3. Quale cresce più rapidamente, $n^{100}$ o $1.01^n$? Quale è maggiore per $n = 100$?
4. La successione $a_1 = 1$, $a_{n+1} = \sqrt{2 + a_n}$ cresce e resta sotto 2. Che cosa ne dice il @thm:sql-monotone, e qual è il limite?
:::
