---
title: Primi esempi
source: content/G6-riemann-surfaces/01-riemann-surfaces/03-rsurf-first-examples.md
source_hash: "09ed561c"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce le prime superfici di Riemann a partire dagli oggetti di N5: insiemi aperti del piano, la sfera, i tori e i grafici di funzioni. In ogni caso diamo un atlante e verifichiamo che le sue applicazioni di transizione siano olomorfe.

## Insiemi aperti e grafici

Sia $X$ una superficie di Riemann e $W \subseteq X$ un aperto connesso. Le carte di $X$, ristrette alle loro intersezioni con $W$, formano un atlante olomorfo su $W$. Rispetto ad esso, $W$ è una superficie di Riemann, poiché il sottospazio $W$ è di Hausdorff con base numerabile. In particolare ogni regione di $\mathbb{C}$ è una superficie di Riemann con una sola carta, l'inclusione. Due esempi sono il disco unitario $\mathbb{D} = \{ |z| < 1 \}$ e il semipiano superiore $H = \{ \operatorname{Im} z > 0 \}$.

Sia $f$ olomorfa su una regione $D \subseteq \mathbb{C}$. Il suo grafico $G = \{ (z, f(z)) : z \in D \} \subseteq \mathbb{C}^2$ ha una sola carta, la proiezione $(z, w) \mapsto z$, un omeomorfismo su $D$ con inversa $z \mapsto (z, f(z))$. La superficie $X = \{ w^2 = z \}$ della Sezione 1.1 è di questo tipo, con i ruoli di $z$ e $w$ scambiati: è il grafico di $z = w^2$ sul piano delle $w$. La Sezione 1.6 mostra che una curva piana liscia è un grafico di questo tipo vicino a ogni suo punto.

## La sfera di Riemann

N5 ha dotato il piano esteso $\mathbb{C} \cup \{ \infty \}$ di una struttura di spazio metrico compatto, la [[riemann-sphere|sfera di Riemann]] (@def:hol-riemann-sphere, @prop:hol-sphere-compact). Un intorno di $\infty$ è l'esterno di un disco insieme a $\infty$, e $w = 1/z$ lo trasforma in un disco attorno a $0$.

