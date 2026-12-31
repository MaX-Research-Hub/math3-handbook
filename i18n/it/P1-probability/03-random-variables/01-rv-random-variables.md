---
title: Variabili aleatorie
source: content/P1-probability/03-random-variables/01-rv-random-variables.md
source_hash: "f40f4edd"
translator: agent
reviewed_by: ""
---

Lancia un dado rosso e un dado blu, come nel Capitolo 1, e sia $S$ la somma dei due numeri. Per l'evento elementare $\omega = (2, 5)$ si ha $S(\omega) = 7$. L'evento «la somma è al più 4» è l'insieme degli $\omega$ con $S(\omega) \le 4$. Ha sei elementi, da $(1, 1)$ a $(3, 1)$, quindi $\mathbb{P}(S \le 4) = \frac16$.

Lo schema è lo stesso in ogni esempio. Un numero $X(\omega)$ dipende dall'evento elementare, e un enunciato sul numero, come «$X \le 4$», individua un insieme di eventi elementari. Nel linguaggio di F1, questo insieme è l'[[preimage|controimmagine]] dell'insieme $(-\infty, 4]$ con la funzione $X$. Ce ne serve la probabilità, quindi deve essere un evento.

## Funzioni misurabili e variabili aleatorie

Scrivi $\{X \in B\}$ per l'insieme $X^{-1}(B) = \{\omega \in \Omega : X(\omega) \in B\}$, e allo stesso modo $\{X \le x\}$, $\{X = x\}$ e $\{a < X \le b\}$. Quando l'insieme è un evento, scriviamo $\mathbb{P}(X \in B)$ per la sua probabilità, senza le graffe.

::: definition def:rv-measurable-function (Funzione misurabile)
Sia $(\Omega, \mathcal{F})$ uno spazio misurabile. Una funzione $X : \Omega \to \mathbb{R}$ è una **funzione misurabile** quando $X^{-1}(B) \in \mathcal{F}$ per ogni boreliano $B \in \mathcal{B}(\mathbb{R})$.
:::

::: lean def:rv-measurable-function
:::

::: definition def:random-variable (Variabile aleatoria)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità. Una **variabile aleatoria** è una funzione misurabile $X : \Omega \to \mathbb{R}$. Quindi $\{X \in B\}$ è un evento, e $\mathbb{P}(X \in B)$ ha un significato, per ogni boreliano $B$.
:::

::: lean def:random-variable
:::

La definizione richiede la condizione per tutti i boreliani, e questi sono molti. Il risultato seguente mostra che le semirette $(-\infty, x]$ bastano. Quindi la condizione «$\{X \le x\}$ è un evento per ogni $x$» è quella giusta. È esattamente la condizione che fa esistere i numeri $\mathbb{P}(X \le x)$, e da questa seguono tutti gli altri eventi $\{X \in B\}$.

::: proposition prop:rv-halflines (Le semirette bastano)
Sia $(\Omega, \mathcal{F})$ uno spazio misurabile e $X : \Omega \to \mathbb{R}$ una funzione. Allora $X$ è misurabile se e solo se $\{X \le x\} \in \mathcal{F}$ per ogni $x \in \mathbb{R}$.
:::

::: proof
Se $X$ è misurabile, allora $\{X \le x\} = X^{-1}((-\infty, x])$ appartiene a $\mathcal{F}$, perché una semiretta è un boreliano.

Per il viceversa, supponi che $\{X \le x\} \in \mathcal{F}$ per ogni $x$, e sia $\mathcal{G}$ la famiglia degli insiemi $B \subseteq \mathbb{R}$ tali che $X^{-1}(B) \in \mathcal{F}$. Dimostriamo che $\mathcal{G}$ è una σ-algebra su $\mathbb{R}$. Intanto $X^{-1}(\mathbb{R}) = \Omega \in \mathcal{F}$. Inoltre le controimmagini commutano con complementari e unioni:
$$ X^{-1}(\mathbb{R} \setminus B) = \Omega \setminus X^{-1}(B), \qquad X^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n X^{-1}(B_n) . $$
Quindi se $B$ e $B_1, B_2, \ldots$ appartengono a $\mathcal{G}$, allora anche $\mathbb{R} \setminus B$ e $\bigcup_n B_n$ appartengono a $\mathcal{G}$, poiché $\mathcal{F}$ è una σ-algebra.

