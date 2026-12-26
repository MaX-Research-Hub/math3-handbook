---
title: Potenze e ordini
source: content/A3-groups/01-symmetries/06-grp-order.md
source_hash: "905931f8"
translator: agent
reviewed_by: ""
---

Se ruoti un quadrato di $90$ gradi quattro volte, torna dov'era. Se lo rifletti due volte, torna anche allora dov'era. Il numero di passi per tornare è l'ordine del movimento. Questa sezione definisce le potenze in un gruppo qualsiasi, dimostra le leggi degli esponenti e calcola gli ordini.

## Potenze

Sia $g$ un elemento di un gruppo $G$. Definisci $g^0 = e$, $g^n = g\,g^{n-1}$ per $n \geq 1$ e $g^{-n} = (g^{-1})^n$ per $n \geq 1$. Quindi $g^n$ è il prodotto di $n$ copie di $g$ e $g^{-n}$ è il prodotto di $n$ copie di $g^{-1}$. Per la @prop:grp-general-associativity le parentesi non contano. In un gruppo scritto con $+$, la potenza $g^n$ diventa il [multiplo]{.idx} $ng$: quindi $3g = g + g + g$ e $(-2)g = -g - g$. In $\mathbb{Z}$, il multiplo $ng$ è il prodotto degli interi $n$ e $g$.

::: proposition prop:grp-exponent-laws (Leggi degli esponenti)
Sia $g$ un elemento di un gruppo e siano $m$, $n$ interi. Allora
$$ g^m g^n = g^{m+n}, \qquad (g^m)^n = g^{mn}, \qquad (g^n)^{-1} = g^{-n} . $$
Se $gh = hg$, allora $(gh)^n = g^n h^n$.
:::

::: proof
Per prima cosa, $g\,g^n = g^{n+1}$ per ogni intero $n$. Per $n \geq 0$ è la definizione. Per $n = -k$ con $k \geq 1$, si ha $g^{-k} = g^{-1} (g^{-1})^{k-1} = g^{-1} g^{-k+1}$ e moltiplicando a sinistra per $g$ si ottiene $g\,g^{-k} = g^{-k+1}$. Moltiplicando a sinistra $g\,g^{n-1} = g^n$ per $g^{-1}$ si ottiene $g^{-1} g^n = g^{n-1}$ per ogni $n$.

Ora fissa $n$ e dimostra $g^m g^n = g^{m+n}$ per induzione su $m$, salendo da $0$ e scendendo da $0$. Per $m = 0$ entrambi i membri sono $g^n$. Se vale per $m$, allora $g^{m+1} g^n = g\,g^m g^n = g\,g^{m+n} = g^{m+n+1}$ e $g^{m-1} g^n = g^{-1} g^m g^n = g^{-1} g^{m+n} = g^{m+n-1}$. Qui $g^{m+1} = g\,g^m$ e $g^{m-1} = g^{-1} g^m$ sono il primo passo, applicato a $m$.

La prima legge con $m = -n$ dà $g^n g^{-n} = g^0 = e$, che è la terza legge. Per la seconda, il caso $n \geq 0$ segue per induzione su $n$ dalla prima legge: $(g^m)^{n+1} = g^m (g^m)^n = g^m g^{mn} = g^{m(n+1)}$. Per $n = -k < 0$, $(g^m)^{-k} = ((g^m)^{-1})^k = (g^{-m})^k = g^{-mk}$.

Se $gh = hg$, i fattori di $(gh)(gh) \cdots (gh)$ possono essere scambiati tra loro e il prodotto è $g^n h^n$ per $n \geq 0$. Per $n < 0$ applica questo a $g^{-1}$ e $h^{-1}$, che anch'essi commutano.
:::

::: pitfall pit:grp-power-of-product
In un gruppo non abeliano, $(gh)^2 = ghgh$ può essere diverso da $g^2 h^2 = gghh$. In $D_3$, $(rs)^2 = e$ perché $rs$ è una riflessione, ma $r^2 s^2 = r^2 \neq e$. L'@exr:grp-square-of-product mostra che $(gh)^2 = g^2 h^2$ per ogni $g$ e $h$ solo quando il gruppo è abeliano.
:::

## L'ordine di un elemento

