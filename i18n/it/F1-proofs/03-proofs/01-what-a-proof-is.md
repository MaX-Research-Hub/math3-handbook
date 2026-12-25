---
title: Che cos'è una dimostrazione
source: content/F1-proofs/03-proofs/01-what-a-proof-is.md
source_hash: "260ee535"
translator: agent
reviewed_by: ""
---

In un tribunale un testimone può dire «l'ho visto» e il giudice deve decidere se credergli. In matematica nessuno deve credere a nessuno. Una dimostrazione dà ogni passo insieme al suo motivo, e ogni lettore può controllare ogni passo. Quando tutti i passi superano il controllo, l'enunciato è vero, e resta vero. Questa sezione dice che cosa un passo può usare.

## Assiomi, definizioni e teoremi

Una catena di motivi deve cominciare da qualche parte. Se ogni motivo richiede un motivo precedente, la catena non parte mai. Perciò la matematica fissa alcuni enunciati iniziali che non dimostra. Un **assioma** è un enunciato che accettiamo senza dimostrazione, come punto di partenza.

In questo libro gli assiomi sono le regole dell'algebra che conosci da scuola, per gli interi e per i numeri reali. Ecco alcune di esse. Per tutti i numeri $a$, $b$ e $c$:

1. $a + b = b + a$ e $ab = ba$ (le leggi commutative);
2. $(a + b) + c = a + (b + c)$ e $(ab)c = a(bc)$ (le leggi associative);
3. $a(b + c) = ab + ac$ (la legge distributiva);
4. $a + 0 = a$, $a \cdot 1 = a$ e $a + (-a) = 0$.

N1 ricostruisce i numeri reali a partire da una breve lista di assiomi. Qui usiamo le regole di scuola così come sono.

Una definizione dà un nome a un'idea, e dice esattamente quando il nome si applica. Per esempio, la @sec:direct-proof definisce un intero pari. Dopo la definizione, «$n$ è pari» significa esattamente quello che dice la definizione, e nulla di più. In una dimostrazione puoi sostituire una parola con la sua definizione in qualsiasi momento, e la definizione con la parola.

Un **teorema** è un enunciato che ha una dimostrazione. Una volta dimostrato un teorema, le dimostrazioni successive possono usarlo come motivo. Teoremi minori sono spesso chiamati proposizioni, e un lemma è un teorema che serve come passo verso un teorema più grande. Un corollario è un teorema che segue rapidamente dal teorema che lo precede. Le quattro parole dicono quanto è importante un risultato, non quanto è vero.

::: definition def:proof (Dimostrazione)
Una **dimostrazione** di un enunciato è una lista finita di enunciati che termina con l'enunciato stesso. Ciascun enunciato della lista è un assioma, una definizione, un teorema già dimostrato, un'ipotesi dell'enunciato, oppure segue da enunciati precedenti nella lista per una regola logica.
:::

::: lean def:proof
:::

Le regole logiche sono quelle dei Capitoli 1 e 2: il modus ponens, le leggi di equivalenza e le regole per i quantificatori. Una dimostrazione in un libro non elenca ogni regola per nome. Scrive i passi in frasi, e omette i passi che un lettore può completare senza sforzo. Ciascun passo deve comunque essere un passo che sapresti completare.

::: example ex:pf-chain (Una catena di motivi)
Dimostriamo che $(a + b)^2 = a^2 + 2ab + b^2$ per tutti i numeri reali $a$ e $b$. Ciascun passo ha il suo motivo a destra:

1. $(a + b)^2 = (a + b)(a + b)$, la definizione di quadrato;
2. $= (a + b)a + (a + b)b$, la legge distributiva;
3. $= a^2 + ba + ab + b^2$, la legge distributiva e quella commutativa, due volte;
4. $= a^2 + ab + ab + b^2$, la legge commutativa $ba = ab$;
5. $= a^2 + 2ab + b^2$, poiché $ab + ab = 1 \cdot ab + 1 \cdot ab = (1 + 1)ab$ per la legge distributiva.

Ciascuna riga usa solo la riga precedente e una regola. Hai imparato questa formula a scuola. Ora sai perché vale per tutti i numeri, e non solo per quelli che hai provato.
:::

## La forma di una dimostrazione

La maggior parte dei teoremi ha la forma «se $P$, allora $Q$», spesso con un «per ogni» davanti. L'enunciato $P$ è l'ipotesi e $Q$ è la tesi. Esistono poche forme standard di dimostrazione per un tale enunciato. La @fig:pf-proof-shapes ne disegna quattro, e le sezioni successive le trattano una per una.

::: figure fig:pf-proof-shapes {fig=f1-proof-shapes width=0.95}
Quattro forme di una dimostrazione di «se $P$, allora $Q$». (a) Diretta: si parte da $P$ e si arriva a $Q$. (b) Contronominale: si parte da $\neg Q$ e si arriva a $\neg P$. (c) Per assurdo: si parte da $P$ e $\neg Q$ insieme e si arriva a un enunciato falso. (d) Casi: si suddivide $P$ in casi, e si arriva a $Q$ in ciascun caso.
:::

Una dimostrazione di un enunciato con «per ogni» inizia con un oggetto arbitrario, come nella @sec:for-all-there-exists. «Sia $n$ un intero» significa: $n$ è un intero qualsiasi, e la dimostrazione non usa nulla su di esso tranne il fatto che sia un intero. Perciò la dimostrazione funziona per ogni intero nello stesso modo. Una dimostrazione di un enunciato con «esiste» fornisce un testimone e lo verifica.

::: pitfall pit:pf-examples-not-proof (Gli esempi non sono una dimostrazione)
Le verifiche di esempi non dimostrano un enunciato su infiniti oggetti. Possono suggerirti una congettura, e possono mostrarti perché l'enunciato potrebbe valere. Ma la dimostrazione deve trattare un oggetto arbitrario. Anche un miliardo di verifiche lascia infiniti casi non controllati.
:::

::: remark rem:pf-how-to-read (Come leggere una dimostrazione)
Leggi una dimostrazione con una matita in mano. Dopo ogni frase, chiediti: qual è il motivo di questo passo? È una definizione, un assioma, un teorema precedente o un'ipotesi? Se non riesci a nominare il motivo, scrivi i passi mancanti a margine finché non ci riesci. Una dimostrazione che hai controllato in questo modo è tua.
:::

::: check chk:pf-what
1. Nell'@ex:pf-chain, quale riga usa l'ipotesi «$a$ e $b$ sono numeri reali»? Che cosa cambierebbe per gli interi?
2. «La somma di due numeri dispari è pari, poiché $1 + 3 = 4$, $3 + 5 = 8$ e $5 + 7 = 12$» è una dimostrazione? Perché sì o perché no?
3. Indica l'ipotesi e la tesi di «se un triangolo ha un angolo retto, allora i suoi altri due angoli hanno per somma $90°$».
:::
