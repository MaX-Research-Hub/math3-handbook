---
title: Maggiorazioni di Chernoff e disuguaglianza di Hoeffding
source: content/P1-probability/10-laws-of-large-numbers/03-lln-exponential-bounds.md
source_hash: "f8c4ad20"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata 100 volte. Qual è la probabilità di ottenere 60 teste o più? La disuguaglianza di Chebyshev dà la maggiorazione $\frac{25}{100} = 0.25$, poiché $|S_{100} - 50| \ge 10$ e $\operatorname{Var}(S_{100}) = 25$. Il valore esatto è $0.028$. Con 1000 lanci e 600 teste o più, Chebyshev dà $0.025$, e il valore esatto è circa $1.4 \cdot 10^{-10}$. La maggiorazione è debole e peggiora al crescere di $n$: diminuisce come $\frac1n$, mentre la probabilità vera diminuisce esponenzialmente. Questa sezione dà maggiorazioni di tipo esponenziale, quello giusto.

## Il metodo di Chernoff

La disuguaglianza di Markov applicata a $X$ dà una maggiorazione debole, applicata a $(X - \mu)^2$ dà la maggiorazione di Chebyshev, e applicata a una potenza più alta dà una maggiorazione migliore per grandi deviazioni. La scelta migliore è una funzione esponenziale. Per ogni $t > 0$ la funzione $x \mapsto e^{tx}$ è crescente, quindi $\{X \ge a\} = \{e^{tX} \ge e^{ta}\}$.

::: theorem thm:chernoff-bound (Maggiorazione di Chernoff)
Sia $X$ una variabile aleatoria, sia $a \in \mathbb{R}$ e sia $M(t) = \mathbb{E}[e^{tX}]$ la sua funzione generatrice dei momenti (@def:mgf). Per ogni $t \ge 0$ con $M(t) < \infty$,
$$ \mathbb{P}(X \ge a) \le e^{-ta} M(t) , \qquad \text{quindi} \qquad \mathbb{P}(X \ge a) \le \inf_{t \ge 0} e^{-ta} M(t) . $$
Sia $S_n$ la somma di $n$ copie indipendenti e identicamente distribuite di $X$. Allora
$$ \mathbb{P}(S_n \ge na) \le \Big( \inf_{t \ge 0} e^{-ta} M(t) \Big)^n . $$
:::

::: proof
Per $t = 0$ la maggiorazione è $1$. Per $t > 0$, applica la disuguaglianza di Markov (@thm:markov-inequality) alla variabile $e^{tX} > 0$ e al numero $e^{ta}$:
$$ \mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta}) \le \frac{\mathbb{E}[e^{tX}]}{e^{ta}} = e^{-ta} M(t) . $$
Il primo membro non dipende da $t$, quindi è al più l'estremo inferiore rispetto a $t$. Per la somma, la funzione generatrice dei momenti di $S_n$ è $M(t)^n$ (@thm:mgf-sum-independent). Quindi $\mathbb{P}(S_n \ge na) \le e^{-tna} M(t)^n = (e^{-ta} M(t))^n$ per ogni $t \ge 0$, e prendiamo l'estremo inferiore dentro la potenza.
:::

::: lean thm:chernoff-bound
:::

La maggiorazione per $S_n$ ha la forma $e^{-n I(a)}$, dove $I(a) = -\ln \inf_{t \ge 0} e^{-ta} M(t)$. Quando $a > \mathbb{E}[X]$ e $M$ è finita vicino a 0, si può dimostrare che $I(a) > 0$, quindi la maggiorazione diminuisce esponenzialmente in $n$.

