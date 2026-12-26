---
title: Un ideale proiettivo e non libero
source: content/A6-modules/03-projective-modules/04-proj-ideal.md
source_hash: "34f5d522"
translator: agent
reviewed_by: ""
---

## L'ideale

Sia $R = \mathbb{Z}[\sqrt{-5}]$ e $I = (2, 1 + \sqrt{-5})$. Un elemento $2u + (1 + \sqrt{-5})v$ di $I$ è della forma $a + b\sqrt{-5}$ con $a \equiv b \pmod 2$, e ogni elemento di questa forma appartiene a $I$, poiché $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ con $a - b$ pari. Quindi
$$ I = \{ a + b\sqrt{-5} : a \equiv b \pmod 2 \} . $$ {#eq:proj-ideal}
La @sec:ufd-failure ha dimostrato che $I$ non è principale. Un generatore avrebbe una norma (@def:idom-norm) che divide $N(2) = 4$ e $N(1 + \sqrt{-5}) = 6$, quindi la sua norma sarebbe $1$ oppure $2$. Nessun elemento ha norma $a^2 + 5b^2 = 2$, e un elemento di norma $1$ è un elemento invertibile, mentre $1 \notin I$. La @fig:proj-ideal rappresenta $I$ all'interno di $R$.

::: figure fig:proj-ideal {fig=a6-proj-ideal width=0.9}
L'anello $\mathbb{Z}[\sqrt{-5}]$ e l'ideale $I = (2, 1 + \sqrt{-5})$ come reticoli nel piano complesso. $I$ è l'insieme di tutti gli $a + b\sqrt{-5}$ con $a \equiv b \pmod 2$, e la sua cella fondamentale ha area doppia rispetto alla cella dell'anello. Nessun elemento ha norma $2$, quindi $I$ non è principale. È un modulo proiettivo non libero.
:::

## Uno spezzamento esplicito

Per mostrare che $I$ è proiettivo lo scriviamo come addendo diretto di addendo di $R^2$. Sia
$$ \psi: R^2 \to I, \quad \psi(r, s) = 2r + (1 + \sqrt{-5})s, \qquad \varphi: I \to R^2, \quad \varphi(x) = \Bigl(-x, \tfrac{1 - \sqrt{-5}}{2}\,x\Bigr) . $$ {#eq:proj-psi-phi}
L'applicazione $\psi$ è suriettiva per definizione di $I$. L'applicazione $\varphi$ è calcolata nel campo $\mathbb{Q}(\sqrt{-5})$ e i suoi valori appartengono a $R^2$: per $x = 2u + (1 + \sqrt{-5})v$,
$$ \tfrac{1 - \sqrt{-5}}{2}\,x = (1 - \sqrt{-5})u + 3v , $$
poiché $(1 - \sqrt{-5})(1 + \sqrt{-5}) = 6$. Entrambe le applicazioni sono $R$-lineari.

::: theorem thm:proj-ideal-not-free (Un ideale proiettivo non libero) {lean="none: the proof needs arithmetic in the ring ℤ[√-5], a long computation that is not in Lean yet"}
Sia $R = \mathbb{Z}[\sqrt{-5}]$ e $I = (2, 1 + \sqrt{-5})$.

1. $\psi\varphi = \mathrm{id}_I$, quindi $R^2 \cong I \oplus \ker \psi$ e $I$ è proiettivo.
2. $I$ non è libero.
3. $\ker \psi \cong I$, quindi $I \oplus I \cong R^2$.
:::

::: proof
1. Per $x \in I$, $\psi\varphi(x) = -2x + (1 + \sqrt{-5})\tfrac{1 - \sqrt{-5}}{2}x = -2x + 3x = x$. Quindi $\varphi$ spezza la successione $0 \to \ker \psi \to R^2 \xrightarrow{\psi} I \to 0$, e $R^2 \cong I \oplus \ker \psi$. Allora $I$ è proiettivo per il @thm:proj-equivalent.

2. Due elementi qualsiasi $x, y$ di $I$ soddisfano $y \cdot x - x \cdot y = 0$, una relazione con coefficienti $y$ e $-x$ in $R$. Quindi due elementi distinti di $I$ non possono appartenere entrambi a una base, e una base di $I$ ha al più un elemento. Poiché $I \neq 0$, una base sarebbe formata da un singolo elemento $\alpha$, e allora $I = R\alpha$ sarebbe principale, il che non è vero.

3. Sia $(r, s) \in \ker \psi$, quindi $2r = -(1 + \sqrt{-5})s$. L'applicazione $(r, s) \mapsto s$ è iniettiva su $\ker \psi$, poiché $r$ è determinato da $s$ nell'anello $R$. La sua immagine è l'insieme degli $s$ tali che $(1 + \sqrt{-5})s \in 2R$. Per $s = a + b\sqrt{-5}$, il prodotto $(1 + \sqrt{-5})s = (a - 5b) + (a + b)\sqrt{-5}$ appartiene a $2R$ esattamente quando $a + b$ e $a - 5b = (a + b) - 6b$ sono pari, cioè quando $s \in I$ per l'@eq:proj-ideal. Quindi $\ker \psi \cong I$, e $R^2 \cong I \oplus I$ per il punto 1.
:::

La dimostrazione del punto 2 vale per ogni ideale non nullo di un dominio commutativo: un tale ideale è libero esattamente quando è principale. Quindi gli ideali non principali di un dominio non sono mai liberi, e il teorema mostra che alcuni di essi sono comunque proiettivi.

## L'idempotente dell'ideale

La composizione $\varphi\psi: R^2 \to R^2$ è un idempotente con immagine $\varphi(I) \cong I$, per la forma 4 del @thm:proj-equivalent. La sua matrice ha come colonne $\varphi\psi(e_1) = \varphi(2)$ e $\varphi\psi(e_2) = \varphi(1 + \sqrt{-5})$:
$$ e = \begin{pmatrix} -2 & -1 - \sqrt{-5} \\ 1 - \sqrt{-5} & 3 \end{pmatrix} . $$ {#eq:proj-ideal-idempotent}
La sua traccia è $1$. Un calcolo diretto verifica che $e^2 = e$, e l'@alg:proj-idempotent nella @sec:proj-idempotents lo fa automaticamente. La matrice $1 - e$ è l'idempotente con immagine $\ker \psi$, che il punto 3 ha identificato con $I$.

## Il teorema di Steinitz

L'anello $\mathbb{Z}[\sqrt{-5}]$ è l'anello degli interi del campo $\mathbb{Q}(\sqrt{-5})$. Steinitz descrisse tutti i moduli proiettivi finitamente generati su tali anelli [@steinitz1911]. Enunciamo il suo teorema senza dimostrazione; A7 lo dimostra per i domini di Dedekind, e T2 lo usa.

::: theorem thm:proj-steinitz (Steinitz) {lean="none: the Steinitz classification of modules over a Dedekind domain is not in Mathlib"}
Sia $R$ l'anello degli interi di un campo numerico.

1. Per ideali non nulli $J$ e $J'$, $J \oplus J' \cong R \oplus JJ'$.
2. Ogni $R$-modulo proiettivo finitamente generato $P \neq 0$ è isomorfo a $R^{n - 1} \oplus J$ per un opportuno $n \geq 1$ e un opportuno ideale non nullo $J$.
3. $R^{n - 1} \oplus J \cong R^{m - 1} \oplus J'$ esattamente quando $n = m$ e $J' = \lambda J$ per un opportuno $\lambda$ non nullo nel campo delle frazioni.
:::

Per $R = \mathbb{Z}[\sqrt{-5}]$, il punto 1 dà $I \oplus I \cong R \oplus I^2$, e $I^2 = (2)$ (@ex:ufd-ideal-factorization) è isomorfo a $R$. Questo è di nuovo il punto 3 del @thm:proj-ideal-not-free. Il punto 3 del teorema afferma che $R \oplus I$ non è isomorfo a $R^2$, poiché $I$ non è della forma $\lambda R$. Quindi $I$ non può diventare libero aggiungendo una copia di $R$. La @sec:proj-stably-free esamina i moduli per cui invece succede.

::: check chk:proj-ideal
1. Stabilisci quali tra $4$, $3 + \sqrt{-5}$, $1 + 2\sqrt{-5}$ e $6$ appartengono a $I$.
2. Calcola $\varphi(2)$ e $\varphi(1 + \sqrt{-5})$ e verifica le colonne dell'@eq:proj-ideal-idempotent.
3. Trova un elemento $(r, s) \neq 0$ di $\ker \psi$.
:::
