---
title: Dai flussi alle applicazioni
source: content/N10-dynamical-systems/01-orbits/07-orb-flows-maps.md
source_hash: "6e0b4fe9"
translator: agent
reviewed_by: ""
---

Poincaré trasformò le domande sulle orbite periodiche delle equazioni differenziali in domande sulle applicazioni. In N4 la sua applicazione di ritorno è costruita per un ciclo nel piano (@def:pbt-poincare-map). Questa sezione la costruisce in ogni dimensione, mostra che ogni omeomorfismo nasce così e spiega perché il resto del libro lavora principalmente con applicazioni.

## L'applicazione di Poincaré in $\mathbb{R}^n$

Sia $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ un sistema autonomo con $\mathbf{f}$ di classe $C^1$ su un aperto $W \subseteq \mathbb{R}^n$, e sia $\varphi_t$ il suo flusso. Sia $\Gamma$ un'orbita periodica di periodo $T > 0$, passante per il punto $\mathbf{p}$. Una *sezione* per $\mathbf{p}$ è un pezzo dell'iperpiano
$$ \Sigma = \{ \mathbf{x} : \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0 \} $$
con una normale $\mathbf{n}$ tale che $\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0$, così l'orbita attraversa $\Sigma$ in $\mathbf{p}$ e non le scorre lungo. Nel piano, $\Sigma$ è la trasversale di N4.

