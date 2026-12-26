---
title: Identità di Green e funzione di Green
source: content/N9-partial-differential-equations/04-green-poisson/02-pgn-representation.md
source_hash: "c3b4339e"
translator: agent
reviewed_by: ""
---

## Due identità

In questa parte $U$ è limitato e ha bordo liscio, così il teorema della divergenza dell'@eq:plp-divergence è valido. Siano $u$ e $v$ di classe $C^2$ su un aperto che contiene $\bar U$. Il campo $v \nabla u$ ha divergenza $v \Delta u + \nabla v \cdot \nabla u$. Il teorema della divergenza dà la prima identità di Green
$$ \int_U (v \Delta u + \nabla v \cdot \nabla u) \, dx = \int_{\partial U} v \, \partial_\nu u \, dS . $$ {#eq:pgn-green-first}
Scambia $u$ e $v$ e sottrai. I termini con due gradienti si cancellano, e si ottiene la seconda identità di Green
$$ \int_U (v \Delta u - u \Delta v) \, dx = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$ {#eq:pgn-green-second}

In una dimensione la seconda identità è $\int_a^b (v u'' - u v'') \, dx = [v u' - u v']_a^b$, l'identità su cui si basano i problemi al contorno di N4.

## La formula di rappresentazione

Sostituisci $v(y) = \Phi(y - x)$ nella seconda identità. Questa $v$ è armonica tranne che in $y = x$. Rimuoviamo quindi una palla piccola attorno a $x$, come nella @fig:pgn-excised. Il bordo della palla dà il valore $u(x)$.

::: theorem thm:pgn-representation (Formula di rappresentazione) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
Sia $U$ un aperto limitato in $\mathbb{R}^n$ con bordo liscio, e sia $u$ di classe $C^2$ su un aperto che contiene $\bar U$. Allora per ogni $x \in U$
$$ u(x) = \int_U \Phi(y - x) \big( {-\Delta u}(y) \big) \, dy + \int_{\partial U} \Big( \Phi(y - x) \, \partial_\nu u(y) - u(y) \, \partial_\nu \Phi(y - x) \Big) \, dS(y) . $$ {#eq:pgn-representation}
Qui $\partial_\nu \Phi(y - x)$ è la derivata normale rispetto a $y$.
:::

::: figure fig:pgn-excised {fig=n9-pgn-excised width=0.6}
La regione $U$ privata di una palla piccola attorno a $x$. La normale esterna dell'insieme restante punta verso l'interno della palla sulla sfera piccola. Quando il raggio $\varepsilon$ tende a $0$, l'integrale sulla sfera piccola tende a $-u(x)$.
:::

::: proof
*Passo 1: rimuovere una palla.* Sia $\bar B(x, \varepsilon) \subset U$ e $V_\varepsilon = U \setminus \bar B(x, \varepsilon)$. Questo insieme ha bordo liscio, composto da $\partial U$ e dalla sfera piccola. Su un aperto che contiene $\bar V_\varepsilon$ la funzione $v(y) = \Phi(y - x)$ è di classe $C^2$, e $\Delta v = 0$. La seconda identità su $V_\varepsilon$ dà
$$ \int_{V_\varepsilon} v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS + \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$

*Passo 2: la sfera piccola.* Sia $M$ un maggiorante di $|\nabla u|$ su $\bar U$. Poiché $v$ è costante sulla sfera, il primo termine lì è in valore assoluto al più $M |\Phi(\varepsilon e_1)| \, n\omega_n \varepsilon^{n-1}$. Questo tende a $0$, come nella dimostrazione del @thm:pgn-newtonian. Nel secondo termine $\nu$ punta verso $x$, quindi $\partial_\nu v = \frac{1}{n\omega_n \varepsilon^{n-1}}$ per l'@eq:pgn-gradient. Quindi il secondo termine è $-M_u(x, \varepsilon)$, e tende a $-u(x)$.

*Passo 3: l'integrale di volume.* La funzione $\Delta u$ è limitata su $\bar U$, e $v$ è integrabile su $U$. Per la convergenza dominata l'integrale su $V_\varepsilon$ tende all'integrale su $U$. Quindi
$$ \int_U v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS - u(x) , $$
che è la tesi.
:::

Se $u$ si annulla vicino a $\partial U$, resta solo il primo integrale, e la formula è di nuovo l'@eq:pgn-delta. Se $u$ è armonica, resta solo il secondo.

::: pitfall pit:pgn-too-many-data (La formula non è una soluzione)
Per $u$ armonica la formula richiede $u$ e $\partial_\nu u$ sul bordo. Per il @cor:plp-uniqueness i valori di $u$ determinano già $u$, e quindi determinano anche $\partial_\nu u$. Ora metti nel secondo membro due funzioni che non sono compatibili. Il risultato è armonico in $U$, ma i suoi valori e la sua derivata normale sul bordo non sono entrambi quelli dati.
:::

## La funzione di Green

Per eliminare l'incognita $\partial_\nu u$, sostituiamo $\Phi(y - x)$ con una funzione con la stessa singolarità che vale $0$ sul bordo.

::: definition def:pgn-green (Funzione di Green del laplaciano)
Sia $U$ un aperto limitato. Supponi che per ogni $x \in U$ esista una funzione $h_x$ continua su $\bar U$, armonica su $U$, e uguale a $\Phi(y - x)$ per $y \in \partial U$. Allora la **funzione di Green del laplaciano**, per $U$ è
$$ G(x, y) = \Phi(y - x) - h_x(y) , \qquad x \in U , \ y \in \bar U , \ y \ne x . $$ {#eq:pgn-green}
:::

::: lean def:pgn-green
:::

Per essere precisi, questa è la funzione di Green di $-\Delta$ con valore $0$ sul bordo. È la temperatura in $y$ prodotta da una sorgente unitaria in $x$, quando il bordo è mantenuto a $0$. In elettrostatica $\partial U$ è un conduttore a potenziale $0$, e $-h_x$ è il potenziale della carica che la carica in $x$ induce sul conduttore. Per ogni $x$ la funzione $h_x$ risolve un problema di Dirichlet con dati continui. Quindi $U$ ha una funzione di Green non appena il problema di Dirichlet su $U$ è risolvibile per tutti i dati continui. Troviamo $G$ per una palla nella @sec:pgn-ball. La @sec:pgn-perron tratta insiemi generali, e il @cor:pgn-green-exists dà la condizione in quel caso.

::: example ex:pgn-interval (Una dimensione)
Per $n = 1$ e $U = (0, 1)$ la funzione $-\frac12 |y - x|$ svolge il ruolo di $\Phi(y - x)$, poiché la sua derivata salta di $-1$ in $x$. Le funzioni armoniche sono le affini, e $h_x(y) = -\frac12 (x + y) + xy$ ha i valori giusti in $y = 0$ e $y = 1$. Quindi
$$ G(x, y) = \tfrac12 (x + y) - \tfrac12 |y - x| - xy = \min(x, y) - xy , $$
che è la funzione a tenda di N4 (@ex:bvp-green-tent).
:::

Ora supponi che $\partial U$ sia liscio e che $h_x$ sia di classe $C^2$ su un aperto che contiene $\bar U$. Allora la seconda identità per $u$ e $v = h_x$ è
$$ 0 = -\int_U h_x \Delta u \, dy + \int_{\partial U} (h_x \, \partial_\nu u - u \, \partial_\nu h_x) \, dS . $$
Sottraila dall'@eq:pgn-representation. Su $\partial U$ la funzione $h_x$ coincide con $\Phi(y - x)$, quindi i termini con $\partial_\nu u$ si cancellano. Per $-\Delta u = f$ su $U$ e $u = g$ su $\partial U$ il risultato è
$$ u(x) = \int_U G(x, y) f(y) \, dy - \int_{\partial U} g(y) \, \partial_\nu G(x, y) \, dS(y) . $$ {#eq:pgn-green-solution}

Questa formula dice quale deve essere $u$, se esiste una soluzione $u$ di classe $C^2$ su un intorno aperto di $\bar U$. Non dimostra che esista. Per una palla e $f = 0$ dimostreremo che il secondo integrale è una soluzione per ogni $g$ continua.

::: proposition prop:pgn-symmetry (Proprietà della funzione di Green) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
Sia $U$ un aperto limitato che ha una funzione di Green $G$.

1. Esiste una sola funzione di Green per $U$.
2. $G(x, y) \ge 0$. Se $U$ è connesso, allora $G(x, y) > 0$ per ogni $x \ne y$ in $U$.
3. Supponi che $\partial U$ sia liscio e che ogni $h_x$ sia di classe $C^2$ su un aperto che contiene $\bar U$. Allora $G(x, y) = G(y, x)$ per ogni $x \ne y$ in $U$.
:::

La dimostrazione è l'oggetto dell'@exr:pgn-symmetry. Se $U$ non è connesso, una sorgente in una componente non riscalda le altre, e $G(x, y) = 0$ per $x$ e $y$ in componenti diverse.

La simmetria ha un significato sorprendente. Una sorgente in $x$ scalda il punto $y$ quanto una sorgente uguale in $y$ scalderebbe $x$. Questo vale anche se $x$ si trova in un'insenatura stretta e $y$ in mare aperto.

Per $n \ge 3$ la funzione $\Phi$ è positiva su $\partial U$, quindi $h_x \ge 0$ e
$$ 0 \le G(x, y) \le \Phi(y - x) . $$ {#eq:pgn-green-bound}
Un muro freddo può solo abbassare la temperatura.

::: check chk:pgn-representation
1. Sostituisci $v = 1$ nell'@eq:pgn-green-first. Quale condizione su $f$ e $h$ ottieni per $-\Delta u = f$ su $U$ e $\partial_\nu u = h$ su $\partial U$?
2. Sia $u$ armonica su un aperto che contiene $\bar B(x, r)$. Usa l'@eq:pgn-representation su $B(x, r)$ per dimostrare di nuovo la proprietà del valor medio.
3. Siano $U_1 \subset U_2$ insiemi limitati con funzioni di Green $G_1$ e $G_2$. Quale delle due è maggiore, per $x \ne y$ in $U_1$?
:::
