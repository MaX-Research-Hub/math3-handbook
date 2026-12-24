---
title: "Quanto sono lontani dalla media"
source: content/S21-counting-and-probability/11-numbers-from-chance/05-rvr-spread.md
source_hash: "2848de1f"
translator: agent
reviewed_by: ""
---

Al luna park tre giochi hanno lo stesso prezzo. Il gioco A paga sempre 2. Il gioco B paga 0 oppure 4, ciascuno con probabilità $\frac{1}{2}$. Il gioco C paga 20 con probabilità $\frac{1}{10}$ e 0 negli altri casi. Ogni gioco ha vincita attesa 2. Ma non sono tutti uguali. Nel gioco A conosci la vincita prima di giocare. Nel gioco C non vinci niente 9 volte su 10, e una volta ogni tanto vinci molto. Il valore atteso non vede questa differenza. Ci serve un secondo numero che misuri quanto i valori si allontanano dalla media. La @fig:rvr-spread mostra i tre giochi.

::: figure fig:rvr-spread {fig=s21-rvr-spread width=0.95}
Le distribuzioni delle vincite nei giochi A, B e C. La linea tratteggiata indica la vincita attesa 2 in ogni gioco. Le deviazioni standard sono 0, 2 e 6.
:::

## Varianza e deviazione standard

Lo scarto di un valore dalla media è $X - E(X)$. La sua media è $E(X) - E(X) = 0$, per la @prop:rvr-linear, perché gli scarti positivi e negativi si compensano. Quindi prima eleviamo gli scarti al quadrato.

::: definition def:rvr-variance (Varianza e deviazione standard) {lean="none: the school form of ProbabilityTheory.variance for a random variable with finitely many values"}
Sia $X$ una variabile aleatoria con valore atteso $E(X)$. La **varianza** di $X$ è la media del quadrato dello scarto da $E(X)$:
$$ \operatorname{Var}(X) = E\Big(\big(X - E(X)\big)^2\Big). $$
La **deviazione standard** di $X$ è $\sigma = \sqrt{\operatorname{Var}(X)}$.
:::

La varianza è almeno 0, perché è una media di quadrati. È 0 solo quando $X$ è uguale a $E(X)$ con probabilità 1. La deviazione standard ha la stessa unità di misura di $X$: se $X$ è una lunghezza in metri, allora $\operatorname{Var}(X)$ è in metri quadrati e $\sigma$ in metri. All'incirca, $\sigma$ è una distanza tipica di $X$ dalla sua media.

::: example ex:rvr-three-games (I tre giochi)
Nel gioco A la vincita è sempre 2, quindi $\operatorname{Var}(A) = 0$ e $\sigma = 0$. Nel gioco B lo scarto da 2 è $-2$ oppure 2, e il suo quadrato è sempre 4, quindi $\operatorname{Var}(B) = 4$ e $\sigma = 2$. Nel gioco C il quadrato dello scarto è $(0 - 2)^2 = 4$ con probabilità $\frac{9}{10}$ e $(20 - 2)^2 = 324$ con probabilità $\frac{1}{10}$. Quindi
$$ \operatorname{Var}(C) = 4 \cdot \frac{9}{10} + 324 \cdot \frac{1}{10} = 3.6 + 32.4 = 36, $$
e $\sigma = 6$.
:::

## Un modo più breve

::: theorem thm:rvr-shortcut (La varianza dalla media del quadrato)
Per ogni variabile aleatoria $X$,
$$ \operatorname{Var}(X) = E(X^2) - E(X)^2. $$
:::

::: proof
Scriviamo $m = E(X)$, un numero. Allora $(X - m)^2 = X^2 - 2mX + m^2$. Per la linearità del valore atteso e per la @prop:rvr-linear,
$$ \operatorname{Var}(X) = E(X^2) - 2m E(X) + m^2 = E(X^2) - 2m^2 + m^2 = E(X^2) - m^2. $$
:::

::: example ex:rvr-die-var (Un dado)
Per un dado, $E(X) = \frac{7}{2}$ e $E(X^2) = \frac{91}{6}$ per il @pit:rvr-square. Quindi
$$ \operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{182 - 147}{12} = \frac{35}{12} \approx 2.92, $$
e $\sigma \approx 1.71$.
:::

Per una variabile indicatrice $I_A$ con $P(A) = p$, si ha $I_A^2 = I_A$, perché $0^2 = 0$ e $1^2 = 1$. Quindi $E(I_A^2) = p$, e
$$ \operatorname{Var}(I_A) = p - p^2 = p(1 - p). $$
È massima, $\frac{1}{4}$, per $p = \frac{1}{2}$, ed è 0 per $p = 0$ e $p = 1$, quando il caso non ha più nessun ruolo.

