---
title: Il problema dell'esistenza
source: content/G6-riemann-surfaces/04-hodge-decomposition/01-hodg-examples.md
source_hash: "e16a7508"
translator: agent
reviewed_by: ""
---

Su alcune superfici una formula dà una funzione meromorfa. Su altre non esiste nessuna formula, e si deve dimostrare che una funzione esiste. Questa sezione descrive tutti e due i casi e l'idea che Riemann ebbe per il secondo.

## Superfici con e senza formule

Su $\mathbb{P}^1$ la funzione $z$ è meromorfa, con un polo semplice in $\infty$. Su un toro $\mathbb{C}/\Lambda$ la funzione $\wp$ è meromorfa, con un polo doppio (@def:ell-wp, @thm:ell-wp-elliptic). Sulla superficie $y^2 = x^5 - 1$ le coordinate $x$ e $y$ sono meromorfe. In ogni caso la superficie è nota attraverso le sue funzioni.

::: example ex:hodg-l-shape (Una superficie incollata da una L)
Siano $a, b > 0$ e sia $P$ il poligono a forma di L formato dal quadrato unitario $[0, 1]^2$, dal rettangolo $[1, 1 + a] \times [0, 1]$ alla sua destra e dal rettangolo $[0, 1] \times [1, 1 + b]$ in alto. Incolla i lati opposti per traslazioni: il lato sinistro $\{ 0 \} \times [0, 1]$ con $\{ 1 + a \} \times [0, 1]$, il lato $\{ 0 \} \times [1, 1 + b]$ con $\{ 1 \} \times [1, 1 + b]$, il lato inferiore $[0, 1] \times \{ 0 \}$ con $[0, 1] \times \{ 1 + b \}$, e $[1, 1 + a] \times \{ 0 \}$ con $[1, 1 + a] \times \{ 1 \}$. Chiama $X_{a, b}$ il quoziente.

In un punto interno a $P$, la coordinata $z = x + iy$ è una carta. In un punto interno a un lato, un semidisco da ognuno dei due lati incollati si combina in un disco, ancora con $z$ come carta a meno di una traslazione. Tutti i vertici diventano un unico punto $q$. Lì gli angoli interni sono $\pi/2$ in cinque vertici, $3\pi/2$ nel vertice $(1, 1)$ e $\pi$ in $(1, 0)$ e in $(0, 1)$, dove due lati incollati formano una retta. La somma è $6 \pi$. Quindi un piccolo intorno di $q$ è un cono di angolo totale $6 \pi$, tre giri completi, e una carta in $q$ è una funzione $w$ con $w^3 = z$, dove $z$ è misurato dal vertice. Tutte le applicazioni di transizione sono olomorfe, e $X_{a, b}$ è una superficie di Riemann compatta.

L'incollaggio ha un vertice, quattro spigoli e una faccia, quindi $\chi = 1 - 4 + 1 = -2$ e il genere è $2$. La forma $dz$ è invariante per traslazioni, quindi è un differenziale olomorfo su $X_{a, b}$. In $q$ vale $d(w^3) = 3 w^2 \, dw$, con uno zero di ordine $2$.
:::

Per $a$ e $b$ qualsiasi, la costruzione non dà nessuna formula per un secondo differenziale olomorfo né per una funzione meromorfa non costante. Non c'è un reticolo, quindi non esiste una somma periodica come quella per $\wp$. Lo stesso vale per una superficie ottenuta ritagliando dischi da una superficie data e ricomponendoli in altro modo. Il capitolo dimostra che per ogni superficie di Riemann compatta $X$ di genere $g$ si ha $\dim \Omega(X) = g$ e che $X$ ammette funzioni meromorfe non costanti.

## L'idea di Riemann

La parte reale di una funzione olomorfa è armonica, e una funzione armonica è la parte reale di una funzione olomorfa vicino a ogni punto. Si possono quindi cercare prima funzioni armoniche con un comportamento assegnato. Per una funzione reale $u$ su una regione $D$, l'integrale di Dirichlet

