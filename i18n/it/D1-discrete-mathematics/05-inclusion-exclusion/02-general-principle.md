---
title: Il principio generale
source: content/D1-discrete-mathematics/05-inclusion-exclusion/02-general-principle.md
source_hash: "4090a416"
translator: agent
reviewed_by: ""
---

Con quattro o più insiemi le figure della Sezione 1 non aiutano più, ma lo schema dei segni continua. Questa sezione enuncia lo schema per un numero qualsiasi di insiemi e lo dimostra con un'idea: fissa un elemento e conta quante volte la formula lo conta.

## L'enunciato

Sia $U$ un insieme finito, l'universo, e siano $A_1, \dots, A_n$ sottoinsiemi di $U$. Pensiamo a $A_i$ come all'insieme degli elementi con una proprietà $i$ che vogliamo evitare. Per un insieme $J \subseteq [n]$ di indici sia
$$ A_J = \bigcap_{i \in J} A_i , \qquad A_\varnothing = U , $$
l'insieme degli elementi con tutte le proprietà in $J$. Quindi $A_{\{2, 5\}} = A_2 \cap A_5$, e l'insieme vuoto delle proprietà non impone alcuna condizione, quindi $A_\varnothing$ è tutto $U$.

::: theorem thm:inclusion-exclusion (Principio di inclusione-esclusione)
Siano $A_1, \dots, A_n$ sottoinsiemi di un insieme finito $U$. Il numero di elementi di $U$ che non appartengono a nessuno degli $A_i$ è
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^{n} A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \, \lvert A_J \rvert . $$ {#eq:ie-general}
Equivalentemente, $\lvert A_1 \cup \dots \cup A_n \rvert = \sum_{\varnothing \ne J \subseteq [n]} (-1)^{\lvert J \rvert - 1} \lvert A_J \rvert$.
:::

::: lean thm:inclusion-exclusion
:::

Le due forme dicono la stessa cosa: il termine $J = \varnothing$ dell'@eq:ie-general è $\lvert U \rvert$, e il resto è meno la cardinalità dell'unione. Questo teorema è il **principio di inclusione-esclusione**. Per $n = 2$ e $n = 3$ dà l'@eq:ie-two-none e l'@eq:ie-three. La somma ha $2^n$ termini, uno per ogni sottoinsieme di $[n]$.

## La dimostrazione: contare ogni elemento

::: proof
Per $x \in U$ sia $M(x) = \{ i \in [n] : x \in A_i \}$ l'insieme delle proprietà di $x$. Allora $x \in A_J$ esattamente quando $J \subseteq M(x)$. Conta le coppie $(J, x)$ con $x \in A_J$, ciascuna con peso $(-1)^{\lvert J \rvert}$, in due modi, come nel @thm:double-counting. Sommando prima su $J$ si ottiene il secondo membro dell'@eq:ie-general. Sommando prima su $x$ si ottiene
$$ \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \lvert A_J \rvert = \sum_{x \in U} \; \sum_{J \subseteq M(x)} (-1)^{\lvert J \rvert} . $$
Fissa $x$ e sia $m = \lvert M(x) \rvert$. L'insieme $M(x)$ ha $\binom{m}{j}$ sottoinsiemi di dimensione $j$, quindi la somma interna è
$$ \sum_{j=0}^{m} (-1)^j \binom{m}{j} = (1 - 1)^m $$
per il teorema binomiale. Questa vale 1 quando $m = 0$ e 0 quando $m \ge 1$. Così ogni $x$ senza proprietà contribuisce con 1, ogni altro $x$ contribuisce con 0, e la somma è il numero di elementi senza proprietà.
:::

La @fig:ie-count mostra il conteggio per un elemento con tre proprietà. I suoi contributi $+1, -3, +3, -1$ si cancellano.

::: figure fig:ie-count {fig=d1-inclusion-exclusion-count width=0.8}
Un elemento $x$ con esattamente le proprietà 1, 2 e 3. Appartiene ad $A_J$ per gli otto insiemi $J \subseteq \{1, 2, 3\}$, elencati per cardinalità. Con i segni $(-1)^{\lvert J \rvert}$ le colonne danno $1 - 3 + 3 - 1 = 0$, quindi $x$ non aggiunge nulla al conteggio degli elementi senza proprietà.
:::

Il teorema binomiale non è necessario per la cancellazione. Se $m \ge 1$, fissa un indice $i_0 \in M(x)$ e accoppia ogni $J \subseteq M(x)$ con $J \triangle \{i_0\}$, l'insieme $J$ con $i_0$ aggiunto se manca e tolto se c'è. I due insiemi di una coppia differiscono di uno in cardinalità, quindi i loro segni sono opposti, e tutta la somma si cancella coppia per coppia.

## Il caso simmetrico

In molti problemi la cardinalità di $A_J$ dipende solo dal numero di proprietà in $J$. Allora i $2^n$ termini si riducono a $n + 1$.

::: corollary cor:ie-symmetric (Il caso simmetrico)
Se esistono numeri $a_0, a_1, \dots, a_n$ con $\lvert A_J \rvert = a_{\lvert J \rvert}$ per ogni $J \subseteq [n]$, allora il numero di elementi con nessuna delle proprietà è
$$ \sum_{j=0}^{n} (-1)^j \binom{n}{j} a_j . $$
:::

::: proof
Raggruppa i termini dell'@eq:ie-general per $j = \lvert J \rvert$. Ci sono $\binom{n}{j}$ insiemi $J$ di cardinalità $j$, ciascuno con il termine $(-1)^j a_j$.
:::

::: lean cor:ie-symmetric
:::

::: example ex:ie-digits (Stringhe che contengono 1, 2 e 3)
Quante stringhe di 5 cifre decimali contengono ciascuna delle cifre 1, 2 e 3 almeno una volta? Sia $U$ l'insieme di tutte le $10^5$ stringhe, e sia $A_i$ l'insieme delle stringhe senza la cifra $i$, per $i = 1, 2, 3$. Una stringa in $A_J$ usa solo le $10 - \lvert J \rvert$ altre cifre, quindi $\lvert A_J \rvert = (10 - \lvert J \rvert)^5$, che dipende solo da $\lvert J \rvert$. Per il @cor:ie-symmetric la risposta è
$$ 10^5 - 3 \cdot 9^5 + 3 \cdot 8^5 - 7^5 = 100\,000 - 177\,147 + 98\,304 - 16\,807 = 4350 . $$
:::

Per usare il principio, poni tre domande. Qual è l'universo $U$? Quali proprietà vogliamo evitare, in modo che la risposta sia l'insieme degli elementi con nessuna di esse? E possiamo contare $A_J$, gli elementi con tutte le proprietà di $J$, per ogni $J$? L'ultima domanda decide se il principio è utile. Il metodo scambia un conteggio difficile, quello degli elementi senza proprietà, con molti conteggi facili, quello degli elementi con alcune proprietà imposte.

::: pitfall pit:ie-none-or-some (Nessuna, almeno una, esattamente una)
L'@eq:ie-general conta gli elementi con nessuna delle proprietà. Gli elementi con almeno una proprietà sono il complementare, $\lvert U \rvert$ meno quel conteggio. Gli elementi con esattamente una proprietà richiedono una somma diversa, che l'@exr:ie-exactly-k trova. Stabilisci quale dei tre casi richiede il problema prima di calcolare.
:::

## Un programma

La funzione seguente applica l'@eq:ie-general ai numeri in $[N]$ che nessuno dei numeri $d_1, \dots, d_r$ divide. Un numero sta in $A_J$ quando ogni $d_i$ con $i \in J$ lo divide, cioè quando il minimo comune multiplo di questi $d_i$ lo divide. Il ciclo scorre sui $2^r$ sottoinsiemi $J$, codificati come bit di un intero `mask`, e aggiunge $(-1)^{\lvert J \rvert} \lfloor N / \operatorname{lcm} \rfloor$.

```go file=examples/D1/sieve/sieve.go region=none
count := 0
for mask := 0; mask < 1<<len(d); mask++ {
    l, sign := 1, 1
    for i, x := range d {
        if mask>>i&1 == 1 {
            l = l / gcd(l, x) * x // the least common multiple of the chosen numbers
            sign = -sign
        }
    }
    count += sign * (n / l) // n / l multiples of l in 1..n
}
return count
```

I test in `examples/D1/sieve` confrontano la funzione con un conteggio diretto per diverse liste e diversi valori di $N$. Per $N = 100$ e la lista 2, 3, 5 restituisce 26, come nell'@ex:ie-none-of-three, e per $N = 1000$ restituisce 266.

::: check chk:ie-general
1. Scrivi esplicitamente l'@eq:ie-general per $n = 4$ insiemi. Quanti termini ha?
2. Quante parole di lunghezza 4 sull'alfabeto $\{a, b, c\}$ usano tutte e tre le lettere?
3. Un elemento appartiene esattamente a 5 degli insiemi $A_1, \dots, A_8$. In quanti termini dell'@eq:ie-general è contato, e quanto vale la somma dei suoi contributi?
:::
