---
title: Dove il teorema non vale
source: content/A9-lie-algebras/05-semisimple-weyl/07-ssla-limits.md
source_hash: "c251b914"
translator: agent
reviewed_by: ""
---

Il teorema di Weyl ha tre ipotesi: $L$ è semisemplice, la caratteristica è $0$ e la dimensione è finita. Se ne manca una qualsiasi, l'enunciato è falso.

## Un'algebra che non è semisemplice

::: example ex:ssla-no-complement (La retta generata da $e$)
Supponiamo che $L = \mathbb{C}e \subseteq \mathfrak{b}_2$ agisca su $\mathbb{C}^2$ con $e = E_{12}$. La retta $W = \mathbb{C}e_1$ è un sottomodulo. Ogni altra retta è generata da un vettore $u = ae_1 + be_2$ con $b \neq 0$. Allora $eu = be_1$ non appartiene a $\mathbb{C}u$. Quindi $W$ è l'unica retta invariante (@fig:ssla-no-complement) e non ha un complemento. Lo stesso vale per tutto $\mathfrak{b}_2$.
:::

::: figure fig:ssla-no-complement {fig=a9-ssla-no-complement width=0.75}
L'azione di $e$ su $\mathbb{C}^2$, disegnata nel piano reale. L'operatore $e$ manda ogni $u = ae_1 + be_2$ in $be_1$. La retta orizzontale è invariante. Sono disegnate altre tre rette e su ciascuna la freccia $eu$ lascia la retta stessa.
:::

Vale anche il viceversa del teorema di Weyl. Se $L \neq 0$ e ogni sottomodulo di ogni modulo di dimensione finita su $\mathbb{C}$ ha un complemento, allora $L$ è semisemplice (@exr:ssla-converse).

## Caratteristica $p$

::: example ex:ssla-char-p (Polinomi di grado $p$)
Sia $k$ di caratteristica $p > 0$ e sia $V$ lo spazio dei polinomi omogenei di grado $p$ in $k[X, Y]$. L'algebra $\mathfrak{sl}_2(k)$ agisce tramite le derivazioni
$$ e = X\partial_Y, \qquad f = Y\partial_X, \qquad h = X\partial_X - Y\partial_Y . $$
Poiché $\partial_X X^p = pX^{p-1} = 0$ e $\partial_Y Y^p = 0$, il sottospazio $W$ generato da $X^p$ e $Y^p$ è un sottomodulo banale. Ora
$$ e(X^{p-1}Y) = X^p, \qquad f(XY^{p-1}) = Y^p . $$
Supponiamo che $V = W \oplus U$ con un sottomodulo $U$, e scriviamo $X^{p-1}Y = w + u$. Allora $X^p = ew + eu = eu \in U$. Ma $X^p \in W$ e $X^p \neq 0$, una contraddizione. Quindi $W$ non ha un complemento.
:::

Questo vale per ogni primo $p$. Per $p > 2$ l'algebra $\mathfrak{sl}_2(k)$ è semplice (@thm:lalg-sl2-simple), quindi la causa è la caratteristica. L'@exr:sltw-char-three tratta il modulo per $p = 3$. Per $p = 3$ possiamo vedere un passaggio della nostra dimostrazione che non funziona. La traccia di $c_V$ è $\dim L = 3 = 0$ in $k$, quindi l'equazione $\lambda \dim W = \dim L$ del @lem:ssla-codim-one non dà più $\lambda \neq 0$. Anche il criterio di Cartan non vale in caratteristica $p$.

## Dimensione infinita

::: example ex:ssla-infinite (Un modulo di dimensione infinita)
Sia $V$ lo spazio su $\mathbb{C}$ con base $w_0, w_1, w_2, \dots$ e poniamo
$$ hw_i = -2iw_i, \qquad fw_i = (i + 1)w_{i+1}, \qquad ew_i = (1 - i)w_{i-1}, $$
con $w_{-1} = 0$. Queste sono le regole dell'@eq:ssla-vm per $m = 0$, senza un punto d'arrivo. Verifichiamo $[e, f] = h$. Abbiamo $efw_i = -(i + 1)iw_i$ e $few_i = (1 - i)iw_i$, e la differenza è $-2iw_i$. Le altre due relazioni valgono perché $e$ e $f$ spostano l'autovalore $-2i$ di $h$ di $2$ e $-2$. Quindi $V$ è un modulo di $\mathfrak{sl}_2$.

