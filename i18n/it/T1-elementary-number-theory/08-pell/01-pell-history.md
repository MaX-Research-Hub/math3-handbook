---
title: L'equazione e la sua storia
source: content/T1-elementary-number-theory/08-pell/01-pell-history.md
source_hash: "20bab906"
translator: agent
reviewed_by: ""
---

::: definition def:pell-equation (L'equazione di Pell)
Sia $d$ un intero positivo che non è un quadrato perfetto. **L'equazione di Pell** è $x^2 - d y^2 = 1$, da risolvi in interi $x$ e $y$. Una soluzione è positiva se $x > 0$ e $y > 0$.
:::

Le soluzioni banali sono $(\pm 1, 0)$. Se $d$ fosse un quadrato $c^2$, allora $(x - cy)(x + cy) = 1$ ammetterebbe solo queste. Se $d < 0$, allora solo un numero finito di coppie rende $x^2 + |d| y^2 = 1$. Quindi il caso interessante è $d$ positivo non quadrato. Allora $x^2 - d y^2 = 1$ afferma che $x/y$ è una frazione vicina a $\sqrt d$:
$$
\frac{x}{y} - \sqrt d = \frac{1}{y(x + y\sqrt d)} .
$$
Per $d = 2$ la soluzione $(17, 12)$ dà $17/12 = 1.41666\ldots$, mentre $\sqrt 2 = 1.41421\ldots$. Ecco perché l'equazione è legata alla frazione continua di $\sqrt d$.

Nei casi piccoli bastano i tentativi. Per $d = 3$ la soluzione positiva minima è $(2, 1)$, per $d = 7$ è $(8, 3)$ e per $d = 13$ è $(649, 180)$. Per $d = 61$ i tentativi non portano a niente: la soluzione positiva minima è
$$
x = 1766319049, \qquad y = 226153980 .
$$
La @fig:pell-sizes mostra più avanti quanto è irregolare la grandezza della soluzione minima.

## Una lunga storia

La @fig:pell-history colloca gli eventi principali su una linea del tempo. Brahmagupta, nel suo Brahmasphutasiddhanta del 628, trovò come combinare due soluzioni di $x^2 - d y^2 = k$ e $x^2 - d y^2 = k'$ in una soluzione di $kk'$ [@oconnor2002pe]. Con questa composizione risolse molti casi e aveva regole per concludere quando era nota una soluzione con $k = \pm 2$ o $\pm 4$. Nel 1150 Bhaskara II diede il metodo ciclico, il chakravala, e risolse con esso $x^2 - 61y^2 = 1$ [@oconnor2002pe]. Lo usò con sicurezza, quasi certamente per esperienza e senza dimostrare che termina sempre.

::: figure fig:pell-history {fig=t1-pell-history width=0.95}
Una linea del tempo dell'equazione di Pell, non in scala. Le date per Brahmagupta, Bhaskara II e Fermat seguono [@oconnor2002pe]; le altre seguono [@lenstra2002].
:::

In Europa l'equazione apparve come una sfida. Nel 1657 Fermat chiese ai matematici inglesi di risolvere $x^2 - d y^2 = 1$ in generale, con $d = 61$ e $d = 109$ tra i suoi esempi [@oconnor2002pe; @lenstra2002]. William Brouncker trovò un metodo che nella sostanza è il metodo della frazione continua della @sec:pell-from-cf. Wallis pubblicò le lettere nel 1658. Eulero diede poi all'equazione il nome di John Pell, che non c'entrava nulla; sembra abbia confuso Pell con Brouncker [@lenstra2002]. Il nome è rimasto.

Né gli autori indiani né Brouncker dimostrarono che una soluzione esiste sempre. Lagrange diede la prima dimostrazione in un articolo scritto nel 1768 e pubblicato nel 1773 [@lagrange1773a; @lenstra2002]. La sua dimostrazione è il ragionamento con le frazioni continue del @thm:pell-existence. Negli stessi anni Lessing trovò una poesia greca con il problema del bestiame, attribuita ad Archimede, la cui risposta nasconde un'equazione di Pell con un $d$ di 15 cifre. La @sec:pell-cattle racconta questa storia.

::: check chk:pell-history
1. Trova la soluzione positiva minima di $x^2 - 6y^2 = 1$ provando $y = 1, 2, 3$.
2. Perché $x^2 - 4y^2 = 1$ ha solo le soluzioni $(\pm 1, 0)$?
3. Usa $(17, 12)$ per limitare superiormente $|17/12 - \sqrt 2|$.
:::
