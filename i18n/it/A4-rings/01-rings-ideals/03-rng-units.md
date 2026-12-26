---
title: Elementi invertibili e divisori dello zero
source: content/A4-rings/01-rings-ideals/03-rng-units.md
source_hash: "dab96735"
translator: agent
reviewed_by: ""
---

In $\mathbb{Q}$ possiamo dividere per ogni numero non nullo. In $\mathbb{Z}$ possiamo dividere solo per $1$ e $-1$, e in $\mathbb{Z}/12$ gli elementi non nulli si dividono in due categorie, come mostra la figura iniziale. Questa sezione dà un nome alle categorie di elementi che un anello può avere.

## Elementi invertibili

::: definition def:rng-unit (Elemento invertibile)
Sia $R$ un anello. Un elemento $a$ di $R$ è un **elemento invertibile** quando esiste un elemento $b$ di $R$ tale che $ab = ba = 1$. L'insieme degli elementi invertibili di $R$ si scrive $R^{\times}$.
:::

::: lean def:rng-unit
:::

Se $b$ e $b'$ sono due elementi con questa proprietà, allora $b = b(ab') = (ba)b' = b'$. Quindi l'elemento $b$ è unico. Lo chiamiamo l'inverso di $a$ e scriviamo $a^{-1}$.

::: proposition prop:rng-units-group (Gli elementi invertibili formano un gruppo)
Per ogni anello $R$, l'insieme $R^{\times}$ degli elementi invertibili è un gruppo rispetto alla moltiplicazione di $R$.
:::

::: proof
L'identità $1$ è un elemento invertibile, poiché $1 \cdot 1 = 1$. Se $a$ e $b$ sono elementi invertibili, allora $(ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aa^{-1} = 1$, e nello stesso modo $(b^{-1}a^{-1})(ab) = 1$. Quindi $ab$ è un elemento invertibile. La moltiplicazione è associativa in $R$, quindi lo è anche in $R^{\times}$. Infine, l'inverso $a^{-1}$ di un elemento invertibile è a sua volta un elemento invertibile, con inverso $a$.
:::

::: lean prop:rng-units-group
:::

Chiamiamo $R^{\times}$ il gruppo degli elementi invertibili di $R$. Questo gruppo è abeliano quando $R$ è commutativo.

::: example ex:rng-unit-groups (Gruppi degli elementi invertibili)
1. $\mathbb{Z}^{\times} = \{1, -1\}$, poiché $ab = 1$ con $a$ e $b$ interi richiede $|a| = |b| = 1$.
2. Per un campo $F$, $F^{\times} = F \setminus \{0\}$. Quindi $\mathbb{Q}^{\times}$, $\mathbb{R}^{\times}$ e $\mathbb{C}^{\times}$ sono i gruppi di A3.
3. Per $n \geq 2$, $(\mathbb{Z}/n)^{\times}$ è il gruppo $U(n)$ di A3 (@def:grp-units-mod-n): le classi dei numeri primi con $n$. Ha ordine $\varphi(n)$ per la @prop:grp-units-group.
4. Per un campo $F$, $M_n(F)^{\times}$ è il [[general-linear-group|gruppo lineare generale]] $\mathrm{GL}_n(F)$. Se $AB = I$, allora $\det A \det B = 1$ per il @thm:det-product, quindi $\det A \neq 0$. Viceversa, una matrice con $\det A \neq 0$ ha una matrice inversa per A1.
5. In $\mathbb{Z}[i]$ gli elementi invertibili sono $1, -1, i, -i$, i quattro punti cerchiati della @fig:rng-gaussian-lattice. L'@exr:rng-gaussian-units dimostra che non ce ne sono altri.
:::

## Divisori dello zero

::: definition def:rng-zero-divisor (Divisore dello zero)
Sia $R$ un anello. Un elemento $a$ di $R$ è un **divisore dello zero** quando $a \neq 0$ ed esiste un elemento $b \neq 0$ tale che $ab = 0$ oppure $ba = 0$.
:::

::: lean def:rng-zero-divisor
:::

