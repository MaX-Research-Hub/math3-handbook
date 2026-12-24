---
title: "Interessi più di una volta all'anno"
source: content/S18-exponentials-and-logarithms/05-compound-interest/02-cmpd-periods.md
source_hash: "dcc15271"
translator: agent
reviewed_by: ""
---

La banca B dell'inizio del capitolo accredita gli interessi ogni mese. Molte banche lo fanno, e alcune accreditano gli interessi ogni trimestre o addirittura ogni giorno. Il tasso è comunque espresso su base annua, ma la banca lo suddivide in parti uguali. In questa sezione troviamo il montante per un numero qualsiasi di parti e dimostriamo che più parti rendono sempre di più.

## Il periodo di capitalizzazione

::: definition def:cmpd-period (Periodo di capitalizzazione)
Una banca accredita gli interessi su un conto $n$ volte l'anno, a intervalli uguali. Ogni intervallo è un **periodo di capitalizzazione**. Con il tasso annuo $r$, il tasso per un periodo è $\frac{r}{n}$.
:::

Quindi un tasso del 12% annuo, accreditato mensilmente, ha $n = 12$ e rende $\frac{0.12}{12} = 0.01$, cioè l'1%, ogni mese. Accreditato trimestralmente, ha $n = 4$ e rende il 3% ogni trimestre. Il tasso annuo $r$ di un'offerta di questo tipo è il suo tasso nominale: il tasso che la banca dichiara.

