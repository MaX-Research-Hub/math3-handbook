---
title: "Un test per una media, e gli intervalli"
source: content/S22-statistics/10-significance-tests/04-tst-mean.md
source_hash: "cb4e4244"
translator: agent
reviewed_by: ""
---

Lo stesso metodo verifica un'affermazione su una media di popolazione. La statistica conta di nuovo quanti errori standard separano il campione dall'affermazione. Alla fine di questa sezione dimostriamo che i test e gli intervalli di confidenza danno le stesse risposte.

## La statistica z per una media

::: definition def:tst-z-mean (La statistica z per una media)
Per verificare $H_0\colon \mu = \mu_0$ con un campione casuale di dimensione $n$, di media $\bar{x}$ e deviazione standard $s$, si usa
$$ z = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} . $$
:::

Per un campione grande, $\frac{s}{\sqrt{n}}$ è vicino all'errore standard $\frac{\sigma}{\sqrt{n}}$ del @thm:sdi-mean, e il teorema del limite centrale rende $z$ vicino alla normale standard sotto $H_0$. Quindi valgono i valori p della @prop:tst-two-sided, con $\mu$ e $\mu_0$ al posto di $p$ e $p_0$. La regola empirica in questo libro è $n \ge 30$.

::: example ex:tst-bread (Il peso del pane)
Un panificio vende pagnotte da 500 g. Un ispettore pesa un campione casuale di 64 pagnotte e trova $\bar{x} = 498.6$ g e $s = 5.2$ g. Le pagnotte pesano in media 500 g? Verifica $H_0\colon \mu = 500$ contro $H_a\colon \mu \neq 500$. L'errore standard è $\frac{5.2}{8} = 0.65$, e
$$ z = \frac{498.6 - 500}{0.65} \approx -2.15 . $$
Il valore p bilaterale è $2\bigl(1 - \Phi(2.15)\bigr) \approx 0.031$. Il risultato è significativo al 5%: il peso medio non è 500 g. L'intervallo di confidenza al 95% del Capitolo 9 è $498.6 \pm 1.96 \cdot 0.65$, da 497.33 a 499.87, e 500 non vi appartiene.
:::

## Test e intervalli

Nell'@ex:tst-bread il test ha rifiutato 500, e l'intervallo non conteneva 500. Non è una coincidenza. Il teorema seguente afferma che i due metodi sono sempre d'accordo.

::: theorem thm:tst-duality (Test e intervalli sono d'accordo)
Sia dato un campione casuale con media $\bar{x}$ ed errore standard $\operatorname{SE} = \frac{s}{\sqrt{n}}$. Usa la curva normale per i valori p, e prendi $z^{*} = 1.96$ con $\Phi(z^{*}) = 0.975$. Allora il test bilaterale di $H_0\colon \mu = \mu_0$ è significativo al livello 0.05 esattamente quando $\mu_0$ è fuori dall'intervallo $\bar{x} \pm 1.96\operatorname{SE}$.
:::

::: proof
Per la @prop:tst-two-sided, il test è significativo esattamente quando $2\bigl(1 - \Phi(|z|)\bigr) < 0.05$, cioè quando $\Phi(|z|) > 0.975$. La funzione $\Phi$ è crescente, perché un valore $z$ più grande aggiunge area. Quindi $\Phi(|z|) > 0.975 = \Phi(1.96)$ vale esattamente quando $|z| > 1.96$. Per la definizione di $z$, ciò equivale a
$$ |\bar{x} - \mu_0| > 1.96\operatorname{SE} . $$
Per la @prop:cfi-turn con $x = \bar{x}$, $p = \mu_0$ e $m = 1.96\operatorname{SE}$, l'enunciato opposto $|\bar{x} - \mu_0| \le 1.96\operatorname{SE}$ vale esattamente quando $\mu_0$ è nell'intervallo da $\bar{x} - 1.96\operatorname{SE}$ a $\bar{x} + 1.96\operatorname{SE}$. Quindi il test è significativo esattamente quando $\mu_0$ è fuori dall'intervallo.
:::

Lo stesso ragionamento funziona per ogni livello: un test bilaterale al livello $1 - C$ rifiuta esattamente i valori fuori dall'intervallo di confidenza al livello $C$. Il @thm:cfi-cover dice allora che cosa significa il 5%. Se $\mu_0$ è la media vera, l'intervallo la manca nel 5% di tutti i campioni, quindi il test rifiuta un'$H_0$ vera nel 5% di tutti i campioni.

La @fig:tst-duality mostra il teorema per le pagnotte dell'@ex:tst-bread. L'intervallo elenca tutti i valori di $\mu$ che i dati non rifiutano al 5%.

::: figure fig:tst-duality {fig=s22-tst-duality width=1}
L'intervallo al 95% per il peso medio delle pagnotte, da 497.33 a 499.87 g, e tre medie affermate con i rispettivi valori p bilaterale. Le affermazioni 497.5 e 499 cadono dentro l'intervallo e non vengono rifiutate. L'affermazione 500 cade fuori, e il suo valore p 0.03 è inferiore a 0.05.
:::

Quindi un intervallo dice più di un test. Il test dell'@ex:tst-bread dice solo che 500 g è un valore poco plausibile. L'intervallo dice anche di quanto sbaglia il panificio: tra circa 0.1 g e 2.7 g in media.

::: pitfall
Per una proporzione l'accordo è solo approssimato, non esatto. Il test della Sezione 3 usa l'errore standard $\sqrt{p_0(1 - p_0)/n}$, mentre l'intervallo del Capitolo 9 usa $\sqrt{\hat{p}(1 - \hat{p})/n}$. Quando $\hat{p}$ è vicino a $p_0$ i due sono quasi uguali. Per un valore $p_0$ vicino a un estremo dell'intervallo, il test e l'intervallo possono non essere d'accordo.
:::

## Campioni piccoli

Per un campione piccolo da una popolazione normale, sostituisci la curva normale con la curva $t$ del Capitolo 9 (@rem:cfi-t). La statistica è la stessa, ora chiamata $t$, e ha $n - 1$ gradi di libertà. Il test bilaterale al 5% rifiuta $\mu_0$ quando $|t| > t^{*}$. Il @thm:tst-duality vale con $t^{*}$ al posto di 1.96, con la stessa dimostrazione.

::: example ex:tst-bread-small (Dieci pagnotte)
Nell'@ex:cfi-bread dieci pagnotte hanno dato $\bar{x} = 500.0$ g e $s = 4.83$ g, quindi $\operatorname{SE} \approx 1.53$. Verifica $H_0\colon \mu = 503$. Allora
$$ t = \frac{500.0 - 503}{1.53} \approx -1.96 . $$
Con 9 gradi di libertà $t^{*} = 2.262$, e $|t| < 2.262$, quindi il test non è significativo al 5%. La curva normale avrebbe dato $|z| = 1.96$, sul limite della significatività. L'intervallo $t$ al 95% del Capitolo 9 va da 496.5 a 503.5, e contiene 503, come prevede il @thm:tst-duality.
:::

::: check chk:tst-mean
1. Gli studenti di un campione casuale di 100 dormono in media $\bar{x} = 6.8$ ore, con $s = 1.0$. Verifica $H_0\colon \mu = 7$ contro $H_a\colon \mu \neq 7$.
2. Un intervallo al 95% per una media va da 12.1 a 14.5. Quali dei valori 12, 13 e 14.6 vengono rifiutati da un test bilaterale al 5%?
3. Perché il test deve essere bilaterale per il @thm:tst-duality?
:::