I prodotti della @sec:rng-examples forniscono molti divisori dello zero. In $\mathbb{Z}/6$, $2 \cdot 3 = 0$, quindi $2$ e $3$ sono divisori dello zero. In $M_2(\mathbb{R})$, $E_{12}E_{12} = 0$. In $C[0, 1]$, le due funzioni $f$ e $g$ con supporti disgiunti sono divisori dello zero. In $\mathbb{Z} \times \mathbb{Z}$, $(1, 0)(0, 1) = (0, 0)$. Gli anelli $\mathbb{Z}$, $\mathbb{Z}[i]$ e ogni campo non hanno divisori dello zero.

Un elemento invertibile non è mai un divisore dello zero. Infatti, sia $a$ un elemento invertibile con $ab = 0$. Allora $b = a^{-1}ab = a^{-1}0 = 0$, e il caso $ba = 0$ è analogo. Quindi gli elementi invertibili e i divisori dello zero sono due insiemi disgiunti di elementi non nulli. In $\mathbb{Z}$ non coprono tutti gli elementi non nulli: $2$ non è né un elemento invertibile né un divisore dello zero. In $\mathbb{Z}/n$ li coprono.

::: proposition prop:rng-zn-unit-or-zero-divisor (Elementi invertibili e divisori dello zero di Z/n)
Sia $n \geq 2$ e sia $a$ un elemento non nullo di $\mathbb{Z}/n$. Se $\gcd(a, n) = 1$, allora $a$ è un elemento invertibile. Se $\gcd(a, n) > 1$, allora $a$ è un divisore dello zero. Quindi ogni elemento non nullo di $\mathbb{Z}/n$ è un elemento invertibile o un divisore dello zero, ma non entrambi.
:::

::: proof
Se $\gcd(a, n) = 1$, allora per il teorema di Bézout (@thm:bezout) esistono interi $s$ e $t$ tali che $sa + tn = 1$. Quindi $sa = 1$ in $\mathbb{Z}/n$, e $a$ è un elemento invertibile. Se $d = \gcd(a, n) > 1$, poniamo $b = n/d$. Allora $0 < b < n$, quindi $b \neq 0$ in $\mathbb{Z}/n$. Ma $ab = (a/d)n$ è un multiplo di $n$, quindi $ab = 0$ in $\mathbb{Z}/n$, e $a$ è un divisore dello zero. Un elemento invertibile non è un divisore dello zero, come abbiamo visto sopra.
:::

::: lean prop:rng-zn-unit-or-zero-divisor
:::

Quindi $\mathbb{Z}/n$ ha $\varphi(n)$ elementi invertibili e $n - 1 - \varphi(n)$ divisori dello zero. La @fig:rng-units-zn mostra le due categorie per ogni $n$ fino a $30$. Le righe dei numeri primi non hanno divisori dello zero: per un primo $p$ ogni elemento non nullo di $\mathbb{Z}/p$ è un elemento invertibile, e $\mathbb{Z}/p$ è il campo $\mathbb{F}_p$ di A1. Nella riga di $n$, la colonna di $a$ è un divisore dello zero esattamente quando $a$ condivide un fattore primo con $n$, quindi ogni fattore primo $p$ di $n$ segna le colonne $p, 2p, 3p, \dots$.

::: figure fig:rng-units-zn {fig=a4-rng-units-zn width=0.8}
Gli elementi di $\mathbb{Z}/n$ per $n = 2, 3, \dots, 30$, una riga per ogni $n$, con l'elemento $a$ nella colonna $a$. Gli elementi invertibili hanno la tonalità più chiara, i divisori dello zero la tonalità più scura, e la colonna dello $0$ ha una terza tonalità. Le righe dei numeri primi $n = 2, 3, 5, \dots, 29$ non hanno divisori dello zero.
:::

## Classificazione degli elementi di Z/n

La dimostrazione della @prop:rng-zn-unit-or-zero-divisor dà qualcosa di più della risposta. L'algoritmo di Euclide esteso di F1 (@thm:euclid-algorithm) trova $s$ tale che $sa + tn = \gcd(a, n)$, e quando il massimo comune divisore è $1$, $s$ è l'inverso di $a$. Un programma può ordinare tutti gli elementi di $\mathbb{Z}/n$ in questo modo, insieme agli elementi nilpotenti e idempotenti della sezione successiva.

