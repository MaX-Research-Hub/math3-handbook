---
title: Non, e, o
source: content/F1-proofs/01-statements/02-not-and-or.md
source_hash: "1dad186e"
translator: agent
reviewed_by: ""
---

Una lampada è appesa a un filo con due interruttori, $A$ e $B$. Nel primo circuito della @fig:stmt-switches gli interruttori sono uno dopo l'altro sul filo. La corrente raggiunge la lampada solo quando $A$ è chiuso e $B$ è chiuso. Nel secondo circuito il filo si divide in due rami, uno per ciascun interruttore. La corrente raggiunge la lampada quando $A$ è chiuso oppure $B$ è chiuso, o entrambi. Sia $p$ l'enunciato «l'interruttore $A$ è chiuso» e $q$ l'enunciato «l'interruttore $B$ è chiuso». La prima lampada è accesa esattamente quando «$p$ e $q$» è vero, la seconda esattamente quando «$p$ o $q$» è vero. In ogni circuito, lo stato della lampada dipende solo dagli stati dei due interruttori, e le quattro righe sotto ogni circuito elencano tutti i casi.

::: figure fig:stmt-switches {fig=f1-switches width=1}
Due interruttori e una lampada. (a) In serie, la lampada è accesa solo quando entrambi gli interruttori sono chiusi: questo è «e». (b) In parallelo, la lampada è accesa quando almeno un interruttore è chiuso: questo è «o». Le righe sotto ogni circuito elencano i quattro stati degli interruttori, con 1 per chiuso e acceso.
:::

Le parole «non», «e» e «o» funzionano allo stesso modo sugli enunciati. Dagli enunciati «6 è pari» e «6 è divisibile per 4» formiamo «6 è pari e 6 è divisibile per 4». Questo nuovo enunciato è falso, e lo sappiamo dai valori di verità delle sue due parti (V e F) soltanto, senza need di dare un'altra occhiata al numero 6.

::: definition def:connective (Connettivo)
Un **connettivo** è una regola che costruisce un nuovo enunciato a partire da uno o più enunciati dati, tale che il valore di verità del nuovo enunciato dipenda solo dai valori di verità di quelli dati. Siano $p$ e $q$ degli enunciati.

1. La **negazione** di $p$ è l'enunciato $\neg p$, che si legge «non $p$». È vero quando $p$ è falso, e falso quando $p$ è vero.
2. La **congiunzione** di $p$ e $q$ è l'enunciato $p \wedge q$, che si legge «$p$ e $q$». È vero quando sia $p$ sia $q$ sono veri, e falso altrimenti.
3. La **disgiunzione** di $p$ e $q$ è l'enunciato $p \vee q$, che si legge «$p$ o $q$». È vero quando almeno uno tra $p$ e $q$ è vero, e falso quando entrambi sono falsi.
:::

::: lean def:connective
:::

Una **tavola di verità** elenca il valore di verità di un enunciato per ogni scelta dei valori di verità delle sue parti, una scelta per ogni riga. Le tavole dei tre connettivi sono la forma più chiara della definizione:

| $p$ | $\neg p$ |
| --- | --- |
| V | F |
| F | V |

| $p$ | $q$ | $p \wedge q$ | $p \vee q$ |
| --- | --- | --- | --- |
| V | V | V | V |
| V | F | F | V |
| F | V | F | V |
| F | F | F | F |

La colonna di $p \wedge q$ è il circuito in serie della @fig:stmt-switches, e la colonna di $p \vee q$ è il circuito in parallelo, con V per 1 e F per 0. Il simbolo $\wedge$ somiglia alla lettera A, iniziale dell'inglese *and*, «e», senza la sua barra; il simbolo $\vee$ deriva dalla parola latina *vel*, «o».

::: example ex:stmt-connectives-numbers (Connettivi con numeri)
Sia $p$ l'enunciato «6 è pari», $q$ l'enunciato «6 è divisibile per 4» e $r$ l'enunciato «6 è divisibile per 3». I loro valori di verità sono V, F, V.

