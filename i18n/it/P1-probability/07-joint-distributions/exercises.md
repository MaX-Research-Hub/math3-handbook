---
title: Esercizi
source: content/P1-probability/07-joint-distributions/exercises.md
source_hash: "9209570e"
translator: agent
reviewed_by: ""
---

::: exercise exr:jd-table-marginals {level=1}
Una coppia $(X, Y)$ ha la funzione di massa congiunta nella tabella seguente.

| | $X = 0$ | $X = 1$ | $X = 2$ |
| --- | --- | --- | --- |
| $Y = 0$ | 0.1 | 0.2 | 0.1 |
| $Y = 1$ | 0.2 | 0.3 | 0.1 |

1. Trova le funzioni di massa marginali di $X$ e $Y$.
2. Sono $X$ e $Y$ indipendenti?
3. Calcola $\mathbb{P}(X > Y)$ e $\operatorname{Cov}(X, Y)$.
:::

::: exercise exr:jd-cdf-rectangle {level=1}
Una coppia $(X, Y)$ a valori in $[0, 1]^2$ ha la funzione di ripartizione congiunta $F(x, y) = \frac12 xy(x + y)$ per $0 \le x, y \le 1$.

1. Trova la funzione di ripartizione marginale $F_X$.
2. Calcola $\mathbb{P}(\frac12 < X \le 1, \ \frac12 < Y \le 1)$ con la formula del rettangolo del @thm:jd-joint-cdf-properties.
3. Calcola $\frac{\partial^2 F}{\partial x \, \partial y}$ e confronta il risultato con l'@ex:jd-x-plus-y.
:::

::: exercise exr:jd-factor-check {level=1}
Per ogni densità congiunta, trova le densità marginali e stabilisci se $X$ e $Y$ sono indipendenti.

1. $f(x, y) = e^{-x-y}$ per $x, y > 0$.
2. $f(x, y) = 8xy$ per $0 < x < y < 1$.
3. $f(x, y) = \frac14 (1 + xy)$ per $-1 \le x, y \le 1$.
:::

::: exercise exr:jd-exponential-sum {level=2}
Siano $X$ e $Y$ indipendenti con legge $\operatorname{Exp}(\lambda)$, con densità $\lambda e^{-\lambda x}$ per $x > 0$.

1. Dimostra con il @thm:convolution-density che $X + Y$ ha densità $\lambda^2 s e^{-\lambda s}$ per $s > 0$.
2. Dimostra per induzione che una somma di $n$ variabili indipendenti $\operatorname{Exp}(\lambda)$ ha densità $\lambda^n s^{n-1} e^{-\lambda s} / (n-1)!$ per $s > 0$, la densità gamma della @def:gamma-law.
3. Una lampada ha durata $\operatorname{Exp}(1)$ in anni, ed è disponibile una lampada di riserva. Calcola la probabilità che le due lampade insieme durino più di 3 anni.
:::

::: exercise exr:jd-indicator-covariance {level=2}
Un'urna contiene $N$ palline, di cui $K$ rosse. Estrai $n \le N$ palline senza reimmissione, e sia $I_i$ l'indicatrice dell'evento che l'$i$-esima estrazione dà una pallina rossa, con $p = K/N$.

1. Dimostra che $\mathbb{P}(I_i = 1) = p$ e $\mathbb{P}(I_i = 1, I_j = 1) = \frac{K(K-1)}{N(N-1)}$ per $i \ne j$.
2. Calcola $\operatorname{Cov}(I_i, I_j)$ per $i \ne j$. Perché è negativa?
3. Deduci la varianza $np(1-p) \frac{N-n}{N-1}$ della legge ipergeometrica dal @thm:variance-of-sum.
:::

::: exercise exr:jd-min-max {level=2}
Siano $U$ e $V$ indipendenti e uniformi su $[0, 1]$, e sia $m = \min(U, V)$ e $M = \max(U, V)$.

1. Calcola $\mathbb{E}[m]$ e $\mathbb{E}[M]$ con la densità dell'@ex:jd-min-max-density.
2. Dimostra che $mM = UV$ e calcola $\operatorname{Cov}(m, M)$.
3. Calcola $\operatorname{Var}(m)$ e $\rho(m, M)$.
:::

::: exercise exr:jd-binomial-sum {level=2}
Siano $X \sim \operatorname{Bin}(m, p)$ e $Y \sim \operatorname{Bin}(n, p)$ indipendenti.

1. Dimostra che $X + Y \sim \operatorname{Bin}(m + n, p)$ con la @prop:jd-convolution-pmf e l'identità $\sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j}$.
2. Dimostra l'identità contando i modi di scegliere $j$ persone tra $m$ donne e $n$ uomini.
3. Spiega il risultato con $m + n$ prove indipendenti.
:::

::: exercise exr:jd-lean-covariance {level=2 lean=true}
In Mathlib, `cov[X, Y; μ]` è la covarianza, e `ProbabilityTheory.IndepFun.covariance_eq_zero` è la parte 4 della @prop:jd-covariance-rules. Completa la dimostrazione. Poi spiega le ipotesi `MemLp X 2 μ` e `MemLp Y 2 μ` a parole, usando il linguaggio di questo capitolo.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  sorry
```
:::

::: lean exr:jd-lean-covariance
:::

::: exercise exr:jd-bertrand-sim {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/bertrand`.

