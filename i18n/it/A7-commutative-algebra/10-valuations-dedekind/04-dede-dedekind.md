---
title: Domini di Dedekind
source: content/A7-commutative-algebra/10-valuations-dedekind/04-dede-dedekind.md
source_hash: "6e2f046c"
translator: agent
reviewed_by: ""
---

L'anello delle coordinate di una curva affine priva di punti singolari e un anello di interi algebrici hanno in comune tre proprietà, che ora prendiamo come assiomi.

::: definition def:dede-dedekind (Dominio di Dedekind)
Un **dominio di Dedekind** è un dominio noetheriano integralmente chiuso di dimensione al più $1$.
:::

::: lean def:dede-dedekind
:::

Dimensione al più $1$ significa che ogni ideale primo non nullo è massimale. Un campo è un dominio di Dedekind, di dimensione $0$. Alcuni testi escludono i campi, e il Capitolo 5 aveva in mente il caso di dimensione $1$ quando ha dato il nome a questi anelli. Noi includiamo i campi, così per le localizzazioni e i casi banali non servono precisazioni. Quando in un enunciato serve un primo non nullo, lo diciamo.

::: example ex:dede-dedekind (Anelli che sono e non sono di Dedekind)
- Ogni dominio a ideali principali è di Dedekind. È noetheriano ed è un dominio a fattorizzazione unica (@thm:ufd-pid-ufd), quindi è integralmente chiuso per la @prop:intx-ufd-normal. Un primo non nullo è generato da un elemento primo, quindi è massimale (@prop:ufd-pid-irreducible-maximal). Quindi $\mathbb{Z}$, $\mathbb{Z}[i]$, $k[x]$ e ogni DVR sono domini di Dedekind.
- $\mathbb{Z}[\sqrt{-5}]$ è un dominio di Dedekind e non un dominio a ideali principali. È un quoziente di $\mathbb{Z}[x]$, quindi è noetheriano. È integralmente chiuso per la @prop:intx-quadratic, poiché $-5 \equiv 3 \pmod 4$. È intero su $\mathbb{Z}$, quindi ha dimensione $1$ per il @cor:intx-dimension.
- $\mathbb{Z}[\sqrt{-3}]$ e $k[x^2, x^3]$ sono noetheriani di dimensione $1$ e non integralmente chiusi. $k[x, y]$ è noetheriano e integralmente chiuso, di dimensione almeno $2$. Nessuno dei tre è di Dedekind.
:::

::: proposition prop:dede-local (I domini di Dedekind sono localmente DVR)
Sia $A$ un dominio noetheriano. Allora $A$ è un dominio di Dedekind se e solo se $A_{\mathfrak{p}}$ è un anello di valutazione discreta per ogni ideale primo non nullo $\mathfrak{p}$ di $A$.
:::

::: proof
Sia $A$ di Dedekind e $\mathfrak{p} \ne 0$ un primo. L'anello $A_{\mathfrak{p}}$ è un dominio locale. È noetheriano per la @prop:lclz-noetherian e integralmente chiuso per la @prop:intx-normal-local. Per la @prop:lclz-height la sua dimensione è l'altezza di $\mathfrak{p}$, che è $1$ poiché $0 \subset \mathfrak{p}$ e $\dim A \le 1$. Quindi è un DVR per il @thm:dede-dvr.

Viceversa, supponiamo che ogni $A_{\mathfrak{p}}$ di questo tipo sia un DVR. Un campo soddisfa la definizione, quindi sia $A$ non un campo. Un DVR ha dimensione $1$ (@sec:dede-dvr). Per la @prop:lclz-height ogni ideale primo non nullo di $A$ ha altezza $1$, quindi $\dim A = 1$. Ogni ideale massimale $\mathfrak{m}$ è non nullo, quindi $A_{\mathfrak{m}}$ è un DVR ed è integralmente chiuso. Per la @prop:intx-normal-local, $A$ è integralmente chiuso.
:::

::: lean prop:dede-local
:::

