---
title: Esistono molte funzioni di Morse
source: content/G9-differential-topology/06-morse-theory/03-mrse-existence.md
source_hash: "ed6eedf0"
translator: agent
reviewed_by: ""
---

L'anello disteso è un'eccezione. Questa sezione mostra che una piccola variazione lineare trasforma ogni funzione in una funzione di Morse. Poi separa i valori critici e tratta le varietà con bordo.

## Variazioni lineari

::: theorem thm:mrse-existence (Quasi ogni variazione lineare dà una funzione di Morse) {lean="none: Mathlib has no Morse functions"}
Sia $M \subseteq \mathbb{R}^N$ una sottovarietà senza bordo, compatta o meno, e sia $f \colon M \to \mathbb{R}$ una funzione liscia. Per $\mathbf{a} \in \mathbb{R}^N$ sia $l_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \cdot \mathbf{x}$. L'insieme di tutti gli $\mathbf{a}$ per cui $f + l_{\mathbf{a}}|_M$ non è una funzione di Morse ha misura nulla in $\mathbb{R}^N$.
:::

::: proof
Sia $n = \dim M$. Per $n = 0$ ogni funzione è una funzione di Morse. Sia $n \geq 1$ e $p \in M$. I differenziali $dx_1, \dots, dx_N$ generano lo spazio duale di $T_pM$, quindi $n$ di essi ne costituiscono una base. Per il teorema della funzione inversa queste $n$ coordinate di $\mathbb{R}^N$ danno una carta di $M$ su un intorno $U$ di $p$. Una quantità numerabile di insiemi $U$ di questo tipo ricopre $M$, poiché $M$ è a base numerabile. Quindi basta mostrare che l'insieme $S$ di tutti gli $\mathbf{a}$ per cui $f + l_{\mathbf{a}}$ ha un punto critico degenere in $U$ ha misura nulla.

Dopo una permutazione, siano $x_1, \dots, x_n$ la carta su $U$, con immagine aperta $\Omega \subseteq \mathbb{R}^n$. Su $U$ consideriamo $f$ e $x_{n+1}, \dots, x_N$ come funzioni di $\mathbf{u} = (x_1, \dots, x_n) \in \Omega$. Scrivi $\mathbf{a} = (\mathbf{b}, \mathbf{c})$ con $\mathbf{b} \in \mathbb{R}^n$ e $\mathbf{c} \in \mathbb{R}^{N-n}$. Fissato $\mathbf{c}$, sia $g = f + c_1 x_{n+1} + \dots + c_{N-n} x_N$. Allora
$$ f + l_{\mathbf{a}} = g(\mathbf{u}) + \mathbf{b} \cdot \mathbf{u} . $$
Un punto $\mathbf{u}$ è critico esattamente quando $\nabla g(\mathbf{u}) = -\mathbf{b}$. La matrice hessiana in quel punto è la derivata dell'applicazione $\nabla g \colon \Omega \to \mathbb{R}^n$. Quindi esiste un punto critico degenere esattamente quando $-\mathbf{b}$ è un valore critico di $\nabla g$. Per il teorema di Sard (@thm:msrd-morse-sard) l'insieme di questi $\mathbf{b}$ ha misura nulla.

Ogni fetta di $S$ per un $\mathbf{c}$ fissato ha quindi misura nulla. L'insieme $S$ è l'immagine, con la proiezione su $\mathbb{R}^N$, dell'insieme di tutti gli $(\mathbf{u}, \mathbf{a}) \in \Omega \times \mathbb{R}^N$ per cui il gradiente di $f + l_{\mathbf{a}}$ e il determinante della sua matrice hessiana si annullano. Questo insieme è chiuso in $\Omega \times \mathbb{R}^N$, quindi è un'unione numerabile di compatti. Quindi anche $S$ lo è, e il @lem:msrd-slices mostra che $S$ ha misura nulla. Per $N = n$ non c'è $\mathbf{c}$ e basta il teorema di Sard.
:::

Per $f = 0$ il teorema afferma che l'altezza è una funzione di Morse per quasi ogni direzione in cui chiamiamo un punto alto. Per l'anello dell'@ex:mrse-torus falliscono solo due direzioni, quelle lungo il suo asse.

