---
title: Perché i tipi
source: content/F7-type-theory/02-simple-types/01-stlc-why.md
source_hash: "8542db5e"
translator: agent
reviewed_by: ""
---

Questa sezione spiega che cosa va storto nel calcolo non tipato quando lo si legge come logica, e come un tipo su ogni termine lo impedisce. Si conclude con il verificatore dei tipi di F4, letto come tre regole.

## Applicare un termine a sé stesso

Nel Capitolo 1 un termine qualsiasi può essere applicato a un termine qualsiasi. Un termine può essere applicato a sé stesso, come in $\lambda x.x x$, e questo dà il termine $\Omega = (\lambda x.x x)(\lambda x.x x)$, che si riduce a sé stesso in un passo e quindi non ha forma normale (@prop:ulc-omega). Dà anche il combinatore di punto fisso $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$, con $Y F =_\beta F(Y F)$ per ogni termine $F$. La sezione di collegamento alla fine del Capitolo 1 ha usato $Y$ per definire funzioni per ricorsione, e così il calcolo non tipato calcola ogni funzione calcolabile. Il prezzo è che alcuni termini non hanno forma normale, e che nessun algoritmo decide quali.

Per una logica il prezzo è più alto. Church costruì il suo sistema del 1932 sul λ-calcolo [@church1932]: una formula era un termine, e la conversione tra termini era una delle regole di dimostrazione. Con $Y$, ogni termine $F$ ha un punto fisso $X = Y F$ con $X =_\beta F X$. Prendi per $F$ il termine della negazione. Allora $X$ è una formula convertibile nella sua stessa negazione, come la frase «questa frase è falsa». Con le regole usuali della negazione questo porta a una contraddizione. Church restrinse le regole della negazione per evitare questo ragionamento, ma Kleene e Rosser ricavarono una contraddizione dal suo sistema nel 1935 con un ragionamento più lungo [@kleenerosser1935]. Nel 1942 Curry trovò un ragionamento più breve, che non richiede la negazione [@curry1942]. Con $F = \lambda x.(x \to A)$ per ogni formula $A$, il punto fisso $X$ è convertibile in $X \to A$, e le regole dell'implicazione da sole danno allora una dimostrazione di $A$. In ciascuno di questi ragionamenti un termine viene applicato a sé stesso, attraverso $Y$.

## La cura

La risposta di Church del 1940 fu la sua teoria semplice dei tipi [@church1940]. Ogni termine riceve un tipo, e un termine $M$ di tipo $A \to B$ può essere applicato solo a un termine $N$ di tipo $A$; allora $M N$ ha tipo $B$. Il termine $x x$ non è quindi ammesso. Se $x$ ha un tipo $A$, la prima $x$ deve avere un tipo della forma $A' \to B$ e la seconda $x$ il tipo $A'$, quindi $A = A' \to B$ e $A' = A$, e allora $A = A \to B$. Un tipo è un albero finito, e l'albero $A \to B$ ha l'albero $A$ come parte propria, quindi non sono mai uguali. Quindi $\lambda x.x x$, $\Omega$ e $Y$ non hanno tipo, e le dimostrazioni dei paradossi precedenti non si possono scrivere.

Il calcolo perde il potere di calcolare ogni funzione calcolabile, e in cambio guadagna un teorema: ogni riduzione di un termine tipato termina. Questo è il teorema di normalizzazione forte della @sec:stlc-tait, ed è il motivo per cui i calcoli tipati possono fare da logiche. Il Capitolo 3 legge un termine tipato come una dimostrazione, e una riduzione come l'eliminazione di una deviazione dalla dimostrazione. La normalizzazione dice allora che ogni dimostrazione può essere messa in una forma diretta, e una formula falsa non ha una dimostrazione diretta.

Curry, che lavorava con combinatori, aveva dato loro dei tipi già nel 1934 [@curry1934]. I suoi tipi erano assegnati a termini non tipati, e un termine poteva averne molti: l'identità $\lambda x.x$ ha il tipo $A \to A$ per ogni tipo $A$. Church scriveva il tipo di ogni variabile legata nel termine, come in $\lambda x{:}A.x$, e così ognuno dei suoi termini ha al massimo un tipo. I due stili sono le due metà della @sec:stlc-rules.

## Verifica dei tipi come regole

L'@alg:typ-type-check di F4 trova il tipo di un termine di Lean, scritto con `fun (x : A) => b` e con applicazione, in un contesto che dà i tipi delle variabili libere. Ha tre casi. Una variabile riceve il suo tipo dal contesto. Il termine `fun (x : A) => b` ha tipo $A \to B$ se $b$ ha tipo $B$ quando $x : A$ viene aggiunto al contesto. Un'applicazione $f\,u$ ha tipo $B$ se $f$ ha tipo $A \to B$ e $u$ ha tipo $A$. Ciascun caso dice quando un enunciato «il termine ha questo tipo in questo contesto» segue da enunciati sulle parti del termine. Scritte come regole di inferenza, con gli enunciati sopra la linea e la conclusione sotto, i tre casi costituiscono un piccolo sistema di deduzione naturale, del genere che F2 usa per le formule. Le loro derivazioni sono alberi, come mostra la @fig:stlc-opening, e i loro teoremi si dimostrano per induzione su questi alberi. La @sec:stlc-rules scrive le regole per esteso.
