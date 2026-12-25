---
title: Come leggere una dimostrazione
source: content/F1-proofs/12-lean-proofs/01-reading-proofs.md
source_hash: "2564dcc6"
translator: agent
reviewed_by: ""
---

Una dimostrazione non si legge come un racconto. Un racconto si può leggere una volta sola, dalla prima all'ultima riga, alla velocità del parlato. Una dimostrazione si legge con una matita, più di una volta, e spesso non nell'ordine in cui è stampata. Questa sezione dà un metodo in quattro passi: trova l'obiettivo, trova il piano, controlla ogni passo e verifica i passi su un esempio. Lo applichiamo alla dimostrazione che i numeri primi sono infiniti. Il Capitolo 9 l'ha dimostrata su carta con un prodotto di primi, e l'@exr:pc-lean-euclid ha dato una dimostrazione in Lean che usa $n! + 1$ al posto del prodotto. Qui leggiamo su carta la dimostrazione che segue quella di Lean.

Ecco la dimostrazione così come la potrebbe stampare un libro. Ricorda che un numero naturale $p \geq 2$ è primo se i suoi unici divisori in $\mathbb{N}$ sono 1 e $p$, e che $n! = 1 \cdot 2 \cdots n$.

::: example ex:lp-euclid (Una dimostrazione da leggere)
*Affermazione.* Per ogni numero naturale $n$ esiste un numero primo $p$ con $p > n$.

*Dimostrazione.* Sia $n \in \mathbb{N}$ e sia $m = n! + 1$. Allora $m \geq 2$, quindi $m$ ha un divisore primo $p$. Supponiamo che $p \leq n$. Allora $p$ è uno dei fattori di $n!$, quindi $p \mid n!$. Poiché anche $p \mid m$, si ha $p \mid m - n! = 1$, il che è impossibile per un primo. Quindi $p > n$.
:::

L'affermazione dice che i numeri primi sono infiniti, e il @thm:infinitely-many-primes la dimostra come teorema di Euclide. La dimostrazione ha cinque frasi, e ognuna nasconde un lavoro. Leggila con i quattro passi.

## Passo 1: trova l'obiettivo

Prima di leggere la dimostrazione, scrivi l'enunciato nel linguaggio del Capitolo 2. Quali oggetti sono dati, che cosa si suppone e che cosa si deve dimostrare? Qui l'enunciato è
$$ \forall n \in \mathbb{N} \; \exists p \; (p \text{ è primo} \wedge p > n) . $$
Quindi la dimostrazione deve partire da un $n$ arbitrario e deve produrre un $p$ che dipende da $n$, con due proprietà. L'obiettivo è un enunciato di esistenza, quindi la dimostrazione deve costruire qualcosa o trovare qualcosa. Cerca il punto in cui si sceglie $p$, e cerca le due proprietà di $p$ da verificare.

Nota anche che cosa l'enunciato non dice. Non dice che $n! + 1$ è primo, e non dice quanto è grande $p$. Un lettore che si aspetta più di quanto dice l'enunciato cercherà invano in questa dimostrazione.

## Passo 2: trova il piano

Il piano è la forma della dimostrazione: quale metodo del Capitolo 3 usa, e quale oggetto o idea fa il lavoro. Molte dimostrazioni annunciano il piano nelle prime parole. «Sia $n \in \mathbb{N}$» annuncia una dimostrazione diretta di un enunciato per ogni $n$. «Supponiamo che $p \leq n$» annuncia una dimostrazione per assurdo dell'affermazione $p > n$, dentro la dimostrazione più grande. L'idea è il numero $m = n! + 1$: è scelto in modo che nessun numero da 2 a $n$ lo divida.

Aiuta disegnare il piano come un albero di obiettivi, come nella @fig:proof-outline. La radice è l'enunciato. Ogni passo della dimostrazione sostituisce un obiettivo con obiettivi più piccoli, finché ogni foglia è un fatto che conosci. L'albero mostra quale parte della dimostrazione dimostra quale affermazione, e quali fatti già noti la dimostrazione usa.

::: figure fig:proof-outline {fig=f1-proof-outline width=1.0}
La dimostrazione dell'@ex:lp-euclid come albero di obiettivi. La radice è l'enunciato. Ogni freccia è un passo della dimostrazione, e due frecce riportano le parole della dimostrazione che rendono possibile il passo. Le foglie colorate sono fatti che la dimostrazione usa, e la casella segnata con una croce è la contraddizione.
:::

## Passo 3: controlla ogni passo

Ora leggi ogni frase e per ciascuna chiediti: perché è vero? La risposta è una definizione, un risultato precedente o una riga precedente della stessa dimostrazione. Scrivi il motivo a margine. Per la dimostrazione qui sopra:

1. «$m \geq 2$»: poiché $n! \geq 1$, per induzione su $n$.
2. «$m$ ha un divisore primo $p$»: questo è un risultato su tutti i numeri $m \geq 2$. È dimostrato per induzione forte (@thm:strong-induction): o $m$ è primo, oppure $m = ab$ con $2 \leq a < m$, e $a$ ha un divisore primo, che allora divide $m$.
3. «$p$ è uno dei fattori di $n!$»: poiché $2 \leq p \leq n$.
4. «$p \mid m - n!$»: se $p \mid a$ e $p \mid b$, allora $p \mid a - b$, poiché da $a = pk$ e $b = pl$ segue $a - b = p(k - l)$.
5. «impossibile per un primo»: un divisore di 1 è 1, e un primo è almeno 2.

Il passo 2 è quello in cui un lettore attento si ferma. La dimostrazione lo usa come noto, e un lettore che non lo conosce deve cercarlo o dimostrarlo. In un libro di testo, un passo simile dovrebbe indicare la fonte, qui il Capitolo 9 con la @def:prime. Nelle tue dimostrazioni, ogni passo in cui un compagno si fermerebbe ha bisogno di un motivo.

## Passo 4: verifica su un esempio

Esegui la dimostrazione con numeri piccoli. Per $n = 3$: $m = 3! + 1 = 7$, che è primo, quindi $p = 7 > 3$. Per $n = 4$: $m = 25$, e il suo unico divisore primo è $p = 5 > 4$. Per $n = 5$: $m = 121 = 11^2$, e $p = 11 > 5$.

L'esempio $n = 4$ mostra perché la dimostrazione prende un divisore primo di $m$, e non $m$ stesso: $n! + 1$ non è necessariamente primo. Un lettore che salta questa verifica può ricordare la dimostrazione come «$n! + 1$ è un nuovo primo», il che è falso. Provare una dimostrazione su un esempio è anche il modo migliore per trovarne un errore. Se un passo non funziona per un esempio, il passo è sbagliato, anche se l'affermazione è vera.

::: check chk:lp-read
1. Scrivi l'obiettivo della @prop:comp-surjective con i quantificatori, come nel passo 1.
2. Nella dimostrazione dell'@ex:lp-euclid, quale frase inizia la dimostrazione per assurdo e quale la conclude?
3. Esegui la dimostrazione per $n = 6$. Quale primo $p$ fornisce?
:::
