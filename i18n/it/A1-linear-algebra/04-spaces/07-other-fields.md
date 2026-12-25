---
title: Altri campi
source: content/A1-linear-algebra/04-spaces/07-other-fields.md
source_hash: "b03ec907"
translator: agent
reviewed_by: ""
---

Finora gli scalari erano numeri reali. La definizione di spazio vettoriale usa solo pochi fatti a loro riguardo: possiamo sommarli e moltiplicarli, valgono le regole usuali dell'algebra, e l'eliminazione divide anche per i pivot. Altri sistemi numerici hanno queste proprietà, e gli spazi vettoriali su di essi funzionano allo stesso modo. Questa sezione enuncia le proprietà e poi usa il sistema più piccolo di questo tipo, con i due numeri 0 e 1, per costruire un codice che corregge gli errori.

::: definition def:field (Campo)
Un **campo** è un insieme $F$ con un'addizione $a + b$ e una moltiplicazione $ab$ dei suoi elementi, e due elementi $0$ e $1$ con $0 \neq 1$, tali che per ogni $a$, $b$, $c$ in $F$:

1. $a + b = b + a$ e $ab = ba$;
2. $(a + b) + c = a + (b + c)$ e $(ab)c = a(bc)$;
3. $a(b + c) = ab + ac$;
4. $a + 0 = a$ e $1a = a$;
5. ogni $a$ ha un opposto $-a$ in $F$ con $a + (-a) = 0$;
6. ogni $a \neq 0$ ha un inverso $a^{-1}$ in $F$ con $aa^{-1} = 1$.
:::

In un campo possiamo sottrarre, $a - b = a + (-b)$, e dividere per ogni $b$ non nullo, $a/b = ab^{-1}$. I numeri reali $\mathbb{R}$ formano un campo, così come i numeri razionali $\mathbb{Q}$, le frazioni $p/q$ di interi con $q \neq 0$. I numeri complessi $\mathbb{C}$ formano anch'essi un campo: l'inverso di $a + bi \neq 0$ è $(a - bi)/(a^2 + b^2)$. Gli interi $\mathbb{Z}$ non formano un campo, perché $2$ non ha inverso tra loro: $2b = 1$ non ha soluzione intera.

Il campo più piccolo ha due elementi. Sia $\mathbb{F}_2 = \{0, 1\}$, con le tavole
$$ \begin{array}{c|cc} + & 0 & 1 \\ \hline 0 & 0 & 1 \\ 1 & 1 & 0 \end{array} \qquad\qquad \begin{array}{c|cc} \cdot & 0 & 1 \\ \hline 0 & 0 & 0 \\ 1 & 0 & 1 \end{array} $$
Queste sono le somme e i prodotti di interi in cui si conserva solo il resto della divisione per 2: i numeri pari diventano 0 e i numeri dispari diventano 1. Le regole di un campo valgono perché valgono per gli interi e il resto di una somma o di un prodotto dipende solo dai resti dei termini. La novità è $1 + 1 = 0$, quindi $-1 = 1$, e in $\mathbb{F}_2$ la sottrazione coincide con l'addizione. L'unico elemento non nullo è 1, e il suo inverso è 1.

I resti della divisione per 4 non formano un campo. In quel sistema $2 \cdot 2 = 4$ ha resto 0, e $2b$ vale 0 oppure 2 a seconda di $b$, quindi 2 non ha inverso. In generale i resti della divisione per $n$ formano un campo esattamente quando $n$ è un numero primo (@exr:f2-arithmetic considera $n = 3$).

## Spazi vettoriali su un campo

Sostituisci i numeri reali con un campo $F$ nella @def:vector-space: gli scalari $c$ e $d$ sono ora elementi di $F$, e le otto regole si leggono in $F$. Il risultato è uno spazio vettoriale su $F$. Gli esempi della @sec:examples passano senza modifiche. L'insieme $F^n$ delle liste di $n$ elementi di $F$ è uno spazio vettoriale su $F$. Lo è anche l'insieme $F^{m \times n}$ delle matrici $m \times n$ a elementi in $F$, così come l'insieme delle funzioni da un insieme $S$ a $F$.

