---
title: Soluzioni
source: content/F1-proofs/11-n-to-q/solutions.md
source_hash: "5c59c778"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nq-peano
1. No. Il valore iniziale 1 è un valore del passo, poiché $1 = 0 + 1$, quindi l'assioma 2 non vale. Anche l'assioma di induzione non vale: l'insieme $\{1, 2, 3, \dots\}$ contiene 1 ed è chiuso rispetto al passo, ma non è tutto $\mathbb{N}$. Il passo è iniettivo, quindi l'assioma 1 vale.
2. Nel passo da $n$ a $s(n)$. Una coppia $(s(m), g(w))$ uguale a $(s(n), y)$ ha $s(m) = s(n)$, e l'iniettività dà $m = n$. Allora il valore in $n$ è unico, quindi $w = x$ e $g(w) = g(x)$.
3. $f(n) = 5 + 3n$: $f(0) = 5$, e $f(n + 1) = f(n) + 3$.
:::

::: answer chk:nq-arith
1. $2 \cdot 2 = 2 \cdot s(1) = 2 \cdot 1 + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2$. Poi $0 + 2 = s(0 + 1) = s(s(0 + 0)) = s(s(0)) = 2$. Infine, $2 + 2 = s(2 + 1) = s(s(2 + 0)) = s(s(2)) = s(3) = 4$.
2. Nell'ultimo passo del passo induttivo, $s(k + m) = s(k) + m$.
3. $m + n = m + n$ mostra che $m \leq m + n$ con $k = n$. E $n = 0 + n$ per il punto 1 del @lem:nq-add-left, quindi $0 \leq n$.
:::

::: answer chk:nq-int
1. $[(1 \cdot 5 + 4 \cdot 2, \; 1 \cdot 2 + 4 \cdot 5)] = [(13, 22)]$, che è $-9$. Verifica: $[(1, 4)] = -3$, $[(5, 2)] = 3$, e $(-3) \cdot 3 = -9$.
2. Sia $x = [(a, b)]$. Allora $-x = [(b, a)]$ e $-(-x) = [(a, b)] = x$.
3. Il criterio $a \leq c$ non è ben definito. Le coppie $(0, 0)$ e $(1, 1)$ sono entrambe nella classe di 0. Confronta 0 con sé stesso. Con le coppie $(1, 1)$ e $(0, 0)$ il criterio diventa $1 \leq 0$, che è falso. Con le coppie $(0, 0)$ e $(0, 0)$ diventa $0 \leq 0$, che è vero. Quindi la risposta dipende dalle coppie. Il criterio $a + d \leq b + c$ confronta le differenze, e queste non dipendono dalle coppie.
:::

::: answer chk:nq-rat
1. $2 \cdot 2 = 4$ e $(-4) \cdot (-1) = 4$, quindi $(2, -4) \sim (-1, 2)$. Ai minimi termini è $(-1, 2)$, il numero $-\frac12$.
2. $\frac12 + \frac13 = \frac{1 \cdot 3 + 2 \cdot 1}{2 \cdot 3} = \frac56$. $\frac23 \cdot \frac94 = \frac{18}{12} = \frac32$.
3. Inizia il ciclo dal resto 2: le cifre sono $2, 8, 5, 7, 1, 4$, e poi il resto 2 ritorna. Quindi $\frac27 = 0.\overline{285714}$.
:::

::: answer chk:nq-gap
1. $N(\frac32) = \frac{9/4 + 2}{3} = \frac{17}{12}$, e $\left(\frac{17}{12}\right)^2 = \frac{289}{144} > \frac{288}{144} = 2$.
2. Punto 3. La sua dimostrazione usa il fatto che nessun maggiorante ha quadrato 2. Per il nuovo insieme, il maggiorante 2 ha quadrato 4, il valore che compare nella definizione, quindi nessuno dei due casi della dimostrazione si applica. L'applicazione $\frac{b^2 + 4}{2b}$ che sostituisce $N$ manda 2 in 2, e non dà un minorante.
3. Il numero 1 è un maggiorante. Sia $b < 1$. Allora $\frac{b + 1}{2}$ è nell'insieme e più grande di $b$, quindi $b$ non è un maggiorante. Dunque 1 è l'estremo superiore. Per ogni $q < 1$, il numero $\frac{q + 1}{2}$ è un elemento più grande, quindi l'insieme non ha elemento massimo.
:::

