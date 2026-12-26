---
title: Decomposizione delle rappresentazioni
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/04-chor-decompose.md
source_hash: "db15e522"
translator: agent
reviewed_by: ""
---

Grazie al @cor:chor-multiplicity, una decomposizione diventa un calcolo: si prendono i prodotti scalari con i caratteri irriducibili. Questa sezione lo fa per le azioni di $S_4$, con le classi e le dimensioni della Sezione 3.1.

## Cinque caratteri irriducibili di $S_4$

Il gruppo $S_4$ ha i due caratteri lineari $1$ e $\operatorname{sgn}$. L'applicazione $S_4 \to S_3$ dell'@exr:rgal-lift-s4 solleva il piano del triangolo a un carattere $\chi_2$ di grado $2$. La rappresentazione standard dà $\chi_3$, e il suo prodotto con $\operatorname{sgn}$ dà $\chi_3' = \operatorname{sgn} \cdot \chi_3$.

| classe | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
|---|---|---|---|---|---|
| dimensione | $1$ | $6$ | $3$ | $8$ | $6$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\operatorname{sgn}$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |
| $\chi_2$ | $2$ | $0$ | $2$ | $-1$ | $0$ |
| $\chi_3$ | $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $\chi_3'$ | $3$ | $-1$ | $-1$ | $0$ | $1$ |

Ogni riga ha norma $1$. Per esempio, $\langle \chi_2, \chi_2 \rangle = \frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$. Quindi tutti e cinque sono irriducibili per il @thm:chor-irreducibility, e sono a due a due distinti, quindi le cinque rappresentazioni sono a due a due non equivalenti. Il @cor:chor-regular qui sotto mostra che $S_4$ non ha altre rappresentazioni irriducibili. Le rotazioni del cubo sono $S_4$ (@sec:rgal-examples), e agiscono su $\mathbb{R}^3$ con le tracce $3, -1, -1, 0, 1$. Quindi questa azione è $\chi_3'$, non $\chi_3$.

## Punti, spigoli e facce

Sui quattro punti, $\pi = 4, 2, 0, 1, 0$. Allora $\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 0 + 8 \cdot 1 + 0) = 2$, quindi $\pi$ è la somma di due caratteri irriducibili, e $\pi = 1 + \chi_3$.

Il gruppo $S_4$ è anche il gruppo di tutte le simmetrie di un tetraedro regolare con vertici $1, 2, 3, 4$. Agisce sui sei spigoli $\{i, j\}$. Una trasposizione $(1\ 2)$ fissa gli spigoli $\{1, 2\}$ e $\{3, 4\}$, e lo stesso vale per $(1\ 2)(3\ 4)$. Un $3$-ciclo o un $4$-ciclo non fissa nessuno spigolo. Quindi il carattere degli spigoli è $\varepsilon = 6, 2, 2, 0, 0$, e
$$ \langle \varepsilon, \varepsilon \rangle = \tfrac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3. $$
Quindi $\varepsilon$ è una somma di tre caratteri irriducibili distinti. I prodotti scalari con le righe della tabella sono $1, 0, 1, 1, 0$. Per esempio, $\langle \varepsilon, \chi_2 \rangle = \frac{1}{24}(12 + 0 + 3 \cdot 2 \cdot 2 + 0 + 0) = 1$. Quindi $\varepsilon = 1 + \chi_2 + \chi_3$, e le dimensioni tornano: $6 = 1 + 2 + 3$.

I tre pezzi si possono vedere nello spazio $\mathbb{C}^6$ delle funzioni sugli spigoli (@fig:chor-decompose). Le funzioni $F(\{i, j\}) = f(i) + f(j)$, con $f$ funzione sui punti, formano una copia di $\mathbb{C}^4 = 1 + \chi_3$. Le funzioni che assumono valori uguali sugli spigoli opposti formano una copia della rappresentazione di permutazione sulle tre coppie di spigoli opposti, con carattere $3, 1, 3, 0, 1 = 1 + \chi_2$. Le due copie si intersecano nelle funzioni costanti, e $4 + 3 - 1 = 6$.

