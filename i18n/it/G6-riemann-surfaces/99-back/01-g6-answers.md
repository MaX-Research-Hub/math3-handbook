---
title: Risposte alla verifica
source: content/G6-riemann-surfaces/99-back/01-g6-answers.md
source_hash: "8f150e74"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:g6-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di N5, G4 o G5 che spiega quell'argomento. Se hai sbagliato una domanda, leggi quella sezione e poi riprova la domanda.

1. Poiché $z^2 + 1 = (z - i)(z + i)$, il polo in $i$ è semplice e il residuo è il valore di $1/(z + i)$ in $i$. È $1/(2i) = -i/2$. (N5, Sezione 6.1.)
2. Sulla circonferenza $|z| = 1$ si ha $|3z| = 3$ e $|z^5 + 1| \leq 2 < 3$. Per il teorema di Rouché, $z^5 + 3z + 1$ ha nel disco tanti zeri quanti ne ha $3z$, contati con la loro molteplicità. Quindi lì ha esattamente uno zero. (N5, Sezione 7.3.)
3. Per $0 < |z| < 1$ la serie geometrica dà $1/(z - 1) = -(1 + z + z^2 + \cdots)$. Quindi $1/(z(z - 1)) = -1/z - 1 - z - z^2 - \cdots$. Il coefficiente di $1/z$ è $-1$, ed è questo il residuo in 0. (N5, Sezioni 5.1 e 5.2.)
4. L'applicazione è $f(z) = (1 + iz)/(1 - iz)$. Infatti $f(0) = 1$, $f(1) = (1 + i)/(1 - i) = (1 + i)^2/2 = i$, e $f(z) \to i/(-i) = -1$ per $z \to \infty$. Una trasformazione di Möbius è determinata dalle immagini di tre punti, quindi è l'unica. Per $x$ reale i numeri $1 + ix$ e $1 - ix$ hanno lo stesso modulo, quindi $f$ manda la retta reale nella circonferenza unitaria. Una trasformazione di Möbius manda circonferenze e rette in circonferenze e rette, quindi l'immagine della retta reale con $\infty$ è tutta la circonferenza unitaria. (N5, Sezioni 9.2 e 9.3.)
5. $u_{xx} + u_{yy} = 2 - 2 = 0$, quindi $u$ è armonica. Una coniugata $v$ soddisfa $v_y = u_x = 2x$ e $v_x = -u_y = 2y$, quindi $v = 2xy$, a meno di una costante. Allora $u + iv = (x + iy)^2 = z^2$. (N5, Sezione 8.1.)
6. In un parallelogramma dei periodi $\wp$ ha un polo, di ordine 2, nel punto di $\Lambda$. Una funzione ellittica ha tanti zeri quanti poli, contati con la loro molteplicità, quindi $\wp$ ha due zeri. La derivata $\wp'$ è dispari e ha periodo $\Lambda$, quindi $\wp'(\omega/2) = -\wp'(-\omega/2) = -\wp'(\omega/2)$ per ogni periodo $\omega$. Quindi $\wp'$ si annulla nei tre semiperiodi $\omega_1/2$, $\omega_2/2$ e $(\omega_1 + \omega_2)/2$. Ha un polo di ordine 3, quindi ha tre zeri, e questi sono tutti, ognuno semplice. (N5, Sezioni 13.2, 13.3 e 13.4.)
7. L'applicazione di transizione è $u \mapsto u/\|u\|^2$ su $\mathbb{R}^2$ privato dell'origine, l'inversione rispetto alla circonferenza unitaria. Nella coordinata complessa è $u \mapsto u/|u|^2 = 1/\bar{u}$. Non è olomorfa: il suo determinante jacobiano è $-1/\|u\|^4 < 0$, quindi inverte l'orientamento. Se sostituisci $\varphi_S$ con la sua complessa coniugata, l'applicazione di transizione diventa $u \mapsto 1/u$, che è olomorfa. Il Capitolo 1 costruisce le carte di $\mathbb{P}^1$ in questo modo. (G4, Sezione 1.3.)
8. $d(x \, dy - y \, dx) = dx \wedge dy - dy \wedge dx = 2 \, dx \wedge dy$. (G4, Sezione 8.4.)
9. Poni $x = \cos t$ e $y = \sin t$ per $0 \leq t \leq 2\pi$. Allora $x^2 + y^2 = 1$ e $x \, dy - y \, dx = (\cos^2 t + \sin^2 t) \, dt = dt$. Quindi l'integrale vale $2\pi$. (G4, Sezioni 8.6 e 9.4.)
10. La forma $\omega$ è la forma angolare $d\theta$. Un calcolo dà $d\omega = 0$, quindi $\omega$ è chiusa. Non è esatta su $\mathbb{R}^2$ privato dell'origine. Se fosse $\omega = df$, l'integrale di $\omega$ su ogni curva chiusa sarebbe 0, per il teorema fondamentale degli integrali di linea, ma la Domanda 9 dà $2\pi$. (G4, Sezione 8.6.)
11. $H^0(T^2) = \mathbb{R}$, poiché $T^2$ è connesso. $H^1(T^2) = \mathbb{R}^2$, con base data dalle forme chiuse $d\theta_1$ e $d\theta_2$, le forme angolari dei due fattori. $H^2(T^2) = \mathbb{R}$, con base data da $d\theta_1 \wedge d\theta_2$. (G4, Sezione 10.4.)
12. $\pi_1(T^2) \cong \mathbb{Z}^2$, il prodotto di due copie di $\pi_1(S^1) \cong \mathbb{Z}$. Ogni punto di $T^2$ ha un intorno, l'immagine di un quadrato aperto di lato 1, la cui controimmagine è l'unione dei traslati disgiunti del quadrato per $\mathbb{Z}^2$. L'applicazione manda ogni traslato omeomorficamente sull'intorno, quindi è un rivestimento. Il piano è semplicemente connesso, quindi è il rivestimento universale. Il suo gruppo delle trasformazioni di rivestimento è $\mathbb{Z}^2$, che agisce con le traslazioni $(s, t) \mapsto (s + m, t + n)$. (G5, Sezioni 2.5, 4.1, 4.4 e 4.5.)
13. La superficie $M_3$ è il $12$-gono con la parola $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1} a_3 b_3 a_3^{-1} b_3^{-1}$. Ha un vertice, 6 lati e una faccia, quindi $\chi = 1 - 6 + 1 = -4$. In generale $\chi(M_g) = 2 - 2g$. (G5, Sezioni 5.5 e 8.5.)
14. Ogni $w \neq 0$ ha le tre radici cubiche $z$, $\zeta z$ e $\zeta^2 z$, con $\zeta = e^{2\pi i/3}$, quindi il rivestimento ha 3 fogli. Il gruppo delle trasformazioni di rivestimento è ciclico di ordine 3, generato da $z \mapsto \zeta z$. Agisce transitivamente su ogni fibra, quindi il rivestimento è normale. (G5, Sezioni 4.1 e 4.4.)
15. I lacci $a$ e $b$ si incontrano una volta, e $a \cdot b = 1$ per l'orientamento del piano. La forma è alternata, quindi $b \cdot a = -1$ e $a \cdot a = b \cdot b = 0$. La matrice della forma di intersezione nella base $a$, $b$ ha righe $(0, 1)$ e $(-1, 0)$. (G5, Sezione 11.6.)
