---
title: Atlanti lisci
source: content/G4-manifolds/01-smooth-manifolds/03-smf-atlases.md
source_hash: "2d06fb54"
translator: agent
reviewed_by: ""
---

Una varietà topologica ha carte, e noi vogliamo farci sopra l'analisi. Una funzione $f$ su $M$ deve essere liscia vicino a $p$ quando $f \circ \varphi^{-1}$ è liscia per una carta $(U, \varphi)$ in $p$. Perché questo abbia senso, la risposta non deve dipendere dalla carta. Se $(V, \psi)$ è una seconda carta in $p$, allora $f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$ vicino a $\psi(p)$. Quindi abbiamo bisogno che il cambio di carte $\varphi \circ \psi^{-1}$ sia liscio.

## Applicazioni di transizione

::: definition def:smf-transition (Applicazione di transizione)
Siano $(U, \varphi)$ e $(V, \psi)$ carte di una varietà topologica $n$-dimensionale $M$. L'**applicazione di transizione** da $\varphi$ a $\psi$ è
$$ \psi \circ \varphi^{-1} \colon \varphi(U \cap V) \to \psi(U \cap V) . $$
:::

::: lean def:smf-transition
:::

Gli insiemi $\varphi(U \cap V)$ e $\psi(U \cap V)$ sono aperti in $\mathbb{R}^n$, poiché $U \cap V$ è aperto sia in $U$ sia in $V$, e $\varphi$ e $\psi$ sono omeomorfismi. L'applicazione di transizione è un omeomorfismo tra questi insiemi, con inversa $\varphi \circ \psi^{-1}$. È un'applicazione tra aperti di $\mathbb{R}^n$, quindi N2 ci dice che cosa significa che è liscia.

::: definition def:smf-compatible (Carte compatibili in modo liscio)
Due carte $(U, \varphi)$ e $(V, \psi)$ di una varietà topologica sono **compatibili in modo liscio** quando $U \cap V = \emptyset$, oppure quando tutte e due le applicazioni di transizione $\psi \circ \varphi^{-1}$ e $\varphi \circ \psi^{-1}$ sono lisce. Allora ogni applicazione di transizione è un [[diffeomorphism|diffeomorfismo]] tra aperti di $\mathbb{R}^n$.
:::

::: lean def:smf-compatible
:::

Sono necessarie tutte e due le condizioni. L'applicazione $t \mapsto t^3$ di $\mathbb{R}$ in $\mathbb{R}$ è liscia ed è un omeomorfismo, ma la sua inversa non è liscia in $0$.

::: proposition prop:smf-stereographic-transition (L'applicazione di transizione stereografica) {lean="none: this library has not stated it yet"}
Le carte stereografiche $\varphi_N$ e $\varphi_S$ di $S^2$ si sovrappongono in $S^2 \setminus \{ N, S \}$, le cui immagini sono $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$. L'applicazione di transizione è
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} , \qquad \mathbf{u} \ne \mathbf{0} , $$ {#eq:smf-inversion}
ed è l'inversa di se stessa. Il suo determinante jacobiano è $-1/\lVert \mathbf{u} \rVert^4$. Quindi le due carte sono compatibili in modo liscio.
:::

::: proof
Sia $p = (x, y, z) = \varphi_N^{-1}(\mathbf{u})$ con $\mathbf{u} \ne \mathbf{0}$, quindi $z \ne \pm 1$. Per l'@ex:smf-stereographic, $\lVert \mathbf{u} \rVert^2 = (1 + z)/(1 - z)$. Quindi
$$ \varphi_S(p) = \frac{(x, y)}{1 + z} = \frac{(x, y)}{1 - z} \cdot \frac{1 - z}{1 + z} = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} . $$
L'applicazione $\iota(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$ soddisfa $\lVert \iota(\mathbf{u}) \rVert = 1/\lVert \mathbf{u} \rVert$, quindi $\iota(\iota(\mathbf{u})) = \mathbf{u}$. Le sue coordinate sono quozienti di polinomi con denominatore $\lVert \mathbf{u} \rVert^2 \ne 0$, quindi $\iota$ è liscia. Posto $r^2 = (u^1)^2 + (u^2)^2$, la sua matrice jacobiana è
$$ \frac{1}{r^4} \begin{pmatrix} r^2 - 2(u^1)^2 & -2u^1u^2 \\ -2u^1u^2 & r^2 - 2(u^2)^2 \end{pmatrix} , $$
con determinante $\big( (r^2 - 2(u^1)^2)(r^2 - 2(u^2)^2) - 4(u^1u^2)^2 \big)/r^8 = (r^4 - 2r^4)/r^8 = -1/r^4$.
:::