Tutto ciò che abbiamo usato in questo capitolo finora si basa solo sulle regole di un campo. Lo stesso vale per l'eliminazione, il rango, le soluzioni speciali e l'inversa dei Capitoli 2 e 3, che sommano, sottraggono, moltiplicano e dividono per pivot non nulli, e nient'altro. Perciò l'@alg:gauss-jordan, il @thm:rank-nullity e l'@alg:column-space-test valgono su qualsiasi campo, con l'aritmetica di quel campo. Lunghezze, angoli e prodotto scalare del Capitolo 1 sono un'altra faccenda. Usano l'ordine dei numeri reali e le radici quadrate, e restano indietro quando cambiamo campo.

Su $\mathbb{F}_2$ lo spazio vettoriale $\mathbb{F}_2^n$ è finito: ciascuna delle $n$ entry vale 0 oppure 1, quindi ha $2^n$ vettori. I suoi vettori sono le parole di $n$ bit che i calcolatori memorizzano e trasmettono. Ogni vettore è il proprio opposto, poiché $\mathbf{v} + \mathbf{v} = (1 + 1)\mathbf{v} = \mathbf{0}$. Gli scalari sono solo 0 e 1, quindi la condizione 3 del @thm:subspace-test vale ogni volta che vale la condizione 1: un sottoinsieme di $\mathbb{F}_2^n$ è un sottospazio esattamente quando contiene $\mathbf{0}$ ed è chiuso rispetto all'addizione.

::: example ex:parity-code (Il controllo di parità)
Lo spazio nullo della matrice $1 \times 3$ $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$ su $\mathbb{F}_2$ è l'insieme delle parole $x_1x_2x_3$ con $x_1 + x_2 + x_3 = 0$:
$$ N\left(\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}\right) = \{000, 110, 101, 011\}. $$
Queste sono le parole con un numero pari di 1. Per trasmettere due bit $x_1x_2$, aggiungi il bit di controllo $x_3 = x_1 + x_2$. Se la linea cambia un bit, la parola ricevuta ha un numero dispari di 1 e non supera il controllo. Il ricevitore sa così che c'è stato un errore, ma non dove.
:::

## Il codice di Hamming

