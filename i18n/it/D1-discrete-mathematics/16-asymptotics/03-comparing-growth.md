---
title: Confronto tra tassi di crescita
source: content/D1-discrete-mathematics/16-asymptotics/03-comparing-growth.md
source_hash: "3f1b5aed"
translator: agent
reviewed_by: ""
---

I tempi di esecuzione degli algoritmi sono costruiti con pochi tipi di funzioni: logaritmi, potenze, esponenziali e fattoriali. Questa sezione li mette in ordine. La tabella mostra che cosa significa l'ordine in pratica, su una macchina che esegue $10^9$ passi al secondo.

| passi | $n = 10$ | $n = 100$ | $n = 1000$ | $n = 10^6$ |
|:--|--:|--:|--:|--:|
| $\log_2 n$ | 3 ns | 7 ns | 10 ns | 20 ns |
| $n$ | 10 ns | 100 ns | 1 µs | 1 ms |
| $n \log_2 n$ | 33 ns | 664 ns | 10 µs | 20 ms |
| $n^2$ | 100 ns | 10 µs | 1 ms | 17 minuti |
| $n^3$ | 1 µs | 1 ms | 1 s | 32 anni |
| $2^n$ | 1 µs | $4 \cdot 10^{13}$ anni | $3 \cdot 10^{284}$ anni | molto di più |

Qui ns è un nanosecondo, $10^{-9}$ secondi, e µs è un microsecondo, $10^{-6}$ secondi. Una macchina più veloce divide ogni voce per una costante. Non cambia il quadro: un algoritmo con $2^n$ passi è inutile per $n = 100$ su qualsiasi macchina.

## Più lento e più veloce

Per dire che una funzione cresce molto più velocemente di un'altra, usiamo una nozione di limite. Una successione $u(n)$ *tende a 0*, che si scrive $u(n) \to 0$, se per ogni numero reale $\delta > 0$ esiste un $n_0$ tale che $|u(n)| < \delta$ per ogni $n \ge n_0$. Diciamo che $g$ cresce più velocemente di $f$ se $f(n)/g(n) \to 0$, con $g(n) \ne 0$ per $n$ abbastanza grande.

Se $g$ cresce più velocemente di $f$, allora $f(n) = O(g(n))$: prendi $\delta = 1$, quindi $|f(n)| < |g(n)|$ per $n$ abbastanza grande. Ma $g(n)$ non è $O(f(n))$. Infatti se $|g(n)| \le C |f(n)|$ per $n \ge n_1$, allora $|f(n)/g(n)| \ge 1/C$ per quei $n$, e questo contraddice $f(n)/g(n) \to 0$ con $\delta = 1/C$.