L'applicazione $\iota$ è l'inversione rispetto alla circonferenza unitaria. La @fig:smf-transition mostra che cosa fa a una griglia polare. Ogni raggio uscente da $0$ va in se stesso, la circonferenza di raggio $r$ va nella circonferenza di raggio $1/r$ e la circonferenza unitaria resta fissa. Il determinante jacobiano è negativo: $\iota$ inverte l'orientamento.

::: figure fig:smf-transition {fig=g4-smf-transition width=0.9}
L'applicazione di transizione $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ delle due carte stereografiche. (a) Una griglia polare con i raggi $0.5$, $1$ e $2$ e un settore ombreggiato. (b) La sua immagine: le circonferenze di raggio $0.5$ e $2$ si scambiano di posto, i raggi e la circonferenza unitaria restano, e il settore si sposta fuori dalla circonferenza unitaria.
:::

## Atlanti

::: definition def:smf-atlas (Atlante liscio)
Un **atlante liscio** di una varietà topologica $n$-dimensionale $M$ è una famiglia $\mathcal{A} = \{ (U_\alpha, \varphi_\alpha) \}$ di carte i cui domini coprono $M$ e che sono compatibili in modo liscio a coppie.
:::

::: lean def:smf-atlas
:::

Le due carte stereografiche formano un atlante liscio di $S^2$, per la @prop:smf-stereographic-transition. Uno spazio ha molti atlanti. Le sei carte grafico della @sec:smf-four-examples formano un secondo atlante liscio di $S^2$, e la @sec:smf-examples mostra che dà la stessa analisi del primo. Per dire che cosa significa «la stessa», raccogliamo tutte le carte compatibili con un atlante.

::: lemma lem:smf-compatible-pair (Due carte compatibili con un atlante)
Sia $\mathcal{A}$ un atlante liscio di $M$, e siano $(U, \varphi)$ e $(V, \psi)$ carte di $M$ compatibili in modo liscio con ogni carta di $\mathcal{A}$. Allora $(U, \varphi)$ e $(V, \psi)$ sono compatibili in modo liscio tra loro.
:::

::: proof
Sia $\mathbf{x} \in \varphi(U \cap V)$ e $p = \varphi^{-1}(\mathbf{x})$. Scegli una carta $(W, \theta)$ di $\mathcal{A}$ con $p \in W$. Sull'aperto $\varphi(U \cap V \cap W)$, che contiene $\mathbf{x}$, si ha
$$ \psi \circ \varphi^{-1} = (\psi \circ \theta^{-1}) \circ (\theta \circ \varphi^{-1}) . $$
Tutti e due i fattori sono lisci, per ipotesi. Quindi $\psi \circ \varphi^{-1}$ è liscia vicino a ogni punto del suo dominio, e la liscezza è una proprietà locale. Lo stesso ragionamento con $\varphi$ e $\psi$ scambiati mostra che $\varphi \circ \psi^{-1}$ è liscia.
:::

::: lean lem:smf-compatible-pair
:::

In generale la compatibilità non è transitiva: le carte $t \mapsto t^3$ e $t \mapsto t$ di $\mathbb{R}$ sono compatibili, ognuna, con la carta $t \mapsto t^3$ dell'aperto $(1, 2)$, ma non sono compatibili tra loro. Il lemma richiede che i domini delle carte intermedie coprano $M$.

::: definition def:smf-maximal-atlas (Atlante massimale)
Un atlante liscio $\mathcal{A}$ di $M$ è un **atlante massimale** quando non è contenuto in un atlante liscio più grande. Allora ogni carta compatibile in modo liscio con tutte le carte di $\mathcal{A}$ appartiene già a $\mathcal{A}$.
:::

::: lean def:smf-maximal-atlas
:::

::: theorem thm:smf-maximal-atlas (Ogni atlante è contenuto in un atlante massimale) {lean="none: this library has not stated it yet"}
Sia $\mathcal{A}$ un atlante liscio di una varietà topologica $M$.

1. La famiglia $\overline{\mathcal{A}}$ di tutte le carte di $M$ compatibili in modo liscio con ogni carta di $\mathcal{A}$ è un atlante liscio massimale. È l'unico atlante liscio massimale che contiene $\mathcal{A}$.
2. Due atlanti lisci $\mathcal{A}$ e $\mathcal{B}$ danno lo stesso atlante massimale esattamente quando $\mathcal{A} \cup \mathcal{B}$ è un atlante liscio.
:::

