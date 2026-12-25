---
title: "Pendenze degli esponenziali e del seno"
source: content/S24-precalculus/09-secant-slopes/04-sec-exp-sin.md
source_hash: "3806386d"
translator: agent
reviewed_by: ""
---

Riprendiamo la domanda del capitolo: quanto è ripido il grafico di $y = 2^x$ in $(0, 1)$? La secante con passo $h$ ha pendenza $\frac{2^h - 1}{h}$. Qui nessuna semplificazione algebrica elimina la $h$, quindi cominciamo con una tabella da entrambe le parti.

| $h$ | 1 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 1 | 0.7177 | 0.6956 | 0.6934 |
| $\frac{2^{-h} - 1}{-h}$ | 0.5 | 0.6697 | 0.6908 | 0.6929 |

Le pendenze da destra decrescono e quelle da sinistra crescono, ed entrambe si stabilizzano vicino a $0.693$. In S18, la @prop:logd-slope ha dimostrato che una successione di corde dà il numero $\ln 2 = 0.693\,147\ldots$ Per dimostrare che ogni successione di passi dà lo stesso risultato, trattiamo prima la base $e$.

## La pendenza di $e$ elevato a $x$

Le corde della @prop:enum-chord in S18 vengono dalle due successioni $\left(1 + \frac1k\right)^k$ e $\left(1 + \frac1k\right)^{k+1}$, che tendono a $e$ per la @prop:sql-e-limit. Danno le stime $1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$ per i passi $h = \frac1k$. Gli altri passi stanno tra due di questi.

::: lemma lem:sec-exp-bounds (Stime per le corde di $e$ elevato a $x$)
Sia $0 < |h| \le \frac12$ e sia $k$ il numero intero tale che $k \le \frac{1}{|h|} < k + 1$. Allora $k \ge 2$ e
$$ \frac{k - 1}{k + 1} < \frac{e^h - 1}{h} < \frac{k + 1}{k - 1}. $$
:::

::: proof
Poiché $\frac{1}{|h|} \ge 2$, si ha $k \ge 2$ e $\frac{1}{k + 1} < |h| \le \frac1k$. Supponiamo dapprima $h > 0$. Per la regola sull'ordine (@prop:rexp-order-real), $e^{1/(k+1)} < e^h \le e^{1/k}$. La @prop:enum-chord con i passi $\frac{1}{k + 1}$ e $\frac1k$ dà
$$ 1 + \frac{1}{k + 1} < e^h < \frac{1}{1 - \frac1k} = \frac{k}{k - 1}, \qquad \text{quindi} \qquad \frac{1}{k + 1} < e^h - 1 < \frac{1}{k - 1}. $$
Dividiamo per $h$ e usiamo $k \le \frac1h < k + 1$: il quoziente è compreso tra $\frac{k}{k + 1}$ e $\frac{k + 1}{k - 1}$, e $\frac{k}{k + 1} > \frac{k - 1}{k + 1}$.

Ora sia $h = -u$ con $u > 0$. Allora
$$ \frac{e^{-u} - 1}{-u} = \frac{1 - e^{-u}}{u} = e^{-u} \cdot \frac{e^u - 1}{u}. $$
Il caso precedente dà $\frac{k}{k + 1} < \frac{e^u - 1}{u} < \frac{k + 1}{k - 1}$ e $1 < e^u < \frac{k}{k - 1}$, quindi $\frac{k - 1}{k} < e^{-u} < 1$. Moltiplichiamo le due stime: $\frac{k - 1}{k} \cdot \frac{k}{k + 1} = \frac{k - 1}{k + 1}$ in basso e $\frac{k + 1}{k - 1}$ in alto.
:::

::: theorem thm:sec-exp (La pendenza di $e$ elevato a $x$)
Il grafico di $y = e^x$ ha pendenza $e^a$ nel punto $(a, e^a)$. In particolare, la sua pendenza in $(0, 1)$ è 1.
:::

