---
title: "Stringere $2^{\\sqrt{2}}$"
source: content/S18-exponentials-and-logarithms/03-real-exponents/02-rexp-squeeze.md
source_hash: "11740335"
translator: agent
reviewed_by: ""
---

Il numero $\sqrt{2}$ non è una frazione (S15, @thm:surd-root2). Quindi il Capitolo 2 non dà alcun significato a $2^{\sqrt{2}}$. In questa sezione stringiamo questo numero tra potenze con esponenti razionali e mostriamo che la morsa si chiude su un solo numero.

## Decimali dell'esponente

I decimali di $\sqrt{2} = 1.41421356\ldots$ danno numeri razionali minori e maggiori di $\sqrt{2}$:
$$1.4 < \sqrt{2} < 1.5, \quad 1.41 < \sqrt{2} < 1.42, \quad 1.414 < \sqrt{2} < 1.415, \quad \ldots$$
Ogni estremo è una frazione, come $1.41 = \frac{141}{100}$, quindi 2 elevato a quella potenza ha un significato. Se $2^{\sqrt{2}}$ deve rispettare la regola d'ordine della @sec:rexp-order, deve trovarsi tra $2^{1.4}$ e $2^{1.5}$, tra $2^{1.41}$ e $2^{1.42}$, e così via. La tabella mostra questi estremi.

| esponenti | potenza inferiore | potenza superiore | ampiezza |
|---|---|---|---|
| 1.4 e 1.5 | 2.639016 | 2.828427 | 0.19 |
| 1.41 e 1.42 | 2.657372 | 2.675855 | 0.018 |
| 1.414 e 1.415 | 2.664750 | 2.666597 | 0.0018 |
| 1.4142 e 1.4143 | 2.665119 | 2.665304 | 0.00018 |
| 1.41421 e 1.41422 | 2.665138 | 2.665156 | 0.000018 |

Ogni riga fissa un decimale in più della risposta. La tabella dice che $2^{\sqrt{2}} = 2.66514\ldots$ La @fig:rexp-nested mostra le prime tre righe come intervalli, e la @fig:rexp-zoom le mostra sul grafico.

::: figure fig:rexp-nested {fig=s18-rexp-nested width=1}
La morsa. (a) Gli intervalli degli esponenti $[1.4, 1.5]$, $[1.41, 1.42]$ e $[1.414, 1.415]$ attorno a $\sqrt{2}$. (b) Gli intervalli delle potenze $\left[2^{1.4}, 2^{1.5}\right]$, $\left[2^{1.41}, 2^{1.42}\right]$ e $\left[2^{1.414}, 2^{1.415}\right]$. Ogni intervallo è contenuto in quello precedente.
:::

::: figure fig:rexp-zoom {fig=s18-rexp-zoom width=1}
La morsa sul grafico. (a) I punti di $y = 2^x$ in $x = 1.4$ e $x = 1.5$ individuano un rettangolo attorno al punto mancante sopra $\sqrt{2}$. (b) Uno zoom su quel rettangolo: i punti in $1.41$ e $1.42$ individuano un rettangolo più piccolo al suo interno.
:::

## Perché la morsa si chiude

Tre fatti fanno funzionare la morsa. Le potenze inferiori crescono da riga a riga, e quelle superiori decrescono, per la regola d'ordine. Ogni potenza inferiore è minore di ogni potenza superiore, per la stessa regola. E l'ampiezza delle righe tende a 0. Il terzo fatto richiede una dimostrazione, che si basa su una disuguaglianza per le radici.

::: proposition prop:rexp-root-bound (Una stima per la radice $n$-esima di una base maggiore di 1)
Sia $b > 1$ e sia $n \ge 1$ un numero intero. Allora $b^{1/n} - 1 \le \frac{b - 1}{n}$.
:::

::: proof
Sia $c = b^{1/n}$. Allora $c > 1$ per la @prop:rexp-above-one, e $c^n = b$. Moltiplicando si verifica che
$$b - 1 = c^n - 1 = (c - 1)\left(c^{n-1} + c^{n-2} + \cdots + c + 1\right).$$
La seconda parentesi ha $n$ termini, e ogni termine è almeno 1, perché $c > 1$. Quindi $b - 1 \ge (c - 1) \cdot n$. Dividiamo per $n$.
:::

Per $b = 2$ la stima dà $2^{1/n} - 1 \le \frac{1}{n}$. La @fig:rexp-root-bound mostra entrambi i membri da $n = 1$ a $10$.

