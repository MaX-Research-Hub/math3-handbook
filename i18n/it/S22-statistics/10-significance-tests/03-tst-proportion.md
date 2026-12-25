---
title: "Un test per una proporzione"
source: content/S22-statistics/10-significance-tests/03-tst-proportion.md
source_hash: "4af61608"
translator: agent
reviewed_by: ""
---

Nel test del tè abbiamo trovato il valore p contando. Con 100 lanci di una moneta, il conteggio è ancora possibile, ma lungo. Il Capitolo 8 dà un metodo più breve: la proporzione campionaria è approssimativamente normale, quindi un valore p è un'area sotto la curva normale.

## Prima una simulazione

La moneta dell'@ex:tst-coin-claim dà testa 61 volte su 100 lanci. Sono più di quante ne spieghi il caso? Il valore p è la probabilità di ottenere 61 teste o più in 100 lanci di una moneta equilibrata. Possiamo stimarlo con un computer che lancia una moneta equilibrata 100 volte, conta le teste e ripete l'operazione 1000 volte. La @fig:tst-coins mostra il risultato di una simile simulazione.

::: figure fig:tst-coins {fig=s22-tst-coins width=1}
1000 simulazioni di 100 lanci di una moneta equilibrata. Ogni barra mostra la quota di simulazioni con quel numero di teste. Le barre a 61 teste e oltre sono colorate; corrispondono a 18 delle 1000 simulazioni.
:::

In 18 delle 1000 simulazioni la moneta equilibrata ha dato 61 teste o più. Quindi il valore p è circa $\frac{18}{1000} = 0.018$. La somma binomiale esatta $\sum_{k = 61}^{100} \binom{100}{k} 2^{-100}$ è 0.0176. Una moneta equilibrata dà 61 teste o più in meno di 2 prove su 100.

## La statistica z

::: definition def:tst-z-proportion (La statistica z per una proporzione)
Per testare $H_0\colon p = p_0$ con un campione casuale di dimensione $n$, si usa
$$ z = \frac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0)/n}} . $$
:::

Il denominatore è l'errore standard di $\hat{p}$ quando $H_0$ è vera, per il @thm:sdi-proportion. Nota che usa $p_0$, non $\hat{p}$: il test chiede che cosa succede se $H_0$ è vera, quindi usa il valore che $H_0$ afferma. La statistica $z$ indica di quanti errori standard $\hat{p}$ si discosta da $p_0$.

