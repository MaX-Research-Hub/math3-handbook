---
title: La definizione generale
source: content/P1-probability/04-expectation/03-exp-general.md
source_hash: "3a047b69"
translator: agent
reviewed_by: ""
---

Alla fermata dell'autobus, una volta su due l'autobus è già lì quando arrivi, e aspetti 0 minuti. Altrimenti aspetti un tempo uniforme su $[0, 10]$. Il tempo di attesa $W$ soddisfa $\mathbb{P}(W = 0) = \frac12$, quindi non ha densità. I suoi valori sono un insieme non numerabile, quindi non è nemmeno discreto. La sua funzione di ripartizione ha un salto in 0 e una rampa su $[0, 10]$. La risposta $\frac12 \cdot 0 + \frac12 \cdot 5 = 2.5$ minuti è naturale, ma nessuna delle nostre due definizioni la dà.

Serve una definizione unica per tutte le variabili aleatorie. L'idea è quella dell'autobus nella @sec:exp-densities: si arrotonda la variabile per difetto a una griglia, si prende la media finita pesata e si lascia che la griglia diventi sempre più fine. Henri Lebesgue costruì l'integrale su questa idea nel 1902 [@lebesgue1902], e Andrej Kolmogorov la usò nel 1933 per definire il valore atteso su ogni spazio di probabilità [@kolmogorov1933].

## Arrotondamento per difetto

Per $n = 1, 2, 3, \ldots$ e un numero reale $x \ge 0$ poni
$$ \psi_n(x) = \min\big(n, \ 2^{-n} \lfloor 2^n x \rfloor\big) . $$
Quindi $\psi_n$ arrotonda $x$ per difetto alla griglia di passo $2^{-n}$ e tronca il risultato a $n$. La funzione $\psi_n$ assume un numero finito di valori, $0, 2^{-n}, 2 \cdot 2^{-n}, \ldots, n$. Dalla definizione seguono tre fatti.

1. $0 \le \psi_n(x) \le x$.
2. $\psi_n(x) \le \psi_{n+1}(x)$, poiché $\lfloor 2^{n+1} x \rfloor \ge 2 \lfloor 2^n x \rfloor$.
3. $\psi_n(x) \to x$: per $n \ge x$ il troncamento non si applica, e $0 \le x - \psi_n(x) < 2^{-n}$.

Sia $X \ge 0$ una variabile aleatoria. Allora $X_n = \psi_n(X)$ è una variabile aleatoria con un numero finito di valori. L'evento $\{X_n = n\}$ è $\{X \ge n\}$ e per $v = k 2^{-n} < n$ l'evento $\{X_n = v\}$ è $\{v \le X < v + 2^{-n}\}$. Quindi $\mathbb{E}[X_n]$ è una somma finita, per la @def:expectation-discrete. Grazie ai tre fatti, le variabili $X_n$ crescono con $n$ e tendono a $X$ per ogni esito, e le medie $\mathbb{E}[X_n]$ crescono con $n$.

## La definizione

::: definition def:expectation-general (Valore atteso di una variabile aleatoria)
Sia $X \ge 0$ una variabile aleatoria su uno spazio di probabilità. Il suo valore atteso è il limite
$$ \mathbb{E}[X] = \lim_{n \to \infty} \mathbb{E}[\psi_n(X)] \in [0, \infty] $$
di una successione crescente. Ora sia $X$ una variabile aleatoria qualsiasi, e poni $X^+ = \max(X, 0)$ e $X^- = \max(-X, 0)$, così che $X = X^+ - X^-$ e $|X| = X^+ + X^-$. Diciamo che $X$ è **integrabile** quando $\mathbb{E}[|X|] < \infty$. Allora $\mathbb{E}[X^+]$ e $\mathbb{E}[X^-]$ sono finiti, e il valore atteso di $X$ è
$$ \mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-] . $$
:::

::: lean def:expectation-general
:::