1. $\neg q$ è «6 non è divisibile per 4». È vero.
2. $p \wedge q$ è «6 è pari e 6 è divisibile per 4». È falso, dalla riga V, F della tavola.
3. $p \wedge r$ è «6 è pari e divisibile per 3». È vero.
4. $q \vee r$ è «6 è divisibile per 4 o per 3». È vero, dalla riga F, V.
5. $q \vee \neg p$ è «6 è divisibile per 4 oppure 6 è dispari». Entrambe le parti sono false, quindi è falso.
:::

## Formule e loro tavole di verità

Un'espressione come $\neg p \vee (q \wedge r)$, costruita con lettere, connettivi e parentesi, è una formula. Diventa un enunciato appena ogni lettera rappresenta un enunciato, e il suo valore di verità dipende allora solo dai valori di verità delle lettere. Per risparmiare parentesi, $\neg$ si applica alla parte più piccola che lo segue: $\neg p \wedge q$ significa $(\neg p) \wedge q$, e «non entrambi» si scrive $\neg(p \wedge q)$. Scriviamo sempre le parentesi in una formula che contiene sia $\wedge$ sia $\vee$, perché $p \wedge q \vee r$ potrebbe significare due cose diverse.

Una formula con $n$ lettere ha una tavola di verità con $2^n$ righe. Ogni lettera può essere V o F, e ogni nuova lettera raddoppia il numero delle scelte, come mostra l'albero della @fig:stmt-truth-rows per tre lettere. Scriviamo le righe in un ordine fisso. La prima lettera è V nella prima metà delle righe e F nella seconda metà. La lettera successiva si alterna a blocchi lunghi la metà, e l'ultima cambia a ogni riga. Quindi ogni riga compare esattamente una volta, e due tavole con le stesse lettere hanno le loro righe nello stesso ordine.

::: figure fig:stmt-truth-rows {fig=f1-truth-rows width=1}
Perché una formula con tre lettere ha $2^3 = 8$ righe. Ogni livello dell'albero sceglie V o F per una lettera in più, e ogni percorso dalla cima alla base è una riga della tavola di verità. Il percorso in grassetto è la riga $p$ = V, $q$ = F, $r$ = V.
:::

Per compilare la tavola di una formula, dai una colonna a ogni parte, dalle più interne verso le più esterne. Ogni nuova colonna si ricava dalle precedenti con la tavola di un connettivo.

::: example ex:stmt-xor-table (O, ma non entrambi)
La formula $(p \vee q) \wedge \neg(p \wedge q)$ dice «$p$ o $q$, ma non entrambi». La sua tavola ha una colonna per $p \vee q$, una per $p \wedge q$, una per $\neg(p \wedge q)$ e l'ultima per l'intera formula:

| $p$ | $q$ | $p \vee q$ | $p \wedge q$ | $\neg(p \wedge q)$ | $(p \vee q) \wedge \neg(p \wedge q)$ |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | F | F |
| V | F | V | F | V | V |
| F | V | V | F | V | V |
| F | F | F | F | V | F |

La formula è vera esattamente quando $p$ e $q$ hanno valori di verità diversi. Questo connettivo ha un nome proprio, l'o esclusivo, e @exr:stmt-xor lo studia.
:::

Il metodo dell'esempio è meccanico, quindi un programma può eseguirlo. Il programma ha bisogno delle lettere della formula e di un modo per calcolare il valore di verità della formula in ogni riga.

::: algorithm alg:truth-table (Tavola di verità di una formula)
1. siano $p_1, \dots, p_n$ le lettere della formula $A$, in ordine
2. per $r = 0, 1, \dots, 2^n - 1$
3. | per $i = 1, \dots, n$: assegna a $p_i$ il valore V se il bit $i$ di $r$, contati da sinistra tra $n$ bit, è 0, e F se è 1
4. | calcola il valore di verità di $A$ dai valori delle lettere, dall'interno verso l'esterno
5. | stampa la riga
:::

La funzione Go negli esempi di questo volume produce le righe del passo 3 nell'ordine del libro. Il bit 0 corrisponde a V, quindi la prima riga $r = 0$ ha tutte le lettere vere.