::: figure fig:rexp-root-bound {fig=s18-rexp-root-bound width=0.75}
I numeri $2^{1/n} - 1$ (punti) e la stima $\frac{1}{n}$ (cerchietti) da $n = 1$ a $10$. I punti non superano mai i cerchietti, quindi $2^{1/n}$ si avvicina a 1 quanto vogliamo.
:::

Prendiamo ora una riga della tabella con $k$ decimali. I suoi esponenti sono $r$ e $s = r + \frac{1}{10^k}$, e $r < 1.5$. Per la proprietà del prodotto, l'ampiezza della riga è
$$2^s - 2^r = 2^r\left(2^{1/10^k} - 1\right) \le 2^{1.5} \cdot \frac{1}{10^k} < \frac{3}{10^k},$$
per la @prop:rexp-root-bound con $n = 10^k$. Quindi l'ampiezza della riga con $k$ decimali è minore di $3$ unità nella $k$-esima cifra decimale. Dopo un numero sufficiente di righe, l'ampiezza è minore di qualsiasi numero positivo fissato.

## Un solo numero in tutti gli intervalli

Gli intervalli delle potenze sono contenuti l'uno nell'altro, e le loroampiezze tendono a 0. Due numeri diversi possono trovarsi in tutti loro? No. Se due numeri $u < v$ si trovassero in tutti gli intervalli, allora ogni ampiezza sarebbe almeno $v - u$. Ma leampiezze diventano più piccole di $v - u$. Quindi al più un numero si trova in tutti gli intervalli.

Che almeno un numero si trovi in tutti gli intervalli è una proprietà dei numeri reali. Sulla retta dei numeri dice che i numeri reali non hanno buchi.

::: remark rem:rexp-complete (La completezza dei numeri reali)
Se intervalli chiusi sono contenuti l'uno nell'altro e le loroampiezze tendono a 0, allora esattamente un numero reale si trova in tutti loro. In questo libro prendiamo questa proprietà per buona. N1, *Analisi*, parte da qui e dimostra completamente i fatti di questo capitolo.
:::

Questo è il significato che diamo a $2^{\sqrt{2}}$: l'unico numero reale che si trova in tutti gli intervalli delle potenze. La stessa morsa funziona per ogni base maggiore di 1 e per ogni esponente reale.

::: definition def:rexp-real-power (Un esponente reale)
Sia $b > 1$ e sia $x$ un numero reale. La potenza $b^x$ è l'unico numero reale $c$ con $b^r \le c \le b^s$ per tutti i numeri razionali $r$ e $s$ con $r \le x \le s$. Un numero $x$ in posizione di esponente è un **esponente reale**.
:::

Per un $x$ razionale la definizione dà la vecchia potenza: la vecchia potenza $b^x$ sta tra $b^r$ e $b^s$ per la regola d'ordine, e solo un numero lo fa. Quindi il nuovo significato coincide con quello del Capitolo 2 ovunque il Capitolo 2 avesse un significato.

::: example ex:rexp-three-pi
Stringiamo $3^{\pi}$ con due decimali. Da $3.14 < \pi < 3.15$ si ottiene $3^{3.14} < 3^{\pi} < 3^{3.15}$, cioè $31.489 < 3^{\pi} < 31.837$. L'ampiezza è circa 0.35. Con la stima $3.141 < \pi < 3.142$ la calcolatrice dà $31.52 < 3^{\pi} < 31.56$, quindi $3^{\pi} = 31.5\ldots$
:::

Con ogni esponente reale consentito, i punti $(x, 2^x)$ riempiono una curva senza buchi. La @fig:rexp-curve la mostra.

::: figure fig:rexp-curve {fig=s18-rexp-curve width=0.8}
Il grafico di $y = 2^x$ per $-3 \le x \le 2$. Passa per ogni punto $(r, 2^r)$ con $r$ razionale, e per il punto $\left(\sqrt{2}, 2^{\sqrt{2}}\right) \approx (1.414, 2.665)$.
:::

::: check chk:rexp-squeeze
1. Usa $1.7 < \sqrt{3} < 1.8$ per trovare due potenze di 2 con esponenti razionali tra cui si trova $2^{\sqrt{3}}$. Calcolale con una calcolatrice.
2. Verifica la @prop:rexp-root-bound per $b = 9$ e $n = 2$.
3. Una riga della morsa di $2^{\sqrt{2}}$ usa 6 decimali. Trova una stima per la sua ampiezza.
4. Perché due numeri diversi non possono trovarsi in tutti gli intervalli della morsa?
:::
