---
title: "Metodi energetici e unicità"
source: content/N9-partial-differential-equations/08-energy-methods/index.md
source_hash: "508ea2ea"
translator: agent
reviewed_by: ""
---

Una barra incandescente e una corda tesa hanno inizialmente la stessa forma, e gli estremi di entrambe sono tenuti a $0$. La barra si raffredda e dimentica la sua forma. La corda oscilla e, senza attrito, oscilla per sempre. Un numero distingue le due. Per la barra è l'integrale di $u^2$, e diminuisce. Per la corda è la somma dell'energia cinetica e dell'energia elastica, e non cambia (@fig:pne-opening).

::: figure fig:pne-opening {fig=n9-pne-opening width=0.75}
Due energie sull'intervallo $(0, 1)$ con valori $0$ agli estremi, ciascuna divisa per il suo valore per $t = 0$. Il dato iniziale è $g(x) = \sin \pi x + \frac12 \sin 3\pi x$. L'equazione del calore $u_t = u_{xx}$ dà $\frac12 \int_0^1 u^2 \, dx$, e l'equazione delle onde $u_{tt} = u_{xx}$ con $u_t = 0$ per $t = 0$ dà $\frac12 \int_0^1 (u_t^2 + u_x^2) \, dx$.
:::

Un integrale di questo tipo si può seguire usando solo l'equazione, anche quando non si conosce nessuna formula per $u$. Una soluzione con dati $0$ ha energia $0$, quindi è $0$. Perciò il problema ha al più una soluzione. In questo capitolo usiamo questa idea per tutte e tre le equazioni modello, sempre nello stesso modo: moltiplicare, integrare per parti e guardare il segno.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare l'unicità per i problemi di Dirichlet, Neumann e Robin, e per il calore e le onde su un insieme limitato;
- trovare la funzione con l'integrale di Dirichlet minimo, e dire quando non esiste;
- dimostrare che le onde hanno velocità finita in ogni dimensione, e che il problema di Cauchy in $\mathbb{R}^3$ è ben posto;
- stimare il decadimento del calore e delle onde smorzate, e dimostrare che il passato di un flusso di calore è unico;
- determinare l'energia che uno schema alle differenze conserva o perde.

## Prerequisiti

Da questo libro: il principio del massimo per le funzioni armoniche (Capitolo 3), la formula di Kirchhoff e lo schema leapfrog (Capitolo 6), e lo spazio dell'energia con gli autovalori del laplaciano (Capitolo 7). Le Sezioni 8.1, 8.4 e 8.5 non usano il Capitolo 7. Da N6: derivazione sotto il segno di integrale (@thm:mct-parameter-derivative). Da N7: il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet).

L'insieme $U$ è un aperto di $\mathbb{R}^n$, con $n \ge 1$. Se usiamo il versore normale esterno $\nu$ o un integrale su $\partial U$, allora $U$ è limitato e $\partial U$ è regolare. Per $n = 1$ questo significa un'unione finita di intervalli a distanza positiva l'uno dall'altro, e l'integrale su $\partial U$ è una somma sugli estremi. *Di classe $C^k$ su $\bar U$* significa: di classe $C^k$ su un aperto che contiene $\bar U$. Per $\bar U \times [0, T]$ e $\bar U \times (0, T]$ prendiamo un aperto di $\mathbb{R}^{n+1}$ nello stesso modo. Il teorema della divergenza dell'@eq:plp-divergence vale per funzioni di questo tipo. Per $\mathbb{R}^n \times [0, T]$, e per $\Omega \times [0, T]$ con $\Omega$ aperto, manteniamo la convenzione del Capitolo 6: le derivate per $0 < t < T$ si prolungano a funzioni continue per $0 \le t \le T$. Le funzioni sono reali, e $\lVert \cdot \rVert$ e $\langle \cdot, \cdot \rangle$ sono quelli di $L^2(U)$.
