---
title: Disuguaglianze
source: content/F4-formal-mathematics/07-automation/04-auto-inequalities.md
source_hash: "7e71b0bc"
translator: agent
reviewed_by: ""
---

Le disuguaglianze riempiono le dimostrazioni dell'analisi. La maggior parte dei loro passaggi somma ipotesi, moltiplica per un numero positivo o osserva che un quadrato non è negativo. Questa sezione presenta `linarith` per le disuguaglianze lineari e dimostra il teorema che sta dietro. Poi presenta `nlinarith`, `positivity` e `gcongr` per i passaggi non lineari.

## linarith

La tattica `linarith` dimostra un obiettivo che segue dalle ipotesi sommandole con coefficienti non negativi. Ecco un sistema senza soluzione: $x \ge 1$, $y \ge 1$ e $x + y \le 1$.

```lean
example (x y : ℝ) (h1 : 1 ≤ x) (h2 : 1 ≤ y) (h3 : x + y ≤ 1) : False := by linarith
```

I tre semipiani della @fig:auto-linarith-certificate non hanno punti in comune. La somma delle tre disuguaglianze lo mostra in una riga. Scrivile come $1 - x \le 0$, $1 - y \le 0$ e $x + y - 1 \le 0$, e somma: le variabili si cancellano e la somma è $1 \le 0$, che è falso. L'opzione `trace.linarith` mostra che `linarith` ha trovato esattamente questo. Ecco la prima e l'ultima riga della sua lunga traccia:

```text
[linarith] after preprocessing, linarith has 3 facts:
  [1 - x ≤ 0, 1 - y ≤ 0, x + y - 1 ≤ 0]
...
    [linarith] found a contradiction: [(0, 1), (1, 1), (2, 1), (3, 1)]
  [linarith] ✅️  Building final expression
    [linarith]
          -1 + (1 - x) + (1 - y) + (x + y - 1)
        should be both 0 and negative
```

Il fatto numero 0 è $-1 < 0$, che `linarith` aggiunge a ogni problema. I fatti 1, 2 e 3 sono le ipotesi, e ognuno riceve il coefficiente 1. La somma $-1 + (1 - x) + (1 - y) + (x + y - 1)$ è $0$ per `ring`, ma è anche negativa, poiché è una somma di un termine negativo e di tre termini che sono al più $0$. Così si ottiene `False`.

::: figure fig:auto-linarith-certificate {fig=f4-auto-linarith-certificate width=0.8}
I semipiani $x \ge 1$, $y \ge 1$ e $x + y \le 1$. I primi due si incontrano nel quadrante ombreggiato, che giace sopra la retta $x + y = 2$, e quindi non interseca il terzo semipiano. La somma delle tre disuguaglianze con coefficienti $1, 1, 1$ è la disuguaglianza falsa $1 \le 0$.
:::

Per dimostrare un obiettivo $t \le c$, `linarith` aggiunge la sua negazione $t > c$ alle ipotesi e cerca una contraddizione nello stesso modo. I coefficienti sono il risultato importante della ricerca.

::: definition def:auto-certificate (Certificato) {lean="none: a notion about the output of a search, used in many forms"}
Un **certificato** per un enunciato è un dato che un programma trova, dal quale si può verificare rapidamente una dimostrazione dell'enunciato, senza ricerca. Per un sistema di disuguaglianze lineari senza soluzione, un certificato è una lista di coefficienti non negativi, uno per ogni disuguaglianza. La somma delle disuguaglianze con questi coefficienti deve essere una disuguaglianza falsa tra numeri.
:::

La ricerca di un certificato può essere lunga e complicata, ma la verifica è una chiamata a `ring` e una somma di disuguaglianze. Quindi non è necessario che `linarith` sia corretto; deve esserlo solo la verifica, e il kernel fa la verifica. Mathlib chiama la ricerca un oracolo. Al pin, l'oracolo predefinito usa il metodo del simplesso, e `linarith (oracle := .fourierMotzkin)` usa il metodo qui sotto.

