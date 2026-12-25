---
title: Esercizi
source: content/N4-ordinary-differential-equations/11-phase-plane/exercises.md
source_hash: "4202ad2a"
translator: agent
reviewed_by: ""
---

::: exercise exr:phpl-nullclines-three {level=1}
Per ciascun sistema trova le nullcline e gli equilibri, e dai i segni di $x'$ e $y'$ in ogni regione in cui le nullcline dividono il piano o il quadrante.

1. $x' = x - y$, $y' = 1 - x^2$.
2. $x' = y$, $y' = -x - y$.
3. $x' = x (1 - x - y)$, $y' = y (x - \frac12)$ nel quadrante chiuso $x, y \ge 0$.
:::

::: exercise exr:phpl-pendulum-energy {level=1}
Considera il pendolo $x'' + \sin x = 0$.

1. Dimostra che $E = \frac12 y^2 - \cos x$ con $y = x'$ è costante lungo ogni soluzione.
2. Il pendolo parte dal punto più basso, $x(0) = 0$, con velocità $y(0) = 1$. Fino a dove arriva?
3. Per quali velocità $y(0)$ nel punto più basso compie un giro completo? Quale livello di $E$ contiene le separatrici?
:::

::: exercise exr:phpl-saddle-index {level=1}
Sia $\gamma(s) = (\cos 2\pi s, \sin 2\pi s)$ la circonferenza goniometrica.

1. Calcola $I_{\mathbf{f}}(\gamma)$ dalla @def:phpl-index-curve per $\mathbf{f}(x, y) = (x, -y)$, scrivendo un angolo continuo di $\mathbf{f} \circ \gamma$.
2. Fai lo stesso per $\mathbf{f}(x, y) = (y, x)$, un punto di sella le cui separatrici sono le diagonali.
3. Confronta entrambi i risultati con la @prop:phpl-index-types.
:::

::: exercise exr:phpl-duffing-hand {level=2}
Consideriamo l'equazione di Duffing non smorzata $x'' = x - x^3$, come sistema $x' = y$, $y' = x - x^3$.

1. Trova il potenziale $V$, gli equilibri e il loro tipo, e disegna il grafico di $V$.
2. Disegna il ritratto a mano a partire dai livelli dell'energia, come nella @fig:phpl-potential. Quali orbite formano la figura a otto, e dove incontrano l'asse $x$?
3. Descrivi le orbite con $E < 0$ e con $E > 0$, e il moto della pallina su di esse.
4. Disegna il ritratto con un programma, per esempio con `Portrait` del pacchetto Go `phase`, e confronta. Poi aggiungi lo smorzamento dell'@eq:phpl-duffing e confronta con la @fig:phpl-duffing.
:::

::: exercise exr:phpl-lv-averages {level=2}
Considera $x' = x(4 - 2y)$, $y' = y(-3 + x)$.

1. Trova l'equilibrio $\mathbf{p}$ nel quadrante aperto e il primo integrale $H$ dell'@eq:phpl-lv-integral.
2. Trova le medie di $x$ e $y$ lungo ogni ciclo, e spiega perché non dipendono dal ciclo.
3. Trova la matrice jacobiana in $\mathbf{p}$ e i suoi autovalori, e stima il periodo dei cicli piccoli.
4. Dimostra che la media di $x'/x$ su un periodo è $0$, e usa questo per dare una seconda dimostrazione della media di $y$.
:::

::: exercise exr:phpl-dulac-find {level=2}
Considera $x' = y$, $y' = -x - y + x^2 + y^2$.

1. Calcola la divergenza del campo. Perché il @thm:phpl-dulac con $B = 1$ non esclude orbite chiuse?
2. Prova con $B = e^{kx}$ e trova $k$ tale che $\operatorname{div}(B \mathbf{f})$ abbia un segno su tutto il piano.
3. Concludi che il sistema non ha orbite chiuse, e verifica che gli equilibri sono un fuoco stabile e un punto di sella.
:::

::: exercise exr:phpl-small-period {level=2}
Sia $V$ un potenziale con un minimo in $0$, e sia $T$ il periodo dell'orbita di $x'' = -V'(x)$ per $(a, 0)$, dato dall'@eq:phpl-period.

1. Per $V(x) = \frac12 \omega^2 x^2$ mostra che $T = 2\pi / \omega$ per ogni ampiezza $a > 0$.
2. Per $V(x) = \frac14 x^4$ mostra con la sostituzione $x = a u$ che $T = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$. Che cosa succede al periodo delle piccole oscillazioni?
3. Per $V$ di classe $C^3$ con $V'(0) = 0$ e $V''(0) = \omega^2 > 0$, mostra che $T \to 2\pi/\omega$ per $a \to 0$. Perché questo non contraddice la parte 2?
:::

::: exercise exr:phpl-index-higher {level=2}
Calcola l'indice dell'equilibrio $\mathbf{0}$ per ciascun campo, scritto con $z = x + iy$.

