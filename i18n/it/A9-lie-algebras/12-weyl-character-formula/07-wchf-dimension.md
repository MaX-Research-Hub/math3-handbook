---
title: La formula di Weyl per la dimensione
source: content/A9-lie-algebras/12-weyl-character-formula/07-wchf-dimension.md
source_hash: "82e1191a"
translator: agent
reviewed_by: ""
---

La dimensione di $L(\lambda)$ è la somma dei coefficienti del suo carattere. Quindi vogliamo porre $e^\mu = 1$ per ogni $\mu$ nella formula dei caratteri. Ma allora entrambe le somme alternate diventano $0$, perché $W$ ha tanti elementi con segno $+$ quanti con segno $-$. Aggiriamo la difficoltà avvicinandoci a questo valore nella direzione di $\rho$.

::: theorem thm:wchf-dimension (Formula di Weyl per la dimensione) {lean="none: needs the Weyl character formula, which Mathlib does not have"}
Sia $\lambda \in \Lambda^+$. Allora
$$ \dim L(\lambda) = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{\langle\lambda + \rho, \alpha\rangle}{\langle\rho, \alpha\rangle} . $$ {#eq:wchf-dimension}
:::

::: proof
Questa è la **formula di Weyl per la dimensione**. L'idea è sostituire $e^\mu$ con il numero $e^{t(\mu, \rho)}$. Con questa scelta speciale entrambe le somme alternate diventano prodotti, per l'identità del denominatore. Poi facciamo tendere $t$ a $0$.

*Due omomorfismi.* Per $\nu \in E$ e $t \in \mathbb{R}$ sia $\psi_{\nu,t} : \mathbb{Z}[\tfrac12\Lambda] \to \mathbb{R}$ l'omomorfismo di anelli con $\psi_{\nu,t}(e^\mu) = e^{t(\mu, \nu)}$, dove ora il secondo membro è un valore della funzione esponenziale. Esiste, poiché $e^{t(\mu + \mu', \nu)} = e^{t(\mu, \nu)}e^{t(\mu', \nu)}$. Sia $\nu \in \Lambda$. La forma è invariante rispetto a $W$, e $\varepsilon(w) = \varepsilon(w^{-1})$. Quindi
$$ \psi_{\rho,t}(A_\nu) = \sum_{w \in W} \varepsilon(w)e^{t(w\nu, \rho)} = \sum_{w \in W} \varepsilon(w^{-1})e^{t(w^{-1}\rho, \nu)} = \psi_{\nu,t}(A_\rho) . $$
Applichiamo $\psi_{\nu,t}$ all'identità del denominatore:
$$ \psi_{\rho,t}(A_\nu) = \prod_{\alpha \in \Phi^+} \bigl(e^{t(\nu, \alpha)/2} - e^{-t(\nu, \alpha)/2}\bigr) . $$ {#eq:wchf-specialized}

*Il quoziente.* Applichiamo $\psi_{\rho,t}$ a $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$ e usiamo l'@eq:wchf-specialized per $\nu = \rho$ e per $\nu = \lambda + \rho$. Per $\alpha \in \Phi^+$ si ha $(\rho, \alpha) > 0$. Quindi per $t \neq 0$ nessun fattore di $\psi_{\rho,t}(A_\rho)$ è $0$, e possiamo dividere:
$$ \sum_{\mu} m_\lambda(\mu)\, e^{t(\mu, \rho)} = \prod_{\alpha \in \Phi^+} \frac{e^{t(\lambda + \rho, \alpha)/2} - e^{-t(\lambda + \rho, \alpha)/2}}{e^{t(\rho, \alpha)/2} - e^{-t(\rho, \alpha)/2}} . $$ {#eq:wchf-principal}

*Il limite.* Il primo membro è una somma finita di funzioni continue di $t$. Per $t \to 0$ tende a $\sum_\mu m_\lambda(\mu) = \dim L(\lambda)$. Per $a$ reale il quoziente $(e^{ta/2} - e^{-ta/2})/t$ tende ad $a$. Quindi ogni fattore a destra tende a $(\lambda + \rho, \alpha)/(\rho, \alpha)$. La seconda forma del prodotto segue moltiplicando numeratore e denominatore per $2/(\alpha, \alpha)$.
:::

La direzione è importante per la dimostrazione. Una direzione $\nu$ con $(\nu, \alpha) = 0$ per una certa radice $\alpha$ renderebbe il denominatore $0$ per ogni $t$. Il vettore $\rho$ appartiene alla camera fondamentale, e dà un prodotto in entrambe le somme.

## Rango due

Sia $\alpha = \sum_j a_j\alpha_j$ una radice positiva e sia $\lambda = \sum p_j\omega_j$. Poniamo $d_j = \tfrac12(\alpha_j, \alpha_j)$. Allora $(\omega_j, \alpha_j) = d_j$ e $(\omega_i, \alpha_j) = 0$ per $i \neq j$, quindi
$$ (\lambda + \rho, \alpha) = \sum_{j=1}^{\ell} (p_j + 1)a_jd_j . $$ {#eq:wchf-pairing}

::: example ex:wchf-dimension-rank-two (Tre formule)
Scriviamo $A = a + 1$ e $B = b + 1$ per $\lambda = (a, b)$.

- $A_2$: tutti i $d_j$ sono uguali, e le radici danno $A$, $B$ e $A + B$. Per $\lambda = 0$ questi sono $1$, $1$, $2$. Quindi $\dim L(a, b) = \tfrac12AB(A + B)$, il che dimostra l'@eq:wchf-sl3-dimension.
- $B_2$: $d_1 = 2$ e $d_2 = 1$. Le radici $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$ danno $2A$, $B$, $2A + B$ e $2A + 2B$. Quindi
$$ \dim L(a, b) = \tfrac16AB(A + B)(2A + B) . $$
- $G_2$: $d_1 = 1$ e $d_2 = 3$. Le radici $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ e $3\alpha_1 + 2\alpha_2$ danno
$$ \dim L(a, b) = \tfrac1{120}AB(A + B)(A + 2B)(A + 3B)(2A + 3B) . $$ {#eq:wchf-g2-dimension}

Per $B_2$ questo dà $\dim L(1, 0) = 5$, $\dim L(0, 1) = 4$ e $\dim L(0, 2) = 10$. Questi sono il modulo naturale, il modulo spin e il modulo aggiunto di $\mathfrak{so}_5$. La formula dà anche $\dim L(1, 1) = 16$ e $\dim L(2, 0) = 14$. Per $G_2$ otteniamo $7$, $14$, $27$ e $64$ in $(1, 0)$, $(0, 1)$, $(2, 0)$ e $(1, 1)$. La @fig:wchf-g2-27 mostra i pesi del modulo di dimensione $27$.
:::

::: figure fig:wchf-g2-27 {fig=a9-wchf-g2-27 width=0.8}
I $19$ pesi del modulo $L(2, 0)$ di $G_2$ con le loro molteplicità. Le radici corte raddoppiate e le radici lunghe hanno molteplicità $1$, le radici corte hanno molteplicità $2$, e $0$ ha molteplicità $3$. La dimensione è $6 + 6 + 6 \cdot 2 + 3 = 27$.
:::

Per $\mathfrak{sl}_n$ sia $\lambda + \rho = \sum l_i\varepsilon_i$ con $l_1 > \dots > l_n$. Allora $\langle\lambda + \rho, \varepsilon_i - \varepsilon_j\rangle = l_i - l_j$ e $\langle\rho, \varepsilon_i - \varepsilon_j\rangle = j - i$. Quindi
$$ \dim L(\lambda) = \prod_{1 \leq i < j \leq n} \frac{l_i - l_j}{j - i} . $$ {#eq:wchf-sl-n-dimension}

## Le algebre eccezionali

::: algorithm alg:wchf-dimension (Formula di Weyl per la dimensione)
Ingressi: gli interi $\langle\alpha_i, \alpha_j\rangle$ e un peso dominante $\lambda = \sum p_j\omega_j$. Uscita: $\dim L(\lambda)$.

1. Trova le radici positive $\alpha = \sum a_j\alpha_j$ e i numeri $d_j$ a meno di un fattore comune.
2. Per ogni $\alpha$ calcola $\sum (p_j + 1)a_jd_j$ e $\sum a_jd_j$, e moltiplica i loro quozienti.
:::

```go file=examples/A9/characters/characters.go region=dimension
d := big.NewRat(1, 1)
for _, alpha := range s.positive {
    numerator, denominator := 0, 0
    for j, a := range alpha {
        numerator += (lambda[j] + 1) * a * s.lengths[j] // (lambda + rho, alpha)
        denominator += a * s.lengths[j]                 // (rho, alpha)
    }
    d.Mul(d, big.NewRat(int64(numerator), int64(denominator)))
}
return d
```

Il prodotto è un intero, ma i prodotti parziali possono non esserlo. Perciò il programma usa le frazioni. Dà le dimensioni dei moduli $L(\omega_i)$ per le cinque algebre eccezionali nella @fig:wchf-dimensions, con la numerazione del Capitolo 9.

::: figure fig:wchf-dimensions {fig=a9-wchf-dimensions width=0.98}
Le dimensioni dei moduli $L(\omega_i)$ delle algebre di Lie semplici eccezionali. Ogni numero si trova nel vertice $i$ del diagramma di Dynkin, e il numero piccolo è $i$. I vertici contrassegnati appartengono ai moduli aggiunti, di dimensioni $14$, $52$, $78$, $133$ e $248$.
:::

I più piccoli moduli non banali hanno dimensioni $7$, $26$, $27$, $56$ e $248$, per $G_2$, $F_4$, $E_6$, $E_7$ ed $E_8$. I primi quattro appartengono a $\omega_1$ di $G_2$, $\omega_4$ di $F_4$, $\omega_1$ e $\omega_6$ di $E_6$, e $\omega_7$ di $E_7$. Per $E_8$ il più piccolo è il modulo aggiunto, con peso massimo $\omega_8$. Il successivo modulo fondamentale è $L(\omega_1)$, di dimensione $3875$. Questi sono valori nei pesi fondamentali, e sono sufficienti: se $\lambda = \lambda' + \omega_i$ con $\lambda' \in \Lambda^+$, allora ogni fattore dell'@eq:wchf-dimension per $\lambda$ è almeno il fattore per $\omega_i$.

::: check chk:wchf-dimension
1. Trova la dimensione di $L(3, 0)$ per $G_2$.
2. Per $\mathfrak{sl}_2$ scrivi la formula del teorema e l'@eq:wchf-principal.
3. Come dipende $\dim L(k\rho)$ dall'intero $k \geq 0$?
:::
