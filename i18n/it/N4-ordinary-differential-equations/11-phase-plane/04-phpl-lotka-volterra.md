---
title: Predatori e prede
source: content/N4-ordinary-differential-equations/11-phase-plane/04-phpl-lotka-volterra.md
source_hash: "8301e841"
translator: agent
reviewed_by: ""
---

Negli anni Venti Lotka e Volterra scrissero lo stesso modello di una preda e un predatore. Il biologo D'Ancona aveva chiesto a Volterra perché la quota di predatori nel pescato dell'Adriatico fosse aumentata durante la prima guerra mondiale, quando si pescava di meno. Il modello ha un primo integrale, quindi si applicano i metodi della @sec:phpl-conservative, e le nullcline della @sec:phpl-nullclines mostrano la direzione del moto.

::: definition def:phpl-lotka-volterra (Sistema di Lotka-Volterra)
Siano $a, b, c, d > 0$. Il **sistema di Lotka-Volterra** è
$$ x' = x (a - b y) , \qquad y' = y (-c + d x) $$ {#eq:phpl-lotka-volterra}
nel quadrante chiuso $x, y \ge 0$. Qui $x$ è la dimensione della popolazione di prede e $y$ quella dei predatori.
:::

::: lean def:phpl-lotka-volterra
:::

Le prede crescono al tasso $a$ quando non ci sono predatori, e ogni incontro tra una preda e un predatore, a un tasso proporzionale ad $xy$, rimuove prede e nutre predatori. Senza prede i predatori muoiono al tasso $c$. Come per le specie in competizione della @sec:phpl-nullclines, gli assi sono invarianti, quindi il quadrante aperto $Q$ è invariante. Sugli assi le soluzioni sono esplicite: $x = x_0 e^{at}$ con $y = 0$, e $y = y_0 e^{-ct}$ con $x = 0$. Quindi l'origine è un punto di sella con gli assi come separatrici. L'unico equilibrio in $Q$ è $\mathbf{p} = (c/d, \, a/b)$.

Il cambio di tempo dell'@ex:exu-lotka-volterra-time-change, con il fattore $1/(xy)$, trova un primo integrale nel caso $a = b = c = d = 1$, e lo stesso funziona in generale. Sia
$$ H(x, y) = d x - c \log x + b y - a \log y . $$ {#eq:phpl-lv-integral}
Lungo una soluzione in $Q$,
$$ \frac{d}{dt} H = \Big( d - \frac{c}{x} \Big) x (a - b y) + \Big( b - \frac{a}{y} \Big) y (dx - c) = (dx - c)(a - by) + (by - a)(dx - c) = 0 . $$

::: theorem thm:phpl-lotka-volterra (I cicli di Lotka e Volterra)
Ogni orbita dell'@eq:phpl-lotka-volterra in $Q$ diversa da $\mathbf{p}$ è un'orbita chiusa attorno a $\mathbf{p}$, la curva di livello di $H$ per i suoi punti. Se $(x, y)$ è una soluzione periodica di periodo $T$, allora
$$ \frac1T \int_0^T x(t) \, dt = \frac{c}{d} , \qquad \frac1T \int_0^T y(t) \, dt = \frac{a}{b} . $$ {#eq:phpl-lv-averages}
:::

::: proof
La funzione $\varphi(x) = dx - c \log x$ su $(0, \infty)$ ha $\varphi''(x) = c/x^2 > 0$, il suo minimo in $x = c/d$, e tende a $\infty$ per $x \to 0$ e per $x \to \infty$. Lo stesso vale per $\psi(y) = by - a \log y$ con il suo minimo in $a/b$. Quindi $H = \varphi + \psi$ ha il suo minimo $h_0$ in $\mathbf{p}$, e per ogni $h$ l'insieme $K_h = \{ H \le h \}$ è un sottoinsieme compatto di $Q$.

Sia $\mathbf{x}$ una soluzione per un punto $\mathbf{q} \ne \mathbf{p}$ di $Q$, e sia $h = H(\mathbf{q}) > h_0$. La soluzione resta nell'insieme di livello $H = h$, un sottoinsieme di $K_h$, quindi per il @thm:exu-blowup esiste per ogni istante. Le nullcline $x = c/d$ e $y = a/b$ dividono $Q$ in quattro regioni aperte. I segni dei fattori $a - by$ e $dx - c$ mostrano che il campo punta verso l'alto e a destra in $R_1 = \{ x > c/d , \, y < a/b \}$ e verso l'alto e a sinistra in $R_2 = \{ x > c/d , \, y > a/b \}$. Punta verso il basso e a sinistra in $R_3 = \{ x < c/d , \, y > a/b \}$, e verso il basso e a destra in $R_4 = \{ x < c/d , \, y < a/b \}$. Quindi il moto è antiorario attorno a $\mathbf{p}$. La soluzione non può restare in una regione per tutti gli istanti successivi. Se fosse così, la @prop:phpl-monotone implicherebbe la convergenza a un equilibrio di $K_h$, e l'unico è $\mathbf{p}$, dove $H = h_0 \ne h$. Mentre si trova in $R_1$ entrambe le coordinate crescono, quindi può lasciare $R_1$ solo attraverso la semiretta $\{ y = a/b , \, x > c/d \}$, entrando in $R_2$. Allo stesso modo passa da $R_2$ a $R_3$, da $R_3$ a $R_4$ e da $R_4$ di nuovo a $R_1$, e attraversa ogni semiretta, poiché lì una coordinata ha derivata non nulla.

Quindi la soluzione ritorna sulla semiretta $\{ y = a/b , \, x > c/d \}$ dopo averla lasciata. Su questa semiretta $H(x, a/b) = \varphi(x) + \psi(a/b)$, e $\varphi$ cresce strettamente per $x > c/d$, quindi il livello $h$ incontra la semiretta in un solo punto. La soluzione ritorna quindi allo stesso punto, ed è periodica per l'@exr:exu-periodic. In ogni regione l'insieme di livello è un arco da una semiretta alla successiva, poiché lì $y$ è una funzione monotona di $x$, e la soluzione percorre l'intero arco. Quindi l'orbita è tutta la curva di livello.

Per le medie, dividiamo la prima equazione per $x$: $(\log x)' = a - b y$. Integrando su un periodo si ottiene $0 = \log x(T) - \log x(0) = aT - b \int_0^T y \, dt$. Allo stesso modo $(\log y)' = -c + d x$ dà la media di $x$.
:::

::: lean thm:phpl-lotka-volterra
:::

::: example ex:phpl-lv-numbers (Un ciclo calcolato)
Prendiamo $x' = x(2 - y)$, $y' = y(x - 1)$, quindi $a = 2$ e $b = c = d = 1$, con $\mathbf{p} = (1, 2)$. La matrice jacobiana in $\mathbf{p}$ è $\begin{pmatrix} 0 & -1 \\ 2 & 0 \end{pmatrix}$, con autovalori $\pm i\sqrt2$, quindi i cicli piccoli hanno periodi vicini a $2\pi/\sqrt2 = 4.4429$. Le orbite per $(x_0, 2)$ hanno periodi $4.4455$, $4.4955$, $4.6149$, $4.9560$ e $5.3754$ per $x_0 = 1.1$, $1.5$, $2$, $3$ e $4$: i cicli più grandi richiedono più tempo. L'orbita per $(2, 2)$ raggiunge $y = 3.321$ in cima e $y = 1.087$ in fondo, e $x$ scende a $0.406$. Su un periodo le medie numeriche di $x$ e $y$ coincidono con $1$ e $2$ con cinque cifre. La @fig:phpl-lotka-volterra mostra il ritratto di fase, e la @fig:phpl-populations mostra le popolazioni in funzione del tempo.
:::

::: figure fig:phpl-lotka-volterra {fig=n4-phpl-lotka-volterra width=0.65}
Orbite di $x' = x(2 - y)$, $y' = y(x - 1)$ per $(x_0, 2)$ con $x_0 = 1.25$, $1.5$, $2$, $3$ e $4$, con frecce per il moto antiorario attorno all'equilibrio $(1, 2)$ (punto). Le nullcline $x = 1$ e $y = 2$ (tratteggiate) dividono il quadrante nelle quattro regioni della dimostrazione del @thm:phpl-lotka-volterra. L'orbita per $(2, 2)$ è in evidenza.
:::

::: figure fig:phpl-populations {fig=n4-phpl-populations width=1.0}
Le prede $x(t)$ (in colore) e i predatori $y(t)$ (in scuro) per la soluzione con $x(0) = y(0) = 2$, su due periodi di $4.615$. Le linee tratteggiate sono le medie $1$ e $2$. Ogni picco dei predatori segue un picco delle prede.
:::

## Pesca

Volterra usò le medie per rispondere alla domanda di D'Ancona. Supponiamo che la pesca tolga entrambe le specie allo stesso tasso $\varepsilon$, con $0 < \varepsilon < a$. Il sistema diventa
$$ x' = x (a - \varepsilon - b y) , \qquad y' = y (-c - \varepsilon + d x) , $$
di nuovo della forma @eq:phpl-lotka-volterra. Per il @thm:phpl-lotka-volterra le medie sono ora $(c + \varepsilon)/d$ per le prede e $(a - \varepsilon)/b$ per i predatori. Una pesca moderata aumenta la popolazione media di prede e diminuisce quella media di predatori. Una pesca minore ha l'effetto opposto, ed è ciò che D'Ancona osservò nei pescati degli anni di guerra.

::: pitfall pit:phpl-lv-fragile (I cicli sono fragili)
Le orbite chiuse del @thm:phpl-lotka-volterra derivano dal primo integrale esatto $H$, e una piccola modifica del modello può distruggerle tutte. Se la preda compete anche con sé stessa, come in $x' = x(a - ex - by)$ con un piccolo $e > 0$, allora non c'è alcuna orbita chiusa, e le soluzioni vanno a spirale verso un equilibrio (la @sec:phpl-dulac lo mostra). Quindi il modello spiega perché le popolazioni oscillano, ma non bisogna prendere la sua famiglia di cicli per un fatto di natura.
:::

::: check chk:phpl-lotka-volterra
1. Trova l'equilibrio nel quadrante aperto di $x' = x(3 - y)$, $y' = y(-2 + x/2)$, e la media di $y$ lungo ogni ciclo.
2. In quali punti di un ciclo dell'@eq:phpl-lotka-volterra la popolazione di prede ha il suo massimo?
3. Usa la funzione $H$ dell'@eq:phpl-lv-integral per dimostrare che nessuna soluzione in $Q$ tende a un punto dell'asse $y = 0$.
:::
