---
title: "Due macchine in fila"
source: content/S17-functions-and-graphs/05-composite-functions/01-fcomp-row.md
source_hash: "7b8ec6a1"
translator: agent
reviewed_by: ""
---

La macchina della @fig:fcomp-opening ha due parti. La prima parte $f$ aggiunge 3, e la seconda parte $g$ eleva al quadrato. L'uscita di $f$ è l'ingresso di $g$. In questa sezione diamo un nome e un dominio a questa fila di macchine.

## La composizione

::: definition def:fcomp-composition (Composizione)
Siano $f$ e $g$ funzioni. La composizione $g \circ f$ è la funzione con la regola
$$ (g \circ f)(x) = g\big(f(x)\big). $$
Il suo dominio è l'insieme di tutti gli $x$ nel dominio di $f$ tali che $f(x)$ sia nel dominio di $g$.
:::

Si legge $g \circ f$ come «$g$ dopo $f$». La funzione $g \circ f$ è una **funzione composta**, e l'operazione che la costruisce a partire da $f$ e $g$ è la composizione. La funzione $f$ è la funzione interna, e $g$ è la funzione esterna. La funzione interna agisce per prima, benché la scriviamo a destra. Questo ordine deriva dalla formula $g(f(x))$: l'ingresso $x$ entra prima in $f$, e $f(x)$ entra in $g$.

Il dominio nella definizione contiene esattamente gli ingressi per i quali entrambe le macchine funzionano. Il numero $x$ deve essere un ingresso di $f$, e l'uscita $f(x)$ deve essere un ingresso di $g$. Quando $f$ e $g$ hanno dominio $\mathbb{R}$, anche la composta $g \circ f$ ha dominio $\mathbb{R}$.

::: example ex:fcomp-formulas (Composizione da formule)
Siano $f(x) = x + 3$ e $g(x) = x^2$. Allora
$$ (g \circ f)(x) = g(x + 3) = (x + 3)^2, \qquad (f \circ g)(x) = f(x^2) = x^2 + 3. $$
Per $x = 2$, la prima dà $25$ e la seconda dà $7$. Per calcolare $g(x + 3)$, si sostituisce l'intera espressione $x + 3$ alla variabile nella regola di $g$. Le parentesi attorno a $x + 3$ sono necessarie.
:::

Una regola come $g(x) = x^2$ usa la lettera $x$ come segnaposto. La regola dice «eleva al quadrato l'ingresso», e il nome dell'ingresso non conta. Quindi $g(u) = u^2$ e $g(t) = t^2$ descrivono la stessa funzione. Quando componiamo, il segnaposto di $g$ riceve l'uscita di $f$.

## Composizione da tabelle e frecce

Una funzione su un insieme finito può essere data mediante una tabella o mediante frecce. Funzioni di questo tipo si compongono un ingresso alla volta.

::: example ex:fcomp-arrows (Composizione con frecce)
Siano $f$ e $g$ funzioni sull'insieme $\{1, 2, 3, 4\}$ con questi valori.

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $f(x)$ | 2 | 3 | 3 | 1 |
| $g(x)$ | 4 | 1 | 2 | 4 |

Per $g \circ f$ seguiamo la freccia di $f$ e poi la freccia di $g$, come nella @fig:fcomp-arrows. Quindi $(g \circ f)(1) = g(2) = 1$, $(g \circ f)(2) = g(3) = 2$, $(g \circ f)(3) = g(3) = 2$ e $(g \circ f)(4) = g(1) = 4$. Nell'altro ordine, $(f \circ g)(1) = f(4) = 1$, $(f \circ g)(2) = f(1) = 2$, $(f \circ g)(3) = f(2) = 3$ e $(f \circ g)(4) = f(4) = 1$.
:::

::: figure fig:fcomp-arrows {fig=s17-fcomp-arrows width=0.8}
Le frecce di $f$ (a sinistra) e di $g$ (a destra) sull'insieme $\{1, 2, 3, 4\}$. Per trovare $(g \circ f)(x)$, segui una freccia di $f$ e poi una freccia di $g$.
:::

## Composizione da grafici