::: theorem thm:orb-poincare-map (Applicazione di Poincaré)
Con queste ipotesi esistono un intorno aperto $U$ di $\mathbf{p}$ in $\Sigma$ e una funzione $\tau \colon U \to \mathbb{R}$ di classe $C^1$ con $\tau(\mathbf{p}) = T$ e $\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$ per ogni $\mathbf{x} \in U$. L'applicazione
$$ P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) $$ {#eq:orb-poincare-map}
da $U$ a $\Sigma$ è di classe $C^1$, e $P(\mathbf{p}) = \mathbf{p}$. Se $U$ è abbastanza piccolo, $\tau(\mathbf{x})$ è il primo istante $t > 0$ in cui la soluzione che parte da $\mathbf{x}$ incontra $\Sigma$ vicino a $\mathbf{p}$.
:::

::: proof
Il flusso è di classe $C^1$ su un aperto che contiene $(T, \mathbf{p})$, per il @thm:dep-differentiable. Sia
$$ G(t, \mathbf{x}) = \mathbf{n} \cdot (\varphi_t(\mathbf{x}) - \mathbf{p}) . $$
Allora $G$ è di classe $C^1$, $G(T, \mathbf{p}) = \mathbf{n} \cdot (\mathbf{p} - \mathbf{p}) = 0$, e
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\varphi_T(\mathbf{p})) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0 . $$
Per il teorema della funzione implicita (@thm:bder-implicit-function, con la variabile $\mathbf{x} \in \mathbb{R}^n$ e l'incognita $t \in \mathbb{R}$) esiste una funzione $\tau$ di classe $C^1$ su un intorno di $\mathbf{p}$ in $\mathbb{R}^n$ con $\tau(\mathbf{p}) = T$ e $G(\tau(\mathbf{x}), \mathbf{x}) = 0$. Quindi $\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$. La restrizione a $\Sigma$ dà $U$, e $P$ è una composizione di applicazioni di classe $C^1$.

Per l'ultima affermazione, $\varphi_t(\mathbf{p})$ resta a distanza positiva da $\mathbf{p}$ per $\varepsilon \le t \le T - \varepsilon$, poiché $T$ è il periodo minimo. Per continuità del flusso, $\varphi_t(\mathbf{x})$ resta lontano da un intorno di $\mathbf{p}$ per questi $t$ quando $\mathbf{x}$ è vicino a $\mathbf{p}$. Per $0 < t < \varepsilon$ e per $t$ vicino a $T$ la funzione $t \mapsto G(t, \mathbf{x})$ è strettamente monotona, poiché $\partial_t G$ è vicino a $\mathbf{n} \cdot \mathbf{f}(\mathbf{p})$. Quindi la soluzione incontra $\Sigma$ vicino a $\mathbf{p}$ solo in $t = 0$ e in $t = \tau(\mathbf{x})$ nell'intervallo di tempo $[0, \tau(\mathbf{x})]$.
:::

L'applicazione $P$ dell'@eq:orb-poincare-map è l'applicazione di Poincaré di N4, nella sua versione per $\mathbb{R}^n$. È un'applicazione di un pezzo di un iperpiano, di dimensione $n - 1$, nell'iperpiano. Il punto fisso $\mathbf{p}$ è l'orbita periodica, e un punto periodico di periodo $k$ di $P$ è un'orbita periodica che attraversa $\Sigma$ vicino a $\mathbf{p}$ $k$ volte prima di chiudersi. Un'orbita di $P$ registra gli attraversamenti successivi di una soluzione, e dimentica quello che la soluzione fa nel mezzo.

::: example ex:orb-poincare-cylinder
Nelle coordinate cilindriche $(r, \theta, z)$ considera
$$ r' = a r (1 - r) , \qquad \theta' = 1 , \qquad z' = -b z , $$
con $a = 0.12$ e $b = 0.1$. La circonferenza $r = 1$, $z = 0$ è un'orbita periodica di periodo $2\pi$. Prendi la sezione $\theta = 0$, il semipiano che contiene il semiasse $x$ positivo. Ogni soluzione ci ritorna dopo il tempo $2\pi$, e la soluzione dell'equazione logistica per $r$ dà l'applicazione di Poincaré
$$ P(r, z) = \Big( \frac{r E}{1 - r + r E} , \, z e^{-2\pi b} \Big) , \qquad E = e^{2\pi a} . $$
La sua derivata nel punto fisso $(1, 0)$ è la matrice diagonale con elementi $e^{-2\pi a} = 0.47$ e $e^{-2\pi b} = 0.53$. Quindi il punto fisso è attrattivo, e lo è anche il ciclo (@fig:orb-poincare-section).
:::

::: figure fig:orb-poincare-section {fig=n10-orb-poincare-section width=1.0}
Il flusso dell'@ex:orb-poincare-cylinder in $\mathbb{R}^3$, con l'orbita periodica $r = 1$, $z = 0$ (in colore) e la sezione $\theta = 0$ (in grigio). La soluzione da $(r, z) = (0.35, 0.7)$ gira tre volte attorno all'asse $z$. I suoi attraversamenti della sezione sono i primi punti di un'orbita dell'applicazione di Poincaré, che tende al punto fisso $(1, 0)$.
:::

Il Capitolo 2 mostra che gli autovalori di $DP(\mathbf{p})$ sono i moltiplicatori di Floquet di $\Gamma$ (@def:lvar-floquet-multiplier) diversi dal moltiplicatore banale $1$, e questo generalizza il @thm:pbt-cycle-stability. Il ciclo si chiama iperbolico quando nessuno di questi sta sulla circonferenza unitaria. Nell'@ex:orb-poincare-cylinder i moltiplicatori sono $1$, $e^{-2\pi a}$ ed $e^{-2\pi b}$.

## Ogni omeomorfismo è un'applicazione di ritorno

Viceversa, ogni omeomorfismo è l'applicazione di Poincaré di un flusso. Sia $f \colon X \to X$ un omeomorfismo. In $X \times [0, 1]$ incolla ogni punto $(x, 1)$ al punto $(f(x), 0)$, e sia $Y$ lo spazio risultante. Il flusso $\psi_t(x, s) = (x, s + t)$ sposta i punti verso l'alto con velocità unitaria, e un punto che raggiunge il bordo superiore in $(x, 1)$ continua da $(f(x), 0)$. Il flusso $\psi$ è la *sospensione* di $f$. La sua applicazione di ritorno sulla sezione $X \times \{ 0 \}$ è $f$, e il tempo di ritorno è $1$ ovunque. Per la rotazione $R_\alpha$ lo spazio $Y$ è il toro, e la sospensione è il flusso lineare sul toro con pendenza $\alpha$, incontrato nella @sec:pbt-next. Per il @thm:orb-irrational-rotation le sue orbite sono dense quando $\alpha$ è irrazionale e chiuse quando $\alpha$ è razionale.

Quindi un flusso in dimensione $n$ dà un'applicazione in dimensione $n - 1$, e un'applicazione in dimensione $n - 1$ dà un flusso in dimensione $n$. In particolare, le applicazioni del piano corrispondono a flussi nello spazio. Questo spiega uno schema del libro. Un omeomorfismo della retta è crescente o decrescente, e le sue orbite sono monotone o alternate; allo stesso modo, i flussi nel piano sono docili per il teorema di Poincaré-Bendixson. Le applicazioni del piano, come i flussi in $\mathbb{R}^3$, possono essere caotiche. Le applicazioni dell'intervallo che non sono iniettive, come l'applicazione logistica, non vengono da nessun flusso, e sono caotiche già in dimensione uno.

## Il piano del libro

Dal Capitolo 2 in poi, il libro lavora principalmente con applicazioni. Un'applicazione è più facile da calcolare: un'orbita di un'applicazione è una successione, e un'orbita di un flusso richiede un risolutore numerico. I teoremi per le applicazioni danno i teoremi per i flussi con l'applicazione al tempo uno e l'applicazione di Poincaré, come il Capitolo 2 fa per il teorema di Hartman-Grobman.

La Parte I studia un'applicazione vicino a un punto fisso. Il Capitolo 2 mostra che vicino a un punto fisso iperbolico un'applicazione assomiglia alla sua parte lineare. Il Capitolo 3 mostra che i punti le cui orbite tendono al punto fisso formano una curva o una superficie liscia, la varietà stabile. La Parte II si chiede che cosa sopravvive a una piccola variazione dell'applicazione, e che cosa accade quando la variazione attraversa una biforcazione. La Parte III torna alla dimensione uno, agli omeomorfismi della circonferenza e alla famiglia logistica. La Parte IV arriva al punto più alto del libro. Il ferro di cavallo dilata un quadrato in una striscia lunga e ripiega la striscia sul quadrato. Il Capitolo 9 dimostra che i punti che restano per sempre nel quadrato formano un insieme di Cantor, sul quale il ferro di cavallo è coniugato allo shift sulle successioni di due simboli. Quindi il ferro di cavallo ha punti periodici di ogni periodo e un'orbita densa. La Parte V si occupa delle medie lungo le orbite, delle applicazioni che conservano l'area e dei polinomi $z^2 + c$.

::: check chk:orb-flows-maps
1. Per il sistema piano $r' = r(1 - r^2)$, $\theta' = 2$, trova il periodo del ciclo $r = 1$ e il tempo di ritorno al semipiano $\theta = 0$.
2. Nell'@ex:orb-poincare-cylinder, calcola $P(0.5, 0.5)$ con tre cifre decimali.
3. Qual è la sospensione dell'identità di un punto? Dell'applicazione $x \mapsto -x$ di $\{ -1, 1 \}$?
:::
