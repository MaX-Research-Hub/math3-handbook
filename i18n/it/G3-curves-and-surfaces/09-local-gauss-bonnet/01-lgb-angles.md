---
title: Gli angoli lungo una curva
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/01-lgb-angles.md
source_hash: "5ab5f153"
translator: agent
reviewed_by: ""
---

Il teorema della rotazione delle tangenti (@thm:gpc-hopf) misura l'angolo che la tangente di una curva piana forma con una direzione fissa. Su una superficie non esiste una direzione fissa. In questa sezione ne scegliamo una con una carta: un campo di versori tangenti $\mathbf{e}_1$, con un secondo campo $\mathbf{e}_2$ ortogonale al primo. L'angolo di un campo vettoriale lungo una curva rispetto a $\mathbf{e}_1$ ha allora una derivata, e questa derivata si divide in due parti. Una parte è la derivata covariante del campo. L'altra parte dipende solo dal riferimento e dalla velocità della curva, e nella @sec:lgb-theorem il teorema di Green la trasforma nell'integrale della curvatura gaussiana.

## Il riferimento di una carta

Sia $S$ una superficie orientata con l'applicazione di Gauss $\mathbf{N}$ (@def:gmap-gauss-map). Una carta $\mathbf{x} \colon U \to S$ è una [carta positiva]{.idx} quando la sua normale (@eq:rsf-chart-normal) è $\mathbf{N}$. Se $U$ è connessa, una carta è positiva oppure diventa positiva quando si scambiano $u$ e $v$. Su una carta positiva poniamo
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1 , $$ {#eq:lgb-frame}
come funzioni di $(u, v)$. Sono versori tangenti lisci con $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$ e $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$. Il vettore $\mathbf{e}_2$ è quello che il processo di Gram-Schmidt costruisce da $\mathbf{x}_v$, poiché
$$ \mathbf{x}_v \cdot \mathbf{e}_2 = \mathbf{x}_v \cdot (\mathbf{N} \times \mathbf{e}_1) = \mathbf{N} \cdot (\mathbf{e}_1 \times \mathbf{x}_v) = \frac{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert}{\sqrt{E}} = \frac{\sqrt{EG - F^2}}{\sqrt{E}} > 0 . $$
Le derivate di $\mathbf{e}_1$ non hanno componente lungo $\mathbf{e}_1$, perché $\mathbf{e}_1$ è un versore. Le loro componenti lungo $\mathbf{e}_2$ sono le due funzioni
$$ a = (\mathbf{e}_1)_u \cdot \mathbf{e}_2 , \qquad b = (\mathbf{e}_1)_v \cdot \mathbf{e}_2 , $$ {#eq:lgb-connection}
che dicono quanto in fretta $\mathbf{e}_1$ ruota verso $\mathbf{e}_2$ lungo le due famiglie di curve coordinate. Dipendono solo dalla prima forma fondamentale. Infatti $(\mathbf{e}_1)_u$ è $\mathbf{x}_{uu}/\sqrt{E}$ più un multiplo di $\mathbf{x}_u$, e $\mathbf{x}_u \cdot \mathbf{e}_2 = 0$. Con $\mathbf{e}_2 = (E\mathbf{x}_v - F\mathbf{x}_u)/\sqrt{E(EG - F^2)}$ e le formule $\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u$, $\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v$ e $\mathbf{x}_{uv} \cdot \mathbf{x}_u = \frac12 E_v$, $\mathbf{x}_{uv} \cdot \mathbf{x}_v = \frac12 G_u$, otteniamo
$$ a = \frac{2EF_u - EE_v - FE_u}{2E\sqrt{EG - F^2}} , \qquad b = \frac{EG_u - FE_v}{2E\sqrt{EG - F^2}} . $$ {#eq:lgb-ab}
In coordinate ortogonali, con $F = 0$, vale $a = -E_v/(2\sqrt{EG})$ e $b = G_u/(2\sqrt{EG})$.

## L'angolo di un campo

Il Capitolo 8 definisce la derivata covariante $D\mathbf{w}/dt$ di un campo tangente $\mathbf{w}$ lungo una curva di $S$ come la parte tangente di $\mathbf{w}'$. Ce ne serve una proprietà. Se $\mathbf{w}$ è un campo di versori, allora $\mathbf{w}' \cdot \mathbf{w} = 0$, quindi $D\mathbf{w}/dt$ è un multiplo di $\mathbf{N} \times \mathbf{w}$, il versore tangente ortogonale a $\mathbf{w}$ alla sua sinistra. Il fattore è il valore algebrico
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w}) . $$ {#eq:lgb-algebraic}
Dice quanto in fretta $\mathbf{w}$ ruota a sinistra nella superficie, ed è $0$ per un campo parallelo. Per il versore tangente $\boldsymbol{\alpha}'$ di una curva parametrizzata con la lunghezza d'arco $s$ è la curvatura geodetica $\kappa_g$ della curva.

Sia $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$ una curva derivabile in $\mathbf{x}(U)$, e sia $\mathbf{w}$ un campo derivabile di versori tangenti lungo la curva. L'applicazione $t \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$ a valori nella circonferenza unitaria ha quindi, per il @thm:gpc-lifting, una funzione angolo $\psi$ (@def:gpc-angle-function), e
$$ \mathbf{w} = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2 . $$ {#eq:lgb-angle}
La funzione $\psi$ è derivabile, perché è l'integrale di $w_1 w_2' - w_2 w_1'$ nelle due coordinate $w_1$ e $w_2$, come nella dimostrazione della @prop:gpc-angle-derivative. Chiamiamo $\psi$ un angolo di $\mathbf{w}$ rispetto a $\mathbf{e}_1$. Due di questi angoli differiscono di un multiplo costante di $2\pi$. La @fig:lgb-frame mostra il riferimento e un campo lungo una curva.

::: figure fig:lgb-frame {fig=g3-lgb-frame width=0.8}
Il riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ (frecce scure) della carta $\mathbf{x}(u, v) = (u, v, \frac14(u^2 - v^2))$ in quattro punti di una curva, e un campo di versori $\mathbf{w}$ lungo la curva (frecce colorate). In ogni punto $\psi$ è l'angolo da $\mathbf{e}_1$ a $\mathbf{w}$ nel piano tangente.
:::

::: lemma lem:lgb-frame (Lemma del riferimento)
Sia $\mathbf{x} \colon U \to S$ una carta positiva con il riferimento dell'@eq:lgb-frame e le funzioni $a$ e $b$ dell'@eq:lgb-connection.

1. Sia $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$ una curva derivabile, $\mathbf{w}$ un campo derivabile di versori tangenti lungo la curva e $\psi$ un angolo di $\mathbf{w}$ rispetto a $\mathbf{e}_1$. Allora
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \psi' + a\,u' + b\,v' . $$ {#eq:lgb-frame-derivative}
2. Le funzioni $a$ e $b$ soddisfano
$$ b_u - a_v = -K\sqrt{EG - F^2} . $$ {#eq:lgb-frame-curvature}
:::

::: proof
1. Lungo $\boldsymbol{\alpha}$ i vettori del riferimento sono funzioni di $t$, con $\mathbf{e}_1' = (\mathbf{e}_1)_u u' + (\mathbf{e}_1)_v v'$. Quindi $\mathbf{e}_1' \cdot \mathbf{e}_2 = a u' + b v'$. Da $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$ ricaviamo $\mathbf{e}_2' \cdot \mathbf{e}_1 = -(a u' + b v')$, e $\mathbf{e}_1' \cdot \mathbf{e}_1 = \mathbf{e}_2' \cdot \mathbf{e}_2 = 0$. La derivata dell'@eq:lgb-angle è
$$ \mathbf{w}' = \psi' \big( -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2 \big) + \cos\psi \, \mathbf{e}_1' + \sin\psi \, \mathbf{e}_2' , $$
e $\mathbf{N} \times \mathbf{w} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$. Il loro prodotto scalare è
$$ \psi' + \cos^2\psi \, (\mathbf{e}_1' \cdot \mathbf{e}_2) - \sin^2\psi \, (\mathbf{e}_2' \cdot \mathbf{e}_1) = \psi' + a u' + b v' . $$
2. La carta è liscia, quindi $(\mathbf{e}_1)_{uv} = (\mathbf{e}_1)_{vu}$, e dalle derivate dell'@eq:lgb-connection ricaviamo
$$ b_u - a_v = (\mathbf{e}_1)_v \cdot (\mathbf{e}_2)_u - (\mathbf{e}_1)_u \cdot (\mathbf{e}_2)_v . $$
Scriviamo ogni derivata nel riferimento $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{N}$. Il vettore $(\mathbf{e}_1)_v$ non ha componente lungo $\mathbf{e}_1$, e $(\mathbf{e}_2)_u$ non ne ha lungo $\mathbf{e}_2$. Quindi il loro prodotto scalare è il prodotto delle loro componenti lungo $\mathbf{N}$, e lo stesso vale per il secondo prodotto. Poiché $\mathbf{e}_i \cdot \mathbf{N} = 0$, la componente di $(\mathbf{e}_i)_u$ lungo $\mathbf{N}$ è $-\mathbf{e}_i \cdot \mathbf{N}_u$, e lo stesso vale con $v$. Quindi
$$ b_u - a_v = (\mathbf{e}_1 \cdot \mathbf{N}_v)(\mathbf{e}_2 \cdot \mathbf{N}_u) - (\mathbf{e}_1 \cdot \mathbf{N}_u)(\mathbf{e}_2 \cdot \mathbf{N}_v) = -\det \begin{pmatrix} \mathbf{e}_1 \cdot \mathbf{N}_u & \mathbf{e}_1 \cdot \mathbf{N}_v \\ \mathbf{e}_2 \cdot \mathbf{N}_u & \mathbf{e}_2 \cdot \mathbf{N}_v \end{pmatrix} . $$
La matrice è la matrice dell'applicazione lineare $(\xi, \eta) \mapsto d\mathbf{N}(\xi\mathbf{x}_u + \eta\mathbf{x}_v)$ nella base $\mathbf{e}_1$, $\mathbf{e}_2$. È il prodotto $AB$ della matrice $A$ di $d\mathbf{N}_{\mathbf{p}}$ in questa base e della matrice $B$ le cui colonne sono $\mathbf{x}_u$ e $\mathbf{x}_v$ in questa base. Ora $\det A = \det(-W_{\mathbf{p}}) = K$ per la @def:gcv-gauss-curvature, e
$$ \det B = (\mathbf{x}_u \cdot \mathbf{e}_1)(\mathbf{x}_v \cdot \mathbf{e}_2) - (\mathbf{x}_v \cdot \mathbf{e}_1)(\mathbf{x}_u \cdot \mathbf{e}_2) = (\mathbf{x}_u \times \mathbf{x}_v) \cdot (\mathbf{e}_1 \times \mathbf{e}_2) = \sqrt{EG - F^2} , $$
poiché $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$ e la carta è positiva.
:::

::: lean lem:lgb-frame
:::

Per l'@eq:lgb-ab il primo membro dell'@eq:lgb-frame-curvature dipende solo da $E$, $F$ e $G$. Quindi il lemma dà una seconda dimostrazione del fatto che $K$ dipende solo dalla prima forma fondamentale, il Theorema Egregium del Capitolo 7. In coordinate isoterme, con $E = G = \lambda^2$ e $F = 0$, l'@eq:lgb-ab dà $a = -\lambda_v/\lambda$ e $b = \lambda_u/\lambda$, e l'@eq:lgb-frame-curvature diventa
$$ K = -\frac{\Delta \log\lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} , $$ {#eq:lgb-isothermal}
cioè la formula di $K$ in coordinate isoterme del Capitolo 7.

## Due campi e la curvatura geodetica

La parte 1 del lemma confronta un campo con il riferimento. Per confrontare due campi lungo la stessa curva il riferimento non serve. Siano $\mathbf{v}$ e $\mathbf{w}$ campi di versori tangenti lungo una curva. Una funzione derivabile $\varphi$ tale che
$$ \mathbf{w} = \cos\varphi \, \mathbf{v} + \sin\varphi \, (\mathbf{N} \times \mathbf{v}) $$
è un angolo da $\mathbf{v}$ a $\mathbf{w}$.

::: theorem thm:lgb-angle-derivative (La derivata dell'angolo tra due campi)
Siano $\mathbf{v}$ e $\mathbf{w}$ campi derivabili di versori tangenti lungo una curva di una superficie orientata, e sia $\varphi$ un angolo derivabile da $\mathbf{v}$ a $\mathbf{w}$. Allora
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] - \Big[ \frac{D\mathbf{v}}{dt} \Big] = \frac{d\varphi}{dt} . $$ {#eq:lgb-angle-derivative}
:::

::: proof
Dimostriamo il teorema per una curva nell'immagine di una carta positiva; l'@exr:lgb-angle-derivative dà una dimostrazione senza carte. Sia $\psi$ un angolo di $\mathbf{v}$ rispetto a $\mathbf{e}_1$. Allora $\mathbf{N} \times \mathbf{v} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$, e dalle formule di addizione ricaviamo $\mathbf{w} = \cos(\psi + \varphi)\,\mathbf{e}_1 + \sin(\psi + \varphi)\,\mathbf{e}_2$. Quindi $\psi + \varphi$ è un angolo di $\mathbf{w}$ rispetto a $\mathbf{e}_1$. Per l'@eq:lgb-frame-derivative i due valori algebrici sono $(\psi + \varphi)' + au' + bv'$ e $\psi' + au' + bv'$, e la loro differenza è $\varphi'$.
:::

::: lean thm:lgb-angle-derivative
:::

Se $\mathbf{v}$ è un campo parallelo, il teorema dice che $[D\mathbf{w}/dt]$ è la velocità con cui $\mathbf{w}$ ruota rispetto a un campo parallelo. Prendiamo come $\mathbf{w}$ il versore tangente $\boldsymbol{\alpha}'$ di una curva parametrizzata con la lunghezza d'arco $s$, e sia $\varphi$ un angolo di $\boldsymbol{\alpha}'$ rispetto a $\mathbf{e}_1$. Allora l'@eq:lgb-frame-derivative dà
$$ \kappa_g = \frac{d\varphi}{ds} + a\frac{du}{ds} + b\frac{dv}{ds} . $$ {#eq:lgb-kappa-g}
Nella carta piana $\mathbf{x}(u, v) = (u, v, 0)$ il riferimento è costante, $a = b = 0$, e l'@eq:lgb-kappa-g diventa la @prop:gpc-angle-derivative: la curvatura geodetica di una curva piana è la sua curvatura orientata. Per un campo parallelo $\mathbf{w}$ lo stesso lemma dà
$$ \psi' = -(a u' + b v') . $$ {#eq:lgb-parallel}

::: example ex:lgb-latitude (I paralleli della sfera)
Sia $\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$ la sfera unitaria con longitudine $u$ e latitudine $v$, con $-\pi/2 < v < \pi/2$. La sua normale della carta è $\mathbf{x}$, la normale esterna, e $E = \cos^2 v$, $F = 0$, $G = 1$. Per l'@eq:lgb-ab vale $a = \sin v$ e $b = 0$. Il vettore del riferimento $\mathbf{e}_1$ punta a est e $\mathbf{e}_2$ punta a nord.

Percorriamo il parallelo $v = v_0$ verso est con velocità unitaria, quindi $u = s/\cos v_0$. Il suo versore tangente è $\mathbf{e}_1$, quindi $\varphi = 0$, e l'@eq:lgb-kappa-g dà $\kappa_g = \sin v_0/\cos v_0 = \tan v_0$. L'equatore è una geodetica, mentre gli altri paralleli curvano verso il polo più vicino. Un campo parallelo lungo la curva ha $\psi' = -\sin v_0 \, u'$ per l'@eq:lgb-parallel. Dopo un giro completo, quando $u$ passa da $0$ a $2\pi$, il suo angolo rispetto alla direzione est è cambiato di $-2\pi\sin v_0$. Nell'emisfero settentrionale un campo parallelo ruota a destra rispetto alla direzione est, mentre sull'equatore non ruota.
:::

Il Capitolo 8 trova la stessa rotazione di un campo parallelo lungo un parallelo con il cono che tocca la sfera lungo quel parallelo. Nella @sec:lgb-holonomy vedremo che $2\pi\sin v_0$ è $2\pi$ meno l'area della calotta a nord del parallelo.

::: check chk:lgb-angles
1. Sia $\mathbf{x}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ 0)$ il piano in coordinate polari, con $r > 0$. Trova $\mathbf{e}_1$, $\mathbf{e}_2$, $a$ e $b$.
2. Usa l'@eq:lgb-kappa-g con la carta della parte 1 per trovare $\kappa_g$ della circonferenza $r = r_0$ percorsa in senso antiorario.
3. Dimostra dall'@eq:lgb-algebraic che $[D(-\mathbf{w})/dt] = [D\mathbf{w}/dt]$.
:::
