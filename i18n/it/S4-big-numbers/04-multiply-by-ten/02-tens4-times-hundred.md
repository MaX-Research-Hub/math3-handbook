---
title: Per 100 e per 1000
source: content/S4-big-numbers/04-multiply-by-ten/02-tens4-times-hundred.md
source_hash: "5cffdebb"
translator: agent
reviewed_by: ""
---

Kim ha chiesto quante matite ci sono nei pacchi da 100. Per calcolare $36 \times 100$, puoi moltiplicare per 10 due volte. In questa sezione vedi che cosa succede alle cifre quando moltiplichi per 100 e per 1000.

## Per 10, poi ancora per 10

Un centinaio è $10 \times 10$. Quindi per moltiplicare per 100, puoi moltiplicare per 10 e poi ancora per 10. Guarda la @fig:tens4-machine (a). Il numero 36 entra in una macchina per 10 e ne esce 360. Poi 360 entra in una seconda macchina per 10 e ne esce 3600.

::: figure fig:tens4-machine {fig=s4-tens4-machine width=0.75}
(a) Il 36 passa in due macchine per 10: 360, poi 3600. (b) Una macchina per 100 porta il 36 direttamente a 3600.
:::

Le due macchine in fila fanno lo stesso lavoro di una macchina per 100, come nella @fig:tens4-machine (b). Quindi $36 \times 100 = 3600$, e 36 pacchi da 100 matite sono 3600 matite.

## Due posti e tre posti

Ogni volta che moltiplichi per 10, le cifre si spostano di un posto. Quindi per 100 si spostano di due posti verso sinistra, e due zeri riempiono le decine e le unità. Guarda la @fig:tens4-chart-more (a).

::: figure fig:tens4-chart-more {fig=s4-tens4-chart-more width=0.95}
(a) Per 100: le cifre del 36 si spostano di due posti verso sinistra, e due zeri riempiono i posti vuoti: 3600. (b) Per 1000: le cifre si spostano di tre posti verso sinistra: $36\,000$.
:::

Mille è $10 \times 10 \times 10$. Quindi per 1000 le cifre si spostano di tre posti verso sinistra, come nella @fig:tens4-chart-more (b). Tre zeri riempiono le centinaia, le decine e le unità: $36 \times 1000 = 36\,000$.

::: proposition prop:tens4-hundred-thousand (Per 100 e per 1000)
Quando moltiplichi un numero naturale per 100, ogni cifra si sposta di due posti verso sinistra, e due zeri riempiono i posti vuoti. Quando moltiplichi per 1000, ogni cifra si sposta di tre posti verso sinistra, e tre zeri riempiono i posti vuoti.
:::

::: proof (Perché funziona)
$100 = 10 \times 10$, quindi moltiplicare per 100 significa moltiplicare per 10 due volte, come nella @fig:tens4-machine. Ogni volta, ogni cifra si sposta di un posto verso sinistra (@prop:tens4-times-ten). Dopo due volte, ogni cifra si è spostata di due posti. Allo stesso modo, $1000 = 10 \times 10 \times 10$, quindi con per 1000 ogni cifra si sposta di tre posti.
:::

L'hai già incontrato nel Capitolo 1. Mille migliaia sono un milione: $1000 \times 1000 = 1\,000\,000$. L'1 di 1000 si sposta di tre posti verso sinistra, dalle migliaia ai milioni.

::: example ex:tens4-hundred-times (Per 100 e per 1000)
Calcola (a) $125 \times 100$, (b) $52 \times 1000$ e (c) $100 \times 80$.

*Risposta.* (a) Le cifre si spostano di due posti verso sinistra: $12\,500$. (b) Le cifre si spostano di tre posti verso sinistra: $52\,000$. (c) $100 \times 80$ è uguale a $80 \times 100$. Le cifre 8 e 0 si spostano di due posti: 8000.
:::

::: pitfall pit:tens4-count-zeros (Non perdere gli zeri del numero)
Lan scrive $40 \times 100 = 400$. Ha scritto un solo 0 dopo il 4. Ma il 40 ha già uno 0, e si sposta anche quello. Le cifre del 40 si spostano di due posti verso sinistra, e arrivano due nuovi zeri: 4000. Controlla: 40 centinaia sono 4 migliaia.
:::

::: check chk:tens4-times-hundred
1. Calcola $27 \times 100$ e $27 \times 1000$.
2. Quante matite ci sono in 50 pacchi da 100?
3. Qual è più grande: $45 \times 100$ oppure $450 \times 10$?
:::