## Il lemma di Farkas

Perché esiste un certificato ogni volta che il sistema non ha soluzione? Per le disuguaglianze lineari su un campo ordinato, come `ℚ` o `ℝ`, questo è un teorema. Scrivi ogni disuguaglianza come $a \cdot x \le b$ oppure $a \cdot x < b$, dove $a \in K^n$, $b \in K$ e $a \cdot x$ è la somma dei $a_j x_j$.

::: theorem thm:auto-farkas (Farkas)
Sia $K$ un campo ordinato e siano $a_i \cdot x \le b_i$ per $i \in I$ e $a_i \cdot x < b_i$ per $i \in J$ un sistema finito di disuguaglianze lineari in $x \in K^n$. Il sistema non ha soluzione se e solo se esistono $\lambda_i \ge 0$ per $i \in I \cup J$ con $\sum_i \lambda_i a_i = 0$ e oppure $\sum_i \lambda_i b_i < 0$, oppure $\sum_i \lambda_i b_i = 0$ e $\lambda_i > 0$ per qualche $i \in J$.
:::

I coefficienti $\lambda_i$ sono il certificato: la combinazione dà $0 \le c$ con $c < 0$, oppure $0 < 0$. Il nome del **lemma di Farkas** deriva da Julius Farkas, che ne dimostrò una forma nel 1902 [@farkas1902]. La dimostrazione qui sotto usa l'eliminazione di una variabile alla volta, che Fourier descrisse nel 1826 [@fourier1826] e Motzkin studiò di nuovo nel 1936 [@motzkin1936].

L'eliminazione di $x_n$ funziona così. Ogni disuguaglianza con coefficiente positivo di $x_n$ dà un limite superiore per $x_n$, e ogni disuguaglianza con coefficiente negativo dà un limite inferiore. Per ogni coppia di un limite superiore e uno inferiore, moltiplica le due disuguaglianze per numeri positivi in modo che i coefficienti di $x_n$ diventino opposti, e somma. La nuova disuguaglianza non contiene $x_n$. Essa dice che il limite inferiore è al più il limite superiore. Mantieni anche le disuguaglianze che non contengono $x_n$. La @fig:auto-fourier-motzkin mostra il passaggio per $n = 2$: il nuovo sistema descrive l'ombra del vecchio insieme sull'asse di $x_1$.

::: figure fig:auto-fourier-motzkin {fig=f4-auto-fourier-motzkin width=1.0}
L'eliminazione di $y$ da quattro disuguaglianze. A sinistra: l'insieme delle soluzioni nel piano, con due limiti superiori su $y$ (in colore) e due limiti inferiori. A destra: ogni coppia formata da un limite superiore e uno inferiore dà una disuguaglianza senza $y$, e queste quattro descrivono la proiezione dell'insieme sull'asse $x$.
:::

::: proof
Se i coefficienti esistono, non c'è soluzione: per una soluzione $x$, moltiplica ogni disuguaglianza per $\lambda_i \ge 0$ e somma. Il membro sinistro è $(\sum_i \lambda_i a_i) \cdot x = 0$, quindi $0 \le \sum_i \lambda_i b_i$, e $0 < \sum_i \lambda_i b_i$ quando qualche $\lambda_i > 0$ appartiene a una disuguaglianza stretta. Entrambi i casi contraddicono la scelta dei $\lambda_i$.

Per il viceversa usiamo l'induzione su $n$, e dimostriamo un po' di più. Ogni disuguaglianza dei sistemi qui sotto è una combinazione a coefficienti non negativi delle disuguaglianze del primo sistema. La combinazione è stretta esattamente quando una disuguaglianza stretta vi compare con un coefficiente positivo.