::: example ex:lln-chernoff-coin (Maggiorazione di Chernoff per il lancio di monete)
Sia $X$ una variabile di Bernoulli con $\mathbb{P}(X = 1) = p$, quindi $M(t) = 1 - p + p e^t$, e sia $p < a < 1$. Minimizziamo $g(t) = -ta + \ln(1 - p + pe^t)$. La derivata
$$ g'(t) = -a + \frac{pe^t}{1 - p + pe^t} $$
è nulla quando $pe^t (1 - a) = a(1 - p)$, cioè per $e^t = \frac{a(1-p)}{p(1-a)}$, che è maggiore di 1 poiché $a > p$. Lì $1 - p + pe^t = \frac{1-p}{1-a}$, e
$$ e^{-ta} M(t) = \Big(\frac{p}{a}\Big)^{a} \Big(\frac{1-p}{1-a}\Big)^{1-a} = e^{-D(a \,\|\, p)}, \qquad D(a \,\|\, p) = a \ln \frac{a}{p} + (1 - a) \ln \frac{1-a}{1-p} . $$
Quindi il numero $S_n$ di successi in $n$ prove soddisfa $\mathbb{P}(S_n \ge na) \le e^{-n D(a \,\|\, p)}$. Per una moneta equilibrata e $a = 0.6$, $D(0.6 \,\|\, 0.5) = 0.6 \ln 1.2 + 0.4 \ln 0.8 \approx 0.0201$. Quindi $\mathbb{P}(S_{100} \ge 60) \le e^{-2.01} \approx 0.13$, e $\mathbb{P}(S_{1000} \ge 600) \le e^{-20.1} \approx 1.8 \cdot 10^{-9}$.
:::

Il numero $D(a \,\|\, p)$ è l'entropia relativa della moneta con probabilità di testa $a$ rispetto alla moneta con probabilità $p$. Torna in statistica e in teoria dell'informazione. La @fig:lln-chernoff confronta le maggiorazioni con la coda esatta. Su scala logaritmica la coda esatta e la maggiorazione di Chernoff sono quasi rette parallele: diminuiscono allo stesso tasso esponenziale, e la maggiorazione è troppo grande solo di un fattore che cresce come $\sqrt n$.

::: figure fig:lln-chernoff {fig=p1-chebyshev-vs-chernoff width=1}
La probabilità $\mathbb{P}(S_n \ge 0.6\,n)$ per $n$ lanci di una moneta equilibrata, su scala logaritmica, in funzione di $n$ da 10 a 1000. Il valore esatto (punti colorati), la maggiorazione di Chernoff $e^{-n D(0.6 \| 0.5)}$ (linea continua), la maggiorazione di Hoeffding $e^{-0.02\,n}$ (tratteggiata) e la maggiorazione di Chebyshev $\frac{25}{n}$ (in grigio). I primi tre decrescono a un tasso esponenziale quasi identico, e le due maggiorazioni quasi coincidono. La maggiorazione di Chebyshev decresce come $\frac1n$.
:::

## Disuguaglianza di Hoeffding

La maggiorazione di Chernoff richiede la funzione generatrice dei momenti, e l'estremo inferiore è spesso difficile da calcolare. Per variabili limitate esiste una maggiorazione semplice che vale per tutte le distribuzioni. Si basa su un lemma su una variabile limitata.

::: lemma lem:lln-hoeffding-lemma (Lemma di Hoeffding)
Sia $X$ una variabile aleatoria con $a \le X \le b$ e $\mathbb{E}[X] = 0$. Allora per ogni $t \in \mathbb{R}$,
$$ \mathbb{E}[e^{tX}] \le e^{t^2 (b - a)^2 / 8} . $$
:::

