---
title: Intervalli di verosimiglianza
source: content/P2-statistics/05-interval-estimation/06-cint-likelihood.md
source_hash: "502745d6"
translator: agent
reviewed_by: ""
---

L'intervallo di Wald sostituisce la [[log-likelihood|log-verosimiglianza]] con una parabola nel suo vertice. Quando la log-verosimiglianza è asimmetrica, la parabola è una cattiva guida. Un secondo intervallo usa la log-verosimiglianza stessa: mantiene i valori di $\theta$ la cui verosimiglianza non è molto inferiore al massimo. Il Capitolo 4 ha usato questa idea per la [[profile-likelihood|verosimiglianza di profilo]] (@def:mle-profile), con il numero 1.92. Questa sezione spiega il numero.

::: definition def:cint-likelihood-interval (Intervallo di verosimiglianza)
Sia $\hat\theta_n$ il valore che massimizza la log-verosimiglianza $\ell_n$. L'**intervallo di verosimiglianza** con livello $1 - \alpha$ è l'insieme
$$ \bigl\{ \theta \in \Theta : 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta)\bigr) \le \chi^2_{1, \alpha} \bigr\} . $$
Per $\alpha = 0.05$, $\chi^2_{1, 0.05} = 3.841 = 1.96^2$, quindi l'insieme contiene i $\theta$ tali che $\ell_n(\theta) \ge \ell_n(\hat\theta_n) - 1.92$.
:::

::: lean def:cint-likelihood-interval
:::

Se $\ell_n$ è concava, come in una famiglia esponenziale (Capitolo 3), l'insieme è un intervallo. In generale può essere un'unione di intervalli, e il nome è un'abitudine.

::: proposition prop:cint-likelihood-asymptotic (L'intervallo di verosimiglianza ha il livello asintotico) {lean="none: rests on thm:mle-asymptotic-normal"}
Nelle condizioni del @thm:mle-asymptotic-normal, con $\theta_0$ il valore vero,
$$ P_{\theta_0}\Bigl( 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr) \le \chi^2_{1,\alpha} \Bigr) \to 1 - \alpha . $$
:::

::: proof
Sia $B_n$ l'evento della dimostrazione del @thm:mle-asymptotic-normal, su cui $S_n(\hat\theta_n) = 0$ e $|\hat\theta_n - \theta_0| < \delta$; $P(B_n) \to 1$. Su $B_n$, il teorema di Taylor per $\ell_n$ in $\hat\theta_n$ dà un punto $\tilde\theta_n$ compreso tra $\hat\theta_n$ e $\theta_0$ tale che
$$ \ell_n(\theta_0) = \ell_n(\hat\theta_n) + 0 + \tfrac12 \ell_n''(\tilde\theta_n)(\theta_0 - \hat\theta_n)^2 . $$
Quindi $\Lambda_n = 2(\ell_n(\hat\theta_n) - \ell_n(\theta_0)) = Y_n \cdot Z_n^2$, dove $Z_n = \sqrt{n I(\theta_0)} (\hat\theta_n - \theta_0)$ e $Y_n = -\frac{\ell_n''(\tilde\theta_n)}{n I(\theta_0)}$. Per il teorema del valor medio si scrive $-\frac1n\ell_n''(\tilde\theta_n) = -\frac1n S_n'(\theta_0) - (\tilde\theta_n - \theta_0) \frac1n S_n''(\theta_n^{**})$ per un punto $\theta_n^{**}$ compreso tra i due. Le parti 2 e 3 di quella dimostrazione mostrano che questa quantità tende a $I(\theta_0)$ in probabilità, quindi $Y_n \to 1$. Allora $\sqrt{Y_n} \to 1$ anche, dato che $Y_n > 0$, e il teorema di Slutsky (@thm:sdist-slutsky) dà $W_n = \sqrt{Y_n} Z_n \to \mathcal N(0, 1)$ in legge. Ora $\{\Lambda_n \le \chi^2_{1,\alpha}\} = \{|W_n| \le z_{\alpha/2}\}$ su $B_n$, poiché $\chi^2_{1,\alpha} = z_{\alpha/2}^2$. La sua probabilità tende a $1 - \alpha$, e gli eventi fuori da $B_n$ non cambiano il limite.
:::

