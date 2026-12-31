---
title: Verifica intermedia
source: content/G4-manifolds/99-back/02-g4-milestone-check.md
source_hash: "d46538b9"
translator: agent
reviewed_by: ""
---

Questa verifica controlla il traguardo del libro: il teorema di Stokes per una varietà compatta orientata con bordo, $\int_M d\omega = \int_{\partial M} \omega$, e il suo primo uso, i gruppi di de Rham. Controlla anche gli strumenti che portano a quel traguardo, in 15 domande: quattro gruppi per le parti del libro e uno per il traguardo. Alla maggior parte delle persone servono circa due ore, con la matita in mano. Le risposte si trovano nella @sec:g4-milestone-answers, e ogni risposta indica le sezioni da rileggere.

## Varietà e applicazioni

1. Scrivi $[x : y : z]$ per i punti di $\mathbb{R}P^2$. Dai tre carte che coprono $\mathbb{R}P^2$, con i loro domini. Trova l'applicazione di transizione dalla carta su $\{x \ne 0\}$ alla carta su $\{y \ne 0\}$, il suo dominio e il suo determinante jacobiano. Perché l'atlante è liscio? Il determinante conserva lo stesso segno sull'intersezione?
2. Dimostra che $SO(3)$ è una sottovarietà compatta regolare dello spazio $M(3, \mathbb{R}) = \mathbb{R}^9$ delle matrici reali $3 \times 3$. Trova la sua dimensione e i suoi spazi tangenti in $I$ e in una rotazione $A$. Perché $SO(3)$ è aperto e chiuso in $O(3)$?
3. Usa una partizione dell'unità per dimostrare che ogni varietà liscia ha una metrica riemanniana. Lo stesso metodo, applicato ai campi vettoriali locali senza zeri, non funziona su $S^2$. Trova il passaggio che non funziona e di' quale teorema dimostra che non si può correggere.

## Campi e fibrati

4. Su $\mathbb{R}^2$ siano $X = -y \, \partial_x + x \, \partial_y$ e $Y = \partial_x$. Trova i flussi di $X$ e di $Y$, e calcola $[X, Y]$. I due flussi commutano? Verifica la tua risposta nell'origine, applicando il flusso di $Y$ per il tempo $1$ e il flusso di $X$ per il tempo $\pi/2$, nei due ordini.
5. Dimostra che il fibrato tangente di $S^3$ è banale. Quale teorema dice che $TS^2$ non è banale? Dimostra che la somma di $TS^2$ con un fibrato in rette banale è banale, e spiega perché questo non contraddice il teorema.
6. Siano $X$ il campo della domanda 4 e $Z = x \, \partial_x - y \, \partial_y$. Calcola le derivate di Lie lungo $X$ e lungo $Z$ della $1$-forma $dx$, della forma d'area $dx \wedge dy$ e della metrica $g = dx^2 + dy^2$. Quali dei due campi conservano l'area? Quali sono campi di Killing?

## Forme e integrazione

7. Su $\mathbb{R}^2 \setminus \{0\}$ sia $\omega = (x \, dy - y \, dx)/(x^2 + y^2)$. Dimostra che $d\omega = 0$. Trova il pullback di $\omega$ con le coordinate polari e con l'applicazione $F(x, y) = (x^2 - y^2, 2xy)$. Calcola $\int_C \omega$ lungo la circonferenza unitaria $C$, percorsa in senso antiorario, e concludi che $\omega$ non è esatta.
8. Quali di queste varietà sono orientabili: $\mathbb{R}P^2$, $\mathbb{R}P^3$, il nastro di Möbius aperto, $T^2$ e $SO(3)$? Dimostra la tua risposta per $\mathbb{R}P^2$ e $\mathbb{R}P^3$ con l'applicazione antipodale della sfera.
9. Trova $H^k(\mathbb{R}^3 \setminus \{0\})$ per ogni $k$. Dimostra che $\mathbb{R}^2 \setminus \{0\}$ e $\mathbb{R}^3 \setminus \{0\}$ non sono omotopicamente equivalenti. Dimostra che la $2$-forma $(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)/(x^2 + y^2 + z^2)^{3/2}$ su $\mathbb{R}^3 \setminus \{0\}$ è chiusa e non esatta.

## Integrabilità e simmetria

10. Per un numero reale $a$, siano $\theta = dz - a y \, dx - x \, dy$ e $D_a = \ker\theta$, un campo di piani su $\mathbb{R}^3$. Trova un riferimento di $D_a$ e la parentesi dei suoi due campi. Per quali valori di $a$ la distribuzione $D_a$ è integrabile? Verifica la tua risposta con $\theta \wedge d\theta$, e trova le foglie quando $D_a$ è integrabile.
11. Siano $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ e $K = \hat{\mathbf{n}}$. Calcola $\exp(\frac{2\pi}{3} K)$ con la formula di Rodrigues, e descrivi la rotazione che ottieni. Trova tutti i $B \in \mathfrak{so}(3)$ con lo stesso esponenziale.
12. Sia $\rho \colon S^3 \to SO(3)$, $\rho(q)(v) = q v \bar{q}$, il rivestimento doppio. Trova i due quaternioni unitari che $\rho$ manda nella rotazione della domanda 11. Il laccio $t \mapsto \exp(tK)$, $0 \le t \le 2\pi$, è chiuso in $SO(3)$. Sollevialo a $S^3$ partendo da $1$, e trova il punto finale. Quali sono i numeri di Betti di $SO(3)$?

## Il traguardo

13. Sia $\eta = z \, dx \wedge dy$ su $\mathbb{R}^3$. Calcola $\int_{S^2} \eta$, con l'orientamento esterno, usando i due emisferi come grafici, e poi di nuovo con il teorema di Stokes sulla palla unitaria chiusa. Poi sia $T$ il toro $\psi(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ con l'orientamento esterno. Calcola $\int_T \eta$ con $\psi$, e poi di nuovo con il teorema di Stokes sul toro pieno. La restrizione di $\eta$ a $T$ è esatta?
14. Siano $U$ e $V$ il toro $T^2$ privato rispettivamente della circonferenza $\varphi = 0$ e della circonferenza $\varphi = \pi$, negli angoli $(\theta, \varphi)$. Trova i gruppi di de Rham di $U$, $V$ e $U \cap V$. Usa la successione di Mayer-Vietoris di questo ricoprimento, con il rango di ogni applicazione, per calcolare $H^0(T^2)$, $H^1(T^2)$ e $H^2(T^2)$. Concludi che $T^2$ e $S^2$ non sono diffeomorfe, e nemmeno omotopicamente equivalenti.
15. Sia $F \colon S^2 \to S^2$ l'applicazione $F(z) = z^3 - 3z$ nella carta stereografica, con $F(\infty) = \infty$. Trova i punti critici di $F$, incluso il punto $\infty$, e i valori critici. Calcola $\deg F$ dalle controimmagini di $0$, e verificalo con le controimmagini di $1$. $F$ è omotopa in modo liscio all'identità, all'applicazione antipodale o a un'applicazione costante?

## Che cosa fare dopo

Se ne hai fatte bene 12 o più, comprese le domande 13, 14 e 15, hai raggiunto il traguardo e sei pronto per i volumi della @sec:g4-where-next. Se hai sbagliato una domanda, rileggi le sezioni indicate nella risposta e rifai la domanda. Se hai sbagliato due o più domande dello stesso gruppo, rileggi i capitoli di quella parte, con gli esercizi di livello 2.
