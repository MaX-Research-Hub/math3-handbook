---
title: Intervalli per campioni grandi dalla verosimiglianza
source: content/P2-statistics/05-interval-estimation/05-cint-wald.md
source_hash: "47872993"
translator: agent
reviewed_by: ""
---

I pivot con una legge esatta sono rari. Il Capitolo 4 ne dà uno approssimato in ogni modello regolare: lo [[maximum-likelihood-estimator|stimatore di massima verosimiglianza]] $\hat\theta_n$ è approssimativamente normale con varianza $\frac{1}{n I(\theta)}$ (@thm:mle-asymptotic-normal). Questa sezione trasforma questo fatto in intervalli e mostra come un cambio di parametro può migliorarli.

::: theorem thm:cint-wald-asymptotic (L'intervallo di Wald) {lean="none: rests on thm:mle-asymptotic-normal"}
Supponi le condizioni del @thm:mle-asymptotic-normal e sia l'[[fisher-information|informazione di Fisher]] $I$ continua e positiva su $\Theta$. Allora per ogni $\theta \in \Theta$,
$$ P_\theta\Bigl( \hat\theta_n - \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \le \theta \le \hat\theta_n + \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \Bigr) \to 1 - \alpha \quad (n \to \infty) . $$
Lo stesso vale con l'informazione osservata $J_n(\hat\theta_n)$ al posto di $n I(\hat\theta_n)$ per $\frac{J_n(\hat\theta_n)}{n} \to I(\theta)$ in probabilità.
:::

::: proof
Per il @thm:mle-asymptotic-normal, $\sqrt{n I(\theta)}(\hat\theta_n - \theta)$ tende in legge a $\mathcal N(0, 1)$. Lo stimatore è consistente e $I$ è continua e positiva, quindi $\sqrt{I(\hat\theta_n) / I(\theta)} \to 1$ in probabilità. Per il teorema di Slutsky (@thm:sdist-slutsky), il prodotto $Z_n = \sqrt{n I(\hat\theta_n)} (\hat\theta_n - \theta)$ tende in legge a $\mathcal N(0, 1)$. L'evento nell'enunciato è $\{|Z_n| \le z_{\alpha/2}\}$. La funzione di ripartizione normale è continua, quindi la sua probabilità tende a $\Phi(z_{\alpha/2}) - \Phi(-z_{\alpha/2}) = 1 - \alpha$ per la @def:convergence-in-distribution. La dimostrazione con $J_n$ è identica.
:::

L'intervallo $\hat\theta_n \pm z_{\alpha/2} \operatorname{se}$, con un errore standard ricavato dall'informazione, è l'intervallo di Wald per un modello generale. Per il modello binomiale, $I(p) = \frac{1}{p(1-p)}$, ed è l'intervallo della @sec:cint-proportion. Il teorema garantisce il livello solo nel limite, e quella sezione ha mostrato quanto possa essere lento il limite.

::: example ex:cint-horse-kicks (I calci di cavallo)
I 200 anni-corpo d'armata di Bortkiewicz hanno media $\bar x = 0.61$ morti (@ex:desc-horse-kicks). Nel modello di Poisson, $\hat\lambda = \bar x$ e $I(\lambda) = \frac1\lambda$, quindi l'errore standard è $\sqrt{\frac{0.61}{200}} = 0.0552$. L'intervallo di Wald al 95% è $0.61 \pm 0.108 = [0.502, 0.718]$ morti per anno-corpo.
:::

## Funzioni del parametro

Per stimare $g(\theta)$ con $g$ derivabile e $g'(\theta) \ne 0$, usa il [[delta-method|metodo delta]] (@prop:sdist-delta-method). Lo stimatore di massima verosimiglianza di $g(\theta)$ è $g(\hat\theta_n)$, per invarianza, e il suo errore standard è $\lvert g'(\hat\theta_n) \rvert \operatorname{se}$. L'intervallo
$$ g(\hat\theta_n) \pm z_{\alpha/2} \lvert g'(\hat\theta_n) \rvert \operatorname{se} $$
ha livello asintotico $1 - \alpha$, per il ragionamento del @thm:cint-wald-asymptotic.

::: example ex:cint-no-death (Un anno senza morti)
Per i calci di cavallo, la probabilità che in un anno-corpo non ci siano morti è $g(\lambda) = e^{-\lambda}$. La sua stima è $e^{-0.61} = 0.543$, con errore standard $e^{-0.61} \cdot 0.0552 = 0.0300$. L'intervallo al 95% è $[0.485, 0.602]$. La frazione osservata, 109 su 200, è 0.545, vicina al valore del modello.
:::

## Trasformazioni stabilizzatrici della varianza

Nell'intervallo di Wald l'errore standard è stimato, e la stima è cattiva dove la varianza cambia rapidamente con $\theta$. Un cambio di parametro può rendere la varianza costante, così non c'è niente da stimare.

::: proposition prop:cint-variance-stabilizing (Stabilizzazione della varianza)
Sia $\sqrt n(\hat\theta_n - \theta) \to \mathcal N(0, v(\theta))$ in legge per ogni $\theta$, con $v$ continua e positiva. Sia $g$ tale che $g'(\theta) = \frac{1}{\sqrt{v(\theta)}}$. Allora $\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr) \to \mathcal N(0, 1)$ e
$$ \Bigl\{ \theta : \lvert g(\hat\theta_n) - g(\theta) \rvert \le \frac{z_{\alpha/2}}{\sqrt n} \Bigr\} $$
è un insieme di confidenza con livello asintotico $1 - \alpha$.
:::

::: proof
Per il metodo delta, la legge limite è $\mathcal N(0, g'(\theta)^2 v(\theta)) = \mathcal N(0, 1)$. La variabile $\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr)$ è allora un pivot approssimato, e la probabilità dell'evento tende a $1 - \alpha$ come nel @thm:cint-wald-asymptotic. Poiché $g$ è strettamente crescente, l'insieme è l'intervallo con estremi $g^{-1}\bigl(g(\hat\theta_n) \pm \frac{z_{\alpha/2}}{\sqrt n}\bigr)$, intersecato con l'immagine di $g$.
:::

::: lean prop:cint-variance-stabilizing
:::

Una funzione $g$ con questa proprietà è una **trasformazione stabilizzatrice della varianza**. Due casi sono classici.

- Per una media di Poisson, $v(\lambda) = \lambda$ e $g(\lambda) = 2\sqrt\lambda$. L'intervallo è $\bigl(\sqrt{\bar X} \pm \frac{z_{\alpha/2}}{2\sqrt n}\bigr)^2$. Per i calci di cavallo ottieni $(0.781 \pm 0.069)^2 = [0.507, 0.723]$, spostato leggermente a destra dell'intervallo di Wald.
- Per una proporzione, $v(p) = p(1 - p)$ e $g(p) = \arcsin\sqrt p$, poiché $\frac{d}{dp} \arcsin\sqrt p = \frac{1}{2\sqrt{p(1-p)}}$; il fattore costante $\frac12$ cambia solo la scala. L'intervallo per $\arcsin\sqrt p$ è $\arcsin\sqrt{\hat p} \pm \frac{z_{\alpha/2}}{2\sqrt n}$. Per i semi di Minh dà $p \in [0.162, 0.567]$ e non esce mai da $[0, 1]$.

La @fig:cint-stabilize mostra l'effetto sulla legge binomiale per $n = 30$. La deviazione standard di $\hat p$ varia da 0 a 0.091, mentre quella di $\arcsin\sqrt{\hat p}$ resta vicina a $\frac{1}{2\sqrt{30}} = 0.091$ per la maggior parte dei valori di $p$.

::: figure fig:cint-stabilize (Deviazioni standard esatte) {fig=p2-cint-stabilize width=1}
Le deviazioni standard esatte di $\hat p$ (in grigio) e di $\arcsin\sqrt{\hat p}$ (in colore) per $n = 30$, in funzione di $p$. La prima è $\sqrt{p(1-p)/30}$, massima per $p = \frac12$. La seconda resta vicina alla linea tratteggiata $\frac{1}{2\sqrt{30}} = 0.091$ tranne che vicino agli estremi.
:::

::: check chk:cint-wald
1. Un campione di 50 tempi di attesa esponenziali ha media 2.4 minuti. Dai l'intervallo di Wald al 95% per il tasso $\lambda$, con $I(\lambda) = \frac{1}{\lambda^2}$.
2. Trova la trasformazione stabilizzatrice della varianza per il tasso esponenziale.
3. Usala per trovare un intervallo al 95% per $\lambda$ dagli stessi dati.
:::
