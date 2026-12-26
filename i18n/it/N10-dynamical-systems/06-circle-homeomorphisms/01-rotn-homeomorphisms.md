---
title: Omeomorfismi della circonferenza
source: content/N10-dynamical-systems/06-circle-homeomorphisms/01-rotn-homeomorphisms.md
source_hash: "cf7be72b"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha mostrato che un'applicazione della circonferenza ha un sollevamento alla retta e un grado intero. Questa sezione studia gli omeomorfismi di grado $1$. I loro sollevamenti sono le applicazioni crescenti della retta che commutano con la traslazione di $1$. Incontriamo la famiglia di Arnold, il modello di un oscillatore che riceve colpi regolari, e l'angolo di Prüfer di N4 come applicazione della circonferenza.

## Sollevamenti di grado uno

Conserviamo le notazioni della @sec:orb-circle. La circonferenza è $\mathbb{S} = \mathbb{R}/\mathbb{Z}$, con la proiezione $\pi \colon \mathbb{R} \to \mathbb{S}$. Un'applicazione continua $f$ della circonferenza ha un sollevamento $F$ tale che $\pi \circ F = f \circ \pi$ (@prop:orb-lift-exists), e $F(x + 1) = F(x) + \deg f$ (@def:orb-degree). Un omeomorfismo ha grado $1$ oppure $-1$, e la riflessione $x \mapsto -x$ ha grado $-1$.

::: definition def:rotn-circle-homeomorphism (Omeomorfismo della circonferenza)
Un **omeomorfismo della circonferenza** è un omeomorfismo $f \colon \mathbb{S} \to \mathbb{S}$ di grado $1$.
:::

Il grado $1$ dice che $f$ conserva l'orientamento: quando $x$ percorre una volta la circonferenza in senso positivo, anche $f(x)$ la percorre nello stesso senso. Ogni omeomorfismo di grado $-1$ è un omeomorfismo della circonferenza seguito dalla riflessione, quindi con questa scelta non perdiamo molto. In questo capitolo l'espressione «omeomorfismo della circonferenza» comprende sempre il grado $1$. Il lemma successivo descrive i sollevamenti.

::: lemma lem:rotn-lift (Sollevamenti degli omeomorfismi della circonferenza)
1. Sia $F$ un sollevamento di un omeomorfismo $f$ della circonferenza. Allora $F$ è un omeomorfismo crescente di $\mathbb{R}$ con $F(x + 1) = F(x) + 1$. Per tutti gli interi $n$ e $m$, l'applicazione $F^n$ è un sollevamento di $f^n$ e $F^n(x + m) = F^n(x) + m$.
2. Viceversa, sia $F \colon \mathbb{R} \to \mathbb{R}$ continua e crescente, con $F(x + 1) = F(x) + 1$. Allora $F$ è il sollevamento di un omeomorfismo della circonferenza.
:::

::: proof
1. L'equazione $F(x + 1) = F(x) + 1$ è l'@eq:orb-degree con $d = 1$. Se $F(x) = F(y)$, allora $f(\pi(x)) = f(\pi(y))$, quindi $\pi(x) = \pi(y)$, e $y = x + k$ per un intero $k$. Allora $F(y) = F(x) + k$, quindi $k = 0$. Un'applicazione continua di $\mathbb{R}$ iniettiva è strettamente monotona, per il teorema dei valori intermedi (@thm:intermediate-value). Poiché $F(x + 1) > F(x)$, l'applicazione $F$ cresce. Tende a $\pm\infty$ per $x \to \pm\infty$, quindi è suriettiva, e la sua inversa è continua perché è monotona e suriettiva. Da $f \circ \pi \circ F^{-1} = \pi \circ F \circ F^{-1} = \pi$ si ricava $\pi \circ F^{-1} = f^{-1} \circ \pi$, quindi $F^{-1}$ è un sollevamento di $f^{-1}$. Una composizione di sollevamenti è un sollevamento della composizione, e questo dà le affermazioni su $F^n$ per induzione.
2. Poni $f(\pi(x)) = \pi(F(x))$. Questa definizione è ben posta, poiché $F(x + k) = F(x) + k$ per ogni intero $k$. È continua, perché $\pi$ è continua e aperta. L'applicazione $F^{-1}$ ha le stesse proprietà di $F$ e definisce l'inversa di $f$ nello stesso modo. Quindi $f$ è un omeomorfismo con sollevamento $F$, e il suo grado è $1$.
:::