::: proof
Supponiamo dapprima che $a = 0$ e sia $h_n \ne 0$ con $h_n \to 0$. Da un certo indice in poi, $|h_n| \le \frac12$. Sia $k_n$ il numero intero del @lem:sec-exp-bounds. Allora $k_n + 1 > \frac{1}{|h_n|}$ e $\frac{1}{|h_n|} \to \infty$ per la @prop:sql-reciprocal, quindi $k_n \to \infty$. Le due stime del lemma sono
$$ \frac{k_n - 1}{k_n + 1} = 1 - \frac{2}{k_n + 1} \qquad \text{e} \qquad \frac{k_n + 1}{k_n - 1} = 1 + \frac{2}{k_n - 1}, $$
ed entrambi tendono a 1. Il @thm:sql-squeeze dà $\frac{e^{h_n} - 1}{h_n} \to 1$.

Per ogni $a$, le proprietà delle potenze danno $e^{a + h} - e^a = e^a\left(e^h - 1\right)$. Quindi la pendenza della secante in $a$ è $e^a$ volte la pendenza della secante in 0, e tende a $e^a \cdot 1$ per la regola del prodotto per una costante.
:::

Quindi il grafico di $e^x$ è ripido in ogni punto quanto è alto. Le altre basi si trattano con il logaritmo naturale.

::: corollary cor:sec-base (La pendenza di $b$ elevato a $x$)
Sia $b > 0$. Il grafico di $y = b^x$ ha pendenza $(\ln b)\, b^a$ nel punto $(a, b^a)$. Per $b = 2$ la pendenza in $(0, 1)$ è $\ln 2 = 0.693\,147\ldots$
:::

::: proof
Sia $c = \ln b$, quindi $b = e^c$ e $b^x = e^{cx}$. Se $c = 0$, allora $b = 1$, la funzione è costante e la sua pendenza è $0 = (\ln 1) \cdot 1$. Sia $c \ne 0$ e sia $h_n \ne 0$ con $h_n \to 0$. Poniamo $u_n = c h_n$, che è diverso da 0 e tende a 0. Allora
$$ \frac{b^{h_n} - 1}{h_n} = c \cdot \frac{e^{u_n} - 1}{u_n} \to c \cdot 1 = c $$
per il @thm:sec-exp. In un punto $a$, il fattore $b^a$ esce come nella dimostrazione del teorema.
:::

Questo risponde alla domanda all'inizio del capitolo. Il grafico di $2^x$ ha pendenza $\ln 2 \approx 0.693$ in $(0, 1)$, e lì la sua tangente è $y = 1 + 0.693\,147\ldots \cdot x$. La @fig:sec-exp-slopes rappresenta le pendenze delle secanti di tre funzioni esponenziali in funzione del passo. Ogni curva ha un buco in $h = 0$, e l'altezza del buco è la pendenza: $\ln 2$, 1 e $\ln 3$.

::: figure fig:sec-exp-slopes {fig=s24-sec-exp-slopes width=0.8}
Le pendenze delle secanti $\frac{b^h - 1}{h}$ in $(0, 1)$ in funzione del passo $h$, per $b = 2$, $e$ e $3$. Ogni curva ha un buco in $h = 0$, alle altezze $\ln 2 = 0.693$, $1$ e $\ln 3 = 1.099$.
:::

## La pendenza del seno

Per il seno in 0 la pendenza della retta secante è $\frac{\sin h - 0}{h} = \frac{\sin h}{h}$, il quoziente del @thm:nfo-sinc. Per il coseno in 0 si ha $\frac{\cos h - 1}{h}$.

::: lemma lem:sec-sin-zero (Seno e coseno in 0)
Sia $h_n \ne 0$ con $h_n \to 0$. Allora $\frac{\sin h_n}{h_n} \to 1$ e $\frac{\cos h_n - 1}{h_n} \to 0$.
:::

