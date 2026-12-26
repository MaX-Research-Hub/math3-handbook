---
title: La copia di $\mathfrak{sl}_2$ di una radice
source: content/A9-lie-algebras/06-root-space-decomposition/06-rtsp-sl2.md
source_hash: "84fbbccc"
translator: agent
reviewed_by: ""
---

In $\mathfrak{sl}_3$ le matrici $E_{12}$, $E_{21}$ e $E_{11} - E_{22}$ generano una copia di $\mathfrak{sl}_2$. Appartiene alla coppia di radici $\pm(\varepsilon_1 - \varepsilon_2)$. Questa sezione trova una copia simile per ogni radice di $L$, e poi studia $L$ come modulo di tale copia.

## Una radice e la sua opposta

Ricordiamo dal @cor:rtsp-form-on-h l'elemento $t_\lambda \in H$ tale che $\kappa(t_\lambda, h) = \lambda(h)$ per ogni $h \in H$.

::: lemma lem:rtsp-root-facts (Prime proprietà delle radici)
Sia $\Phi$ l'insieme delle radici di $L$ rispetto a $H$.

1. $\Phi$ genera $H^*$.
2. Se $\alpha \in \Phi$, allora $-\alpha \in \Phi$.
3. Se $\alpha \in \Phi$, $x \in L_\alpha$ e $y \in L_{-\alpha}$, allora $[x, y] = \kappa(x, y)t_\alpha$. Quindi $[L_\alpha, L_{-\alpha}] = \mathbb{C}t_\alpha$.
4. Se $\alpha \in \Phi$, allora $\alpha(t_\alpha) = \kappa(t_\alpha, t_\alpha) \neq 0$.
:::

::: proof
1. Se $\Phi$ non genera $H^*$, allora esiste $h \neq 0$ in $H$ con $\alpha(h) = 0$ per ogni $\alpha \in \Phi$. Allora $h$ commuta con $H$ e con ogni $L_\alpha$, quindi $h$ appartiene al centro di $L$. Il centro di un'algebra semisemplice è $0$ (@prop:nsol-no-abelian), una contraddizione.

2. Per la @prop:rtsp-orthogonality, $\dim L_{-\alpha} = \dim L_\alpha \neq 0$.

3. Per la @prop:rtsp-decomposition, $[x, y] \in H$. Sia $h \in H$. La forma è invariante, quindi
$$ \kappa(h, [x, y]) = \kappa([h, x], y) = \alpha(h)\kappa(x, y) = \kappa(h, t_\alpha)\kappa(x, y) = \kappa(h, \kappa(x, y)t_\alpha) . $$
La restrizione di $\kappa$ a $H$ è non degenere, quindi $[x, y] = \kappa(x, y)t_\alpha$. Ciò mostra che $[L_\alpha, L_{-\alpha}] \subseteq \mathbb{C}t_\alpha$. Per $x \neq 0$ in $L_\alpha$ esiste $y \in L_{-\alpha}$ con $\kappa(x, y) \neq 0$ (@prop:rtsp-orthogonality). Quindi i due spazi sono uguali.

4. L'uguaglianza è la definizione di $t_\alpha$ con $h = t_\alpha$. Supponiamo che $\alpha(t_\alpha) = 0$. Scegliamo $x \in L_\alpha$ e $y \in L_{-\alpha}$ con $\kappa(x, y) = 1$. Allora $[x, y] = t_\alpha$, $[t_\alpha, x] = \alpha(t_\alpha)x = 0$ e $[t_\alpha, y] = -\alpha(t_\alpha)y = 0$. Quindi $K = \mathbb{C}x + \mathbb{C}y + \mathbb{C}t_\alpha$ è una sottoalgebra con $[K, K] = \mathbb{C}t_\alpha$ e $[K, [K, K]] = 0$. È risolubile, e lo è anche $\operatorname{ad}_L K$. Per il @cor:nsol-triangular, $L$ ha una base in cui tutti gli $\operatorname{ad} z$ con $z \in K$ sono triangolari superiori. Allora $\operatorname{ad} t_\alpha = [\operatorname{ad} x, \operatorname{ad} y]$ è triangolare superiore con diagonale $0$, quindi è nilpotente. Ma $t_\alpha \in H$, quindi $\operatorname{ad} t_\alpha$ è anche diagonalizzabile. Dunque $\operatorname{ad} t_\alpha = 0$ e $t_\alpha$ appartiene al centro, che è $0$. Ciò contraddice $\alpha \neq 0$.
:::

::: lean lem:rtsp-root-facts
:::

