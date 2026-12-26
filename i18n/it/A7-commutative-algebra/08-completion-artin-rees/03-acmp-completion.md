---
title: Il completamento
source: content/A7-commutative-algebra/08-completion-artin-rees/03-acmp-completion.md
source_hash: "71e71ce7"
translator: agent
reviewed_by: ""
---

Il quoziente $M/I^nM$ ricorda un elemento di $M$ a meno di un errore in $I^nM$. I quozienti formano una torre $\cdots \to M/I^3M \to M/I^2M \to M/IM$, con le suriezioni naturali (@fig:acmp-inverse-limit). È un sistema inverso nel senso della @def:igal-inverse-limit, di moduli o di anelli.

::: definition def:acmp-completion (Il completamento $I$-adico)
Il **completamento $I$-adico** di un $A$-modulo $M$ è il limite inverso
$$ \hat{M} = \varprojlim M/I^nM = \Big\{ (x_n)_{n \ge 1} : x_n \in M/I^nM , \; x_{n+1} \mapsto x_n \text{ per ogni } n \Big\} . $$
Per $M = A$ è un anello $\hat{A}$, con le operazioni in ogni componente, e $\hat{M}$ è un $\hat{A}$-modulo tramite $(a_n)(x_n) = (a_nx_n)$.
:::

::: lean def:acmp-completion
:::

::: figure fig:acmp-inverse-limit {fig=a7-acmp-inverse-limit width=0.7}
La torre degli anelli $A/I^n$ con le suriezioni naturali dall'uno all'altro, e il completamento $\hat{A}$ in cima. Un elemento di $\hat{A}$ va in un elemento su ogni piano, e questi elementi sono compatibili.
:::

