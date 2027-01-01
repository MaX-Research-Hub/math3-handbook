---
title: Regole composte e la formula di Eulero-Maclaurin
source: content/C1-numerical-analysis/06-quadrature/04-qdr-euler-maclaurin.md
source_hash: "c6a48cf3"
translator: agent
reviewed_by: ""
---

La regola dei trapezi composta $T_n$ di N1 ha errore $c_1 h^{2} + O(h^{4})$ (@prop:num-trapezoid-expansion), e il metodo di Romberg supponeva che l'errore avesse la forma $c_1 h^{2} + c_2 h^{4} + c_3 h^{6} + \cdots$. Il Capitolo 5 ha trovato il caso opposto: per una funzione analitica periodica su un periodo completo, l'errore della stessa regola decresce geometricamente (@prop:tgi-trapezoid-periodic). Entrambi i fatti derivano da un'unica formula, trovata da L. Euler e C. Maclaurin negli anni Trenta e Quaranta del Settecento. Richiede una famiglia di polinomi.

## Polinomi di Bernoulli

::: definition def:qdr-bernoulli (Polinomi e numeri di Bernoulli)
I **polinomi di Bernoulli** $B_0, B_1, B_2, \dots$ sono definiti da $B_0(x) = 1$ e, per $k \ge 1$,
$$ B_k'(x) = k \, B_{k - 1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$
I **numeri di Bernoulli** sono $B_k = B_k(0)$.
:::

::: lean def:qdr-bernoulli
:::

La prima condizione determina $B_k$ a meno di una costante, e la seconda fissa la costante. Partendo da $B_0 = 1$:
$$ B_1(x) = x - \tfrac{1}{2} , \quad B_2(x) = x^{2} - x + \tfrac{1}{6} , \quad B_3(x) = x^{3} - \tfrac{3}{2} x^{2} + \tfrac{1}{2} x , \quad B_4(x) = x^{4} - 2x^{3} + x^{2} - \tfrac{1}{30} . $$
La @fig:qdr-bernoulli li disegna. Di seguito si usano tre proprietà.

1. $B_k(1) = B_k(0)$ per $k \ge 2$, poiché $B_k(1) - B_k(0) = \int_0^1 B_k' = k \int_0^1 B_{k - 1} = 0$.
2. $B_k(1 - x) = (-1)^{k} B_k(x)$. I polinomi $(-1)^{k} B_k(1 - x)$ soddisfano le due condizioni della definizione, quindi sono i $B_k$.
3. $B_{2k + 1} = 0$ per $k \ge 1$. Per la proprietà 2 con $x = 0$, $B_{2k + 1}(1) = -B_{2k + 1}(0)$, e per la proprietà 1 i due valori sono uguali.

