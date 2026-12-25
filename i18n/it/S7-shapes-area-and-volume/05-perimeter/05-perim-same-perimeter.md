---
title: Stesso perimetro, figure diverse
source: content/S7-shapes-area-and-volume/05-perimeter/05-perim-same-perimeter.md
source_hash: "415cdd9c"
translator: agent
reviewed_by: ""
---

Ora ribaltiamo la domanda. Conosci il perimetro. Quanto possono essere lunghi i lati? E il perimetro ti dice quanto terreno racchiude una recinzione?

## Metà del perimetro

Metà del giro di un rettangolo percorre una lunghezza e una larghezza, come hai visto nella @fig:perim-half-way. Quindi metà del perimetro è la lunghezza più la larghezza.

::: proposition prop:perim-half (Metà del perimetro)
Per ogni rettangolo, $\text{lunghezza} + \text{larghezza} = \text{perimetro} \div 2$.
:::

::: proof (Perché funziona)
Per la @prop:perim-rectangle il perimetro è due volte lunghezza + larghezza. Quindi una volta lunghezza + larghezza è metà del perimetro, $\text{perimetro} \div 2$.
:::

Questa regola serve a trovare un lato che manca. Prima dimezza il perimetro. Poi togli il lato che conosci.

::: example ex:perim-missing-width (Una larghezza che manca)
Un rettangolo ha un perimetro di 30 cm e una lunghezza di 9 cm. Quanto misura la larghezza? Metà del perimetro è $30 \div 2 = 15$ cm, che è lunghezza + larghezza. Quindi la larghezza è $15 - 9 = 6$ cm. Verifica: $2 \times (9 + 6) = 30$ cm.
:::

::: example ex:perim-missing-square (Un lato che manca in un quadrato)
Un quadrato ha un perimetro di 36 cm. I suoi quattro lati sono uguali, quindi ogni lato è $36 \div 4 = 9$ cm. Allo stesso modo, un triangolo equilatero con perimetro di 27 cm ha lati di $27 \div 3 = 9$ cm.
:::

::: pitfall pit:perim-half-first (Prima dimezza)
Kim trova la larghezza di un rettangolo con perimetro di 30 cm e lunghezza 9 cm. Scrive $30 - 9 = 21$ cm. Ma 30 cm è il giro intero del rettangolo, con due lunghezze, non una. Togli tutte e due le lunghezze, $30 - 9 - 9 = 12$ cm, e quelle sono due larghezze, quindi la larghezza è 6 cm. Oppure dimezza prima, come nell'@ex:perim-missing-width.
:::

## Venti centimetri di recinzione

Ben ha uno spago lungo 20 cm. Lo appoggia sulla carta quadrettata come un rettangolo, lungo le linee, con i lati che misurano un numero naturale di centimetri. Quali rettangoli può fare? Per la @prop:perim-half, la lunghezza e la larghezza insieme fanno $20 \div 2 = 10$ cm. Quindi i lati sono due numeri naturali che insieme fanno 10. La @fig:perim-same-twenty mostra tutti.

::: figure fig:perim-same-twenty {fig=s7-perim-same-twenty width=0.62}
I cinque rettangoli con lati interi e perimetro di 20 cm, sulla carta quadrettata: 9 per 1, 8 per 2, 7 per 3, 6 per 4 e 5 per 5. Il numero dentro ogni rettangolo dice quanti quadratini contiene.
:::

Il perimetro è lo stesso, 20 cm, per tutti e cinque. Ma conta i quadratini dentro ciascuno, come hai fatto in S3, Capitolo 9: 9, 16, 21, 24 e 25.

Il rettangolo lungo e sottile contiene solo 9 quadratini. Il quadrato ne contiene 25, quasi tre volte tanti. Quindi la stessa recinzione può racchiudere quantità diverse di terreno. Il numero di quadratini dentro è l'[[area|area]] della figura, e nel Capitolo 6 la trovi con una moltiplicazione. Lì vedi anche perché il quadrato ne contiene più di tutti.

