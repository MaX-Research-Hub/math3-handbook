---
title: Distribuzioni
source: content/P1-probability/03-random-variables/02-rv-distributions.md
source_hash: "251313f2"
translator: agent
reviewed_by: ""
---

Torniamo alla somma $S$ di due dadi. Per ogni insieme $B$ di numeri possiamo chiedere qual è $\mathbb{P}(S \in B)$. La risposta dipende solo dagli undici numeri $\mathbb{P}(S = k)$ per $k = 2, \ldots, 12$. La @fig:rv-pushforward mostra come nascono: ognuno dei 36 esiti porta la massa $\frac{1}{36}$, e $S$ sposta questa massa nel punto $S(\omega)$ della retta. I sei esiti con somma 7 mettono la massa $\frac{6}{36}$ nel punto 7.

::: figure fig:rv-pushforward {fig=p1-distribution-pushforward width=1.0}
La distribuzione della somma $S$ di due dadi. (a) I 36 esiti, ognuno con probabilità $\frac{1}{36}$; i sei esiti con somma 7 sono in grassetto. (b) La somma sposta la massa di ogni esito nel punto $S(\omega)$, così il punto $k$ riceve la massa $\frac{6 - \lvert k - 7 \rvert}{36}$.
:::

Dopo questo spostamento, gli esiti non servono più. Per trovare $\mathbb{P}(4.5 < S \le 7)$ sommiamo le masse dei punti 5, 6 e 7 e otteniamo $\frac{4 + 5 + 6}{36} = \frac{15}{36}$. Non guardiamo più la griglia. Questa nuova probabilità sulla retta è la distribuzione di $S$.

## La distribuzione di una variabile aleatoria

::: definition def:distribution (Distribuzione)
Sia $X$ una variabile aleatoria su $(\Omega, \mathcal{F}, \mathbb{P})$. La **distribuzione** di $X$, detta anche la sua **legge**, è la funzione $\mu_X$ sui boreliani definita da
$$ \mu_X(B) = \mathbb{P}(X \in B) = \mathbb{P}\big(X^{-1}(B)\big), \qquad B \in \mathcal{B}(\mathbb{R}) . $$
Quando $\mu_X = \mu$, diciamo che $X$ ha distribuzione $\mu$ e scriviamo $X \sim \mu$.
:::

::: lean def:distribution
:::

I valori $\mu_X(B)$ esistono perché $X$ è misurabile: ogni $X^{-1}(B)$ è un evento. È il secondo motivo per la definizione della @sec:rv-random-variables.

::: proposition prop:rv-distribution-is-probability (Una distribuzione è una probabilità sulla retta)
La distribuzione $\mu_X$ di una variabile aleatoria $X$ è una misura di probabilità su $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$.
:::

::: proof
Ogni valore $\mu_X(B)$ è una probabilità, quindi appartiene a $[0, 1]$. Inoltre $\mu_X(\mathbb{R}) = \mathbb{P}(X^{-1}(\mathbb{R})) = \mathbb{P}(\Omega) = 1$. Siano $B_1, B_2, \ldots$ boreliani a due a due disgiunti. Le loro controimmagini sono a due a due disgiunte: un esito $\omega$ in $X^{-1}(B_j) \cap X^{-1}(B_k)$ avrebbe $X(\omega)$ in $B_j \cap B_k = \varnothing$. La controimmagine di un'unione è l'unione delle controimmagini. Così l'additività numerabile di $\mathbb{P}$ dà
$$ \mu_X\Big(\bigcup_n B_n\Big) = \mathbb{P}\Big(\bigcup_n X^{-1}(B_n)\Big) = \sum_n \mathbb{P}\big(X^{-1}(B_n)\big) = \sum_n \mu_X(B_n) . $$
Questi sono i due assiomi della @def:probability-space.
:::

::: lean prop:rv-distribution-is-probability
:::

Quindi una variabile aleatoria porta lo spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$ in un nuovo spazio di probabilità $(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu_X)$. Ogni domanda su $X$ da sola è una domanda su $\mu_X$. Le domande su due variabili aleatorie contemporaneamente, come «è $X < Y$?», richiedono di più: il Capitolo 7 le studia.

::: example ex:rv-distributions (Distribuzioni)
1. Sia $X$ il numero di teste in tre lanci di una moneta equilibrata. La sua distribuzione mette le masse $\frac18$, $\frac38$, $\frac38$ e $\frac18$ nei punti 0, 1, 2 e 3, e $\mu_X(B)$ è la somma delle masse dei punti di $B$. Per esempio $\mu_X([1.5, 10]) = \frac38 + \frac18 = \frac12$.
2. Sia $\omega$ uniforme in $[0, 1]$ e $X(\omega) = \omega$. Allora $\mu_X([c, d]) = d - c$ per $0 \le c \le d \le 1$, quindi $\mu_X$ è la probabilità uniforme su $[0, 1]$, ora vista come probabilità su $\mathbb{R}$ che assegna probabilità 0 a $\mathbb{R} \setminus [0, 1]$.
3. Con lo stesso $\omega$, sia $Y(\omega) = 1 - \omega$. Per $0 \le c \le d \le 1$, l'evento $\{c \le Y \le d\}$ è $\{1 - d \le \omega \le 1 - c\}$, di lunghezza $d - c$. Quindi $Y$ ha la stessa distribuzione di $X$, anche se $Y(\omega) \ne X(\omega)$ per ogni $\omega \ne \frac12$.
:::

