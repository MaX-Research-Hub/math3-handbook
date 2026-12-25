---
title: "Un intervallo per una proporzione"
source: content/S22-statistics/09-confidence-intervals/02-cfi-proportion.md
source_hash: "13402c29"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha risposto alla domanda: se conosciamo $p$, dove cade $\hat{p}$? In pratica conosciamo $\hat{p}$ e vogliamo $p$. Un semplice fatto sulle distanze trasforma la prima domanda nella seconda.

## Invertire la regola

::: proposition prop:cfi-turn (Distanza in entrambe le direzioni)
Siano $x$, $p$ e $m \ge 0$ numeri. Allora $|x - p| \le m$ vale esattamente quando $x - m \le p \le x + m$.
:::

::: proof
$|x - p| \le m$ significa $-m \le x - p \le m$. Nella disuguaglianza di sinistra aggiungiamo $p$ e $m$ a entrambi i membri: $-m \le x - p$ è lo stesso di $p \le x + m$. Allo stesso modo, $x - p \le m$ è lo stesso di $x - m \le p$.
:::

A parole: $x$ è entro $m$ da $p$ esattamente quando $p$ è entro $m$ da $x$. La distanza è la stessa in entrambe le direzioni.

::: theorem thm:cfi-cover (L'intervallo copre il parametro)
Supponiamo che $\hat{p}$ abbia una distribuzione campionaria normale con centro $p$ ed errore standard $\operatorname{SE}$. Allora la probabilità che l'intervallo da $\hat{p} - 1.96\operatorname{SE}$ a $\hat{p} + 1.96\operatorname{SE}$ contenga $p$ è 0.95.
:::

::: proof
Per la @prop:cfi-turn con $x = \hat{p}$ e $m = 1.96\operatorname{SE}$, l'intervallo contiene $p$ esattamente quando $|\hat{p} - p| \le 1.96\operatorname{SE}$. Quindi i due eventi sono lo stesso evento e hanno la stessa probabilità. Per la @prop:sdi-95, questa probabilità è 0.95.
:::

La @fig:cfi-turn mostra la dimostrazione per $p = 0.4$ e $n = 100$. Un campione con $\hat{p}$ nella striscia colorata fornisce un intervallo che raggiunge $p$. Un campione con $\hat{p}$ fuori dalla striscia fornisce un intervallo che non raggiunge $p$.

::: figure fig:cfi-turn {fig=s22-cfi-turn width=1}
La distribuzione campionaria di $\hat{p}$ per $p = 0.4$ e $n = 100$, con il 95% centrale colorato, da 0.304 a 0.496. Tre campioni danno $\hat{p} = 0.35$, 0.45 e 0.53, ciascuno con l'intervallo $\hat{p} \pm 1.96\operatorname{SE}$. I primi due coprono $p$, il terzo no.
:::

## L'intervallo di confidenza

::: definition def:cfi-interval (Intervallo di confidenza)
Un **intervallo di confidenza** per un parametro è un intervallo calcolato da un campione mediante un metodo che produce un intervallo contenente il parametro in una proporzione nota $C$ di tutti i campioni. La proporzione $C$ è il **livello di confidenza** del metodo.
:::

L'errore standard nel @thm:cfi-cover contiene l'incognita $p$. Come nella Sezione 1, usiamo $\hat{p}$ al suo posto. Questo dà l'intervallo usato nei sondaggi.

::: definition def:cfi-proportion-interval (L'intervallo per una proporzione)
Per un campione casuale di dimensione $n$ con proporzione campionaria $\hat{p}$, l'intervallo di confidenza al 95% per $p$ è
$$ \hat{p} - 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} \quad \text{a} \quad \hat{p} + 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} . $$
:::

Dopo questa modifica il livello è ancora del 95%? L'intervallo ora ha una lunghezza casuale, quindi il @thm:cfi-cover non si applica direttamente. Possiamo verificarlo esattamente con la distribuzione binomiale. Per $p = 0.4$ e $n = 100$, sommiamo le probabilità di tutti i $k$ da 0 a 100 per cui l'intervallo di $\hat{p} = \frac{k}{100}$ contiene 0.4. La somma è circa 0.948. Per $p = 0.5$ e $n = 1000$ è circa 0.946. Quindi il livello è vicino al 95% quando il campione ha almeno 10 successi e 10 insuccessi, la regola del Capitolo 8.

::: example ex:cfi-park (Il parco)
Nel sondaggio di 1000 elettori con $\hat{p} = 0.52$, il margine d'errore è circa 0.031. L'intervallo di confidenza al 95% per $p$ va da $0.52 - 0.031 = 0.489$ a $0.52 + 0.031 = 0.551$. Quindi il sostegno al parco può essere inferiore alla metà. Il sondaggio non dimostra che una maggioranza sostiene il parco.
:::

::: example ex:cfi-small-poll (Due sondaggi)
Nella @fig:cfi-opening il sondaggio di 400 elettori ha $\hat{p} = 0.55$ e il margine $1.96\sqrt{\frac{0.55 \cdot 0.45}{400}} \approx 0.049$. Il suo intervallo va da 0.501 a 0.599. Il sondaggio di 1500 elettori ha $\hat{p} = 0.51$ e il margine 0.025, quindi il suo intervallo va da 0.485 a 0.535. Entrambi gli intervalli contengono i valori da 0.501 a 0.535.
:::

::: pitfall
La regola dei 10 successi e 10 insuccessi è importante. Per $p = 0.05$ e $n = 20$, l'intervallo della @def:cfi-proportion-interval contiene $p$ in solo circa il 64% di tutti i campioni. Un motivo: un campione senza successi dà $\hat{p} = 0$ e l'intervallo da 0 a 0, che non contiene nessun $p > 0$.
:::

::: check chk:cfi-proportion
1. Un campione casuale di 500 studenti mostra che il 60% suona uno strumento. Trova l'intervallo di confidenza al 95% per la proporzione di tutti gli studenti.
2. Un sondaggio dà l'intervallo da 0.42 a 0.48. Qual era $\hat{p}$ e qual era il margine d'errore?
3. L'intervallo della domanda 1 è affidabile secondo la regola dei 10 successi e 10 insuccessi?
:::