Se $n = 0$, ogni disuguaglianza è della forma $0 \le b_i$ oppure $0 < b_i$. Il sistema non ha soluzione, quindi una di esse è falsa: $b_i < 0$, oppure $i \in J$ e $b_i \le 0$. Prendi $\lambda_i = 1$ e tutti gli altri coefficienti uguali a $0$.

Sia $n \ge 1$. Dividi il sistema nell'insieme $P$ delle disuguaglianze con $a_{i,n} > 0$, nell'insieme $N$ con $a_{i,n} < 0$ e nell'insieme $Z$ con $a_{i,n} = 0$. Per $p \in P$ e $q \in N$, la disuguaglianza data da $(-a_{q,n})$ volte $p$ più $a_{p,n}$ volte $q$ ha coefficiente $0$ in $x_n$; essa è stretta quando $p$ o $q$ è stretta. Sia $S'$ il sistema di queste disuguaglianze per tutte le coppie, insieme a $Z$. Ha solo le variabili $x_1, \dots, x_{n-1}$.

Mostriamo che $S'$ non ha soluzione. Supponi che $y = (x_1, \dots, x_{n-1})$ soddisfi $S'$. Ogni $p \in P$ dà un limite superiore $x_n \le u_p$ oppure $x_n < u_p$, dove $u_p$ è calcolato da $y$. Ogni $q \in N$ dà un limite inferiore $\ell_q \le x_n$ oppure $\ell_q < x_n$. La disuguaglianza di $S'$ per la coppia $(p, q)$ dice che $\ell_q \le u_p$, e $\ell_q < u_p$ quando $p$ o $q$ è stretta. Se $P$ e $N$ sono entrambi non vuoti, sia $\ell$ il più grande dei $\ell_q$ e $u$ il più piccolo dei $u_p$. Allora $\ell \le u$. Se $\ell < u$, prendi $x_n = (\ell + u)/2$, che esiste poiché $K$ è un campo. Se $\ell = u$, nessun limite che raggiunge questo valore è stretto, e $x_n = \ell$ funziona. Se $N$ è vuoto, prendi $x_n = u - 1$, e se $P$ è vuoto, prendi $x_n = \ell + 1$ (oppure $0$, se entrambi sono vuoti). In ogni caso $(y, x_n)$ soddisfa il primo sistema, una contraddizione.

Per induzione, $S'$ ha coefficienti $\mu_k \ge 0$ con la proprietà del teorema. Ogni disuguaglianza $k$ di $S'$ è una combinazione del primo sistema con coefficienti $c_{k,i} \ge 0$. Sia $\lambda_i = \sum_k \mu_k c_{k,i} \ge 0$. La combinazione con i $\lambda_i$ è la combinazione di $S'$ con i $\mu_k$. I suoi coefficienti in $x_1, \dots, x_{n-1}$ sono $0$ per la scelta dei $\mu_k$, e quello in $x_n$ è $0$ poiché ogni disuguaglianza di $S'$ lì ha coefficiente $0$. Il suo membro destro è lo stesso. Se è $0$, qualche disuguaglianza stretta $k$ di $S'$ ha $\mu_k > 0$, e quella disuguaglianza ha un coefficiente positivo in qualche disuguaglianza stretta $i$ del primo sistema, quindi $\lambda_i > 0$.
:::

La dimostrazione è un algoritmo, e mostra anche perché `linarith` è completo sui campi ordinati: se le ipotesi e l'obiettivo negato non hanno soluzione comune, esiste un certificato e l'oracolo ne trova uno. Su `ℤ` e `ℕ` questo non vale. Il sistema $0 < 2x$ e $2x < 2$ ha la soluzione razionale $x = 1/2$ ma nessuna soluzione intera, quindi `linarith` non riesce su di esso. `omega` della Sezione 7.2 ci riesce.

