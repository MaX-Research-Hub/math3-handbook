---
title: Stretta e larga
source: content/N8-fourier-analysis/11-uncertainty/01-uncp-examples.md
source_hash: "3b21569e"
translator: agent
reviewed_by: ""
---

## Dilatazione

Se $g(x) = f(\delta x)$ con $\delta > 0$, allora $\hat g(\xi) = \delta^{-1} \hat f(\xi/\delta)$ (@prop:ftr-rules). Quindi una dilatazione rende più stretta una delle due funzioni e più larga l'altra, con fattori reciproci. Per la gaussiana questo è il prodotto delle ampiezze della @fig:uncp-opening. Ma un'altra funzione potrebbe essere stretta da entrambe le parti. Per escluderlo serve una stima valido per tutte le funzioni.

Un'ampiezza nel senso più rigido è la lunghezza di un intervallo all'esterno del quale la funzione è $0$. Con questa misura nessuna funzione è stretta da entrambe le parti, per una ragione che viene dall'analisi complessa.

::: proposition prop:uncp-compact-support (Trasformate di funzioni a supporto compatto) {lean="none: Mathlib has no entire extension of the transform of a function with compact support"}
Sia $f \in L^1(\mathbb{R})$ uguale a $0$ quasi ovunque fuori da $[-R, R]$.

1. La funzione
$$ F(z) = \int_{-R}^{R} f(x) \, e^{-2\pi i x z} \, dx \qquad (z \in \mathbb{C}) $$ {#eq:uncp-extension}
è intera, coincide con $\hat f$ su $\mathbb{R}$ e soddisfa $|F(\xi + i\eta)| \le e^{2\pi R |\eta|} \lVert f \rVert_1$.
2. Se $\hat f$ è $0$ su un insieme di numeri reali con un punto di accumulazione, allora $f = 0$ quasi ovunque. Quindi per $f \ne 0$ le funzioni $f$ e $\hat f$ non possono entrambe avere supporto compatto.
:::

::: proof
Per la parte 1, sviluppa l'esponenziale. Per $z$ fissato, le somme parziali di $\sum_k \frac{(-2\pi i x z)^k}{k!} f(x)$ sono maggiorate in modulo da $e^{2\pi R |z|} |f(x)|$, che è integrabile. Per la convergenza dominata (@thm:mct-dominated),
$$ F(z) = \sum_{k=0}^{\infty} \frac{(-2\pi i)^k}{k!} \Big( \int_{-R}^R x^k f(x) \, dx \Big) z^k . $$
Questa serie di potenze converge per ogni $z$, quindi $F$ è intera. La maggiorazione segue da $|e^{-2\pi i x (\xi + i\eta)}| = e^{2\pi x \eta}$.

Per la parte 2, $F$ è $0$ su un insieme con un punto di accumulazione, quindi $F = 0$ (@thm:cif-identity). Allora $\hat f = 0$ e $f = 0$ quasi ovunque (@cor:ftr-injective).
:::

Una funzione in $L^2(\mathbb{R})$ a supporto compatto appartiene a $L^1(\mathbb{R})$ per la disuguaglianza di Cauchy-Schwarz, quindi la proposizione vale anche per questa funzione. La prima parte vale in modo più generale. Se $e^{c|x|} f$ è integrabile per ogni $c > 0$, allora l'integrale su $\mathbb{R}$ al posto di $[-R, R]$ è una funzione intera, con la stessa dimostrazione e la maggiorazione $e^{2\pi |z| |x|} |f(x)|$. Useremo questo fatto nella Sezione 11.4.

## Un tono breve

Un tono di frequenza $\nu$ che dura per il tempo $T$ è la funzione $f(t) = e^{2\pi i \nu t}$ su $[-\frac T2, \frac T2]$ e $0$ altrove. La trasformata del rettangolo (@ex:ftr-four) e la regola di modulazione danno
$$ \hat f(\xi) = \frac{\sin \pi T (\xi - \nu)}{\pi (\xi - \nu)} . $$ {#eq:uncp-tone}
Il picco principale è in $\nu$, tra gli zeri $\nu - \frac1T$ e $\nu + \frac1T$. Un tono puro ha una sola frequenza, ma un tono che termina ha una banda di frequenze di ampiezza circa $\frac2T$.

::: example ex:uncp-tone (Un tono di 440 hertz)
Sia $\nu = 440$ Hz. Se il tono dura un secondo, il picco si estende da $439$ a $441$ Hz. Se dura un centesimo di secondo, il picco si estende da $340$ a $540$ Hz. Questo contiene le frequenze di diverse note del pianoforte da entrambe le parti, e si sente un clic più che una nota.
:::

Le Sezioni 11.2 e 11.3 misurano l'ampiezza con la varianza, e la Sezione 11.4 con il tasso di decadimento. La Sezione 11.5 torna al supporto compatto e dimostra un viceversa della parte 1. La Sezione 11.6 tratta i gruppi ciclici finiti, e la Sezione 11.7 tratta tempo e frequenza insieme.

::: check chk:uncp-examples
1. Sia $f$ l'indicatrice di $[0, 1]$. Quanti zeri può avere $\hat f$ in un intervallo limitato?
2. Un impulso radar dura $1$ microsecondo. Quanta ampiezza ha il picco principale della sua trasformata?
3. Esiste una funzione $f \ne 0$ in $L^1(\mathbb{R})$ a supporto compatto tale che $\hat f(\xi) = 0$ per ogni $\xi > 100$?
:::
