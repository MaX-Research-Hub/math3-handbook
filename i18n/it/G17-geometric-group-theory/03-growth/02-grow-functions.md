---
title: Funzioni di crescita
source: content/G17-geometric-group-theory/03-growth/02-grow-functions.md
source_hash: "4e57f888"
translator: agent
reviewed_by: ""
---

::: definition def:grow-function (Funzione di crescita)
Sia $S$ un insieme finito di generatori simmetrico di $G$. La **funzione di crescita di un gruppo** $G$ rispetto a $S$ è la funzione $b \colon \mathbb{N} \to \mathbb{N}$ per cui $b(n)$ è il numero di elementi nella palla $B(n) = \{ g \in G : |g| \leq n \}$. Scrivi $b_G$ o $b_S$ se occorre specificare il gruppo o l'insieme.
:::

La funzione $b$ dipende da $S$. Per $\mathbb{Z}$ l'insieme $\{ \pm 1 \}$ dà $2n + 1$, mentre l'insieme $\{ \pm 1, \pm 2 \}$ dà $4n + 1$. Vogliamo confrontare le funzioni in modo che queste differenze scompaiano.

::: definition def:grow-type (Tipo di crescita)
Siano $f, g \colon \mathbb{N} \to [0, \infty)$ non decrescenti. Scrivi $f \lesssim g$ se esiste un intero $C \geq 1$ tale che
$$ f(n) \leq C \, g(Cn) \qquad \text{per ogni } n \geq 1 . $$ {#eq:grow-type}
Se $f \lesssim g$ e $g \lesssim f$, allora $f$ e $g$ hanno lo stesso *tipo di crescita*.
:::

La relazione è transitiva: da $f(n) \leq C g(Cn)$ e $g(n) \leq D h(Dn)$ ottieni $f(n) \leq CD \, h(CDn)$. Per funzioni $g \geq 1$ è equivalente chiedere $f(n) \leq C g(Cn + C) + C$, poiché $C g(Cn + C) + C \leq 2C g(2Cn)$ per $n \geq 1$. Le potenze $n^d$ e $n^e$ hanno tipi diversi per $d \neq e$. Le funzioni $2^n$ e $3^n$ hanno lo stesso tipo, poiché $3^n \leq 2^{2n}$.

::: pitfall
La relazione $\preceq$ per le funzioni di Dehn nella @def:wmet-dehn-function ammette un termine lineare aggiuntivo. Non usarla per la crescita. Con quel termine le funzioni $1$ e $n$ risultano equivalenti, e un gruppo finito e $\mathbb{Z}$ avrebbero la stessa crescita.
:::

::: proposition prop:grow-invariant (Crescita e quasi-isometrie)
Siano $G$ e $H$ gruppi finitamente generati.

1. Se esiste un embedding quasi-isometrico $G \to H$, allora $b_G \lesssim b_H$. Quindi il tipo di crescita è un invariante di quasi-isometria. Non dipende dall'insieme di generatori, e un sottogruppo di indice finito ha lo stesso tipo di crescita del gruppo.
2. Se $H$ è un sottogruppo di $G$, allora $b_H \lesssim b_G$.
3. Se $Q$ è un quoziente di $G$, con le immagini dei generatori di $G$ come generatori, allora $b_Q(n) \leq b_G(n)$.
:::

::: proof
*1.* Sia $f \colon G \to H$ un embedding quasi-isometrico con costanti intere $(L, C)$ con $C \geq 1$, e sia $n \geq 1$. Per $g \in B_G(n)$ l'elemento $f(1)^{-1} f(g)$ ha lunghezza al più $Ln + C \leq (L + C)n$. Se $f(g) = f(g')$, allora $d(g, g') \leq LC$ per l'@eq:qiso-embedding. Quindi al più $b_G(LC)$ elementi $g$ hanno la stessa immagine, e
$$ b_G(n) \leq b_G(LC) \cdot b_H((L + C)n) . $$
Le altre affermazioni seguono dalla @prop:qiso-inverse e dalla @prop:qiso-first.

*2.* Prendi un insieme finito di generatori di $G$ che contenga uno di $H$. Allora $B_H(n) \subseteq B_G(n)$. Per la parte 1 la scelta degli insiemi non conta.

*3.* La proiezione manda $B_G(n)$ su tutta $B_Q(n)$, poiché ogni parola nelle immagini è l'immagine di una parola.
:::

## Il tasso di crescita

::: proposition prop:grow-rate (Tasso di crescita)
Per ogni $m, n \geq 0$ vale $b(m + n) \leq b(m) \, b(n)$. Il limite
$$ \lim_{n \to \infty} b(n)^{1/n} = \inf_{n \geq 1} b(n)^{1/n} $$ {#eq:grow-rate}
esiste ed è almeno $1$. Se è maggiore di $1$ per un insieme finito di generatori di $G$, allora lo è per tutti.
:::

::: proof
Spezza una parola di lunghezza al più $m + n$ in una parola di lunghezza al più $m$ e una di lunghezza al più $n$. Quindi $B(m + n) \subseteq B(m) B(n)$, e la disuguaglianza segue.

Sia $\omega$ l'estremo inferiore nell'@eq:grow-rate. È almeno $1$ poiché $b(n) \geq 1$. Sia $\epsilon > 0$ e scegli $m \geq 1$ con $b(m)^{1/m} < \omega + \epsilon$. Scrivi $n = qm + r$ con $0 \leq r < m$. Allora
$$ b(n) \leq b(m)^q \, b(r) \leq (\omega + \epsilon)^{qm} \, b(m) \leq (\omega + \epsilon)^n \, b(m) , $$
poiché $\omega + \epsilon > 1$. La radice $n$-esima di $b(m)$ tende a $1$, quindi $b(n)^{1/n} < \omega + 2\epsilon$ per ogni $n$ sufficientemente grande. È anche almeno $\omega$, quindi il limite è $\omega$. Questo ragionamento per successioni con $a_{m+n} \leq a_m + a_n$, qui con $a_n = \log b(n)$, è il *lemma di Fekete*.

Siano $S$ e $T$ due insiemi di generatori con tassi $\omega_S$ e $\omega_T$. Per la @prop:wmet-change-generators esiste un intero $C \geq 1$ con $b_S(n) \leq b_T(Cn)$ per ogni $n$. La radice $n$-esima dà $\omega_S \leq \omega_T^C$. Quindi $\omega_S > 1$ implica $\omega_T > 1$.
:::

::: definition def:grow-polynomial (Crescita polinomiale)
Un gruppo finitamente generato $G$ è un **gruppo di crescita polinomiale** se esistono $C, d \geq 0$ tali che $b(n) \leq C n^d$ per ogni $n \geq 1$.
:::

::: definition def:grow-exponential (Crescita esponenziale)
Un gruppo finitamente generato $G$ è un **gruppo di crescita esponenziale** se il limite $\omega$ della @prop:grow-rate è maggiore di $1$. Se $\omega = 1$, il gruppo ha *crescita subesponenziale*.
:::

Per la @prop:grow-invariant e la @prop:grow-rate tutte e due le proprietà non dipendono da $S$. Il numero $\omega$ invece sì. Se $\omega > 1$, allora $b(n) \geq \omega^n$ per ogni $n$, poiché $\omega$ è un estremo inferiore. Nessun gruppo cresce più in fretta di una funzione esponenziale, poiché $b(n) \leq b(1)^n$. Un gruppo di crescita polinomiale ha crescita subesponenziale. Se tra le due ci sia qualcosa è la domanda della @sec:grow-intermediate.

::: example ex:grow-first-groups (Potenze e funzioni esponenziali)
In $\mathbb{Z}^2$ ci sono $4k$ punti con $|p| + |q| = k \geq 1$, quindi $b(n) = 1 + 4(1 + \dots + n) = 2n^2 + 2n + 1$. Per $\mathbb{Z}^k$ tutti i punti con $|p_i| \leq n/k$ appartengono a $B(n)$, e tutti i punti di $B(n)$ hanno $|p_i| \leq n$. Quindi il tipo di crescita è $n^k$.

Nel gruppo libero $F_2$ ci sono $4 \cdot 3^{k-1}$ parole ridotte di lunghezza $k \geq 1$, quindi $b(n) = 2 \cdot 3^n - 1$ e $\omega = 3$. Per $F_k$ lo stesso conteggio dà $\omega = 2k - 1$. Questo è il valore massimo che un gruppo con $k$ generatori e i loro inversi può avere.
:::

::: example ex:grow-lamplighter (Il gruppo del lampionaio)
Le sfere di $L_2$ hanno $1, 3, 6, 12, 22, 40, 71, 123, 212$ elementi. Mostriamo che il tasso è $\varphi = \frac{1 + \sqrt5}{2} = 1.618$, radice di $\varphi^2 = \varphi + 1$. La lunghezza è nota dalla @prop:wmet-lamplighter-length.

*Minorazione.* Conta gli elementi $(A, w)$ con $w \geq 0$ e $A \subseteq \{ 0, 1, \dots, w \}$. La loro lunghezza è $|A| + w$. Quindi il numero di quelli di lunghezza $m$ è
$$ a_m = \sum_{w=0}^{m} \binom{w + 1}{m - w} , \qquad a_0 = 1 , \quad a_1 = 2 , \quad a_2 = 3 , \quad a_3 = 5 . $$
La regola di Pascal dà $a_m = a_{m-1} + a_{m-2}$ per $m \geq 2$. Per induzione, $\varphi^m \leq a_m \leq \varphi^{m+1}$. Quindi $b(m) \geq a_m \geq \varphi^m$ e $\omega \geq \varphi$.

*Maggiorazione.* Sia $(A, p)$ di lunghezza $k \leq n$, con $l$ e $r$ come nella @prop:wmet-lamplighter-length. L'ampiezza $w = r - l$ soddisfa $|A| + w \leq k$. Dati $l$ e $p$, l'insieme $A - l$ è uno degli insiemi che abbiamo contato. Ci sono al più $n + 1$ valori di $l$ e $2n + 1$ valori di $p$, quindi
$$ b(n) \leq (n + 1)(2n + 1) \sum_{m=0}^{n} a_m \leq (2n + 1)^3 \, \varphi^{n+1} . $$
La radice $n$-esima del secondo membro tende a $\varphi$. Quindi $\omega = \varphi$.
:::

## Calcolo delle sfere

Un programma può calcolare $b(n)$ se sa decidere quando due parole sono uguali. L'@alg:wmet-ball conserva tutta la palla. Per la funzione di crescita serve meno memoria.

::: algorithm alg:grow-spheres (Dimensioni delle sfere)
*In ingresso:* una forma normale per gli elementi di $G$, il prodotto $(g, s) \mapsto gs$ per $s \in S$, e $n$. *In uscita:* i numeri degli elementi di lunghezza $0, 1, \dots, n$.

1. Sia $S_{-1}$ vuoto e $S_0 = \{ 1 \}$.
2. Per $k = 1, \dots, n$ sia $S_k$ l'insieme di tutti i $gs$ con $g \in S_{k-1}$ e $s \in S$ che non appartengono a $S_{k-1}$ né a $S_{k-2}$.
3. Restituisce le dimensioni di $S_0, \dots, S_n$.
:::

È corretto perché un elemento adiacente a $S_{k-1}$ ha lunghezza $k - 2$, $k - 1$ oppure $k$. Qui si usa che $S$ è simmetrico. Il numero di prodotti è $|S| \, b(n - 1)$.

```go file=examples/G17/growth/growth.go region=spheres
// Spheres restituisce il numero di elementi di lunghezza 0, 1, ..., n. Gli
// elementi sono forme normali e gens contiene l'inverso di ciascuno di essi. Il
// programma conserva solo le ultime due sfere.
func Spheres[E comparable](one E, gens []E, mul func(g, s E) E, n int) []int {
    last, sphere := map[E]bool{}, map[E]bool{one: true}
    sizes := []int{1}
    for k := 1; k <= n; k++ {
        next := map[E]bool{}
        for g := range sphere {
            for _, s := range gens {
                if h := mul(g, s); !last[h] && !sphere[h] {
                    next[h] = true
                }
            }
        }
        last, sphere = sphere, next
        sizes = append(sizes, len(next))
    }
    return sizes
}
```

Con questo programma abbiamo trovato le prime tre righe della tabella nella @sec:grow-opening. Per $L_2$ dà $b(16) = 31762$, con $b(16)^{1/16} = 1.911$ e $b(16)/b(15) = 1.651$. Le radici diminuiscono lentamente verso $\varphi$.

::: check chk:grow-functions
1. Quali tra le funzioni $n^2$, $5n^2 + 1$, $n^2 \log(n + 1)$, $2^n$ e $n^2 2^n$ hanno lo stesso tipo di crescita?
2. Il tasso di un gruppo può essere minore di $b(5)^{1/5}$? Può essere maggiore?
3. Sia $G$ un gruppo di crescita esponenziale e sia $H$ un sottogruppo di indice finito. $H$ ha crescita esponenziale?
:::