::: proof
Se $a = b$, allora $X = 0$ e tutti e due i membri valgono 1. Sia $a < b$. Poiché $\mathbb{E}[X] = 0$, si ha $a \le 0 \le b$. La funzione $x \mapsto e^{tx}$ è convessa, quindi su $[a, b]$ sta sotto la propria corda:
$$ e^{tx} \le \frac{b - x}{b - a} e^{ta} + \frac{x - a}{b - a} e^{tb} \qquad (a \le x \le b) . $$
Poni $x = X$ e prendi i valori attesi. Con $\mathbb{E}[X] = 0$ e $p = \frac{-a}{b - a} \in [0, 1]$, si ottiene
$$ \mathbb{E}[e^{tX}] \le (1 - p) e^{ta} + p e^{tb} = e^{ta} (1 - p + p e^{t(b - a)}) . $$
Sia $h = t(b - a)$. Allora $ta = -ph$ e il secondo membro è $e^{L(h)}$ con $L(h) = -ph + \ln(1 - p + pe^h)$. Si ha $L(0) = 0$ e
$$ L'(h) = -p + q(h), \qquad L''(h) = q(h)\big(1 - q(h)\big), \qquad \text{dove } q(h) = \frac{pe^h}{1 - p + pe^h} \in [0, 1] . $$
Quindi $L'(0) = 0$ e $L''(h) \le \frac14$, poiché $q(1 - q) \le \frac14$ per ogni $q \in [0, 1]$. Per il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), $L(h) = L(0) + L'(0) h + \frac12 L''(\xi) h^2 \le \frac{h^2}{8}$ per un opportuno $\xi$ compreso tra 0 e $h$. Quindi $\mathbb{E}[e^{tX}] \le e^{h^2/8} = e^{t^2 (b-a)^2/8}$.
:::

::: lean lem:lln-hoeffding-lemma
:::

::: theorem thm:hoeffding (Disuguaglianza di Hoeffding)
Siano $X_1, \ldots, X_n$ variabili aleatorie indipendenti con $a_i \le X_i \le b_i$, e sia $S_n = X_1 + \cdots + X_n$. Allora per ogni $s > 0$,
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le \exp\Big( -\frac{2 s^2}{\sum_{i=1}^n (b_i - a_i)^2} \Big) , $$
e la stessa maggiorazione vale per $\mathbb{P}(S_n - \mathbb{E}[S_n] \le -s)$. In particolare, se le $X_i$ sono i.i.d. con valori in $[a, b]$ e media $\mu$, allora per ogni $\varepsilon > 0$,
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le 2 \exp\Big( -\frac{2 n \varepsilon^2}{(b - a)^2} \Big) . $$
:::

::: proof
Sia $Y_i = X_i - \mathbb{E}[X_i]$. Allora $\mathbb{E}[Y_i] = 0$, e $Y_i$ appartiene a un intervallo di lunghezza $b_i - a_i$. Le $Y_i$ sono indipendenti, quindi per il @thm:expectation-product-independent e il @lem:lln-hoeffding-lemma, per $t > 0$,
$$ \mathbb{E}\big[e^{t(S_n - \mathbb{E}[S_n])}\big] = \prod_{i=1}^n \mathbb{E}[e^{tY_i}] \le \exp\Big( \frac{t^2}{8} \sum_{i=1}^n (b_i - a_i)^2 \Big) . $$
Scrivi $c = \sum_i (b_i - a_i)^2$. Come nella dimostrazione del @thm:chernoff-bound,
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le e^{-ts} \, e^{t^2 c / 8} . $$
L'esponente $-ts + \frac{t^2 c}{8}$ è minimo per $t = \frac{4s}{c}$, dove vale $-\frac{2s^2}{c}$. Per la coda inferiore, applica il risultato alle variabili $-X_i$. Per la media, poni $s = n\varepsilon$ e $c = n(b-a)^2$, e somma le maggiorazioni delle due code.
:::

::: lean thm:hoeffding
:::

Per una moneta equilibrata, $a = 0$, $b = 1$ e $\varepsilon = 0.1$ danno $\mathbb{P}(S_n \ge 0.6\,n) \le e^{-0.02\,n}$. Questa è la linea tratteggiata della @fig:lln-chernoff, leggermente sopra la maggiorazione di Chernoff, con lo stesso tipo di decadimento.

## Barre d'errore per una media