Per induzione dalla definizione, $B_k(x) = \sum_{j = 0}^{k} \binom{k}{j} B_j \, x^{k - j}$. Con la proprietà 1 in $x = 1$ si ottiene la ricorrenza
$$ \sum_{j = 0}^{k} \binom{k + 1}{j} B_j = 0 , \qquad k \ge 1 , $$ {#eq:qdr-bernoulli-recurrence}
che calcola $B_1 = -\frac{1}{2}, B_2 = \frac{1}{6}, B_4 = -\frac{1}{30}, B_6 = \frac{1}{42}, B_8 = -\frac{1}{30}, B_{10} = \frac{5}{66}, B_{12} = -\frac{691}{2730}$. La funzione Go la esegue con frazioni esatte:

```go file=examples/C1/quad/quad.go region=euler-maclaurin
B := make([]*big.Rat, m+1)
B[0] = big.NewRat(1, 1)
for k := 1; k <= m; k++ {
    s := new(big.Rat)
    for j := 0; j < k; j++ {
        c := new(big.Rat).SetInt(new(big.Int).Binomial(int64(k+1), int64(j)))
        s.Add(s, c.Mul(c, B[j]))
    }
    B[k] = s.Quo(s.Neg(s), big.NewRat(int64(k+1), 1)) // C(k+1, k) = k + 1
}
return B
```

::: figure fig:qdr-bernoulli {fig=c1-qdr-bernoulli width=0.85}
I polinomi di Bernoulli da $B_1$ a $B_4$ su $[0, 1]$. $B_1$ e $B_3$ (linee tratteggiate) sono dispari rispetto a $x = \frac{1}{2}$, mentre $B_2$ e $B_4$ (in colore) sono pari, come afferma la proprietà 2. Ciascuno ha integrale 0 su $[0, 1]$. Quelli di indice pari assumono lo stesso valore $B_{2k}$ a entrambi gli estremi, e $B_3$ vale 0 a entrambi gli estremi.
:::

## La formula

::: theorem thm:qdr-euler-maclaurin (Formula di Eulero-Maclaurin) {lean="none: Mathlib has the Bernoulli polynomials, but not the Euler-Maclaurin formula"}
Sia $f \in C^{2m}[a, b]$ con $m \ge 1$, sia $h = (b - a)/n$ e sia $\tilde{B}_{2m}$ la funzione di periodo 1 che coincide con $B_{2m}$ su $[0, 1)$. Allora
$$ T_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R_m , $$ {#eq:qdr-euler-maclaurin}
con
$$ R_m = -\frac{h^{2m}}{(2m)!} \int_a^b \tilde{B}_{2m}\Bigl( \frac{x - a}{h} \Bigr) f^{(2m)}(x) \, dx , \qquad \lvert R_m \rvert \le C_m \, (b - a) \, h^{2m} \max_{[a, b]} \lvert f^{(2m)} \rvert , $$
dove $C_m = \max_{[0, 1]} \lvert B_{2m} \rvert/(2m)!$.
:::

::: proof
Sia dapprima $g \in C^{2m}[0, 1]$, $n = 1$ e $h = 1$. Poiché $B_1' = 1$ e $B_1(1) = -B_1(0) = \frac{1}{2}$, l'integrazione per parti dà
$$ \int_0^1 g = \int_0^1 B_1' g = \frac{g(0) + g(1)}{2} - \int_0^1 B_1 g' . $$
Quindi l'errore della regola dei trapezi è $\int_0^1 B_1 g'$. Integra ancora per parti, con $B_1 = B_2'/2$, poi con $B_2/2 = B_3'/3!$, e così via. Ogni passo ha la forma
$$ \int_0^1 \frac{B_{j}}{j!} g^{(j)} = \Bigl[ \frac{B_{j + 1}}{(j + 1)!} g^{(j)} \Bigr]_0^1 - \int_0^1 \frac{B_{j + 1}}{(j + 1)!} g^{(j + 1)} . $$
Per la proprietà 1 il termine tra parentesi quadre vale $\frac{B_{j + 1}}{(j + 1)!} (g^{(j)}(1) - g^{(j)}(0))$, e per la proprietà 3 si annulla quando $j + 1$ è dispari. I segni dei passi si alternano, quindi i termini tra parentesi quadre che restano, quelli con $j + 1$ pari, compaiono tutti con segno $+$. Dopo $2m - 1$ passi,
$$ \frac{g(0) + g(1)}{2} - \int_0^1 g = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( g^{(2k - 1)}(1) - g^{(2k - 1)}(0) \bigr) - \int_0^1 \frac{B_{2m}}{(2m)!} g^{(2m)} . $$
Ora prendi il pannello $[x_i, x_i + h]$ e $g(s) = f(x_i + sh)$, cosicché $g^{(j)}(s) = h^{j} f^{(j)}(x_i + sh)$. Moltiplica l'identità per $h$. Il primo membro diventa l'errore della regola dei trapezi sul pannello, i termini tra parentesi quadre diventano $\frac{B_{2k}}{(2k)!} h^{2k} (f^{(2k - 1)}(x_{i + 1}) - f^{(2k - 1)}(x_i))$ e l'ultimo integrale diventa $\frac{h^{2m}}{(2m)!} \int_{x_i}^{x_{i + 1}} \tilde{B}_{2m}((x - a)/h) f^{(2m)}(x) \, dx$. Somma sugli $n$ pannelli. I termini tra parentesi quadre si cancellano a catena e restano solo i valori in $b$ e $a$, e gli integrali si uniscono in $R_m$. La stima di $R_m$ segue da $\lvert \tilde{B}_{2m} \rvert \le (2m)! \, C_m$.
:::

L'identità dell'@eq:qdr-euler-maclaurin è la **formula di Eulero-Maclaurin**. Per $m = 1$ il primo termine è $\frac{B_2}{2} h^{2} (f'(b) - f'(a)) = \frac{h^{2}}{12} (f'(b) - f'(a))$, il termine della @prop:num-trapezoid-expansion. I successivi sono $-\frac{h^{4}}{720} (f'''(b) - f'''(a))$ e $\frac{h^{6}}{30240} (f^{(5)}(b) - f^{(5)}(a))$.

## Tre conseguenze

*Metodo di Romberg.* L'@eq:qdr-euler-maclaurin mostra che $T_n(f) = I + c_1 h^{2} + c_2 h^{4} + \dots + c_{m - 1} h^{2m - 2} + O(h^{2m})$ con costanti $c_k$ che non dipendono da $h$. Questa è l'ipotesi alla base dell'@alg:romberg: la colonna $j$ della tabella elimina il termine $c_j h^{2j}$. La @fig:qdr-romberg mostra il risultato per $\int_0^1 e^{x} \, dx$. Ciascuna colonna decresce più in fretta della precedente, e l'ultimo elemento in basso a destra raggiunge $2.2 \cdot 10^{-16}$ con 33 valori di $f$.

::: figure fig:qdr-romberg {fig=c1-qdr-romberg width=0.95}
Gli errori della tabella di Romberg $R(k, j)$ per $\int_0^1 e^{x} \, dx$ in funzione della riga $k$, che usa $2^{k} + 1$ valori di $f$. La colonna $j = 0$ è la regola dei trapezi, con errore che decresce di un fattore 4 per riga; la colonna $j = 1$ (in colore) è la regola di Simpson, che decresce di un fattore 16 per riga. La colonna $j$ decresce di un fattore $4^{j + 1}$ per riga finché non raggiunge il livello dell'errore di arrotondamento. Il breve segmento in basso è la colonna 5.
:::

*Correzioni agli estremi.* Se le derivate dispari agli estremi sono note, si possono sottrarre i termini. Per $\int_0^1 e^{x}$ con $n = 8$, gli errori di $T_8$ meno i primi $m$ termini sono $2.2 \cdot 10^{-3}$, $5.8 \cdot 10^{-7}$, $2.2 \cdot 10^{-10}$ e $8.5 \cdot 10^{-14}$ per $m = 0, 1, 2, 3$. La funzione Go `TrapezoidCorrected` lo fa. Sostituendo le derivate con differenze di valori vicino agli estremi si ottengono le regole classiche di Gregory.

*Funzioni periodiche.* Se $f$ è regolare e periodica di periodo $b - a$, tutti i termini agli estremi si annullano e $\lvert T_n(f) - I \rvert \le C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$ per ogni $m$. L'errore decresce più in fretta di qualsiasi potenza di $h$. Per $f$ analitica, il Capitolo 5 ha migliorato questo risultato: il decadimento è geometrico. La @fig:qdr-trapezoid-periodic confronta $f(x) = e^{\cos x}$ sull'intero periodo $[0, 2\pi]$ e su $[0, \frac{\pi}{2}]$. Sull'intero periodo $n = 16$ dà $4.4 \cdot 10^{-15}$. Sul quarto di periodo $f'(\frac{\pi}{2}) = -1 \ne f'(0) = 0$, il primo termine dell'@eq:qdr-euler-maclaurin è presente, e $n^{2}$ volte l'errore tende a $\frac{1}{12} (\frac{\pi}{2})^{2} = 0.2056$.

::: figure fig:qdr-trapezoid-periodic {fig=c1-qdr-trapezoid-periodic width=0.95}
L'errore della regola dei trapezi $T_n$ per $\int e^{\cos x} \, dx$ in funzione di $n$. Sull'intero periodo $[0, 2\pi]$ (in colore) l'errore decresce geometricamente e raggiunge il livello dell'arrotondamento a $n = 14$. Su $[0, \frac{\pi}{2}]$ (in nero) i termini agli estremi non si cancellano e l'errore decresce solo come $n^{-2}$, da $1.3 \cdot 10^{-2}$ a $n = 4$ a $5.0 \cdot 10^{-5}$ a $n = 64$.
:::

La serie in generale non converge per $m \to \infty$, poiché $B_{2k}/(2k)!$ si comporta come $\pm 2/(2\pi)^{2k}$ e $B_{2k}$ cresce più in fretta di qualsiasi potenza. La formula si usa con un $m$ fissato e piccolo.

Un caso contrario: per $f(x) = \sqrt{x}$ su $[0, 1]$ la derivata è illimitata in 0, il teorema non si applica nemmeno con $m = 1$, e non esiste uno sviluppo in potenze di $h^{2}$. Gli errori di $T_n$ decrescono come $h^{3/2}$, da $-2.3 \cdot 10^{-2}$ a $n = 4$ a $-5.0 \cdot 10^{-5}$ a $n = 256$. Il metodo di Romberg suppone qui una legge errata e guadagna poco.

::: pitfall pit:qdr-periodic-full-period
La convergenza rapida per le funzioni periodiche richiede che l'intervallo sia un numero intero di periodi. La stessa funzione periodica e regolare, su una frazione di periodo, dà solo la velocità $h^{2}$ di una funzione qualsiasi, come mostrano i punti neri della @fig:qdr-trapezoid-periodic.
:::

::: check chk:qdr-euler-maclaurin
1. Trova $B_3$ da $B_2$ con le due condizioni della @def:qdr-bernoulli.
2. Verifica l'@eq:qdr-euler-maclaurin con $m = 1$ per $f(x) = x^{2}$ su $[0, 1]$ e $n = 1$, dove $R_1 = 0$.
3. Spiega perché la regola dei trapezi con $n$ punti integra esattamente $\cos kx$ su $[0, 2\pi]$ se e solo se $k$ non è un multiplo di $n$.
:::