Richard Hamming trovò un sottospazio di $\mathbb{F}_2^7$ che fa di più: individua un singolo errore, così il ricevitore può correggerlo [@hamming1950]. Prendiamo la matrice $3 \times 7$ su $\mathbb{F}_2$ la cui colonna $j$ è il numero $j$ scritto in base due, con la cifra meno significativa in cima:
$$ H = \begin{bmatrix} 1 & 0 & 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 1 \end{bmatrix}. $$ {#eq:hamming-matrix}
La colonna 5, per esempio, è $(1, 0, 1)$, poiché $5 = 1 + 0 \cdot 2 + 1 \cdot 4$. Le sette colonne sono i sette vettori non nulli di $\mathbb{F}_2^3$, ciascuno una volta sola. Il codice di Hamming è lo spazio nullo $N(H)$, un sottospazio di $\mathbb{F}_2^7$ per il @thm:null-space-subspace. I suoi vettori sono le parole di codice.

Le colonne 1, 2 e 4 di $H$ sono le colonne della matrice identità, quindi $H$ è già in forma a scala ridotta a meno dell'ordine delle sue colonne. Le variabili pivot sono $x_1$, $x_2$, $x_4$, e le variabili libere sono $x_3$, $x_5$, $x_6$, $x_7$. La riga 1 di $H\mathbf{x} = \mathbf{0}$ dice $x_1 + x_3 + x_5 + x_7 = 0$, cioè $x_1 = x_3 + x_5 + x_7$, perché in $\mathbb{F}_2$ meno è più. Le variabili libere possono assumere $2^4 = 16$ valori qualsiasi, quindi il codice ha 16 parole di codice, e ogni lista di 4 bit di dati riempie i posti liberi di esattamente una di esse.

::: algorithm alg:hamming (Codice di Hamming)
1. metti i bit di dati $d_1, d_2, d_3, d_4$ nei posti 3, 5, 6, 7 di $\mathbf{c}$
2. poni $c_1 = c_3 + c_5 + c_7$, $c_2 = c_3 + c_6 + c_7$ e $c_4 = c_5 + c_6 + c_7$, con le somme in $\mathbb{F}_2$
3. trasmetti $\mathbf{c}$, e sia $\mathbf{r}$ la parola ricevuta
4. calcola la sindrome $\mathbf{s} = H\mathbf{r}$
5. se $\mathbf{s} \neq \mathbf{0}$
6. | leggi $\mathbf{s}$ come un numero $j$ in base due, e cambia il bit $j$ di $\mathbf{r}$
7. restituisci i bit nei posti 3, 5, 6, 7 di $\mathbf{r}$
:::

I passi 1 e 2 risolvono $H\mathbf{c} = \mathbf{0}$, quindi $\mathbf{c}$ è una parola di codice. Supponiamo che la linea cambi al massimo un bit. Se non ne cambia nessuno, allora $\mathbf{r} = \mathbf{c}$ e $H\mathbf{r} = \mathbf{0}$. Se cambia il bit $j$, allora $\mathbf{r} = \mathbf{c} + \mathbf{e}_j$, dove $\mathbf{e}_j$ ha un solo 1 nel posto $j$, e
$$ H\mathbf{r} = H\mathbf{c} + H\mathbf{e}_j = \mathbf{0} + (\text{colonna } j \text{ di } H). $$
La colonna $j$ è il numero $j$ in base due, quindi il passo 6 trova il posto dell'errore e rimette il bit a posto. La dimostrazione usa un fatto sul codice: è uno spazio nullo, quindi $H$ porta una parola di codice con un errore nella colonna dell'errore.

::: example ex:hamming-run (Trasmissione di 1011)
I bit di dati sono $1011$. Il passo 1 li mette nei posti 3, 5, 6, 7, e il passo 2 dà $c_1 = 1 + 0 + 1 = 0$, $c_2 = 1 + 1 + 1 = 1$, $c_4 = 0 + 1 + 1 = 0$. La parola di codice è $\mathbf{c} = 0110011$. Supponiamo che la linea cambi il bit 5, così che $\mathbf{r} = 0110111$. Gli 1 di $\mathbf{r}$ sono nei posti 2, 3, 5, 6, 7, e $H\mathbf{r}$ è la somma di quelle colonne di $H$:
$$ H\mathbf{r} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} + \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} + \begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix}. $$
La sindrome è $1 + 0 \cdot 2 + 1 \cdot 4 = 5$, quindi il passo 6 rimette a posto il bit 5 e recupera $\mathbf{c}$. Il passo 7 restituisce $1011$.
:::

Il programma Go conserva una parola come un array di 7 bit, con il posto $i$ del testo all'indice $i - 1$. La funzione `Encode` esegue i passi 1 e 2, con `% 2` per il resto della divisione per 2.

```go file=examples/A1/codes/hamming.go region=encode
w[2], w[4], w[5], w[6] = d[0], d[1], d[2], d[3]
w[0] = (w[2] + w[4] + w[6]) % 2 // row 1 of H: places 1, 3, 5, 7
w[1] = (w[2] + w[5] + w[6]) % 2 // row 2 of H: places 2, 3, 6, 7
w[3] = (w[4] + w[5] + w[6]) % 2 // row 3 of H: places 4, 5, 6, 7
```

La funzione `Syndrome` somma le colonne di $H$ nei posti degli 1. Una colonna di $H$ è un numero in base due, e la somma di due di queste colonne in $\mathbb{F}_2^3$ somma le cifre senza riporti. Questa è l'operazione `^` di Go, lo «o esclusivo» dei due numeri. Il risultato è direttamente il numero $j$ del passo 6. Il test del pacchetto codifica tutte le 16 parole di dati, cambia a turno ciascuno dei 7 bit, e verifica che `Correct` restituisca i dati.

