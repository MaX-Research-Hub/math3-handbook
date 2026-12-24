---
title: "Stringhe e sottoinsiemi"
source: content/S21-counting-and-probability/01-multiplication-principle/04-mpr-words.md
source_hash: "d5ccbab6"
translator: agent
reviewed_by: ""
---

Una password, una targa di un'auto e un codice per una porta sono tutti elenchi di simboli in cui l'ordine conta e un simbolo può ripetersi. Un elenco di questo tipo è l'oggetto più comune nel calcolo combinatorio, quindi gli diamo un nome.

## Stringhe

::: definition def:mpr-string (Stringa)
Sia $S$ un insieme finito di simboli. Una **stringa** di lunghezza $n$ da $S$ è un elenco $s_1 s_2 \dots s_n$ di $n$ simboli di $S$, in ordine. Un simbolo può comparire più di una volta. Due stringhe sono uguali quando hanno lo stesso simbolo in ogni posizione.
:::

Quindi ABA e AAB sono due stringhe diverse di lunghezza 3 da $\{\text{A}, \text{B}\}$. L'insieme $S$ è spesso chiamato alfabeto, anche quando i suoi simboli sono cifre.

Per un insieme finito $A$, scriviamo $|A|$ per il numero dei suoi elementi. Per esempio, $|\{\text{H}, \text{T}\}| = 2$ e $|\{0, 1, \dots, 9\}| = 10$.

::: theorem thm:mpr-strings (Numero di stringhe)
Sia $S$ un insieme con $|S| = k$, e sia $n \ge 1$. Esistono $k^n$ stringhe di lunghezza $n$ da $S$.
:::

::: proof
Scegliamo i simboli della stringa una posizione dopo l'altra. Ognuna delle $n$ posizioni può assumere uno qualsiasi dei $k$ simboli, indipendentemente da quelle precedenti. Per il @cor:mpr-steps ci sono $k \cdot k \cdots k = k^n$ stringhe.
:::

::: example ex:mpr-passwords (Password di 8 caratteri)
Un sito web accetta una password di 8 caratteri. Ogni carattere è una lettera minuscola, una lettera maiuscola o una cifra, quindi l'alfabeto ha $26 + 26 + 10 = 62$ simboli. Per il @thm:mpr-strings ci sono
$$ 62^8 = 218\,340\,105\,584\,896 $$
password, più di 200 mila miliardi. Con sole lettere minuscole, ci sono $26^8 = 208\,827\,064\,576$, circa mille volte meno.

Un computer che prova un miliardo di password al secondo impiega circa $62^8 / 10^9 \approx 218\,000$ secondi per provarle tutte, cioè circa due giorni e mezzo. Con sole lettere minuscole, ne impiega meno di quattro minuti.
:::

## Sottoinsiemi

::: definition def:mpr-subset (Sottoinsieme)
Sia $A$ un insieme. Un insieme $B$ è un **sottoinsieme** di $A$ quando ogni elemento di $B$ è un elemento di $A$. L'insieme vuoto $\{\ \}$ e l'insieme $A$ stesso sono sottoinsiemi di $A$.
:::

Una pizzeria ha 3 ingredienti: prosciutto ($h$), olive ($o$) e funghi ($m$). Una pizza può avere qualsiasi scelta di ingredienti, da nessuno a tutti e tre. Ogni scelta è un sottoinsieme di $\{h, o, m\}$. Quanti ce ne sono?

Considera gli ingredienti uno per uno e rispondi alla domanda «è sulla pizza?» con S per sì o N per no. Ogni pizza dà una stringa di lunghezza 3 da $\{\text{S}, \text{N}\}$: prosciutto e funghi danno SNS, e la pizza semplice dà NNN. La @fig:mpr-subsets mostra tutte queste combinazioni.

::: figure fig:mpr-subsets {fig=s21-mpr-subsets width=1}
Gli 8 sottoinsiemi di $\{h, o, m\}$, ognuno sopra la sua stringa di S e N. La prima lettera della stringa risponde a «$h$ è nel sottoinsieme?», la seconda riguarda $o$ e la terza riguarda $m$.
:::

Ogni sottoinsieme dà esattamente una stringa. E da ogni stringa si ricava un solo sottoinsieme: prendi gli ingredienti con S. Quindi i sottoinsiemi e le stringhe sono in corrispondenza biunivoca, e il numero dei sottoinsiemi è uguale a quello delle stringhe, $2^3 = 8$.

::: theorem thm:mpr-subsets (Numero di sottoinsiemi)
Un insieme con $n$ elementi ha $2^n$ sottoinsiemi.
:::

::: proof
Scriviamo gli elementi in un ordine fisso $a_1, a_2, \dots, a_n$. A ogni sottoinsieme $B$ associamo la stringa di lunghezza $n$ da $\{\text{S}, \text{N}\}$ che ha S in posizione $j$ quando $a_j$ appartiene a $B$, e N quando non vi appartiene. Due sottoinsiemi diversi differiscono per almeno un elemento $a_j$, quindi le loro stringhe differiscono in posizione $j$. Ogni stringa proviene da un sottoinsieme: l'insieme degli $a_j$ con S in posizione $j$. Questa regola mette così in corrispondenza biunivoca i sottoinsiemi con le stringhe e, per il @thm:mpr-strings, le stringhe sono $2^n$.
:::

Questa dimostrazione non conta direttamente i sottoinsiemi. Li mette in corrispondenza con le stringhe, che sono facili da contare. La maggior parte dei conteggi di questo libro funziona così: si trova un insieme con lo stesso numero di elementi, ma più facile da contare.

::: example ex:mpr-toppings (Una pizza con 8 ingredienti)
Un negozio offre 8 ingredienti. Una pizza può avere qualsiasi sottoinsieme di questi, quindi ci sono $2^8 = 256$ pizze. Se ogni pizza deve avere almeno un ingrediente, togliamo l'insieme vuoto e ne restano 255.
:::

::: example ex:mpr-divisors (I divisori di 72)
Quanti divisori positivi ha $72 = 2^3 \cdot 3^2$? Un divisore è $2^a \cdot 3^b$ con $a$ da 0 a 3 e $b$ da 0 a 2, e coppie diverse danno divisori diversi, per l'unicità della scomposizione in primi di S10. Quindi ci sono $4 \cdot 3 = 12$ divisori.
:::

::: pitfall pit:mpr-power-order (Quale numero è l'esponente?)
«Ci sono $8^2 = 64$ pizze con 8 ingredienti.» Questo confonde i due numeri. Ciascuno degli 8 ingredienti ha 2 opzioni, sì o no, quindi il conteggio è $2 \cdot 2 \cdots 2 = 2^8$. In $k^n$, il numero $n$ di posizioni è l'esponente, e il numero $k$ di opzioni in ogni posizione è la base.
:::

::: check chk:mpr-words
1. Quante stringhe di lunghezza 5 puoi formare con le lettere A, B e C?
2. Quante password di 6 caratteri con le 10 cifre ci sono? Quante con le 26 lettere minuscole?
3. Elenca i sottoinsiemi di $\{1, 2\}$ e scrivi la stringa di ciascuno.
4. Un insieme ha 1024 sottoinsiemi. Quanti elementi ha?
:::
