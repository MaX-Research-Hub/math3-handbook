---
title: Spostamenti sulla retta dei numeri
source: content/S10-integers-and-rational-numbers/03-adding-integers/01-moves-on-the-line.md
source_hash: "93c294a1"
translator: agent
reviewed_by: ""
---

Un ascensore è al piano 2. Scende di 5 piani. Dove si trova adesso? Una sub è a $-1$ m e nuota 4 m più in basso. Dove si trova adesso? Nei libri precedenti, una somma come $2 + 3$ significava «parti da 2 e vai di 3 verso destra». Ora gli spostamenti possono andare anche verso sinistra. Che cosa significa una somma quando uno dei suoi numeri è negativo?

## Partenza, spostamento, arrivo

Nel Capitolo 1 hai incontrato i cambiamenti con un segno: un cambiamento verso l'alto è positivo, un cambiamento verso il basso è negativo. Una somma mette insieme una partenza e un cambiamento. Leggiamo $a + b$ come «parti da $a$ e spostati di $b$». Su una retta dei numeri orizzontale, «in alto» diventa «a destra» e «in basso» diventa «a sinistra».

1. Se $b$ è positivo, spostati di $b$ unità verso destra.
2. Se $b$ è negativo, spostati di $\lvert b \rvert$ unità verso sinistra.
3. Se $b$ è 0, non spostarti.

La somma $a + b$ è il numero in cui finisce lo spostamento. Per due numeri maggiori o uguali a 0, questa è l'addizione che conosci. La @fig:iad-moves mostra quattro somme.

::: figure fig:iad-moves {fig=s10-iad-moves width=1}
Quattro somme come spostamenti. Il punto pieno è la partenza e l'anello è l'arrivo. Uno spostamento verso destra è continuo, uno spostamento verso sinistra è tratteggiato. (a) $2 + 3 = 5$. (b) $2 + (-5) = -3$. (c) $-3 + 5 = 2$. (d) $-1 + (-4) = -5$.
:::

Mettiamo un numero negativo tra parentesi quando viene dopo il segno di un'operazione, come in $2 + (-5)$. Le parentesi tengono separati i due segni. Un numero negativo all'inizio di una somma non ha bisogno di parentesi, come in $-3 + 5$.

::: example ex:iad-moves (Somme come spostamenti)
1. L'ascensore: $2 + (-5)$. Parti da 2 e spostati di 5 unità verso sinistra. Passi lo 0 dopo 2 unità, e vai avanti di altre 3 unità. Quindi $2 + (-5) = -3$. L'ascensore è al piano $-3$.
2. La sub: $-1 + (-4)$. Parti da $-1$ e spostati di 4 unità verso sinistra. Quindi $-1 + (-4) = -5$. Si trova a $-5$ m.
3. Il mattino della @fig:iad-opening: $-7 + 4$. Parti da $-7$ e spostati di 4 unità verso destra. Quindi $-7 + 4 = -3$.
4. $-2.5 + 1.5$. Parti da $-2.5$ e spostati di 1.5 unità verso destra. Quindi $-2.5 + 1.5 = -1$.
:::

::: example ex:iad-moves-non (Un controesempio)
Leo dice: «$2 + (-5)$ fa 7, perché vedo un 2, un 5 e un più». Ma il 5 è uno spostamento verso sinistra, non verso destra. Uno spostamento di 5 unità verso sinistra a partire da 2 finisce a $-3$, non a 7. Il segno del secondo numero decide la direzione dello spostamento.
:::

## Più grande o più piccolo

Dal disegno di uno spostamento viene una regola che dice subito se una somma è più grande o più piccola della sua partenza.

::: proposition prop:iad-direction (Aggiungere un numero positivo o uno negativo)
Per ogni numero $a$:

1. se $b$ è positivo, allora $a + b > a$;
2. se $b$ è negativo, allora $a + b < a$;
3. $a + 0 = a$.
:::

::: proof
La somma $a + b$ è l'arrivo dello spostamento $b$ a partire da $a$. Se $b$ è positivo, lo spostamento va verso destra, e il punto a destra è il più grande, quindi $a + b > a$. Se $b$ è negativo, lo spostamento va verso sinistra, e il punto a sinistra è il più piccolo, quindi $a + b < a$. Se $b = 0$, non c'è spostamento, quindi l'arrivo è $a$ stesso.
:::

Quindi aggiungere un numero negativo fa diventare più piccolo un numero. Nei libri precedenti, aggiungere faceva sempre crescere un numero o lo lasciava uguale. Questo era vero solo perché ogni numero che aggiungevi era 0 o più.

::: example ex:iad-move-method (Aggiungere con uno spostamento)
Calcola $4 + (-9)$.

Passo 1. Metti un punto sul primo numero, 4.

Passo 2. Leggi il secondo numero. È negativo, quindi lo spostamento va verso sinistra. La sua grandezza è $\lvert -9 \rvert = 9$ unità.

Passo 3. Spostati in due parti se passi lo 0. Da 4 a 0 ci sono 4 unità. Restano $9 - 4 = 5$ unità da percorrere, quindi vai di 5 unità oltre lo 0.

Passo 4. Leggi l'arrivo. Lo spostamento finisce a $-5$. Quindi $4 + (-9) = -5$.
:::

::: pitfall pit:iad-first-sign (La direzione viene dal secondo numero)
Il primo numero di una somma ti dice da dove partire, e il secondo numero ti dice dove andare. Leo vede $-3 + 5$ e si sposta verso sinistra, «per via del meno». Ma il meno appartiene alla partenza, $-3$. Lo spostamento è $+5$, verso destra, quindi $-3 + 5 = 2$.
:::

::: check chk:iad-moves-on-the-line
1. Disegna gli spostamenti su una retta dei numeri per calcolare $3 + (-7)$, $-4 + 6$ e $-2 + (-3)$.
2. Senza calcolare, di' se ogni somma è più grande o più piccola del suo primo numero: $8 + (-1)$, $-5 + 2$, $-5 + (-2)$.
3. Una sub è a $-6$ m. Risale di 4 m. Scrivi una somma per la sua nuova quota e calcolala.
4. Calcola $-1.5 + 3$ e $0.5 + (-2)$.
:::
