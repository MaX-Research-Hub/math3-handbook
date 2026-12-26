---
title: Campi
source: content/A2-advanced-linear-algebra/01-vector-spaces/01-fld-fields.md
source_hash: "65b2b072"
translator: agent
reviewed_by: ""
---

In A1 un campo è stato definito nella Sezione 4.7 (@def:field). È un insieme $F$ con un'addizione e una moltiplicazione che soddisfano le regole abituali, in cui ogni elemento non nullo ha un inverso. I campi di A1 erano $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{F}_2$. Questa sezione costruisce un campo finito per ogni primo, e alcuni campi compresi tra $\mathbb{Q}$ e $\mathbb{C}$. Poi esamina il numero che distingue due tipi di campi, la caratteristica.

## Gli interi modulo n

Fissa un numero intero $n \ge 2$. Due interi sono congrui modulo $n$ quando la loro differenza è un multiplo di $n$ (@def:congruence). Ogni intero è congruente a esattamente uno dei resti $0, 1, \dots, n - 1$. Sia $\mathbb{Z}/n\mathbb{Z}$ l'insieme di questi resti. Per sommare o moltiplicare due resti, si sommano o moltiplicano come interi e si tiene il resto del risultato. Per $n = 5$, si ottiene $3 + 4 = 2$ e $3 \cdot 4 = 2$, poiché $7$ e $12$ lasciano entrambi resto 2.

Le regole di un campo che non coinvolgono gli inversi valgono in $\mathbb{Z}/n\mathbb{Z}$. Valgono in $\mathbb{Z}$, e il resto di una somma o di un prodotto dipende solo dai resti dei termini (F1, Capitolo 9). Il resto 0 è lo zero, 1 è l'uno, e l'opposto di $a \neq 0$ è $n - a$. Solo gli inversi possono mancare, e il teorema seguente dice esattamente quando ciò accade.

::: theorem thm:fld-fp-field (Gli interi modulo n)
L'insieme $\mathbb{Z}/n\mathbb{Z}$ è un campo esattamente quando $n$ è primo.
:::

::: proof
Supponiamo prima che $n$ non sia primo, quindi $n = ab$ con $1 < a, b < n$. Allora $a$ e $b$ sono elementi non nulli di $\mathbb{Z}/n\mathbb{Z}$, e $ab = 0$. Se $a$ avesse un inverso $c$, allora $b = (ca)b = c(ab) = c \cdot 0 = 0$, il che è falso. Quindi $a$ non ha inverso, e $\mathbb{Z}/n\mathbb{Z}$ non è un campo.

Supponiamo ora che $n = p$ sia primo, e sia $a$ uno tra $1, \dots, p - 1$. Gli unici divisori positivi di $p$ sono 1 e $p$, e $p$ non divide $a$, quindi $\gcd(a, p) = 1$. L'identità di Bézout (@thm:bezout) dà interi $s$ e $t$ con $sa + tp = 1$. Modulo $p$ questo dice $sa = 1$, quindi il resto di $s$ è un inverso di $a$.
:::

::: lean thm:fld-fp-field
:::

Per un primo $p$ scriviamo $\mathbb{F}_p$ per il campo $\mathbb{Z}/p\mathbb{Z}$. La @fig:fld-f5-tables mostra le due tavole di $\mathbb{F}_5$. Ogni riga della tavola dell'addizione contiene ogni elemento una volta, poiché $x \mapsto a + x$ ha l'inverso $x \mapsto x - a$. Lo stesso vale per le righe $a \neq 0$ della tavola della moltiplicazione, e questa è l'esistenza degli inversi in un'altra forma: l'1 appare una volta in ciascuna di tali righe.

::: figure fig:fld-f5-tables {fig=a2-fld-f5-tables width=0.9}
Il campo $\mathbb{F}_5$. (a) La somma $a + b$ nella riga $a$ e colonna $b$. (b) Il prodotto $ab$. Ogni valore ha il proprio colore. Ogni riga tranne la riga dello 0 in (b) contiene ogni valore una volta, e l'1 in ogni riga non nulla di (b), cerchiato, contrassegna l'inverso: $2 \cdot 3 = 1$ e $4 \cdot 4 = 1$.
:::

La dimostrazione del @thm:fld-fp-field calcola anche gli inversi, e il metodo funziona per qualsiasi modulo $n$. L'algoritmo di Euclide esteso di F1 trova $s$ e $t$ con $sa + tn = \gcd(a, n)$, e si tiene solo $s$. Quando $\gcd(a, n) = 1$, il resto di $s$ è l'inverso di $a$ modulo $n$. Per un primo $n = p$ ciò vale per ogni $a$ da 1 a $p - 1$. L'algoritmo mantiene due resti $r_0$ e $r_1$, e numeri $s_0$, $s_1$ con $r_i \equiv s_i a \pmod n$. All'inizio $r_0 = n = 0 \cdot a$ e $r_1 = a = 1 \cdot a$. Ogni passo sostituisce la coppia con $r_1$ e il resto $r_0 - qr_1$, e la stessa combinazione di $s_0$ e $s_1$ mantiene vera la relazione.

