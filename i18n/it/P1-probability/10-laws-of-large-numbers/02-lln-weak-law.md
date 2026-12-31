---
title: La legge debole dei grandi numeri
source: content/P1-probability/10-laws-of-large-numbers/02-lln-weak-law.md
source_hash: "9c538ea3"
translator: agent
reviewed_by: ""
---

Una fabbrica riempie sacchi di riso. Il peso di un sacco è casuale, con media $\mu$ e deviazione standard 4 grammi. Un ispettore pesa 100 sacchi e calcola il loro peso medio. Quanto può allontanarsi questa media da $\mu$? Anche la media di 100 pesi è casuale. Il suo valore atteso è $\mu$ e la sua dispersione è molto minore della dispersione di un singolo sacco: gli errori di sacchi diversi si compensano in parte. Questa sezione misura la dispersione di una media e dimostra che tende a 0.

## La media di copie indipendenti

Quasi tutto questo capitolo riguarda una successione $X_1, X_2, \ldots$ di variabili aleatorie indipendenti (@def:independent-random-variables) con la stessa distribuzione. Diciamo che le $X_i$ sono i.i.d., abbreviazione di indipendenti e identicamente distribuite. Pensa alle $X_i$ come al risultato della prova numero $i$ di un esperimento ripetuto nelle stesse condizioni. Scriviamo
$$ S_n = X_1 + X_2 + \cdots + X_n , \qquad \overline{X}_n = \frac{S_n}{n} . $$
La **media campionaria** $\overline{X}_n$ è la media dei primi $n$ risultati. Se $\mathbb{E}[X_1^2] < \infty$, poni $\mu = \mathbb{E}[X_1]$ e $\sigma^2 = \operatorname{Var}(X_1)$. Per linearità (@thm:linearity-expectation), $\mathbb{E}[S_n] = n\mu$. Le varianze di variabili indipendenti si sommano (@thm:variance-of-sum), quindi $\operatorname{Var}(S_n) = n\sigma^2$. Allora le regole per la varianza (@prop:variance-formula) danno
$$ \mathbb{E}[\overline{X}_n] = \mu , \qquad \operatorname{Var}(\overline{X}_n) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
La deviazione standard della media campionaria è $\frac{\sigma}{\sqrt n}$. Per i sacchi di riso, la media di 100 pesi ha deviazione standard $\frac{4}{10} = 0.4$ grammi.

## Il teorema

::: theorem thm:weak-law (La legge debole dei grandi numeri)
Siano $X_1, X_2, \ldots$ variabili aleatorie i.i.d. con $\mathbb{E}[X_1^2] < \infty$, media $\mu$ e varianza $\sigma^2$. Allora per ogni $\varepsilon > 0$ e ogni $n \ge 1$,
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le \frac{\sigma^2}{n \varepsilon^2} . $$
In particolare $\overline{X}_n \xrightarrow{\mathbb{P}} \mu$.
:::

::: proof
Applica la disuguaglianza di Chebyshev (@thm:chebyshev-inequality) a $\overline{X}_n$, che ha media $\mu$ e varianza $\frac{\sigma^2}{n}$. La maggiorazione tende a 0 per $n \to \infty$.
:::

::: lean thm:weak-law
:::

La dimostrazione usa solo due fatti: ogni $X_i$ ha media $\mu$, e $\operatorname{Var}(S_n) \le n\sigma^2$. Quindi la stessa dimostrazione funziona anche quando le $X_i$ sono solo a due a due non correlate, con la stessa media e varianze al più $\sigma^2$ (@exr:lln-uncorrelated). Aleksandr Chinchin nel 1929 dimostrò che per variabili i.i.d. la legge debole richiede solo una media finita, senza varianza [@khinchin1929]. La dimostrazione tronca ogni $X_i$ a un livello che cresce con $n$, ed è nell'@exr:lln-truncation.

Per le prove bernoulliane il teorema è il teorema di Bernoulli del 1713. Sia $X_i$ uguale a 1 quando la prova $i$ è un successo e a 0 altrimenti, con $\mathbb{P}(X_i = 1) = p$. Allora $\overline{X}_n$ è la frazione di successi, $\mu = p$ e $\sigma^2 = p(1 - p) \le \frac14$. Quindi
$$ \mathbb{P}\big(|\overline{X}_n - p| \ge \varepsilon\big) \le \frac{p(1-p)}{n\varepsilon^2} \le \frac{1}{4n\varepsilon^2} . $$
La frazione di successi è vicina a $p$ con alta probabilità. La @fig:lln-many-paths mostra 40 esecuzioni di $n$ lanci di una moneta equilibrata. La maggior parte dei percorsi resta dentro l'imbuto che la maggiorazione dà, e l'imbuto si stringe come $\frac{1}{\sqrt n}$.