::: algorithm alg:auto-fourier-motzkin (Eliminazione di Fourier e Motzkin, con un certificato)
1. Date $m$ disuguaglianze in $n$ variabili; assegna alla disuguaglianza $i$ il vettore dei coefficienti $e_i$
2. Per $j \leftarrow 1$ a $n$
3. | dividi le disuguaglianze secondo il segno del coefficiente di $x_j$ in $P$, $N$ e $Z$
4. | sostituisci il sistema con $Z$ e, per ogni $p \in P$ e $q \in N$, la somma $(-a_{q,j})\,p + a_{p,j}\,q$, con la stessa somma dei vettori dei coefficienti
5. Per ogni disuguaglianza della forma $0 \le b$ con $b < 0$, oppure $0 < b$ con $b \le 0$
6. | restituisci il suo vettore dei coefficienti: il sistema non ha soluzione
7. Restituisci «esiste una soluzione»
:::

Il programma `examples/F4/fm` implementa questo sui razionali esatti `big.Rat`, insieme alla scelta di $x_n$ della dimostrazione, che dà una soluzione quando ce n'è una. La sua funzione `Check` verifica un certificato e non si fida del codice che l'ha trovato:

```go file=examples/F4/fm/fm.go region=check
// Check tests a certificate without trusting the code that found it: the
// multipliers are nonnegative, the combination of the left sides is zero,
// and the combination of the right sides is negative, or zero with a
// strict inequality in the combination.
func Check(sys []Ineq, n int, cert []*big.Rat) bool {
    if len(cert) != len(sys) {
        return false
    }
    sum := make([]*big.Rat, n)
    for k := range sum {
        sum[k] = rat(0)
    }
    b, strict := rat(0), false
    for i, q := range sys {
        if cert[i].Sign() < 0 {
            return false
        }
        for k := range n {
            sum[k].Add(sum[k], new(big.Rat).Mul(cert[i], q.A[k]))
        }
        b.Add(b, new(big.Rat).Mul(cert[i], q.B))
        strict = strict || q.Strict && cert[i].Sign() > 0
    }
    for k := range n {
        if sum[k].Sign() != 0 {
            return false
        }
    }
    return b.Sign() < 0 || b.Sign() == 0 && strict
}
```

Sul sistema della @fig:auto-linarith-certificate il programma restituisce i coefficienti $(1, 1, 1)$, come `linarith`. Con $x + y \le 3$ al posto di $x + y \le 1$, restituisce la soluzione $(5/4, 3/2)$. Il test esegue 2000 sistemi casuali con fino a tre variabili e cinque disuguaglianze; 510 non hanno soluzione, e ogni risposta ha superato `Check`.

L'eliminazione ha un costo. Con $m/2$ limiti superiori e $m/2$ limiti inferiori, un passaggio dà $m^2/4$ disuguaglianze, e il passaggio successivo eleva di nuovo al quadrato il loro numero. In un test con tre variabili, 16 disuguaglianze sono diventate 64, poi 477, poi 40 901. Questa crescita è il motivo per cui Mathlib usa di norma il metodo del simplesso, che è il metodo della programmazione lineare.

## nlinarith

Molte disuguaglianze richiedono un prodotto di ipotesi. Da $0 \le a \le b$ segue $a^2 \le b^2$, ma `linarith` vede $a^2$ e $b^2$ come atomi e non riesce:

```text
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by linarith
error: linarith failed to find a contradiction
a b : ℝ
ha : 0 ≤ a
hab : a ≤ b
a✝ : b ^ 2 < a ^ 2
⊢ False
failed
```

La tattica `nlinarith` moltiplica prima le ipotesi a coppie e aggiunge i prodotti alla lista. Qui $(b - a) \cdot a \ge 0$ e $(b - a)(b - a) \ge 0$ danno, insieme all'obiettivo negato, un certificato lineare negli atomi $a^2$, $ab$ e $b^2$. Spesso devi dare il prodotto giusto come suggerimento:

```lean
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by nlinarith
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by nlinarith [sq_nonneg (a - b)]
```

