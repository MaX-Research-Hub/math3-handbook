---
title: Il lemma di Neyman-Pearson
source: content/P2-statistics/06-hypothesis-tests/03-hyt-neyman-pearson.md
source_hash: "fafef49d"
translator: agent
reviewed_by: ""
---

Tra tutti i test di livello $\alpha$, quale ha la potenza massima? Questa sezione risponde alla domanda quando tutte e due le ipotesi sono semplici: $H_0 : \theta = \theta_0$ contro $H_1 : \theta = \theta_1$. Scrivi $f_0$ e $f_1$ per la densità o la funzione di massa dei dati $X$ sotto le due leggi, ed $E_0$, $E_1$ per i valori attesi.

Per dati discreti, i test della @def:hyt-test non possono raggiungere ogni ampiezza, come ha mostrato l'esempio binomiale della @sec:hyt-p-values. Con un lancio di moneta si rimedia.

::: definition def:hyt-randomized (Test randomizzato)
Un **test randomizzato** è una funzione $\phi$ dallo spazio campionario a $[0, 1]$. Con i dati $x$, rifiuta $H_0$ con probabilità $\phi(x)$, mediante un'estrazione indipendente. La sua funzione di potenza è $\beta(\theta) = E_\theta \phi(X)$, e la sua ampiezza è l'estremo superiore di $\beta$ su $\Theta_0$.
:::

::: lean def:hyt-randomized
:::

Un test della @def:hyt-test è il caso $\phi = \mathbf 1_R$.

## Il lemma

L'idea è quella di una somma da spendere. Un test spende la sua ampiezza $\alpha$ sui punti dello spazio campionario, e ogni punto $x$ costa $f_0(x)$ e rende $f_1(x)$. Conviene comprare prima i punti con il rapporto $\frac{f_1(x)}{f_0(x)}$ più alto, finché la somma non finisce.

::: theorem thm:hyt-neyman-pearson (Neyman-Pearson)
Sia $0 < \alpha < 1$, e sia $L(x) = \frac{f_1(x)}{f_0(x)}$, con $L(x) = \infty$ dove $f_0(x) = 0 < f_1(x)$.

1. Esistono $k \ge 0$ e $\gamma \in [0, 1]$ tali che il test
$$ \phi^*(x) = \begin{cases} 1 & \text{se } L(x) > k , \\ \gamma & \text{se } L(x) = k , \\ 0 & \text{se } L(x) < k \end{cases} $$
ha ampiezza $E_0 \phi^*(X) = \alpha$.
2. Sia $\phi^*$ un test con ampiezza $\alpha$ tale che, per qualche $k \ge 0$, $\phi^* = 1$ dove $f_1 > k f_0$ e $\phi^* = 0$ dove $f_1 < k f_0$. Allora $E_1 \phi^*(X) \ge E_1 \phi(X)$ per ogni test $\phi$ con $E_0 \phi(X) \le \alpha$.
:::

