---
title: Esercizi
source: content/G7-algebraic-varieties/10-grassmannians/exercises.md
source_hash: "2aab75b3"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso di qualsiasi caratteristica, a meno che l'esercizio non dica altrimenti.

::: exercise exr:grsm-two-lines {level=1}
Trova le coordinate di Plücker della retta $x_0 = x_2$, $x_1 + x_3 = 0$ e della retta $x_0 = 0$, $x_1 + x_2 + x_3 = 0$ in $\mathbb{P}^3$. Decidi con la forma $B$ se le due rette si incontrano.
:::

::: exercise exr:grsm-dimension {level=1}
Quali sono la dimensione di $\mathrm{Gr}(3, 7)$ e il numero delle sue coordinate di Plücker? Per quali altri valori di $r$ la $\mathrm{Gr}(r, 7)$ ha la stessa dimensione?
:::

::: exercise exr:grsm-point-plane {level=1}
Sia $a = [1 : 0 : 2 : 0]$. Trova tre equazioni lineari nei $p_{ij}$ per il piano $\Pi_a$ in $\mathbb{P}^5$, e verifica che $Q$ vale $0$ su di esso. Quale sottoinsieme di $\Pi_a$ corrisponde alle rette per $a$ nel piano $x_1 = 0$?
:::

::: exercise exr:grsm-f7 {level=1}
Calcola il numero delle rette di $\mathbb{P}^3$ su $\mathbb{F}_7$ con le celle di Schubert. Ricalcolalo contando le coppie di un punto e di una retta per quel punto.
:::

::: exercise exr:grsm-dual {level=2}
Sia $0 < r < n$. Per $W \in \mathrm{Gr}(r, n)$ sia $W^\perp$ lo spazio dei vettori $y \in k^n$ con $\sum_j x_jy_j = 0$ per ogni $x \in W$. Dimostra che $W \mapsto W^\perp$ è un isomorfismo di varietà $\mathrm{Gr}(r, n) \to \mathrm{Gr}(n - r, n)$. Che cosa fa con i piani $\Pi_a$ e $\Pi_h$ per $r = 2$ e $n = 4$?
:::

::: exercise exr:grsm-cone {level=2}
Sia $L$ una retta in $\mathbb{P}^3$ con coordinate di Plücker $p$, e sia $Y \subset \mathrm{Gr}(2, 4)$ l'insieme delle rette che incontrano $L$ o coincidono con $L$. Dimostra che $Y$ è irriducibile di dimensione $3$ e che il punto $p$ è il suo unico punto singolare.
:::

::: exercise exr:grsm-incidence {level=2}
Dimostra la parte 2 della @prop:grsm-incidence.
:::

::: exercise exr:grsm-quadric-line {level=2}
Sia $F \ne 0$ una forma di grado $2$ in $x_0, \dots, x_3$. Dimostra senza un conto di dimensioni che $V(F) \subset \mathbb{P}^3$ contiene una retta. Parti da un punto $[p]$ di $V(F)$, e usa $\beta(x, y) = F(x + y) - F(x) - F(y)$.
:::

::: exercise exr:grsm-full-flags {level=2}
Sia $n \ge 2$, e sia $\mathrm{Fl}_n = \mathrm{Fl}(1, 2, \dots, n - 1; n)$ la varietà delle bandiere complete in $k^n$.

1. Dimostra che $\mathrm{Fl}_n$ è irriducibile di dimensione $n(n - 1)/2$.
2. Dimostra che $\mathbb{F}_q^n$ ha $\prod_{j = 1}^n (q^j - 1)/(q - 1)$ bandiere complete.
:::

::: exercise exr:grsm-ideal {level=3}
1. Dimostra che la forma $Q$ è irriducibile in $R = k[p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}]$, e che $I(\mathrm{Gr}(2, 4)) = (Q)$.
2. Siano $u_0, \dots, u_3, v_0, \dots, v_3$ variabili, e sia $\varphi : R \to k[u_0, \dots, v_3]$ l'omomorfismo con $\varphi(p_{ij}) = u_iv_j - u_jv_i$. Dimostra che $\ker \varphi = (Q)$. Quindi ogni relazione polinomiale tra i sei minori segue dalla relazione di Plücker.
3. Trova la dimensione dello spazio delle forme di grado $d$ in $R$ modulo quelle che valgono $0$ su $\mathrm{Gr}(2, 4)$.
:::

::: exercise exr:grsm-quadric-conics {level=3}
Sia $X = V(F) \subset \mathbb{P}^3$ con una forma liscia $F$ di grado $2$.

1. Dimostra che in coordinate opportune $(u, v)$ l'equazione di $X$ è $u_0v_1 = u_1v_0$. La caratteristica può essere $2$.
2. Dimostra che $\mathcal{L}(X)$ è l'unione di due coniche disgiunte, ognuna nel proprio piano di $\mathbb{P}^5$.
:::

::: exercise exr:grsm-chow {level=3}
Sia $C \subset \mathbb{P}^3$ una curva chiusa irriducibile, e sia $Z \subset \mathrm{Gr}(2, 4)$ l'insieme delle rette che incontrano $C$. Sia $R$ l'anello dell'@exr:grsm-ideal.

1. Dimostra che $Z$ è l'insieme degli zeri su $\mathrm{Gr}(2, 4)$ di una forma $G \in R$, e che ogni forma in $R$ che vale $0$ su $Z$ è un multiplo di $G$ modulo $Q$.
2. Sia $e$ il grado di $G$. Dimostra che ogni piano $h$ in un aperto non vuoto di piani incontra $C$ in esattamente $e$ punti. Per questo, confronta $G$ su un fascio generale $(a, h)$ con i punti di $C \cap h$.
:::

