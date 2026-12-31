---
title: Intervalli bootstrap
source: content/P2-statistics/09-bootstrap/04-boot-intervals.md
source_hash: "e321bc11"
translator: agent
reviewed_by: ""
---

P1 ha costruito un [[confidence-interval|intervallo di confidenza]] per una media a partire dal teorema del limite centrale (@def:confidence-interval), e il Capitolo 5 costruisce intervalli esatti per campioni normali a partire da un [[statistical-pivot|pivot]], come l'[[t-interval|intervallo t]] (@thm:cint-t-interval). Il bootstrap dà intervalli per qualsiasi statistica, a partire dai quantili delle sue repliche. Ci sono più ricette, e danno risposte diverse quando la legge bootstrap è asimmetrica. Questa sezione ne presenta quattro e ne confronta la copertura.

In tutta la sezione $\hat\theta_1^*, \dots, \hat\theta_B^*$ sono le repliche, $1 - \alpha$ è il livello e $q_p^*$ è il [[sample-quantile|quantile campionario]] di ordine $p$ delle repliche (@def:desc-sample-quantile): la replica numero $\lceil pB \rceil$ in ordine crescente.

## Quattro intervalli

L'**intervallo normale** usa solo l'errore standard: $\hat\theta \pm z_{\alpha/2} \, \widehat{\operatorname{se}}_{\mathrm{boot}}$, con $z_{0.025} = 1.96$. Suppone che $\hat\theta$ sia vicino a una normale e ignora la forma della legge bootstrap.

::: definition def:boot-percentile (Intervallo percentile)
L'**intervallo percentile bootstrap** di livello $1 - \alpha$ è $\big[ q_{\alpha/2}^*, \; q_{1 - \alpha/2}^* \big]$.
:::

::: lean def:boot-percentile
:::

L'intervallo percentile legge la risposta dall'istogramma. L'**intervallo base** parte invece dall'errore. Il bootstrap approssima la legge di $\hat\theta - \theta$ con la legge di $\hat\theta^* - \hat\theta$, i cui quantili sono $q_p^* - \hat\theta$. Allora
$$ P\big( q_{\alpha/2}^* - \hat\theta \le \hat\theta - \theta \le q_{1-\alpha/2}^* - \hat\theta \big) \approx 1 - \alpha , $$
e risolvendo rispetto a $\theta$ si ottiene l'intervallo base $\big[ 2\hat\theta - q_{1-\alpha/2}^*, \; 2\hat\theta - q_{\alpha/2}^* \big]$. È l'intervallo percentile riflesso rispetto a $\hat\theta$. Quando la legge bootstrap ha una coda destra lunga, l'intervallo base ha un braccio sinistro lungo.

La quarta ricetta applica il bootstrap a un errore studentizzato, come fece Student per la media normale. Richiede un errore standard $\widehat{\operatorname{se}}$ calcolabile da ogni campione, come $\frac{s}{\sqrt n}$ per la media.

::: definition def:boot-bootstrap-t (Intervallo bootstrap-t)
Sia $\widehat{\operatorname{se}}$ un errore standard calcolato dai dati, e sia $\widehat{\operatorname{se}}_b^*$ la stessa formula applicata al ricampionamento $b$. Sia $t_p^*$ il quantile campionario di ordine $p$ dei valori
$$ Z_b^* = \frac{\hat\theta_b^* - \hat\theta}{\widehat{\operatorname{se}}_b^*} , \qquad b = 1, \dots, B . $$
L'**intervallo bootstrap-t** di livello $1 - \alpha$ è $\big[ \hat\theta - t_{1-\alpha/2}^* \, \widehat{\operatorname{se}}, \; \hat\theta - t_{\alpha/2}^* \, \widehat{\operatorname{se}} \big]$.
:::

::: lean def:boot-bootstrap-t
:::

Per la media, $Z^*$ è la copia bootstrap della [[studentized-mean|media studentizzata]] (@cor:sdist-studentized-mean). L'intervallo bootstrap-t sostituisce i quantili della legge t di Student con quantili calcolati dai dati.

::: algorithm alg:boot-percentile (Intervallo percentile)
In ingresso: i dati $x$, una statistica $s$, il numero $B$ di ricampionamenti, il livello $1 - \alpha$ e un generatore con seme. In uscita: l'intervallo percentile.