::: proof
1. Ogni carta di $\mathcal{A}$ è compatibile con le altre carte di $\mathcal{A}$, per la definizione di atlante, e con se stessa, poiché la sua applicazione di transizione con se stessa è l'identità. Quindi $\mathcal{A} \subseteq \overline{\mathcal{A}}$, e i domini di $\overline{\mathcal{A}}$ coprono $M$. Due carte di $\overline{\mathcal{A}}$ sono compatibili tra loro per il @lem:smf-compatible-pair. Quindi $\overline{\mathcal{A}}$ è un atlante liscio.

È massimale. Sia $(U, \varphi)$ una carta compatibile con ogni carta di $\overline{\mathcal{A}}$. Allora è compatibile con ogni carta di $\mathcal{A} \subseteq \overline{\mathcal{A}}$, quindi appartiene a $\overline{\mathcal{A}}$. È l'unico. Sia $\mathcal{M}$ un atlante massimale con $\mathcal{A} \subseteq \mathcal{M}$. Ogni carta di $\mathcal{M}$ è compatibile con ogni carta di $\mathcal{A}$, quindi $\mathcal{M} \subseteq \overline{\mathcal{A}}$. Poiché $\mathcal{M}$ è massimale e $\overline{\mathcal{A}}$ è un atlante, $\mathcal{M} = \overline{\mathcal{A}}$.

2. Supponi che $\mathcal{A} \cup \mathcal{B}$ sia un atlante liscio. Il suo atlante massimale contiene $\mathcal{A}$ e $\mathcal{B}$, quindi per la parte 1 coincide con $\overline{\mathcal{A}}$ e $\overline{\mathcal{B}}$. Viceversa, supponi che $\overline{\mathcal{A}} = \overline{\mathcal{B}}$. Allora $\mathcal{A} \cup \mathcal{B}$ è contenuto in questo unico atlante, quindi le sue carte sono compatibili a coppie e i loro domini coprono $M$.
:::

::: definition def:smf-smooth-structure (Struttura liscia)
Una **struttura liscia** su una varietà topologica $M$ è un atlante liscio massimale di $M$.
:::

::: lean def:smf-smooth-structure
:::

::: definition def:smf-smooth-manifold (Varietà liscia)
Una **varietà liscia** di dimensione $n$ è una varietà topologica $n$-dimensionale $M$ insieme a una struttura liscia su $M$.
:::

::: lean def:smf-smooth-manifold
:::

::: definition def:smf-chart (Carta liscia)
Sia $M$ una varietà liscia. Una **carta liscia** di $M$ è una carta che appartiene alla sua struttura liscia. Una **palla coordinata** è il dominio $U$ di una carta liscia $(U, \varphi)$ con $\varphi(U)$ palla aperta di $\mathbb{R}^n$.
:::

::: lean def:smf-chart
:::

In pratica non scriviamo mai un atlante massimale. È troppo grande: contiene, per esempio, la restrizione di ogni carta liscia a ogni sottoinsieme aperto del suo dominio. Diamo invece un atlante liscio, e il @thm:smf-maximal-atlas lo trasforma in una struttura liscia. Così $S^2$ con le due carte stereografiche è una varietà liscia. Quando diciamo «una carta liscia di $S^2$», intendiamo una qualsiasi carta compatibile con queste due. Ogni punto di una varietà liscia appartiene a una palla coordinata, poiché possiamo restringere una carta liscia a una palla intorno a $\varphi(p)$ in $\varphi(U)$.

D'ora in poi, per varietà si intende una varietà liscia, e per carta di una varietà si intende una carta liscia, salvo diversa indicazione.

## Due strutture sulla retta

::: proposition prop:smf-cube-root (La carta $t^3$) {lean="none: this library has not stated it yet"}
Le applicazioni $\varphi(t) = t$ e $\psi(t) = t^3$ sono carte di $\mathbb{R}$ con dominio $\mathbb{R}$. Ognuna è da sola un atlante liscio, e le due carte non sono compatibili in modo liscio. Quindi danno due strutture lisce diverse su $\mathbb{R}$.
:::