Per un campo la condizione è vuota, e valgono entrambe le affermazioni. Per un dominio di Dedekind $A$ con campo delle frazioni $K$, ogni ideale primo non nullo $\mathfrak{p}$ determina una valutazione discreta $v_{\mathfrak{p}}$ su $K$, quella con anello $A_{\mathfrak{p}}$ (@fig:dede-local). Per $A = \mathbb{Z}$ è $v_p$, e per $A = k[x]$ e $\mathfrak{p} = (x - c)$ è l'ordine di annullamento in $c$. Gli esponenti della @sec:dede-opening sono $v_P$, $v_Q$ e $v_{Q'}$. Un elemento $\alpha \in K$ appartiene ad $A$ esattamente quando $v_{\mathfrak{p}}(\alpha) \ge 0$ per ogni primo non nullo $\mathfrak{p}$. Infatti, supponiamo che $\alpha \in A_{\mathfrak{m}}$ per ogni ideale massimale $\mathfrak{m}$. Allora l'ideale $\{s \in A : s\alpha \in A\}$ non è contenuto in nessun ideale massimale, quindi contiene $1$.

::: figure fig:dede-local {fig=a7-dede-local width=0.95}
Lo spettro del dominio di Dedekind $\mathbb{Z}[\sqrt{-5}]$. Ogni punto pieno è un ideale massimale, e il punto vuoto è il primo $0$. Sopra i punti $P$, $Q$, $Q'$ e $(\sqrt{-5})$ si trova l'anello locale con la sua valutazione e un uniformizzante. In $P$, $Q$ e $Q'$ l'uniformizzante non genera l'ideale nell'anello di partenza.
:::

## Anelli di interi

Da un dominio di Dedekind se ne ottengono altri con le estensioni finite di campi.

::: proposition prop:dede-closure (Chiusura integrale di un dominio di Dedekind)
Sia $A$ un dominio di Dedekind con campo delle frazioni $K$, sia $L/K$ un'estensione separabile finita e sia $B$ la chiusura integrale di $A$ in $L$. Allora $B$ è un dominio di Dedekind con campo delle frazioni $L$, e $B$ è un $A$-modulo finitamente generato.
:::

::: proof
Per il @thm:intx-finite-closure, $B$ è un $A$-modulo finitamente generato e un anello noetheriano. Per il @lem:intx-denominators, ogni $y \in L$ ha la forma $b/a$ con $b \in B$ e $a \in A$ non nullo, quindi $L$ è il campo delle frazioni di $B$. Un elemento di $L$ intero su $B$ è intero su $A$ per il punto 4 della @prop:intx-tower, quindi appartiene a $B$. Dunque $B$ è integralmente chiuso. Per il @cor:intx-dimension, $\dim B = \dim A \le 1$.
:::

::: lean prop:dede-closure
:::

Per $A = \mathbb{Z}$ questo dimostra quanto annunciato nel Capitolo 5: l'anello degli interi $\mathcal{O}_L$ di ogni campo numerico $L$ è un dominio di Dedekind. Per $A = k[x]$ si ottengono gli anelli delle coordinate di molte curve (@exr:dede-hyperelliptic).

::: remark rem:dede-inseparable (Estensioni non separabili)
La dimostrazione usa la separabilità solo attraverso il @thm:intx-finite-closure. Per ogni estensione finita $L/K$, con $A$ non campo, scegliamo $b_1, \dots, b_n \in B$ che generano $L$ su $K$. L'anello $A' = A[b_1, \dots, b_n]$ è un $A$-modulo finitamente generato. Quindi è un dominio noetheriano di dimensione $1$ con campo delle frazioni $L$, e $B$ è la sua chiusura integrale. Per il teorema di Krull e Akizuki, che non dimostriamo e usiamo solo in questa osservazione, la chiusura integrale di un dominio noetheriano di dimensione $1$ è noetheriana di dimensione $1$ [@swansonhuneke2006, Theorem 4.9.2]. Quindi $B$ è un dominio di Dedekind. Senza separabilità $B$ non è necessariamente un $A$-modulo finitamente generato.
:::

::: check chk:dede-dedekind
1. Quali tra $\mathbb{Q}$, $\mathbb{Z}[1/6]$, $\mathbb{Z}[\sqrt 5]$, $\mathbb{Z}[\sqrt 6]$ e $\mathbb{Z}[x]$ sono domini di Dedekind?
2. In $\mathbb{Z}[\sqrt{-5}]$, trova $v_{\mathfrak{p}}(10)$ per $\mathfrak{p} = P$ e per $\mathfrak{p} = (\sqrt{-5})$.
3. Sia $A$ un dominio di Dedekind e $S \subset A$ un insieme moltiplicativo con $0 \notin S$. Perché $S^{-1}A$ è un dominio di Dedekind?
:::