```go file=examples/F1/truthtable/truthtable.go region=rows
n := len(letters)
v := make(map[string]bool, n)
for r := 0; r < 1<<n; r++ { // the rows 0, 1, ..., 2^n - 1
    for i, name := range letters {
        bit := (r >> (n - 1 - i)) & 1 // bit i of r, from the left
        v[name] = bit == 0            // 0 stands for T, 1 for F
    }
    visit(v)
}
```

Il valore di verità di una formula in una riga si ricava dalle tavole dei connettivi, applicate alle sue parti. Il programma memorizza una formula come un albero, con un connettivo a ogni nodo interno e una lettera a ogni foglia, e legge l'albero dalle foglie verso l'alto:

```go file=examples/F1/truthtable/truthtable.go region=eval
switch f.Op {
case "var":
    return v[f.Name]
case "~":
    return !f.Left.Eval(v)
case "&":
    return f.Left.Eval(v) && f.Right.Eval(v)
case "|":
    return f.Left.Eval(v) || f.Right.Eval(v)
case "->":
    return !f.Left.Eval(v) || f.Right.Eval(v) // false only for T -> F
default: // "<->"
    return f.Left.Eval(v) == f.Right.Eval(v)
}
```

Il pacchetto legge anche una formula scritta come testo, come `(p | q) & ~(p & q)`, e ne stampa la tavola. I suoi test verificano le tavole e le leggi di questo capitolo.

## Le parole dell'italiano e i loro simboli

L'italiano ha molte parole per i tre connettivi. «Ma», «benché» e «mentre» in matematica significano «e»: aggiungono un'idea di contrasto, e il contrasto non ha alcun effetto sul valore di verità. «Né $p$ né $q$» significa $\neg p \wedge \neg q$.

::: example ex:stmt-translate (Dalle parole ai simboli)
Sia $p$ l'enunciato «fa freddo» e $q$ l'enunciato «piove».

1. «Fa freddo ma non piove» è $p \wedge \neg q$.
2. «Non fa freddo né piove» è $\neg p \wedge \neg q$.
3. «Non è vero che fa freddo e piove» è $\neg(p \wedge q)$.
4. «Fa freddo o piove, ma non entrambi» è la formula di @ex:stmt-xor-table.

La seconda e la terza frase differiscono. In una giornata fredda e asciutta la terza è vera e la seconda è falsa.
:::

::: pitfall pit:stmt-inclusive-or
Nel linguaggio quotidiano «o» spesso significa «una delle due, ma non entrambe»: «puoi prendere il tè o il caffè». In matematica «o» include sempre il caso di entrambi. L'enunciato «$6$ è pari o $6$ è divisibile per 3» è vero, ed è vero perché entrambe le parti sono vere. Un autore che intende l'o esclusivo aggiunge le parole «ma non entrambi».
:::

::: pitfall pit:stmt-negate-inequality
La negazione di «$a > b$» è «$a \le b$», non «$a < b$». Per due numeri reali esattamente uno tra $a < b$, $a = b$, $a > b$ è vero, e la negazione deve coprire entrambi gli altri casi. Allo stesso modo, la negazione di «$n$ è positivo» per un intero $n$ è «$n$ è 0 o negativo», non «$n$ è negativo».
:::

::: check chk:stmt-not-and-or
1. Sia $p$ l'enunciato «$5 < 3$» e $q$ l'enunciato «$5$ è dispari». Trova i valori di verità di $\neg p$, $p \wedge q$, $p \vee q$ e $\neg p \wedge \neg q$.
2. Quante righe ha la tavola di verità di una formula con le lettere $p$, $q$, $r$, $s$? Scrivi le sue prime tre righe e l'ultima riga.
3. Scrivi la tavola di $\neg p \vee q$.
4. Per un numero reale $x$, scrivi «$1 \le x \le 2$» con i connettivi e i due enunciati $x < 1$ e $x > 2$. Poi scrivi la sua negazione nello stesso modo.
:::
