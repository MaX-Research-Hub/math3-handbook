---
title: "Stime e margini d'errore"
source: content/S22-statistics/09-confidence-intervals/01-cfi-estimate.md
source_hash: "41b0d025"
translator: agent
reviewed_by: ""
---

Una statistica stima un parametro. La proporzione campionaria $\hat{p}$ stima $p$, e la media campionaria $\bar{x}$ stima $\mu$. Un singolo numero di questo tipo è una stima puntuale. Come abbiamo visto nel Capitolo 8, non è quasi mai esatta. Una buona relazione dice di quanto può essere lontana dal valore vero.

## Il margine d'errore

::: definition def:cfi-margin (Margine d'errore)
Supponiamo che una statistica abbia una distribuzione campionaria normale, centrata sul parametro, con errore standard $\operatorname{SE}$. Il **margine d'errore** al 95% è $1.96\operatorname{SE}$. Una stima viene riportata come «stima $\pm$ margine d'errore».
:::

Per la @prop:sdi-95, la statistica cade entro un margine d'errore dal parametro nel 95% di tutti i campioni. Quindi il margine d'errore dice quanto può essere grande l'errore dovuto al caso, se trascuriamo il 5% dei campioni più sfortunati.

::: example ex:cfi-poll-margin (Un sondaggio su 1000 persone)
Un sondaggio interroga 1000 elettori scelti a caso e trova $\hat{p} = 0.52$. Come nel Capitolo 8, $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$. Non conosciamo $p$, quindi al suo posto mettiamo $\hat{p}$:
$$ \sqrt{\frac{0.52 \cdot 0.48}{1000}} \approx 0.0158 , \qquad 1.96 \cdot 0.0158 \approx 0.031 . $$
La relazione riporta «52% $\pm$ 3.1 punti percentuali».
:::

Un errore standard con $\hat{p}$ al posto di $p$ è un errore standard stimato. Per campioni grandi i due valori sono vicini, perché $\hat{p}$ è vicino a $p$. Per esempio, con $p = 0.5$ e $n = 1000$, il valore $\hat{p} = 0.52$ dà 0.0158, e anche il valore vero è 0.0158.

## Stime senza distorsione

Una buona stima è giusta in media. Il Capitolo 8 lo ha dimostrato per due statistiche: $E(\hat{p}) = p$ e $E(\bar{x}) = \mu$.

::: definition def:cfi-unbiased (Stima non distorta)
Una statistica $T$ è una **stima non distorta** di un parametro $\theta$ se $E(T) = \theta$ per ogni popolazione del tipo in esame. Altrimenti la differenza $E(T) - \theta$ è la distorsione di $T$.
:::

Quindi $\hat{p}$ e $\bar{x}$ sono non distorte. Il Capitolo 3 calcola la deviazione standard campionaria $s$ con il divisore $n - 1$, non $n$. Il motivo è il teorema seguente.

::: theorem thm:cfi-variance-unbiased (Il divisore n - 1)
Siano $X_1, \ldots, X_n$, con $n \ge 2$, i valori di un campione casuale con reinserimento da una popolazione di media $\mu$ e deviazione standard $\sigma$, e sia $\bar{x}$ la loro media. Allora
$$ E\left(\frac{(X_1 - \bar{x})^2 + \cdots + (X_n - \bar{x})^2}{n - 1}\right) = \sigma^2 . $$
Quindi $s^2$ è una stima non distorta di $\sigma^2$.
:::

::: proof
Scriviamo $X_i - \mu = (X_i - \bar{x}) + (\bar{x} - \mu)$ ed eleviamo al quadrato:
$$ \sum_i (X_i - \mu)^2 = \sum_i (X_i - \bar{x})^2 + 2(\bar{x} - \mu)\sum_i (X_i - \bar{x}) + n(\bar{x} - \mu)^2 . $$
La somma centrale è $\sum_i X_i - n\bar{x} = 0$. Quindi $\sum_i (X_i - \bar{x})^2 = \sum_i (X_i - \mu)^2 - n(\bar{x} - \mu)^2$. Ciascun $(X_i - \mu)^2$ ha valore atteso $\sigma^2$ per la @prop:sdi-one-draw, e $E\big((\bar{x} - \mu)^2\big) = \operatorname{Var}(\bar{x}) = \frac{\sigma^2}{n}$ per il @thm:sdi-mean. Per la linearità del valore atteso, $E\left(\sum_i (X_i - \bar{x})^2\right) = n\sigma^2 - \sigma^2 = (n - 1)\sigma^2$. Dividiamo per $n - 1$.
:::

I valori in un campione sono più vicini alla loro media $\bar{x}$ che a $\mu$, quindi la somma dei quadrati attorno a $\bar{x}$ è in media troppo piccola. Il divisore $n - 1$ corregge esattamente questo.

::: example ex:cfi-two-values (Una piccola verifica)
Una popolazione ha due elementi, con valori 0 e 2. Allora $\mu = 1$ e $\sigma^2 = 1$. Un campione di 2 con reinserimento è $(0, 0)$, $(0, 2)$, $(2, 0)$ oppure $(2, 2)$, ciascuno con probabilità $\frac14$. I valori di $s^2$ sono 0, 2, 2 e 0, con media 1. Con il divisore 2 invece di 1 otterremmo 0, 1, 1 e 0, con media 0.5. I valori di $s$ sono 0, $\sqrt2$, $\sqrt2$ e 0, con media $\frac{\sqrt2}{2} \approx 0.71$, minore di $\sigma = 1$.
:::

L'ultima riga mostra che $s$ è una stima distorta di $\sigma$, anche se $s^2$ è una stima non distorta di $\sigma^2$. Per campioni grandi la distorsione di $s$ è piccola.

## Che cosa copre il margine d'errore

Il margine d'errore tiene conto di un solo tipo di errore: l'errore casuale di un campione casuale. Non tiene conto della distorsione. Se un sondaggio interroga solo persone che hanno un telefono in casa, o se la metà delle persone non risponde, il campione può essere lontano dalla popolazione in un modo che nessuna formula riesce a vedere. Il Capitolo 1 descrive questi difetti: [[selection-bias|distorsione da selezione]] e [[nonresponse-bias|distorsione da mancata risposta]].

::: pitfall
Un sondaggio che riporta «$\pm 3$ punti» non promette che il risultato sia entro 3 punti dal valore vero. La promessa vale solo per un campione casuale, e anche allora solo in circa il 95% dei campioni. Un sondaggio distorto su 100 000 persone ha un margine d'errore minimo e può comunque essere lontano dal valore vero.
:::

::: example ex:cfi-mean-margin (Ore di sonno)
In un'indagine inventata, 64 studenti scelti a caso dichiarano le loro ore di sonno. La media è $\bar{x} = 7.1$ ore e la deviazione standard campionaria è $s = 1.2$ ore. L'errore standard stimato di $\bar{x}$ è $\frac{1.2}{\sqrt{64}} = 0.15$ ore, quindi il margine d'errore è $1.96 \cdot 0.15 \approx 0.29$ ore. La relazione riporta «7.1 ore $\pm$ 0.29 ore».
:::

::: check chk:cfi-estimate
1. Un'indagine su 400 persone scelte a caso trova che il 25% possiede una bicicletta. Trova il margine d'errore.
2. Un'indagine su 1000 persone, condotta solo nelle strade del centro di una città a mezzogiorno, riporta un margine d'errore di 3 punti. Che cosa non copre il margine d'errore?
3. Un campione di 100 valori ha $\bar{x} = 52$ e $s = 10$. Trova il margine d'errore di $\bar{x}$.
:::