::: answer chk:nq-reals
1. Completezza. L'insieme $A$ dei razionali con quadrato minore di 2 è limitato superiormente e non ha estremo superiore in $\mathbb{Q}$ (@prop:rationals-gap).
2. Il taglio $\{q \in \mathbb{Q} : q < \frac12\}$.
3. Il decimale con $n$ nove è $1 - 10^{-n}$. Quindi $0.999\ldots$ è almeno $1 - 10^{-n}$ per ogni $n$, e al più 1. Un numero reale $d \geq 0$ con $d \leq 10^{-n}$ per ogni $n$ è 0, quindi $1 - 0.999\ldots = 0$.
:::

::: answer chk:nq-lean
1. L'assioma 1, che afferma che l'applicazione successore è iniettiva: da `succ n = succ m` dà `n = m`.
2. L'obiettivo è `add (succ m) (succ k) = succ (add m (succ k))`. La riscrittura `add_succ` trasforma il membro di sinistra in `succ (add (succ m) k)`, e poi l'ipotesi `ih` si applica.
3. Stampa `2`. Il quoziente $10/(-4)$ è $-5/2$ ai minimi termini. Il segno va nel numeratore, poiché il denominatore ha tipo `ℕ`.
:::

## Soluzioni

::: solution exr:nq-peano-or-not
1. Sì. Il passo $x \mapsto 2x$ è iniettivo, e $2x = 1$ non ha soluzione tra le potenze di 2. Un insieme che contiene 1 ed è chiuso al raddoppio contiene $2^n$ per ogni $n$, per induzione su $n$ in $\mathbb{N}$.
2. No. L'assioma 2 non vale, poiché $0 = s(-1)$. L'assioma di induzione non vale: $\mathbb{N}$ contiene 0 ed è chiuso rispetto a $s$, ma $\mathbb{N} \neq \mathbb{Z}$. Il passo è iniettivo.
3. No. Il passo è iniettivo, e 0 non è un valore, poiché $n + 2 \geq 2$. L'assioma di induzione non vale: i numeri pari contengono 0 e sono chiusi rispetto a $s$.
4. No. L'assioma 2 non vale, poiché $s(0) = 0$. Gli altri due assiomi valgono.
5. No. L'assioma 2 non vale, poiché $s(0) = 1$, e l'assioma di induzione non vale, poiché $\{1, 2, 3, \dots\}$ contiene 1 ed è chiuso rispetto a $s$. Il passo è iniettivo.
:::

::: solution exr:nq-compute-recursion
1. $2 + 3 = s(2 + 2) = s(s(2 + 1)) = s(s(s(2 + 0))) = s(s(s(2))) = s(s(3)) = s(4) = 5$. E $3 \cdot 2 = 3 \cdot 1 + 3 = (3 \cdot 0 + 3) + 3 = (0 + 3) + 3 = 3 + 3$, e $3 + 3 = s(s(s(3))) = 6$ nello stesso modo.
2. $f(0) = 3$, $f(1) = 9$, $f(2) = 81$, $f(3) = 6561$. In generale $f(n) = 3^{2^n}$: questo vale per $n = 0$, e $f(n + 1) = \left(3^{2^n}\right)^2 = 3^{2^{n + 1}}$.
3. I valori si alternano: $0, 1, 0, 1, \dots$. Per induzione su $k$, $f(2k) = 0$ e $f(2k + 1) = 1$. Quindi $f(n) = 1$ esattamente per i numeri dispari $n$.
:::

::: solution exr:nq-add-assoc
Fissiamo $k$ e $m$, e usiamo l'induzione su $n$. Per $n = 0$: $(k + m) + 0 = k + m = k + (m + 0)$. Supponiamo $(k + m) + j = k + (m + j)$. Allora
$$ (k + m) + s(j) = s((k + m) + j) = s(k + (m + j)) = k + s(m + j) = k + (m + s(j)) , $$
per l'@eq:nq-add, l'ipotesi induttiva, e l'@eq:nq-add due volte. La regola $n + 1 = s(n)$ è il caso $n = 0$ dell'@eq:nq-add, come nella @sec:nat-arithmetic. E $1 + n = s(0) + n = s(0 + n) = s(n)$ per il @lem:nq-add-left.
:::

