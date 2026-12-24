---
title: Il grafico di una funzione lineare è una retta
source: content/S14-linear-functions/02-how-steep/03-slp-graph-line.md
source_hash: "046f37ca"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo tracciato i punti di $y = 3x + 1$ per i valori in ingresso 0, 1, 2, 3 e 4. Formavano una scala con gradini uguali, e un righello li toccava tutti. Ma un righello non è una dimostrazione. Forse i punti si curvano un po', meno della larghezza di una matita. E che dire dei valori in ingresso tra i numeri interi, come $\tfrac{1}{3}$ o $2.5$? In questa sezione dimostriamo che tutti i punti del grafico di una [[linear-function|funzione lineare]] giacciono su un'unica retta, e che la retta ha pendenza $m$.

## La pendenza tra due punti del grafico

Cominciamo dall'algebra. Prendi due punti del grafico di $y = mx + b$ e trova la pendenza tra loro.

::: proposition prop:slp-graph-slope (Pendenza tra due punti di un grafico)
Sia $y = mx + b$ una funzione lineare e siano $(x_1, y_1)$ e $(x_2, y_2)$ due punti del suo grafico con $x_1 \neq x_2$. Allora la pendenza tra loro è $m$.
:::

::: proof
I punti stanno sul grafico, quindi $y_1 = mx_1 + b$ e $y_2 = mx_2 + b$. La variazione verticale è
$$y_2 - y_1 = (mx_2 + b) - (mx_1 + b) = mx_2 - mx_1 = m \times (x_2 - x_1).$$
La variazione orizzontale è $x_2 - x_1$, e non è 0. Quindi la pendenza è $\frac{m \times (x_2 - x_1)}{x_2 - x_1} = m$.
:::

Questa è la proprietà dei gradini uguali del Capitolo 1 in una forma nuova. Lì, un aumento di $h$ nel valore in ingresso produceva un aumento di $m \times h$ nel valore in uscita. Qui la variazione orizzontale è l'aumento del valore in ingresso e la variazione verticale è l'aumento del valore in uscita.

## Il grafico è una retta

Ora uniamo l'algebra e la geometria. La dimostrazione usa il criterio per un punto su una retta, la @prop:slp-test, della sezione precedente.

::: theorem thm:slp-graph-line (Il grafico di una funzione lineare è una retta)
Il grafico di $y = mx + b$ è una retta con pendenza $m$. È la retta per i punti $(0, b)$ e $(1, m + b)$.
:::

::: proof
I punti $A = (0, b)$ e $B = (1, m + b)$ stanno sul grafico, perché $m \times 0 + b = b$ e $m \times 1 + b = m + b$. Sia $L$ la retta per $A$ e $B$. La variazione orizzontale da $A$ a $B$ è 1, quindi $L$ non è verticale e la sua pendenza è $\frac{(m + b) - b}{1} = m$.

Primo, mostriamo che ogni punto del grafico sta su $L$. Il punto $A$ sta su $L$. Sia $C = (x, mx + b)$ un punto del grafico con $x \neq 0$. Per la @prop:slp-graph-slope la pendenza da $A$ a $C$ è $m$. Per la @prop:slp-test, $C$ sta su $L$.

Poi mostriamo che ogni punto di $L$ sta sul grafico. Sia $D = (x, y)$ un punto di $L$. Se $x = 0$, allora $D$ è il punto in cui $L$ interseca l'asse verticale, e quel punto è $A$. Quindi $D$ sta sul grafico. Se $x \neq 0$, la pendenza da $A$ a $D$ è $m$ per il @thm:slp-same. Quindi $\frac{y - b}{x - 0} = m$, da cui $y - b = mx$ e $y = mx + b$. Quindi $D$ sta sul grafico.

Il grafico e la retta $L$ hanno quindi gli stessi punti.
:::

La @fig:slp-graph-line mostra la dimostrazione per $y = \tfrac{1}{2}x + 1$. I due triangoli colorati partono entrambi da $A = (0, 1)$. In ognuno la variazione verticale è $\tfrac{1}{2}$ di quella orizzontale.

