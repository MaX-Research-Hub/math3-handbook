---
title: "Numeri periodici"
source: content/S20-sequences-and-series/11-infinite-geometric-series/02-igs-decimals.md
source_hash: "179fff64"
translator: agent
reviewed_by: ""
---

In S6 la divisione in colonna ha dato i [[repeating-decimal|numeri periodici]], come $\frac13 = 0.\overline{3}$. Le cifre di un numero decimale infinito sono i termini di una serie:
$$ 0.d_1d_2d_3\ldots = \frac{d_1}{10} + \frac{d_2}{100} + \frac{d_3}{1000} + \dots $$
Il decimale rappresenta la somma di questa serie. Le sue somme parziali sono i decimali che otteniamo quando ci fermiamo dopo $n$ cifre. Quando le cifre si ripetono, la serie è geometrica, oppure è una somma breve più una serie geometrica.

Il Capitolo 10 ha trovato $0.333\ldots = \frac13$ nell'@ex:inf-thirds e $0.999\ldots = 1$ nel @pit:inf-reach, con le somme parziali. Il @thm:igs-sum dà tutti e due i risultati in una riga. Il decimale $0.\overline{3}$ ha $a = \frac{3}{10}$ e $r = \frac{1}{10}$, quindi è $\frac{3/10}{9/10} = \frac13$. Allo stesso modo $0.\overline{9} = \frac{9/10}{9/10} = 1$.

## Altro su $0.\overline{9}$

Molte persone non credono subito che $0.\overline{9} = 1$. Il @pit:inf-reach risponde all'obiezione «il decimale non raggiunge mai 1». Ecco due altre obiezioni e le risposte.

1. «$0.\overline{9}$ è l'ultimo numero prima di 1.» Non esiste un ultimo numero prima di 1. Se $x < 1$, allora $\frac{x + 1}{2}$ sta tra $x$ e 1.
2. «Un numero non può avere due scritture decimali.» Può. Ogni decimale finito (diverso da 0) ha una seconda forma che finisce con infiniti nove: $0.5 = 0.4\overline{9}$ e $2.37 = 2.36\overline{9}$.

Alcuni dicono anche che $0.\overline{9}$ «si avvicina sempre più a 1». Le somme parziali si muovono, ma la somma è un numero fisso, fisso come $\frac13$. Di' «le somme parziali tendono a 1, e la somma è 1».

## Ogni decimale periodico è una frazione

Il trucco della @sec:igs-formula dà subito una frazione. La @fig:igs-shift lo mostra per $x = 0.\overline{12}$: moltiplica per 100 per spostare una volta il blocco di due cifre, poi sottrai.

::: figure fig:igs-shift {fig=s20-igs-shift width=0.9}
Le cifre di $100x = 12.121212\ldots$ nella riga in alto e quelle di $x = 0.121212\ldots$ nella riga in basso. Dopo la virgola le righe hanno le stesse cifre nelle stesse posizioni, quindi sottraendo si eliminano. Resta solo $99x = 12$.
:::

Quindi $99x = 12$ e $x = \frac{12}{99} = \frac{4}{33}$. Con la serie, $0.\overline{12} = \frac{12}{100} + \frac{12}{100^2} + \dots = \frac{12/100}{1 - 1/100} = \frac{12}{99}$, la stessa frazione. La serie mostra perché il trucco è sicuro: la somma esiste.

::: example ex:igs-start (Un numero periodico con antiperiodo)
In $0.1\overline{6}$ la cifra 1 non si ripete. Spezziamo il numero: $0.1\overline{6} = \frac{1}{10} + 0.0\overline{6}$. La seconda parte è $\frac{6}{100} + \frac{6}{1000} + \dots = \frac{6/100}{9/10} = \frac{6}{90} = \frac{1}{15}$. Quindi $0.1\overline{6} = \frac{1}{10} + \frac{1}{15} = \frac{3 + 2}{30} = \frac16$.
:::

::: theorem thm:igs-fraction (I decimali periodici sono frazioni)
Sia $x = 0.A\overline{B}$, dove $A$ è un blocco di $m \ge 0$ cifre che compare una volta e $B$ è un blocco di $k \ge 1$ cifre che si ripete. Leggiamo $A$ e $B$ come numeri interi. Allora
$$ x = \frac{A}{10^m} + \frac{B}{10^m\left(10^k - 1\right)}, $$
quindi $x$ è una frazione di due numeri interi.
:::

::: proof
Il blocco $A$ dà $\frac{A}{10^m}$. La prima copia di $B$ riempie le posizioni da $m + 1$ a $m + k$, quindi dà $\frac{B}{10^{m+k}}$. Ogni copia successiva è $k$ posizioni più avanti, quindi dà $10^k$ volte meno. Le copie di $B$ formano una serie geometrica con $a = \frac{B}{10^{m+k}}$ e $r = \frac{1}{10^k}$, e $|r| < 1$. Per il @thm:igs-sum la loro somma è
$$ \frac{B/10^{m+k}}{1 - 1/10^k} = \frac{B}{10^{m+k} - 10^m} = \frac{B}{10^m\left(10^k - 1\right)}. $$
Aggiungiamo $\frac{A}{10^m}$. Le due parti sono frazioni di numeri interi, quindi anche $x$ lo è.
:::

Per $0.\overline{12}$ abbiamo $m = 0$, $B = 12$ e $k = 2$, quindi $x = \frac{12}{99}$. Un blocco di $k$ cifre che si ripete subito dopo la virgola dà il denominatore $99\ldots9$ con $k$ nove.

S6 ha dimostrato l'altro verso: la divisione in colonna di una frazione termina o si ripete (@prop:rep-repeat). Insieme, i due risultati dicono che le frazioni sono esattamente i decimali che terminano o si ripetono. Quindi un decimale che né termina né si ripete non è una frazione. Un esempio è $0.101001000100001\ldots$, con uno zero in più in ogni intervallo.

::: check chk:igs-decimals
1. Scrivi $0.\overline{7}$ e $0.\overline{27}$ come frazioni ai minimi termini.
2. Scrivi $0.8\overline{3}$ come frazione.
3. Scrivi $1.2\overline{9}$ come decimale che termina.
:::
