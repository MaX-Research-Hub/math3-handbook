---
title: Codimensione
source: content/A2-advanced-linear-algebra/02-quotients/05-quo-codimension.md
source_hash: "a59cabce"
translator: agent
reviewed_by: ""
---

La dimensione di $V/W$ misura quanta parte di $V$ sta fuori da $W$. Ha un nome proprio, perché può essere finita anche quando $V$ e $W$ hanno dimensione infinita.

::: definition def:quo-codimension (Codimensione)
La **codimensione** di un sottospazio $W$ di $V$ è $\operatorname{codim} W = \dim V/W$.
:::

::: lean def:quo-codimension
:::

Quando $V$ ha dimensione finita, il @thm:quo-dimension dà $\operatorname{codim} W = \dim V - \dim W$. Una retta in $\mathbb{R}^3$ ha codimensione 2, un piano ha codimensione 1 e $\{0\}$ ha codimensione 3. La codimensione conta le condizioni lineari indipendenti che tagliano $W$ da $V$, mentre la dimensione conta i parametri liberi dentro $W$.

## Codimensione finita in dimensione infinita

In uno spazio di dimensione infinita la formula $\dim V - \dim W$ non ha senso, ma la codimensione può comunque essere piccola.

::: example ex:quo-polys-vanishing (Polinomi con valori assegnati)
In $V = \mathbb{R}[x]$ sia $W$ l'insieme dei polinomi tali che $p(1) = p(2) = p(3) = 0$. L'applicazione $p \mapsto (p(1), p(2), p(3))$ da $V$ a $\mathbb{R}^3$ è lineare, il suo nucleo è $W$ ed è suriettiva. Il polinomio $(x - 2)(x - 3)/2$ va in $(1, 0, 0)$ e allo stesso modo polinomi di grado 2 danno $(0, 1, 0)$ e $(0, 0, 1)$. Quindi $V/W \cong \mathbb{R}^3$ e $\operatorname{codim} W = 3$, benché $W$ abbia dimensione infinita.
:::

L'esempio si generalizza. Se $W$ è il nucleo di un'applicazione lineare suriettiva su $F^k$, allora $\operatorname{codim} W = k$ per il @thm:quo-first-isomorphism. Viceversa, un sottospazio di codimensione $k$ è il nucleo dell'applicazione $V \to V/W \cong F^k$. Quindi i sottospazi di codimensione $k$ sono esattamente gli insiemi delle soluzioni di $k$ equazioni lineari indipendenti, in qualsiasi dimensione.

## Polinomi modulo un polinomio

Sia $p$ un polinomio di grado $d \geq 1$ su $F$ e sia $(p)$ l'insieme dei suoi multipli $p g$, con $g \in F[x]$. È un sottospazio di $F[x]$. La divisione con resto scrive ogni $a$ in $F[x]$ come $a = p g + r$ con $\deg r < d$, e il resto $r$ è unico.

::: proposition prop:quo-polys-mod-p (Polinomi modulo p)
Le classi laterali $1 + (p), x + (p), \dots, x^{d-1} + (p)$ formano una base di $F[x]/(p)$. Quindi $\operatorname{codim} (p) = \deg p$.
:::

::: proof
La classe laterale $a + (p)$ coincide con $r + (p)$, dove $r$ è il resto di $a$, quindi le classi di $1, x, \dots, x^{d-1}$ generano. Se $\sum_{i<d} c_i x^i$ appartiene a $(p)$, è un multiplo di $p$ di grado minore di $d$, quindi è 0 e tutti i $c_i$ sono 0.
:::

::: lean prop:quo-polys-mod-p
:::

Il resto è la forma normale di $a$ modulo $(p)$: svolge il ruolo dell'@alg:quo-normal-form. Il codice Go elimina il termine di grado massimo di $a$ con un multiplo di $p$ finché il grado non è minore di $d$. I coefficienti sono memorizzati dal termine costante in su e `inv` è l'inverso del coefficiente direttore di $p$.

```go file=examples/A2/quotient/quotient.go region=polyrem
for k := len(r) - 1; k >= d; k-- {
    if f.IsZero(r[k]) {
        continue
    }
    c := f.Neg(f.Mul(r[k], inv)) // subtract (r_k / p_d) x^(k-d) p
    for i := 0; i <= d; i++ {
        r[k-d+i] = f.Add(r[k-d+i], f.Mul(c, p[i]))
    }
}
```

Per $p = x^2 + 1$ su $\mathbb{R}$, il quoziente ha base $1 + (p)$, $x + (p)$ e $x^2 + (p) = -1 + (p)$. Anche i prodotti delle classi laterali sono ben definiti qui, poiché $(p)$ è chiuso per moltiplicazione per qualsiasi polinomio, e $\mathbb{R}[x]/(x^2 + 1)$ è una copia di $\mathbb{C}$ con $x + (p)$ in luogo di $i$. Il Capitolo 5 usa $F[x]/(p)$ con $p$ polinomio minimo di un operatore. Su $\mathbb{F}_2$, il quoziente per $x^2 + x + 1$ è il campo con quattro elementi dell'@exr:fld-four-elements, con $x + (x^2 + x + 1)$ in luogo di $a$.

## Iperpiani e catene

Un sottospazio di codimensione 1 è un [[hyperplane>|iperpiano]] passante per 0. Per il ragionamento precedente, questi sono esattamente i nuclei delle applicazioni lineari non nulle $V \to F$, in qualsiasi dimensione. Il Capitolo 3 studia queste applicazioni, i funzionali lineari, e mostra che un iperpiano determina il suo funzionale a meno di un fattore non nullo.

La codimensione si somma lungo una catena di sottospazi. Se $U \subseteq W \subseteq V$, allora il @thm:quo-third-isomorphism dà $(V/U)/(W/U) \cong V/W$, e quindi
$$ \operatorname{codim}_V U = \operatorname{codim}_V W + \operatorname{codim}_W U . $$ {#eq:quo-codim-add}
Qui $\operatorname{codim}_V U$ è la codimensione di $U$ in $V$. La dimostrazione del @thm:quo-dimension mostra che $\dim X = \dim Y + \dim X/Y$ per ogni sottospazio $Y$ di uno spazio $X$, come cardinali. Applichiamo questa formula a $X = V/U$ e $Y = W/U$, che ha dimensione $\operatorname{codim}_W U$.

::: check chk:quo-codimension
1. Qual è la codimensione dell'insieme dei polinomi $p$ in $\mathbb{R}[x]$ tali che $p(0) = p'(0) = 0$?
2. Trova il resto di $x^4 + x + 1$ modulo $x^2 + 1$ su $\mathbb{R}$ e scrivi $x^4 + x + 1 + (x^2 + 1)$ nella base della @prop:quo-polys-mod-p.
:::