::: proof
L'applicazione $\psi$ è una biiezione continua di $\mathbb{R}$ con inversa continua $t \mapsto t^{1/3}$, quindi è un omeomorfismo, e $(\mathbb{R}, \psi)$ è una carta. Un atlante con una sola carta è un atlante liscio, poiché l'applicazione di transizione di una carta con se stessa è l'identità. L'applicazione di transizione $\varphi \circ \psi^{-1}(t) = t^{1/3}$ ha rapporto incrementale $h^{1/3}/h = h^{-2/3}$ in $0$, che non è limitato per $h \to 0$. Quindi non è derivabile in $0$, e le carte non sono compatibili. Per il @thm:smf-maximal-atlas, i due atlanti massimali sono diversi.
:::

La @fig:smf-cube-root mostra le due applicazioni di transizione. La radice cubica ha una tangente verticale in $0$. Le due strutture sono insiemi di carte diversi. Il Capitolo 2 mostra che l'applicazione $t \mapsto t^{1/3}$ è un diffeomorfismo da $\mathbb{R}$ con la carta $\psi$ a $\mathbb{R}$ con la carta $\varphi$, quindi le due varietà sono le stesse a meno di diffeomorfismo.

::: figure fig:smf-cube-root {fig=g4-smf-cube-root width=0.8}
Le applicazioni di transizione delle carte $\varphi(t) = t$ e $\psi(t) = t^3$ di $\mathbb{R}$. (a) $\psi \circ \varphi^{-1}(t) = t^3$ è liscia. (b) $\varphi \circ \psi^{-1}(t) = t^{1/3}$ ha una tangente verticale in $0$, quindi non è liscia.
:::

La retta con due origini mostra la stessa cosa in un'altra forma.

::: proposition prop:smf-two-origins (La retta con due origini ha un atlante liscio) {lean="none: this library has not stated it yet"}
Sia $L$ la retta con due origini, con le carte $\varphi_i \colon U_i \to \mathbb{R}$ che mandano $0_i$ in $0$ e ogni altro punto $x$ in $x$. Le due carte formano un atlante liscio, e $L$ è a base numerabile ma non di Hausdorff.
:::

::: proof
L'intersezione $U_1 \cap U_2$ è $L$ senza le due origini, e $\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$. L'applicazione di transizione $\varphi_2 \circ \varphi_1^{-1}$ è l'identità di $\mathbb{R} \setminus \{ 0 \}$, che è liscia. Le altre due affermazioni sono la @prop:spq-two-origins e le osservazioni della @sec:smf-charts.
:::

Quindi applicazioni di transizione lisce non bastano a rendere uno spazio di Hausdorff. Per questo la definizione di varietà liscia parte da una varietà topologica.

## Il lemma delle carte

Spesso abbiamo un insieme con applicazioni di coordinate naturali, ma ancora senza una topologia. Il teorema che segue costruisce la topologia e la struttura liscia in un solo passo. La @sec:smf-projective lo usa per le grassmanniane.

::: theorem thm:smf-chart-lemma (Lemma delle carte per le varietà lisce) {lean="none: this library has not stated it yet"}
Sia $M$ un insieme, e sia $\{ U_\alpha \}$ una famiglia di sottoinsiemi di $M$ con applicazioni $\varphi_\alpha \colon U_\alpha \to \mathbb{R}^n$. Supponi che:

1. ogni $\varphi_\alpha$ sia iniettiva, e $\varphi_\alpha(U_\alpha)$ sia aperto in $\mathbb{R}^n$;
2. Per ogni $\alpha$ e $\beta$, l'insieme $\varphi_\alpha(U_\alpha \cap U_\beta)$ sia aperto in $\mathbb{R}^n$;
3. quando $U_\alpha \cap U_\beta \ne \emptyset$, l'applicazione $\varphi_\beta \circ \varphi_\alpha^{-1} \colon \varphi_\alpha(U_\alpha \cap U_\beta) \to \varphi_\beta(U_\alpha \cap U_\beta)$ sia liscia;
4. un numero numerabile di insiemi $U_\alpha$ copra $M$;
5. Per $p \ne q$ in $M$, esista un $U_\alpha$ che contenga $p$ e $q$, oppure esistano insiemi disgiunti $U_\alpha \ni p$ e $U_\beta \ni q$.

Allora $M$ ha una sola topologia in cui ogni $U_\alpha$ è aperto e ogni $\varphi_\alpha$ è un omeomorfismo sulla sua immagine. Con questa topologia, $M$ è una varietà topologica $n$-dimensionale, e $\{ (U_\alpha, \varphi_\alpha) \}$ è un atlante liscio di $M$.
:::

