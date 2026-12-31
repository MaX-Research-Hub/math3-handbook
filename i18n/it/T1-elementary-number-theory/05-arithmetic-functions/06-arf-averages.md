---
title: Somme di funzioni aritmetiche
source: content/T1-elementary-number-theory/05-arithmetic-functions/06-arf-averages.md
source_hash: "71a87cc9"
translator: agent
reviewed_by: ""
---

I valori di $\tau(n)$ fanno salti (@fig:arf-opening), ma le loro somme sono regolari. Questa sezione determina l'ordine di grandezza di
$$
D(x) = \sum_{n \leq x} \tau(n) \qquad \text{e} \qquad \Phi(x) = \sum_{n \leq x} \varphi(n)
$$
per $x$ reale con $x \geq 1$, con stime esplicite dell'errore. Le somme sono estese agli interi $n$ con $1 \leq n \leq x$. Gli strumenti sono un cambio dell'ordine di sommazione e un confronto con un integrale.

## Il problema dei divisori

La somma $D(x)$ conta le coppie $(d, e)$ di interi positivi con $de \leq x$: ogni $n \leq x$ contribuisce con le $\tau(n)$ coppie tali che $de = n$. Sono i punti a coordinate intere sull'iperbole $de = x$ o al di sotto di essa. Contali per colonne. Per un $d \leq x$ fissato, i valori possibili di $e$ sono $1, \dots, \lfloor x/d \rfloor$. Quindi
$$
D(x) = \sum_{d \leq x} \Big\lfloor \frac{x}{d} \Big\rfloor .
$$
Ora $\lfloor x/d \rfloor$ è $x/d$ meno un numero in $[0, 1)$, quindi $D(x)$ è vicino a $x$ volte la somma armonica $H(x) = \sum_{n \leq x} 1/n$.

::: lemma lem:arf-harmonic (La somma armonica)
Per ogni reale $x \geq 1$, $\ \log x < H(x) \leq 1 + \log x$.
:::

::: proof
Sia $m = \lfloor x \rfloor$. Poiché $1/t$ decresce, si ha $1/n > \int_n^{n+1} dt/t$ per ogni $n \geq 1$, e $1/n < \int_{n-1}^{n} dt/t$ per $n \geq 2$. Sommando per $n \leq m$ si ottiene
$$
H(x) > \int_1^{m+1} \frac{dt}{t} = \log(m + 1) > \log x , \qquad H(x) \leq 1 + \int_1^m \frac{dt}{t} = 1 + \log m \leq 1 + \log x .
$$
:::

::: theorem thm:arf-divisor-sum (La somma della funzione dei divisori)
Per ogni reale $x \geq 1$,
$$
x \log x - x < D(x) \leq x \log x + x .
$$
Quindi la media $D(x)/x$ di $\tau(n)$ per $n \leq x$ differisce da $\log x$ meno di 1.
:::

::: proof
Scrivi $\lfloor x/d \rfloor = x/d - \theta_d$ con $0 \leq \theta_d < 1$. Allora $D(x) = x H(x) - \sum_{d \leq x} \theta_d$, e la somma dei $\theta_d$ sta in $[0, x)$. Con il @lem:arf-harmonic si ha $D(x) \leq x H(x) \leq x \log x + x$ e $D(x) > x H(x) - x > x \log x - x$.
:::

La stima dell'errore, $x$, è grossolana. Dirichlet trovò un conteggio migliore nel 1849 [@dirichlet1849]. La regione $de \leq x$ è simmetrica in $d$ ed $e$, e ogni punto soddisfa $d \leq \sqrt{x}$ oppure $e \leq \sqrt{x}$. Perciò basta contare le due strisce vicino agli assi e sottrarre il quadrato in cui si sovrappongono, come nella @fig:arf-hyperbola.