::: exercise exr:grsm-f2-cubic {level=3}
Trova una forma $F$ di grado $3$ in quattro variabili su $\mathbb{F}_2$ tale che $V(F)$ sia una superficie liscia sulla chiusura algebrica, ma non contenga nessuna retta generata da due punti su $\mathbb{F}_2$. Parti da una forma di grado $3$ in $x, y, z$ che non ha zeri in $\mathbb{P}^2(\mathbb{F}_2)$.
:::

::: exercise exr:grsm-closure {level=3}
Dimostra la parte 2 della @prop:grsm-closure: in $\mathrm{Gr}(2, 4)$ la chiusura $X_I$ della cella $C_I$ è l'unione delle celle $C_J$ con $J \ge I$.
:::

::: exercise exr:grsm-catalan {level=4 source=kleimanlaksov1972}
Sia $\operatorname{char} k = 0$ e $n \ge 2$. Per $n - 1 \ge a \ge b \ge 0$ sia $\sigma_{a, b}$ la classe delle rette $L$ in $\mathbb{P}^n$ che incontrano $A$ e stanno in $B$. Qui $A \subset B$ sono sottospazi lineari di $\mathbb{P}^n$ con $\dim A = n - 1 - a$ e $\dim B = n - b$. Usa il @thm:grsm-schubert.

1. Dimostra che queste sono le classi di tutte le varietà di Schubert di $\mathrm{Gr}(2, n + 1)$, e che la codimensione è $a + b$.
2. Dimostra la regola $\sigma_{1, 0} \, \sigma_{a, b} = \sigma_{a + 1, b} + \sigma_{a, b + 1}$, dove un simbolo vale $0$ se i suoi indici non soddisfano $n - 1 \ge a \ge b \ge 0$.
3. Dimostra che il numero delle rette che incontrano $2(n - 1)$ sottospazi lineari generali di codimensione $2$ in $\mathbb{P}^n$ è il numero di Catalan $\frac{1}{n} \binom{2n - 2}{n - 1}$. Quali sono i numeri per $n = 3$ e $n = 4$?
:::

::: exercise exr:grsm-quintic {level=4 source=eisenbudharris2016}
Sia $\operatorname{char} k = 0$, $n \ge 3$ e $d = 2n - 3$. Nell'anello del @thm:grsm-schubert per $\mathrm{Gr}(2, n + 1)$, poni $s = \sigma_{1, 0}$ e $p = \sigma_{1, 1}$ come nell'@exr:grsm-catalan. Prendi dalla teoria, senza dimostrazione, questo fatto. Il numero delle rette in un'ipersuperficie generale di grado $d$ in $\mathbb{P}^n$ è il coefficiente della classe di un punto in
$$ \prod_{i = 0}^d \big( (d - i)\alpha + i\beta \big) , $$
dove questo polinomio simmetrico in $\alpha$ e $\beta$ è scritto come polinomio in $s = \alpha + \beta$ e $p = \alpha\beta$.

1. Dimostra che il prodotto ha tanti fattori quanta è la dimensione di $\mathrm{Gr}(2, n + 1)$.
2. Dimostra che la moltiplicazione per $p$ significa «sta in un iperpiano». Cioè, il coefficiente della classe di un punto in $p \cdot f(s, p)$ per $\mathbb{P}^n$ è uguale a quello in $f(s, p)$ per $\mathbb{P}^{n - 1}$, se $f$ ha il grado giusto.
3. Trova il numero delle rette in una superficie cubica generale in $\mathbb{P}^3$.
4. Trova il numero delle rette in un'ipersuperficie generale di grado $5$ in $\mathbb{P}^4$.
:::

::: exercise exr:grsm-random {level=2 compute=true}
1. Scegli diverse volte quattro rette casuali di $\mathbb{P}^3$ su $\mathbb{F}_p$, per $p = 2, 3, 11, 101$. Usa l'@alg:grsm-transversals per trovare le proporzioni dei casi con nessuna, una, due e infinite trasversali comuni. «Infinite» è inteso sulla chiusura algebrica di $\mathbb{F}_p$.
2. Ora prendi le quattro rette dell'@eq:grsm-model, dove la matrice $A$ varia su tutte le $p^4$ matrici su $\mathbb{F}_p$. Trova a mano il numero esatto di ogni caso, e verifica i numeri con il programma per $p$ piccoli.
:::

::: exercise exr:grsm-lean {level=1 lean=true}
L'applicazione che manda una coppia $(u, v)$ di vettori in $K^4$ nei suoi sei minori ha immagine nella quadrica di Klein, su ogni anello commutativo $K$. Dimostralo in Lean. I minori sono scritti con una funzione `m`.

```lean
import Mathlib.Tactic.Ring

example {K : Type*} [CommRing K] (u v : Fin 4 → K) :
    let m := fun i j => u i * v j - u j * v i
    m 0 1 * m 2 3 - m 0 2 * m 1 3 + m 0 3 * m 1 2 = 0 := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché quattro rette nello spazio hanno di solito due trasversali comuni, anche se un disegno reale potrebbe non mostrarne nessuna.
- Discuti con il tuo gruppo: quali domande sui punti e le rette nello spazio diventano più facili sulla quadrica di Klein, e quali più difficili?
- Spiega l'idea principale con parole tue: come può una superficie cubica con tre rette dimostrare qualcosa su tutte le superfici cubiche?
- Progetto: prendi un problema come «quante rette incontrano quattro rette date» per piani in $\mathbb{P}^4$ o rette in $\mathbb{P}^4$. Scrivi un programma che lo risolva su un campo piccolo, e confronta i risultati con il calcolo di Schubert.