Per ipotesi, $\mathcal{G}$ contiene ogni semiretta $(-\infty, x]$. Mostriamo che contiene ogni intervallo. Per $a < b$,
$$ (a, b] = (-\infty, b] \setminus (-\infty, a], \qquad (a, b) = \bigcup_{n} \big(a, b - \tfrac1n\big], \qquad [a, b] = \bigcap_{n} \big(a - \tfrac1n, b\big] , $$
dove l'unione e l'intersezione sono estese agli $n$ con $\frac1n < b - a$. Una σ-algebra è chiusa per differenze, unioni numerabili e intersezioni numerabili, quindi questi intervalli stanno in $\mathcal{G}$. Allo stesso modo $[a, b) = \bigcap_n (a - \frac1n, b)$, e gli intervalli illimitati sono unioni numerabili di intervalli limitati. Quindi $\mathcal{G}$ è una σ-algebra che contiene tutti gli intervalli. La σ-algebra di Borel è la più piccola σ-algebra con questa proprietà, per la @prop:ps-generated, quindi $\mathcal{B}(\mathbb{R}) \subseteq \mathcal{G}$. Questo significa che $X^{-1}(B) \in \mathcal{F}$ per ogni boreliano $B$.
:::

::: lean prop:rv-halflines
:::

La stessa dimostrazione funziona con $\{X < x\}$, oppure con $\{X > x\}$, al posto di $\{X \le x\}$ (@exr:rv-halflines-other).

::: example ex:rv-examples (Variabili aleatorie)
1. Su uno spazio campionario finito o numerabile con $\mathcal{F} = \mathcal{P}(\Omega)$, ogni funzione $X : \Omega \to \mathbb{R}$ è una variabile aleatoria, poiché ogni insieme di eventi elementari è un evento. La somma di due dadi e il numero di teste in tre lanci sono esempi.
2. Sia $A$ un evento. L'indicatrice $1_A$ vale 1 su $A$ e 0 fuori da $A$. L'insieme $\{1_A \le x\}$ è $\varnothing$ per $x < 0$, $A^c$ per $0 \le x < 1$ e $\Omega$ per $x \ge 1$. Tutti e tre sono eventi, quindi $1_A$ è una variabile aleatoria.
3. Sia $\omega$ uniforme in $[0, 1]$, come nel Capitolo 1, e $X(\omega) = \omega^2$. Per $0 \le x \le 1$ si ha $\{X \le x\} = [0, \sqrt{x}]$, un intervallo, quindi un evento. Per $x < 0$ è $\varnothing$ e per $x > 1$ è $[0, 1]$. Quindi $X$ è una variabile aleatoria, e $\mathbb{P}(X \le x) = \sqrt{x}$ per $0 \le x \le 1$.
:::

Un controesempio mostra che cosa può andare storto. Lancia un dado, quindi $\Omega = \{1, \ldots, 6\}$, ma prendi la piccola σ-algebra $\mathcal{F} = \{\varnothing, \{1, 3, 5\}, \{2, 4, 6\}, \Omega\}$. Pensa a qualcuno che ti dice solo se il numero è dispari o pari. La funzione $X(\omega) = \omega$ non è una variabile aleatoria su $(\Omega, \mathcal{F})$, perché $\{X \le 1\} = \{1\}$ non sta in $\mathcal{F}$. La funzione $Y$ con $Y = 1$ sui numeri dispari e $Y = 0$ sui pari è una variabile aleatoria. Quindi la misurabilità dice che il valore di $X$ si conosce già con l'informazione contenuta in $\mathcal{F}$. Nei modelli del Capitolo 1 con infiniti eventi elementari, una funzione non misurabile è difficile da costruire: richiede un insieme come l'insieme di Vitali della @sec:ps-vitali.

## Nuove variabili aleatorie da quelle vecchie

Somma, moltiplichiamo e confrontiamo variabili aleatorie in continuazione. Il risultato seguente mostra che questo è lecito.

::: proposition prop:rv-sums (Somme, multipli e massimi)
Siano $X$ e $Y$ variabili aleatorie su $(\Omega, \mathcal{F}, \mathbb{P})$ e $c \in \mathbb{R}$. Allora $cX$, $X + Y$, $\max(X, Y)$ e $\min(X, Y)$ sono variabili aleatorie.
:::

