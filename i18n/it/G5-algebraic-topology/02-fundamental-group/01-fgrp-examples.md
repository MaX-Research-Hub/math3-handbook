---
title: Lacci su un toro
source: content/G5-algebraic-topology/02-fundamental-group/01-fgrp-examples.md
source_hash: "3a356b64"
translator: agent
reviewed_by: ""
---

Sul toro della @fig:fgrp-opening il piccolo laccio $c$ si riduce al suo punto base, mentre il meridiano $a$ e la longitudine $b$ sembrano non farlo. Il Capitolo 1 non può dimostrare questo. Ogni laccio è un'applicazione definita su un intervallo, che è contraibile, quindi come applicazioni di $[0, 1]$ tutti e tre sono omotopi a una costante. La deformazione che ci serve tiene fermi gli estremi del laccio nel punto base. Questa sezione richiama cammini e lacci e mostra perché gli estremi devono restare fissi.

## Cammini e lacci

Come nel Capitolo 1, un'applicazione è una funzione continua e $I = [0, 1]$. Un *cammino* in uno spazio $X$ è un'applicazione $f \colon I \to X$. Va da $f(0)$ a $f(1)$. N3 definisce i cammini negli spazi metrici (@def:mcon-path) e G1 usa la stessa definizione per gli spazi: $X$ è connesso per archi quando due punti qualsiasi sono uniti da un cammino (@def:tcon-path-connected).

::: definition def:fgrp-loop (Laccio in un punto)
Sia $x_0 \in X$. Un **laccio in un punto** $x_0$ è un cammino $f \colon I \to X$ con $f(0) = f(1) = x_0$. Il punto $x_0$ è il punto base del laccio. Il laccio costante $c_{x_0}$ ha valore $x_0$ per ogni $s \in I$.
:::

Un laccio in $x_0$ equivale a un'applicazione dalla circonferenza. L'applicazione quoziente $\omega_1 \colon I \to S^1$, $\omega_1(s) = (\cos 2\pi s, \sin 2\pi s)$, incolla $0$ a $1$ e induce un omeomorfismo $I/\{0 \sim 1\} \cong S^1$ (@prop:spq-circle). Un laccio $f$ soddisfa $f(0) = f(1)$, quindi per il @thm:spq-quotient-universal esiste esattamente un'applicazione $\hat{f} \colon S^1 \to X$ tale che $\hat{f} \circ \omega_1 = f$, e $\hat{f}(1, 0) = x_0$. Viceversa, ogni applicazione $g \colon S^1 \to X$ con $g(1, 0) = x_0$ dà il laccio $g \circ \omega_1$.