Quando $f$ e $g$ sono date da grafici, si legge $f(x)$ dal grafico di $f$. Poi si cerca questo numero sull'asse $x$ del grafico di $g$ e si legge lì il valore di $g$.

::: example ex:fcomp-read (Leggere una composizione da grafici)
I grafici di $f$ e $g$ nella @fig:fcomp-read sono formati da segmenti. Il grafico di $f$ passa per $(0, 1)$, $(2, 3)$ e $(4, 2)$. Il grafico di $g$ passa per $(0, 4)$, $(2, 0)$ e $(4, 2)$.

Per $(g \circ f)(0)$ si legge $f(0) = 1$. Sul segmento di $g$ da $(0, 4)$ a $(2, 0)$ la pendenza è $-2$, quindi $g(1) = 2$. Quindi $(g \circ f)(0) = 2$. Allo stesso modo, $(g \circ f)(4) = g(2) = 0$ e $(f \circ g)(2) = f(0) = 1$.
:::

::: figure fig:fcomp-read {fig=s17-fcomp-read width=1}
(a) Il grafico di $f$. (b) Il grafico di $g$. Il percorso tratteggiato legge $(g \circ f)(0)$: da $x = 0$ fino al grafico di $f$ si ottiene $f(0) = 1$, e da 1 sull'asse del pannello (b) fino al grafico di $g$ si ottiene $g(1) = 2$.
:::

## Le trasformazioni del Capitolo 2 sono composizioni

Le trasformazioni del Capitolo 2 cambiano una funzione mediante macchine semplici. Sia $s_c(x) = x + c$ la macchina che aggiunge $c$, e sia $m_a(x) = ax$ la macchina che moltiplica per $a$.

::: proposition prop:fcomp-moves (Trasformazioni come composizioni)
Sia $f$ una funzione, e siano $a$, $c$, $h$ e $k$ numeri. Per ogni $x$ per cui i membri destri sono definiti:

1. $f(x) + k = (s_k \circ f)(x)$ e $a f(x) = (m_a \circ f)(x)$;
2. $f(x - h) = (f \circ s_{-h})(x)$ e $f(ax) = (f \circ m_a)(x)$.
:::

::: proof
Per la @def:fcomp-composition, $(s_k \circ f)(x) = s_k\big(f(x)\big) = f(x) + k$ e $(m_a \circ f)(x) = m_a\big(f(x)\big) = a f(x)$. Allo stesso modo, $(f \circ s_{-h})(x) = f\big(s_{-h}(x)\big) = f(x - h)$ e $(f \circ m_a)(x) = f(ax)$.
:::

Quindi una trasformazione delle uscite colloca una macchina dopo $f$, a sinistra di $f$. Una trasformazione degli ingressi colloca una macchina prima di $f$, a destra di $f$. Questo spiega una regola del Capitolo 2. Una trasformazione delle uscite agisce su $y$ nella direzione attesa, perché agisce dopo $f$. Una trasformazione degli ingressi agisce su $x$ nella direzione opposta: la macchina $s_{-h}$ viene per prima, e il punto che dava il valore vecchio $f(p)$ ora si trova in $x = p + h$.

::: pitfall pit:fcomp-product (La composizione non è la moltiplicazione)
La composta $g \circ f$ non è il prodotto di $g$ e $f$. Per $f(x) = x + 3$ e $g(x) = x^2$, la composta è $(g \circ f)(x) = (x + 3)^2$, mentre il prodotto è $g(x) f(x) = x^2(x + 3)$. In $x = 1$ la prima dà 16 e la seconda dà 4.
:::

::: check chk:fcomp-row
1. Siano $f(x) = 2x - 5$ e $g(x) = x^2 + x$. Calcola $(g \circ f)(3)$, $(f \circ g)(3)$ e una formula per $g \circ f$.
2. Usa la tabella dell'@ex:fcomp-arrows per trovare $(f \circ f)(x)$ e $(g \circ g)(x)$ per $x = 1, 2, 3, 4$.
3. Usa la @fig:fcomp-read per trovare $(g \circ f)(2)$ e $(f \circ g)(4)$.
4. Scrivi $f(3x) - 1$ come composizione di $f$ con le macchine $s_c$ e $m_a$.
:::
