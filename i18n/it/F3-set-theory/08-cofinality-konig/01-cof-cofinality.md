---
title: Cofinalità
source: content/F3-set-theory/08-cofinality-konig/01-cof-cofinality.md
source_hash: "4708f0bc"
translator: agent
reviewed_by: ""
---

Alcuni sottoinsiemi di un ordinale $\alpha$ arrivano fino in cima ad $\alpha$, altri si fermano prima. La cofinalità di $\alpha$ è il minimo tipo d'ordine di un sottoinsieme che arriva in cima.

::: definition def:cof-cofinal (Sottoinsieme cofinale)
Sia $\alpha$ un ordinale. Un sottoinsieme $X \subseteq \alpha$ è un **sottoinsieme cofinale** di $\alpha$ se per ogni $\beta < \alpha$ esiste un $\gamma \in X$ con $\beta \le \gamma$. Una funzione a valori in $\alpha$ è cofinale in $\alpha$ se la sua immagine è un sottoinsieme cofinale di $\alpha$.
:::

::: lean def:cof-cofinal
:::

Quindi $X$ è cofinale in $\alpha$ quando nessun elemento di $\alpha$ sta sopra tutto $X$. L'insieme vuoto è cofinale in $0$. Se $\alpha = \beta + 1$, un sottoinsieme di $\alpha$ è cofinale esattamente quando contiene $\beta$. Se $\alpha$ è un limite, un sottoinsieme $X$ è cofinale esattamente quando $\sup X = \alpha$.

::: definition def:cof-cofinality (Cofinalità)
La **cofinalità** di un ordinale $\alpha$, scritta $\operatorname{cf} \alpha$, è il minimo tipo d'ordine di un sottoinsieme cofinale di $\alpha$.
:::

::: lean def:cof-cofinality
:::

L'ordinale $\alpha$ è un sottoinsieme cofinale di sé stesso, quindi $\operatorname{cf} \alpha \le \alpha$. Se $X$ è un sottoinsieme cofinale di tipo $\operatorname{cf} \alpha$, l'enumerazione di $X$ in ordine crescente è un'applicazione cofinale strettamente crescente da $\operatorname{cf} \alpha$ ad $\alpha$.

::: example ex:cof-small (Cofinalità piccole)
1. $\operatorname{cf} 0 = 0$, poiché $\emptyset$ è cofinale in $0$.
2. $\operatorname{cf} (\beta + 1) = 1$, poiché $\{\beta\}$ è cofinale e un sottoinsieme cofinale di $\beta + 1$ non è vuoto.
3. $\operatorname{cf} \omega = \omega$. Un sottoinsieme finito non vuoto di $\omega$ ha un elemento massimo $n$, e $n + 1$ sta sopra di esso. Quindi ogni sottoinsieme cofinale di $\omega$ è infinito, e il suo tipo d'ordine è $\omega$.
4. $\operatorname{cf} (\omega + \omega) = \omega$. L'insieme $\{\omega + n : n < \omega\}$ è cofinale, e un insieme finito non è cofinale, come al punto 3.
5. $\operatorname{cf} \omega_\omega = \omega$. L'insieme $\{\omega_n : n < \omega\}$ è cofinale in $\omega_\omega$, poiché $\omega_\omega$ è l'estremo superiore degli $\omega_n$.
:::

La @fig:cof-cofinal mostra il punto 4. L'ordinale $\omega + \omega$ ha molti sottoinsiemi cofinali, e ciascuno di essi ha tipo d'ordine $\omega$ o maggiore.

::: figure fig:cof-cofinal {fig=f3-cof-cofinal width=0.85}
L'ordinale $\omega + \omega$. I punti $\omega + 2n$, in colore, formano un sottoinsieme cofinale di tipo d'ordine $\omega$. Il primo blocco $\omega$ non è cofinale, perché $\omega$ sta sopra tutto il blocco.
:::