::: proof
Per $cX$: se $c > 0$, allora $\{cX \le x\} = \{X \le x / c\}$, un evento. Se $c = 0$, l'insieme è $\varnothing$ oppure $\Omega$. Se $c < 0$, allora $\{cX \le x\} = \{X \ge x / c\}$, il complementare di $\{X < x / c\}$. Questo è un evento, poiché $\{X < y\} = \bigcup_n \{X \le y - \frac1n\}$.

Per il massimo, $\max(X, Y) \le x$ esattamente quando $X \le x$ e $Y \le x$, quindi $\{\max(X, Y) \le x\} = \{X \le x\} \cap \{Y \le x\}$. Per il minimo, $\{\min(X, Y) \le x\} = \{X \le x\} \cup \{Y \le x\}$.

Per la somma usiamo la condizione con $<$ dell'@exr:rv-halflines-other. Affermiamo che
$$ \{X + Y < x\} = \bigcup_{q \in \mathbb{Q}} \big(\{X < q\} \cap \{Y < x - q\}\big) . $$
Se $X(\omega) < q$ e $Y(\omega) < x - q$, allora $X(\omega) + Y(\omega) < x$. Viceversa, se $X(\omega) + Y(\omega) < x$, allora $X(\omega) < x - Y(\omega)$, ed esiste un numero razionale $q$ fra questi due numeri. Allora $X(\omega) < q$ e $Y(\omega) < x - q$. L'unione è estesa all'insieme numerabile $\mathbb{Q}$, quindi è un evento.
:::

::: lean prop:rv-sums
:::

Anche i prodotti, come $XY$ e $X^2$, sono variabili aleatorie (@exr:rv-products), e lo è anche $g(X)$ per ogni funzione continua o monotona $g$ (@sec:rv-transformations). In pratica, ogni funzione di variabili aleatorie che si può scrivere con le operazioni abituali è una variabile aleatoria.

::: example ex:rv-dice-max (Un esempio svolto: il maggiore di due dadi)
Lancia due dadi e sia $M$ il numero maggiore, quindi $M = \max(X_1, X_2)$ dove $X_1$ e $X_2$ sono i due numeri. L'evento $\{M \le k\}$ è $\{X_1 \le k\} \cap \{X_2 \le k\}$, il quadrato dei $k^2$ eventi elementari con tutti e due i numeri al più $k$. Quindi $\mathbb{P}(M \le k) = \frac{k^2}{36}$ per $k = 1, \ldots, 6$. Allora
$$ \mathbb{P}(M = k) = \mathbb{P}(M \le k) - \mathbb{P}(M \le k - 1) = \frac{k^2 - (k - 1)^2}{36} = \frac{2k - 1}{36} . $$
La somma di questi sei numeri $\frac{1}{36}, \frac{3}{36}, \ldots, \frac{11}{36}$ è 1, come deve essere. Il metodo «prima $\{M \le k\}$, poi le differenze» funziona perché l'evento relativo a un massimo è un'intersezione. Lo usiamo di nuovo per variabili continue nell'@exr:rv-max-uniforms.
:::

::: pitfall pit:rv-not-random (Una variabile aleatoria non è casuale)
Una variabile aleatoria è una funzione fissata. Non c'è niente di casuale nella regola $\omega \mapsto X(\omega)$: il caso sta nella scelta di $\omega$. Quindi «$X = 3$» non è un enunciato vero o falso. È un evento, un insieme di eventi elementari, e ha una probabilità. Non confondere inoltre $X$, una funzione, con $x$, un numero: in $\mathbb{P}(X \le x)$ la lettera $x$ è un numero fisso e $X$ è la variabile aleatoria.
:::

::: check chk:rv-random-variables
1. Lancia una moneta tre volte e sia $X$ il numero di teste e $Y$ il numero del lancio in cui esce la prima testa, con $Y = 0$ quando non c'è nessuna testa. Elenca gli eventi elementari di $\{X = 1\}$ e di $\{Y = 2\}$, e calcola $\mathbb{P}(X = Y)$.
2. Su $\Omega = \{1, 2, 3, 4\}$ con $\mathcal{F} = \{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$, quali di queste funzioni sono variabili aleatorie: $X(\omega) = \omega$, $Y(\omega) = \lfloor (\omega + 1) / 2 \rfloor$, $Z(\omega) = 5$?
3. Dimostra che $\{X = x\}$ è un evento per ogni variabile aleatoria $X$ e ogni $x \in \mathbb{R}$.
:::
