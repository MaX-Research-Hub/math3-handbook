---
title: Fibre di un morfismo di spettri
source: content/G13-schemes/02-spectrum-of-a-ring/07-aff-fibres.md
source_hash: "0f92d738"
translator: agent
reviewed_by: ""
---

## La fibra ha un anello

Sia $\varphi : A \to B$ un omomorfismo di anelli e sia $f : \operatorname{Spec} B \to \operatorname{Spec} A$ il suo morfismo. Quali punti stanno sopra un punto $y$ di $\operatorname{Spec} A$, e quali funzioni vivono lì? Per $\mathbb{C}[t] \to \mathbb{C}[x]$, $t \mapsto x^2$, i punti sopra $t = c$ sono le soluzioni di $x^2 = c$. L'anello che appartiene a quest'equazione è $\mathbb{C}[x]/(x^2 - c)$. Nasce da $\mathbb{C}[x]$ ponendo $t = c$, cioè dal prodotto tensoriale di $\mathbb{C}[x]$ con il campo residuo in $t = c$ sopra $\mathbb{C}[t]$.

::: proposition prop:aff-fibre (La fibra sopra un punto)
Sia $\varphi : A \to B$ un omomorfismo di anelli, sia $f : \operatorname{Spec} B \to \operatorname{Spec} A$ il suo morfismo e sia $y \in \operatorname{Spec} A$ un punto con primo $\mathfrak{p}$. L'omomorfismo $B \to B \otimes_A \kappa(y)$, $b \mapsto b \otimes 1$, induce un morfismo
$$ i : \operatorname{Spec}(B \otimes_A \kappa(y)) \to \operatorname{Spec} B , $$ {#eq:aff-fibre}
e $i$ è un omeomorfismo sull'insieme $f^{-1}(y)$ con la topologia di sottospazio. Se $\mathfrak{p}$ è massimale, allora $B \otimes_A \kappa(y) = B/\mathfrak{p}B$ e la fibra è un sottoschema chiuso.
:::

::: proof
Per il @thm:lclz-fibre l'applicazione $i$ è una biiezione su $f^{-1}(y)$. Dobbiamo confrontare le topologie. L'anello $F = B \otimes_A \kappa(y)$ nasce da $B$ in due passi. Il campo $\kappa(y)$ è la localizzazione di $A/\mathfrak{p}$ rispetto agli elementi non nulli. Quindi $F$ è la localizzazione di $C = B/\mathfrak{p}B$ rispetto all'immagine di $A \setminus \mathfrak{p}$. Per la @prop:prsp-functorial $\operatorname{Spec} C \to \operatorname{Spec} B$ è un omeomorfismo su un chiuso. Per il secondo passo sia $j : \operatorname{Spec} F \to \operatorname{Spec} C$. L'aperto principale $D(c/s)$ di $\operatorname{Spec} F$ è $D(c/1) = j^{-1}(D(c))$. Quindi ogni aperto di $\operatorname{Spec} F$ è la controimmagine di un aperto e l'applicazione continua iniettiva $j$ è un omeomorfismo sulla sua immagine. Se $\mathfrak{p}$ è massimale, allora $\kappa(y) = A/\mathfrak{p}$ e $F = B/\mathfrak{p}B$.
:::

::: lean prop:aff-fibre
:::

In questo capitolo la *fibra* di $f$ sopra $y$ è lo schema affine $\operatorname{Spec}(B \otimes_A \kappa(y))$. Un punto $x$ della fibra ha lo stesso campo residuo nella fibra e in $\operatorname{Spec} B$. Il motivo è che un quoziente per un ideale contenuto in $\mathfrak{p}_x$ e una localizzazione rispetto a elementi esterni a $\mathfrak{p}_x$ non cambiano $\kappa(x)$. Però l'anello della fibra può avere elementi nilpotenti non nulli anche quando $B$ non ne ha.

Per $A = \mathbb{Z}$ e $B = \mathbb{Z}[x]$ la fibra sopra $(p)$ è $\operatorname{Spec}\mathbb{F}_p[x]$ e sopra $(0)$ è $\operatorname{Spec}\mathbb{Q}[x]$. Per $B = \mathbb{Z}[x]/(F)$ la fibra sopra $(p)$ è $\operatorname{Spec}\mathbb{F}_p[x]/(\bar F)$.

## I numeri interi gaussiani

::: example ex:aff-gaussian (Tre tipi di fibra)
Per $B = \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ la fibra sopra $(p)$ ha anello $\mathbb{F}_p[x]/(x^2 + 1)$.

1. Sopra $2$ l'anello è $\mathbb{F}_2[x]/(x + 1)^2$. Con $\varepsilon = x + 1$ è $\mathbb{F}_2[\varepsilon]$. La fibra è un punto doppio. In $\mathbb{Z}[i]$ questo dice $2 = -i(1 + i)^2$.
2. Sopra $3$ l'anello è il campo $\mathbb{F}_9$. La fibra è un punto con campo residuo di grado $2$. Il numero $3$ è un primo di $\mathbb{Z}[i]$.
3. Sopra $5$ l'anello è $\mathbb{F}_5[x]/(x - 2) \times \mathbb{F}_5[x]/(x - 3)$, due copie di $\mathbb{F}_5$. La fibra ha due punti. In $\mathbb{Z}[i]$ abbiamo $5 = (2 + i)(2 - i)$.
4. Sopra $(0)$ l'anello è $\mathbb{Q}(i)$, un punto con campo residuo di grado $2$ su $\mathbb{Q}$.
:::

Gli anelli sono diversi, ma tutti e quattro hanno dimensione $2$ sul campo residuo del punto sottostante. La @fig:aff-gaussian mostra le fibre fino a $29$. Ora dimostriamo che non può accadere altro.

::: figure fig:aff-gaussian {fig=g13-aff-gaussian width=0.95}
Lo spettro di $\mathbb{Z}[i]$ sopra lo spettro di $\mathbb{Z}$, per i primi fino a $29$. Il programma trova i fattori di $x^2 + 1$ modulo $p$. Due punti: $p$ è prodotto di due primi gaussiani non associati, con uno di essi indicato. Un punto cavo: $p$ è un primo gaussiano, con campo residuo di $p^2$ elementi. Il punto cerchiato sopra $2$ è un punto doppio.
:::

::: proposition prop:aff-fibre-degree (Punti contati con i loro gradi) {lean="none: the proof is long and is left to a later pass"}
Sia $B$ un'$A$-algebra che è un $A$-modulo libero di rango $n$ e sia $y \in \operatorname{Spec} A$. La fibra sopra $y$ ha un numero finito di punti $x_1, \dots, x_r$. Il suo anello è il prodotto degli anelli locali $F_1, \dots, F_r$ in questi punti, e
$$ \sum_{i = 1}^r e_i \, [\kappa(x_i) : \kappa(y)] = n , $$ {#eq:aff-degree}
dove $e_i \ge 1$ è la lunghezza dell'anello $F_i$ come modulo su se stesso.
:::

::: proof
L'anello $F = B \otimes_A \kappa(y)$ è uno spazio vettoriale di dimensione $n$ su $\kappa(y)$, poiché $B \cong A^n$. Quindi è un anello artiniano (@prop:nart-finite-algebra) ed è il prodotto di un numero finito di anelli locali artiniani $F_1, \dots, F_r$ (@thm:nart-structure). Lo spettro di un prodotto finito è unione disgiunta degli spettri (@exr:aff-product) e ogni $F_i$ ha un solo ideale primo. Quindi i punti sono $x_1, \dots, x_r$ e $F_i$ è l'anello locale in $x_i$. Una serie di composizione di $F_i$ ha $e_i$ passi e ogni quoziente è isomorfo al campo residuo $\kappa(x_i)$. Quindi $F_i$ ha dimensione $e_i[\kappa(x_i) : \kappa(y)]$ su $\kappa(y)$. La somma di queste dimensioni è $n$.
:::

Per $\mathbb{Z}[i]$ abbiamo $n = 2$. Quindi una fibra è di uno di tre tipi: due punti con $e = 1$ e grado $1$, un punto con $e = 1$ e grado $2$, oppure un punto con $e = 2$ e grado $1$. Per la @prop:ufd-gaussian-mod-p e il @thm:ufd-gaussian-primes il primo tipo si ha per $p \equiv 1$ modulo $4$, il secondo per $p \equiv 3$ modulo $4$ e il terzo solo per $p = 2$.

## Quando una fibra è vuota

La proposizione richiede che $B$ sia libero. Altrimenti il numero nell'@eq:aff-degree può cambiare da fibra a fibra. Il Capitolo 11 studia la condizione di piattezza, che vieta alcuni di questi salti.

::: example ex:aff-half-fibres (Una curva che manca un punto)
Sia $B = \mathbb{Z}[x]/(2x - 1)$. Poiché $x$ è un inverso di $2$, questo anello è $\mathbb{Z}[1/2]$ (@prop:lclz-away-quotient) e $\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$ è l'inclusione dell'aperto $D(2)$. Sopra un primo dispari $p$ la fibra ha anello $\mathbb{F}_p$, un punto. Sopra $2$ l'anello è $\mathbb{F}_2[x]/(-1) = 0$, quindi la fibra è lo schema vuoto. Quindi $\operatorname{Spec} B$ è un chiuso della retta affine su $\mathbb{Z}$ e la sua immagine in $\operatorname{Spec}\mathbb{Z}$ non è chiusa.
:::

::: check chk:aff-fibres
1. Trova le fibre di $\operatorname{Spec}\mathbb{Z}[\sqrt{2}] \to \operatorname{Spec}\mathbb{Z}$ sopra $2$, $3$ e $7$, con i loro anelli.
2. Sia $k[t] \to k[x, y]/(xy - t)$ l'inclusione. Per quali $c \in k$ l'anello della fibra sopra $t = c$ è un dominio d'integrità?
3. Trova la fibra di $\operatorname{Spec}\mathbb{Z}/12 \to \operatorname{Spec}\mathbb{Z}$ sopra $2$, $3$, $5$ e sopra $(0)$. $\mathbb{Z}/12$ è libero su $\mathbb{Z}$?
4. Per quali omomorfismi di anelli $A \to B$ tutte le fibre di $\operatorname{Spec} B \to \operatorname{Spec} A$ sono vuote?
:::