::: definition def:grp-order-of-element (Ordine di un elemento)
Sia $g$ un elemento di un gruppo. Se $g^n = e$ per qualche intero $n \geq 1$, l'**ordine** di $g$ è il più piccolo di tali $n$, scritto $\operatorname{ord}(g)$. Se non esiste un tale $n$, allora $g$ ha ordine infinito.
:::

Alcuni libri scrivono $|g|$ o $o(g)$ per l'ordine. L'elemento neutro è l'unico elemento di ordine $1$. In $D_n$, la rotazione $r$ ha ordine $n$ e ogni riflessione ha ordine $2$. In $\mathbb{Z}$ con l'addizione, ogni elemento non nullo ha ordine infinito, perché $ng \neq 0$ per $n \geq 1$. In $\mathbb{Z}/12$ l'elemento $8$ ha ordine $3$, perché $8 + 8 = 4$ e $8 + 8 + 8 = 0$. In $\mathbb{C}^\times$ il numero $i$ ha ordine $4$ e $\zeta = \cos(2\pi/n) + i\sin(2\pi/n)$ ha ordine $n$.

::: proposition prop:grp-order-divides (Potenze uguali all'elemento neutro)
Sia $g$ di ordine $n$. Allora $g^k = e$ esattamente quando $n$ divide $k$. Più in generale $g^a = g^b$ esattamente quando $a \equiv b \pmod{n}$, quindi le potenze $e, g, \dots, g^{n-1}$ sono distinte e ogni potenza di $g$ è una di queste.
:::

::: proof
Dividiamo $k$ per $n$ (@thm:division-algorithm): $k = qn + t$ con $0 \leq t < n$. Allora $g^k = (g^n)^q g^t = g^t$ per la @prop:grp-exponent-laws. Se $n \mid k$, allora $t = 0$ e $g^k = e$. Se $g^k = e$, allora $g^t = e$ con $0 \leq t < n$ e poiché $n$ è il più piccolo esponente positivo con $g^n = e$, si ottiene $t = 0$. Per la seconda affermazione, $g^a = g^b$ esattamente quando $g^{a-b} = e$, cioè quando $n \mid a - b$.
:::

Se $g$ ha ordine infinito, lo stesso argomento mostra che le potenze $g^a$ sono tutte distinte: $g^a = g^b$ con $a \neq b$ darebbe $g^{a-b} = e$ e allora $g$ o $g^{-1}$ avrebbe ordine finito.

::: proposition prop:grp-finite-order (Elementi di gruppi finiti)
In un gruppo finito ogni elemento ha ordine finito e l'ordine è al più $|G|$.
:::

::: proof
Le $|G| + 1$ potenze $g^0, g^1, \dots, g^{|G|}$ appartengono a $G$, quindi due di esse sono uguali: $g^a = g^b$ con $0 \leq a < b \leq |G|$. Allora $g^{b-a} = e$ con $1 \leq b - a \leq |G|$.
:::

Il Capitolo 2 dimostra molto di più: l'ordine di un elemento divide l'ordine del gruppo.

## L'ordine di una potenza

::: proposition prop:grp-order-of-power (L'ordine di una potenza)
Sia $g$ di ordine $n$ e sia $k$ un intero. Allora
$$ \operatorname{ord}(g^k) = \frac{n}{\gcd(n, k)} . $$
In particolare $g^k$ ha ordine $n$ esattamente quando $\gcd(n, k) = 1$.
:::

::: proof
Sia $d = \gcd(n, k)$ e scriviamo $n = d n'$ e $k = d k'$. Allora $\gcd(n', k') = 1$. Per la @prop:grp-order-divides, $(g^k)^m = g^{km} = e$ esattamente quando $n \mid km$, cioè quando $d n' \mid d k' m$, cioè quando $n' \mid k' m$. Poiché $n'$ e $k'$ sono primi tra loro, ciò vale esattamente quando $n' \mid m$ (@lem:div-coprime-divides). Quindi il più piccolo $m \geq 1$ con $(g^k)^m = e$ è $n' = n/d$.
:::

In $\mathbb{Z}/12$ l'elemento $1$ ha ordine $12$. Quindi l'elemento $k$, che è $k$ volte $1$, ha ordine $12/\gcd(12, k)$:

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ordine | 1 | 12 | 6 | 4 | 3 | 12 | 2 | 12 | 3 | 4 | 6 | 12 |

Gli elementi di ordine 12 sono $1, 5, 7, 11$, gli elementi invertibili modulo 12. Ogni ordine che compare divide 12. In $U(15)$, la @fig:grp-units-table colora ogni casella secondo l'ordine del suo elemento: $1$ ha ordine $1$, gli elementi $4, 11, 14$ hanno ordine $2$ e $2, 7, 8, 13$ hanno ordine $4$. Per esempio $2^2 = 4$, $2^3 = 8$ e $2^4 = 16 = 1$.

## L'ordine di una permutazione

Un ciclo di lunghezza $l$ ha ordine $l$: ogni numero nel ciclo ha bisogno di $l$ passi per tornare al punto di partenza. Due cicli disgiunti $c$ e $d$ commutano. Un numero $x$ spostato da $c$ è fissato da $d$, e $c$ lo manda in un numero che anche $d$ fissa. Quindi sia $cd$ sia $dc$ mandano $x$ in $c(x)$. Lo stesso vale con $c$ e $d$ scambiati, e i numeri non spostati da nessuno dei due sono fissati da entrambi i prodotti.

::: proposition prop:grp-permutation-order (L'ordine di una permutazione)
Sia $\sigma$ un prodotto di cicli disgiunti di lunghezze $l_1, \dots, l_m$. Allora $\operatorname{ord}(\sigma) = \operatorname{lcm}(l_1, \dots, l_m)$.
:::

::: proof
Scriviamo $\sigma = c_1 c_2 \cdots c_m$. I cicli commutano, quindi $\sigma^k = c_1^k c_2^k \cdots c_m^k$ per la @prop:grp-exponent-laws. La potenza $c_i^k$ sposta solo i numeri del ciclo $c_i$, quindi $\sigma^k$ coincide con $c_i^k$ su questi numeri. Perciò $\sigma^k = e$ esattamente quando $c_i^k = e$ per ogni $i$, cioè quando ogni $l_i$ divide $k$. Il più piccolo $k \geq 1$ di questo tipo è il minimo comune multiplo (@prop:div-lcm-divides).
:::

::: algorithm alg:grp-order (L'ordine di una permutazione)
1. Poni $k = 1$ e non segnare ancora nessun punto come visto
2. per ogni punto $i$ non ancora visto
3. | segui $i, \sigma(i), \sigma^2(i), \dots$ finché non ritorna a $i$, segnando ogni punto come visto; sia $l$ il numero di passi
4. | sostituisci $k$ con $\operatorname{lcm}(k, l) = k l / \gcd(k, l)$
5. restituisci $k$
:::

```go file=examples/A3/perm/perm.go region=order
k := 1
for _, c := range p.Cycles() {
    l := len(c)
    k = k / gcd(k, l) * l // lcm(k, l)
}
return k
```

Il costo è di $O(n)$ passi per trovare i cicli, più un MCD per ogni ciclo. Moltiplicare $\sigma$ per sé stessa finché non torna a $e$ richiederebbe $\operatorname{ord}(\sigma)$ prodotti di $n$ passi ciascuno, e l'ordine può essere enorme. In $S_{30}$, la permutazione con cicli disgiunti di lunghezze $2, 3, 5, 7$ e $13$ usa tutti i 30 punti e ha ordine $2 \cdot 3 \cdot 5 \cdot 7 \cdot 13 = 2730$.

::: example ex:grp-order-of-permutation (Ordini in $S_5$)
La permutazione $\sigma = (1\ 3\ 5)(2\ 4)$ della @fig:grp-permutation-arrows ha ordine $\operatorname{lcm}(3, 2) = 6$. Il suo quadrato $\sigma^2 = (1\ 5\ 3)$ ha ordine $3$ e il suo cubo $\sigma^3 = (2\ 4)$ ha ordine $2$, come prevede la @prop:grp-order-of-power: $6/\gcd(6, 2) = 3$ e $6/\gcd(6, 3) = 2$. Nessun elemento di $S_5$ ha ordine maggiore di $6$, poiché le lunghezze dei cicli disgiunti hanno somma al più 5.
:::

::: check chk:grp-order
1. Trova gli ordini di $3$ e di $4$ in $\mathbb{Z}/10$.
2. Trova l'ordine di $(1\ 2\ 3\ 4)(5\ 6)$ in $S_6$.
3. Se $g$ ha ordine 10, qual è l'ordine di $g^4$? Di $g^5$?
:::