::: proposition prop:cmpd-periods (Interessi $n$ volte all'anno)
Un capitale $P$ matura interessi al tasso annuo $r$, accreditati $n$ volte l'anno. Dopo $t$ anni, con $nt$ numero intero, il montante è
$$ A = P\left(1 + \frac{r}{n}\right)^{nt}. $$
:::

::: proof
Ogni periodo moltiplica il montante per $1 + \frac{r}{n}$, quindi il montante cresce di questo fattore, un passo per periodo. In $t$ anni ci sono $nt$ periodi, e la @prop:dbl-formula dà il montante $P\left(1 + \frac{r}{n}\right)^{nt}$.
:::

::: example ex:cmpd-quarterly
Kim risparmia 5000 per 3 anni al 4% annuo, accreditato trimestralmente. Quanto ha alla fine?

Qui $n = 4$, quindi ogni trimestre rende $\frac{0.04}{4} = 0.01$. In 3 anni ci sono 12 trimestri. Il montante è $5000 \cdot 1.01^{12} \approx 5634.13$. Con gli interessi una volta l'anno avrebbe $5000 \cdot 1.04^3 = 5624.32$.
:::

La @fig:cmpd-steps mostra il montante di 1000 al 12% per due anni, con interessi accreditati una volta l'anno, ogni trimestre e ogni mese. Tra due periodi il montante resta invariato, quindi ogni grafico è a gradini.

::: figure fig:cmpd-steps {fig=s18-cmpd-steps width=0.9}
1000 al 12% annuo per 2 anni. La scala annuale ha 2 gradini e finisce a 1254.40. La scala trimestrale ha 8 gradini e finisce a 1266.77. La scala mensile ha 24 piccoli gradini e finisce a 1269.73.
:::

::: pitfall pit:cmpd-rate-per-period (Il tasso per periodo)
Ben versa 1000 al 6% annuo, accreditato mensilmente, e calcola $1000 \cdot 1.06^{12} \approx 2012.20$ dopo un anno. Ha usato il tasso annuo per ogni mese. Il tasso mensile è $\frac{0.06}{12} = 0.005$, e il montante è $1000 \cdot 1.005^{12} \approx 1061.68$. Controlla l'ordine di grandezza di una risposta: il 6% di 1000 è 60, quindi il montante dopo un anno deve essere vicino a 1060.
:::

## Più periodi rendono di più

La tabella mostra 1000 dopo un anno al 12%, per diversi valori di $n$. I montanti crescono con $n$, ma sempre più lentamente.

| $n$ | 1 | 2 | 4 | 12 | 52 | 365 |
|---|---|---|---|---|---|---|
| montante | 1120.00 | 1123.60 | 1125.51 | 1126.83 | 1127.34 | 1127.47 |

Perché un periodo più breve rende di più? Dividiamo un periodo con tasso $s$ in due metà, ciascuna con tasso $\frac{s}{2}$. Un periodo dà il fattore $1 + s$. Due metà danno
$$ \left(1 + \frac{s}{2}\right)^2 = 1 + s + \frac{s^2}{4}. $$
Il termine aggiuntivo $\frac{s^2}{4}$ è l'interesse della seconda metà sull'interesse della prima metà. La @fig:cmpd-split lo mostra come il quadratino nell'angolo.

::: figure fig:cmpd-split {fig=s18-cmpd-split width=0.6}
Un quadrato di lato $1 + \frac{s}{2}$ per un periodo suddiviso in due metà. La sua area $\left(1 + \frac{s}{2}\right)^2$ è il fattore delle due metà. È composto da un quadrato di area 1, da due strisce di area $\frac{s}{2}$ e dal quadratino $\frac{s^2}{4}$, l'interesse sull'interesse all'interno del periodo.
:::

La disuguaglianza di Bernoulli trasforma questa figura in una dimostrazione per ogni suddivisione.

::: proposition prop:cmpd-split (Periodi più brevi rendono di più)
Sia $r > 0$, e siano $n$ e $k$ numeri interi con $n \ge 1$ e $k \ge 2$. Allora
$$ \left(1 + \frac{r}{kn}\right)^{kn} > \left(1 + \frac{r}{n}\right)^{n}. $$
Quindi se ogni periodo è suddiviso in $k$ periodi uguali, il montante dopo un anno cresce.
:::

::: proof
Poniamo $s = \frac{r}{kn} > 0$. Per la @prop:cmpd-beats-simple con $t = k \ge 2$, $(1 + s)^k > 1 + ks = 1 + \frac{r}{n}$. Entrambi i membri sono positivi, quindi possiamo elevarli alla potenza $n$ mantenendo l'ordine (@prop:rtx-power-order):
$$ \left(1 + \frac{r}{kn}\right)^{kn} = \left((1 + s)^k\right)^n > \left(1 + \frac{r}{n}\right)^n. $$
:::

Quindi gli interessi mensili battono quelli trimestrali ($k = 3$), e quelli trimestrali battono quelli annuali ($k = 4$). Gli interessi giornalieri con $n = 365$ battono quelli annuali, ma la proposizione non li confronta con quelli mensili, poiché 365 non è multiplo di 12. L'@exr:cmpd-not-multiple mostra che l'ordine vale comunque in quel caso.

La @fig:cmpd-often rappresenta il montante dopo un anno in funzione di $n$. I punti crescono, ma sembrano restare sotto 1128. Si fermano sotto un limite, oppure crescerebbero senza fine se la banca accreditasse gli interessi ogni ora, ogni secondo, o ancora più spesso? Torniamo su questa domanda alla fine del capitolo.

::: figure fig:cmpd-often {fig=s18-cmpd-often width=0.85}
Il montante di 1000 dopo un anno al 12%, accreditato $n$ volte l'anno, per $n = 1, 2, 3, \dots, 24$ e per $n = 52$ e $n = 365$. I punti crescono sempre più lentamente. La linea tratteggiata è a 1127.50.
:::

::: check chk:cmpd-periods
1. Trova il montante di 8000 dopo 2 anni al 6% annuo, accreditato mensilmente.
2. Un conto rende il 5% annuo, accreditato ogni semestre. Qual è il tasso per un periodo, e quanti periodi ci sono in 4 anni?
3. Qual è maggiore, $1.02^{6}$ o $1.01^{12}$? Rispondi con la @prop:cmpd-split, poi verifica con una calcolatrice.
4. Spiega con il termine aggiuntivo $\frac{s^2}{4}$ perché il guadagno dalla suddivisione è piccolo quando il tasso è piccolo.
:::
