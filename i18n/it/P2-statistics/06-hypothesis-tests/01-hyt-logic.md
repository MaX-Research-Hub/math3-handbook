---
title: La logica di un test
source: content/P2-statistics/06-hypothesis-tests/01-hyt-logic.md
source_hash: "92fa77fd"
translator: agent
reviewed_by: ""
---

Un test parte da un [[statistical-model|modello statistico]] $\{P_\theta : \theta \in \Theta\}$ per i dati $X$, come nel Capitolo 3. Una domanda sui dati diventa una domanda su $\theta$: si trova in una parte di $\Theta$ o nell'altra?

::: definition def:hyt-hypotheses (Ipotesi)
Un'**ipotesi statistica** è l'affermazione che il parametro vero appartiene a un dato sottoinsieme di $\Theta$. Un test confronta due ipotesi su insiemi disgiunti $\Theta_0$ e $\Theta_1$ con $\Theta_0 \cup \Theta_1 = \Theta$:
$$ H_0 : \theta \in \Theta_0 , \qquad H_1 : \theta \in \Theta_1 . $$
L'**ipotesi nulla** $H_0$ è l'ipotesi che il test può rifiutare. L'**ipotesi alternativa** $H_1$ è l'ipotesi che il test accetta quando rifiuta $H_0$. Un'ipotesi è semplice quando il suo insieme ha un solo punto, ed è composta altrimenti.
:::

::: lean def:hyt-hypotheses
:::

S22 ha presentato l'ipotesi nulla e l'alternativa come affermazioni su una popolazione, insieme alla statistica del test e al livello di significatività. Qui le ipotesi sono insiemi di valori del parametro in un modello, e il modello può essere qualsiasi famiglia di leggi.

Le due ipotesi non hanno lo stesso ruolo. L'ipotesi nulla è l'affermazione che manteniamo a meno che i dati non parlino contro di esso. Nello studio sul sonno, $\Theta$ è l'insieme delle medie $\mu$ del guadagno, e l'ipotesi nulla è $\mu = 0$: il secondo farmaco non aggiunge sonno. L'alternativa $\mu > 0$ è l'affermazione che un ricercatore vuole sostenere.

::: definition def:hyt-test (Test)
Una **statistica del test** è una [[statistic|statistica]] $T = T(X)$ scelta per misurare quanto i dati si allontanano da $H_0$. Un test rifiuta $H_0$ quando $T$ cade in un insieme $R$, la **regione critica**, fissata prima di osservare i dati. Quando valori grandi di $T$ parlano contro $H_0$, la regione ha la forma $R = \{t : t > c\}$, e $c$ è il valore critico. Il test è la funzione $\phi(x) = 1$ se $T(x) \in R$ e $\phi(x) = 0$ altrimenti.
:::

::: lean def:hyt-test
:::

Il test non «accetta» $H_0$ in senso forte. Quando $T \notin R$, dice che i dati non danno motivo sufficiente per rifiutare $H_0$. Il @pit:hyt-accept torna su questo punto.

::: example ex:hyt-tea (La signora che assaggia il tè)
R. A. Fisher aprì il suo libro sugli esperimenti con una signora che diceva di poter distinguere se nella tazza era stato versato prima il latte o il tè [@fisher1935]. L'esperimento le dà otto tazze, quattro di ogni tipo, in ordine casuale, e lei deve indicare le quattro con il latte per primo.

Sia $T$ il numero di tazze con il latte per primo tra le quattro che lei indica. Sotto $H_0$, lei non può distinguere i tipi. Allora sceglie quattro tazze su otto a caso, e $T$ ha la [[hypergeometric-distribution|distribuzione ipergeometrica]]:
$$ P_0(T = t) = \frac{\binom4t \binom4{4-t}}{\binom84} , \qquad t = 0, 1, 2, 3, 4 . $$
I numeratori sono 1, 16, 36, 16 e 1, su $\binom84 = 70$. Il test che rifiuta $H_0$ solo quando $T = 4$ sbaglia con probabilità $\frac1{70} = 0.0143$. La regione $\{3, 4\}$ rifiuterebbe con probabilità $\frac{17}{70} = 0.243$ sotto $H_0$, il che è troppo per una prova convincente di abilità.
:::

## I due errori

Un test può sbagliare in due modi. Può rifiutare $H_0$ quando $H_0$ è vera; S22 lo chiama errore di tipo I. Può non rifiutare $H_0$ quando $H_1$ è vera; S22 lo chiama errore di tipo II. Jerzy Neyman ed Egon Pearson diedero un nome ai due errori nel 1933: errori di primo e secondo tipo [@neyman1933]. La @fig:hyt-opening mostra le probabilità di tutti e due come aree sotto due densità.

::: definition def:hyt-size (Ampiezza e livello)
L'**ampiezza** di un test con regione critica $R$ è la massima probabilità di un errore di tipo I,
$$ \alpha^* = \sup_{\theta \in \Theta_0} P_\theta(T \in R) . $$
Un test ha **livello di significatività** $\alpha$ quando la sua ampiezza è al più $\alpha$.
:::

::: lean def:hyt-size
:::

Per un'ipotesi nulla semplice, l'ampiezza è il singolo numero $P_{\theta_0}(T \in R)$. Per un'ipotesi nulla composta, l'ampiezza è il caso peggiore su $\Theta_0$. I livelli abituali sono 0.05 e 0.01; sono abitudini, non leggi di natura.