Quindi per una radice $\alpha$ possiamo dividere per $\alpha(t_\alpha)$.

::: definition def:rtsp-coroot (Coradici)
Sia $\alpha \in \Phi$. La **coradice** di $\alpha$ è l'elemento
$$ h_\alpha = \frac{2}{\kappa(t_\alpha, t_\alpha)}\,t_\alpha \in H . $$ {#eq:rtsp-coroot}
:::

::: lean def:rtsp-coroot
:::

Il fattore rende $\alpha(h_\alpha) = 2$, come per $h$ ed $e$ in $\mathfrak{sl}_2$. Poiché $t_{-\alpha} = -t_\alpha$, si ha $h_{-\alpha} = -h_\alpha$. La coradice è l'unico elemento della retta $[L_\alpha, L_{-\alpha}]$ su cui $\alpha$ vale $2$. Ciò fornisce un modo per calcolarla senza la forma di Killing.

::: theorem thm:rtsp-sl2-of-root (La copia di $\mathfrak{sl}_2$ di una radice)
Sia $\alpha \in \Phi$ e sia $e_\alpha \in L_\alpha$ non nullo. Allora esiste $f_\alpha \in L_{-\alpha}$ tale che
$$ [h_\alpha, e_\alpha] = 2e_\alpha, \qquad [h_\alpha, f_\alpha] = -2f_\alpha, \qquad [e_\alpha, f_\alpha] = h_\alpha . $$ {#eq:rtsp-triple}
Quindi $S_\alpha = \mathbb{C}e_\alpha \oplus \mathbb{C}h_\alpha \oplus \mathbb{C}f_\alpha$ è una sottoalgebra di $L$ isomorfa a $\mathfrak{sl}_2(\mathbb{C})$.
:::

::: proof
Per la @prop:rtsp-orthogonality esiste $y \in L_{-\alpha}$ con $\kappa(e_\alpha, y) \neq 0$. Moltiplichiamo $y$ per un numero per ottenere $f_\alpha$ con $\kappa(e_\alpha, f_\alpha) = 2/\kappa(t_\alpha, t_\alpha)$. Per il punto 3 del @lem:rtsp-root-facts, $[e_\alpha, f_\alpha] = \kappa(e_\alpha, f_\alpha)t_\alpha = h_\alpha$. Le altre due equazioni valgono poiché $\alpha(h_\alpha) = 2$, e $e_\alpha$ e $f_\alpha$ sono vettori radice per $\alpha$ e $-\alpha$. I tre elementi non sono $0$ e appartengono a tre addendi diversi dell'@eq:rtsp-decomposition, quindi sono linearmente indipendenti. Le equazioni sono quelle di $e, h, f$ in $\mathfrak{sl}_2$.
:::

::: lean thm:rtsp-sl2-of-root
:::

Quindi ogni radice dà una [[sl2-triple|terna $\mathfrak{sl}_2$]] in $L$. In $\mathfrak{sl}_n$ la radice $\alpha = \varepsilon_i - \varepsilon_j$ ha la terna
$$ e_\alpha = E_{ij}, \qquad f_\alpha = E_{ji}, \qquad h_\alpha = E_{ii} - E_{jj} . $$ {#eq:rtsp-sln-triple}
La @fig:rtsp-sl2-of-root mostra le tre copie in $\mathfrak{sl}_3$.

::: figure fig:rtsp-sl2-of-root {fig=a9-rtsp-sl2-of-root width=0.85}
Le tre copie di $\mathfrak{sl}_2$ in $\mathfrak{sl}_3$ per le coppie di radici $\pm(\varepsilon_1 - \varepsilon_2)$, $\pm(\varepsilon_2 - \varepsilon_3)$ e $\pm(\varepsilon_1 - \varepsilon_3)$. Ciascun pannello evidenzia le quattro posizioni della matrice che la copia utilizza.
:::

::: example ex:rtsp-coroot-sl3 (Coradici in $\mathfrak{sl}_3$)
Per $\alpha = \varepsilon_1 - \varepsilon_2$ abbiamo trovato $t_\alpha = \tfrac16(E_{11} - E_{22})$ nell'@ex:rtsp-t-sl3. Quindi $\kappa(t_\alpha, t_\alpha) = \alpha(t_\alpha) = \tfrac13$, e $h_\alpha = 6t_\alpha = E_{11} - E_{22}$. Ciò è coerente con l'@eq:rtsp-sln-triple. Qui $\kappa(e_\alpha, f_\alpha) = 6\operatorname{tr}(E_{12}E_{21}) = 6 = 2/\tfrac13$, come nella dimostrazione.

Le coradici di $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$ e $\varepsilon_1 - \varepsilon_3$ sono $\operatorname{diag}(1, -1, 0)$, $\operatorname{diag}(0, 1, -1)$ e $\operatorname{diag}(1, 0, -1)$. Qui il terzo è la somma dei primi due. Nella Sezione 6.9 incontreremo una radice $\alpha + \beta$ con $h_{\alpha + \beta} \neq h_\alpha + h_\beta$.
:::

## Gli spazi delle radici sono rette

Ora $L$ è un modulo di $S_\alpha$, tramite $\operatorname{ad}$. Conosciamo tutti questi moduli: sono somme dei moduli $V(m)$. In $V(m)$ gli autovalori di $h$ sono $m, m - 2, \dots, -m$, ciascuno con molteplicità $1$ (@thm:sltw-classification). Applichiamo ciò alla parte di $L$ che appartiene alla retta di $\alpha$.

::: theorem thm:rtsp-dim-one (Gli spazi delle radici sono rette, e gli unici multipli sono $\pm\alpha$)
Sia $\alpha \in \Phi$.

1. $\dim L_\alpha = 1$.
2. Se $c \in \mathbb{C}$ e $c\alpha \in \Phi$, allora $c = 1$ oppure $c = -1$.
:::

::: proof
Siano $e_\alpha, h_\alpha, f_\alpha$ e $S_\alpha$ come nel @thm:rtsp-sl2-of-root, per una scelta di $e_\alpha$. Sia $M$ la somma diretta di tutti gli spazi di peso $L_{c\alpha}$ con $c \in \mathbb{C}$. Per $c = 0$ questo spazio è $H$, e solo un numero finito di spazi non è $0$. Per la @prop:rtsp-additive, $\operatorname{ad} e_\alpha$ manda $L_{c\alpha}$ in $L_{(c + 1)\alpha}$ e $\operatorname{ad} f_\alpha$ lo manda in $L_{(c - 1)\alpha}$. Quindi $M$ è un $S_\alpha$-modulo. Su $L_{c\alpha}$ l'elemento $h_\alpha$ agisce come $c\alpha(h_\alpha) = 2c$. Gli autovalori di $h_\alpha$ su $M$ sono interi, quindi $2c \in \mathbb{Z}$ ogni volta che $c\alpha$ è una radice. L'autospazio per $0$ è $H$.

*Due sottomoduli che conosciamo.* Sia $H' = \ker\alpha \subseteq H$, di dimensione $\dim H - 1$. Per $h \in H'$ si ha $[h, e_\alpha] = \alpha(h)e_\alpha = 0$, $[h, f_\alpha] = 0$ e $[h, h_\alpha] = 0$. Quindi $S_\alpha$ agisce su $H'$ come $0$, e $H'$ è un sottomodulo. Il secondo sottomodulo è $S_\alpha$. Poiché $\alpha(h_\alpha) = 2$, $h_\alpha \notin H'$. Quindi la somma $H' \oplus S_\alpha$ è diretta, e contiene $H = H' \oplus \mathbb{C}h_\alpha$.

*Il resto ha solo pesi dispari.* Per la completa riducibilità (@prop:sltw-complete-reducibility) esiste un sottomodulo $N$ con $M = H' \oplus S_\alpha \oplus N$. L'autospazio di $h_\alpha$ su $M$ per $0$ è $H$, ed esso appartiene a $H' \oplus S_\alpha$. Quindi $0$ non è un autovalore di $h_\alpha$ su $N$. Ciascun $V(m)$ con $m$ pari ha l'autovalore $0$. Quindi $N$ è una somma di moduli $V(m)$ con $m$ dispari, e ha solo autovalori dispari.

*La conclusione.* L'autovalore $2$ di $h_\alpha$ su $M$ appartiene a $L_\alpha$. Non compare in $N$ né in $H'$, quindi $L_\alpha = \mathbb{C}e_\alpha$. Questo è il punto 1. L'autovalore $4$ appartiene a $L_{2\alpha}$, e non compare in nessuno tra $H'$, $S_\alpha$, $N$. Quindi $2\alpha$ non è una radice. Abbiamo dimostrato ciò per ogni radice $\alpha$: il doppio di una radice non è mai una radice. Quindi $\tfrac12\alpha$ non è una radice, perché il suo doppio è la radice $\alpha$. Ciò significa che l'autovalore $1$, che appartiene a $L_{\alpha/2}$, non compare su $M$. Ma ogni $V(m)$ con $m$ dispari ha l'autovalore $1$. Quindi $N = 0$ e $M = H' \oplus S_\alpha = H \oplus \mathbb{C}e_\alpha \oplus \mathbb{C}f_\alpha$. Le uniche radici tra i multipli $c\alpha$ sono $\alpha$ e $-\alpha$.
:::

::: lean thm:rtsp-dim-one
:::

Il teorema ha due conseguenze immediate. La prima è $\dim L = \dim H + |\Phi|$, con $|\Phi|$ pari. La seconda è che la terna di una radice è unica a meno di un fattore: $e_\alpha$ può essere moltiplicato per un numero $c \neq 0$, e allora $f_\alpha$ viene diviso per $c$. Quindi la sottoalgebra $S_\alpha$ dipende solo da $\alpha$, e $S_{-\alpha} = S_\alpha$.

## Calcolo delle radici e delle coradici

::: algorithm alg:rtsp-root-spaces (Radici, terne e coradici)
Ingressi: gli spazi di peso dell'@alg:rtsp-weights per un'algebra semisemplice $L \subseteq \mathfrak{gl}_n$ e una sottoalgebra torale massimale $H$ di matrici diagonali. Uscita: per ogni radice $\alpha$ una terna $e, f, h_\alpha$.

1. Escludi il peso $0$. Ciascun altro peso $\alpha$ è una radice.
2. Prendi i vettori di base singoli $e$ di $L_\alpha$ e $f$ di $L_{-\alpha}$. Se uno degli spazi non è una retta, segnala un errore nei dati.
3. Calcola $c = [e, f] = ef - fe$ e il numero $\alpha(c)$ da $[c, e] = \alpha(c)e$.
4. Restituisci $e$, $f$ e $h_\alpha = \tfrac{2}{\alpha(c)}\,c$.
:::

Nel passo 3, $c = \kappa(e, f)t_\alpha$ con $\kappa(e, f) \neq 0$, poiché le due rette sono accoppiate. Quindi $\alpha(c) \neq 0$, e $h_\alpha$ è l'elemento della retta con $\alpha(h_\alpha) = 2$. Il programma conserva la diagonale di $h_\alpha$.

```go file=examples/A9/roots/roots.go region=roots
for _, s := range spaces {
    if s.Weight.isZero() {
        continue
    }
    t := spaces[s.Weight.Neg().key()]
    if t == nil || len(s.Basis) != 1 || len(t.Basis) != 1 {
        return nil, fmt.Errorf("roots: the weight %v has no line, or its negative has none", s.Weight)
    }
    e, f := s.Basis[0], t.Basis[0]
    c := algebras.Bracket(e, f)
    two := new(big.Rat).Quo(big.NewRat(2, 1), value(c, e)) // value(c, e) is alpha(c)
    h := make([]*big.Rat, len(c))
    for i := range c {
        h[i] = new(big.Rat).Mul(two, c[i][i])
    }
    out = append(out, Root{Weight: s.Weight, E: e, F: f, Coroot: h})
}
```

::: example ex:rtsp-root-so3 (La coradice di $\mathfrak{so}_3$)
Nell'@ex:rtsp-so3-weights prendiamo $e = E_{13} - E_{32}$ e $f = E_{23} - E_{31}$. Allora $ef = -E_{11} - E_{33}$ e $fe = -E_{22} - E_{33}$, quindi $c = [e, f] = E_{22} - E_{11}$. Con $a = E_{11} - E_{22}$ e $\alpha(a) = 1$ si ottiene $\alpha(c) = -1$ e $h_\alpha = -2c = 2a = \operatorname{diag}(2, -2, 0)$. La terna è $e, -2f, h_\alpha$. Gli autovalori di $h_\alpha$ su $\mathbb{C}^3$ sono $2, 0, -2$, quindi $\mathbb{C}^3$ è il modulo $V(2)$ di questa copia.
:::

::: check chk:rtsp-sl2
1. Sia $\alpha \in \Phi$ e $e_\alpha \in L_\alpha$, $e_\alpha \neq 0$. È possibile scegliere $f_\alpha$ nel @thm:rtsp-sl2-of-root in due modi?
2. Calcola $\kappa(h_\alpha, h_\alpha)$ in termini di $\kappa(t_\alpha, t_\alpha)$, e verifica il risultato per $\mathfrak{sl}_3$.
3. Un'algebra $L$ semisemplice ha $\dim H = 1$. Dimostra che $\dim L = 3$.
:::