::: solution exr:nq-pairs-compute
1. $[(3, 7)] + [(5, 1)] = [(8, 8)] = 0$. $[(3, 7)] \cdot [(5, 1)] = [(15 + 7, \; 3 + 35)] = [(22, 38)] = -16$. Verifica: $(-4) \cdot 4 = -16$.
2. $-[(4, 9)] = [(9, 4)] = 5$. E $x = [(1, 8)] + [(2, 6)] = [(3, 14)] = -11$. Verifica: $-11 + 4 = -7$.
3. $\frac23 + \frac{-1}{6} = \frac{2 \cdot 6 + 3 \cdot (-1)}{18} = \frac{9}{18} = \frac12$. $\frac{3}{-4} \cdot \frac89 = \frac{24}{-36} = -\frac23$.
4. L'inverso è $\frac{6}{-4}$, e $(6, -4) \sim (-3, 2)$. Quindi l'inverso è $-\frac32$.
:::

::: solution exr:nq-decimals-compute
1. $\frac{1}{13} = 0.\overline{076923}$, $\frac37 = 0.\overline{428571}$ e $\frac{1}{12} = 0.08\overline{3}$.
2. $0.\overline{36} = \frac{36}{99} = \frac{4}{11}$. Per $x = 0.1\overline{6}$: $10x = 1.\overline{6} = 1 + \frac23 = \frac53$, quindi $x = \frac16$.
3. $q = 7, 17, 19, 23, 29, 47$. Tutti sono primi. La lunghezza di ogni blocco divide $q - 1$ quando $q$ è un primo diverso da 2 e 5, e questi sono i primi per cui il blocco è il più lungo possibile.
:::

::: solution exr:nq-lean-add-assoc
```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => rfl
  | succ k ih => rw [add_succ, add_succ, add_succ, ih]
```

Per `zero`, entrambi i membri si riducono a `add a b`, e `rfl` lo verifica. Per `succ k`, le tre riscritture spostano ogni `succ` all'esterno, come fanno i tre usi dell'@eq:nq-add nella dimostrazione dell'@exr:nq-add-assoc. Poi `ih` chiude l'obiettivo.
:::

::: solution exr:nq-mul-comm
Punto 1. Prima $0 \cdot n = 0$, per induzione: $0 \cdot 0 = 0$, e $0 \cdot s(k) = 0 \cdot k + 0 = 0 + 0 = 0$. Poi $s(m) \cdot n = mn + n$, per induzione su $n$. Per $n = 0$ entrambi i membri sono 0. Supponiamo $s(m) \cdot k = mk + k$. Allora
$$ s(m) \cdot s(k) = s(m) \cdot k + s(m) = (mk + k) + s(m) = s(mk + k + m) , $$
e $m \cdot s(k) + s(k) = (mk + m) + s(k) = s(mk + m + k)$. I due sono uguali, poiché l'addizione è commutativa e associativa. Infine, $1 \cdot n = s(0) \cdot n = 0 \cdot n + n = n$.

Punto 3. Induzione su $n$. Per $n = 0$: $m \cdot 0 = 0 = 0 \cdot m$ per il punto 1. Supponiamo $mk = km$. Allora $m \cdot s(k) = mk + m = km + m = s(k) \cdot m$, per il punto 1.

Punto 4. Induzione su $n$. Per $n = 0$ entrambi i membri sono 0. Supponiamo $(km)j = k(mj)$. Allora $(km) \cdot s(j) = (km)j + km = k(mj) + km = k(mj + m) = k(m \cdot s(j))$, per il punto 2.
:::

::: solution exr:nq-int-order
In $\mathbb{N}$, $x + t \leq y + t$ dà $x \leq y$: da $y + t = (x + t) + k$, la cancellazione dà $y = x + k$.

1. Sia $a + b' = a' + b$ e $c + d' = c' + d$, e supponi $a + d \leq b + c$. Aggiungi $b' + c'$ a entrambi i membri:
$$ (a + b') + (d + c') \leq (b + c) + (b' + c') . $$
Il membro di sinistra è $(a' + b) + (c + d') = (a' + d') + (b + c)$. Cancella $b + c$ per ottenere $a' + d' \leq b' + c'$. Il viceversa è analogo con i ruoli scambiati.
2. Riflessiva: $a + b \leq b + a$. Antisimmetrica: $a + d \leq b + c$ e $c + b \leq d + a$ danno $a + d = b + c$, che dice $(a, b) \sim (c, d)$. Transitiva: somma $a + d \leq b + c$ e $c + f \leq d + e$, e cancella $c + d$, per ottenere $a + f \leq b + e$. Totale: $a + d$ e $b + c$ sono confrontabili in $\mathbb{N}$.
3. Sia $x = [(a, b)]$, $y = [(c, d)]$ e $w = [(e, f)]$. L'affermazione è $(a + e) + (d + f) \leq (b + f) + (c + e)$, che è $a + d \leq b + c$ con $e + f$ aggiunto.
:::

