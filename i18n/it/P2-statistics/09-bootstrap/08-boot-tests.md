---
title: Test bootstrap
source: content/P2-statistics/09-bootstrap/08-boot-tests.md
source_hash: "2388f9e3"
translator: agent
reviewed_by: ""
---

Un valore p è una probabilità calcolata sotto l'ipotesi $H_0$. Quindi un test bootstrap deve ricampionare da una legge che soddisfa $H_0$, non dalla legge empirica dei dati. Questa sezione applica la regola a due campioni, trova il livello di un test Monte Carlo e confronta il test bootstrap con il [[permutation-test|test di permutazione]] del Capitolo 8.

## Ricampionamento sotto l'ipotesi

::: example ex:boot-two-sample (Due tempi di attesa)
Lan e Minh misurano le attese a due fermate dell'autobus, in unità di 10 minuti. Lan ha $m = 12$ valori e Minh $n = 15$, simulati da leggi esponenziali (seme 88):

- Lan: 0.29, 2.66, 0.59, 0.11, 0.49, 0.02, 0.60, 0.21, 0.42, 0.05, 0.88, 1.09;
- Minh: 1.45, 0.38, 0.81, 0.46, 3.20, 1.10, 0.66, 2.16, 0.01, 6.39, 1.14, 3.66, 1.21, 0.12, 0.75.

Le medie sono $\bar x = 0.618$ e $\bar y = 1.567$, e le deviazioni standard sono $s_x = 0.722$ e $s_y = 1.699$. Il tempo medio di attesa è lo stesso nelle due fermate? La statistica
$$ T = \frac{\bar X - \bar Y}{\sqrt{s_X^2/m + s_Y^2/n}} $$
ha valore $t = -1.954$. Per campioni grandi $T$ ha quasi la legge normale standard sotto $H_0$, e questo dà il valore p bilaterale $2(1 - \Phi(1.954)) = 0.051$. Ma i campioni sono piccoli e asimmetrici.
:::

Per ricampionare sotto $H_0$, spostiamo prima i due campioni a una media comune. Sia $\bar z = 1.145$ la media di tutti i 27 valori e poni $\tilde x_i = x_i - \bar x + \bar z$ e $\tilde y_j = y_j - \bar y + \bar z$. I campioni traslati hanno medie uguali e conservano forme e dispersioni. Estrai un ricampionamento di dimensione $m$ dagli $\tilde x_i$ e, indipendentemente da esso, uno di dimensione $n$ dai $\tilde y_j$, e calcola $T^*$. Ripeti $B$ volte. Il valore p bootstrap è
$$ \hat p = \frac{1 + \#\{b : |T_b^*| \ge |t|\}}{B + 1} . $$ {#eq:boot-p-value}

Con $B = 9999$ (seme 89), 881 dei $|T_b^*|$ raggiungono 1.954, e $\hat p = 0.088$. L'approssimazione normale dava 0.051. I campioni asimmetrici rendono i valori grandi di $|T|$ più frequenti di quanto dica la legge normale, e il bootstrap se ne accorge.

::: pitfall pit:boot-null-resampling (Ricampiona sotto l'ipotesi)
Ricampionare i campioni non traslati produce repliche di $T$ centrate vicino al valore osservato $t$, non vicino a 0. Per i dati dell'autobus questa procedura errata dà $\hat p = 0.568$, perché circa metà dei $T^*$ è distante da 0 almeno quanto $t$. Un test così non rifiuta quasi mai. Costruisci sempre la legge di ricampionamento in modo che $H_0$ valga per essa.
:::

## Il livello di un test Monte Carlo

L'$1$ al numeratore e al denominatore dell'@eq:boot-p-value non è un dettaglio. Rende il test esatto quando le repliche e la statistica osservata sono interscambiabili: quando qualsiasi riordinamento di $(T, T_1^*, \dots, T_B^*)$ ha la stessa legge.

::: proposition prop:boot-test-level (Il livello di un test Monte Carlo)
Supponi che sotto $H_0$ le variabili $T, T_1^*, \dots, T_B^*$ siano interscambiabili e, con probabilità 1, distinte. Sia $\hat p = \frac{1 + \#\{b : T_b^* \ge T\}}{B + 1}$. Allora per ogni $\alpha \in (0, 1)$,
$$ P_{H_0}(\hat p \le \alpha) = \frac{\lfloor \alpha(B + 1) \rfloor}{B + 1} \le \alpha . $$
:::

::: proof
Sia $R$ il rango di $T$ dal più grande tra i $B + 1$ valori: $R = 1 + \#\{b : T_b^* > T\}$. Con valori distinti, $\#\{b : T_b^* \ge T\} = R - 1$, quindi $\hat p = \frac{R}{B+1}$. Per interscambiabilità, ognuno dei $B + 1$ valori ha la stessa probabilità di avere un rango qualsiasi, quindi $R$ è uniforme su $\{1, \dots, B + 1\}$. Quindi $P(\hat p \le \alpha) = P(R \le \alpha(B + 1)) = \frac{\lfloor \alpha(B+1) \rfloor}{B + 1}$.
:::

::: lean prop:boot-test-level
:::

Con $B = 999$ e $\alpha = 0.05$, il livello è esattamente $\frac{50}{1000} = 0.05$. Quando è vera la condizione? Vale quando $T_1^*, \dots, T_B^*$ sono estratti dalla legge esatta di $T$ sotto $H_0$, indipendentemente l'uno dall'altro e dai dati. Quella legge è nota quando $H_0$ fissa la legge di $T$. Il test di adattamento a una legge esponenziale dell'@ex:boot-exponential-test è un caso di questo tipo: $\frac{S}{\bar X}$ ha la stessa legge sotto ogni legge esponenziale, quindi estrarre dalla legge esponenziale adattata produce repliche esatte. Per il test a due campioni, $H_0$ lascia libere le forme delle due leggi, la legge di ricampionamento è solo una stima di una legge sotto $H_0$, e il livello è approssimato. Il suo errore tende a 0 al crescere di $m$ e $n$, per i motivi della Sezione 5.

## Test bootstrap e test di permutazione

Il Capitolo 8 esamina gli stessi dati con le permutazioni: si mettono insieme i 27 valori, si dividono a caso in gruppi di 12 e 15 e si ricalcola $T$. Per i dati dell'autobus, 9999 divisioni casuali danno il valore p 0.050. Il test di permutazione (@def:perm-permutation-test) suppone, sotto $H_0$, che i due campioni provengano dalla stessa legge, e il suo livello è esatto. Il test bootstrap suppone solo medie uguali, e il suo livello è approssimato. I valori di Minh sono più dispersi di quelli di Lan, quindi per una domanda sulle medie il test bootstrap è quello da usare.

::: check chk:boot-tests
1. Con $B = 99$, quali sono i valori possibili di $\hat p$, e qual è il livello esatto del test che rifiuta quando $\hat p \le 0.05$?
2. Per verificare $H_0: \mu = 2$ con un campione con il bootstrap, come vanno traslati i dati prima del ricampionamento?
3. Perché il ricampionamento non traslato del @pit:boot-null-resampling dà un valore p vicino a $\frac12$?
:::