L'esempio 3 mostra un punto importante. Due variabili aleatorie con la stessa distribuzione si dicono identicamente distribuite. Non è necessario che siano uguali, e possono anche non esserlo mai. Il numero $X$ di teste e quello $Y$ di croci in tre lanci hanno la stessa distribuzione, ma $X + Y = 3$ è dispari, quindi $\mathbb{P}(X = Y) = 0$.

## Ogni distribuzione proviene da una variabile aleatoria

Viceversa, parti da una misura di probabilità $\mu$ su $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$. Esiste una variabile aleatoria con distribuzione $\mu$? Sì, e la costruzione è breve.

::: proposition prop:rv-canonical (La variabile aleatoria canonica)
Sia $\mu$ una misura di probabilità su $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$. Nello spazio di probabilità $(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu)$, la funzione identità $X(\omega) = \omega$ è una variabile aleatoria con $X \sim \mu$.
:::

::: proof
Per ogni boreliano $B$, la controimmagine $X^{-1}(B) = B$ appartiene a $\mathcal{B}(\mathbb{R})$, quindi $X$ è misurabile, e $\mu_X(B) = \mu(X^{-1}(B)) = \mu(B)$.
:::

::: lean prop:rv-canonical
:::

È per questo che un libro di probabilità può dire «sia $X$ una variabile aleatoria con distribuzione $\mu$» senza indicare uno spazio di probabilità: ne esiste sempre uno. Nella @sec:rv-quantiles ne costruiamo un altro, sullo spazio uniforme $[0, 1]$, che un calcolatore può usare.

::: example ex:rv-first-head (Un esempio svolto: la prima testa)
Una moneta dà testa con probabilità $p \in (0, 1)$ a ogni lancio, e i lanci sono indipendenti, nel modello degli infiniti lanci del @thm:cp-coin-tossing. Sia $T$ il numero del lancio con la prima testa. La prima testa esce al lancio $n$ quando i primi $n - 1$ lanci danno croce e il lancio $n$ dà testa, quindi $\mathbb{P}(T = n) = (1 - p)^{n-1} p$ per $n = 1, 2, \ldots$. L'evento «mai testa» ha probabilità 0, come nel Capitolo 1. Su quell'evento poni $T = 0$, così $T$ ha un valore reale ovunque. Ogni insieme $\{T = n\}$ è un evento, e $\{T \le x\}$ è un'unione numerabile di questi insiemi, quindi $T$ è una variabile aleatoria. Per ogni boreliano $B$, l'additività numerabile dà
$$ \mu_T(B) = \sum_{n \in B, \, n \ge 1} (1 - p)^{n-1} p . $$
Per esempio, con $B = [5, \infty)$ otteniamo $\mu_T(B) = \sum_{n \ge 5} (1 - p)^{n-1} p = (1 - p)^4$, la probabilità che i primi quattro lanci diano croce. Per una moneta equilibrata vale $\frac{1}{16}$.
:::

Le due distribuzioni $\mu_X$ e $\mu_Y$ non ci dicono come $X$ e $Y$ dipendano l'una dall'altra. Il caso più semplice è l'assenza totale di dipendenza. Diciamo che le variabili aleatorie $X_1, \ldots, X_n$ su uno stesso spazio di probabilità sono indipendenti quando gli eventi $\{X_1 \le x_1\}, \ldots, \{X_n \le x_n\}$ sono mutuamente indipendenti per tutti i numeri reali $x_1, \ldots, x_n$. I numeri mostrati da $n$ dadi, o i risultati di $n$ lanci nel modello del @thm:cp-coin-tossing, sono indipendenti in questo senso. Il Capitolo 7 studia la definizione e mostra che allora anche gli eventi $\{X_i \in B_i\}$ per boreliani $B_i$ sono mutuamente indipendenti. In questo capitolo usiamo solo la definizione, in alcuni esempi ed esercizi.

::: pitfall pit:rv-distribution-not-variable (La distribuzione non determina la variabile)
La distribuzione di $X$ dice quanto è probabile ogni insieme di valori. Non dice niente su quale esito dà quale valore. Quindi da «$X$ e $Y$ hanno la stessa distribuzione» non puoi concludere $X = Y$, né $X + Y = 2X$, né che $X$ e $Y$ siano in qualche relazione. Per le teste e le croci di tre lanci, $X + Y = 3$, mentre $2X$ assume i valori 0, 2, 4 e 6.
:::

::: check chk:rv-distributions
1. Sia $S$ la somma di due dadi. Calcola $\mu_S(\{2, 3, 12\})$ e $\mu_S([0, 4.5])$.
2. Sia $\omega$ uniforme in $[0, 1]$ e $X(\omega) = 2\omega$. Calcola $\mu_X([0.5, 1])$ e $\mu_X([1, 5])$. $\mu_X$ è la probabilità uniforme su $[0, 2]$?
3. Trova due variabili aleatorie sullo spazio campionario di un lancio di dado che abbiano la stessa distribuzione ma siano funzioni diverse.
:::