::: proposition prop:rvr-var-linear (Cambio di scala)
Per ogni variabile aleatoria $X$ e per tutti i numeri $a$ e $b$, $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$, e la deviazione standard di $aX + b$ è $|a|$ volte la deviazione standard di $X$.
:::

::: proof
Per la @prop:rvr-linear, $aX + b - E(aX + b) = a\big(X - E(X)\big)$. Il suo quadrato è $a^2 \big(X - E(X)\big)^2$, e la sua media è $a^2 \operatorname{Var}(X)$. Prendiamo la radice quadrata.
:::

Una traslazione di $b$ sposta tutti i valori della stessa quantità, quindi non cambia la dispersione. Un cambio di unità, ad esempio da metri a centimetri, moltiplica la deviazione standard per 100.

## Somme di variabili aleatorie indipendenti

Per la media di una somma, il @thm:rvr-linearity non richiede nessuna condizione. Per la varianza di una somma, invece, serve una condizione. Nel Capitolo 9, due eventi $A$ e $B$ sono [[independent-events-school|indipendenti]] quando $P(A \cap B) = P(A)P(B)$. Diciamo che due variabili aleatorie $X$ e $Y$ sono indipendenti quando gli eventi $X = x$ e $Y = y$ sono indipendenti per ogni valore $x$ di $X$ e ogni valore $y$ di $Y$. I numeri su due dadi sono indipendenti in questo senso.

::: theorem thm:rvr-independent (Prodotti e somme di variabili aleatorie indipendenti)
Se $X$ e $Y$ sono variabili aleatorie indipendenti, allora $E(XY) = E(X)E(Y)$ e
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y). $$
:::

::: proof
Raggruppiamo gli esiti secondo la coppia di valori $(x, y)$ di $X$ e $Y$. Come nella dimostrazione del @thm:rvr-outcomes,
$$ E(XY) = \sum_{x, y} xy\, P(X = x \text{ e } Y = y) = \sum_{x, y} xy\, P(X = x) P(Y = y) = \Big(\sum_x x P(X = x)\Big)\Big(\sum_y y P(Y = y)\Big). $$
Questo è $E(X)E(Y)$. Per la varianza, sviluppiamo $(X + Y)^2$ e usiamo il @thm:rvr-shortcut:
$$ \operatorname{Var}(X + Y) = E(X^2) + 2E(XY) + E(Y^2) - \big(E(X) + E(Y)\big)^2 = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big). $$
L'ultima parentesi è 0.
:::

Lo stesso sviluppo vale per $n$ variabili aleatorie $X_1, \dots, X_n$ indipendenti a due a due: allora $\operatorname{Var}(X_1 + \dots + X_n) = \operatorname{Var}(X_1) + \dots + \operatorname{Var}(X_n)$. Per la somma $S$ di due dadi, $\operatorname{Var}(S) = \frac{35}{12} + \frac{35}{12} = \frac{35}{6}$, e $\sigma \approx 2.42$. Il Capitolo 12 usa questa regola per il numero di successi in $n$ prove.

::: pitfall pit:rvr-double (Due volte lo stesso dado)
Kim dice: «$\operatorname{Var}(X + X) = \operatorname{Var}(X) + \operatorname{Var}(X) = 2 \operatorname{Var}(X)$.» Ma $X + X = 2X$, e per la @prop:rvr-var-linear si ha $\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$. La regola per le somme richiede variabili aleatorie indipendenti, e $X$ non è indipendente da sé stessa. Raddoppiare un lancio disperde i valori più che sommare due lanci: $2X$ per un dado ha $\sigma \approx 3.42$, mentre la somma di due dadi ha $\sigma \approx 2.42$.
:::

::: check chk:rvr-spread
1. Una variabile aleatoria assume i valori 1 e 5, ciascuno con probabilità $\frac{1}{2}$. Trova la sua varianza e la sua deviazione standard.
2. Trova la varianza del numero di sei in due lanci di un dado, con la tabella del @chk:rvr-distribution. Verifica la risposta con il @thm:rvr-independent.
3. Una variabile aleatoria $X$ ha $E(X) = 10$ e $\sigma = 3$. Trova la media e la deviazione standard di $Y = 2X - 5$ e di $Z = 100 - X$.
4. Quale tra i giochi A, B e C sceglieresti, e perché? Il valore atteso ti aiuta a scegliere?
:::