La statistica $2(\ell_n(\hat\theta_n) - \ell_n(\theta_0))$ è la statistica del rapporto di verosimiglianza del Capitolo 6. In quel capitolo il teorema di Wilks dà la sua legge limite per più parametri.

::: example ex:cint-poisson-likelihood (Le automobili di Kenji)
Kenji conta le automobili che passano davanti alla sua finestra in dieci periodi di un minuto, 12 automobili in tutto. Nel modello di Poisson, $\ell(\lambda) = 12 \ln\lambda - 10\lambda$ a meno di una costante, e $\hat\lambda = 1.2$. L'intervallo di verosimiglianza risolve
$$ 12 \ln\frac{\lambda}{1.2} - 10(\lambda - 1.2) \ge -1.92 , $$
che per bisezione dà $[0.643, 2.013]$. L'intervallo di Wald è $1.2 \pm 1.96 \sqrt{0.12} = [0.521, 1.879]$, simmetrico rispetto a 1.2. L'intervallo di verosimiglianza è più lungo a destra, come la log-verosimiglianza (@fig:cint-likelihood). Un intervallo esatto per una media di Poisson, costruito come l'intervallo di Clopper-Pearson, è $[0.620, 2.096]$, e l'intervallo di verosimiglianza gli è più vicino.
:::

::: figure fig:cint-likelihood {fig=p2-cint-likelihood width=1}
Le automobili di Kenji: la log-verosimiglianza $\ell(\lambda) - \ell(1.2)$ (in colore) e la sua parabola nel vertice (tratteggiata), che l'intervallo di Wald usa. La linea orizzontale a $-1.92$ incontra la log-verosimiglianza in 0.643 e 2.013 e la parabola in 0.521 e 1.879.
:::

## Invarianza

Sia $\psi = g(\theta)$ per una funzione $g$ strettamente monotona. La verosimiglianza di $\psi$ in $g(\theta)$ è la verosimiglianza di $\theta$, e il massimo è lo stesso. Quindi l'intervallo di verosimiglianza per $\psi$ è l'immagine dell'intervallo per $\theta$. Per le automobili di Kenji, la probabilità di un minuto senza automobili è $e^{-\lambda}$, e il suo intervallo di verosimiglianza al 95% è $[e^{-2.013}, e^{-0.643}] = [0.134, 0.526]$. L'intervallo di Wald non ha questa proprietà: il metodo delta applicato a $e^{-\lambda}$ dà un intervallo che non è l'immagine dell'intervallo di Wald per $\lambda$. Puoi scegliere il parametro per cui la parabola va meglio, ma con l'intervallo di verosimiglianza questa scelta non serve.

::: pitfall pit:cint-wald-boundary (L'intervallo di Wald può uscire dallo spazio dei parametri)
Con 2 automobili in dieci minuti, $\hat\lambda = 0.2$ e l'intervallo di Wald è $0.2 \pm 0.277$, che contiene tassi negativi. Tagliarlo a 0 nasconde il problema ma non corregge la copertura. L'intervallo di verosimiglianza per gli stessi dati è $[0.033, 0.618]$, interno a $(0, \infty)$ per costruzione, poiché $\ell(\lambda) \to -\infty$ per $\lambda \to 0$.
:::

Con più parametri, sostituisci $\ell_n$ con la log-verosimiglianza di profilo del parametro di interesse. Per i dieci pesi di Sara nel Capitolo 4, l'intervallo di profilo per $\sigma$ è $[0.85, 2.08]$. L'intervallo esatto della @prop:cint-variance-interval per gli stessi dati è $[0.904, 2.399]$. L'intervallo di profilo è troppo breve e spostato a sinistra: il profilo pone la stima $\bar x$ al posto di $\mu$ come se fosse la media vera, e così ignora un grado di libertà. Con dieci valori la differenza è visibile; con cento è piccola.

::: check chk:cint-likelihood
1. Per 7 successi su 20 prove, scrivi la disuguaglianza che definisce l'intervallo di verosimiglianza al 95% per $p$.
2. Dimostra che l'intervallo di verosimiglianza per il tasso esponenziale da $n$ valori con somma $s$ è l'immagine dell'intervallo per la media $\frac1\lambda$ con $x \mapsto \frac1x$.
3. Perché l'intervallo di verosimiglianza per una media di Poisson non contiene mai 0 quando il conteggio totale è positivo?
:::
