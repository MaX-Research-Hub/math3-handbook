---
title: Quando $p$ divide l'ordine
source: content/A8-representations-of-finite-groups/11-modular-representations/01-modr-opening.md
source_hash: "103fe9f9"
translator: agent
reviewed_by: ""
---

Il teorema di Maschke (@thm:msk-maschke) richiede che $|G|$ sia invertibile in $k$. In questo capitolo $k$ è un campo di caratteristica $p$ con $p \mid |G|$. Una rappresentazione di $G$ su un campo di questo tipo è una [[modular-representation|rappresentazione modulare]]. Che cosa resta della teoria dei Capitoli 2-4?

## Il modulo di permutazione di $S_3$

Supponiamo che $S_3$ permuti le coordinate di $k^3$. Lascia invarianti la retta $L$ generata da $u = (1, 1, 1)$ e il piano $V_0$ dei vettori con somma delle coordinate pari a $0$. Il vettore $u$ ha somma $3$.

Sia $U$ un sottomodulo che non è né $0$ né $L$. Allora $U$ contiene un vettore $v$ con due coordinate diverse, diciamo $v_1 \ne v_2$. Con $s = (1\,2)$, il vettore $v - sv = (v_1 - v_2)(1, -1, 0)$ appartiene a $U$, quindi $(1, -1, 0) \in U$. Le sue immagini per $S_3$ generano $V_0$, quindi $V_0 \subseteq U$. Dunque ogni sottomodulo è $0$, $L$ oppure contiene $V_0$.

Per $p = 2$, la somma $3$ è $1$, quindi $u \notin V_0$ e $k^3 = L \oplus V_0$. I sottomoduli sono $0$, $L$, $V_0$ e $k^3$, e $V_0$ è semplice. Per $p = 3$, la somma $3$ è $0$, quindi $L \subset V_0$. I sottomoduli formano la catena $0 \subset L \subset V_0 \subset k^3$, e $L$ non ha complemento (@fig:modr-opening). I fattori sono il modulo banale, il modulo segno, poiché $s$ agisce su $V_0/L$ come $-1$, e di nuovo il modulo banale.

Quindi per $p = 3$ il modulo $k^3$ non è una somma di moduli semplici e non è semplice. Su $\mathbb{F}_2$ lo stesso modulo si spezza, ma l'algebra di gruppo $\mathbb{F}_2[S_3]$ non si spezza, per la @prop:msk-converse.

## Il gruppo ciclico di ordine $p$

Per $G = C_p$ il teorema di Maschke non vale nel modo più netto. Ricordiamo i blocchi di Jordan del @thm:canf-jordan.

::: proposition prop:modr-cyclic-p (I moduli di $C_p$ in caratteristica $p$) {lean="none: the statement needs the structure of the modules over k[x]/((x - 1)^p), which is long and left to a later pass"}
Sia $G = \langle g \rangle$ di ordine $p$ e sia $\operatorname{char} k = p$.

1. $k[G] \cong k[x]/((x - 1)^p)$, con $g \mapsto x$.
2. Per $1 \le j \le p$, sia $J_j = k[x]/((x - 1)^j)$. Ogni $k[G]$-modulo di dimensione finita è una somma diretta di moduli $J_j$, e il numero degli addendi di ciascuna dimensione è unico.
3. I sottomoduli di $J_j$ sono i $(x - 1)^i J_j$ con $0 \le i \le j$, e formano una catena. Quindi $J_j$ è indecomponibile ed è semplice solo per $j = 1$.
:::

::: proof
1. L'algebra $k[G]$ ha base $1, g, \dots, g^{p-1}$ con $g^p = 1$, quindi $k[G] \cong k[x]/(x^p - 1)$. I coefficienti binomiali $\binom{p}{i}$ con $0 < i < p$ sono divisibili per $p$, quindi $(x - 1)^p = x^p - 1$ in $k[x]$.

2. Supponiamo che $g$ agisca su $V$ tramite la matrice $A$. Per il punto 1, $(A - I)^p = 0$, quindi il polinomio caratteristico di $A$ è $(x - 1)^n$, che si spezza. Per il @thm:canf-jordan, $A$ è simile a una somma di blocchi di Jordan $J_e(1)$, unici a meno dell'ordine, con $e \le p$ poiché $(A - I)^p = 0$. Il blocco $J_e(1)$ è la matrice di $x$ su $J_e$ nella base $(x - 1)^{e-1}, \dots, (x - 1), 1$.