```go file=examples/A1/codes/hamming.go region=syndrome
s := 0
for i := 0; i < 7; i++ {
    if w[i] == 1 {
        s ^= i + 1 // column i+1 of H is the number i+1 in base two
    }
}
return s
```

Le parole di codice hanno una struttura. Oltre a $0000000$ e $1111111$, ci sono sette parole di codice con tre 1 e sette con quattro. Una parola con 1 nei posti $a$, $b$, $c$ è una parola di codice quando le colonne $a$, $b$, $c$ di $H$ hanno somma $\mathbf{0}$. Questo accade quando le cifre in base due di $a$ e $b$, sommate senza riporti, danno $c$. La @fig:hamming-cube disegna queste sette terne come le sette rette di una figura con sette punti, il piano di Fano. Ogni coppia dei sette punti sta su esattamente una delle rette. Quindi ogni coppia di posti contiene due 1 in esattamente una parola di codice con tre 1.

::: figure fig:hamming-cube {fig=a1-hamming-cube width=0.5}
Le sette parole di codice del codice di Hamming con tre 1. I punti sono i posti da 1 a 7, e ogni retta, cerchio compreso, contiene i tre posti di una parola di codice. Il lato colorato è la parola di codice $1110000$, con 1 nei posti 1, 2 e 3.
:::

Due parole di codice diverse differiscono in almeno tre posti (@exr:hamming-distance). Un errore sposta una parola di codice in una parola che differisce da essa in un posto e da ciascuna delle altre parole di codice in almeno due posti. Quindi la parola di codice più vicina è quella giusta, e la sindrome la trova. Due errori sono troppi per il codice: la sindrome è allora la somma di due colonne diverse, che non è zero, e il passo 6 cambia un terzo bit.

La libreria Lean di questo libro enuncia le regole di un campo come definizione e dimostra che ogni `Field` di Mathlib le soddisfa. Scrive $\mathbb{F}_2$ come `ZMod 2`, definisce $H$ tramite le cifre in base due dei numeri delle colonne, e dimostra i fatti alla base dell'@alg:hamming. Il codice è un sottospazio. Una parola di codice con un errore nel posto $j$ ha come sindrome la colonna $j$. Le sette colonne sono diverse e non nulle. Lean verifica gli ultimi due fatti con il calcolo di tutti i casi.

::: lean alg:hamming
:::

::: pitfall pit:division-by-two
I risultati che dividono per 2 non valgono su $\mathbb{F}_2$, dove $2 = 1 + 1 = 0$. Le scomposizioni $A = \tfrac12(A + A^{\mathsf T}) + \tfrac12(A - A^{\mathsf T})$ e $f(x) = \tfrac12(f(x) + f(-x)) + \tfrac12(f(x) - f(-x))$ della @sec:subspace-sums lì non hanno significato. Infatti, su $\mathbb{F}_2$ una matrice antisimmetrica ha $A^{\mathsf T} = -A = A$, quindi è simmetrica, e la matrice $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ è tutte e due le cose. La somma dei due sottospazi non è diretta. Allo stesso modo, il vettore $(1, 1)$ di $\mathbb{F}_2^2$ soddisfa $(1, 1) \cdot (1, 1) = 1 + 1 = 0$, quindi un vettore non nullo può essere ortogonale a sé stesso.
:::

::: check chk:fields
1. In $\mathbb{F}_2^3$, calcola $(1, 1, 0) + (0, 1, 1)$ e $(1, 0, 1) + (1, 0, 1)$.
2. L'insieme $\{000, 111\}$ è un sottospazio di $\mathbb{F}_2^3$? E $\{000, 100, 010\}$?
3. Codifica i bit di dati $0001$ con l'@alg:hamming, e trova la sindrome quando cambia il bit 2 della parola di codice.
:::