::: figure fig:chor-decompose {fig=a8-chor-decompose width=0.95}
Le funzioni sui sei spigoli di un tetraedro si decompongono come $1 + 2 + 3$. A sinistra: una funzione costante. Al centro: una funzione che assume valori uguali sugli spigoli opposti e somma $0$, dalla parte $\chi_2$. A destra: la funzione $\{i, j\} \mapsto f(i) + f(j)$ con $f = (1, 1, -1, -1)$, dalla parte $\chi_3$. I numeri sugli spigoli sono i valori.
:::

Le rotazioni del cubo permutano le sue tre coppie di facce opposte. Con l'isomorfismo con $S_4$, le cinque classi sono l'identità, i giri di $180°$ attorno agli assi per gli spigoli, i giri di $180°$ attorno agli assi per le facce, i giri di $120°$ e i giri di $90°$. Un asse per gli spigoli unisce i punti medi di due spigoli opposti. Gli elementi di queste classi fissano $3, 1, 3, 0, 1$ coppie di facce. Questo è di nuovo il carattere $1 + \chi_2$. Il nucleo dell'azione sulle coppie di facce è formato da $1$ e dai tre giri di $180°$ delle facce, quindi l'azione è un'applicazione $S_4 \to S_3$ con nucleo $V_4$, come nell'@exr:rgal-lift-s4.

I quadrati della Sezione 3.2 si decompongono nello stesso modo. Per $S_3$, il quadrato simmetrico $3, 1, 0$ del piano ha prodotti scalari $1, 0, 1$ con $1$, $\operatorname{sgn}$ e il piano, quindi è $1 + \chi$. In coordinate dove $S_3$ agisce per rotazioni e riflessioni, la retta invariante è generata da $x^2 + y^2$. Per $S_4$, il quadrato simmetrico $6, 2, 2, 0, 0$ della rappresentazione standard è il carattere degli spigoli $1 + \chi_2 + \chi_3$. Il quadrato esterno $3, -1, -1, 0, 1$ è $\chi_3'$.

Un gruppo agisce anche su sé stesso per coniugio, $g \cdot x = gxg^{-1}$. L'elemento $g$ fissa $x$ quando commutano, quindi questo carattere di permutazione $\kappa$ è $g \mapsto |C_G(g)|$, l'ordine del centralizzatore. Per $S_3$ è $6, 2, 3$ sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$. Allora
$$ \langle \kappa, 1 \rangle = \tfrac{1}{6}(6 + 6 + 6) = 3, \quad \langle \kappa, \operatorname{sgn} \rangle = \tfrac{1}{6}(6 - 6 + 6) = 1, \quad \langle \kappa, \chi \rangle = \tfrac{1}{6}(12 + 0 - 6) = 1, $$
quindi $\kappa = 3 \cdot 1 + \operatorname{sgn} + \chi$, di grado $3 + 1 + 2 = 6$. Le orbite spiegano questo risultato. Ogni orbita è una classe e dà la propria rappresentazione di permutazione. La classe $\{1\}$ dà $1$. La classe $\{r, r^2\}$, che le riflessioni scambiano, dà $1 + \operatorname{sgn}$. Le tre riflessioni sono permutate come tre punti, quindi danno $1 + \chi$.

## Il carattere regolare

::: corollary cor:chor-regular (Il carattere regolare)
Sia $\chi_{\mathrm{reg}}$ il carattere della rappresentazione regolare. Per ogni carattere irriducibile $\chi$, $\langle \chi_{\mathrm{reg}}, \chi \rangle = \chi(1)$. Quindi $\operatorname{Irr}(G)$ è finito, $\chi_{\mathrm{reg}} = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)\chi$, e $|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$.
:::

::: proof
Il **carattere regolare** vale $|G|$ in $1$ e $0$ altrove (Sezione 3.1). Quindi $\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{|G|}|G|\overline{\chi(1)} = \chi(1)$. Per il @cor:chor-multiplicity, ogni rappresentazione irriducibile appare nella rappresentazione regolare $\chi(1) \ge 1$ volte. Una rappresentazione di grado $|G|$ ha al più $|G|$ addendi irriducibili, quindi c'è un numero finito di caratteri irriducibili. La decomposizione dà $\chi_{\mathrm{reg}} = \sum_\chi \chi(1)\chi$, e il suo valore in $1$ dà $|G| = \sum_\chi \chi(1)^2$.
:::

::: lean cor:chor-regular
:::