I sollevamenti di $f$ sono $F + k$ con $k \in \mathbb{Z}$. Per un sollevamento $F$ e ogni $n \ge 1$, la funzione $F^n(x) - x$ ha periodo $1$, poiché $F^n(x + 1) - (x + 1) = F^n(x) - x$. Dice quanto lontano arriva il punto $x$ in $n$ passi, misurato sulla retta, e si chiama *spostamento* di $F^n$.

La @fig:rotn-lift mostra il sollevamento $F(x) = x + 0.2 + 0.1 \sin 2\pi x$. Il suo grafico è quello di $x + 0.2$ con un'ondulazione periodica. Lo spostamento $F(x) - x$ assume valori in $[0.1, 0.3]$, quindi l'applicazione porta ogni punto in avanti, di almeno $0.1$ e al più $0.3$ di giro.

::: figure fig:rotn-lift {fig=n10-rotn-lift panels=2 width=1.0}
Un omeomorfismo della circonferenza e il suo sollevamento. (a) Il sollevamento $F(x) = x + 0.2 + 0.1 \sin 2\pi x$ su $[0, 2]$ con la retta $y = x$ tratteggiata. È crescente, poiché $F'(x) \ge 1 - 0.2\pi = 0.37$, e $F(x + 1) = F(x) + 1$. (b) L'applicazione $f$ sulla circonferenza, disegnata come $F(x) \bmod 1$ su $[0, 1)$, con un salto dove $F$ attraversa $1$, in $x = 0.8720$.
:::

Ogni rotazione $R_\alpha$, con sollevamento $x + \alpha$, è un omeomorfismo della circonferenza. Lo è anche l'applicazione con sollevamento $x + a + b \sin 2\pi x$ quando $2\pi |b| \le 1$. La sua derivata $1 + 2\pi b \cos 2\pi x$ è $\ge 0$ e si annulla al più in un punto per ogni intervallo di lunghezza $1$, quindi il sollevamento cresce. Un omeomorfismo della circonferenza derivabile, con inversa derivabile, è un *diffeomorfismo della circonferenza*. Il suo sollevamento soddisfa $F' > 0$ ovunque.

## La famiglia di Arnold

Un oscillatore, come una cellula cardiaca, un orologio a pendolo o una lucciola, percorre il suo ciclo al suo ritmo. Sia $x \in \mathbb{S}$ la sua fase, cioè la frazione di ciclo completata. Colpisci l'oscillatore a intervalli regolari. Tra due colpi la fase avanza di una quantità fissa $\omega$, e ogni colpo sposta la fase di una quantità che dipende dalla fase nel momento in cui il colpo arriva. La fase nei momenti dei colpi segue allora un'applicazione della circonferenza. La scelta più semplice per lo spostamento è un multiplo di $\sin 2\pi x$.

