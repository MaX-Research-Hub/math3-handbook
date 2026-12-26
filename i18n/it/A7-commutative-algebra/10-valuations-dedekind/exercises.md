---
title: Esercizi
source: content/A7-commutative-algebra/10-valuations-dedekind/exercises.md
source_hash: "7cdcf371"
translator: agent
reviewed_by: ""
---

Sia $k$ un campo, $P$, $Q$ e $Q'$ gli ideali della @sec:dede-opening, e $v_{\mathfrak{p}}$ la valutazione di un primo non nullo $\mathfrak{p}$ di un dominio di Dedekind.

::: exercise exr:dede-p-squared {level=1}
Sia $A = \mathbb{Z}[\sqrt{-5}]$. Calcola $P^2$ a partire dai generatori $2$ e $1 + \sqrt{-5}$, e dimostra che $P^2 = (2)$. Deduci che $P^{-1} = A + \tfrac12(1 + \sqrt{-5})A$.
:::

::: exercise exr:dede-z-p {level=1}
Sia $p$ un numero primo. Dimostra dalle definizioni che $v_p$ è una valutazione discreta su $\mathbb{Q}$, che il suo anello è $\mathbb{Z}_{(p)}$ e che $p$ è un uniformizzante. Elenca gli ideali di $\mathbb{Z}_{(p)}$.
:::

::: exercise exr:dede-power-series {level=1}
Dimostra che una serie in $k[[x]]$ con termine noto non nullo è invertibile. Deduci che gli elementi non nulli del campo delle frazioni di $k[[x]]$ sono della forma $x^nu$ con $n \in \mathbb{Z}$ e $u$ invertibile, e che $k[[x]]$ è un DVR.
:::

::: exercise exr:dede-which {level=1}
Per ciascuno dei domini $\mathbb{Q}$, $\mathbb{Z}_{(5)}$, $\mathbb{Z}[1/5]$, $\mathbb{Z}[\sqrt{-3}]$, $k[x, y]$ e l'anello dell'@ex:dede-lex, stabilisci se è un anello di valutazione, un DVR e un dominio di Dedekind.
:::

::: exercise exr:dede-intersection {level=2}
Sia $A$ un sottoanello di un campo $K$, e sia $\alpha \in K$ non intero su $A$.

1. Dimostra che $\alpha^{-1}$ non è un elemento invertibile di $A[\alpha^{-1}]$.
2. Usa il @thm:dede-existence per trovare un anello di valutazione $V$ di $K$ con $A \subseteq V$ e $\alpha \notin V$. Questo completa la dimostrazione del @cor:dede-intersection.
:::

::: exercise exr:dede-lex {level=2}
Sia $V \subset k(x, y)$ l'anello di valutazione dell'@ex:dede-lex.

1. Dimostra che $v(k(x, y)^\times) = \mathbb{Z}^2$, e che $V/(y) \cong k$.
2. Sia $W = k(y)[x]_{(x)}$, e scrivi $h(0, y) \in k(y)$ per l'immagine di $h \in W$ quando si pone $x = 0$. Dimostra che $V = \{h \in W : h(0, y) \in k[y]_{(y)}\}$.
3. Dimostra che $W = V_{\mathfrak{p}}$ per il primo $\mathfrak{p} = xW$ di $V$.
:::

::: exercise exr:dede-three-splits {level=2}
Sia $A = \mathbb{Z}[\sqrt{-5}]$.

1. Dimostra che $QQ' = (3)$, $PQ = (1 + \sqrt{-5})$ e $PQ' = (1 - \sqrt{-5})$ con le norme e le inclusioni.
2. Scomponi $(21)$ in primi, e trova tutte le scomposizioni di $21$ in numeri irriducibili, a meno di ordine ed elementi invertibili.
:::

::: exercise exr:dede-two-generators {level=2}
Sia $A$ un dominio di Dedekind e $I$ un ideale non nullo.

1. Per un primo non nullo $\mathfrak{p}$ e $n \ge 1$, dimostra che ogni ideale di $A/\mathfrak{p}^n$ è principale.
2. Dimostra che ogni ideale di $A/I$ è principale.
3. Deduci la @prop:dede-two-generators per gli ideali di $A$ dal punto 2.
:::

::: exercise exr:dede-semilocal {level=2}
Dimostra che un dominio di Dedekind con un numero finito di ideali primi è un dominio a ideali principali. La dimostrazione vale anche per i campi?
:::

::: exercise exr:dede-hyperelliptic {level=2}
Sia $k$ di caratteristica diversa da $2$, sia $f \in k[x]$ privo di quadrati di grado almeno $1$, e sia $B = k[x, y]/(y^2 - f)$.

1. Dimostra che $B$ è la chiusura integrale di $k[x]$ in $k(x)(\sqrt f)$. Deduci che $B$ è un dominio di Dedekind.
2. Dimostra che $k[x, y]/(y^2 - x^2(x + 1))$ è un dominio ma non un dominio di Dedekind.
:::

::: exercise exr:dede-dvr {level=3}
Sia $A$ un dominio locale noetheriano di dimensione $1$ con ideale massimale $\mathfrak{m}$.

