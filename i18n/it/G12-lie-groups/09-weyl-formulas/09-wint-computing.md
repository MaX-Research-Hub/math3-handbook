---
title: Calcolo
source: content/G12-lie-groups/09-weyl-formulas/09-wint-computing.md
source_hash: "7f668198"
translator: agent
reviewed_by: ""
---

Un programma può memorizzare un carattere come una tabella da pesi a interi, senza errori di arrotondamento. Sia $G$ semisemplice. Memorizziamo un peso $\mu$ con i numeri $\mu(\alpha_1^\vee), \dots, \mu(\alpha_\ell^\vee)$. Allora $\rho = (1, \dots, 1)$ e $s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$.

## Caratteri

Sia $n$ la tabella di $e^{-\rho}A_{\lambda + \rho}$. Per l'@eq:wint-a-rho dobbiamo dividere per $1 - e^{-\alpha}$ per ogni $\alpha \in \Phi^+$. Se $q$ è il quoziente, allora $q(\mu) - q(\mu + \alpha) = n(\mu)$. Quindi
$$ q(\mu) = \sum_{j \ge 0} n(\mu + j\alpha) . $$ {#eq:wint-division}

::: algorithm alg:wint-character (I pesi con le loro multiplicity)
In ingresso: una base del sistema di radici e un peso dominante $\lambda$.
In uscita: la tabella di $\chi_\lambda$.

1. Trova i punti $w(\lambda + \rho)$ con i segni $\det(w)$: parti da $\lambda + \rho$ e applica gli $s_i$ finché non appare nulla di nuovo. Ogni passo cambia il segno.
2. Sia $n$ la tabella con valore $\det(w)$ in $w(\lambda + \rho) - \rho$.
3. Per ogni radice positiva $\alpha$ sostituisci $n$ con le somme @eq:wint-division.
:::

Per il @lem:wint-dominant i punti nel passo 1 sono tutti distinti, quindi i segni sono ben definiti. Dopo ogni divisione la tabella è finita: il prodotto del carattere con i fattori rimasti è una somma finita, e un quoziente per $1 - e^{-\alpha}$ con un numero finito di termini è unico. Nell'elenco `Orbit` esegue il passo 1.

```go file=examples/G12/weyl/weyl.go region=character
func (g Group) Character(lambda Weight) map[Weight]int {
    n := map[Weight]int{} // the numerator times e^(-rho)
    for x, sign := range g.Orbit(add(lambda, 1, g.rho())) {
        n[add(x, -1, g.rho())] = sign
    }
    for _, alpha := range g.PositiveRoots() {
        n = g.divide(n, alpha)
    }
    return n
}

// divide returns n/(1 - e^(-alpha)).
func (g Group) divide(n map[Weight]int, alpha Weight) map[Weight]int {
    q := map[Weight]int{}
    done := map[Weight]bool{}
    for _, x := range g.descending(n) {
        for sum := 0; !done[x]; x = add(x, -1, alpha) {
            done[x] = true
            sum += n[x] // the sum of n over x, x + alpha, x + 2 alpha, ...
            if sum == 0 {
                break
            }
            q[x] = sum
        }
    }
    return q
}
```

Le chiavi sono in ordine decrescente, quindi una somma parte dall'inizio della sua riga nella direzione $\alpha$. I test confrontano la somma delle multiplicity con il @cor:wint-dimension per $SU(n)$ con $n \le 5$, $Sp(n)$ con $n \le 4$, $SO(m)$ con $m \le 9$ e $G_2$. Per $SO(m)$ il programma verifica anche quali pesi appartengono a $X^*(T)$.

## Prodotti tensoriali

Un modo di decomporre $V(\lambda) \otimes V(\mu)$ consiste nel togliere i pesi massimi: trova un peso massimo nel prodotto dei due caratteri, sottrai il carattere della sua rappresentazione e ripeti. C'è un modo più veloce. Come nell'@eq:wint-add-box
$$ \chi_\lambda\,A_{\mu + \rho} = \sum_\nu (\dim V(\lambda)_\nu)\,A_{\mu + \nu + \rho} , $$ {#eq:wint-tensor}
perché $W$ permuta i pesi $\nu$ di $V(\lambda)$ e mantiene le multiplicity. Questa è @lem:wchf-tensor per il gruppo. Il primo membro è $\sum_\kappa n_\kappa A_{\kappa + \rho}$, dove $n_\kappa$ è la multiplicity di $V(\kappa)$ nel prodotto.

::: algorithm alg:wint-tensor (Le parti di un prodotto tensoriale)
In ingresso: pesi dominanti $\lambda$ e $\mu$.
In uscita: le multiplicity $n_\kappa$ delle $V(\kappa)$ in $V(\lambda) \otimes V(\mu)$.

1. Calcola i pesi $\nu$ di $V(\lambda)$ con le loro multiplicity $m$.
2. Per ogni $\nu$ sia $x = \mu + \nu + \rho$. Applica un $s_i$ con $x(\alpha_i^\vee) < 0$ finché non ce ne sono più, e cambia il segno ogni volta. Se qualche $x(\alpha_i^\vee)$ è $0$, allora $A_x = 0$ e $\nu$ non contribuisce.
3. Altrimenti aggiungi $\pm m$ a $n_{x - \rho}$.
:::

```go file=examples/G12/weyl/weyl.go region=tensor
func (g Group) Tensor(lambda, mu Weight) map[Weight]int {
    parts := map[Weight]int{}
    for nu, m := range g.Character(lambda) {
        x := add(add(mu, 1, nu), 1, g.rho())
        if sign := g.toChamber(&x); sign != 0 {
            x = add(x, -1, g.rho())
            parts[x] += sign * m
            if parts[x] == 0 {
                delete(parts, x)
            }
        }
    }
    return parts
}

// toChamber moves x into the open chamber and returns det(w) of the element
// that was used, or 0 if x lies on a mirror.
func (g Group) toChamber(x *Weight) int {
    sign := 1
    for i := 0; i < len(g.Cartan); i++ {
        switch {
        case x[i] == 0:
            return 0
        case x[i] < 0:
            *x = add(*x, -x[i], g.Cartan[i])
            sign, i = -sign, -1 // start again
        }
    }
    return sign
}
```

Il passo 2 termina, perché ogni $s_i$ rende $x$ maggiore nell'ordine e l'orbita è finita. Nei test tutti e due i metodi concordano per tutti i gruppi di grado al più $3$ nell'elenco e per pesi piccoli. Alcuni risultati, con le rappresentazioni denominate per le loro dimensioni:

| Gruppo | Prodotto | Parti |
| --- | --- | --- |
| $SU(3)$ | $3 \otimes 3$ | $6 + \bar3$ |
| $SU(3)$ | $3 \otimes 3 \otimes 3$ | $10 + 8 + 8 + 1$ |
| $SU(3)$ | $8 \otimes 8$ | $27 + 10 + \overline{10} + 8 + 8 + 1$ |
| $Sp(2)$ | $4 \otimes 4$ | $10 + 5 + 1$ |
| $G_2$ | $7 \otimes 7$ | $27 + 14 + 7 + 1$ |

## Schemi e medie

Il file `unitary.go` elenca gli schemi con una data prima riga. Per tutte le $66$ partizioni $\lambda$ di numeri fino a $6$ in al più $n$ parti, con $n = 2, 3, 4$, danno le stesse multiplicity dell'@alg:wint-character. La funzione `Moment` calcola $M_k(n)$ dall'@eq:wint-paths e i suoi valori riempiono la tabella della Sezione 9.1. Il test conta anche le permutazioni di $k$ elementi che non hanno una sottosuccessione crescente più lunga di $n$. Le due tabelle coincidono e l'Esercizio 15 spiega il perché.

::: check chk:wint-computing
1. Esegui @alg:wint-character a mano per $SU(2)$ e $\lambda = m\frac\alpha2$.
2. Esegui @alg:wint-tensor per $SU(3)$ e $V(1, 0) \otimes V(1, 0)$.
3. Perché conviene prendere i pesi della rappresentazione più piccola nell'@alg:wint-tensor?
:::
