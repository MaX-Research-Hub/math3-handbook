---
title: Il rotore a colpi
source: content/C8-classical-mechanics/11-perturbation-kam/06-kam-standard-map.md
source_hash: "30d949fc"
translator: agent
reviewed_by: ""
---

Il sistema più semplice nel quale si può vedere il teorema KAM è una ruota che riceve un colpo una volta per ogni unità di tempo. Il suo moto da un colpo all'altro è un'applicazione esplicita del piano. Poche righe di codice mostrano tori, isole e caos.

## Dai colpi a un'applicazione

::: definition def:kam-kicked-rotor (Rotore a colpi)
Il **rotore a colpi** con intensità del colpo $K \ge 0$ è il sistema con l'angolo $q$, il momento $p$ e la funzione hamiltoniana
$$ H = \frac{p^2}2 + K\cos q\sum_{m \in \mathbb{Z}}\delta(t - m) . $$ {#eq:kam-rotor-hamiltonian}
Tra i colpi $p$ è costante e $q$ cresce alla velocità $p$. A ogni colpo $p$ salta di $K\sin q$.
:::

Sia $(q, p)$ lo stato subito prima di un colpo. Allora lo stato subito prima del colpo successivo è
$$ p' = p + K\sin q , \qquad q' = q + p' , $$ {#eq:kam-rotor}
con $q$ modulo $2\pi$. In questa sezione un apice su $q$ o $p$ indica l'immagine e non una derivata. Per $K = 0$ ogni circonferenza $p = \text{const}$ è invariante, e i punti su di essa ruotano dell'angolo $p$. Quindi $p$ è l'azione e anche la frequenza, e la perturbazione ha intensità $K$.

Hai già incontrato l'applicazione dell'@eq:kam-rotor in questo volume. Con $p = \sqrt K\,P$ è il metodo di Eulero simplettico della @def:cano-symplectic-euler con passo $\sqrt K$ per il pendolo $\frac12P^2 + \cos q$. Per $K$ piccolo il metodo segue bene il pendolo. L'applicazione commuta inoltre con $p \mapsto p + 2\pi$. Quindi il disegno si ripete con periodo $2\pi$ in $p$.

::: algorithm alg:kam-rotor (Orbita del rotore a colpi)
*Input:* $K$, un punto iniziale $(q, p)$ e il numero $N$ di colpi.

1. Poni $M = \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}$ e $r = \lvert p\rvert$.
2. Ripeti $N$ volte: moltiplica $M$ a sinistra per $\begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix}$. Poi aggiungi $K\sin q$ a $p$, aggiungi il nuovo $p$ a $q$ e sostituisci $r$ con $\max(r, \lvert p\rvert)$.

*Output:* l'ultimo punto, la derivata $M$ dell'iterata $N$-esima nelle variabili $(q, p)$ e $r$.
:::

```go file=examples/C8/kam/kam.go region=rotor
j := [2][2]float64{{1, 0}, {0, 1}}
top := math.Abs(p)
for i := 0; i < n; i++ {
    c := k * math.Cos(q)
    p += k * math.Sin(q)
    q = math.Mod(q+p, 2*math.Pi)
    for s := 0; s < 2; s++ {
        j[1][s] += c * j[0][s]
        j[0][s] += j[1][s]
    }
    top = math.Max(top, math.Abs(p))
}
return q, p, j, top
```

## Perché le sezioni conservano l'area