::: proposition prop:growth-hierarchy (L'ordine di crescita)
Sia $k \ge 1$ un intero e $c > 1$ un numero reale. Allora

1. $n^k / c^n \to 0$: ogni esponenziale cresce più velocemente di ogni potenza;
2. $c^n / n! \to 0$ e $n! / n^n \to 0$;
3. $(\log_2 n)^k / n \to 0$: ogni potenza del logaritmo cresce più lentamente di $n$.

Quindi nell'elenco
$$ \log_2 n, \quad n, \quad n \log_2 n, \quad n^2, \quad n^3, \quad 2^n, \quad 3^n, \quad n!, \quad n^n $$
ogni funzione cresce più velocemente della precedente.
:::

::: proof
Lasciamo la dimostrazione all'@exr:asy-growth-proof.
:::

::: lean prop:growth-hierarchy
:::

Il metodo dell'@exr:asy-growth-proof mostra anche che $(\log_2 n)^k / n^{\varepsilon} \to 0$ per ogni reale $\varepsilon > 0$: nella parte 3, usa $c = 2^{\varepsilon}$ nella parte 1. Qui servono le potenze con esponente reale, che N1 definisce. Le curve della @fig:growth-curves mostrano alcune di queste funzioni per $n$ piccolo. Per $n$ piccolo l'ordine può essere diverso, come mostra $2^3 < 3^2$, e la proposizione riguarda solo $n$ grande.

## Logaritmi

I logaritmi in basi diverse differiscono per un fattore costante: $\log_a n = \log_b n / \log_b a$. Quindi $\log_a n = \Theta(\log_b n)$ per tutte le basi $a, b > 1$, e scriviamo $O(\log n)$ senza specificare la base. Dentro un esponente la base conta: $2^{\log_2 n} = n$, mentre $2^{\log_4 n} = \sqrt{n}$.

Il logaritmo naturale $\ln$ è il logaritmo in base $e \approx 2.718$. Di questo logaritmo usiamo due fatti dell'analisi: $\ln$ è crescente e
$$ 1 - \frac{1}{y} \le \ln y \le y - 1 \qquad \text{per ogni } y > 0 . $$ {#eq:asy-ln-bounds}

::: proposition prop:harmonic-log (Numeri armonici)
Per ogni $n \ge 1$, il numero armonico $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ soddisfa
$$ \ln(n + 1) \le H_n \le 1 + \ln n . $$
Quindi $H_n = \Theta(\log n)$, e $H_n = \ln n + O(1)$.
:::

::: proof
Sia $k \ge 1$ e $y = (k+1)/k$. Allora $y - 1 = 1/k$ e $1 - 1/y = 1/(k+1)$, quindi l'@eq:asy-ln-bounds dà
$$ \frac{1}{k+1} \le \ln(k+1) - \ln k \le \frac{1}{k} . $$
Somma le disuguaglianze di destra per $k = 1, \dots, n$. Le differenze di logaritmi si cancellano a catena e resta $\ln(n+1) - \ln 1 = \ln(n+1)$, quindi $\ln(n+1) \le H_n$. Somma le disuguaglianze di sinistra per $k = 1, \dots, n - 1$. Si ottiene $H_n - 1 \le \ln n$.
:::

::: lean prop:harmonic-log
:::

Ad esempio, $H_{10^6}$ è compreso tra $\ln(10^6 + 1) \approx 13.82$ e $1 + 13.82 = 14.82$; il suo valore è circa 14,39. Il Capitolo 15 ha trovato che il problema del collezionista di figurine richiede in media $n H_n$ scatole, quindi questo numero è $n \ln n + O(n)$. Una somma come $\sum_{k=1}^n 1/k$ appare anche quando un algoritmo esegue $n/k$ passi nel suo $k$-esimo giro: il totale è $n H_n = \Theta(n \log n)$.

## Fattoriali

Quanto velocemente cresce $n!$? La parte 2 della @prop:growth-hierarchy lo colloca tra gli esponenziali e $n^n$. Per gli algoritmi, il suo logaritmo conta di più, poiché la Sezione 7 mostra che l'ordinamento richiede circa $\log_2 n!$ confronti. Una stima dall'alto è facile: $n! \le n^n$, quindi $\log_2 n! \le n \log_2 n$. Una stima dal basso con la stessa crescita si ottiene dai fattori maggiori: i $\lceil n/2 \rceil$ fattori $n, n-1, \dots, n - \lceil n/2 \rceil + 1$ di $n!$ sono tutti almeno $n/2$. Quindi $n! \ge (n/2)^{n/2}$ per $n \ge 2$, e
$$ \tfrac{n}{2} \log_2 \tfrac{n}{2} \le \log_2 n! \le n \log_2 n . $$ {#eq:asy-log-factorial}
Poiché $\frac{n}{2} \log_2 \frac{n}{2} = \frac{n}{2} (\log_2 n - 1) \ge \frac{n}{4} \log_2 n$ per $n \ge 4$, questo dà $\log_2 n! = \Theta(n \log n)$.

L'analisi dà un risultato molto più preciso, la formula di Stirling [@stirling1730]: $n! / \bigl( \sqrt{2 \pi n} \, (n/e)^n \bigr)$ tende a 1. Quindi $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$.

::: check chk:asy-growth
1. Metti in ordine di crescita: $n^2$, $\sqrt{n}$, $(1.01)^n$, $n^{100}$, $\log_2 n$, $n!$.
2. In base alla tabella, quanto può essere grande $n$ perché un algoritmo con $n^2$ passi termini in un secondo? Con $2^n$ passi?
3. Verifica la @prop:harmonic-log per $n = 1, 2, 3$. Usa $\ln 2 \approx 0.693$, $\ln 3 \approx 1.099$ e $\ln 4 \approx 1.386$.
:::