L'applicazione naturale $M \to \hat{M}$ manda $x$ nella successione delle sue classi. Il suo nucleo è
$$ \ker(M \to \hat{M}) = \bigcap_{n \ge 1} I^nM , $$ {#eq:acmp-kernel}
quindi è iniettiva esattamente quando la topologia $I$-adica di $M$ è di Hausdorff. La proiezione $\hat{M} \to M/I^nM$ è suriettiva, poiché lo è già $M \to M/I^nM$. Un elemento di $\hat{M}$ è dato da una successione $m_1, m_2, \dots$ di elementi di $M$ con $m_{n+1} - m_n \in I^nM$, e due successioni di questo tipo danno lo stesso elemento quando $m_n - m'_n \in I^nM$ per ogni $n$. In particolare una somma infinita $\sum_{n \ge 0} y_n$ con $y_n \in I^nM$ definisce un elemento di $\hat{M}$.

Sono utili due casi estremi. Se $I^n = 0$ per un certo $n$, allora la torre è costante da lì in poi, e $\hat{M} = M$. Se $I = A$, allora ogni quoziente è $0$, e $\hat{M} = 0$.

::: lemma lem:acmp-compare (Completare rispetto a un'altra filtrazione)
Sia $(M_n)$ una filtrazione di $M$ per la quale esiste un $c \ge 0$ tale che $I^nM \subseteq M_n$ e $M_{n+c} \subseteq I^nM$ per ogni $n$. Allora l'applicazione naturale $\hat{M} \to \varprojlim M/M_n$ è un isomorfismo.
:::

::: proof
Le inclusioni $I^nM \subseteq M_n$ danno l'applicazione $(x_n) \mapsto (x_n \bmod M_n)$. Nella direzione opposta, $M_{n+c} \subseteq I^nM$ dà le applicazioni $M/M_{n+c} \to M/I^nM$. Mandano $(y_n)$ nella successione con componente $y_{n+c} \bmod I^nM$. Entrambe le composizioni mandano una successione in sé, poiché le sue componenti sono compatibili.
:::

::: lean lem:acmp-compare
:::

Per la dimostrazione della @prop:acmp-same-topology, ogni $I$-filtrazione stabile soddisfa la condizione.

## Serie formali e interi $p$-adici

::: proposition prop:acmp-power-series (Serie formali come completamento)
Per ogni anello $A$, il completamento di $A[x_1, \dots, x_n]$ rispetto a $(x_1, \dots, x_n)$ è l'anello $A[[x_1, \dots, x_n]]$ delle serie formali.
:::

::: proof
Sia $\mathfrak{a} = (x_1, \dots, x_n)$. L'ideale $\mathfrak{a}^m$ è formato dai polinomi i cui termini hanno tutti grado almeno $m$. Quindi ogni classe modulo $\mathfrak{a}^m$ ha un rappresentante di grado minore di $m$. Una successione compatibile è una successione di polinomi $s_m$ di grado minore di $m$, dove $s_m$ è $s_{m+1}$ senza i termini di grado $m$. Questo equivale a una sola somma formale di termini, una serie formale $f$ con i troncamenti $s_m$ (@fig:acmp-power-series). I termini di grado minore di $m$ di una somma o di un prodotto dipendono solo dai termini di grado minore di $m$ dei dati, quindi le operazioni coincidono.
:::

::: lean prop:acmp-power-series
:::

::: figure fig:acmp-power-series {fig=a7-acmp-power-series width=0.75}
La serie formale $1/(1 - x) = 1 + x + x^2 + \cdots$ in $k[[x]]$. I suoi troncamenti danno un punto su ogni piano $k[x]/(x^n)$ della torre. Ogni freccia toglie il termine di grado più alto.
:::

Con una serie formale si calcola fino a un grado fissato. L'inversa di $f = f_0 + f_1x + \cdots$ esiste esattamente quando $f_0$ è invertibile. I suoi coefficienti si ricavano da $f g = 1$, uno dopo l'altro.

::: algorithm alg:acmp-power-series (L'inversa di una serie formale troncata)
Ingressi: un primo $p$, un intero $m \ge 1$, e $f$ modulo $x^m$ sul campo $\mathbb{F}_p$, con $f_0 \neq 0$. Uscita: $g$ modulo $x^m$ con $fg = 1$.

1. Poni $g_0 = f_0^{-1}$.
2. Per $n = 1, \dots, m - 1$ poni $g_n = -g_0(f_1g_{n-1} + f_2g_{n-2} + \dots + f_ng_0)$.
:::

```go file=examples/A7/completion/completion.go region=power-series
g[0] = inv
for n := 1; n < len(f); n++ {
    var s int64 // the coefficient of x^n in f*g without the term f_0*g_n
    for i := 1; i <= n; i++ {
        s = (s + f[i]*g[n-i]) % p
    }
    g[n] = (p - s) % p * inv % p // so that the coefficient of x^n in f*g is 0
}
```

Per $\mathbb{Z}$ e $I = (p)$ il completamento è l'anello $\mathbb{Z}_p$ degli interi $p$-adici, secondo la sua definizione in A5. Ogni $x_n \in \mathbb{Z}/p^n$ ha un rappresentante $c_0 + c_1p + \dots + c_{n-1}p^{n-1}$ con cifre $0 \le c_j < p$, e $x_{n+1}$ conserva le cifre di $x_n$. Quindi un intero $p$-adico è una successione di cifre, scritta $c_0 + c_1p + c_2p^2 + \cdots$. Un intero $b$ primo con $p$ è invertibile modulo ogni $p^n$, quindi $\mathbb{Z}_p$ contiene la localizzazione $\mathbb{Z}_{(p)}$, le frazioni $a/b$ con $p \nmid b$.

::: algorithm alg:acmp-digits (Le cifre $p$-adiche di una frazione)
Ingressi: un primo $p$, interi $a$ e $b$ con $p \nmid b$, e $n \ge 0$. Uscita: le prime $n$ cifre di $a/b$ in $\mathbb{Z}_p$. Ripeti $n$ volte:

1. Stampa la cifra $c$ con $0 \le c < p$ e $bc \equiv a \pmod p$.
2. Sostituisci $a$ con $(a - bc)/p$.
:::

Il passo è corretto, poiché $a/b = c + p\,a'/b$ con $a' = (a - bc)/p$. Per $1/3$ in $\mathbb{Z}_5$ i valori di $a$ sono $1, -1, -2, -1, -2, \dots$, e le cifre sono $2, 3, 1, 3, 1, \dots$. Le cifre di una frazione sono periodiche da un certo punto in poi: poiché $|a'| \le \max(|a|, |b|)$, il numero $a$ assume solo un numero finito di valori. Viceversa, cifre periodiche da un certo punto in poi danno una frazione. Se un blocco di $l$ cifre con valore $u$ si ripete, la sua somma è $u(1 + p^l + p^{2l} + \cdots) = u/(1 - p^l)$, e le cifre che lo precedono aggiungono solo un intero e un fattore $p^j$. Una radice quadrata di $-1$ in $\mathbb{Z}_5$ non è razionale, quindi le sue cifre $2, 1, 2, 1, 3, 4, \dots$ non diventano mai periodiche.

## Il completamento è completo

::: definition def:acmp-complete-local (Anello locale completo)
Un $A$-modulo $M$ è $I$-adicamente completo quando $M \to \hat{M}$ è un isomorfismo. Un **anello locale completo** è un anello locale $A$ con ideale massimale $\mathfrak{m}$ che è $\mathfrak{m}$-adicamente completo.
:::

::: lean def:acmp-complete-local
:::

Quindi un modulo completo è di Hausdorff, e ogni somma $\sum y_n$ con $y_n \in I^nM$ ha un valore in $M$. E $\hat{M}$ è completo? La sua topologia è data dai sottomoduli $I^n\hat{M}$. Dobbiamo confrontarli con i nuclei delle applicazioni $\hat{M} \to M/I^nM$, e qui l'ideale deve essere finitamente generato.

::: proposition prop:acmp-complete (Il completamento è completo)
Sia $I$ un ideale finitamente generato di $A$, e sia $M$ un $A$-modulo qualsiasi. Per ogni $n \ge 1$ il nucleo di $\hat{M} \to M/I^nM$ è $I^n\hat{M}$, quindi
$$ \hat{M}/I^n\hat{M} \cong M/I^nM . $$ {#eq:acmp-same-quotients}
Il modulo $\hat{M}$ è $I$-adicamente completo. L'anello $\hat{A}$ è $I\hat{A}$-adicamente completo.
:::

::: proof
L'immagine di $I^n\hat{M}$ in $M/I^nM$ è $0$. Viceversa, sia $\xi$ nel nucleo, dato da $m_1, m_2, \dots$ con $m_{j+1} - m_j \in I^jM$. Possiamo prendere $m_n = 0$. Sia $I^n = (b_1, \dots, b_s)$. Per $j \ge n$, $I^jM = I^nI^{j-n}M$, quindi
$$ m_{j+1} - m_j = \sum_{i=1}^{s} b_i\, y_{ij} \qquad \text{con } y_{ij} \in I^{j-n}M . $$
La somma $\eta_i = \sum_{j \ge n} y_{ij}$ definisce un elemento di $\hat{M}$. Allora $\sum_i b_i\eta_i$ e $\xi$ coincidono in ogni $M/I^mM$, poiché entrambi sono la classe di $\sum_{n \le j < l} (m_{j+1} - m_j) = m_l$ per $l$ sufficientemente grande. Quindi $\xi = \sum_i b_i\eta_i \in I^n\hat{M}$.

Per l'@eq:acmp-same-quotients le torri di $M$ e $\hat{M}$ sono le stesse, e l'applicazione da $\hat{M}$ al limite della sua torre è un isomorfismo. Per $\hat{A}$ osserviamo che $I^n\hat{A} = (I\hat{A})^n$.
:::

::: lean prop:acmp-complete
:::

In un anello noetheriano ogni ideale è finitamente generato, quindi lì la proposizione si applica sempre. Per un ideale non finitamente generato $\hat{M}$ può non essere completo. Qui non lo dimostriamo.

::: proposition prop:acmp-local (Completare rispetto a un ideale massimale)
Sia $\mathfrak{m}$ un ideale massimale di un anello $A$, e $\hat{A}$ il completamento $\mathfrak{m}$-adico.

1. L'anello $\hat{A}$ è locale. Il suo ideale massimale è il nucleo di $\hat{A} \to A/\mathfrak{m}$, e il suo campo residuo è $A/\mathfrak{m}$.
2. Se $\mathfrak{m}$ è finitamente generato, allora l'ideale massimale è $\mathfrak{m}\hat{A}$, e $\hat{A}$ è un anello locale completo.
:::

::: proof
Sia $\mathfrak{n}$ il nucleo della suriezione $\hat{A} \to A/\mathfrak{m}$. È un ideale proprio, e $\hat{A}/\mathfrak{n} \cong A/\mathfrak{m}$. Sia $a = (a_n)$ un elemento fuori da $\mathfrak{n}$. L'unico ideale primo di $A/\mathfrak{m}^n$ è $\mathfrak{m}/\mathfrak{m}^n$, e $a_n$ non vi appartiene. Quindi $a_n$ è invertibile, con inverso $b_n$. Gli inversi sono unici, quindi i $b_n$ sono compatibili, e $(b_n)$ è l'inverso di $a$. Così ogni elemento fuori da $\mathfrak{n}$ è invertibile, e $\hat{A}$ è locale con ideale massimale $\mathfrak{n}$ (@prop:flen-local-ideal). Il punto 2 è la @prop:acmp-complete, con $n = 1$ per l'ideale $\mathfrak{n} = \mathfrak{m}\hat{A}$.
:::

::: lean prop:acmp-local
:::

Quindi $\mathbb{Z}_p$ è un anello locale completo con ideale massimale $(p)$ e campo residuo $\mathbb{F}_p$, e $k[[x_1, \dots, x_n]]$ è un anello locale completo con campo residuo $k$. Per ogni ideale massimale $\mathfrak{m}$, la localizzazione $A \to A_{\mathfrak{m}}$ dà gli isomorfismi $A/\mathfrak{m}^n \cong A_{\mathfrak{m}}/\mathfrak{m}^nA_{\mathfrak{m}}$, poiché $A/\mathfrak{m}^n$ è già locale. Quindi $A$ e $A_{\mathfrak{m}}$ hanno lo stesso completamento.

::: check chk:acmp-completion
1. Scrivi le prime tre componenti della successione di $1/3$ in $\mathbb{Z}_5$, e verificale.
2. Trova l'inverso di $1 + 2x + x^2$ in $\mathbb{F}_3[[x]]$ modulo $x^4$.
3. Trova il completamento di $k[x]$ rispetto a $I = (x^2)$ e rispetto a $I = (1)$.
:::