::: example ex:fgrp-circle-loops (Lacci nella circonferenza)
Per ogni intero $n$ sia
$$ \omega_n(s) = (\cos 2\pi n s, \sin 2\pi n s) \qquad (s \in I) . $$ {#eq:fgrp-omega}
È un laccio in $S^1$ in $(1, 0)$. Per $n > 0$ percorre $n$ volte la circonferenza in senso antiorario, per $n < 0$ la percorre $|n|$ volte in senso orario, e $\omega_0$ è il laccio costante. Se leggi $\mathbb{R}^2$ come $\mathbb{C}$, allora $\omega_n(s) = e^{2\pi i n s} = \omega_1(s)^n$. La Sezione 2.5 dimostra che due qualsiasi di questi lacci non si deformano l'uno nell'altro con il punto base fisso.
:::

::: example ex:fgrp-torus-loops (Lacci su un toro)
Come dice G1, il toro $T^2$, il quadrato con la parola $a b a^{-1} b^{-1}$, è omeomorfo a $S^1 \times S^1$ (@prop:spq-circle e il paragrafo successivo). Prendi il punto base $x_0 = ((1, 0), (1, 0))$. I lacci
$$ a(s) = (\omega_1(s), (1, 0)) , \qquad b(s) = ((1, 0), \omega_1(s)) $$
sono continui per il @thm:spq-product-universal. Nel quadrato, $a$ percorre il lato inferiore e $b$ il lato sinistro, e ogni vertice del quadrato è $x_0$. Per interi $m$ e $n$ il laccio $s \mapsto (\omega_m(s), \omega_n(s))$ percorre $m$ volte il primo fattore e $n$ volte il secondo. Nel quadrato è il segmento da $(0, 0)$ a $(m, n)$, letto modulo $1$ in ogni coordinata.
:::

La bottiglia di Klein $K$ del Capitolo 1 è il quadrato con la parola $a b a b^{-1}$ (@sec:htpy-examples). Il suo quadrato differisce da quello del toro solo nella direzione di un lato $a$. Anche qui tutti e quattro gli angoli diventano un solo punto, e le due lettere danno due lacci $a$ e $b$. Il Capitolo 3 calcola il gruppo di $K$. Lì la parola dà la relazione $a b a b^{-1} = 1$, cioè $b^{-1} a b = a^{-1}$. Il Capitolo 3 mostra che $a$ e $b$ non commutano, quindi $K$ e $T^2$ hanno gruppi diversi.

Sulla sfera $S^2$, invece, un laccio nel polo nord dovrebbe ridursi al polo sulla sfera, come un elastico che scivola via da una pallina. La Sezione 2.6 lo dimostra quando il laccio evita un punto. Il caso generale richiede attenzione, poiché un laccio può passare per ogni punto di $S^2$.

## Perché gli estremi restano fissi

Sia $f$ un cammino da $x_0$ a $x_1$. La formula
$$ H(s, t) = f((1 - t) s) $$
è un'omotopia da $f$ al cammino costante in $x_0$. È continua, poiché è $f$ composta con un'applicazione continua $I \times I \to I$. Al tempo $t$ il cammino è $f$ su $[0, 1 - t]$, percorso alla velocità $1 - t$. Quindi come applicazioni $I \to X$ tutti i cammini in $X$ che partono da $x_0$ sono omotopi, e la relazione $\simeq$ del Capitolo 1 non vede niente dei lacci sul toro. L'omotopia $H$ sposta l'estremo lungo $f$ fino a riportarlo in $x_0$. Se lo vietiamo e manteniamo tutti e due gli estremi fissi per ogni $t$, allora la questione della @fig:fgrp-opening ha senso.

Fissare gli estremi ha un secondo uso. Due lacci in $x_0$ possono essere percorsi uno dopo l'altro, e il risultato è di nuovo un laccio in $x_0$. La Sezione 2.2 ne fa un prodotto, e la Sezione 2.3 mostra che le classi di lacci formano un gruppo rispetto a questo prodotto.

Si potrebbe anche lasciare che il punto base si muova e deformare un laccio come applicazione $S^1 \to X$, con l'omotopia del Capitolo 1. Questa relazione è più grossolana. La Sezione 2.4 mostra che cambia la classe di un laccio solo per una coniugazione nel gruppo (@thm:fgrp-homotopy-invariance). Sul toro il gruppo è abeliano, quindi lì le due relazioni coincidono, e il meridiano non si riduce nemmeno quando il suo punto base può muoversi.

::: check chk:fgrp-examples
1. Scrivi il laccio $\omega_3$ dell'@eq:fgrp-omega come potenza di $\omega_1$ in $\mathbb{C}$. Quante volte $\omega_{-2}$ passa per il punto $(-1, 0)$?
2. Sia $f$ un laccio in $x_0$. L'omotopia $H(s, t) = f((1 - t) s)$ è un'omotopia di lacci in $x_0$, cioè vale $H(1, t) = x_0$ per ogni $t$?
3. Nel quadrato del toro, quale laccio dell'@ex:fgrp-torus-loops è la diagonale da $(0, 0)$ a $(1, 1)$?
:::