::: proof
Sia $\mathcal{B}$ la famiglia degli insiemi $\varphi_\alpha^{-1}(V)$ con $V$ aperto in $\mathbb{R}^n$. Mostriamo che $\mathcal{B}$ è una base di una topologia. I suoi insiemi coprono $M$, poiché lo fanno gli $U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(U_\alpha))$. Per due dei suoi insiemi,
$$ \varphi_\alpha^{-1}(V) \cap \varphi_\beta^{-1}(W) = \varphi_\alpha^{-1}\Big( V \cap (\varphi_\beta \circ \varphi_\alpha^{-1})^{-1}(W) \Big) , $$
dove $\varphi_\beta \circ \varphi_\alpha^{-1}$ è l'applicazione su $\varphi_\alpha(U_\alpha \cap U_\beta)$ della condizione 3. Questa applicazione è continua su un aperto, per le condizioni 2 e 3, quindi la controimmagine di $W$ è aperta in $\mathbb{R}^n$. Quindi l'intersezione appartiene a $\mathcal{B}$, e $\mathcal{B}$ è una base.

In questa topologia ogni $U_\alpha$ è aperto. L'applicazione $\varphi_\alpha$ è continua su $U_\alpha$, poiché $\varphi_\alpha^{-1}(V)$ è un insieme della base. È aperta, poiché la formula sopra con $V = \varphi_\alpha(U_\alpha)$ mostra che $\varphi_\alpha$ manda $U_\alpha \cap \varphi_\beta^{-1}(W)$ su un insieme aperto. Quindi $\varphi_\alpha$ è un omeomorfismo sulla sua immagine aperta. In ogni topologia con queste due proprietà, ogni insieme di $\mathcal{B}$ è aperto, e ogni aperto $O$ è l'unione degli insiemi $O \cap U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(O \cap U_\alpha))$, che appartengono a $\mathcal{B}$. Quindi la topologia è unica.

Resta verificare le condizioni di varietà. $M$ è localmente euclidea, per le carte. È di Hausdorff: due punti di un $U_\alpha$ hanno intorni disgiunti in $U_\alpha$, che è omeomorfo a un aperto di $\mathbb{R}^n$, e due punti di insiemi disgiunti $U_\alpha$ e $U_\beta$ sono separati da questi insiemi. È a base numerabile: ogni $U_\alpha$ ha una base numerabile, essendo uno spazio omeomorfo a un aperto di $\mathbb{R}^n$, e un numero numerabile di $U_\alpha$ copre $M$. Infine, le carte sono compatibili in modo liscio per la condizione 3.
:::

Sulla retta con due origini la condizione 5 non vale per i punti $0_1$ e $0_2$.

## Verifica se hai capito

Un controllo al computer di un atlante trova in fretta gli errori, come un segno sbagliato in una carta o un dominio errato. Il pacchetto `examples/G4/atlas` descrive una carta di $S^2$ mediante quattro funzioni: un test per i punti del suo dominio, l'applicazione $\varphi$, l'inversa $\varphi^{-1}$ e un test per i punti della sua immagine.

::: algorithm alg:smf-transition (Verifica delle applicazioni di transizione di un atlante)
In ingresso: due carte $(U, \varphi)$ e $(V, \psi)$ di $S^2$, un quadrato $[-L, L]^2$, una dimensione $n$ della griglia e un margine $m > 0$.

1. Per ogni punto $\mathbf{u}$ della griglia $n \times n$ in $[-L, L]^2$, verifica se $\mathbf{u}$ e otto punti alla distanza $m$ da esso appartengono a $\varphi(U \cap V)$. In caso contrario, passa al punto successivo.
2. Calcola $p = \varphi^{-1}(\mathbf{u})$ e registra $\lVert \varphi(p) - \mathbf{u} \rVert$.
3. Calcola la matrice jacobiana di $\psi \circ \varphi^{-1}$ in $\mathbf{u}$ con le differenze centrali al passo $h = 10^{-6}$, e registra il valore assoluto del suo determinante.
4. Restituisci il numero di punti verificati, l'errore massimo del passo 2 e il determinante minimo del passo 3.
:::