Il valore atteso di $X$ è l'integrale di $X$ su $\Omega$ rispetto a $\mathbb{P}$, e si scrive anche $\int_\Omega X \, d\mathbb{P}$. Ogni $\mathbb{E}[\psi_n(X)]$ usa solo le probabilità $\mathbb{P}(a \le X < b)$ e $\mathbb{P}(X \ge n)$. Quindi il valore atteso dipende solo dalla distribuzione di $X$: due variabili aleatorie con la stessa distribuzione hanno lo stesso valore atteso, oppure tutte e due non lo hanno.

Perché le potenze di 2, e perché per difetto? Qualsiasi altro modo di arrotondare per difetto, con griglie che diventano sempre più fini, dà lo stesso limite. Questa è la prima parte del teorema seguente, e la sua dimostrazione richiede la teoria della misura di N6. La seconda parte dice che la nuova definizione non cambia le vecchie risposte, e la dimostriamo ora.

::: theorem thm:exp-general-agrees (Il valore atteso generale estende i due casi)
1. Sia $X \ge 0$ una variabile aleatoria, e siano $Y_1 \le Y_2 \le \cdots$ variabili aleatorie con un numero finito di valori che tendono a $X$ per ogni esito, con $Y_n \ge 0$. Allora $\mathbb{E}[Y_n] \to \mathbb{E}[X]$. (Dimostrazione in N6.)
2. Una variabile aleatoria discreta è integrabile esattamente quando ha un valore atteso nel senso della @def:expectation-discrete, e i due valori attesi sono uguali.
3. Una variabile aleatoria con densità è integrabile esattamente quando ha un valore atteso nel senso della @def:expectation-density, e i due valori attesi sono uguali.
:::

::: proof
Dimostriamo le parti 2 e 3. In ogni caso mostriamo prima che $\mathbb{E}[X^+]$ è la somma o l'integrale sui valori positivi. La stessa dimostrazione per $-X$ dà $\mathbb{E}[X^-]$, e le affermazioni seguono per addizione e sottrazione.

Parte 2. Sia $X$ con valori $x \in S$ e funzione di massa $p_X$. Il valore $\psi_n(X^+) = v$ si verifica quando $X$ assume uno dei valori $x$ con $\psi_n(x^+) = v$. Per l'additività numerabile, e poiché una somma di termini non negativi può essere raggruppata in qualsiasi modo,
$$ \mathbb{E}[\psi_n(X^+)] = \sum_{x \in S} \psi_n(x^+) \, p_X(x) . $$
Ogni termine è al più $x^+ p_X(x)$, quindi $\mathbb{E}[\psi_n(X^+)] \le \sum_x x^+ p_X(x)$. Viceversa, sia $E \subseteq S$ finito. Allora $\mathbb{E}[\psi_n(X^+)] \ge \sum_{x \in E} \psi_n(x^+) \, p_X(x)$, e questa somma finita tende a $\sum_{x \in E} x^+ p_X(x)$. Quindi $\mathbb{E}[X^+] \ge \sum_{x \in E} x^+ p_X(x)$ per ogni $E$ finito, e quindi anche per l'estremo superiore al variare di $E$. Così $\mathbb{E}[X^+] = \sum_{x \in S} x^+ p_X(x)$, in $[0, \infty]$.

Parte 3. Sia $X$ una variabile aleatoria con densità $f$. Per $v = k 2^{-n} < n$ si ha $\mathbb{P}(\psi_n(X^+) = v) = \int_v^{v + 2^{-n}} f$, eccetto per $v = 0$, dove l'evento contiene anche $\{X < 0\}$. Ma lì il valore è $v = 0$, quindi questa parte non aggiunge niente alla media. Inoltre $\mathbb{P}(\psi_n(X^+) = n) = \int_n^\infty f$. Poiché $\psi_n$ è costante su ogni pezzo,
$$ \mathbb{E}[\psi_n(X^+)] = \int_0^\infty \psi_n(x) f(x) \, dx . $$
Da $\psi_n(x) \le x$ ottieni $\mathbb{E}[\psi_n(X^+)] \le \int_0^\infty x f(x) \, dx$. Da $\psi_n(x) > x - 2^{-n}$ su $[0, n)$ si ottiene
$$ \mathbb{E}[\psi_n(X^+)] \ge \int_0^n \psi_n(x) f(x) \, dx \ge \int_0^n x f(x) \, dx - 2^{-n} . $$
Per $n \to \infty$, il secondo membro tende a $\int_0^\infty x f(x) \, dx$, finito o infinito. Quindi $\mathbb{E}[X^+] = \int_0^\infty x f(x) \, dx$.
:::

