---
title: Sistemi di residui e $\mathbb{Z}/n\mathbb{Z}$
source: content/T1-elementary-number-theory/01-integers-mod-n/01-zn-residues.md
source_hash: "89769b52"
translator: agent
reviewed_by: ""
---

Fissa un modulo $n \geq 2$. F1 ha diviso gli interi in $n$ classi di resto $[0], [1], \dots, [n-1]$ (@def:residue-class) e ha mostrato che somme e prodotti di numeri congruenti sono congruenti (@prop:pc-congruence-arithmetic). Questa sezione dà un nome all'insieme delle classi e ne esamina la tabella moltiplicativa.

## Sistemi di residui

Per calcolare con le classi scegli un intero da ogni classe. I resti $0, 1, \dots, n - 1$ sono la scelta abituale, ma altre scelte sono spesso migliori.

::: definition def:zn-complete-system (Sistema completo di residui)
Sia $n \geq 2$. Un insieme di $n$ interi è un **sistema completo di residui** modulo $n$ se contiene esattamente un intero da ogni classe di resto modulo $n$.
:::

Poiché ci sono $n$ classi, un insieme di $n$ interi è un sistema completo di residui esattamente quando i suoi elementi sono a due a due non congruenti modulo $n$. I resti $\{0, 1, \dots, n-1\}$ ne formano uno. Per $n$ dispari, i numeri da $-(n-1)/2$ a $(n-1)/2$ ne formano un altro, i resti di minimo valore assoluto. Modulo 7 sono $-3, -2, \dots, 3$, e rendono i calcoli a mano più brevi: $6 \cdot 5 \equiv (-1)(-2) = 2 \pmod 7$.

::: proposition prop:zn-shift-scale (Traslazione e dilatazione di un sistema completo)
Sia $\{r_1, \dots, r_n\}$ un sistema completo di residui modulo $n$, sia $\gcd(a, n) = 1$ e sia $b$ un intero qualsiasi. Allora $\{a r_1 + b, \dots, a r_n + b\}$ è un sistema completo di residui modulo $n$.
:::

::: proof
Ci sono $n$ numeri, quindi basta mostrare che due qualsiasi non sono congruenti. Se $a r_i + b \equiv a r_j + b$, allora $a r_i \equiv a r_j$, e $r_i \equiv r_j$ semplificando $a$ (@cor:pc-cancel). Allora $i = j$, poiché gli $r_i$ stanno in classi diverse.
:::

La condizione $\gcd(a, n) = 1$ è necessaria. Modulo 6 i numeri $2 \cdot 0, 2 \cdot 1, \dots, 2 \cdot 5$ danno i resti $0, 2, 4, 0, 2, 4$, e tre classi restano scoperte.

## L'anello delle classi

::: definition def:zn-ring (Gli interi modulo n)
Sia $n \geq 2$. L'insieme delle classi di resto modulo $n$, con la somma $[a] + [b] = [a + b]$ e il prodotto $[a][b] = [ab]$, è $\mathbb{Z}/n\mathbb{Z}$, cioè gli interi modulo $n$.
:::

La somma e il prodotto non dipendono dagli interi $a$ e $b$ che scegli dalle classi, per la @prop:pc-congruence-arithmetic. Così le regole dell'aritmetica degli interi si estendono: la somma e il prodotto sono commutativi e associativi, il prodotto è distributivo rispetto alla somma, $[0]$ e $[1]$ sono elementi neutri, e $[-a]$ è l'opposto di $[a]$. In linguaggio algebrico, $\mathbb{Z}/n\mathbb{Z}$ è un anello commutativo.