::: definition def:hyt-power-function (Funzione di potenza)
La **funzione di potenza** di un test con regione critica $R$ è
$$ \beta(\theta) = P_\theta(T \in R) , \qquad \theta \in \Theta . $$
:::

::: lean def:hyt-power-function
:::

La funzione di potenza contiene tutti e due gli errori. Su $\Theta_0$ è la probabilità di un errore di tipo I, e l'ampiezza è il suo estremo superiore su questo insieme. Su $\Theta_1$ è la potenza del test in $\theta$, la probabilità di un rifiuto corretto, e $1 - \beta(\theta)$ è la probabilità di un errore di tipo II. Un buon test ha $\beta$ piccola su $\Theta_0$ e grande su $\Theta_1$.

## Il test z

Il caso più semplice mostra il compromesso tra i due errori.

::: proposition prop:hyt-power-normal (Potenza del test z unilaterale)
Siano $X_1, \ldots, X_n$ un [[iid-sample|campione i.i.d.]] da $\mathcal N(\mu, \sigma^2)$ con $\sigma$ noto. Il test di $H_0 : \mu \le \mu_0$ contro $H_1 : \mu > \mu_0$ che rifiuta quando
$$ Z = \frac{\sqrt n (\bar X_n - \mu_0)}{\sigma} > z_\alpha $$
ha funzione di potenza $\beta(\mu) = \Phi\bigl(\sqrt n\, d - z_\alpha\bigr)$, dove $d = \frac{\mu - \mu_0}{\sigma}$. La funzione $\beta$ è crescente, e il test ha ampiezza $\alpha$.
:::

::: proof
Sotto $P_\mu$, $\bar X_n \sim \mathcal N(\mu, \frac{\sigma^2}{n})$, quindi $Z = \sqrt n\, d + W$ con $W \sim \mathcal N(0, 1)$. Allora
$$ \beta(\mu) = P(W > z_\alpha - \sqrt n\, d) = 1 - \Phi(z_\alpha - \sqrt n\, d) = \Phi(\sqrt n\, d - z_\alpha) , $$
per la simmetria di $\Phi$. Poiché $\Phi$ è crescente, anche $\beta$ lo è in $\mu$. L'estremo superiore di $\beta$ su $\mu \le \mu_0$ è $\beta(\mu_0) = \Phi(-z_\alpha) = \alpha$.
:::

::: lean prop:hyt-power-normal
:::

Il numero $d$ è l'effetto in unità di $\sigma$. La potenza dipende da $\mu$, $\mu_0$, $\sigma$ e $n$ solo attraverso $\sqrt n\, d$. La @fig:hyt-power disegna $\beta$ per tre dimensioni di campione.

::: figure fig:hyt-power {fig=p2-hyt-power width=1}
Le funzioni di potenza $\Phi(\sqrt n\, d - 1.645)$ del test z unilaterale di ampiezza 0.05 per $n = 10$, 40 e 160, in funzione dell'effetto $d$. Tutte e tre passano per 0.05 in $d = 0$. Ogni volta che $n$ quadruplica si dimezza l'effetto che il test rileva con una data potenza.
:::

Un $\alpha$ più piccolo sposta ogni curva verso destra: un test che rifiuta meno spesso per errore rileva meno spesso. Con $n$ fisso, se un errore scende l'altro sale. Solo con più dati scendono tutti e due.

La formula dà la dimensione del campione per una potenza scelta. Per avere potenza $1 - b$ all'effetto $d$ serve $\sqrt n\, d - z_\alpha \ge z_b$, quindi
$$ n \ge \Bigl(\frac{z_\alpha + z_b}{d}\Bigr)^2 . $$
Per $\alpha = 0.05$, potenza 0.9 e $d = 0.5$, questo dà $n \ge \bigl(\frac{1.645 + 1.282}{0.5}\bigr)^2 = 34.3$, quindi 35 osservazioni. Dimezzare $d$ moltiplica $n$ per quattro.

::: pitfall pit:hyt-accept (Non rifiutare non è dimostrare l'ipotesi nulla)
Un test che non rifiuta $H_0$ non ha dimostrato che $H_0$ è vera. Con $n = 10$ e l'effetto $d = 0.25$, il test z di ampiezza 0.05 ha potenza $\Phi(\sqrt{10} \cdot 0.25 - 1.645) = 0.196$, e manca l'effetto con probabilità 0.804. Uno studio troppo piccolo per rilevare un effetto dice poco sulla sua assenza. Fisher lo disse così: l'ipotesi nulla non si dimostra e non si stabilisce mai, ma si può smentire [@fisher1935; @miller2026h]. Riporta la potenza del test, o un intervallo di confidenza per l'effetto, insieme al verdetto.
:::

::: check chk:hyt-logic
1. Nell'esperimento del tè, trova l'ampiezza del test che rifiuta quando $T \ge 3$, e spiega perché Fisher usò la regione $\{4\}$.
2. Per il test z con $n = 25$, $\sigma = 2$ e $\alpha = 0.05$, trova la potenza in $\mu = \mu_0 + 1$.
3. Quante osservazioni richiede il test z di ampiezza 0.01 per la potenza 0.9 a $d = 0.5$? Usa $z_{0.01} = 2.326$.
:::