1. $\mathbf{f}(z) = \bar z^2$, cioè $(x^2 - y^2, -2xy)$.
2. $\mathbf{f}(z) = z^n$ e $\mathbf{f}(z) = \bar z^n$ per un intero $n \ge 1$.
3. $\mathbf{f}(x, y) = (x^2, -y)$. Disegna il campo vicino a $\mathbf{0}$.
4. Perché nessuno di questi contraddice la @prop:phpl-index-types?
:::

::: exercise exr:phpl-lienard {level=2}
Considera $x'' + g(x) x' + x = 0$ con $g$ di classe $C^1$, come sistema $x' = y$, $y' = -x - g(x) y$.

1. Dimostra che non esiste alcuna orbita chiusa quando $g > 0$ ovunque.
2. L'equazione di Rayleigh $x'' - (1 - x'^2) x' + x = 0$ dà il sistema $x' = y$, $y' = -x + y - y^3$. Dimostra che un'orbita chiusa deve circondare $\mathbf{0}$ e non può stare nella striscia $|y| < 1/\sqrt3$.
3. Dimostra che l'equazione di van der Pol e l'equazione di Rayleigh sono legate: se $x$ risolve l'equazione di Rayleigh, allora $u = \sqrt3 \, x'$ risolve $u'' - (1 - u^2) u' + u = 0$.
:::

::: exercise exr:phpl-compute {level=2 compute=true}
Disegna con un programma il ritratto di un sistema piano a tua scelta, con le sue nullcline e le sue separatrici: il tuo risolutore di Runge-Kutta con l'@alg:phpl-portrait, oppure il pacchetto Go `phase`. Un buon punto di partenza è il pendolo smorzato $x' = y$, $y' = -\sin x - \frac12 y$ su $[-2\pi, 2\pi] \times [-3.5, 3.5]$.

1. Trova gli equilibri, le loro matrici jacobiane e il loro tipo.
2. Disegna le nullcline, le orbite da una griglia, e le quattro separatrici di ogni punto di sella, tracciate dal punto di sella lungo gli autovettori in avanti e all'indietro nel tempo.
3. Verifica l'indice di una piccola circonferenza attorno a ogni equilibrio con `Index` e `Circle`.
4. Per il pendolo smorzato, trova la velocità minima $y_0$ tale che il pendolo che parte da $(0, y_0)$ compia un giro completo.
:::

::: exercise exr:phpl-lean {level=2 lean=true}
Dimostra in Lean, con `HasDerivAt` e `ring`, che l'energia $H(x, y) = \frac12 y^2 - \cos x$ del pendolo ha derivata $0$ lungo ogni soluzione di $x' = y$, $y' = -\sin x$. Deduci che è costante lungo ogni soluzione definita su $\mathbb{R}$.
:::

::: lean exr:phpl-lean
:::

::: exercise exr:phpl-lv-logistic {level=3}
Considera la preda con un termine logistico, $x' = x(a - e x - b y)$, $y' = y(-c + d x)$ con $a, b, c, d, e > 0$ e $a d > c e$.

1. Dimostra che il sistema ha un unico equilibrio $\mathbf{p} = (x^*, y^*)$ nel quadrante aperto $Q$.
2. Sia $H(x, y) = d(x - x^* \log x) + b(y - y^* \log y)$. Dimostra che $\frac{d}{dt} H(x(t), y(t)) = -d e (x - x^*)^2$ lungo ogni soluzione in $Q$.
3. Dimostra che ogni soluzione che parte da $Q$ resta in un sottoinsieme compatto di $Q$ ed esiste per ogni $t \ge 0$.
4. Dimostra con la parte 2 che non esiste alcuna orbita chiusa in $Q$, senza il @thm:phpl-dulac.
:::

::: exercise exr:phpl-fta {level=3}
Sia $p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_0$ un polinomio a coefficienti complessi con $n \ge 1$, letto come campo su $\mathbb{R}^2 = \mathbb{C}$.

1. Dimostra che $|p(z) - z^n| < |z^n|$ sulla circonferenza $|z| = R$ quando $R > 1 + |a_0| + \dots + |a_{n-1}|$.
2. Dimostra con il @thm:phpl-index-homotopy che la circonferenza di raggio $R$ ha indice $n$ rispetto a $p$.
3. Deduci dal @cor:phpl-index-disc che $p$ ha uno zero.
4. Per $p(z) = z^2 + 1$ trova l'indice di ogni zero con la @prop:phpl-index-types, e verifica il @thm:phpl-index-sum.
:::

::: exercise exr:phpl-orbit-count {level=3}
Sia $\mathbf{f}$ di classe $C^2$ su $\mathbb{R}^2$ con un numero finito di equilibri, tutti con $\det D\mathbf{f} \ne 0$.