## Dodici quadratini, recinzioni diverse

Ora facciamo il contrario. Kim ha 12 quadratini di carta da 1 cm. Li dispone come un rettangolo in tre modi. Guarda la @fig:perim-same-area.

::: figure fig:perim-same-area {fig=s7-perim-same-area width=0.8}
Tre rettangoli, ciascuno formato dagli stessi 12 quadratini da 1 cm. Il rettangolo 12 per 1 ha perimetro 26 cm, il 6 per 2 ha perimetro 16 cm e il 4 per 3 ha perimetro 14 cm.
:::

::: example ex:perim-twelve-squares (Gli stessi quadratini)
Ogni rettangolo ha 12 quadratini dentro. I perimetri sono $2 \times (12 + 1) = 26$ cm, $2 \times (6 + 2) = 16$ cm e $2 \times (4 + 3) = 14$ cm. Il rettangolo lungo e sottile ha bisogno di una recinzione lunga quasi il doppio di quella del rettangolo 4 per 3.
:::

Quindi il perimetro e l'area sono due misure diverse, e una non ti dice l'altra.

::: pitfall pit:perim-not-area (Recinzione più lunga, più terreno?)
Ben deve scegliere tra due giardini. Il primo ha una recinzione di 26 m e il secondo una di 14 m. «Il primo è più grande», dice, «perché la sua recinzione è più lunga.» Ma guarda la @fig:perim-same-area con i metri al posto dei centimetri: entrambi i giardini possono racchiudere gli stessi 12 quadratini da 1 m. Confronta i quadratini dentro, non le recinzioni. Questo errore si faceva già duemila anni fa, come raccontano le note a fine capitolo.
:::

## Gioco: dodici bastoncini

Un gioco per due giocatori. Ti servono 12 bastoncini o 12 striscioline di carta, tutti della stessa lunghezza, e un foglio con quadretti dal lato lungo come un bastoncino. La @fig:perim-game mostra quattro recinzioni che puoi fare.

::: figure fig:perim-game {fig=s7-perim-game width=0.8}
Quattro figure, ciascuna con una recinzione di 12 bastoncini lungo le linee della carta quadrettata. (a) Un quadrato di 3 per 3, con 9 quadratini dentro. (b) Un rettangolo di 4 per 2, con 8 quadratini. (c) Un quadrato di 3 per 3 senza un quadratino d'angolo, con 8 quadratini. (d) Una croce, con 5 quadratini.
:::

1. Il primo giocatore appoggia tutti e 12 i bastoncini lungo le linee della carta, come una recinzione chiusa senza bastoncini dentro. La recinzione non deve incrociarsi.
2. Il giocatore conta i quadratini dentro la recinzione. Quel numero è il punteggio.
3. Ora il secondo giocatore fa una recinzione con tutti e 12 i bastoncini. La recinzione deve avere una forma che non è stata ancora fatta.
4. Giocate 3 turni ciascuno. Sommate i punteggi. Il giocatore con il totale più alto vince.

Il perimetro è 12 ogni volta, perché ogni recinzione usa tutti e 12 i bastoncini. Ma i punteggi nelle quattro recinzioni della figura vanno da 5 a 9. Qualche figura può dare più di 9? Per un gioco più difficile, usa 16 o 18 bastoncini.

::: check chk:perim-same
1. Un rettangolo ha un perimetro di 24 cm e una larghezza di 5 cm. Quanto misura la lunghezza?
2. Un quadrato ha un perimetro di 6 m. Quanto è lungo ogni lato?
3. Elenca tutti i rettangoli con lati interi e perimetro di 16 cm. Quale ha più quadratini dentro?
4. Due rettangoli hanno ciascuno 18 quadratini dentro: 9 per 2 e 6 per 3. Quale ha il perimetro più corto?
:::
