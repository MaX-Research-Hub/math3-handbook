---
title: Il rango di un'applicazione liscia
source: content/G4-manifolds/03-submersions-immersions/01-sie-rank.md
source_hash: "07c7ce62"
translator: agent
reviewed_by: ""
---

Il differenziale $dF_p$ di un'applicazione liscia è un'applicazione lineare tra spazi tangenti. Il suo rango, cioè la dimensione della sua immagine, è il primo dato da conoscere su $F$ intorno a $p$. Questa sezione lo definisce, lo calcola in alcuni esempi e dà un nome alle applicazioni il cui rango è il più grande possibile.

## Rango, immersioni e submersioni

::: definition def:sie-rank (Rango di un'applicazione liscia)
Sia $F \colon M \to N$ un'applicazione liscia tra varietà e sia $p \in M$. Il **rango di un'applicazione liscia** $F$ in $p$ è il [[rank-of-map|rango]] dell'applicazione lineare $dF_p \colon T_pM \to T_{F(p)}N$, che si scrive $\operatorname{rank}_p F$. L'applicazione $F$ ha **rango costante** $r$ quando $\operatorname{rank}_p F = r$ in ogni punto $p$ di $M$.
:::

::: lean def:sie-rank
:::

Per la @prop:tgt-jacobian, la matrice di $dF_p$ rispetto ai vettori tangenti coordinati è la matrice jacobiana di un rappresentante locale $\hat{F} = \psi \circ F \circ \varphi^{-1}$ in $\varphi(p)$. Quindi $\operatorname{rank}_p F$ è il rango di questa matrice, e lo calcoliamo in una qualsiasi coppia di carte. Un'altra coppia di carte moltiplica la matrice a sinistra e a destra per le matrici jacobiane invertibili delle applicazioni di transizione, il che non ne cambia il rango.

Sia $M$ di dimensione $m$ e $N$ di dimensione $n$. Poiché $dF_p$ va da uno spazio di dimensione $m$ a uno di dimensione $n$, il suo rango è al più $\min(m, n)$. I due casi di rango massimo hanno un nome.

::: definition def:sie-immersion (Immersione)
Un'applicazione liscia $F \colon M \to N$ è un'**immersione** quando $dF_p$ è iniettiva in ogni punto $p \in M$, cioè $\operatorname{rank}_p F = \dim M$ per ogni $p$.
:::

::: lean def:sie-immersion
:::

::: definition def:sie-submersion (Submersione)
Un'applicazione liscia $F \colon M \to N$ è una **submersione** quando $dF_p$ è suriettiva in ogni punto $p \in M$, cioè $\operatorname{rank}_p F = \dim N$ per ogni $p$.
:::

::: lean def:sie-submersion
:::

Diciamo anche che $F$ è un'immersione in $p$, o una submersione in $p$, quando la condizione vale nel solo punto $p$. Un'immersione richiede $m \le n$ e una submersione richiede $m \ge n$. Un'applicazione che è insieme immersione e submersione è un diffeomorfismo locale, per il teorema della funzione inversa (@thm:tgt-inverse-function).

Ecco gli esempi standard.

- L'inclusione $\mathbb{R}^m \to \mathbb{R}^n$, $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$, con $m \le n$, è un'immersione. La sua matrice jacobiana è $I_m$ sopra un blocco nullo.
- La proiezione $\mathbb{R}^m \to \mathbb{R}^n$, $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$, con $m \ge n$, è una submersione. La sua matrice jacobiana è $I_n$ accanto a un blocco nullo.
- L'inclusione $\iota \colon S^n \to \mathbb{R}^{n+1}$ è un'immersione: per la @prop:tgt-level-set, $d\iota_p$ è un isomorfismo di $T_pS^n$ sul piano $p^\perp$.
- La proiezione $M \times N \to M$ di un prodotto è una submersione. In carte prodotto è la proiezione di $\mathbb{R}^{m+n}$ su $\mathbb{R}^m$.
- L'applicazione quoziente $S^2 \to \mathbb{R}P^2$ è un diffeomorfismo locale (@prop:tgt-double-cover), quindi è un'immersione e una submersione.
- La curva $c(t) = (t^2, t^3)$ in $\mathbb{R}^2$ è liscia, ma $c'(0) = (0, 0)$. Quindi non è un'immersione in $0$, e la sua immagine ha lì una cuspide.

Una curva liscia $\gamma \colon J \to M$ su un intervallo aperto è un'immersione esattamente quando la sua velocità $\gamma'(t)$ non si annulla mai, poiché $d\gamma_t$ manda $d/dt$ in $\gamma'(t)$ (@def:tgt-velocity). Una funzione liscia $f \colon M \to \mathbb{R}$ è una submersione in $p$ esattamente quando $df_p \ne 0$.

## L'altezza di un toro

::: example ex:sie-torus-height (La funzione altezza di un toro in piedi)
Mettiamo in piedi il toro @eq:smf-torus con i raggi $a = 2$ e $b = 1$, appoggiato di taglio. Scambiamo le coordinate $y$ e $z$, un isomorfismo lineare di $\mathbb{R}^3$, così che il toro $T$ sia l'immagine di
$$ X(u, v) = \big( (2 + \cos v)\cos u, \ \sin v, \ (2 + \cos v)\sin u \big) , $$ {#eq:sie-upright-torus}
e il suo asse sia l'asse $y$. Per l'@ex:smf-torus, le restrizioni di $X$ a quadrati aperti di lato $2\pi$ sono inverse di carte, le carte angolari. L'altezza $h(x, y, z) = z$ ristretta a $T$ ha, in una carta angolare, il rappresentante locale
$$ \hat{h}(u, v) = (2 + \cos v) \sin u , \qquad \nabla \hat{h} = \big( (2 + \cos v)\cos u, \ -\sin v \sin u \big) . $$
Poiché $2 + \cos v \ge 1$, la prima componente si annulla solo dove $\cos u = 0$, cioè dove $\sin u = \pm 1$. La seconda componente si annulla allora solo dove $\sin v = 0$. Quindi $dh_p = 0$ nei quattro punti $(u, v) = (\pi/2, 0)$, $(\pi/2, \pi)$, $(-\pi/2, \pi)$ e $(-\pi/2, 0)$, con le altezze $3$, $1$, $-1$ e $-3$. In tutti gli altri punti $\operatorname{rank}_p h = 1$, e là $h$ è una submersione.
:::

I quattro punti sono il più alto e il più basso del toro, e il più alto e il più basso del suo foro, come nella @fig:sie-torus-height. Una curva di livello $h = c$ compresa tra due di queste altezze è una circonferenza o due circonferenze, e cambia forma quando $c$ passa per $\pm 1$ o $\pm 3$. Alle altezze $\pm 1$ è una figura a otto, che incontra se stessa nel punto dove il rango cala. Per il @thm:sie-regular-level-set, una curva di livello può incontrare se stessa solo in un punto dove il rango cala.

::: figure fig:sie-torus-height {fig=g4-sie-torus-height width=1.0}
L'altezza sul toro in piedi @eq:sie-upright-torus. (a) Il toro con le curve di livello dell'altezza e i suoi quattro punti critici, alle altezze $3$, $1$, $-1$ e $-3$ dall'alto in basso. (b) Le stesse curve di livello nel quadrato degli angoli $(u, v)$, con i valori nei punti critici. Le curve di livello alle altezze $\pm 1$ incontrano se stesse nei punti critici; il bordo superiore e quello inferiore del quadrato sono incollati.
:::

## La figura a otto

::: example ex:sie-figure-eight (La figura a otto è un'immersione)
Sia $\beta(t) = (\sin 2t, \sin t)$ per $-\pi < t < \pi$, la curva della @fig:sie-opening (a). La sua velocità è $\beta'(t) = (2\cos 2t, \cos t)$. Se $\cos t = 0$ allora $\cos 2t = 2\cos^2 t - 1 = -1$, quindi la velocità non si annulla mai e $\beta$ è un'immersione. Posto $s = \cos^2 t$, il quadrato della velocità è $4(2s - 1)^2 + s$, che è minimo in $s = 15/32$, con valore $31/64$. Quindi la velocità è almeno $\sqrt{31}/8 \approx 0.696$.

L'applicazione è anche iniettiva. Se $\sin t_1 = \sin t_2$ e $\sin 2t_1 = \sin 2t_2$, allora $\sin t_1 \cos t_1 = \sin t_2 \cos t_2$. Quando $\sin t_1 \ne 0$ questo dà $\cos t_1 = \cos t_2$, quindi $t_1 = t_2$. Quando $\sin t_1 = 0$, tutti e due i $t_i$ appartengono a $\{ 0 \}$, l'unico zero di $\sin$ in $(-\pi, \pi)$.
:::

Gli estremi dell'intervallo portano al punto $\beta(0) = (0, 0)$, poiché $\beta(t) \to (0, 0)$ per $t \to \pm\pi$. Quindi l'immagine è una curva chiusa che incontra se stessa, benché $\beta$ sia iniettiva. La @sec:sie-embeddings mostra che questo fa di $\beta$ un cattivo modello della sua immagine.

## Il rango intorno a un punto

Il rango può calare in un punto, come nei quattro punti del toro, ma vicino a un punto non può essere più piccolo che nel punto stesso.

::: proposition prop:sie-rank-semicontinuous (Vicino a un punto il rango può solo crescere) {lean="none: this library has not stated it yet"}
Sia $F \colon M \to N$ liscia e sia $\operatorname{rank}_p F = r$. Allora $p$ ha un intorno $U$ con $\operatorname{rank}_q F \ge r$ per ogni $q \in U$. In particolare, se $F$ è un'immersione o una submersione in $p$, lo è in un intorno di $p$.
:::

::: proof
In carte in $p$ e in $F(p)$, il rango di $dF_q$ è il rango della matrice jacobiana $D\hat{F}$ in $\varphi(q)$. Il rango di una matrice è almeno $r$ esattamente quando qualche minore $r \times r$ non è nullo. In $p$ un minore di questo tipo non è nullo. È un polinomio negli elementi di $D\hat{F}$, quindi è una funzione continua di $q$, e resta non nullo in un intorno di $p$. Se $r = \dim M$ oppure $r = \dim N$, il rango non può superare $r$, quindi è uguale a $r$ in questo intorno.
:::

Quindi i punti in cui $F$ è una submersione formano un insieme aperto, e così i punti in cui $F$ è un'immersione. L'insieme dei punti in cui il rango è minore del suo valore massimo è chiuso. Il teorema del rango della sezione seguente richiede il rango costante, e questa proposizione lo fornisce per le immersioni e le submersioni.

::: check chk:sie-rank
1. Trova il rango di $F(x, y) = (x^2, y)$ in ogni punto di $\mathbb{R}^2$. Dove $F$ è una submersione?
2. La curva $t \mapsto (\cos t, \sin t, t)$ in $\mathbb{R}^3$ è un'immersione? L'applicazione $(x, y, z) \mapsto x^2 + y^2$ da $\mathbb{R}^3$ a $\mathbb{R}$ è una submersione?
3. Perché non esiste un'immersione di $S^3$ in $\mathbb{R}^2$?
:::
