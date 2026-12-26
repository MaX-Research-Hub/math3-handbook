---
title: Orbite
source: content/N10-dynamical-systems/01-orbits/02-orb-orbits.md
source_hash: "48131393"
translator: agent
reviewed_by: ""
---

L'orbita di un punto è l'elenco dei suoi stati, uno per ogni passo. Questa sezione dà i nomi alle orbite e agli insiemi che le orbite non lasciano, ed estende alle applicazioni gli insiemi $\omega$-limite di N4. Alla fine un programma trova il ciclo in cui finisce un'orbita.

## Orbite in avanti e all'indietro

::: definition def:orb-forward-orbit (Orbite)
Sia $f \colon X \to X$ un'applicazione e $x \in X$. L'**orbita in avanti** di $x$ è l'insieme $O^+(x) = \{ f^n(x) : n \ge 0 \}$. Se $f$ è un omeomorfismo, l'**orbita all'indietro** di $x$ è $O^-(x) = \{ f^{-n}(x) : n \ge 0 \}$, e l'orbita di $x$ è $O(x) = O^+(x) \cup O^-(x)$.
:::

Anche la successione $x_n = f^n(x)$ si chiama orbita di $x$ rispetto a $f$. La disegniamo come serie temporale, cioè con i punti $(n, x_n)$, come nella @fig:orb-opening. L'insieme dimentica l'ordine, mentre la successione lo conserva. Quando $f$ non è iniettiva, un punto può avere molte controimmagini, oppure nessuna, e non esiste un'orbita all'indietro. Due orbite in avanti possono allora fondersi: per l'applicazione a tenda, $T(\frac14) = T(\frac34) = \frac12$.

Le orbite di un omeomorfismo si comportano come le orbite di un flusso (@def:exu-orbit). Se due orbite si incontrano, coincidono, perché da $f^m(x) = f^n(y)$ segue $y = f^{m - n}(x)$. Così le orbite dividono $X$ in pezzi disgiunti.

::: example ex:orb-squaring
Sia $f(x) = x^2$ su $\mathbb{R}$. Allora $f^n(x) = x^{2^n}$. Per $|x| < 1$ l'orbita tende a $0$, per $|x| > 1$ tende a $\infty$, il punto $1$ è fisso e $-1$ va in $1$ in un passo. L'orbita di $x \in (0, 1)$ decresce e il numero di cifre decimali esatte di $0$ raddoppia a ogni passo: $0.5, 0.25, 0.0625, 0.0039, 1.5 \cdot 10^{-5}$.
:::

## Insiemi invarianti

Un insieme $A \subseteq X$ è *invariante in avanti* rispetto a $f$ se $f(A) \subseteq A$, ed è *invariante* se $f(A) = A$. Sono le parole usate per i flussi (@def:exu-invariant), con le iterate $f^n$ al posto delle applicazioni $\varphi_t$. Un'orbita in avanti è invariante in avanti, e un'orbita di un omeomorfismo è invariante. Per l'applicazione logistica con $0 < \mu \le 4$ l'intervallo $[0, 1]$ è invariante in avanti, perché lì $\mu x (1 - x) \le \mu/4 \le 1$. Per $\mu = 4$ è invariante, perché $f_4(\frac12) = 1$ e l'immagine di $[0, 1]$ è connessa.

La chiusura di un insieme invariante è invariante quando $X$ è compatto: per continuità $f(\overline{A}) \subseteq \overline{f(A)} = \overline{A}$, e $f(\overline{A})$ è un insieme compatto che contiene $f(A) = A$, quindi contiene $\overline{A}$.

## Insiemi limite

L'insieme $\omega$-limite di un punto, dalla @def:pbt-omega-limit, ha una versione per le applicazioni.