::: theorem thm:tst-z-normal (La statistica z sotto l'ipotesi nulla)
Supponiamo che $H_0\colon p = p_0$ sia vera e che $n$ sia grande. Allora la probabilità che $z \ge c$ è vicina a $1 - \Phi(c)$, e la probabilità che $z \le -c$ è vicina a $\Phi(-c)$, per ogni numero $c$.
:::

::: proof
Quando $H_0$ è vera, $\hat{p}$ è la media di $n$ estrazioni di zeri e uni con media $p_0$ e deviazione standard $\sqrt{p_0(1 - p_0)}$. Per il [[central-limit-theorem-school|teorema del limite centrale]] (@rem:sdi-clt), la probabilità $P(z \le c)$ è vicina a $\Phi(c)$ per ogni $c$. Quindi $P(z \ge c) = 1 - P(z < c)$ è vicina a $1 - \Phi(c)$; la probabilità del singolo valore $z = c$ tende a 0 al crescere di $n$. Il secondo enunciato è la prima parte con $-c$ al posto di $c$.
:::

## Un lato o due lati

Il test della moneta ha $H_a\colon p > 0.5$, quindi solo i valori grandi di $\hat{p}$ contano contro $H_0$. Altre domande cercano una differenza in qualsiasi direzione.

::: definition def:tst-sides (Test unilaterali e bilaterali)
Un **test unilaterale** ha un'alternativa della forma $H_a\colon p > p_0$ oppure $H_a\colon p < p_0$. Il suo valore p è l'area oltre $z$ da una sola parte. Un **test bilaterale** ha l'alternativa $H_a\colon p \neq p_0$. Il suo valore p è l'area oltre $|z|$ da entrambe le parti.
:::

::: proposition prop:tst-two-sided (I valori p dalla curva normale)
Per $n$ grande, con il valore osservato $z$ della statistica:

1. per $H_a\colon p > p_0$ il valore p è vicino a $1 - \Phi(z)$;
2. per $H_a\colon p < p_0$ il valore p è vicino a $\Phi(z)$;
3. per $H_a\colon p \neq p_0$ il valore p è vicino a $2\bigl(1 - \Phi(|z|)\bigr)$.
:::

::: proof
I punti 1 e 2 sono il @thm:tst-z-normal con $c = z$ e $c = -z$. Per il punto 3, i risultati estremi sono quelli con $|Z| \ge |z|$, dove $Z$ è la statistica di un nuovo campione sotto $H_0$. Sono i risultati con $Z \ge |z|$ oppure $Z \le -|z|$, e i due eventi non si sovrappongono quando $z \neq 0$. Per il @thm:tst-z-normal le loro probabilità sono vicine a $1 - \Phi(|z|)$ e $\Phi(-|z|)$. Per la @prop:nor-rules, $\Phi(-|z|) = 1 - \Phi(|z|)$, quindi la somma è $2\bigl(1 - \Phi(|z|)\bigr)$.
:::

::: example ex:tst-coin (La moneta con la curva normale)
Con 61 teste su 100 lanci, $\hat{p} = 0.61$ e l'errore standard sotto $H_0$ è $\sqrt{0.5 \cdot 0.5/100} = 0.05$. Quindi
$$ z = \frac{0.61 - 0.5}{0.05} = 2.2 . $$
Per l'alternativa unilaterale $p > 0.5$, il valore p è $1 - \Phi(2.2) \approx 0.014$. Per l'alternativa bilaterale $p \neq 0.5$, è circa $2 \cdot 0.014 = 0.028$. Entrambi sono inferiori a 0.05. Con la correzione di continuità del Capitolo 4, $z = \frac{60.5 - 50}{5} = 2.1$ e il valore p unilaterale è 0.018, più vicino al valore esatto 0.0176.
:::

La @fig:tst-tails mostra i due valori p dell'@ex:tst-coin come aree sotto la curva normale standard.

::: figure fig:tst-tails {fig=s22-tst-tails width=1}
Il valore p per $z = 2.2$. (a) Unilaterale: l'area a destra di 2.2, circa 0.014. (b) Bilaterale: le aree oltre $-2.2$ e $2.2$, circa 0.028 in totale.
:::

::: example ex:tst-school (Il tasso di promozione)
Nell'@ex:tst-school-claim il giornale prende un campione casuale di 200 allievi, e 148 di loro superano la prova. Quindi $\hat{p} = 0.74$. Sotto $H_0\colon p = 0.8$ l'errore standard è $\sqrt{0.8 \cdot 0.2/200} \approx 0.0283$, e
$$ z = \frac{0.74 - 0.80}{0.0283} \approx -2.12 . $$
L'alternativa è $p < 0.8$, quindi il valore p è $\Phi(-2.12) \approx 0.017$. Il risultato è significativo al 5% ma non all'1%. Nel campione ci aspettiamo $200 \cdot 0.8 = 160$ promossi e 40 bocciati, quindi la curva normale è una buona approssimazione.
:::

Usa la curva normale quando $np_0 \ge 10$ e $n(1 - p_0) \ge 10$, la regola dei 10 successi e 10 insuccessi del Capitolo 8 con $p_0$ al posto di $p$.

::: pitfall
Scegli un lato o due lati prima di vedere i dati. Supponi che una moneta dia 39 teste e che solo allora tu scelga $H_a\colon p < 0.5$. Hai dimezzato il valore p dopo aver visto i dati. Usa un test unilaterale solo quando un risultato nell'altra direzione non ti interesserebbe affatto.
:::

::: check chk:tst-proportion
1. In 400 lanci una moneta dà 224 teste. Calcola $z$ per $H_0\colon p = 0.5$.
2. Trova il valore p unilaterale per $H_a\colon p > 0.5$ e il valore p bilaterale.
3. Perché l'errore standard nel test usa $p_0$ e non $\hat{p}$?
:::