::: algorithm alg:rng-classify (Gli elementi di Z/n per categoria)
1. per ogni $a = 0, 1, \dots, n - 1$
2. | trova $g = \gcd(a, n)$ e $s, t$ con $sa + tn = g$ mediante l'algoritmo di Euclide esteso
3. | se $g = 1$, segna $a$ come elemento invertibile con inverso $s \bmod n$
4. | se $a \neq 0$ e $ab = 0$ per un certo $b$ con $0 < b < n$, segna $a$ come divisore dello zero
5. | se $a^n = 0$, segna $a$ come nilpotente
6. | se $a^2 = a$, segna $a$ come idempotente
7. restituisci l'elenco dei segni
:::

Il pacchetto `zn` rappresenta un elemento di $\mathbb{Z}/n$ come un `int` in $0, 1, \dots, n - 1$. L'inverso si ottiene dall'algoritmo di Euclide esteso:

```go file=examples/A4/zn/zn.go region=inverse
g, s, _ := ExtGCD(r.Norm(a), r.N) // s*a + t*n = g
if g != 1 {
    return 0, false // a is not a unit
}
return r.Norm(s), true // s*a = 1 - t*n = 1 in Z/n
```

Il ciclo sugli elementi segue i passi dell'algoritmo:

```go file=examples/A4/zn/zn.go region=classify
for a := 0; a < r.N; a++ {
    k := Kind{Elem: a}
    k.Inverse, k.Unit = r.Inverse(a)
    for b := 1; b < r.N && a != 0; b++ {
        if r.Mul(a, b) == 0 {
            k.ZeroDivisor = true // a b = 0 with a, b nonzero
            break
        }
    }
    k.Nilpotent = r.Pow(a, r.N) == 0 // a^m = 0 for some m <= n
    k.Idempotent = r.Mul(a, a) == a
    out[a] = k
}
```

Il passo 4 verifica tutti i $b$, il che richiede $n$ prodotti per ogni $a$, quindi l'intero ciclo richiede circa $n^2$ prodotti. Per la @prop:rng-zn-unit-or-zero-divisor, il criterio «$a \neq 0$ e $g > 1$» dà la stessa risposta con un solo calcolo del massimo comune divisore. Il programma mantiene il criterio lento, e i suoi test verificano che le due risposte coincidano per ogni $n \leq 100$. Il passo 5 richiede solo la potenza $a^n$: se $a^m = 0$ per un certo $m$, allora $a^m = 0$ per un certo $m \leq n$, come mostra l'@exr:rng-nilpotents-zn. La potenza $a^n$ richiede circa $\log_2 n$ prodotti mediante l'elevamento per quadrati ripetuto.

Ad esempio, in $\mathbb{Z}/26$ l'algoritmo trova $s = -11$ per $a = 7$, poiché $-11 \cdot 7 + 3 \cdot 26 = 1$. Quindi $7^{-1} = -11 = 15$, e infatti $7 \cdot 15 = 105 = 4 \cdot 26 + 1$.

## Elementi nilpotenti e idempotenti

::: definition def:rng-nilpotent (Elemento nilpotente)
Un elemento $a$ di un anello $R$ è un **elemento nilpotente** quando $a^m = 0$ per qualche intero $m \geq 1$.
:::

::: lean def:rng-nilpotent
:::

::: definition def:rng-idempotent (Elemento idempotente)
Un elemento $e$ di un anello $R$ è un **elemento idempotente** quando $e^2 = e$.
:::

::: lean def:rng-idempotent
:::

L'elemento $0$ è nilpotente, e $0$ e $1$ sono idempotenti in ogni anello. Un elemento nilpotente non nullo $a$ è un divisore dello zero: se $m$ è l'esponente minimo tale che $a^m = 0$, allora $m \geq 2$ e $a \cdot a^{m-1} = 0$ con $a^{m-1} \neq 0$. Un idempotente $e$ diverso da $0$ e $1$ è un divisore dello zero, poiché $e(1 - e) = e - e^2 = 0$, e $1 - e \neq 0$.

In $M_2(\mathbb{R})$ la matrice $E_{12}$ è nilpotente, e allo stesso modo ogni matrice strettamente triangolare superiore di A1. A2 ha studiato gli [[nilpotent-operator|operatori nilpotenti]], le cui matrici sono gli elementi nilpotenti di $M_n(F)$. La matrice diagonale $E_{11}$ è idempotente, e allo stesso modo ogni proiezione di A1. Nell'anello dei sottoinsiemi di un insieme, ogni elemento è idempotente.