Senza il suggerimento `sq_nonneg (a - b)`, il secondo obiettivo non riesce, poiché non ci sono ipotesi da moltiplicare. Con esso, l'obiettivo è lineare negli atomi: $(a - b)^2 \ge 0$ è $a^2 - 2ab + b^2 \ge 0$.

## positivity

La tattica `positivity` dimostra obiettivi della forma `0 < e`, `0 ≤ e` ed `e ≠ 0`. Percorre l'albero sintattico di $e$ dalle foglie verso l'alto, come nella @fig:auto-positivity-tree, e assegna a ogni nodo un segno a partire dai segni dei suoi figli. Per esempio, un quadrato è $\ge 0$, un esponenziale è $> 0$, una somma di un termine positivo e uno non negativo è $> 0$, e così via.

::: figure fig:auto-positivity-tree {fig=f4-auto-positivity-tree width=0.9}
L'albero di $x^2 + |x| + e^y + 1$, con il segno che `positivity` assegna a ogni nodo. Le foglie sono una variabile (nessun segno) e la costante $1 > 0$. Il quadrato, il valore assoluto e l'esponenziale ricevono un segno dalla loro forma. Ogni somma prende il segno più forte tra i suoi addendi quando l'altro addendo è $\ge 0$.
:::

```lean
example (x y : ℝ) : 0 < x ^ 2 + |x| + Real.exp y + 1 := by positivity
example (x : ℝ) (hx : 0 < x) : 0 < x ^ 2 + x / 3 + Real.sqrt x := by positivity
```

Una variabile riceve un segno solo da un'ipotesi come `hx`. `positivity` non fa aritmetica: su `0 < x - 1 + 2` non riesce, poiché `x - 1` non ha segno. (Qui l'obiettivo è falso per $x = -2$, ma `positivity` non riesce nemmeno su obiettivi veri di questo tipo, come `0 < x - 1 + 2` con l'ipotesi `0 < x`.) Su `0 < x ^ 2` non riesce con il messaggio onesto `failed to prove strict positivity, but it would be possible to prove nonnegativity if desired`. Con l'ipotesi `x ≠ 0` riesce.

## gcongr

Per confrontare due espressioni della stessa forma, confronta le parti in cui differiscono. La tattica `gcongr` fa questo: accoppia i due membri e lascia come obiettivi i confronti delle parti che differiscono, più le condizioni laterali come il segno di un fattore. Chiude questi obiettivi con le ipotesi quando può.

```lean
example (a b c : ℝ) (h : a ≤ b) (hc : 0 ≤ c) : a * c ≤ b * c := by gcongr
example (a b : ℝ) (h : a ≤ b) : Real.exp a + 1 ≤ Real.exp b + 1 := by gcongr
example (x : ℝ) (hx : 0 < x) (h1 : x < 1) : x ^ 2 < 1 := by
  calc x ^ 2 < 1 ^ 2 := by gcongr
    _ = 1 := one_pow 2
```

Senza `hc`, il primo esempio lascia l'obiettivo `0 ≤ c`, che `gcongr` non può dimostrare. Questo è corretto, poiché $a \le b$ non dà $ac \le bc$ per $c$ negativo. La tattica `bound` combina `gcongr`, `positivity` e una ricerca con `aesop` della Sezione 7.5; dimostra, per esempio, $x^n \le y^n$ da $0 \le x \le y$.

::: check chk:auto-inequalities
1. Trova a mano un certificato per $x \le 2$, $y \le 3$, $x + y \ge 6$.
2. Su `ℝ`, `linarith` dimostra `x ≤ 8 / 7` da $x + 2y \le 4$ e $3x - y \le 2$, ma non `x ≤ 1`. Perché per `x ≤ 1` non può esistere alcun certificato? Da' il punto che lo mostra.
3. Perché `positivity` non riesce su `0 < x ^ 2` ma riesce su `0 < x ^ 2 + 1`?
:::
