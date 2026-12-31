---
title: Le disuguaglianze di Markov e Chebyshev
source: content/P1-probability/04-expectation/06-exp-inequalities.md
source_hash: "db721c0f"
translator: agent
reviewed_by: ""
---

In una città, il reddito mensile medio è di 2000 euro. Quale frazione delle persone può guadagnare 20000 euro o più? Se più di una persona su dieci guadagnasse tanto, il reddito di quelle persone porterebbe la media sopra $\frac{1}{10} \cdot 20000 = 2000$ euro, poiché nessuno guadagna meno di 0. Quindi al massimo una persona su dieci guadagna tanto. Sapevamo solo la media e abbiamo ottenuto una maggiorazione per una probabilità. Questa sezione trasforma l'argomento in due disuguaglianze.

## La disuguaglianza di Markov

::: theorem thm:markov-inequality (Disuguaglianza di Markov)
Sia $X \ge 0$ una variabile aleatoria e sia $a > 0$. Allora
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
Sia $A = \{X \ge a\}$. Per ogni esito, $a \mathbf{1}_A \le X$: su $A$ il primo membro è $a \le X$, e fuori da $A$ è $0 \le X$. Per monotonia e linearità (@thm:linearity-expectation), $a \, \mathbb{P}(A) = \mathbb{E}[a \mathbf{1}_A] \le \mathbb{E}[X]$. Dividi per $a$. Se $\mathbb{E}[X] = \infty$, l'enunciato vale comunque.
:::

::: lean thm:markov-inequality
:::

Per una densità $f$ la dimostrazione si legge così. In $\mathbb{E}[X] = \int_0^\infty x f(x) \, dx$, la parte su $[0, a)$ è almeno 0. La parte su $[a, \infty)$ è almeno $a \int_a^\infty f(x) \, dx = a \, \mathbb{P}(X \ge a)$. La @fig:exp-markov-bound confronta il limite con la coda vera.

::: figure fig:exp-markov-bound {fig=p1-markov-bound width=1}
La disuguaglianza di Markov per la legge esponenziale con media 1. (a) La densità, con la coda $\mathbb{P}(X \ge a)$ in grigio per $a = 2$. (b) La coda esatta $\mathbb{P}(X \ge a) = e^{-a}$ (colore) e la maggiorazione $\frac{1}{a}$ (in grigio). La maggiorazione sta sopra la coda per ogni $a > 0$, ed è inutile per $a \le 1$.
:::

È la migliore maggiorazione possibile se si usa solo la media. Sia $X$ uguale ad $a$ con probabilità $p$ e 0 altrimenti. Allora $\mathbb{E}[X] = ap$ e $\mathbb{P}(X \ge a) = p = \mathbb{E}[X]/a$: uguaglianza. La disuguaglianza richiede $X \ge 0$. Una variabile con tutti e due i segni e media 0, come $\pm 1$ con probabilità uguali, ha $\mathbb{P}(X \ge 1) = \frac12$, e $\mathbb{E}[X]/1 = 0$.

## La disuguaglianza di Chebyshev

La disuguaglianza di Markov applicata a $(X - \mu)^2$ limita la probabilità di una grande deviazione dalla media con la varianza.

::: theorem thm:chebyshev-inequality (Disuguaglianza di Chebyshev)
Sia $X$ una variabile aleatoria con $\mathbb{E}[X^2] < \infty$, con media $\mu$ e deviazione standard $\sigma$. Per ogni $t > 0$,
$$ \mathbb{P}(|X - \mu| \ge t) \le \frac{\operatorname{Var}(X)}{t^2} . $$
Con $t = k\sigma$ per $k > 0$ e $\sigma > 0$, questa diventa $\mathbb{P}(|X - \mu| \ge k\sigma) \le \frac{1}{k^2}$.
:::

::: proof
Gli eventi $\{|X - \mu| \ge t\}$ e $\{(X - \mu)^2 \ge t^2\}$ sono uguali. Applica il @thm:markov-inequality alla variabile $(X - \mu)^2 \ge 0$ e al numero $t^2$:
$$ \mathbb{P}\big((X - \mu)^2 \ge t^2\big) \le \frac{\mathbb{E}[(X - \mu)^2]}{t^2} = \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: lean thm:chebyshev-inequality
:::

Quindi una variabile sta entro 2 deviazioni standard dalla sua media con probabilità almeno $\frac34$, ed entro 3 con probabilità almeno $\frac89$. Queste maggiorazioni valgono per ogni legge con varianza. Per una data legge queste probabilità sono spesso molto più grandi, come mostra la @fig:exp-chebyshev-bound.