::: solution exr:nq-minus-times-minus
1. $x \cdot 0 = x(0 + 0) = x \cdot 0 + x \cdot 0$. Aggiungi $-(x \cdot 0)$ a entrambi i membri per ottenere $0 = x \cdot 0$. Poi, $(-x)y + xy = (-x + x)y = 0 \cdot y = 0$. Un numero $v$ con $u + v = 0$ è $-u$, poiché $v = v + (u + (-u)) = (v + u) + (-u) = -u$. Quindi $(-x)y = -(xy)$. Allora $(-x)(-y) = -(x(-y)) = -(-(xy)) = xy$, usando la regola due volte e il @chk:nq-int.
2. La dimostrazione del punto 1 usa solo le regole 1 e 2, quindi vale anche per $\odot$. Ogni intero è $m$ o $-m$ con $m \in \mathbb{N}$ (@prop:int-from-pairs). Per $m, n \in \mathbb{N}$:
$$ (-m) \odot n = -(m \odot n) = -(mn) = (-m)n, \qquad (-m) \odot (-n) = m \odot n = mn = (-m)(-n) , $$
e $m \odot (-n) = m(-n)$ nello stesso modo.
3. Qualsiasi moltiplicazione su $\mathbb{Z}$ che rispetta le regole abituali ed estende il prodotto di $\mathbb{N}$ deve dare $(-1)(-1) = 1$. La regola è imposta dalla legge distributiva, e non è una convenzione.
:::