::: lean thm:exp-general-agrees
:::

D'ora in poi, $\mathbb{E}[X]$ indica il valore atteso della @def:expectation-general. Lo calcoliamo con una somma quando $X$ è discreta e con un integrale quando $X$ ha densità. Per un teorema che vale per tutte le variabili aleatorie, diamo la dimostrazione in questi due casi, e segnaliamo dove per la dimostrazione generale bisogna aspettare N6.

## Esempi

::: example ex:exp-general-uniform (Un esempio svolto: la legge uniforme dalla definizione)
Sia $X$ uniforme su $[0, 1]$. Per $n \ge 1$ il troncamento a $n$ non si applica, e $\psi_n(X) = k 2^{-n}$ quando $X \in [k 2^{-n}, (k + 1) 2^{-n})$, un evento di probabilità $2^{-n}$. Quindi
$$ \mathbb{E}[\psi_n(X)] = \sum_{k=0}^{2^n - 1} k 2^{-n} \cdot 2^{-n} = 2^{-2n} \cdot \frac{(2^n - 1) 2^n}{2} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
Le somme si avvicinano a $\frac12$ per difetto, come deve essere per il @thm:exp-general-agrees.
:::

::: example ex:exp-general-bus (La fermata dell'autobus)
Per il tempo di attesa $W$ dell'introduzione, $\psi_n(W) = v$ si verifica quando c'è un autobus e $v = 0$, oppure quando non c'è nessun autobus e il tempo di attesa uniforme viene arrotondato per difetto a $v$. Quindi $\mathbb{E}[\psi_n(W)] = \frac12 \cdot 0 + \frac12 \, \mathbb{E}[\psi_n(U)]$, dove $U$ è uniforme su $[0, 10]$. Al crescere di $n$ questo tende a $\frac12 \cdot 5 = 2.5$ minuti, la risposta naturale.
:::

Un controesempio: una variabile aleatoria $X$ con la legge di Cauchy della @sec:exp-densities non è integrabile. La parte 3 del @thm:exp-general-agrees dà $\mathbb{E}[X^+] = \mathbb{E}[X^-] = \infty$. La differenza $\infty - \infty$ non ha significato, e $X$ non ha valore atteso.

::: pitfall pit:exp-integrable-both (Integrabile richiede tutte e due le parti)
Per $X \ge 0$, «integrabile» e «$\mathbb{E}[X] < \infty$» significano la stessa cosa. Per una variabile con tutti e due i segni, non basta che un certo limite di integrali sia finito: gli integrali simmetrici della legge di Cauchy tendono a 0. L'integrabilità richiede $\mathbb{E}[X^+] < \infty$ e $\mathbb{E}[X^-] < \infty$, il che equivale a $\mathbb{E}[|X|] < \infty$.
:::

::: check chk:exp-general
1. Calcola $\psi_1(x)$, $\psi_2(x)$ e $\psi_3(x)$ per $x = 1.7$.
2. Una variabile aleatoria ha $\mathbb{E}[X^+] = 3$ e $\mathbb{E}[X^-] = \infty$. È integrabile? Ha un valore atteso?
3. Un tempo di attesa $W$ vale 0 con probabilità $\frac13$, e altrimenti è esponenziale di parametro 1. Indovina $\mathbb{E}[W]$ come nell'@ex:exp-general-bus.
:::