::: definition def:rotn-arnold-family (Famiglia di Arnold)
Per $\omega \in \mathbb{R}$ e $0 \le K \le 1$, poni
$$ F_{\omega, K}(x) = x + \omega + \frac{K}{2\pi} \sin 2\pi x . $$ {#eq:rotn-arnold}
Le applicazioni della circonferenza $f_{\omega, K}$ con questi sollevamenti formano la **famiglia di Arnold**.
:::

La derivata $F_{\omega, K}'(x) = 1 + K \cos 2\pi x$ è almeno $1 - K \ge 0$. Si annulla solo nei punti $x \equiv \frac12$, e solo quando $K = 1$. Quindi $F_{\omega, K}$ è crescente e, per il @lem:rotn-lift, ogni $f_{\omega, K}$ è un omeomorfismo della circonferenza. Per $K < 1$ la derivata è positiva e $f_{\omega, K}$ è un diffeomorfismo. Per $K = 1$ l'inversa non è derivabile nell'immagine di $\frac12$, dove ha pendenza infinita, e $f_{\omega, 1}$ è un omeomorfismo, non un diffeomorfismo. Per $K > 1$ il sollevamento decresce vicino a $\frac12$, e l'applicazione non è più iniettiva. Il numero $\omega$ conta solo modulo $1$: $f_{\omega + 1, K} = f_{\omega, K}$, mentre il sollevamento cresce di $1$. Per $K = 0$ la famiglia è quella delle rotazioni.

Quanti cicli completa in media l'oscillatore per ogni colpo? Senza colpi la risposta è $\omega$. Con i colpi è il numero di rotazione della @sec:rotn-rotation-number. La @sec:rotn-staircase mostra che è un numero razionale su intervalli interi di $\omega$: l'oscillatore si sincronizza con il ritmo dei colpi.

## L'angolo di Prüfer come applicazione della circonferenza

Gli omeomorfismi della circonferenza vengono anche dalle equazioni differenziali. Siano $p > 0$ e $Q$ funzioni continue di periodo $T > 0$, e considera l'angolo di Prüfer di una soluzione di $(p y')' + Q y = 0$, come nella @def:strm-pruefer. Questo angolo risolve l'equazione
$$ \theta' = \frac{\cos^2 \theta}{p(t)} + Q(t) \sin^2 \theta $$
dell'@eq:strm-pruefer, il cui secondo membro ha periodo $\pi$ in $\theta$ e periodo $T$ in $t$. Sia $\Theta(s)$ il valore in $t = T$ della soluzione con $\theta(0) = s$, e poni $F(x) = \Theta(\pi x)/\pi$.

L'applicazione $F$ è continua, poiché le soluzioni dipendono in modo continuo dai valori iniziali. È crescente: due soluzioni non possono incontrarsi, per unicità, quindi conservano il loro ordine, come nel @lem:strm-angle-comparison. La funzione $\theta + \pi$ risolve l'equazione ogni volta che la risolve $\theta$, quindi $\Theta(s + \pi) = \Theta(s) + \pi$, e $F(x + 1) = F(x) + 1$. Per il @lem:rotn-lift, $F$ è il sollevamento di un omeomorfismo della circonferenza, l'*applicazione di Prüfer* dell'equazione. Poiché i coefficienti hanno periodo $T$, l'iterata $F^n$ manda $\theta(0)/\pi$ in $\theta(nT)/\pi$. Per N4, la soluzione $y$ si annulla se e solo se $\theta$ attraversa un multiplo di $\pi$, e l'angolo attraversa ciascuno di questi valori verso l'alto e una sola volta. Quindi il numero di zeri di $y$ in $(0, nT]$ differisce da $(\theta(nT) - \theta(0))/\pi = F^n(x) - x$ al più di $1$. L'applicazione di Prüfer conta le oscillazioni delle soluzioni, e l'@exr:rotn-pruefer-zeros ne ricava un numero medio di zeri per periodo.

::: check chk:rotn-homeomorphisms
1. Quali tra i sollevamenti $x + \frac12 \sin 2\pi x$, $x + \frac{1}{2\pi} \cos 2\pi x$ e $2x$ sono sollevamenti di omeomorfismi della circonferenza?
2. Sia $F$ un sollevamento di un omeomorfismo della circonferenza con $F(0) = 0.3$. Quanto valgono $F(2)$ e $F^{-1}(1.3)$?
3. Per quali $\omega$ l'applicazione $f_{\omega, 1}$ della famiglia di Arnold manda $0$ in $0$?
:::