Poiché $ew_1 = 0$, il sottospazio $W$ generato da $w_1, w_2, \dots$ è un sottomodulo. Un complemento avrebbe dimensione $1$, quindi sarebbe un modulo banale. Ma $f$ è iniettiva su $V$ e agisce come $0$ su nessuna retta. Quindi $W$ non ha un complemento.
:::

Il Capitolo 11 studia moduli di questo tipo per ogni algebra semisemplice. Qui $ef + \tfrac12h^2 + fe$ è $0$ su tutto $V$, quindi non può separare $W$ dal quoziente.

## Teorema di Levi e teorema di Ado

Un'algebra di Lie generale $L$ di dimensione finita ha l'ideale risolubile $\operatorname{Rad} L$, e il quoziente $L/\operatorname{Rad} L$ è $0$ o semisemplice.

Il teorema di Levi dice che su un campo di caratteristica $0$ esiste una sottoalgebra $S$ tale che
$$ L = S \oplus \operatorname{Rad} L \quad \text{come spazi vettoriali} . $$ {#eq:ssla-levi}
Quindi $S$ è isomorfa a $L/\operatorname{Rad} L$. In generale $S$ non è un ideale (@ex:nsol-levi-affine). Non dimostriamo questo teorema, ma possiamo mostrare come è collegato a questo capitolo.

Sia $L$ su $\mathbb{C}$ e supponiamo che $R = \operatorname{Rad} L$ sia abeliano. Sia $S_0 = L/R$. Scegliamo un'applicazione lineare $\sigma : S_0 \to L$ che fornisca un rappresentante di ogni classe. Lo spazio $R$ è un $S_0$-modulo tramite $xr = [\sigma(x), r]$. Questo non dipende da $\sigma$, perché $R$ è abeliano. L'applicazione
$$ \omega(x, y) = [\sigma(x), \sigma(y)] - \sigma([x, y]) $$
ha valori in $R$. Vogliamo cambiare $\sigma$ in modo che $\omega$ diventi $0$, perché allora $\sigma(S_0)$ è una sottoalgebra. L'identità di Jacobi dà una condizione su $\omega$, e il lemma successivo dice che questa condizione è sufficiente.

Il secondo lemma di Whitehead dice quanto segue. Sia $S_0$ un'algebra di Lie semisemplice su un campo di caratteristica $0$ e sia $R$ un modulo di dimensione finita. Sia $\omega : S_0 \times S_0 \to R$ bilineare con $\omega(x, x) = 0$ e
$$ x\omega(y, z) + y\omega(z, x) + z\omega(x, y) = \omega([x, y], z) + \omega([y, z], x) + \omega([z, x], y) . $$
Allora esiste un'applicazione lineare $g : S_0 \to R$ tale che
$$ \omega(x, y) = xg(y) - yg(x) - g([x, y]) . $$ {#eq:ssla-whitehead-two}

Con questa $g$, poniamo $\sigma' = \sigma - g$. Allora $[\sigma'(x), \sigma'(y)] = [\sigma(x), \sigma(y)] - xg(y) + yg(x)$ e per l'@eq:ssla-whitehead-two questo è $\sigma'([x, y])$. Quindi $\sigma'(S_0)$ è una sottoalgebra e vale l'@eq:ssla-levi. Un'induzione su $\dim L$ dà allora il caso in cui $R$ non è abeliano. La dimostrazione del secondo lemma usa anche un elemento di Casimir. [@jacobson1962, Capitolo III] dimostra entrambi i lemmi di Whitehead e il teorema di Levi.

Il teorema di Ado dice che ogni algebra di Lie $L$ di dimensione finita su un campo di caratteristica $0$ ha un modulo fedele di dimensione finita. Quindi $L$ è isomorfa a una sottoalgebra di un $\mathfrak{gl}_n$. Quando il centro di $L$ è $0$, come per $L$ semisemplice, il modulo aggiunto è fedele. La difficoltà sta nelle algebre con centro diverso da $0$. Una dimostrazione si trova in [@jacobson1962, Capitolo VI].

::: check chk:ssla-limits
1. Supponiamo che $L = \mathbb{C}h$ agisca su un modulo tramite un operatore diagonalizzabile. Ogni sottomodulo ha un complemento?
2. Nell'@ex:ssla-char-p con $p = 2$, scrivi le matrici di $e$ e $f$ nella base $X^2, XY, Y^2$.
3. Trova una sottoalgebra $S$ come nell'@eq:ssla-levi per $\mathfrak{gl}_n(\mathbb{C})$.
:::