```go file=examples/G4/atlas/atlas.go region=transition
// Transition returns the transition map from chart a to chart b, u -> b.Phi(a.Inv(u)), and reports whether u lies
// in the image under a of the overlap of the two domains.
func Transition(a, b Chart, u Vec2) (Vec2, bool) {
    if !a.Image(u) {
        return Vec2{}, false
    }
    p := a.Inv(u)
    if !a.In(p) || !b.In(p) {
        return Vec2{}, false
    }
    return b.Phi(p), true
}

// Jacobian returns the 2 by 2 Jacobian matrix of the transition from a to b at u, by central differences with the
// step h, and its determinant.
func Jacobian(a, b Chart, u Vec2, h float64) (j [2][2]float64, det float64) {
    for c := 0; c < 2; c++ {
        up, um := u, u
        up[c] += h
        um[c] -= h
        fp, _ := Transition(a, b, up)
        fm, _ := Transition(a, b, um)
        for r := 0; r < 2; r++ {
            j[r][c] = (fp[r] - fm[r]) / (2 * h)
        }
    }
    return j, j[0][0]*j[1][1] - j[0][1]*j[1][0]
}

// Report is the result of a test of one transition map.
type Report struct {
    From, To   string
    Samples    int     // the sample points that lie in the overlap
    MaxRoundup float64 // the largest |a.Phi(a.Inv(u)) - u|
    MinAbsDet  float64 // the smallest |det| of the Jacobian at the samples
}

// Check evaluates the transition map from a to b at the n by n points of the grid [-L, L]^2 that lie in the image of
// the overlap, at a distance at least margin from the edge of that image. It checks that a.Inv is a right inverse of
// a.Phi there, and records the smallest |det| of the Jacobian of the transition map.
func Check(a, b Chart, n int, L, margin float64) Report {
    rep := Report{From: a.Name, To: b.Name, MinAbsDet: math.Inf(1)}
    for i := 0; i < n; i++ {
        for k := 0; k < n; k++ {
            u := Vec2{-L + 2*L*(float64(i)+0.5)/float64(n), -L + 2*L*(float64(k)+0.5)/float64(n)}
            if !inside(a, b, u, margin) {
                continue
            }
            rep.Samples++
            back := a.Phi(a.Inv(u))
            rep.MaxRoundup = math.Max(rep.MaxRoundup, math.Hypot(back[0]-u[0], back[1]-u[1]))
            _, det := Jacobian(a, b, u, 1e-6)
            rep.MinAbsDet = math.Min(rep.MinAbsDet, math.Abs(det))
        }
    }
    return rep
}

// inside reports whether the disc of radius margin about u lies in the image of the overlap, tested at its centre
// and eight points of its edge.
func inside(a, b Chart, u Vec2, margin float64) bool {
    if _, ok := Transition(a, b, u); !ok {
        return false
    }
    for k := 0; k < 8; k++ {
        t := float64(k) * math.Pi / 4
        if _, ok := Transition(a, b, Vec2{u[0] + margin*math.Cos(t), u[1] + margin*math.Sin(t)}); !ok {
            return false
        }
    }
    return true
}
```

Per le due carte stereografiche il controllo concorda con la @prop:smf-stereographic-transition in 1000 punti casuali. La tabella dà quattro delle matrici jacobiane. Ognuna è un multiplo di una riflessione, poiché $\iota$ conserva gli angoli e inverte l'orientamento.

| $\mathbf{u}$ | Matrice jacobiana di $\varphi_S \circ \varphi_N^{-1}$ | determinante |
| --- | --- | --- |
| $(1, 0)$ | $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$ | $-1$ |
| $(2, 0)$ | $\begin{pmatrix} -1/4 & 0 \\ 0 & 1/4 \end{pmatrix}$ | $-1/16$ |
| $(1, 1)$ | $\begin{pmatrix} 0 & -1/2 \\ -1/2 & 0 \end{pmatrix}$ | $-1/4$ |
| $(1/2, 0)$ | $\begin{pmatrix} -4 & 0 \\ 0 & 4 \end{pmatrix}$ | $-16$ |

Un determinante piccolo avverte che c'è un punto in cui un'applicazione di transizione potrebbe non essere un diffeomorfismo. Un controllo nei punti di una griglia non può dimostrare la liscezza, poiché una griglia può non cogliere l'unico punto cattivo di un'applicazione come $t^{1/3}$.

::: check chk:smf-atlases
1. Trova l'applicazione di transizione $\varphi_S \circ \varphi_N^{-1}$ in $\mathbf{u} = (3, 4)$, e il determinante jacobiano in quel punto.
2. L'applicazione $\psi(t) = t^3 + t$ è compatibile in modo liscio con la carta identità di $\mathbb{R}$?
3. Sia $\mathcal{A}$ l'atlante $\{ (\mathbb{R}, t \mapsto t) \}$ di $\mathbb{R}$. La carta $(0, \infty) \to \mathbb{R}$, $t \mapsto \log t$, appartiene all'atlante massimale di $\mathcal{A}$?
:::