*Quanto vicino è $f + l_{\mathbf{a}}$ a $f$?* Su un compatto di $M$ tutte le derivate di $l_{\mathbf{a}}$ fino a un ordine dato tendono a $0$ con $\mathbf{a}$. Quindi su una $M$ compatta esistono funzioni di Morse vicine a $f$ in ogni distanza $d_r$ del Capitolo 2. Per il @cor:trnv-generic ogni funzione che è $C^2$-vicina a una funzione di Morse su una $M$ compatta è essa stessa una funzione di Morse. Su una $M$ non compatta la funzione $l_{\mathbf{a}}$ può essere non limitata, e l'approssimazione vale solo su sottoinsiemi compatti.

::: figure fig:mrse-tilt {fig=g9-mrse-tilt width=0.95}
Curve di livello dell'altezza sul toro, nelle coordinate $u$ e $v$ dell'@eq:mrse-torus. (a) L'anello disteso ha due circonferenze di punti critici. (b) Dopo un'inclinazione con $\sin\alpha = 0.15$ e $r/R = 0.4$ ci sono quattro punti critici, con gli indici indicati.
:::

::: corollary cor:mrse-proper (Distanze al quadrato) {lean="none: Mathlib has no Morse functions"}
Sia $M \subseteq \mathbb{R}^N$ una sottovarietà senza bordo che è un insieme chiuso. Per quasi ogni $\mathbf{p} \in \mathbb{R}^N$ la funzione $L_{\mathbf{p}}(\mathbf{x}) = |\mathbf{x} - \mathbf{p}|^2$ su $M$ è una funzione di Morse propria a valori in $[0, \infty)$. In particolare ogni varietà senza bordo ammette una funzione di Morse propria limitata inferiormente.
:::

::: proof
Si ha $L_{\mathbf{p}} = |\mathbf{x}|^2 + l_{\mathbf{a}}(\mathbf{x}) + |\mathbf{p}|^2$ con $\mathbf{a} = -2\mathbf{p}$. Per il @thm:mrse-existence con $f = |\mathbf{x}|^2$ è una funzione di Morse per quasi ogni $\mathbf{p}$. L'insieme $L_{\mathbf{p}} \leq c$ in $M$ è chiuso e limitato in $\mathbb{R}^N$, quindi è compatto. Per il @thm:msrd-whitney ogni varietà senza bordo è diffeomorfa a una $M$ di questo tipo.
:::

## Valori critici distinti

::: lemma lem:mrse-distinct (Spostamento dei valori critici) {lean="none: Mathlib has no Morse functions"}
Sia $f$ una funzione di Morse con un numero finito di punti critici $p_1, \dots, p_k$, sia $U_i$ un intorno di $p_i$ e sia $\varepsilon > 0$. Esiste una funzione di Morse $g$ con $|f - g| < \varepsilon$ che ha gli stessi punti critici con gli stessi indici, tale che $g(p_1), \dots, g(p_k)$ siano tutti distinti. Inoltre $g = f$ fuori da $U_1 \cup \dots \cup U_k$ e $g - f$ è costante in un intorno di ogni $p_i$.
:::

::: proof
Modifichiamo il valore in un punto critico $p = p_i$ e lasciamo invarianti gli altri. In una carta in $p$ prendiamo palle $B_1 \subset B_2$ attorno a $p$, con $\overline{B_2}$ compatto, contenuto in $U_i$ e privo di altri punti critici. Sia $\beta$ una funzione liscia a valori in $[0, 1]$ che vale $1$ in un intorno di $\overline{B_1}$ e $0$ fuori da un compatto di $B_2$. Sull'insieme compatto $\overline{B_2} \setminus B_1$ la lunghezza di $df$ nella carta è almeno un certo $m > 0$, e la lunghezza di $d\beta$ è al più un certo $K$. Prendi $c$ con $|c| < \varepsilon/k$ e $|c| K < m$. La funzione $f + c\beta$ non ha punti critici in $\overline{B_2} \setminus B_1$. In $B_1$ differisce da $f$ di una costante, quindi lì $p$ è il suo unico punto critico, con la stessa hessiana. Il suo valore in $p$ è $f(p) + c$, e possiamo scegliere $c$ in modo che questo valore sia diverso dagli altri valori critici, che sono in numero finito. Ripetiamo per $p_1, \dots, p_k$ uno dopo l'altro.
:::

## Varietà con bordo

Il Capitolo 7 taglia una varietà con bordo in pezzi. Per farlo ha bisogno di una funzione costante su ogni parte del bordo.