La disuguaglianza di Hoeffding si trasforma in una barra d'errore. Siano le $X_i$ i.i.d. con valori in $[a, b]$. Poniamo il secondo membro del @thm:hoeffding uguale a un rischio $\delta$ e risolviamo rispetto a $\varepsilon$:
$$ \varepsilon_n = (b - a) \sqrt{\frac{\ln(2/\delta)}{2n}} . $$
Allora $\mathbb{P}(|\overline{X}_n - \mu| < \varepsilon_n) \ge 1 - \delta$. L'intervallo $(\overline{X}_n - \varepsilon_n, \overline{X}_n + \varepsilon_n)$ è calcolato dai dati e contiene la media sconosciuta $\mu$ con probabilità almeno $1 - \delta$. È un intervallo di confidenza, una nozione che si sviluppa nel Capitolo 11 e in P2. La @fig:lln-hoeffding-band mostra questi intervalli lungo una singola esecuzione.

::: figure fig:lln-hoeffding-band {fig=p1-hoeffding-band width=1}
Una singola esecuzione di $n$ prove con probabilità di successo $0.3$, per $n$ fino a 2000. La curva colorata è la frazione di successi $\overline{X}_n$. La banda colorata è $\overline{X}_n \pm \varepsilon_n$ dalla disuguaglianza di Hoeffding con $\delta = 0.05$. Le curve grigie tratteggiate sono la banda più larga dalla disuguaglianza di Chebyshev con lo stesso rischio. La linea orizzontale è la media vera $0.3$.
:::

Confronta le due maggiorazioni a parità di rischio. La disuguaglianza di Chebyshev con $\sigma^2 \le \frac{(b-a)^2}{4}$ dà la semilarghezza $\frac{b-a}{2\sqrt{n\delta}}$. Per $\delta = 0.05$ il fattore di $\frac{b-a}{\sqrt n}$ è $2.24$ per Chebyshev e $1.36$ per Hoeffding. Per $\delta = 0.001$ è $15.8$ per Chebyshev e $1.95$ per Hoeffding. Rischi piccoli costano poco con Hoeffding, perché il rischio entra attraverso $\sqrt{\ln(2/\delta)}$, non attraverso $\frac{1}{\sqrt\delta}$.

::: example ex:lln-poll-hoeffding (Di nuovo il sondaggio)
Per il sondaggio dell'@ex:lln-poll, ogni risposta appartiene a $[0, 1]$. La disuguaglianza di Hoeffding con $\varepsilon = 0.03$ e $\delta = 0.05$ richiede
$$ 2 e^{-2n \cdot 0.03^2} \le 0.05 , \qquad n \ge \frac{\ln 40}{2 \cdot 0.0009} \approx 2049.4 , $$
quindi bastano 2050 persone, contro le 5556 di Chebyshev. Il teorema del limite centrale del Capitolo 11 porta questo valore a circa 1068.
:::

::: pitfall pit:lln-fixed-n (Un intervallo, un n)
La garanzia «l'intervallo contiene $\mu$ con probabilità almeno $1 - \delta$» vale per un singolo $n$ fissato in anticipo. Se osservi l'intervallo a ogni $n$ e ti fermi al primo $n$ che ti piace, la garanzia non vale più. Su molti $n$, prima o poi l'intervallo non contiene $\mu$ con probabilità molto maggiore di $\delta$. Controlla inoltre le condizioni: la disuguaglianza di Hoeffding richiede variabili limitate con estremi noti, e la maggiorazione di Chernoff richiede una funzione generatrice dei momenti finita.
:::

::: check chk:lln-exponential-bounds
1. Usa la disuguaglianza di Hoeffding per limitare la probabilità che 1000 lanci di una moneta equilibrata diano al massimo 450 teste.
2. Perché la dimostrazione del @thm:chernoff-bound richiede $t \ge 0$? Che cosa dà lo stesso ragionamento con $t < 0$?
3. Un programma Monte Carlo fa la media di $n$ valori in $[0, 1]$. Quanto deve essere grande $n$ perché la barra d'errore sia di $\pm 0.001$ con rischio $10^{-6}$, per la disuguaglianza di Hoeffding?
:::