F1 scriveva $\mathbb{Z}_n$ per questo insieme, e anche altri libri fanno lo stesso. Noi scriviamo $\mathbb{Z}/n\mathbb{Z}$, perché $\mathbb{Z}_p$ in teoria dei numeri spesso indica gli interi $p$-adici, che compaiono nella @sec:zn-hensel. Quando $n = p$ è primo, A2 scrive $\mathbb{F}_p$ per lo stesso insieme, per sottolineare che si tratta di un campo. Omettiamo le parentesi quadre quando non c'è rischio di ambiguità, e scriviamo $3 \cdot 4 = 0$ in $\mathbb{Z}/12\mathbb{Z}$.

## Divisori dello zero

Negli interi un prodotto è zero solo quando un fattore è zero. In $\mathbb{Z}/12\mathbb{Z}$ questo non vale: $3 \cdot 4 = 0$, $2 \cdot 6 = 0$ e $8 \cdot 9 = 0$. Le celle arancioni della @fig:zn-opening mostrano tutti questi prodotti.

::: definition def:zn-zero-divisor (Divisore dello zero)
Sia $n \geq 2$. Una classe $a \neq 0$ di $\mathbb{Z}/n\mathbb{Z}$ è un **divisore dello zero** se $ab = 0$ per qualche classe $b \neq 0$.
:::

::: proposition prop:zn-zero-divisor-gcd (Divisori dello zero e massimo comune divisore)
Sia $n \geq 2$ e $a \not\equiv 0 \pmod n$. Allora $a$ è un divisore dello zero modulo $n$ se e solo se $\gcd(a, n) > 1$.
:::

::: proof
Sia $d = \gcd(a, n) > 1$ e $b = n/d$. Allora $0 < b < n$, quindi $b \not\equiv 0$, e $ab = (a/d) n \equiv 0$. Viceversa, sia $\gcd(a, n) = 1$ e $ab \equiv 0$. Allora $n \mid ab$, quindi $n \mid b$ per il @lem:div-coprime-divides, e $b \equiv 0$.
:::

Così per un primo $p$ non ci sono divisori dello zero e ogni classe non nulla ha un inverso (@prop:inverse-mod-n). Per un composto $n = rs$ con $1 < r, s < n$, il prodotto $rs$ è 0 mentre $r$ e $s$ non sono 0. Ogni classe non nulla o è un divisore dello zero o ha un inverso, mai tutte e due le cose, come mostra la sezione seguente.

::: example ex:zn-tables-12 (Le tabelle di $\mathbb{Z}/12\mathbb{Z}$)
Nella @fig:zn-opening la riga del 5 è $0, 5, 10, 3, 8, 1, 6, 11, 4, 9, 2, 7$. Contiene ogni classe una volta sola, quindi $5x = c$ ha esattamente una soluzione per ogni $c$, e $5 \cdot 5 = 1$. La riga dell'8 è $0, 8, 4, 0, 8, 4, \dots$ e contiene solo i multipli di $4 = \gcd(8, 12)$. Quindi $8x = c$ ha quattro soluzioni quando $4 \mid c$ e nessuna altrimenti. La @sec:zn-linear dimostra questo schema per ogni riga.
:::

::: pitfall pit:zn-cancel (Semplificare un divisore dello zero)
Da $3 \cdot 4 \equiv 3 \cdot 8 \pmod{12}$ non si può concludere $4 \equiv 8$. Semplificare $a$ da $ab \equiv ac$ richiede $\gcd(a, n) = 1$ (@cor:pc-cancel). In generale $ab \equiv ac \pmod n$ dà solo $b \equiv c \pmod{n/\gcd(a, n)}$, come dimostrerai nell'@exr:zn-solve-linear.
:::

::: check chk:zn-residues
1. $\{1, 3, 5, 7, 9, 11, 13\}$ è un sistema completo di residui modulo 7?
2. Trova tutti i divisori dello zero di $\mathbb{Z}/15\mathbb{Z}$ e, per 6, trova tutti i $b \neq 0$ con $6b = 0$.
3. Modulo 12, $\{5 r + 2 : r = 0, 1, \dots, 11\}$ è un sistema completo di residui? E $\{4 r + 2\}$?
:::