::: example ex:rsurf-sphere (La sfera di Riemann)
Sia $\mathbb{P}^1 = \mathbb{C} \cup \{ \infty \}$, con le carte
$$ \varphi_0 \colon \mathbb{C} \to \mathbb{C}, \ \varphi_0(z) = z , \qquad \varphi_1 \colon \mathbb{P}^1 \setminus \{ 0 \} \to \mathbb{C}, \ \varphi_1(z) = 1/z , \ \varphi_1(\infty) = 0 . $$ {#eq:rsurf-sphere-charts}
Tutte e due sono omeomorfismi su $\mathbb{C}$, e l'applicazione di transizione $\varphi_1 \circ \varphi_0^{-1}(z) = 1/z$ su $\mathbb{C} \setminus \{ 0 \}$ è olomorfa. Lo spazio è uno spazio metrico compatto, quindi è di Hausdorff con base numerabile, ed è connesso. Perciò $\mathbb{P}^1$ è una superficie di Riemann compatta.
:::

La sfera ha anche la struttura liscia di G4, data dalle due proiezioni stereografiche. Per la @prop:smf-stereographic-transition la loro applicazione di transizione è $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$, che in notazione complessa si scrive $z \mapsto 1/\bar{z}$. È liscia ma non olomorfa. La proiezione $\varphi_N$ dal polo nord è la carta $\varphi_0$, per la formula di N5 (@def:hol-stereographic), e la proiezione dal polo sud è $\overline{\varphi_1}$. Perciò le carte complesse sono $\varphi_N$ e il coniugato di $\varphi_S$, e la struttura liscia è la stessa. La @fig:rsurf-sphere-charts mostra le due carte.

::: figure fig:rsurf-sphere-charts {fig=g6-rsurf-sphere-charts width=0.9}
La sfera di Riemann con le sue due carte. (a) La carta $z$ copre la sfera privata del polo nord $\infty$, e la carta $w$ copre la sfera privata del polo sud $0$. (b) La transizione $w = 1/z$ manda la circonferenza $|z| = 2$ nella circonferenza $|w| = \frac{1}{2}$, invertendone il verso, e fissa la circonferenza unitaria come insieme.
:::

## Tori

Sia $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ un reticolo (@def:ell-lattice), e sia $\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$ l'applicazione quoziente sul [[complex-torus|toro complesso]] della @def:ell-torus. Sia $2 \varepsilon$ la lunghezza del più corto vettore non nullo di $\Lambda$.

::: example ex:rsurf-torus (Tori complessi)
Per $a \in \mathbb{C}$, due punti distinti del disco $D(a, \varepsilon)$ non differiscono per un vettore di $\Lambda$, poiché la loro distanza è minore di $2 \varepsilon$. Perciò $\pi$ è iniettiva su $D(a, \varepsilon)$. È continua, ed è aperta: se $D(z, r) \subseteq V$ e $d([w], [z]) < r$, allora $w - \omega \in D(z, r)$ per un qualche $\omega \in \Lambda$, quindi $[w] \in \pi(V)$. Perciò $\pi$ manda $D(a, \varepsilon)$ omeomorficamente su un aperto $U_a$, e la sua inversa $\varphi_a \colon U_a \to D(a, \varepsilon)$ è una carta complessa.

Sia $z \in \varphi_a(U_a \cap U_b)$. Allora $\varphi_b \circ \varphi_a^{-1}(z) = z + \omega(z)$, dove $\omega(z) \in \Lambda$ è l'unico elemento tale che $z + \omega(z) \in D(b, \varepsilon)$. La funzione $\omega(z) = \varphi_b(\varphi_a^{-1}(z)) - z$ è continua a valori nell'insieme discreto $\Lambda$, quindi è localmente costante. Perciò ogni applicazione di transizione è una traslazione su ogni componente del suo dominio, ed è olomorfa. Il toro è uno spazio metrico compatto, immagine di un parallelogramma chiuso, ed è connesso. Perciò $\mathbb{C}/\Lambda$ è una superficie di Riemann compatta.
:::

Lo stesso disco mostra che $\pi$ è un'applicazione di rivestimento (@def:covr-covering). L'insieme $\pi^{-1}(U_a)$ è l'unione dei dischi $D(a + \omega, \varepsilon)$ con $\omega \in \Lambda$. Sono disgiunti, poiché i loro centri distano almeno $2 \varepsilon$, e $\pi$ li manda ognuno omeomorficamente su $U_a$. Nelle carte $\varphi_a$, l'applicazione $\pi$ è l'identità di $D(a, \varepsilon)$. La @fig:rsurf-torus mostra il parallelogramma e il toro.

::: figure fig:rsurf-torus {fig=g6-rsurf-torus width=0.9}
(a) Il reticolo generato da $\omega_1 = 1$ e $\omega_2 = 0.3 + 0.9 i$, con un parallelogramma fondamentale e un disco di carta $D(a, \varepsilon)$ di raggio metà del più corto vettore del reticolo. (b) Il toro, in cui i lati del parallelogramma sono incollati a coppie: i due con un segno formano una circonferenza, e i due con due segni ne formano un'altra.
:::

La stessa costruzione con il gruppo $\mathbb{Z}$ delle traslazioni $z \mapsto z + n$ dà il cilindro $\mathbb{C}/\mathbb{Z}$, con le carte date dai dischi di raggio $\frac{1}{2}$.

::: example ex:rsurf-cylinder (Il cilindro è il piano privato di un punto)
L'applicazione $E([z]) = e^{2 \pi i z}$ è ben definita su $\mathbb{C}/\mathbb{Z}$, poiché $e^{2 \pi i (z + n)} = e^{2 \pi i z}$. È una biiezione su $\mathbb{C} \setminus \{ 0 \}$, poiché $e^{2 \pi i z} = e^{2 \pi i w}$ esattamente quando $z - w \in \mathbb{Z}$, ed $\exp$ è suriettiva su $\mathbb{C} \setminus \{ 0 \}$. In ogni carta del cilindro, $E$ è la funzione $z \mapsto e^{2 \pi i z}$, che è olomorfa con derivata $2 \pi i e^{2 \pi i z} \neq 0$. L'inversa di $E$ è data localmente da $\frac{1}{2 \pi i}$ per un ramo di $\log$, che è di nuovo olomorfo.
:::

Perciò il cilindro e il piano privato di un punto sono la stessa superficie di Riemann, nel senso delle applicazioni biolomorfe della Sezione 1.5. Il cilindro non è compatto, e nemmeno il piano privato di un punto lo è.

::: check chk:rsurf-first-examples
1. Scrivi l'applicazione di transizione tra la carta $\varphi_1$ di $\mathbb{P}^1$ e la carta $\psi(z) = 1/(z - 1)$ su $\mathbb{P}^1 \setminus \{ 1 \}$, con $\psi(\infty) = 0$.
2. Per $\Lambda = \mathbb{Z} + \mathbb{Z} i$, trova $\varepsilon$ e l'applicazione di transizione $\varphi_b \circ \varphi_a^{-1}$ con $a = 0$ e $b = 0.9$ vicino a $z = 0.45$ e vicino a $z = -0.45 + 0.2 i$, se lì è definita.
3. Dimostra che $\mathbb{C}/\mathbb{Z}$ non è compatto.
:::