1. Dimostra che le condizioni del @thm:dede-dvr sono equivalenti anche a queste: (5) $\dim_{A/\mathfrak{m}} \mathfrak{m}/\mathfrak{m}^2 = 1$; (6) $A$ è un anello di valutazione.
2. Dimostra il passaggio da 2 a 3 del teorema nel linguaggio dell'@eq:dede-inverse. Dimostra che $\mathfrak{m}^{-1} \ne A$, e che $\mathfrak{m}\mathfrak{m}^{-1} = A$ se $A$ è integralmente chiuso. Poi dimostra che un ideale invertibile di un dominio locale è principale.
:::

::: exercise exr:dede-factorization {level=3}
Dimostra il punto 1 del @thm:dede-factorization senza ideali inversi. Sia $I$ un ideale non nullo di un dominio di Dedekind $A$.

1. Dimostra che solo un numero finito di primi contiene $I$.
2. Per un primo non nullo $\mathfrak{p}$, sia $n_{\mathfrak{p}}$ l'esponente tale che $IA_{\mathfrak{p}} = \mathfrak{p}^{n_{\mathfrak{p}}}A_{\mathfrak{p}}$. Dimostra che $I$ e $\prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$ hanno la stessa localizzazione in ogni ideale massimale, e concludi che sono uguali.
3. Dimostra che gli esponenti sono determinati da $I$.
:::

::: exercise exr:dede-class-group {level=3}
Dimostra la @prop:dede-class-z-sqrt-5 senza reticoli. Sia $A = \mathbb{Z}[\sqrt{-5}]$ e $K = \mathbb{Q}(\sqrt{-5})$, con $N(a + b\sqrt{-5}) = a^2 + 5b^2$ per $a, b \in \mathbb{Q}$.

1. Dimostra che per ogni $\alpha \in K$ esiste $t \in \{1, 2\}$ e $\gamma \in A$ tali che $N(t\alpha - \gamma) < 1$.
2. Sia $I$ un ideale non nullo e $\beta \in I$ un elemento non nullo di norma minima. Dimostra che $2I \subseteq \beta A$.
3. Deduci che ogni classe contiene un ideale che divide $(2)$, e completa la dimostrazione.
:::

::: exercise exr:dede-sum {level=3}
Sia $R$ un dominio di Dedekind.

1. Siano $I$ e $J$ ideali non nulli con $a + b = 1$ per certi $a \in I$, $b \in J$. Dimostra che $(x, y) \mapsto (x + y, bx - ay)$ è un isomorfismo $I \oplus J \to R \oplus IJ$. Scrivilo esplicitamente per $P \oplus Q$.
2. Deduci la @prop:dede-sum e il punto 2 del @thm:dede-steinitz.
3. Siano $M$, $M'$ e $N$ moduli proiettivi su $R$ finitamente generati con $M \oplus N \cong M' \oplus N$. Dimostra che $M \cong M'$.
:::

::: exercise exr:dede-kummer {level=4 source=kummer1847}
Kummer scoprì che gli interi costruiti a partire da una radice 23-esima dell'unità non si scompongono in modo unico. Sia $\zeta = e^{2\pi i/23}$ e $A = \mathbb{Z}[\zeta]$.

1. Dimostra che $\zeta \mapsto 2$ definisce un omomorfismo di anelli da $A$ su $\mathbb{F}_{47}$. Sia $\mathfrak{q}$ il suo nucleo. Allora $\mathfrak{q}$ ha indice $47$.
2. Il campo $\mathbb{Q}(\zeta)$ contiene $\mathbb{Q}(\sqrt{-23})$ (@prop:cycl-quadratic-subfield). Dimostra che la norma da $\mathbb{Q}(\zeta)$ a $\mathbb{Q}$ di un elemento di $A$ ha la forma $(a^2 + 23b^2)/4$ con $a, b \in \mathbb{Z}$.
3. Dimostra che $\mathfrak{q}$ non è principale. Nel linguaggio di Kummer, $47$ ha un fattore primo ideale che nessun elemento di $A$ rappresenta.
:::

::: exercise exr:dede-pruefer {level=4 source=prufer1932}
Un dominio $A$ è un *dominio di Prüfer* quando ogni ideale non nullo finitamente generato di $A$ è invertibile.

1. Dimostra che $A$ è un dominio di Prüfer se e solo se $A_{\mathfrak{p}}$ è un anello di valutazione per ogni primo $\mathfrak{p}$.
2. Dimostra che un dominio noetheriano è un dominio di Prüfer esattamente quando è un dominio di Dedekind. Dai un esempio di dominio di Prüfer non noetheriano.
:::

::: exercise exr:dede-compute {level=2 compute=true}
Per ogni numero primo $p < 30$, elenca gli ideali primi di $\mathbb{Z}[\sqrt{-5}]$ di norma $p$. Stabilisci quali sono principali e dai un generatore. Confronta il risultato con $p$ modulo $20$.
:::

::: exercise exr:dede-lean {level=2 lean=true}
Un dominio a ideali principali è un dominio di Dedekind. Dimostralo in Lean, e individua i tre fatti sugli anelli usati dalla dimostrazione in Mathlib.

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  sorry
```
:::