::: figure fig:slp-graph-line {fig=s14-slp-graph-line width=0.65}
Il grafico di $y = \tfrac{1}{2}x + 1$. Da $A = (0, 1)$ a $B = (1, \tfrac{3}{2})$ la variazione orizzontale è 1 e la variazione verticale è $\tfrac{1}{2}$. Da $A$ a $C = (4, 3)$ la variazione orizzontale è 4 e la variazione verticale è 2. Ogni punto del grafico dà pendenza $\tfrac{1}{2}$ rispetto ad $A$, quindi sta sulla retta $AB$.
:::

Il teorema ha due parti, ed entrambe sono importanti. La prima dice che i punti del grafico non si allontanano dalla retta, nemmeno per valori in ingresso come $\tfrac{1}{3}$. La seconda dice che la retta non ha punti in più che non siano sul grafico. Quindi quando tracci la retta per due punti del grafico, tutta la retta è il grafico, e ogni suo punto risolve $y = mx + b$.

D'ora in poi chiamiamo $m$ la pendenza della funzione lineare $y = mx + b$, e parliamo della «retta $y = mx + b$». Il Capitolo 3 studia il secondo numero, $b$.

::: example ex:slp-draw-graph (Tracciare un grafico con due punti)
Traccia il grafico di $y = -2x + 3$.

Passo 1. Scegli due valori in ingresso lontani tra loro, per avere un disegno preciso: $x = -1$ e $x = 3$.

Passo 2. Calcola i valori in uscita: $(-2) \times (-1) + 3 = 5$ e $(-2) \times 3 + 3 = -3$. I punti sono $(-1, 5)$ e $(3, -3)$.

Passo 3. Traccia la retta per i due punti.

Passo 4. Verifica con un terzo punto. Per $x = 1$ il valore in uscita è $(-2) \times 1 + 3 = 1$, e la retta passa per $(1, 1)$. La pendenza della retta è $\frac{(-3) - 5}{3 - (-1)} = \frac{-8}{4} = -2$, che è $m$.
:::

## Relazioni proporzionali

Una [[proportional-relationship|relazione proporzionale]] $y = kx$ vista in S9 è una funzione lineare con $m = k$ e $b = 0$. Quindi il teorema dice che il suo grafico è la retta per l'origine con pendenza $k$. La [[constant-of-proportionality|costante di proporzionalità]] è la pendenza.

Per esempio, le mele costano 3 al chilogrammo. Il costo di $x$ kg è $y = 3x$. Il grafico è la retta per $(0, 0)$ e $(1, 3)$, con pendenza 3. La pendenza è il [[unit-rate|tasso unitario]], il prezzo di 1 kg. In S9 abbiamo visto che il grafico di una relazione proporzionale è una retta per l'origine. Ora abbiamo una dimostrazione, e sappiamo che la sua ripidità è il tasso unitario.

::: example ex:slp-not-line (Un controesempio)
Il grafico di $y = x^{2}$ non è una retta. Prendi i punti $(0, 0)$, $(1, 1)$ e $(2, 4)$ del grafico. La pendenza da $(0, 0)$ a $(1, 1)$ è 1. La pendenza da $(0, 0)$ a $(2, 4)$ è $\tfrac{4}{2} = 2$. Per il @thm:slp-same, due coppie di punti su un'unica retta danno la stessa pendenza. Quindi i tre punti non stanno su un'unica retta. Il grafico si curva, e in S15 lo disegniamo.
:::

::: pitfall pit:slp-first-number (La pendenza è il numero davanti a x)
Mai legge la pendenza di $y = 5 - 2x$ come 5, perché 5 è il primo numero nella formula. Ma la pendenza è il numero che moltiplica $x$. Scrivi la formula come $y = -2x + 5$: la pendenza è $-2$. Una verifica con due punti la conferma. Per $x = 0$ e $x = 1$ i valori in uscita sono 5 e 3, quindi la retta scende di 2 per ogni unità verso destra.
:::

::: check chk:slp-graph-line
1. Trova la pendenza di ogni retta: $y = 4x - 7$, $y = 6 - x$, $y = \tfrac{2}{3}x$, $y = 8$.
2. Trova due punti della retta $y = 3x - 2$ e usali per verificare che la sua pendenza è 3.
3. Il punto $(5, 13)$ sta sulla retta $y = 3x - 2$? E il punto $(-1, -4)$?
4. Un'auto consuma 6 litri di carburante ogni 100 km. Scrivi la regola per il carburante $f$ in litri in funzione di $d$ km, e indica la pendenza del suo grafico.
:::