Un'applicazione cofinale può non essere crescente. Il lemma seguente trasforma qualsiasi applicazione cofinale in un sottoinsieme cofinale di tipo non maggiore.

::: lemma lem:cof-any-map (Un'applicazione cofinale determina un sottoinsieme cofinale)
Siano $\beta$ e $\alpha$ ordinali. Se una funzione $h : \beta \to \alpha$ è cofinale in $\alpha$, allora $\operatorname{cf} \alpha \le \beta$.
:::

::: proof
Diciamo che $\xi < \beta$ è un record se $h(\eta) < h(\xi)$ per ogni $\eta < \xi$, e sia $R$ l'insieme dei record. L'applicazione $h$ è strettamente crescente su $R$. Quindi $h[R]$ ha il tipo d'ordine di $R$, che è al più $\beta$, poiché $R \subseteq \beta$.

Mostriamo che $h[R]$ è cofinale in $\alpha$. Sia $\gamma < \alpha$. Esiste un qualche $\xi$ tale che $h(\xi) \ge \gamma$, poiché $h$ è cofinale. Prendiamo il più piccolo $\xi$ di questo tipo. Per ogni $\eta < \xi$ si ha $h(\eta) < \gamma \le h(\xi)$, quindi $\xi$ è un record, e $h(\xi) \in h[R]$ è maggiore o uguale a $\gamma$. Quindi $\operatorname{cf} \alpha$ è al più il tipo di $h[R]$, e questo è al più $\beta$.
:::

::: lean lem:cof-any-map
:::

::: proposition prop:cof-cof-cof (La cofinalità è un cardinale)
Sia $\alpha$ un ordinale.

1. $\operatorname{cf} \alpha$ è un cardinale.
2. $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$.
3. Se $\alpha$ è un limite, allora $\operatorname{cf} \alpha \ge \omega$.
:::

::: proof
1. Sia $\theta = \operatorname{cf} \alpha$, e sia $f : \theta \to \alpha$ strettamente crescente e cofinale. Sia $g : |\theta| \to \theta$ una biiezione. L'applicazione $f \circ g$ ha la stessa immagine di $f$, quindi è cofinale in $\alpha$, e il @lem:cof-any-map dà $\theta \le |\theta|$. Quindi $\theta = |\theta|$, e $\theta$ è un cardinale.
2. Questo è l'@exr:cof-cof-cof.
3. Un sottoinsieme finito non vuoto di un limite $\alpha$ ha un elemento massimo $\gamma$, e $\gamma + 1 < \alpha$ sta sopra di esso. Quindi un sottoinsieme cofinale di $\alpha$ è infinito.
:::

::: lean prop:cof-cof-cof
:::

Per un cardinale $\kappa$, scriviamo $\operatorname{cf} \kappa$ per la cofinalità di $\kappa$ come ordinale, l'ordinale iniziale del Capitolo 6. Per il punto 1, $\operatorname{cf} \kappa$ è un cardinale, e $\operatorname{cf} \kappa \le \kappa$.

## Ordinali minori di epsilon zero

Ogni ordinale $\alpha < \varepsilon_0$ ha una forma normale (@thm:oar-cantor-normal-form), e l'ultimo termine della forma normale determina la cofinalità. Scrivi un $\alpha$ non nullo come $\alpha = \beta + \omega^\gamma$, dove $\omega^\gamma$ è una copia dell'ultimo termine. Se $\gamma = 0$, allora $\alpha = \beta + 1$ è un successore, e $\operatorname{cf} \alpha = 1$. Se $\gamma > 0$, allora $\alpha$ è un limite, e i termini $\alpha[n]$ seguenti formano una successione cofinale:

$$\alpha[n] = \beta + \omega^\delta \cdot n \text{ se } \gamma = \delta + 1, \qquad \alpha[n] = \beta + \omega^{\gamma[n]} \text{ se } \gamma \text{ è un limite}.$$

Per $\gamma = \delta + 1$, l'ordinale $\omega^{\delta + 1} = \omega^\delta \cdot \omega$ è l'estremo superiore degli $\omega^\delta \cdot n$. Per un $\gamma$ limite, l'ordinale $\omega^\gamma$ è l'estremo superiore degli $\omega^\xi$ con $\xi < \gamma$ (@def:oar-exponentiation), e i $\gamma[n]$ sono cofinali in $\gamma$, per induzione su $\gamma$. L'addizione è continua nel suo argomento destro, quindi in entrambi i casi gli $\alpha[n]$ sono cofinali in $\alpha$. Quindi $\operatorname{cf} \alpha = \omega$ per ogni limite $\alpha < \varepsilon_0$.

::: algorithm alg:cof-ordinal (Cofinalità sotto epsilon zero)
Dati: un ordinale $\alpha < \varepsilon_0$ in forma normale. Risultato: $\operatorname{cf} \alpha$, e per un $\alpha$ limite i termini $\alpha[n]$ di una successione cofinale.

1. Se $\alpha = 0$, restituisci $0$. Se l'ultimo esponente di $\alpha$ è $0$, restituisci $1$.
2. Altrimenti restituisci $\omega$. Calcola $\alpha[n]$ con le due regole qui sopra, e applicale di nuovo a $\gamma$ quando $\gamma$ è un limite.
:::

Il codice Go usa il pacchetto `cnf` del Capitolo 5 per le forme normali.

```go file=examples/F3/cof/cof.go region=cof
// Cof returns the cofinality of a below ε₀: 0 for 0, 1 for a successor and ω for a limit.
func Cof(a cnf.Ord) cnf.Ord {
    switch {
    case a.IsZero():
        return cnf.Nat(0)
    case a.IsSucc():
        return cnf.Nat(1)
    default:
        return cnf.Omega()
    }
}

// Seq returns term n of a cofinal sequence of the limit a. Write a = β + ω^γ. Then term n is β + ω^δ·n when
// γ = δ + 1, and β + ω^(γ[n]) when γ is a limit, where γ[n] is term n of the sequence of γ.
func Seq(a cnf.Ord, n uint64) cnf.Ord {
    last := a[len(a)-1]
    beta := append(cnf.Ord{}, a[:len(a)-1]...)
    if last.Coef > 1 {
        beta = append(beta, cnf.Term{Exp: last.Exp, Coef: last.Coef - 1})
    }
    g := last.Exp
    if g.IsSucc() {
        if n == 0 {
            return beta
        }
        return cnf.Add(beta, cnf.Ord{{Exp: pred(g), Coef: n}})
    }
    return cnf.Add(beta, cnf.OmegaPow(Seq(g, n)))
}

// pred returns δ for a successor γ = δ + 1.
func pred(g cnf.Ord) cnf.Ord {
    d := append(cnf.Ord{}, g[:len(g)-1]...)
    if c := g[len(g)-1].Coef; c > 1 {
        d = append(d, cnf.Term{Coef: c - 1})
    }
    return d
}
```

Ad esempio, $\alpha = \omega^2 \cdot 3$ ha $\beta = \omega^2 \cdot 2$ e $\gamma = 2$, quindi $\alpha[n] = \omega^2 \cdot 2 + \omega \cdot n$. Per $\alpha = \omega^\omega$, $\alpha[n] = \omega^n$. I test verificano la cofinalità delle forme normali del Capitolo 5. Per 3000 forme normali casuali, verificano che i termini $\alpha[n]$ stiano sotto $\alpha$, crescano e superino ogni ordinale casuale minore.

::: check chk:cof-cofinality
1. Trova $\operatorname{cf} (\omega \cdot 3 + 2)$, $\operatorname{cf} \omega^2$ e $\operatorname{cf} (\omega^\omega + \omega^2)$.
2. Quali sottoinsiemi di $\omega + 1$ sono cofinali?
3. L'insieme dei numeri pari è cofinale in $\omega$? E quello dei numeri primi?
:::