::: figure fig:exp-chebyshev-bound {fig=p1-chebyshev-bound width=1}
La disuguaglianza di Chebyshev per la legge normale standard. (a) Le due code oltre $\pm k\sigma$, in grigio per $k = 1.5$. (b) La probabilità $\mathbb{P}(|X - \mu| \ge k\sigma)$ per la legge normale (colore), per la legge uniforme (tratteggiata) e la maggiorazione $\frac{1}{k^2}$ (in grigio). La maggiorazione sta sopra tutte e due le curve, e ne è lontana.
:::

La maggiorazione $\frac{1}{k^2}$ non si può migliorare per tutte le leggi insieme. Per $k \ge 1$, sia $X$ uguale a $-k$ e $k$, ognuno con probabilità $\frac{1}{2k^2}$, e 0 altrimenti. Allora $\mu = 0$, $\operatorname{Var}(X) = k^2 \cdot \frac{1}{k^2} = 1$, e $\mathbb{P}(|X| \ge k) = \frac{1}{k^2}$.

## Usi

::: example ex:exp-chebyshev-worked (Un esempio svolto: un tempo di attesa)
Un tempo di attesa $X$ è esponenziale con media 10 minuti. Limita $\mathbb{P}(X \ge 30)$ con ogni disuguaglianza e confronta con il valore vero.

Markov: $\mathbb{P}(X \ge 30) \le \frac{10}{30} = \frac13$. Chebyshev: la varianza è $10^2 = 100$ (@ex:exp-variance-examples), e $X \ge 30$ implica $|X - 10| \ge 20$, quindi $\mathbb{P}(X \ge 30) \le \frac{100}{400} = \frac14$. Il valore vero è $e^{-3} \approx 0.050$. Tutte e due le maggiorazioni sono vere e tutte e due sono deboli. Usano solo uno o due numeri della legge, e valgono per tutte le leggi con questi numeri.
:::

Il risultato successivo usa la disuguaglianza di Chebyshev per dimostrare un fatto che abbiamo usato in modo informale: una variabile senza dispersione è una costante.

::: proposition prop:exp-variance-zero (Varianza nulla)
Sia $\mathbb{E}[X^2] < \infty$. Allora $\operatorname{Var}(X) = 0$ esattamente quando $\mathbb{P}(X = \mu) = 1$, dove $\mu = \mathbb{E}[X]$.
:::

::: proof
Se $\mathbb{P}(X = \mu) = 1$, allora $(X - \mu)^2$ vale 0 con probabilità 1, e la sua media è 0. Viceversa, sia $\operatorname{Var}(X) = 0$. Per il @thm:chebyshev-inequality, $\mathbb{P}(|X - \mu| \ge \frac1n) \le 0$ per ogni $n \ge 1$. Gli eventi $\{|X - \mu| \ge \frac1n\}$ crescono con $n$, e la loro unione è $\{X \ne \mu\}$. Per la continuità della probabilità (@thm:continuity-of-probability), $\mathbb{P}(X \ne \mu) = \lim_n 0 = 0$.
:::

::: lean prop:exp-variance-zero
:::

Nel Capitolo 10, la disuguaglianza di Chebyshev applicata alla media di $n$ prove indipendenti dimostra la legge debole dei grandi numeri. La media delle prove è vicina al valore atteso con probabilità vicina a 1.

::: pitfall pit:exp-bounds-above-one (Una maggiorazione più grande di 1 non dice niente)
Per $k \le 1$, la maggiorazione $\frac{1}{k^2}$ è almeno 1, e non dice niente. Allo stesso modo, la maggiorazione di Markov non dice niente per $a \le \mathbb{E}[X]$. Controlla inoltre la condizione $X \ge 0$ prima di usare la disuguaglianza di Markov, e la condizione $\mathbb{E}[X^2] < \infty$ prima di usare la disuguaglianza di Chebyshev.
:::

::: check chk:exp-inequalities
1. Il tempo $T$ che uno studente impiega a finire un esame ha media 60 minuti. Limita la probabilità che uno studente impieghi 2 ore o più.
2. Una variabile ha media 50 e deviazione standard 5. Dai un limite inferiore per $\mathbb{P}(40 < X < 60)$.
3. Perché la disuguaglianza di Markov non vale per una variabile che assume valori negativi? Fai un esempio.
:::