1. Un'orbita chiusa $\Gamma$ è percorsa in senso orario. Sia $\gamma$ la sua parametrizzazione nel verso opposto. Dimostra che $I_{\mathbf{f}}(\gamma) = 1$.
2. Dimostra che un'orbita chiusa circonda un numero dispari di equilibri, esattamente uno in più di indice $+1$ rispetto a quelli di indice $-1$.
3. Per $x' = y$, $y' = x - x^3$ dell'@exr:phpl-duffing-hand, quali insiemi di equilibri un'orbita chiusa può circondare? Confronta con le orbite chiuse che hai trovato lì.
4. Trova gli equilibri di $x' = x^2 - 1$, $y' = -y(x^2 + 1)$ e i loro indici. Quali orbite chiuse permette ancora il @thm:phpl-orbit-encloses? Escludile.
:::

::: exercise exr:phpl-dulac-annulus {level=3}
Sia $D = \{ \mathbf{x} : r_1 < \lVert \mathbf{x} - \mathbf{c} \rVert < r_2 \}$ un anello in $W$, e sia $B$ una funzione di Dulac per $\mathbf{f}$ su $D$. Puoi usare il fatto che due curve chiuse semplici e disgiunte in $D$ che circondano entrambe il buco delimitano tra loro un anello $A \subset D$, e che il teorema di Green vale su $A$ con entrambe le curve di frontiera.

1. Dimostra che un'orbita chiusa in $D$ circonda il buco $\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$.
2. Dimostra che $D$ contiene al massimo un'orbita chiusa.
3. Dimostra che la circonferenza goniometrica è l'unica orbita chiusa dell'@eq:phpl-ring nella regione $r > 1/\sqrt2$.
:::

::: exercise exr:phpl-hopf {level=3}
Questo esercizio dimostra il @lem:phpl-hopf con il metodo di Hopf [@hopf1935]. Sia $\gamma \colon [0, 1] \to \mathbb{R}^2$ come nel lemma, estesa a $\mathbb{R}$ con periodo $1$. Scegli il parametro in modo che $\gamma(0)$ abbia la coordinata $y$ minima sulla curva. Allora $\gamma'(0)$ è orizzontale. Prendi il caso antiorario, in cui $\gamma'(0)$ punta a destra. Sia $T = \{ (s, t) : 0 \le s \le t \le 1 \}$, e sia
$$ F(s, t) = \frac{\gamma(t) - \gamma(s)}{\lVert \gamma(t) - \gamma(s) \rVert} \ \text{per} \ s < t , \ (s, t) \ne (0, 1) , \qquad F(s, s) = \frac{\gamma'(s)}{\lVert \gamma'(s) \rVert} , \qquad F(0, 1) = -\frac{\gamma'(0)}{\lVert \gamma'(0) \rVert} . $$

1. Dimostra che $F \colon T \to S^1$ è continua.
2. Dimostra che il numero di avvolgimento di $\gamma'$ è la variazione di un angolo continuo di $F$ lungo la diagonale da $(0, 0)$ a $(1, 1)$, diviso per $2\pi$. Dimostra che è uguale alla variazione lungo i due lati da $(0, 0)$ a $(0, 1)$ e da $(0, 1)$ a $(1, 1)$.
3. Dimostra che sul primo lato $F$ sta nel semipiano superiore chiuso e va da $(1, 0)$ a $(-1, 0)$, e sul secondo lato nel semipiano inferiore chiuso da $(-1, 0)$ a $(1, 0)$. Concludi che il numero di avvolgimento è $1$.
4. Come si deduce il caso orario?
:::

::: exercise exr:phpl-volterra-paper {level=4 source=volterra1926}
La nota di Volterra su Nature [@volterra1926] spiega i pescati nell'Adriatico durante la prima guerra mondiale.

1. Leggi la nota e scrivi le sue due equazioni per la preda e i predatori nella notazione della @def:phpl-lotka-volterra.
2. Enuncia le sue tre leggi, e di' quali parti del @thm:phpl-lotka-volterra dimostrano le prime due.
3. La pesca rimuove entrambe le specie in proporzione ai loro numeri, al tasso $\varepsilon$ con $0 < \varepsilon < a$. Scrivi il nuovo sistema, e mostra che la media della preda sale da $c/d$ a $(c + \varepsilon)/d$ e quella dei predatori scende da $a/b$ a $(a - \varepsilon)/b$. Questa è la sua terza legge.
4. Spiega con la parte 3 perché la quota dei predatori nei pescati aumentò mentre la pesca diminuiva.
:::

::: exercise exr:phpl-lotka-paper {level=4 source=lotka1925}
Lotka tratta un ospite e un parassita nel Capitolo VIII del suo libro [@lotka1925].

1. Leggi il capitolo e scrivi le sue due equazioni nella notazione della @def:phpl-lotka-volterra. Che cosa significano le quattro costanti per il parassita e per l'ospite?
2. Lotka trova le curve integrali separando le variabili. Ricava in questo modo l'@eq:phpl-lv-integral da $\frac{dy}{dx} = \frac{y(-c + d x)}{x(a - b y)}$.
3. Lotka trova il periodo delle piccole oscillazioni dalle equazioni lineari vicino a $\mathbf{p}$. Dimostra che è $2\pi / \sqrt{a c}$.
4. Confronta questo periodo con i periodi dell'@ex:phpl-lv-numbers. Il periodo di un ciclo dipende dalla sua dimensione?
:::