::: definition def:orb-omega-limit (Insieme limite di un'applicazione)
Sia $f \colon X \to X$ continua e $x \in X$. L'insieme $\omega$-limite $\omega(x)$ è l'insieme dei punti $q \in X$ per i quali esistono interi $n_k \to \infty$ con $f^{n_k}(x) \to q$.
:::

Per un omeomorfismo l'insieme $\alpha$-limite $\alpha(x)$ è l'insieme $\omega$-limite di $x$ per $f^{-1}$. Un punto $q$ appartiene a $\omega(x)$ quando l'orbita di $x$ torna vicino a $q$ infinite volte, a tempi grandi quanto vuoi. Nella @fig:orb-opening, $\omega(0.2)$ è il punto fisso per $\mu = 2.8$ e i due punti del ciclo di periodo $2$ per $\mu = 3.3$. Per l'applicazione di elevamento al quadrato dell'@ex:orb-squaring, $\omega(x) = \{ 0 \}$ per $|x| < 1$ e $\omega(x)$ è vuoto per $|x| > 1$.

::: remark
Le dimostrazioni del @thm:pbt-limit-set valgono anche per le applicazioni, con tempi interi. Danno
$$ \omega(x) = \bigcap_{N \ge 0} \overline{ \{ f^n(x) : n \ge N \} } , $$ {#eq:orb-omega-intersection}
quindi $\omega(x)$ è chiuso. Se l'orbita in avanti di $x$ sta in un insieme compatto $K$, allora $\omega(x)$ è un sottoinsieme compatto e non vuoto di $K$, è invariante e la distanza da $f^n(x)$ a $\omega(x)$ tende a $0$. Quanto all'invarianza, se $f^{n_k}(x) \to q$ allora $f^{n_k + 1}(x) \to f(q)$, e una sottosuccessione di $f^{n_k - 1}(x)$ converge a un punto $r$ con $f(r) = q$. Una proprietà si perde: $\omega(x)$ può non essere connesso. Un flusso si muove in modo continuo da un punto dell'insieme limite al successivo, mentre un'applicazione salta, come mostra il ciclo di periodo $2$ per $\mu = 3.3$.
:::

## Trovare il ciclo in cui finisce un'orbita

Un punto la cui orbita in avanti è finita cade, dopo un certo numero di passi, in un ciclo: esistono un primo $\mu \ge 0$ e un minimo $\lambda \ge 1$ con $f^{\mu + \lambda}(x) = f^\mu(x)$. Il numero $\mu$ è il preperiodo e $\lambda$ è il periodo. L'applicazione di raddoppio e l'applicazione a tenda mandano i razionali di $[0, 1]$ con denominatore $q$ in numeri razionali il cui denominatore divide $q$. Questi sono in numero finito, così ogni punto razionale ha un'orbita finita. Per trovare $\mu$ e $\lambda$ potresti memorizzare l'orbita e cercare la prima ripetizione. Il metodo di Floyd non ha bisogno di memoria: un puntatore lento avanza di un passo alla volta e uno veloce di due, finché non si incontrano dentro il ciclo.

::: algorithm alg:orb-orbit (Il ciclo di un'orbita, con il metodo di Floyd)
1. In ingresso: un'applicazione $f$ su un insieme i cui punti si possono confrontare in modo esatto, un punto $x_0$ e un numero massimo di passi $M$.
2. Poni $s \leftarrow f(x_0)$, $r \leftarrow f(f(x_0))$, $k \leftarrow 1$.
3. Finché $s \ne r$: se $k > M$, fermati con un errore; altrimenti poni $s \leftarrow f(s)$, $r \leftarrow f(f(r))$, $k \leftarrow k + 1$.
4. Poni $s \leftarrow x_0$, $\mu \leftarrow 0$. Finché $s \ne r$, poni $s \leftarrow f(s)$, $r \leftarrow f(r)$, $\mu \leftarrow \mu + 1$.
5. Poni $\lambda \leftarrow 1$, $r \leftarrow f(s)$. Finché $r \ne s$, poni $r \leftarrow f(r)$, $\lambda \leftarrow \lambda + 1$.
6. In uscita: $\mu$ e $\lambda$.
:::

Dopo il passo 3 vale $f^k(x_0) = f^{2k}(x_0)$, quindi $k \ge \mu$ e $\lambda$ divide $k$. Nel passo 4 il puntatore $r$ parte da $f^k(x_0)$ e dopo $\mu$ passi si trova in $f^{k + \mu}(x_0) = f^\mu(x_0)$, perché $\lambda$ divide $k$. Così i due puntatori si incontrano per la prima volta in $f^\mu(x_0)$. Il passo 5 conta il ciclo. La funzione `Floyd` del pacchetto Go `iterate` segue l'algoritmo, per qualsiasi applicazione su un tipo i cui valori si possono confrontare in modo esatto.

```go file=examples/N10/iterate/iterate.go region=floyd
slow, fast := f(x0), f(f(x0))
for k := 1; slow != fast; k++ {
    if k > maxSteps {
        return 0, 0, ErrNoCycle
    }
    slow, fast = f(slow), f(f(fast))
}
// Now f^k(x0) = f^{2k}(x0), so lambda divides k. Restart one pointer
// at x0 and move both by one step: they meet at f^mu(x0).
slow = x0
for slow != fast {
    slow, fast = f(slow), f(fast)
    mu++
}
lambda = 1
for fast = f(slow); slow != fast; fast = f(fast) {
    lambda++
}
return mu, lambda, nil
```

I test del pacchetto eseguono `Floyd` sull'applicazione di raddoppio per ogni razionale $p/q$ con $q \le 200$, ridotto ai minimi termini. Scrivi $q = 2^e q'$ con $q'$ dispari. Il preperiodo è $e$ e il periodo è l'ordine di $2$ modulo $q'$, cioè il minimo $\lambda \ge 1$ tale che $2^\lambda \equiv 1 \pmod{q'}$. Per esempio $\frac{1}{12}$ ha preperiodo $2$ e periodo $2$: la sua orbita è $\frac1{12}, \frac16, \frac13, \frac23, \frac13, \ldots$. Per l'applicazione a tenda i test trovano preperiodo $1$ e periodo $3$ per $\frac17$, la cui orbita è $\frac17, \frac27, \frac47, \frac67, \frac27, \ldots$.

::: check chk:orb-orbits
1. Trova l'orbita di $\frac15$ rispetto a $D$ e rispetto a $T$. Qual è il preperiodo e qual è il periodo in ogni caso?
2. Trova $\omega(x)$ per ogni $x \in \mathbb{R}$ rispetto a $f(x) = x/2$ e rispetto a $f(x) = -x$.
3. L'intervallo $[0, \frac12]$ è invariante in avanti rispetto all'applicazione a tenda? L'insieme $\{ 0, \frac23 \}$ è invariante?
:::