::: proposition prop:arf-hyperbola (Il metodo dell'iperbole)
Sia $x \geq 1$ e $s = \lfloor \sqrt{x} \rfloor$. Allora
$$
D(x) = 2 \sum_{d \leq s} \Big\lfloor \frac{x}{d} \Big\rfloor - s^2 .
$$
:::

::: proof
Sia $A$ l'insieme delle coppie $(d, e)$ con $de \leq x$ e $d \leq s$, e $B$ quello delle coppie con $e \leq s$. Se $d > s$ e $e > s$, allora $d, e \geq s + 1 > \sqrt{x}$ e $de > x$. Quindi ogni coppia appartiene ad $A$ oppure a $B$, e $D(x) = |A| + |B| - |A \cap B|$. Per il conteggio per colonne, $|A| = \sum_{d \leq s} \lfloor x/d \rfloor$, e per simmetria $|B| = |A|$. Una coppia con $d, e \leq s$ soddisfa $de \leq s^2 \leq x$, quindi $A \cap B$ è tutto il quadrato $\{1, \dots, s\}^2$, con $s^2$ punti.
:::

Questo trucco di conteggio è il **metodo dell'iperbole**. Calcola $D(x)$ in circa $\sqrt{x}$ passaggi invece che in $x$. Dà anche una stima più precisa. Nella somma su $d \leq s$ l'errore dovuto alle parti intere è minore di $s \leq \sqrt{x}$, invece di $x$, e con una forma più fine del @lem:arf-harmonic Dirichlet ottenne
$$
D(x) = x \log x + (2\gamma - 1) x + R(x), \qquad |R(x)| \leq C \sqrt{x} ,
$$
per una costante $C$. Qui $\gamma = 0.5772\ldots$ è la costante di Eulero, il limite di $H(x) - \log x$ (@sec:arf-link-limits). L'@exr:arf-dirichlet-divisor chiede i dettagli, e la @fig:arf-tau-average mostra il risultato.

::: figure fig:arf-hyperbola {fig=t1-arf-hyperbola width=0.5}
I 111 punti a coordinate intere con $de \leq 30$. Qui $s = 5$. La striscia $d \leq 5$ (blu e scuro) ha $30 + 15 + 10 + 7 + 6 = 68$ punti, la striscia $e \leq 5$ (arancione e scuro) ne ha anch'essa 68, e condividono il quadrato $5 \times 5$ (scuro). Quindi $D(30) = 2 \cdot 68 - 25 = 111$.
:::

::: figure fig:arf-tau-average {fig=t1-arf-tau-average width=0.85}
La quantità $(D(x) - x \log x)/x$ per $x \leq 1000$. Per il @thm:arf-divisor-sum sta tra $-1$ e 1. In realtà si assesta vicino a $2\gamma - 1 = 0.1544\ldots$ (tratteggiata), e le oscillazioni si riducono come $1/\sqrt{x}$.
:::

Quanto piccolo si può rendere $R(x)$? La stima $C\sqrt{x}$ è stata migliorata molte volte, fino a potenze $x^{\theta}$ con $\theta$ un po' minore di $1/3$. Hardy dimostrò nel 1916 che nessun esponente inferiore a $1/4$ funziona. L'esponente migliore è sconosciuto, e determinarlo è il problema dei divisori di Dirichlet. [@hardy2008, Sezione 18.2] dimostra la stima con $\sqrt{x}$.

## La somma della funzione di Eulero

Per $\varphi$ il termine principale deriva dall'inversione di Möbius. Usiamo due fatti da N1: la serie $\sum_{d \geq 1} \mu(d)/d^2$ converge assolutamente, e
$$
\sum_{d=1}^{\infty} \frac{\mu(d)}{d^2} = \frac{6}{\pi^2} .
$$
Il secondo fatto segue da $\sum_{m \geq 1} 1/m^2 = \pi^2/6$, un risultato di Eulero. Moltiplica le due serie assolutamente convergenti e raccogli i termini con $md = n$: il coefficiente di $1/n^2$ è $\sum_{d \mid n} \mu(d) = \varepsilon(n)$, quindi il prodotto è 1.

::: proposition prop:arf-phi-sum (La somma della funzione di Eulero)
Per ogni reale $x \geq 1$,
$$
\Big| \Phi(x) - \frac{3}{\pi^2} x^2 \Big| \leq x (2 + \log x) .
$$
:::

::: proof
Per la @prop:arf-phi-mobius, $\varphi(n) = \sum_{de = n} \mu(d) \, e$. Somma per $n \leq x$ e raccogli i termini con $d$ fissato; allora $e$ varia su $1, \dots, \lfloor x/d \rfloor$:
$$
\Phi(x) = \sum_{d \leq x} \mu(d) \sum_{e \leq x/d} e = \sum_{d \leq x} \mu(d) \, \frac{\lfloor y_d \rfloor (\lfloor y_d \rfloor + 1)}{2}, \qquad y_d = \frac{x}{d} .
$$
Scrivi $\lfloor y \rfloor = y - \theta$ con $0 \leq \theta < 1$. Allora $\lfloor y \rfloor (\lfloor y \rfloor + 1)/2 = y^2/2 + E$ con $E = y(1 - 2\theta)/2 + (\theta^2 - \theta)/2$, quindi $|E| \leq y/2 + 1/8 \leq y$ per $y \geq 1$. Perciò
$$
\Phi(x) = \frac{x^2}{2} \sum_{d \leq x} \frac{\mu(d)}{d^2} + E', \qquad |E'| \leq \sum_{d \leq x} \frac{x}{d} \leq x (1 + \log x) ,
$$
per il @lem:arf-harmonic. Infine sia $m = \lfloor x \rfloor$. La coda soddisfa $\big| \sum_{d > m} \mu(d)/d^2 \big| \leq \sum_{d > m} \frac{1}{d(d-1)} = \frac{1}{m} \leq \frac{2}{x}$. Quindi sostituire la somma parziale con $6/\pi^2$ modifica il termine principale al più di $\frac{x^2}{2} \cdot \frac{2}{x} = x$.
:::

Quindi $\Phi(x)$ è $3x^2/\pi^2$ a meno di un errore dell'ordine di $x \log x$, e la media di $\varphi(n)/n$ per $n \leq x$ è vicina a $6/\pi^2$. L'errore effettivo è molto più piccolo: per $x \leq 1000$ resta sotto $0.7x$.

## Coppie coprine

Qual è la probabilità che due interi siano coprimi? Sia $C(N)$ il numero delle coppie $(a, b)$ con $1 \leq a, b \leq N$ e $\gcd(a, b) = 1$. Per un $b$ fissato ci sono $\varphi(b)$ valori di $a \leq b$ coprimi con $b$, e $a = b$ si verifica solo per $b = 1$. Quindi le coppie con $a \leq b$ sono $\Phi(N)$, le coppie con $a \geq b$ pure, e solo $(1, 1)$ appartiene a tutte e due:
$$
C(N) = 2 \Phi(N) - 1 .
$$
Per la @prop:arf-phi-sum, $C(N)/N^2$ differisce da $6/\pi^2 = 0.6079\ldots$ al più di $(5 + 2\log N)/N$. Quindi una coppia scelta a caso da $\{1, \dots, N\}^2$ è coprime con probabilità vicina a $6/\pi^2$, circa il 61 per cento. La @fig:arf-coprime-grid mostra il caso $N = 40$, con $C(40) = 979$ coppie, il 61.2 per cento.

::: figure fig:arf-coprime-grid {fig=t1-arf-coprime-grid width=0.5}
Un punto per ogni coppia coprima $(a, b)$ con $1 \leq a, b \leq 40$: 979 dei 1600 punti. Le righe e le colonne dei numeri pari hanno punti solo in corrispondenza dei numeri dispari, e la diagonale è vuota tranne in $(1, 1)$.
:::

::: check chk:arf-averages
1. Calcola $D(10)$ dalla tabella della @sec:arf-functions, e di nuovo con la @prop:arf-hyperbola.
2. Verifica le stime del @thm:arf-divisor-sum per $x = 10$.
3. Calcola $\Phi(10)$ e $C(10)$, e confronta $C(10)/100$ con $6/\pi^2$.
:::