::: algorithm alg:fld-inverse-mod-p (Inverso modulo n)
1. Poni $(r_0, r_1) = (n, a)$ e $(s_0, s_1) = (0, 1)$
2. finché $r_1 \neq 0$
3. | sia $q$ il quoziente di $r_0$ per $r_1$
4. | sostituisci $(r_0, r_1)$ con $(r_1, r_0 - qr_1)$ e $(s_0, s_1)$ con $(s_1, s_0 - qs_1)$
5. se $r_0 \neq 1$, segnala che $a$ non ha inverso
6. restituisci il resto di $s_0$ modulo $n$
:::

::: lean alg:fld-inverse-mod-p
:::

```go file=examples/A2/field/field.go region=inverse
r0, r1 := n, ((a%n)+n)%n     // remainders
s0, s1 := int64(0), int64(1) // r_i = s_i a modulo n
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    s0, s1 = s1, s0-q*s1
}
if r0 != 1 { // r0 is gcd(a, n)
    return 0, ErrNotInvertible
}
return ((s0 % n) + n) % n, nil
```

::: example ex:fld-inverse-3-mod-7 (L'inverso di 3 nel campo con sette elementi)
Prendi $n = 7$ e $a = 3$. I resti sono $7, 3, 1, 0$ con i quozienti $2$ e $3$. I coefficienti sono $s_0 = 0$, $s_1 = 1$, poi $0 - 2 \cdot 1 = -2$, poi $1 - 3 \cdot (-2) = 7$. Il ciclo si ferma con $r_0 = 1$ e $s_0 = -2$, quindi l'inverso è $-2 \equiv 5$. Verifica: $3 \cdot 5 = 15 = 2 \cdot 7 + 1$.
:::

Come in F1, il numero di passi è al massimo una costante volte il numero di cifre di $n$, quindi gli inversi sono economici anche modulo primi con centinaia di cifre.

## Campi dentro i numeri complessi

Un sottoinsieme di un campo che contiene 0 e 1 ed è chiuso rispetto alle quattro operazioni è esso stesso un campo, un sottocampo. Ecco due esempi che useremo ancora in questo capitolo.

::: example ex:fld-q-sqrt2 (Il campo dei numeri a + b√2)
Sia $\mathbb{Q}(\sqrt{2})$ l'insieme dei numeri reali $a + b\sqrt{2}$ con $a$, $b$ in $\mathbb{Q}$. Le somme e i prodotti restano nell'insieme:
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
Per l'inverso di $a + b\sqrt{2} \neq 0$, moltiplica sopra e sotto per $a - b\sqrt{2}$:
$$ \frac{1}{a + b\sqrt{2}} = \frac{a}{a^2 - 2b^2} - \frac{b}{a^2 - 2b^2}\sqrt{2} . $$ {#eq:fld-inverse-sqrt2}
Il denominatore non è zero. Se $a^2 = 2b^2$ con $b \neq 0$, allora $(a/b)^2 = 2$, e $\sqrt{2}$ sarebbe razionale, il che F1 ha dimostrato falso. Quindi $\mathbb{Q}(\sqrt{2})$ è un sottocampo di $\mathbb{R}$. Per esempio, $1/(1 + \sqrt{2}) = -1 + \sqrt{2}$.
:::

::: example ex:fld-rational-functions (Funzioni razionali)
Per un campo $F$, sia $F[x]$ l'insieme dei polinomi $a_0 + a_1x + \dots + a_nx^n$ con coefficienti in $F$. Non è un campo, poiché $x$ non ha inverso al suo interno. I quozienti $p/q$ di polinomi con $q \neq 0$ formano un campo $F(x)$, il campo delle [funzioni razionali]{.idx}. Due quozienti $p/q$ e $r/s$ sono uguali quando $ps = qr$, e si sommano e si moltiplicano come le frazioni. In $F(x)$ l'inverso di $x$ è $1/x$.
:::

## La caratteristica

In $\mathbb{F}_2$ si ha $1 + 1 = 0$, e in $\mathbb{F}_5$ si ha $1 + 1 + 1 + 1 + 1 = 0$. In $\mathbb{Q}$ nessuna somma di uni è zero. Per un intero positivo $m$, scrivi $m \cdot 1$ per la somma di $m$ copie di $1$.

::: definition def:fld-characteristic (Caratteristica)
La **caratteristica** $\operatorname{char} F$ di un campo $F$ è il più piccolo intero positivo $m$ tale che $m \cdot 1 = 0$. Se non esiste un tale $m$, la caratteristica è 0.
:::

::: lean def:fld-characteristic
:::

Quindi $\operatorname{char} \mathbb{F}_p = p$, e $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$, $\mathbb{Q}(\sqrt{2})$ e $\mathbb{Q}(x)$ hanno caratteristica 0. Il campo $\mathbb{F}_p(x)$ è infinito ma ha caratteristica $p$.

::: proposition prop:fld-char-prime (La caratteristica è 0 o un primo)
La caratteristica di un campo è 0 o un primo. Se $\operatorname{char} F = p > 0$, allora $p \cdot a = 0$ per ogni $a$ in $F$.
:::

::: proof
Sia $m = \operatorname{char} F > 0$. Allora $m \ge 2$, poiché $1 \cdot 1 = 1 \neq 0$. Se $m = ab$ con $1 < a, b < m$, allora $(a \cdot 1)(b \cdot 1) = m \cdot 1 = 0$, per la proprietà distributiva. In un campo il prodotto di due elementi è zero solo quando uno di essi è zero, perché si può moltiplicare per l'inverso dell'altro. Quindi $a \cdot 1 = 0$ oppure $b \cdot 1 = 0$, ed entrambi i casi contraddicono la scelta di $m$ come minimo. Quindi $m$ è primo. Infine, $p \cdot a = (p \cdot 1)a = 0$.
:::

::: lean prop:fld-char-prime
:::

In caratteristica 2 la regola $1 + 1 = 0$ dà $a + a = 0$ e $-a = a$ per ogni $a$, quindi la sottrazione è un'addizione. È per questo che i codici di A1 potevano sommare e sottrarre bit con un'operazione. La stessa regola invalida anche alcune dimostrazioni che dividono per 2. Su $\mathbb{R}$, ogni matrice è la somma di una matrice simmetrica e di una matrice antisimmetrica, $A = \frac12(A + A^{\mathsf T}) + \frac12(A - A^{\mathsf T})$, ma su $\mathbb{F}_2$ la frazione $\frac12$ non esiste.

::: pitfall pit:fld-char-not-size (La caratteristica non è la cardinalità)
Un campo di caratteristica $p$ non ha per forza $p$ elementi, e non è per forza finito. Il campo $\mathbb{F}_2(x)$ è infinito con caratteristica 2. La @sec:fld-change-of-field mostra che un campo finito di caratteristica $p$ ha $p^n$ elementi per un opportuno $n$, e l'@exr:fld-four-elements ne costruisce uno con quattro elementi. Non è $\mathbb{Z}/4\mathbb{Z}$, che non è un campo.
:::

I multipli $m \cdot 1$ formano la parte più piccola di un campo. In caratteristica $p$ sono $0, 1, \dots, (p - 1) \cdot 1$, e si sommano e si moltiplicano come i resti modulo $p$, quindi formano una copia di $\mathbb{F}_p$ dentro $F$. In caratteristica 0 formano una copia di $\mathbb{Z}$, e i quozienti $(m \cdot 1)(k \cdot 1)^{-1}$ formano una copia di $\mathbb{Q}$.

::: definition def:fld-prime-field (Campo primo)
Il **campo primo** di un campo $F$ è l'insieme dei quozienti $(m \cdot 1)(k \cdot 1)^{-1}$ con interi $m$, $k$ e $k \cdot 1 \neq 0$. È il più piccolo sottocampo di $F$, ed è una copia di $\mathbb{F}_p$ quando $\operatorname{char} F = p$ e una copia di $\mathbb{Q}$ quando $\operatorname{char} F = 0$.
:::

::: lean def:fld-prime-field
:::

Ogni sottocampo contiene 1, e quindi tutti questi quozienti; è per questo che il campo primo è quello più piccolo. Quindi ogni campo contiene una copia di $\mathbb{F}_p$ o di $\mathbb{Q}$, e la @sec:fld-change-of-field usa questo fatto per contare gli elementi di un campo finito.

::: check chk:fld-fields
1. In $\mathbb{F}_7$, calcola $5 + 4$, $5 \cdot 4$, $-3$ e $3^{-1}$.
2. Trova l'inverso di $1 + \sqrt{2}$ e di $3 - 2\sqrt{2}$ in $\mathbb{Q}(\sqrt{2})$.
3. Perché $2$ non ha inverso in $\mathbb{Z}/6\mathbb{Z}$? Quali elementi di $\mathbb{Z}/6\mathbb{Z}$ hanno inverso?
:::
