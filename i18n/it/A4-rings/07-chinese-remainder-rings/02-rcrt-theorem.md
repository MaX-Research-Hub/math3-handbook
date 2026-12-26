---
title: Il teorema
source: content/A4-rings/07-chinese-remainder-rings/02-rcrt-theorem.md
source_hash: "41b6815e"
translator: agent
reviewed_by: ""
---

Siano $I_1, \dots, I_k$ ideali di un anello commutativo $R$. Ogni applicazione quoziente $R \to R/I_i$ è un omomorfismo. Mettiamole insieme per ottenere l'applicazione
$$ \varphi \colon R \to R/I_1 \times R/I_2 \times \dots \times R/I_k , \qquad r \mapsto (r + I_1, r + I_2, \dots, r + I_k) . $$ {#eq:rcrt-map}
Il codominio è il prodotto dei $k$ anelli, con le operazioni in ogni componente, come per due anelli nel Capitolo 1. La @sec:rcrt-products la studia in dettaglio. L'applicazione $\varphi$ è un omomorfismo di anelli, poiché ciascuna componente lo è. Un elemento $r$ va in $0$ esattamente quando $r$ appartiene a ogni $I_i$. Quindi
$$ \ker \varphi = I_1 \cap I_2 \cap \dots \cap I_k . $$
Il primo teorema di isomorfismo (@thm:rquo-first-isomorphism) rende $R/(I_1 \cap \dots \cap I_k)$ isomorfo all'immagine di $\varphi$. Il **teorema cinese dei resti per gli anelli** stabilisce quando l'immagine è tutto il codominio.

## Il teorema cinese dei resti

::: theorem thm:rcrt-crt (Teorema cinese dei resti per gli anelli)
Siano $I_1, \dots, I_k$ ideali a due a due coprimi di un anello commutativo $R$. Allora l'applicazione $\varphi$ dell'@eq:rcrt-map è suriettiva e induce un isomorfismo di anelli
$$ R / (I_1 I_2 \cdots I_k) \;\cong\; R/I_1 \times R/I_2 \times \dots \times R/I_k . $$
Qui $I_1 \cdots I_k = I_1 \cap \dots \cap I_k$.
:::

::: proof
Fissiamo $i$. Per il @lem:rcrt-coprime-product, $I_i$ è coprimo con il prodotto $P_i = \prod_{j \neq i} I_j$ degli altri ideali. Quindi esistono $a_i \in I_i$ ed $e_i \in P_i$ tali che $a_i + e_i = 1$. Allora
$$ e_i \equiv 1 \pmod{I_i}, \qquad e_i \equiv 0 \pmod{I_j} \text{ per } j \neq i , $$ {#eq:rcrt-ei}
poiché $e_i = 1 - a_i$ ed $e_i$ appartiene a $P_i \subseteq I_j$ per $j \neq i$. Quindi $\varphi(e_i)$ ha $1$ nella posizione $i$ e $0$ in tutte le altre.

Sia $(r_1 + I_1, \dots, r_k + I_k)$ un elemento qualsiasi del prodotto. Poniamo
$$ r = r_1 e_1 + r_2 e_2 + \dots + r_k e_k . $$
Modulo $I_i$ ogni termine tranne $r_i e_i$ è $0$, e $r_i e_i \equiv r_i$. Quindi $\varphi(r) = (r_1 + I_1, \dots, r_k + I_k)$, e $\varphi$ è suriettiva. Il suo nucleo è $I_1 \cap \dots \cap I_k$, che è $I_1 \cdots I_k$ per la @prop:rcrt-product-inter. Il primo teorema di isomorfismo dà l'isomorfismo.
:::

::: lean thm:rcrt-crt
:::

Gli elementi $e_i$ fanno tutto il lavoro. Le loro classi modulo $I = I_1 \cdots I_k$ soddisfano
$$ e_i^2 = e_i, \qquad e_i e_j = 0 \text{ per } i \neq j, \qquad e_1 + e_2 + \dots + e_k = 1 $$ {#eq:rcrt-idempotents}
in $R/I$. Ciascuna equazione vale modulo ogni $I_j$ per l'@eq:rcrt-ei, quindi vale modulo $I$, poiché $\varphi$ induce un'applicazione iniettiva su $R/I$. Quindi gli $e_i$ sono elementi idempotenti di $R/I$ (@def:rng-idempotent). In $\mathbb{Z}/15$ sono i numeri $10$ e $6$ della @fig:rcrt-opening.

Gli elementi $e_i$ sono unici modulo $I$, poiché l'isomorfismo fissa le loro immagini. Gli elementi $a_i$ ed $e_i$ di $R$ non sono unici, ma qualsiasi scelta funziona.

::: example ex:rcrt-x2-minus-1 (Un quoziente dei polinomi a coefficienti razionali)
In $\mathbb{Q}[x]$ gli ideali $(x - 1)$ e $(x + 1)$ sono coprimi, poiché
$$ \tfrac12 (x + 1) - \tfrac12 (x - 1) = 1 . $$
Il loro prodotto è $(x^2 - 1)$. La valutazione in $1$ e in $-1$ dà $\mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}$ e $\mathbb{Q}[x]/(x + 1) \cong \mathbb{Q}$ (@prop:pring-factor-theorem). Quindi il teorema dà
$$ \mathbb{Q}[x]/(x^2 - 1) \cong \mathbb{Q} \times \mathbb{Q}, \qquad f \mapsto (f(1), f(-1)) . $$
Gli elementi sono $e_1 = \tfrac12 (x + 1)$, con valori $(1, 0)$, e $e_2 = \tfrac12 (1 - x)$, con valori $(0, 1)$. La classe di $a + bx$ va in $(a + b, a - b)$, e $(s, t)$ proviene da $s e_1 + t e_2$.
:::

## Gli interi

Per $R = \mathbb{Z}$ il teorema è il teorema cinese dei resti di F1, ora come isomorfismo di anelli.

::: corollary cor:rcrt-f1 (Il teorema cinese dei resti per gli interi)
Siano $m_1, \dots, m_k$ interi positivi a due a due coprimi, e sia $M = m_1 m_2 \cdots m_k$. Allora
$$ \mathbb{Z}/M \cong \mathbb{Z}/m_1 \times \mathbb{Z}/m_2 \times \dots \times \mathbb{Z}/m_k $$
come anelli, tramite $x \mapsto (x \bmod m_1, \dots, x \bmod m_k)$. Per tutti gli interi $a_1, \dots, a_k$ il sistema
$$ x \equiv a_1 \pmod{m_1}, \quad \dots, \quad x \equiv a_k \pmod{m_k} $$
ammette una soluzione, e due soluzioni qualsiasi differiscono per un multiplo di $M$.
:::

::: proof
Gli ideali $m_i \mathbb{Z}$ sono a due a due coprimi per l'@ex:rcrt-coprime-z, e il loro prodotto è $M\mathbb{Z}$. Applichiamo il @thm:rcrt-crt. Una soluzione del sistema è un $x$ tale che $\varphi(x) = (a_1, \dots, a_k)$. Esiste poiché $\varphi$ è suriettiva, e due soluzioni differiscono per un elemento del nucleo $M\mathbb{Z}$.
:::

::: lean cor:rcrt-f1
:::

Il corollario contiene il @thm:chinese-remainder e il @cor:pc-crt-many di F1. Contiene anche l'isomorfismo di gruppi $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ di A3 (@thm:sdp-crt), poiché un isomorfismo di anelli rispetta l'addizione. La dimostrazione fornisce un metodo. Poiché $M_i = M / m_i$ è coprimo con $m_i$, ammette un inverso $u_i$ modulo $m_i$, e $e_i = u_i M_i$ appartiene a $M_i \mathbb{Z}$, il prodotto degli altri ideali.

::: algorithm alg:rcrt-integers (Ricostruire un intero dai suoi resti)
1. $M \gets m_1 m_2 \cdots m_k$, $x \gets 0$
2. per $i = 1, \dots, k$
3. | $M_i \gets M / m_i$
4. | $u_i \gets$ l'inverso di $M_i$ modulo $m_i$, con l'algoritmo di Euclide esteso
5. | se non esiste un inverso, fermati: i moduli non sono a due a due coprimi
6. | $e_i \gets u_i M_i$
7. | $x \gets x + a_i e_i$
8. restituisci $x \bmod M$
:::

Il pacchetto `crt` usa `math/big`, quindi i prodotti non vanno mai in overflow. Un modulo $1$ viene saltato, poiché ogni intero è $0$ modulo $1$:

```go file=examples/A4/crt/crt.go region=integers
M := big.NewInt(1)
for _, mi := range m {
    M.Mul(M, mi)
}
x := new(big.Int)
for i, mi := range m {
    if mi.Cmp(one) == 0 {
        continue // modulo 1 every number is 0
    }
    Mi := new(big.Int).Quo(M, mi)        // the product of the other moduli
    u := new(big.Int).ModInverse(Mi, mi) // u Mi = 1 mod m_i
    if u == nil {
        return nil, ErrNotCoprime // gcd(Mi, m_i) > 1
    }
    e := u.Mul(u, Mi) // e_i: 1 mod m_i and 0 mod m_j for j != i
    x.Add(x, e.Mul(e, a[i]))
}
return x.Mod(x, M), nil
```

::: example ex:rcrt-sunzi (Il problema di Sunzi)
Trova $x$ tale che $x \equiv 2 \pmod 3$, $x \equiv 3 \pmod 5$ e $x \equiv 2 \pmod 7$. Qui $M = 105$.

- $M_1 = 35 \equiv 2 \pmod 3$, con inverso $u_1 = 2$, quindi $e_1 = 70$.
- $M_2 = 21 \equiv 1 \pmod 5$, quindi $u_2 = 1$ ed $e_2 = 21$.
- $M_3 = 15 \equiv 1 \pmod 7$, quindi $u_3 = 1$ ed $e_3 = 15$.

Allora $x = 2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$, e $233 - 210 = 23$. I numeri $70$, $21$ e $15$ non dipendono dai resti $2$, $3$, $2$, quindi risolvono qualsiasi sistema con moduli $3$, $5$ e $7$.
:::

## I moduli devono essere coprimi

Senza la condizione $I + J = R$ l'applicazione può non essere suriettiva. La @fig:rcrt-not-coprime mostra il caso più piccolo, con $R = \mathbb{Z}$ e $I = J = 2\mathbb{Z}$. Allora $IJ = 4\mathbb{Z}$, mentre $I \cap J = 2\mathbb{Z}$.

::: figure fig:rcrt-not-coprime {fig=a4-rcrt-not-coprime width=0.8}
L'applicazione $\mathbb{Z}/4 \to \mathbb{Z}/2 \times \mathbb{Z}/2$, $k \mapsto (k \bmod 2, k \bmod 2)$, per gli ideali $I = J = 2\mathbb{Z}$, che non sono coprimi. Le classi $0$ e $2$ vanno in $(0, 0)$, e $1$ e $3$ vanno in $(1, 1)$. Le caselle $(0, 1)$ e $(1, 0)$ non ricevono nulla.
:::

L'applicazione non è né iniettiva né suriettiva. Nessun'altra applicazione può funzionare: i due anelli non sono isomorfi. In $\mathbb{Z}/2 \times \mathbb{Z}/2$ ogni elemento $y$ soddisfa $y + y = 0$, mentre in $\mathbb{Z}/4$ l'elemento $1$ ha $1 + 1 = 2 \neq 0$. L'@exr:rcrt-needs-coprime mostra che l'applicazione $R/(I \cap J) \to R/I \times R/J$ è suriettiva solo quando $I + J = R$.

::: pitfall pit:rcrt-same-order (Avere la stessa cardinalità non basta)
Gli anelli $\mathbb{Z}/4$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$ hanno entrambi quattro elementi, e non sono isomorfi. Il teorema richiede ideali coprimi. Per gli interi, $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ vale esattamente quando $\gcd(m, n) = 1$. Anche i gruppi additivi sono diversi in caso contrario, poiché $\mathbb{Z}/mn$ è ciclico e $\mathbb{Z}/m \times \mathbb{Z}/n$ non lo è.
:::

::: check chk:rcrt-theorem
1. Trova gli elementi $e_1$ ed $e_2$ per i moduli $4$ e $9$, e risolvi $x \equiv 3 \pmod 4$, $x \equiv 7 \pmod 9$.
2. Usa gli elementi dell'@ex:rcrt-x2-minus-1 per trovare il polinomio $f$ di grado al più $1$ tale che $f(1) = 5$ e $f(-1) = 1$.
3. Dimostra che $6 \cdot 10 \cdot 15 = 0$ in $\mathbb{Z}/30$, e spiegalo con gli ideali $2\mathbb{Z}$, $3\mathbb{Z}$ e $5\mathbb{Z}$.
:::
