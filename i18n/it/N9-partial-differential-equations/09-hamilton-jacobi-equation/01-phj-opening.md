---
title: Fronti d'onda
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/01-phj-opening.md
source_hash: "f0ea5097"
translator: agent
reviewed_by: ""
---

Sia $K \subset \mathbb{R}^n$ un insieme chiuso non vuoto. L'incendio che parte da $K$ e si propaga con velocità $1$ raggiunge $x$ dopo il tempo
$$ d_K(x) = \min_{y \in K} |x - y| , $$ {#eq:phj-distance}
la distanza da $x$ a $K$. Il minimo esiste, poiché contano solo i punti di $K$ in una palla chiusa intorno a $x$. Quale equazione soddisfa questa funzione?

::: proposition prop:phj-distance (L'equazione della distanza)
La funzione $d_K$ è lipschitziana con costante $1$. Se $x \notin K$ e $d_K$ è differenziabile in $x$, allora $|\nabla d_K(x)| = 1$. In tal caso esiste uno e un solo punto $y \in K$ più vicino a $x$, e $\nabla d_K(x) = \frac{x - y}{|x - y|}$.
:::

::: proof
La stima lipschitziana è la @prop:ms-distance-to-set-lipschitz. Dà $|\nabla d_K(x)| \le 1$ in ogni punto di differenziabilità.

Sia $y$ un punto più vicino a $x$, sia $r = |x - y| = d_K(x) > 0$ e $e = \frac{x - y}{r}$. Per $0 < h < r$ il punto $x - he$ ha distanza $r - h$ da $y$, quindi $d_K(x - he) \le r - h$. Quindi $d_K(x) - d_K(x - he) \ge h$, e dividendo per $h$ e passando al limite per $h \to 0$ ottieni $\nabla d_K(x) \cdot e \ge 1$. Per la disuguaglianza di Cauchy-Schwarz, $|\nabla d_K(x)| \ge 1$, quindi vale $1$, e l'uguaglianza in questa disuguaglianza dà $\nabla d_K(x) = e$. Quindi il gradiente determina $y = x - re$.
:::

::: lean prop:phj-distance
:::

::: definition def:phj-eikonal (Equazione iconale)
Sia $c$ una funzione continua positiva su un aperto $U \subseteq \mathbb{R}^n$. L'equazione
$$ |\nabla u(x)| = \frac{1}{c(x)} $$ {#eq:phj-eikonal}
si chiama **equazione iconale** con velocità $c$.
:::

::: lean def:phj-eikonal
:::

Il nome viene dalla parola greca per «immagine», perché l'equazione governa i fronti di luce in ottica. Un fronte di luce passa per $x$ con velocità $c(x)$ lungo la sua normale, al tempo $u(x)$. Per la proposizione, $d_K$ non è differenziabile in nessun $x \notin K$ con due punti più vicini.

::: example ex:phj-disc (Dentro una circonferenza)
Sia $K$ la circonferenza unitaria. Allora $d_K(x) = \big| 1 - |x| \big|$. Fuori dal disco chiuso vale $|x| - 1$, che è liscia. Dentro vale $1 - |x|$, con un punto angoloso al centro, dove ogni punto della circonferenza è più vicino. Nessun'altra scelta evita il punto angoloso. Sia $u$ di classe $C^1$ nel disco aperto, continua sul disco chiuso e $0$ sulla circonferenza. Allora $u$ ha un massimo o un minimo in un punto interno (@thm:extreme-value-rn). Lì $\nabla u = 0$, quindi $|\nabla u| = 1$ non vale.
:::

Quindi il problema al contorno per $|\nabla u| = 1$ nel disco non ha una soluzione di classe $C^1$. Se chiediamo l'equazione solo quasi ovunque, ci sono troppe soluzioni.

::: example ex:phj-zigzag (Troppe soluzioni)
Considera $|u'| = 1$ su $(-1, 1)$ con $u(\pm 1) = 0$. La distanza dal bordo è $1 - |x|$. Ma ogni funzione a zigzag con pendenze $1$ e $-1$ che parte e arriva a $0$ soddisfa l'equazione, tranne nei suoi punti angolosi. La distanza ne ha uno solo, rivolto verso l'alto. Ogni altro zigzag ne ha uno rivolto verso il basso.
:::

Quindi il capitolo pone due domande. Dove esiste una soluzione liscia, e fino a dove si prolunga? Come si può continuare con i punti angolosi, e che cosa distingue la continuazione giusta?

::: check chk:phj-opening
1. Sia $K = \{(1, 0), (-1, 0)\}$ nel piano. Dove $d_K$ non è differenziabile?
2. Un fronte si muove con velocità $c = 2$ e parte dalla retta $x_2 = 0$. Trova $u$ per $x_2 > 0$ e verifica l'@eq:phj-eikonal.
:::