1. Esegui `Simulate` per i tre modelli con $10^6$ corde, e confronta i risultati con la tabella della @sec:jd-change-of-variables.
2. Aggiungi un quarto modello: scegli un punto uniformemente nel disco e una direzione uniformemente in $[0, \pi)$, in modo indipendente, e prendi la corda per il punto in quella direzione. Stima la probabilità di una corda lunga.
3. Dimostra che nel quarto modello la distanza della corda dal centro è $R \lvert \sin \Phi \rvert$. Qui $R$ è la distanza del punto dal centro e $\Phi$ è l'angolo tra la direzione e il raggio. Calcola esattamente la probabilità di una corda lunga e confrontala con la parte 2.
:::

::: exercise exr:jd-convolution-general {level=3}
Sia $(X, Y)$ con densità congiunta $f$, non per forza un prodotto.

1. Dimostra che $S = X + Y$ ha densità $f_S(s) = \int_{-\infty}^{\infty} f(x, s - x) \, dx$. Segui la dimostrazione del @thm:convolution-density.
2. Per $f(x, y) = x + y$ su $[0, 1]^2$, mostra che $f_S(s) = s^2$ per $0 \le s \le 1$ e $f_S(s) = s(2 - s)$ per $1 \le s \le 2$.
3. Verifica che l'integrale di $f_S$ è 1, e calcola $\mathbb{E}[S]$ in due modi.
:::

::: exercise exr:jd-uncorrelated-dependent {level=3}
1. Sia $\Theta$ uniforme su $[0, 2\pi)$, $X = \cos \Theta$ e $Y = \sin \Theta$. Mostra che $X$ e $Y$ sono non correlate ma dipendenti.
2. Siano $X$ e $Y$ due variabili con due soli valori ognuna. Dimostra che se $X$ e $Y$ sono non correlati, allora sono indipendenti.
3. Trova due variabili con tre valori ognuna che siano non correlate ma dipendenti.
:::

::: exercise exr:jd-ratio-cauchy {level=3}
(Collegamento con N2, facoltativo.) Siano $X$ e $Y$ indipendenti e normali standard.

1. Scrivi $(X, Y)$ in coordinate polari come nella @sec:jd-change-of-variables. Mostra che $Y / X = \tan \Theta$, con $\Theta$ uniforme su $[0, 2\pi)$.
2. Deduci che $Y / X$ ha la densità di Cauchy $\frac{1}{\pi (1 + t^2)}$ della @def:cauchy-law.
3. La legge di Cauchy non ha media. Spiega perché il rapporto di due variabili con media può non avere media.
:::

::: exercise exr:jd-ellipse-probability {level=3}
(Collegamento con N2, facoltativo.) Sia $(X, Y)$ con la distribuzione normale bivariata standard con correlazione $\rho$, e sia $c > 0$.

1. Sia $W = (Y - \rho X) / \sqrt{1 - \rho^2}$. Mostra che $X$ e $W$ sono indipendenti e normali standard, con la parte 3 della @prop:jd-bivariate-normal.
2. Mostra che $x^2 - 2\rho xy + y^2 = (1 - \rho^2)(x^2 + w^2)$ per $w = (y - \rho x)/\sqrt{1 - \rho^2}$.
3. Dimostra che l'ellisse $x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$ ha probabilità $1 - e^{-c/2}$, usando le coordinate polari.
4. Trova i valori di $c$ per le probabilità $0.25$, $0.5$, $0.75$ e $0.95$ della @fig:jd-bivariate-normal-contours.
:::

::: exercise exr:jd-bertrand {level=4 source=bertrand1889}
Nel 1889 Joseph Bertrand chiese qual è la probabilità che una corda casuale di un cerchio sia più lunga del lato del triangolo equilatero inscritto, e diede tre risposte [@bertrand1889].

1. Per la circonferenza unitaria, trova la funzione di ripartizione della lunghezza $L$ della corda in ognuno dei tre modelli della @sec:jd-change-of-variables. Verifica le lunghezze medie $4/\pi$, $\pi/2$ e $4/3$.
2. Nel 1973 Edwin Jaynes sostenne che il problema ha una sola risposta quando descrive cannucce lanciate da lontano su un cerchio [@jaynes1973]. Leggi il suo argomento e spiega quale modello trova e quale invarianza richiede.
3. Lancia un bastoncino 50 volte su un cerchio disegnato su carta, e registra quali corde sono lunghe. Quale modello sostengono i tuoi dati?
:::

## Parliamone

- Discuti con un compagno: un giornale riporta una correlazione di 0.3 tra le ore di sonno e i voti degli studenti. Che cosa dice questo numero, e che cosa non dice?
- Spiega il paradosso di Bertrand a qualcuno che non conosce la probabilità. Il problema è mal posto, oppure le tre risposte rispondono a tre domande diverse?
- Piccolo progetto: trova dati pubblicati sulle altezze dei figli e rappresentali in un grafico rispetto alle altezze medie dei loro genitori. Vedi la regressione verso la media della @sec:jd-bivariate-normal?