::: corollary cor:mrse-cobordism (Una funzione di Morse tra due bordi) {lean="none: Mathlib has no Morse functions and no collar of a boundary"}
Sia $X$ una varietà compatta con $\partial X = V \sqcup V'$, dove $V$ e $V'$ sono aperti e chiusi in $\partial X$ e possono essere vuoti. Esiste una funzione di Morse $f \colon X \to [0, 1]$ con $f^{-1}(0) = V$ e $f^{-1}(1) = V'$, senza punti critici in un intorno di $\partial X$. Ha un numero finito di punti critici e i loro valori sono tutti distinti.
:::

::: proof
*Una funzione con i valori al bordo corretti.* Sia $\kappa \colon \partial X \times [0, 1) \to X$ un collare (@thm:tubn-collar). Gli insiemi $O = \kappa(V \times [0, 1))$, $O' = \kappa(V' \times [0, 1))$ e $X \setminus \partial X$ sono aperti e coprono $X$. Sia $(\psi, \psi', \psi_0)$ una partizione dell'unità subordinata a tale copertura. Con la coordinata $s$ del collare poni
$$ g = \psi \, s + \psi' \, (1 - s) + \tfrac12 \psi_0 . $$
I supporti di $\psi_0$ e di $\psi'$ non incontrano il compatto $V$, quindi $\psi = 1$ in un intorno di $V$. Allo stesso modo $\psi' = 1$ in un intorno di $V'$. Esiste quindi un $\delta \in (0, 1)$ tale che $g = s$ su $\kappa(V \times [0, \delta])$ e $g = 1 - s$ su $\kappa(V' \times [0, \delta])$. Fuori da $\partial X$ il valore di $g$ è una media di numeri in $(0, 1)$, quindi sta in $(0, 1)$.

*Punti critici non degeneri.* Per il @thm:msrd-whitney possiamo considerare $X \setminus \partial X$ come una sottovarietà di un certo $\mathbb{R}^N$. Per $0 < t \leq \delta$ sia $K_t = X \setminus \kappa(\partial X \times [0, t))$, un sottoinsieme compatto di $X \setminus \partial X$. Sia $\beta$ una funzione liscia su $X$ a valori in $[0, 1]$ che vale $1$ su $K_{\delta/2}$ e $0$ fuori da $K_{\delta/4}$. Poni $f = g + \beta l_{\mathbf{a}}$.

- Su $\kappa(\partial X \times [0, \delta/4))$ si ha $f = g$ e $dg \neq 0$.
- Sull'insieme compatto $\kappa(\partial X \times [\delta/4, \delta/2])$ la lunghezza di $dg$ in una certa metrica riemanniana ha un limite inferiore positivo. Per $\mathbf{a}$ piccolo la lunghezza di $d(\beta l_{\mathbf{a}})$ è minore. Quindi $df \neq 0$ lì.
- Su $K_{\delta/2}$ si ha $f = g + l_{\mathbf{a}}$. Per il @thm:mrse-existence i suoi punti critici sono non degeneri per quasi ogni $\mathbf{a}$.

Sull'insieme compatto $K_{\delta/4}$ i valori di $g$ hanno distanza positiva da $0$ e $1$, e per $\mathbf{a}$ piccolo vale lo stesso per $f$. Quindi un $\mathbf{a}$ piccolo, escluso un insieme di misura nulla, soddisfa tutte le proprietà tranne l'ultima. I punti critici sono isolati e stanno nel compatto $K_{\delta/2}$, quindi sono in numero finito. Ora il @lem:mrse-distinct, con $\varepsilon$ piccolo e con intorni $U_i$ contenuti in $X \setminus \partial X$, separa i valori.
:::

Per $\partial X = \emptyset$ il corollario dà una funzione di Morse su una varietà compatta con valori critici distinti. Se $X \neq \emptyset$ e $V = \emptyset$, allora $f$ ha un minimo nell'interno, un punto critico di indice $0$. Se $V$ e $V'$ non sono vuoti, possono esistere funzioni prive di punti critici, per esempio su $V \times [0, 1]$. La sezione successiva mostra che questo è l'unico esempio.

::: check chk:mrse-existence
1. Sia $M$ la parabola $y = x^2$ nel piano. Per quali direzioni $(a, b)$ la funzione $ax + by$ è una funzione di Morse su $M$?
2. Sulla sfera $S^2 \subset \mathbb{R}^3$, quali funzioni lineari non sono funzioni di Morse? Confronta con l'anello.
3. Perché nella dimostrazione del @cor:mrse-cobordism si usa $\beta$, invece di $g + l_{\mathbf{a}}$ su tutto $X$?
:::