::: proof
Da un certo indice in poi, $|h_n| < \frac{\pi}{2}$, e il @thm:nfo-sinc dà $\cos h_n < \frac{\sin h_n}{h_n} < 1$. Per la @prop:sql-inside, $\cos h_n \to \cos 0 = 1$, e il teorema del confronto dà il primo limite. Per il secondo, la formula di duplicazione $\cos 2v = 1 - 2\sin^2 v$ con $v = \frac{h}{2}$ dà
$$ \frac{\cos h - 1}{h} = \frac{-2\sin^2 \frac{h}{2}}{h} = -\sin\frac{h}{2} \cdot \frac{\sin \frac{h}{2}}{\frac{h}{2}}. $$
Con $h = h_n$, il primo fattore tende a $\sin 0 = 0$ per la @prop:sql-inside. Il secondo tende a 1 per la prima parte, usata con i passi $\frac{h_n}{2} \to 0$. Il prodotto tende a 0.
:::

::: theorem thm:sec-sin (Le pendenze del seno e del coseno)
In $x = a$, il grafico di $y = \sin x$ ha pendenza $\cos a$, e il grafico di $y = \cos x$ ha pendenza $-\sin a$.
:::

::: proof
Per la [[addition-formulas|formula di addizione]], $\sin(a + h) = \sin a \cos h + \cos a \sin h$. Quindi
$$ \frac{\sin(a + h) - \sin a}{h} = \sin a \cdot \frac{\cos h - 1}{h} + \cos a \cdot \frac{\sin h}{h}. $$
Per successioni $h_n \to 0$, il @lem:sec-sin-zero e il @thm:sql-rules danno il limite $\sin a \cdot 0 + \cos a \cdot 1 = \cos a$. Allo stesso modo $\cos(a + h) = \cos a \cos h - \sin a \sin h$ dà
$$ \frac{\cos(a + h) - \cos a}{h} = \cos a \cdot \frac{\cos h - 1}{h} - \sin a \cdot \frac{\sin h}{h} \to -\sin a. $$
:::

La @fig:sec-sin-slopes mostra le tangenti del seno in cinque punti. In $0$ e $2\pi$ la pendenza è $\cos 0 = 1$, e la tangente è la retta $y = x$ vicino all'origine. In $\frac{\pi}{2}$ e $\frac{3\pi}{2}$ la pendenza è 0, e in $\pi$ è $-1$.

::: figure fig:sec-sin-slopes {fig=s24-sec-sin-slopes width=0.9}
Il grafico di $y = \sin x$ per $0 \le x \le 2\pi$, con brevi tratti di tangente in $x = 0$, $\frac{\pi}{2}$, $\pi$, $\frac{3\pi}{2}$ e $2\pi$. Le loro pendenze sono $1$, $0$, $-1$, $0$ e $1$, i valori di $\cos x$ in quei punti.
:::

::: pitfall pit:sec-degrees (La pendenza del seno richiede i radianti)
Se $x$ è misurato in gradi, la funzione è $\sin\left(\frac{\pi x}{180}\right)$ in radianti, e la sua pendenza in 0 è $\frac{\pi}{180} \approx 0.017\,45$, non 1. Una calcolatrice in gradi dà $\frac{\sin 1^\circ}{1} = 0.017\,45$. I risultati semplici $\sin \to \cos$ e $\cos \to -\sin$ valgono solo in radianti, ed è per questo che l'analisi misura gli angoli in radianti.
:::

::: check chk:sec-exp-sin
1. Trova la pendenza di $y = e^x$ in $x = 2$ e in $x = \ln 5$.
2. Trova la pendenza di $y = 3^x$ in $(0, 1)$ con tre decimali, e quella di $y = \left(\frac12\right)^x$ in $(0, 1)$.
3. Trova la retta tangente a $y = \sin x$ in $(\pi, 0)$ e a $y = \cos x$ in $\left(\frac{\pi}{2}, 0\right)$.
4. In quali punti di $[0, 2\pi]$ il grafico di $\cos x$ ha pendenza $-1$?
:::
