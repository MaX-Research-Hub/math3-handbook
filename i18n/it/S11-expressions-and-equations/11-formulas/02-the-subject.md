---
title: Ricavare una lettera da una formula
source: content/S11-expressions-and-equations/11-formulas/02-the-subject.md
source_hash: "0829bdc6"
translator: agent
reviewed_by: ""
---

Un tappeto ha un'area di $24$ metri quadrati e una lunghezza di $6$ m. Quanto è largo? La formula $A = lw$ dà l'area a partire dai lati, ma qui conosciamo l'area e cerchiamo un lato. La @fig:for-area-rect mostra il tappeto.

::: figure fig:for-area-rect {fig=s11-for-area-rect width=0.55}
Un tappeto di area $A = 24$ e lunghezza $l = 6$. La larghezza è il numero di file: $24$ quadrati in file da $6$ formano $4$ file.
:::

Inseriamo i numeri nella formula: $24 = 6w$. Questa è un'[[equation|equazione]] con un'incognita, e la risolviamo come nel Capitolo 6: dividiamo entrambi i membri per 6 e otteniamo $w = 4$. Se abbiamo tanti tappeti, possiamo fare la stessa divisione una volta sola con le lettere e ottenere una formula per $w$.

::: definition def:for-subject (La lettera isolata di una formula) {lean="none: a word of school language for the letter that stands on its own on the left"}
La lettera che sta da sola in un membro di una formula, di solito nel primo membro, è la **lettera isolata** della formula. **Ricavare una lettera** da una formula significa trasformare la formula in una equivalente, in cui è isolata quella lettera. La nuova formula si chiama anche **formula inversa**.
:::

La lettera isolata di $A = lw$ è $A$. La lettera isolata di $F = 1.8C + 32$ è $F$. Una formula dà la lettera isolata quando conosci le altre. Per trovare un'altra lettera, devi ricavarla.

## Lettere e numeri fianco a fianco

Per ricavare una lettera dalla formula usi le mosse che trasformano un'equazione in [[equivalent-equations|equazioni equivalenti]]. Fai la stessa cosa su entrambi i membri. Le lettere che non vuoi ricavare si comportano come numeri. La @fig:for-side-by-side ricava $w$ da $A = lw$, accanto all'equazione $15 = 5w$ del rettangolo della @fig:for-rectangle.

::: figure fig:for-side-by-side {fig=s11-for-side-by-side width=0.75}
Gli stessi passi con i numeri e con le lettere. (a) Inizio. (b) Dividi entrambi i membri per il numero davanti a $w$. (c) Semplifica. (d) Scambia i due membri, così $w$ sta a sinistra.
:::

Quindi $w = \frac{A}{l}$. Per il tappeto, $w = \frac{24}{6} = 4$ m, come prima. In ogni riga della figura le due colonne hanno la stessa forma. Il passo «dividi entrambi i membri per $l$» richiede $l \ne 0$, come il passo «dividi per 5» richiede $5 \ne 0$. Un rettangolo ha $l > 0$, quindi il passo è lecito.

## Annullare i passi in ordine inverso

La formula $F = 1.8C + 32$ calcola $F$ da $C$ in due passi: moltiplica per $1.8$, poi aggiunge $32$. Per ricavare $C$, annulliamo i passi con le loro operazioni inverse, nell'ordine inverso. La @fig:for-temp-machine mostra le due file di macchine.

::: figure fig:for-temp-machine {fig=s11-for-temp-machine width=0.75}
(a) La formula $F = 1.8C + 32$ come due macchine, e le macchine che le annullano, in ordine inverso. (b) Le due file per $C = 100$: in avanti fino a $212$, e indietro fino a $100$.
:::

::: example ex:for-temp-subject (Ricavare C dalla formula)
Ricava $C$ da $F = 1.8C + 32$.

$$
\begin{aligned} F&=1.8C+32&& \text{inizio}\\ F-32&=1.8C&& \text{togli 32}\\ \frac{F-32}{1.8}&=C&& \text{dividi per 1.8}\\ C&=\frac{F-32}{1.8}&& \text{scambia i membri} \end{aligned}
$$

Prova con numeri che conosci: $F = 212$ dà $C = \frac{180}{1.8} = 100$. Copri la parte destra e rifai i passi.
:::

Ora Sam può infornare. Per $F = 350$ la formula dà $C = \frac{350 - 32}{1.8} = \frac{318}{1.8} \approx 176.7$. Sam imposta il forno a circa $177$ gradi Celsius. È il numero con il punto interrogativo nella @fig:for-opening.

Gli stessi passi valgono per ogni formula di questa forma. Li scriviamo una volta sola con le lettere.

::: proposition prop:for-linear-subject (Ricavare x da y = ax + b)
Siano $a$, $b$, $x$, $y$ numeri con $a \ne 0$. Allora $y = ax + b$ è vero esattamente quando lo è $x = \frac{y - b}{a}$.
:::

::: proof
Supponiamo che $y = ax + b$. Togliamo $b$ da entrambi i membri: $y - b = ax$. Dividiamo entrambi i membri per $a$, che è lecito perché $a \ne 0$: $\frac{y - b}{a} = x$. Ora supponiamo che $x = \frac{y - b}{a}$. Moltiplichiamo entrambi i membri per $a$: $ax = y - b$. Aggiungiamo $b$ a entrambi i membri: $ax + b = y$. Quindi ogni equazione segue dall'altra.
:::

::: lean prop:for-linear-subject
:::

Per $F = 1.8C + 32$ prendi $a = 1.8$ e $b = 32$. La proposizione dà di nuovo $C = \frac{F - 32}{1.8}$.

::: example ex:for-perimeter-subject (Ricavare w dal perimetro)
Ricava $w$ da $P = 2l + 2w$.

$$
\begin{aligned} P&=2l+2w&& \text{inizio}\\ P-2l&=2w&& \text{togli } 2l\\ \frac{P-2l}{2}&=w&& \text{dividi per 2}\\ w&=\frac{P-2l}{2}&& \text{scambia i membri} \end{aligned}
$$

Prova con la @fig:for-rectangle: $P = 16$ e $l = 5$ danno $w = \frac{16 - 10}{2} = 3$. È giusto.
:::

::: pitfall pit:for-wrong-order (Annulla prima l'ultimo passo)
Alcuni scrivono $C = \frac{F}{1.8} - 32$. Così si annulla prima la moltiplicazione e poi l'addizione: è l'ordine sbagliato. Prova con $F = 212$: ottieni $\frac{212}{1.8} - 32 \approx 85.8$, non $100$. In $F = 1.8C + 32$ l'ultimo passo è «aggiungi 32», quindi il primo passo per tornare indietro è «togli 32».
:::

::: check chk:for-subject
1. Qual è la lettera isolata di $d = vt$? E di $C = 3 + 2k$?
2. Ricava $s$ da $P = 4s$.
3. Ricava $k$ da $C = 3 + 2k$. Prova con $C = 15$ e $k = 6$.
4. Usa $C = \frac{F - 32}{1.8}$ per trovare $C$ con $F = 50$.
:::