$$ E(u) = \int_D (u_x^2 + u_y^2) \, dx \, dy $$ {#eq:hodg-dirichlet-integral}

misura l'energia di $u$. Supponi che $u$ abbia l'energia minima tra tutte le funzioni con gli stessi valori al bordo. Per ogni $v$ liscia a supporto compatto in $D$, la funzione $t \mapsto E(u + t v)$ è allora minima in $t = 0$. La sua derivata lì è $0$, e l'integrazione per parti dà

$$ 0 = 2 \int_D (u_x v_x + u_y v_y) \, dx \, dy = - 2 \int_D (u_{xx} + u_{yy}) \, v \, dx \, dy . $$

Poiché $v$ è arbitraria, $u$ è armonica. Riemann usò questo argomento per trovare funzioni armoniche sulle sue superfici, e lo chiamò il principio di Dirichlet [@riemann1851; @riemann1857]. Diede per scontato che l'energia minima sia raggiunta: le energie sono numeri $\ge 0$, quindi ammettono un estremo inferiore.

Un estremo inferiore non è per forza un minimo. Weierstrass fornì un esempio nel 1870 [@weierstrass1870].

::: example ex:hodg-weierstrass (Energia senza minimo)
Per funzioni $\varphi$ di classe $C^1$ su $[-1, 1]$ con $\varphi(-1) = 0$ e $\varphi(1) = 1$, poni $J(\varphi) = \int_{-1}^{1} x^2 \varphi'(x)^2 \, dx$. Per $\varepsilon > 0$ poni

$$ \varphi_\varepsilon(x) = \frac{1}{2} + \frac{\arctan(x/\varepsilon)}{2 \arctan(1/\varepsilon)} , \qquad \varphi_\varepsilon'(x) = \frac{1}{2 \arctan(1/\varepsilon)} \cdot \frac{\varepsilon}{x^2 + \varepsilon^2} . $$

Poiché $x^2 \le x^2 + \varepsilon^2$,

$$ J(\varphi_\varepsilon) \le \frac{1}{4 \arctan(1/\varepsilon)^2} \int_{-1}^{1} \frac{\varepsilon^2 \, dx}{x^2 + \varepsilon^2} = \frac{2 \varepsilon \arctan(1/\varepsilon)}{4 \arctan(1/\varepsilon)^2} = \frac{\varepsilon}{2 \arctan(1/\varepsilon)} \to 0 . $$

Quindi l'estremo inferiore di $J$ è $0$. Non è raggiunto: $J(\varphi) = 0$ imporrebbe $\varphi' = 0$ per $x \ne 0$, e $\varphi$ sarebbe costante.
:::

I risultati di Riemann erano corretti, ma la dimostrazione aveva una lacuna. Schwarz dimostrò l'esistenza delle funzioni armoniche con un altro metodo [@schwarz1870]. Hilbert tornò al problema dell'energia minima nel 1900 e dimostrò che il minimo esiste in casi come quello di Riemann [@hilbert1900]. Weyl rese il metodo breve nel 1940 con le proiezioni ortogonali [@weyl1940]. Seguiamo quest'ultima strada.

Il piano ha tre passi.

1. Completare lo spazio delle $1$-forme lisce con il loro prodotto scalare. In uno spazio completo una successione minimizzante converge, quindi esiste un punto di un sottospazio chiuso alla distanza minima.
2. Mostrare che il limite, un elemento di uno spazio astratto, è una forma liscia.
3. Usare le forme armoniche trovate in questo modo per costruire differenziali meromorfi, e contare i parametri per trovarne uno della forma $df$.

::: check chk:hodg-examples
1. Nell'@ex:hodg-l-shape, poni $a = b = 1$. Dividi $P$ in tre quadrati unitari, e conta i vertici, gli spigoli e i quadrati della superficie incollata. Trova di nuovo il genere.
2. Per il @thm:sdf-degree un differenziale olomorfo non nullo su una superficie compatta di genere $g$ ha $2g - 2$ zeri, contati con l'ordine, quando la superficie ammette una funzione meromorfa non costante. Verificalo per $dz$ su $X_{a, b}$.
3. Calcola $J(\varphi)$ dell'@ex:hodg-weierstrass per $\varphi(x) = (1 + x)/2$, e trova un $\varepsilon$ per cui $\varphi_\varepsilon$ fa meglio.
:::