::: solution exr:nq-rat-order
1. Sia $(a, b) \sim (a', b')$ e $(c, d) \sim (c', d')$, con tutti e quattro i denominatori positivi. Supponiamo $ad \leq bc$. Moltiplica per $b'd' > 0$, e usa $ab' = a'b$ e $cd' = c'd$:
$$ a'd' \cdot bd = (ab') \, d d' \leq (cd') \, b b' = b'c' \cdot bd . $$
Poiché $bd > 0$, questo dà $a'd' \leq b'c'$. Il viceversa è analogo.
2. Sia $x = \frac{a}{b}$, $y = \frac{c}{d}$, $w = \frac{e}{f}$ con $b, d, f > 0$, e $ad \leq bc$. Allora $x + w = \frac{af + be}{bf}$ e $y + w = \frac{cf + de}{df}$, e
$$ (af + be) \, df = ad f^2 + bdef \leq bc f^2 + bdef = bf \, (cf + de) . $$
Poi, $0 \leq \frac{a}{b}$ significa $0 \cdot b \leq 1 \cdot a$, cioè $a \geq 0$. Se $a, c \geq 0$, allora $xy = \frac{ac}{bd}$ con $ac \geq 0$ e $bd > 0$.
3. Se $b > 0$, allora $\frac{a}{b} > 0$ esattamente quando $a > 0$, per il punto 2. Se $b < 0$, scrivi $\frac{a}{b} = \frac{-a}{-b}$, che è positivo esattamente quando $-a > 0$, cioè $a < 0$.
:::

::: solution exr:nq-dense
1. Da $x < y$ si ottiene $2x < x + y < 2y$, aggiungendo prima $x$ e poi $y$. Moltiplica per $\frac12 > 0$.
2. Sia $m_1$ la media di $x$ e $y$, e sia $m_{k + 1}$ la media di $x$ e $m_k$. Allora $x < \dots < m_3 < m_2 < m_1 < y$, quindi i numeri $m_k$ sono tutti diversi e stanno tra $x$ e $y$.
3. Sia $x > 0$. Il punto 1, applicata a $0 < x$, dà $0 < \frac{x}{2} < x$. Quindi $\frac{x}{2}$ è un razionale positivo più piccolo.
4. Scrivi $x = \frac{a}{b}$ con $a, b \geq 1$. Prendi $n = b$. Allora $\frac{1}{b + 1} < \frac{a}{b}$, poiché $b < a(b + 1)$.
:::

::: solution exr:nq-lean-succ-mul
```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    rw [ih, add_succ, add_succ, add_assoc, add_assoc, add_comm k m]
```

Dopo `ih` e i due usi di `add_succ`, l'obiettivo è `succ (add (add (mul m k) k) m) = succ (add (add (mul m k) m) k)`. I due usi di `add_assoc` riorganizzano entrambi i membri, e `add_comm k m` li rende uguali. Questa è la seconda regola del punto 1 della @prop:nq-mul-rules.
:::

## Suggerimenti

::: hint exr:nq-decimals-rational
1. Spostare la virgola di $l$ posti dà $10^l x = B + x$.
2. Sia $y = 10^k x - A$, dove $A$ è il numero con le cifre $a_1 \cdots a_k$. Allora $y$ si ripete dalla prima cifra, quindi $x = \frac{A + y}{10^k}$.
3. Una direzione è il punto 2, l'altra è la @prop:nq-decimal-repeats. La formula dà $0.\overline{9} = \frac{9}{9} = 1$, che è coerente con il @chk:nq-reals.
:::

::: hint exr:nq-gap-three
1. Segui la dimostrazione del @thm:no-rational-square-two. Se 3 divide $a^2$, allora 3 divide $a$: controlla i resti 0, 1 e 2.
2. $M(b) = \frac{b^2 + 3}{2b}$, con $M(b)^2 - 3 = \left(\frac{b^2 - 3}{2b}\right)^2$ e $b - M(b) = \frac{b^2 - 3}{2b}$.
3. Nel punto 2 della dimostrazione usa $p = \frac{3}{M(q)} = \frac{6q}{q^2 + 3}$, e usa il valore 3 al posto di 2.
4. $2 \mapsto \frac74 \mapsto \frac{97}{56} \mapsto \frac{18817}{10864}$, che è entro $3 \cdot 10^{-9}$ da $\sqrt3$.
:::

::: hint exr:nq-recursion-parameter
1. Sia $F \colon \mathbb{N} \to Y$ la funzione del teorema. Dimostra per induzione che la prima componente di $F(n)$ è $n$, e sia $f(n)$ la sua seconda componente. Per l'unicità, una seconda soluzione $f'$ dà la funzione $n \mapsto (n, f'(n))$, che soddisfa la stessa ricorsione di $F$.
2. $a = 1$ e $h(n, x) = s(n) \cdot x$.
3. $Y = \mathbb{N} \times \mathbb{N}$, il valore iniziale $(0, 1)$ e il passo $g(u, v) = (v, u + v)$.
:::

::: hint exr:nq-lean-add-cancel
Ecco una dimostrazione:

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  induction k with
  | zero => exact h
  | succ j ih =>
    apply ih
    exact MyNat.succ.inj h
```

Nel passo, `h` dice `succ (add m j) = succ (add n j)`, e `MyNat.succ.inj` elimina il `succ`. Il lemma è l'iniettività del successore, l'assioma 1 della @def:peano-system.
:::

::: hint exr:nq-peano-unique
1. Usa il teorema con $X = P'$, $a = z'$ e $g = s'$.
2. Iniettiva: dimostra per induzione su $n$ che $\varphi(m) = \varphi(n)$ implica $m = n$ per ogni $m$. Usa @lem:nq-zero-or-successor su $m$, e gli assiomi 1 e 2 del secondo sistema. Suriettiva: l'immagine di $\varphi$ contiene $z'$ ed è chiusa rispetto a $s'$.
3. Induzione su $n$: $\varphi(m + s(n)) = s'(\varphi(m + n)) = s'(\varphi(m) + \varphi(n)) = \varphi(m) + s'(\varphi(n)) = \varphi(m) + \varphi(s(n))$. I prodotti procedono allo stesso modo, con le somme.
:::

::: hint exr:nq-ordered-field-contains-q
1. Se $1 < 0$, aggiungi $-1$ per ottenere $0 < -1$, quindi $0 \leq (-1)(-1) = 1$, il che contraddice $1 < 0$.
2. Dimostra per induzione che $\iota(m + n) = \iota(m) + \iota(n)$, poi che $\iota(mn) = \iota(m)\iota(n)$ e $\iota(n) \geq 0$. Se $m < n$, allora $n = m + s(k)$, e $\iota(n) = \iota(m) + \iota(k) + 1 > \iota(m)$.
3. Se $a + d = b + c$, allora $\iota(a) + \iota(d) = \iota(b) + \iota(c)$, quindi $\iota(a) - \iota(b) = \iota(c) - \iota(d)$. Se $ad = bc$ con $b, d \neq 0$, allora $\iota(b), \iota(d) \neq 0$ per l'iniettività su $\mathbb{Z}$, e $\iota(a)\iota(b)^{-1} = \iota(c)\iota(d)^{-1}$.
:::