::: example ex:rng-nilpotent-zn (Elementi nilpotenti e idempotenti di Z/n)
In $\mathbb{Z}/12$, i nilpotenti sono $0$ e $6$. Infatti $6^2 = 36 = 0$. Viceversa, se $12$ divide $a^m$, allora $2$ e $3$ dividono $a$ per il lemma di Euclide (@thm:euclid-lemma), quindi $6$ divide $a$. Gli idempotenti sono $0, 1, 4, 9$, poiché $4^2 = 16 = 4$ e $9^2 = 81 = 9$. In generale, $a$ è nilpotente in $\mathbb{Z}/n$ esattamente quando ogni fattore primo di $n$ divide $a$. La @fig:rng-nilpotent mostra $\mathbb{Z}/12$, $\mathbb{Z}/36$ e $\mathbb{Z}/72$, dove i nilpotenti sono i multipli di $6$. Il loro numero è $2$, $6$ e $12$, e ciascuno di questi anelli ha $4$ idempotenti.
:::

::: figure fig:rng-nilpotent {fig=a4-rng-nilpotent width=1.0}
Gli elementi nilpotenti e idempotenti di $\mathbb{Z}/n$, con gli elementi disposti in righe di dodici. A sinistra: $\mathbb{Z}/12$. Al centro: $\mathbb{Z}/36$. A destra: $\mathbb{Z}/72$. I nilpotenti sono scuri, e sono i multipli di $6$, in due colonne. Gli idempotenti sono cerchiati: $0, 1, 4, 9$ in $\mathbb{Z}/12$, $0, 1, 9, 28$ in $\mathbb{Z}/36$ e $0, 1, 9, 64$ in $\mathbb{Z}/72$.
:::

## Campi e anelli a divisione

Un [[field|campo]] è un anello commutativo con $1 \neq 0$ in cui ogni elemento non nullo è un elemento invertibile. Questa è la definizione di A1 (@def:field) nel linguaggio degli anelli. Se eliminiamo la commutatività, otteniamo una classe più ampia.

::: definition def:rng-division-ring (Anello a divisione)
Un **anello a divisione** è un anello con $1 \neq 0$ in cui ogni elemento non nullo è un elemento invertibile.
:::

::: lean def:rng-division-ring
:::

Un campo è un anello a divisione commutativo. Un anello a divisione non ha divisori dello zero, poiché i suoi elementi non nulli sono tutti invertibili. I quaternioni $\mathbb{H}$ costituiscono un anello a divisione che non è un campo, per l'@eq:rng-quaternion-norm. Alcuni testi chiamano un anello a divisione un campo non commutativo.

Ogni campo finito $\mathbb{F}_p$ è commutativo, e allo stesso modo ogni anello a divisione finito. Questo è il teorema di Wedderburn del 1905, e l'@exr:rng-wedderburn lo dimostra mediante l'equazione delle classi di A3. Quindi un anello a divisione non commutativo, come $\mathbb{H}$, deve essere infinito.

::: check chk:rng-units
1. Elenca gli elementi invertibili di $\mathbb{Z}/15$ con i loro inversi, ed elenca i divisori dello zero.
2. Trova l'inverso di $5$ in $\mathbb{Z}/17$ mediante l'algoritmo di Euclide esteso.
3. Trova gli elementi nilpotenti e idempotenti di $\mathbb{Z}/8$ e di $\mathbb{Z}/10$.
4. $(1, 1)$ è un elemento invertibile di $\mathbb{Z} \times \mathbb{Z}$? E $(2, 1)$? $(2, 0)$ è un divisore dello zero?
:::

## Gli interi modulo n nella teoria dei numeri {#sec:rng-units-link link=T1}

T1 incontra $\mathbb{Z}/n$ come anello fin da subito, nel primo capitolo (@def:zn-ring). Dimostra la dicotomia della @prop:rng-zn-unit-or-zero-divisor in due parti: gli [[unit-mod-n|elementi invertibili modulo n]] sono le classi prime con $n$ (@prop:zn-unit-iff-coprime), e i [[zero-divisor-mod-n|divisori dello zero modulo n]] sono le altre classi non nulle (@prop:zn-zero-divisor-gcd). T1 usa poi il gruppo degli elementi invertibili per i teoremi di Fermat ed Eulero. Qui gli stessi fatti costituiscono il primo esempio di uno schema generale negli anelli.