::: proof
Cominciamo dalla parte 2. Per ogni $x$, il prodotto $(\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$ è almeno 0. Dove $f_1 > k f_0$, $\phi^* = 1 \ge \phi$, e tutti e due i fattori sono almeno 0. Dove $f_1 < k f_0$, $\phi^* = 0 \le \phi$, e tutti e due i fattori sono al più 0. Dove $f_1 = k f_0$, il prodotto è 0. Integra (o somma) su $x$:
$$ E_1 \phi^* - E_1 \phi \ge k\,(E_0 \phi^* - E_0 \phi) = k\,(\alpha - E_0 \phi) \ge 0 . $$

Parte 1. Sotto $f_0$, l'evento $\{L = \infty\}$ ha probabilità 0, quindi $L(X)$ è una variabile aleatoria a valori in $[0, \infty)$ quasi certamente. Sia $G(c) = P_0(L(X) > c)$. È non crescente e continua a destra, con $G(c) \to 0$ al crescere di $c$. Sia $k = \inf\{c \ge 0 : G(c) \le \alpha\}$. Per continuità a destra, $G(k) \le \alpha$. Se $k > 0$, allora $G(c) > \alpha$ per $c < k$, quindi $P_0(L(X) \ge k) = \lim_{c \uparrow k} G(c) \ge \alpha$. Se $k = 0$, allora $P_0(L(X) \ge 0) = 1 \ge \alpha$. In tutti e due i casi $G(k) \le \alpha \le G(k) + P_0(L(X) = k)$. Poni $\gamma = \frac{\alpha - G(k)}{P_0(L(X) = k)}$ se il denominatore è positivo, e $\gamma = 0$ altrimenti. Allora $E_0 \phi^* = G(k) + \gamma P_0(L(X) = k) = \alpha$.
:::

::: lean thm:hyt-neyman-pearson
:::

Neyman e Pearson dimostrarono il risultato nel loro articolo del 1933, come metodo per trovare la regione migliore per un test di un'ipotesi semplice [@neyman1933]. L'articolo non lo nominò. Neyman cominciò a chiamarlo lemma nel 1938, e il nome **lemma di Neyman-Pearson** fu pubblicato nel 1945 [@miller2026n].

Il test $\phi^*$ è un test del rapporto di verosimiglianza: rifiuta dove l'ipotesi alternativa spiega i dati meglio dell'ipotesi nulla, per un fattore superiore a $k$. Un test con ampiezza $\alpha$ e potenza massima tra tutti i test di livello $\alpha$ è detto test migliore di livello $\alpha$. Il lemma dice che il test del rapporto di verosimiglianza lo è. La dimostrazione della @prop:hyt-no-two-sided-ump mostra di più: ogni test migliore coincide con $\phi^*$ fuori dall'insieme $\{L = k\}$, a meno di un insieme di probabilità 0.

## Tre esempi

::: example ex:hyt-np-normal (Una media normale)
Siano $X_1, \ldots, X_n$ indipendenti con legge $\mathcal N(\mu, 1)$, e testa $\mu = 0$ contro $\mu = \mu_1$, con $\mu_1 > 0$. Il rapporto è
$$ L(x) = \prod_{i=1}^n \frac{e^{-(x_i - \mu_1)^2/2}}{e^{-x_i^2/2}} = \exp\Bigl(n \mu_1 \bar x - \frac{n \mu_1^2}{2}\Bigr) , $$
una funzione crescente di $\bar x$. Quindi $L(x) > k$ esattamente quando $\bar x > c$ per qualche $c$, e l'ampiezza $\alpha$ determina $c = \frac{z_\alpha}{\sqrt n}$. Il test migliore è il test z della @prop:hyt-power-normal. Il valore di $\mu_1$ è sparito: lo stesso test è il migliore contro ogni $\mu_1 > 0$.
:::

::: example ex:hyt-np-scale (Due leggi normali nel piano)
Sia $X = (X_1, X_2)$ con coordinate indipendenti $\mathcal N(0, \sigma^2)$, e testa $\sigma = 1$ contro $\sigma = 2$. Con $r^2 = x_1^2 + x_2^2$,
$$ L(x) = \frac{\frac{1}{8\pi} e^{-r^2/8}}{\frac{1}{2\pi} e^{-r^2/2}} = \frac14 e^{3 r^2 / 8} , $$
che cresce in $r^2$. Gli insiemi di livello di $L$ sono circonferenze centrate nell'origine, e il test migliore rifiuta all'esterno di un disco. Sotto $H_0$, $r^2$ ha legge $\chi^2(2)$, con $P(r^2 > c) = e^{-c/2}$. L'ampiezza 0.05 dà $c = \chi^2_{2, 0.05} = 5.991$, un disco di raggio 2.448. Sotto $H_1$, $\frac{r^2}{4}$ ha legge $\chi^2(2)$, quindi la potenza è $e^{-5.991/8} = 0.473$. La @fig:hyt-np-region disegna la regione.
:::

::: figure fig:hyt-np-region {fig=p2-hyt-np-region width=0.6}
L'@ex:hyt-np-scale nel piano di $(x_1, x_2)$. Le circonferenze tratteggiate sono gli insiemi di livello del rapporto di verosimiglianza $L$. Il test migliore di ampiezza 0.05 accetta $\sigma = 1$ all'interno del disco ombreggiato di raggio 2.45 e rifiuta all'esterno.
:::

::: example ex:hyt-np-binomial (Una proporzione binomiale)
Sia $X$ binomiale con parametri 10 e $p$, e testa $p = \frac12$ contro $p = 0.8$. Il rapporto $L(x) = \frac{0.8^x \, 0.2^{10-x}}{0.5^{10}}$ cresce in $x$, quindi il test migliore rifiuta per $x$ grandi. Le ampiezze $P(X \ge c)$ sono 0.0547 per $c = 8$ e 0.0107 per $c = 9$, e nessun $c$ dà 0.05 (@fig:hyt-randomized). La parte 1 del lemma prende $k = L(8)$, rifiuta per $X \ge 9$, e rifiuta con probabilità
$$ \gamma = \frac{0.05 - 0.0107}{P(X = 8)} = \frac{0.0393}{0.04395} = 0.893 $$
quando $X = 8$. La potenza è $P_{0.8}(X \ge 9) + \gamma P_{0.8}(X = 8) = 0.3758 + 0.893 \cdot 0.3020 = 0.646$.
:::

::: figure fig:hyt-randomized {fig=p2-hyt-randomized width=1}
Le ampiezze $P(X \ge c)$ dei test per un conteggio binomiale con $n = 10$ e $p = \frac12$, per $c = 6, \ldots, 10$. I segmenti tra i punti sono le ampiezze dei test randomizzati che rifiutano per $X > c$ e con probabilità $\gamma$ per $X = c$. La linea tratteggiata a 0.05 incontra il segmento tra $c = 9$ e $c = 8$ in $\gamma = 0.893$.
:::

::: pitfall pit:hyt-randomization (Test randomizzati nella pratica)
Quasi nessuno rifiuterebbe un'ipotesi nulla per il risultato di un dado, e due persone con gli stessi dati potrebbero arrivare a conclusioni opposte. Nella pratica, riporta il valore p, oppure usa il test non randomizzato con ampiezza 0.0107 e dillo. Il test randomizzato è un strumento della teoria: fa sì che esista un test migliore per ogni $\alpha$, e la sua potenza è un limite superiore per i test non randomizzati.
:::

::: check chk:hyt-neyman-pearson
1. Sia $X$ con densità $f_\theta(x) = \theta x^{\theta - 1}$ su $(0, 1)$. Trova il test migliore di ampiezza 0.05 di $\theta = 1$ contro $\theta = 2$ da un'osservazione, e la sua potenza.
2. Nell'@ex:hyt-np-binomial, quali sono l'ampiezza e la potenza del test non randomizzato che rifiuta quando $X \ge 9$?
3. Perché la dimostrazione della parte 2 del lemma richiede $k \ge 0$?
:::