::: figure fig:lln-many-paths {fig=p1-many-paths width=1}
Quaranta esecuzioni della frazione di teste di una moneta equilibrata, per $n$ fino a 2000. Le curve grigie sono $\frac12 \pm \frac{1}{2\sqrt{0.1\, n}}$: per la legge debole, per ogni $n$ la frazione è fuori da queste curve con probabilità al più 0.1. Al crescere di $n$ i percorsi sono sempre meno dispersi, come $\frac{1}{\sqrt n}$.
:::

## Dimensioni del campione

La maggiorazione del @thm:weak-law risponde alla domanda «quante prove mi servono?». Fissa un errore $\varepsilon$ e un rischio $\delta$. Se $\frac{\sigma^2}{n\varepsilon^2} \le \delta$, allora $\overline{X}_n$ è entro $\varepsilon$ da $\mu$ con probabilità almeno $1 - \delta$. Quindi bastano $n \ge \frac{\sigma^2}{\delta \varepsilon^2}$ prove.

::: example ex:lln-poll (Un esempio svolto: un sondaggio)
Un sondaggio interroga $n$ persone, scelte a caso, e chiede se sono d'accordo con un progetto. La frazione $p$ di sostenitori nella popolazione è sconosciuta. Quanto deve essere grande $n$ perché la frazione nel campione sia entro 3 punti percentuali da $p$ con probabilità almeno del 95%?

Ogni risposta è una prova bernoulliana con probabilità di successo $p$. Non conosciamo $p$, ma $p(1-p) \le \frac14$ per ogni $p$. Con $\varepsilon = 0.03$ e $\delta = 0.05$ la maggiorazione richiede
$$ n \ge \frac{1}{4 \cdot 0.03^2 \cdot 0.05} = 5555.6 , $$
quindi bastano 5556 persone. I sondaggi reali intervistano circa 1000-2000 persone. La disuguaglianza di Chebyshev è debole, e la @sec:lln-exponential-bounds e il Capitolo 11 danno dimensioni del campione migliori a parità di garanzia.
:::

::: example ex:lln-dice (La media di 600 dadi)
Un dado equilibrato ha media $\frac72$ e varianza $\frac{35}{12}$. Lancialo 600 volte. La legge debole con $\varepsilon = \frac12$ dà
$$ \mathbb{P}\big(|\overline{X}_{600} - 3.5| \ge 0.5\big) \le \frac{35/12}{600 \cdot 0.25} \approx 0.019 . $$
Quindi la media dei lanci appartiene a $(3, 4)$ con probabilità almeno $0.98$.
:::

## Che cosa la legge non dice

La legge debole richiede una media. La legge di Cauchy del Capitolo 4 non ne ha, e la media di $n$ variabili di Cauchy standard indipendenti ha di nuovo la legge di Cauchy standard (@sec:exp-densities). Quindi questa media è fuori da $[-1, 1]$ con probabilità $\frac12$ per ogni $n$, e non si stabilizza su nessun valore (@fig:exp-cauchy).

La legge debole richiede anche indipendenza, o almeno poca correlazione. Sia $X_1$ uguale a 0 o a 1 con probabilità $\frac12$ ognuna, e poni $X_n = X_1$ per ogni $n$. Ogni $X_n$ ha media $\frac12$, ma $\overline{X}_n = X_1$ vale 0 o 1. Le copie di un solo risultato non danno informazione nuova.

::: pitfall pit:lln-no-compensation (La moneta non compensa)
Dopo dieci teste di fila, la croce non è «in ritardo». I lanci sono indipendenti, quindi il lancio successivo dà testa con probabilità $\frac12$, qualunque cosa sia venuta prima. La legge dei grandi numeri non dice che il numero di teste $S_n$ torni verso $\frac{n}{2}$. Anzi, $S_n - \frac{n}{2}$ ha deviazione standard $\frac{\sqrt n}{2}$, che cresce. La frazione $\frac{S_n}{n}$ si stabilizza perché l'eccesso iniziale è diviso da un $n$ crescente, non perché viene corretto. Dieci teste in più cambiano la frazione dopo un milione di lanci di $10^{-5}$.
:::

::: check chk:lln-weak-law
1. I pesi dei sacchi hanno deviazione standard 4 grammi. Quanti sacchi deve pesare l'ispettore perché il peso medio sia entro 1 grammo da $\mu$ con probabilità almeno 0.99, per il @thm:weak-law?
2. La legge debole vale per variabili di Poisson i.i.d.? Per variabili di Cauchy i.i.d.?
3. Una roulette ha mostrato rosso 8 volte di fila. Un giocatore dice: «ora il nero è più probabile, per la legge dei grandi numeri.» Che cosa c'è di sbagliato?
:::