1. Per $b = 1, \dots, B$, estrai un ricampionamento $x^{*b}$ di $x$ e poni $\hat\theta_b^* = s(x^{*b})$.
2. Restituisci le repliche numero $\lceil \frac{\alpha}{2} B \rceil$ e $\lceil (1 - \frac\alpha2) B \rceil$ in ordine crescente.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=percentile
t := Replicates(rng, x, stat, B)
return Quantile(t, alpha/2), Quantile(t, 1-alpha/2)
```

::: algorithm alg:boot-t (Intervallo bootstrap-t)
In ingresso: i dati $x$, una statistica $s$, una formula per l'errore standard $\widehat{\operatorname{se}}$, il numero $B$, il livello $1 - \alpha$ e un generatore con seme. In uscita: l'intervallo bootstrap-t.

1. Calcola $\hat\theta = s(x)$ e $\widehat{\operatorname{se}}(x)$.
2. Per $b = 1, \dots, B$, estrai un ricampionamento $x^{*b}$. Se $\widehat{\operatorname{se}}(x^{*b}) > 0$, annota $Z_b^* = \frac{s(x^{*b}) - \hat\theta}{\widehat{\operatorname{se}}(x^{*b})}$.
3. Restituisci $\hat\theta - t_{1-\alpha/2}^* \widehat{\operatorname{se}}(x)$ e $\hat\theta - t_{\alpha/2}^* \widehat{\operatorname{se}}(x)$, con i quantili degli $Z_b^*$ annotati.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=bootstrap-t
theta, s := stat(x), se(x)
z := make([]float64, 0, B)
for range B {
    xs := Resample(rng, x)
    if sb := se(xs); sb > 0 {
        z = append(z, (stat(xs)-theta)/sb)
    }
}
return theta - Quantile(z, 1-alpha/2)*s, theta - Quantile(z, alpha/2)*s
```

Un ricampionamento con tutti i valori uguali ha $\widehat{\operatorname{se}}^* = 0$. Per dieci valori distinti la sua probabilità è $10 \cdot 10^{-10}$, e il codice lo scarta.

::: example ex:boot-sleep-intervals (Cinque intervalli per i dati sul sonno)
Per la media dei dati sul sonno, con $B = 2000$ ricampionamenti (seme 2026) ottieni $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.371$, $q_{0.025}^* = 0.96$ e $q_{0.975}^* = 2.42$. Gli intervalli al 95% sono:

| intervallo | inferiore | superiore |
| --- | --- | --- |
| normale, $1.58 \pm 1.96 \cdot 0.371$ | 0.85 | 2.31 |
| percentile | 0.96 | 2.42 |
| base, $3.16 - 2.42$ e $3.16 - 0.96$ | 0.74 | 2.20 |
| bootstrap-t | 0.93 | 3.05 |
| Student, $1.58 \pm 2.262 \cdot 0.389$ | 0.70 | 2.46 |

I quantili bootstrap-t sono $t_{0.025}^* = -3.78$ e $t_{0.975}^* = 1.67$, lontani da $\pm 2.262$ di Student. I ricampionamenti che non contengono il valore 4.6 hanno una media piccola e un $s^*$ piccolo, quindi il loro $Z^*$ è grande e negativo. Questo allunga l'intervallo verso destra. La @fig:boot-intervals disegna i cinque intervalli sopra l'istogramma delle repliche.
:::

::: figure fig:boot-intervals {fig=p2-boot-intervals width=0.68}
L'istogramma di 2000 medie bootstrap dei dati sul sonno e cinque intervalli al 95% per la media: gli intervalli normale, percentile, base e bootstrap-t, e l'intervallo t di Student in grigio. La linea tratteggiata è $\bar x = 1.58$.
:::

## Un cambio di parametro

Si può dare un parametro di scala o il suo logaritmo, una correlazione o la sua trasformazione di Fisher. Un metodo per costruire intervalli non dovrebbe dipendere da questa scelta. L'intervallo percentile ha questa proprietà.