::: proposition prop:kam-section-area (L'area è conservata)
1. L'applicazione dell'@eq:kam-rotor ha determinante $1$ in ogni punto.
2. Sia $n = 1$ e sia $H(q, p, t)$ di periodo $T$ in $t$. L'applicazione che manda lo stato al tempo $0$ nello stato al tempo $T$ conserva $dq \wedge dp$.
3. Sia $H(q, p)$ con due gradi di libertà. Sulla superficie $q^2 = c$, $H = E$, nei punti con $\partial H/\partial p_2 > 0$, usa le coordinate $(q^1, p_1)$. L'applicazione di ritorno del flusso su questa superficie conserva $dq^1 \wedge dp_1$ dove è definita.
:::

Lo dimostri nell'@exr:kam-section-area. L'affermazione 3 è il motivo per cui la sezione di Poincaré della @def:pbt-poincare-map è così utile in meccanica. Una superficie di energia di dimensione tre diventa un'applicazione di una regione del piano, e un toro invariante diventa una curva invariante.

## Che cosa mostrano i disegni

I punti fissi dell'@eq:kam-rotor sul cilindro hanno $p \in 2\pi\mathbb{Z}$ e $q = 0$ oppure $q = \pi$. Per $q = 0$ la derivata ha traccia $2 + K$, quindi questo punto è un punto di sella per $K > 0$. Per $q = \pi$ la traccia è $2 - K$, quindi questo punto è ellittico per $0 < K < 4$. Lo verifichi nell'@exr:kam-fixed-points.

Attorno al punto ellittico, per $K$ piccolo, ci sono curve chiuse, e la @fig:kam-rotor-small le mostra.

::: figure fig:kam-rotor-small {fig=c8-kam-rotor-small width=0.7}
Il rotore a colpi per $K = 0.5$, con $40$ punti iniziali. Attorno a $(\pi, 0)$ ci sono curve chiuse, l'isola principale. Sopra e sotto, circonferenze avvolgono il cilindro. Isole più piccole sono in $p = \pm\pi$. Le due curve in evidenza sono le circonferenze con frequenza aurea.
:::

::: example ex:kam-portraits (Tre intensità del colpo)
*Colpi deboli,* $K = 0.5$. La maggior parte delle orbite sta su curve, come nella @fig:kam-rotor-small. L'orbita da $(0.1, 0)$ parte vicino al punto di sella. Durante $100\,000$ colpi il suo valore massimo di $\lvert p\rvert$ è tra $1.44$ e $1.47$. Non può attraversare le circonferenze che avvolgono il cilindro.

*Colpi medi,* $K = 0.97$. È la @fig:kam-opening. Intorno ai punti di sella sono cresciute bande caotiche, e solo poche circonferenze le separano ancora.

*Colpi forti,* $K = 2$. È la @fig:kam-rotor-large. Nessuna circonferenza avvolge il cilindro. L'orbita da $(0.1, 0)$ sale, e dopo $100\,000$ colpi il suo valore massimo di $\lvert p\rvert$ è più di $50$ nella nostra simulazione. Il valore esatto non ha significato, perché due orbite che partono a distanza $10^{-9}$ sono a distanza maggiore di $1$ dopo $40$ colpi. Per $K = 0.5$ le stesse due orbite distano ancora meno di $10^{-6}$ dopo $40$ colpi.
:::

::: figure fig:kam-rotor-large {fig=c8-kam-rotor-large width=0.7}
Il rotore a colpi per $K = 2$. Un'orbita riempie la regione grigia. Le isole bianche sono regioni in cui l'orbita non entra, e alcune orbite al loro interno sono disegnate in evidenza. Il momento diventa grande, e il disegno lo mostra modulo $2\pi$.
:::

Una circonferenza invariante che avvolge il cilindro è un muro. Le sue copie secondo $p \mapsto p + 2\pi$ sono altri muri. L'applicazione è continua e lascia in alto l'estremità superiore del cilindro, quindi un'orbita tra due muri resta lì. Con più gradi di libertà questo argomento è falso, e ci torneremo nella @sec:kam-resonances.

## Il teorema di Moser

::: theorem thm:kam-twist (Teorema delle applicazioni a torsione) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
Sia $\alpha \colon [a, b] \to \mathbb{R}$ liscia con $\alpha' \ne 0$, e sia
$$ f_\varepsilon(\theta, r) = \bigl( \theta + \alpha(r) + \varepsilon F(\theta, r) , \; r + \varepsilon G(\theta, r) \bigr) $$ {#eq:kam-twist}
con $F$ e $G$ lisce e di periodo $2\pi$ in $\theta$. Possono anche dipendere in modo liscio da $\varepsilon$. Supponi che ogni curva chiusa attorno alla corona circolare, vicina a una circonferenza $r = \text{const}$, intersechi la sua immagine secondo $f_\varepsilon$. Sia $\beta$ strettamente compreso tra $\alpha(a)$ e $\alpha(b)$, e sia $(\beta, 2\pi)$ diofanteo. Allora per $\varepsilon > 0$ piccolo esiste una curva chiusa invariante attorno alla corona circolare, vicina a $\alpha(r) = \beta$, sulla quale $f_\varepsilon$ è una rotazione di angolo $\beta$ in un opportuno sistema di angoli.
:::

Moser lo dimostrò nel 1962 [@moser1962], e basta che $F$ e $G$ abbiano un numero sufficiente di derivate. Noi non lo dimostriamo qui. La condizione sulle curve chiuse sostituisce la struttura hamiltoniana. Vale per il rotore a colpi. La media di $K\sin q$ è $0$, quindi una curva attorno al cilindro e la sua immagine hanno sotto la stessa area, e devono intersecarsi. Con $\alpha(p) = p$ e $\varepsilon = K$ il teorema dà infinite circonferenze invarianti per $K$ piccolo.

::: example ex:kam-forced (Un rotore forzato resta limitato)
Sia $H = \frac12p^2 + \varepsilon U(q, t)$, con $U$ liscia e di periodo $2\pi$ in $q$ e in $t$. L'applicazione dello stato dal tempo $0$ al tempo $2\pi$ è
$$ q' = q + 2\pi p + O(\varepsilon) , \qquad p' = p + O(\varepsilon) . $$ {#eq:kam-forced}
Ha la forma dell'@eq:kam-twist con $\alpha(p) = 2\pi p$. Conserva l'area per la @prop:kam-section-area. Il momento cambia con rapidità $-\varepsilon\,\partial U/\partial q$, e la sua media su $q$ è $0$. Come per il rotore a colpi, una curva attorno al cilindro e la sua immagine hanno sotto la stessa area. Quindi per $\varepsilon$ piccolo ci sono circonferenze invarianti in ogni striscia $m \le p \le m + 1$ con $\lvert m\rvert \le M$. Un'orbita che parte con $\lvert p\rvert \le M - 1$ resta tra due di esse, e $p$ è limitata per ogni tempo. La stima dell'@eq:kam-trivial permetterebbe invece una crescita senza limite.
:::

Quanto grande può essere $K$? Greene studiò la circonferenza con frequenza aurea. Trovò numericamente che si rompe per $K \approx 0.971635$, e che nessuna altra circonferenza sopravvive più a lungo [@greene1979]. Questo non è un teorema. È dimostrato che nessuna circonferenza attorno al cilindro esiste per $K > 4/3$ [@mather1984], e con l'aiuto di un calcolatore per $K > 63/64$ [@mackay1985].

::: check chk:kam-standard-map
1. Calcola i primi tre colpi da $(q, p) = (\pi/2, 0)$ per $K = \pi/2$.
2. Perché $q = \pi$, $p = 2\pi$ è un punto fisso sul cilindro ma non uno stato di quiete della ruota?
3. Per quali $K$ il punto fisso $(\pi, 0)$ ha autovalori complessi con argomento $\pi/2$?
:::