Per $S_4$, $1 + 1 + 4 + 9 + 9 = 24$. Quindi i cinque caratteri della tabella sono tutti gli elementi di $\operatorname{Irr}(S_4)$: un sesto aggiungerebbe almeno $1$ alla somma. Il @thm:artw-sum-of-squares ricava la stessa somma dalla struttura di $\mathbb{C}[G]$. Qui essa deriva da un singolo prodotto scalare.

## Calcolo esatto

I valori di un carattere appartengono a $\mathbb{Q}(\zeta_m)$, dove $m$ è l'esponente di $G$ e $\zeta_m = e^{2\pi i/m}$, per la @prop:chor-basic. Il pacchetto `examples/A8/characters` memorizza un tale valore come polinomio in $\zeta_m$ di grado inferiore a $m$ con coefficienti razionali, e confronta due valori tramite i loro resti modulo il polinomio ciclotomico $\Phi_m$. Questo polinomio è irriducibile su $\mathbb{Q}$. A4, Capitolo 6, dimostra questo quando $m$ è una potenza di un primo, e A5, Capitolo 7, lo dimostra per ogni $m$. Quindi due valori sono uguali esattamente quando i loro resti sono uguali. Il coniugio complesso manda $\zeta_m^k$ in $\zeta_m^{-k}$.

::: algorithm alg:chor-inner (Prodotto scalare di funzioni di classe)
Ingressi: le classi di $G$ con le loro dimensioni, e due funzioni di classe $\varphi$, $\psi$ con valori in $\mathbb{Q}(\zeta_m)$. Output: $\langle \varphi, \psi \rangle$.

1. Parti da $s = 0$.
2. Per ogni classe $C$, aggiungi $|C|\,\varphi(C)\overline{\psi(C)}$ a $s$.
3. Restituisci $s/|G|$.
:::

```go file=examples/A8/characters/characters.go region=inner
m := phi[0].M
s := Int(m, 0)
for c, size := range cl.Size {
    s = s.Add(phi[c].Mul(psi[c].Conj()).Scale(big.NewRat(int64(size), 1)))
}
return s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

::: algorithm alg:chor-decompose (Decomposizione di un carattere)
Ingressi: un carattere $\chi$ e un elenco di caratteri irriducibili $\psi_1, \dots, \psi_k$. Output: le molteplicità $a_i = \langle \chi, \psi_i \rangle$, oppure fallimento.

1. Per ogni $i$, calcola $a_i$ con l'@alg:chor-inner. Segnala il fallimento se $a_i$ non è un intero maggiore o uguale a $0$.
2. Segnala il fallimento se $\chi - \sum_i a_i\psi_i$ non è $0$, perché allora l'elenco omette un carattere irriducibile di $\chi$.
3. Restituisci $a_1, \dots, a_k$.
:::

```go file=examples/A8/characters/characters.go region=decompose
mult := make([]int64, len(irr))
rest := append([]Cyc(nil), chi...)
for i, psi := range irr {
    r, ok := Inner(cl, chi, psi).Rational()
    if !ok || !r.IsInt() || r.Sign() < 0 {
        return nil, false
    }
    mult[i] = r.Num().Int64()
    for c := range rest {
        rest[c] = rest[c].Sub(psi[c].Scale(r))
    }
}
for _, v := range rest {
    if !Equal(v, Int(v.M, 0)) {
        return mult, false
    }
}
return mult, true
```

I test costruiscono $S_4$ come permutazioni dei suoi $4$ punti, dei $6$ spigoli e delle $3$ suddivisioni in coppie, e calcolano le classi. Verificano che i cinque caratteri della tabella siano ortonormali, che gli spigoli diano le molteplicità $1, 0, 1, 1, 0$, e che il carattere regolare dia $1, 1, 2, 3, 3$. Verificano anche i caratteri di $A_4$ e $C_4$ con valori in $\mathbb{Q}(\zeta_3)$ e $\mathbb{Q}(i)$.

::: check chk:chor-decompose
1. Decomponi il carattere di permutazione di $S_4$ sulle tre suddivisioni di $\{1, 2, 3, 4\}$ in due coppie.
2. Perché $\langle \chi, \chi \rangle$ deve essere un intero per ogni carattere $\chi$?
3. Un gruppo ha gradi irriducibili $1, 1, 1, 3$. Qual è il suo ordine?
:::