3. Sia $N$ l'azione di $x - 1$ su $J_j$. Allora $\ker N^d = (x - 1)^{j-d} J_j$ ha dimensione $d$. Sia $U$ un sottomodulo di dimensione $d$. Allora $N$ è nilpotente su $U$, quindi $N^d U = 0$ e $U \subseteq \ker N^d$. Le dimensioni coincidono, quindi $U = \ker N^d$. Due sottomoduli non nulli contengono entrambi $\ker N$, quindi si intersecano, e $J_j$ è indecomponibile. Per $j \ge 2$, la retta $\ker N$ è un sottomodulo proprio.
:::

La @fig:modr-jordan mostra il caso $p = 5$. Il pacchetto `examples/A8/modular` verifica il punto 3 provando tutti i casi per $p \le 5$. Il suo strumento principale trova il sottomodulo generato da un vettore.

::: algorithm alg:modr-spin (Far girare un vettore)
Ingressi: matrici $A_1, \dots, A_r$ su $\mathbb{F}_p$ per i generatori di $G$, e un vettore $v$. Output: una base del sottomodulo generato da $v$.

1. Metti $v$ in una pila e parti dalla base vuota.
2. Prendi un vettore $w$ dalla pila. Se $w$ non appartiene al sottospazio generato dalla base, aggiungilo e metti $A_1w, \dots, A_rw$ nella pila.
3. Ripeti il passo 2 finché la pila è vuota.
:::

```go file=examples/A8/modular/modular.go region=spin
todo := [][]int{v}
for len(todo) > 0 {
    w := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    if insert(&rows, &piv, w, p) {
        for _, g := range gens {
            todo = append(todo, apply(g, w, p))
        }
    }
}
```

Il sottospazio generato dal risultato contiene $v$ ed è mandato in sé da ogni $A_i$, e ogni vettore aggiunto appartiene a ogni sottomodulo che contiene $v$.

::: figure fig:modr-jordan {fig=a8-modr-jordan width=0.95}
I cinque moduli $J_1, \dots, J_5$ di $\mathbb{F}_5[C_5]$, con $J_5 = \mathbb{F}_5[C_5]$. Ogni punto è un vettore di base $(x - 1)^i$, e $x - 1$ sposta un punto di un passo verso il basso. I sottomoduli non nulli di $J_5$ sono i suoi cinque segmenti inferiori, e formano una catena.
:::

::: algorithm alg:modr-jordan (Sottomoduli di $J_j$)
Ingressi: $p$ e $j \le p$. Output: per ogni $d$, il numero di vettori che generano un sottomodulo di dimensione $d$, e se ognuno di questi sottomoduli è il sottospazio generato dai primi $d$ vettori di base.

1. Per ogni $v \in \mathbb{F}_p^j$ non nullo, fai girare $v$ con l'@alg:modr-spin e sia $d$ la dimensione del risultato.
2. Verifica che tutti i vettori di base del risultato si annullino oltre la posizione $d$.
:::

```go file=examples/A8/modular/modular.go region=jordan
for {
    i := 0
    for i < k && v[i] == p-1 {
        v[i] = 0
        i++
    }
    if i == k {
        break
    }
    v[i]++
    S := Spin(g, v, p)
    d := len(S)
    count[d]++
    for _, row := range S {
        for j := d; j < k; j++ {
            ok = ok && row[j] == 0
        }
    }
}
```

Il conteggio è $p^d - p^{d-1}$ per ogni $d$, il numero dei vettori di $\ker N^d$ che non stanno in $\ker N^{d-1}$.

## Due generatori

I moduli di $C_p$ sono classificati perché $k[C_p]$ è un quoziente del dominio a ideali principali $k[x]$, quindi vale il @thm:snf-structure. Il gruppo di Klein è diverso. Su $\mathbb{F}_2$, poniamo $x = a - 1$ e $y = b - 1$. Allora $\mathbb{F}_2[C_2 \times C_2] \cong \mathbb{F}_2[x, y]/(x^2, y^2)$, e l'@exr:modr-klein costruisce un modulo indecomponibile di ogni dimensione pari. Quindi il teorema di struttura del Capitolo 9 di A4 non ha un analogo per questa algebra.

::: check chk:modr-opening
1. Su $\mathbb{F}_5$, $L = k(1, 1, 1)$ è un addendo del modulo di permutazione di $S_3$?
2. Quanti vettori di $J_3$ su $\mathbb{F}_3$ generano tutto $J_3$?
3. Perché $J_2$ su $\mathbb{F}_2$ ha un solo sottomodulo di dimensione $1$?
:::