::: proposition prop:boot-percentile-invariance (Gli intervalli percentile rispettano le applicazioni monotone)
Sia $m$ una funzione strettamente crescente e stima $\varphi = m(\theta)$ con $m(\hat\theta)$. Se l'intervallo percentile per $\varphi$ usa le repliche $m(\hat\theta_1^*), \dots, m(\hat\theta_B^*)$ degli stessi ricampionamenti, è $\big[ m(q_{\alpha/2}^*), \; m(q_{1-\alpha/2}^*) \big]$.
:::

::: proof
Poiché $m$ è strettamente crescente, $\hat\theta_a^* < \hat\theta_b^*$ esattamente quando $m(\hat\theta_a^*) < m(\hat\theta_b^*)$. Ordinare quindi i valori $m(\hat\theta_b^*)$ li mette nello stesso ordine dei $\hat\theta_b^*$, e il valore numero $k$ nel nuovo ordine è $m$ del valore numero $k$ nel vecchio ordine. Prendi $k = \lceil \frac\alpha2 B \rceil$ e $k = \lceil (1 - \frac\alpha2) B \rceil$.
:::

::: lean prop:boot-percentile-invariance
:::

Gli intervalli normale e base non hanno questa proprietà, poiché $m(2\hat\theta - q) \ne 2m(\hat\theta) - m(q)$ a meno che $m$ non sia affine. Non ce l'ha nemmeno l'intervallo bootstrap-t [@efron2016, Sezione 11.2]. La proprietà spiega quando l'intervallo percentile funziona. Supponi che qualche $m$ crescente renda sia $m(\hat\theta) - m(\theta)$ sia la sua copia bootstrap $m(\hat\theta^*) - m(\hat\theta)$ normali con media 0 e la stessa varianza. Allora l'intervallo percentile per $m(\theta)$ è corretto, e lo è anche la sua immagine per $\theta$. Non c'è bisogno di conoscere $m$.

## Copertura

La [[coverage-probability|probabilità di copertura]] di un intervallo bootstrap (@def:cint-coverage) è solo approssimativamente pari al suo livello. Una simulazione mostra quanto sia buona l'approssimazione. La @fig:boot-coverage estrae campioni dalla legge esponenziale con media 1, una legge asimmetrica, e conta quante volte ogni intervallo al 95% contiene 1.

::: figure fig:boot-coverage {fig=p2-boot-coverage width=0.68}
La copertura di tre intervalli bootstrap al 95% per la media di una legge esponenziale, in funzione della dimensione del campione $n$, da 1000 campioni per ogni $n$ e $B = 1000$ ricampionamenti per ogni campione. L'errore standard Monte Carlo di ogni punto è circa 0.007.
:::

Per $n = 5$ l'intervallo percentile copre nel 78% dei campioni e l'intervallo base nel 76%. L'intervallo bootstrap-t copre nel 93% e resta vicino al 95% per ogni $n$. Tutti e tre migliorano al crescere di $n$. Efron e Hastie descrivono un raffinamento dell'intervallo percentile, l'intervallo BCa, «bias-corrected and accelerated». Sposta e dilata i livelli dei percentili con due costanti stimate dai dati, e il suo errore di copertura è dell'ordine di $\frac1n$ invece di $\frac{1}{\sqrt n}$ [@efron2016, Sezione 11.4].

::: pitfall pit:boot-small-n (Intervalli bootstrap per campioni piccoli)
Un intervallo bootstrap costruito con cinque o dieci osservazioni può coprire molto meno spesso del suo livello dichiarato. La legge bootstrap descrive i dati, e un campione piccolo di una legge asimmetrica raramente contiene la sua coda lunga. Riporta il metodo, $B$ e la dimensione del campione, e non leggere un intervallo percentile costruito con dieci punti come un'affermazione al 95%.
:::

::: check chk:boot-intervals
1. Con $B = 1000$ e $\alpha = 0.1$, quali repliche in ordine crescente danno l'intervallo percentile?
2. L'intervallo percentile di una deviazione standard è $[2, 5]$. Qual è l'intervallo percentile della varianza a partire dagli stessi ricampionamenti?
3. Per $\hat\theta = 10$, $q_{0.025}^* = 8$ e $q_{0.975}^* = 15$, trova l'intervallo base.
:::
