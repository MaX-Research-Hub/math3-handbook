---
title: Due successioni esatte
source: content/G13-schemes/10-smooth-morphisms/03-smo-sequences.md
source_hash: "8ffbf4b1"
translator: agent
reviewed_by: ""
---

## Le successioni

Una catena di anelli $A \to B \to C$ dà tre moduli di differenziali. Che legame c'è tra loro? La prima successione qui sotto è la regola della catena. La seconda descrive un sottoschema chiuso.

::: theorem thm:smo-sequences (Due successioni esatte) {lean="none: this library has only the first exact sequence"}
Siano $A \to B \to C$ omomorfismi di anelli.

1. La successione di $C$-moduli
$$ C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to \Omega_{C/B} \to 0, \qquad \alpha(c \otimes db) = c\,db , $$ {#eq:smo-first}
è esatta. L'applicazione $\alpha$ è iniettiva con immagine addendo diretto esattamente quando, per ogni $C$-modulo $M$, ogni $A$-derivazione $B \to M$ si estende a una $A$-derivazione $C \to M$.
2. Sia $C = B/J$. Allora $\Omega_{C/B} = 0$ e la successione di $C$-moduli
$$ J/J^2 \xrightarrow{\ \beta\ } C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to 0, \qquad \beta(b) = 1 \otimes db , $$ {#eq:smo-second}
è esatta. L'applicazione $\beta$ è iniettiva con immagine addendo diretto esattamente quando esiste un omomorfismo di $A$-algebre $s : C \to B/J^2$ la cui composizione con $B/J^2 \to C$ è l'identità.
:::

::: proof
*Parte 1.* I generatori e le relazioni di $\Omega_{C/B}$ sono quelli di $\Omega_{C/A}$, insieme alle relazioni $db = 0$ per $b \in B$. Quindi $\Omega_{C/B}$ è il quoziente di $\Omega_{C/A}$ per il sottomodulo generato dai $db$, e questo è l'immagine di $\alpha$.

Un'applicazione lineare $C \otimes_B \Omega_{B/A} \to M$ è una $A$-derivazione $B \to M$, e un'applicazione lineare $\Omega_{C/A} \to M$ è una $A$-derivazione $C \to M$. La composizione con $\alpha$ è la restrizione della derivazione. Se per $\alpha$ esiste un'applicazione lineare $\rho$ con $\rho\alpha = 1$, allora ogni applicazione lineare $u$ su $C \otimes_B \Omega_{B/A}$ è $(u\rho)\alpha$, quindi ogni derivazione si estende. Viceversa, sia $M = C \otimes_B \Omega_{B/A}$ ed estendi la derivazione $b \mapsto 1 \otimes db$. L'estensione è un'applicazione lineare $\rho$ su $\Omega_{C/A}$ con $\rho\alpha = 1$.

*Parte 2, esattezza.* Si ha $\Omega_{C/B} = 0$ poiché $d\bar{b} = 0$ per ogni $b \in B$. Per $b, b' \in J$ l'elemento $1 \otimes d(bb') = \bar{b} \otimes db' + \bar{b}' \otimes db$ è $0$. Per $c \in B$ e $b \in J$ si ha $1 \otimes d(cb) = \bar{c} \otimes db$. Quindi $\beta$ è ben definita e lineare, e $\alpha\beta = 0$. Sia $Q$ il conucleo di $\beta$. La derivazione $B \to Q$, $b \mapsto 1 \otimes db$, è $0$ su $J$, quindi induce una derivazione $C \to Q$ e un'applicazione lineare $\Omega_{C/A} \to Q$. Questa applicazione è inversa di $Q \to \Omega_{C/A}$, poiché tutte e due conservano le classi dei $db$.

*Parte 2, spezzamento.* Sia $s$ dato. Poni $D(b) = b - s(\bar{b}) \in J/J^2$ per $b \in B$. Nell'anello $B/J^2$ si ha
$$ D(bb') = bb' - s(\bar{b})s(\bar{b}') = b\,D(b') + s(\bar{b}')\,D(b) = \bar{b}\,D(b') + \bar{b}'D(b) . $$
Quindi $D$ è una $A$-derivazione $B \to J/J^2$ con $D(b) = b$ per $b \in J$. Induce un'applicazione lineare $\rho$ su $C \otimes_B \Omega_{B/A}$ con $\rho\beta = 1$. Viceversa, sia $\rho\beta = 1$ e poni $D(b) = \rho(1 \otimes db)$. L'applicazione $b \mapsto b - D(b)$ da $B$ a $B/J^2$ è un omomorfismo di $A$-algebre, perché i prodotti $D(b)D(b')$ sono nulli. È $0$ su $J$, quindi induce $s$.
:::

::: example ex:smo-not-injective (Le applicazioni di sinistra possono avere un nucleo)
*La prima successione.* Sia $k$ un campo qualsiasi e $B = k[t^2, t^3] \subset C = k[t]$. Con $x = t^2$ e $y = t^3$ l'anello $B$ è la cuspide $y^2 = x^3$. Per l'@ex:smo-node-cusp il modulo $C \otimes_B \Omega_{B/k}$ ha generatori $dx$, $dy$ e la relazione $t^3(2\,dy - 3t\,dx) = 0$. L'elemento $\omega = 3t\,dx - 2\,dy$ non è multiplo della relazione, poiché $t^3$ non è un'unità. Quindi $\omega \neq 0$. Ma $\alpha(\omega) = 3t \cdot 2t\,dt - 2 \cdot 3t^2dt = 0$ in $\Omega_{C/k}$.

*La seconda successione.* Sia $C = k[x]/(x^2)$ e $J = (x^2) \subset B = k[x]$. Allora $J/J^2$ è libero su $C$ con base $x^2$, e $\beta(x^2) = 2x\,dx$. Quindi la classe di $x^3$ non è $0$, ma $\beta(x^3) = 2x^2dx = 0$.
:::

Il primo tipo di nucleo si vede sulla cuspide stessa. In $\Omega_{B/k}$ considera
$$ \omega = 3y\,dx - 2x\,dy, \qquad y\,\omega = 3x^3dx - x(2y\,dy) = 3x^3dx - 3x^3dx = 0 . $$ {#eq:smo-torsion}
Tuttavia $\omega \neq 0$. Altrimenti $(3y, -2x) = c\,(-3x^2, 2y)$ per qualche $c \in B$. In $k(t)$ questo darebbe $c = -1/t$, dalla seconda componente se $2 \neq 0$ in $k$ e dalla prima se $2 = 0$. Ma $-1/t \notin B$. Quindi $\Omega_{B/k}$ ha un elemento di torsione, benché $B$ sia un dominio. L'applicazione in $k(t) \otimes \Omega_{B/k}$ lo annulla.

## Localizzazione e cambio di base

::: proposition prop:smo-base-change (Localizzazione e cambio di base) {lean="none: this library has the base change in part 3, but not the localizations in parts 1 and 2"}
Sia $A \to B$ un omomorfismo di anelli.

1. Sia $T$ un sottoinsieme moltiplicativo di $B$. Allora $T^{-1}\Omega_{B/A} \to \Omega_{T^{-1}B/A}$ è un isomorfismo.
2. Sia $A \to A_1$ una localizzazione di $A$ attraverso cui si fattorizza $A \to B$. Allora $\Omega_{B/A} = \Omega_{B/A_1}$.
3. Sia $A \to A'$ un omomorfismo qualsiasi e $B' = A' \otimes_A B$. Allora $A' \otimes_A \Omega_{B/A} \to \Omega_{B'/A'}$, $a' \otimes db \mapsto a'\,d(1 \otimes b)$, è un isomorfismo.
:::

::: proof
1. Sia $C = T^{-1}B$, sia $M$ un $C$-modulo e $D : B \to M$ una $A$-derivazione. L'omomorfismo $B \to C \oplus M$, $b \mapsto (b, D(b))$, manda ogni $t \in T$ in un'unità, poiché $(t, m)$ ha inverso $(t^{-1}, -t^{-2}m)$. Quindi si estende in un unico modo a $C$, e $D$ si estende in un unico modo a una derivazione di $C$. Per il @thm:smo-sequences l'applicazione $\alpha$ è iniettiva. Il suo conucleo $\Omega_{C/B}$ è $0$, perché lì $0 = d(t \cdot t^{-1}) = t\,d(t^{-1})$.
2. Sia $a \in A$ che diventa un'unità in $A_1$. Allora $0 = d(a \cdot a^{-1}) = a\,d(a^{-1})$ in $\Omega_{B/A}$. Quindi $d$ è già $0$ sull'immagine di $A_1$.
3. Una presentazione di $B$ su $A$ è una presentazione di $B'$ su $A'$, con la stessa matrice jacobiana. Applica la @prop:smo-jacobian.
:::

La parte 3 dice che le fibre di $\Omega$ si possono calcolare sulle fibre del morfismo. Per $\mathbb{Z}[i]$ e $A' = \mathbb{F}_p$ ottieni $\Omega = 0$ per $p$ dispari. Per $p = 2$ ottieni $\mathbb{F}_2[x]/(x^2 + 1)$, un modulo libero di rango $1$ su se stesso.

::: check chk:smo-sequences
1. Calcola la successione dell'@eq:smo-first per $\mathbb{Z} \to \mathbb{Z}[x] \to \mathbb{Z}[x, y]$. Si spezza?
2. Calcola l'@eq:smo-second per $A = k$, $B = k[x]$ e $J = (x)$. Dai un'applicazione $s$.
3. Sia $p$ un primo. Dimostra che $\mathbb{Z}/p^2 \to \mathbb{F}_p$ non ha sezione $s$. Quanto vale $\beta$ per $A = B = \mathbb{Z}$ e $J = (p)$?
4. Sia $B = k[x]/(x^n)$ con $n \ge 1$. Per quali caratteristiche di $k$ il modulo $\Omega_{B/k}$ è libero di rango $1$ su $B$?
:::
