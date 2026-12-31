---
title: Un grado di libertà
source: content/C8-classical-mechanics/01-newton-two-body/03-nwtn-one-degree.md
source_hash: "be147ab2"
translator: agent
reviewed_by: ""
---

Un punto su una retta soggetto a una forza che dipende solo dalla sua posizione è il sistema conservativo più semplice. N4, Capitolo 11 ne ha tracciato il ritratto di fase. Qui aggiungiamo la massa e calcoliamo il periodo del pendolo [@arnold1989, §4]. Un campo centrale si riduce a questo problema nella @sec:nwtn-central.

## Il periodo

Sia $U$ di classe $C^2$ su un intervallo aperto e sia un punto di massa $m > 0$ che si muove secondo
$$ m x'' = -U'(x) . $$ {#eq:nwtn-one-degree}
Questo è il [[conservative-system|sistema conservativo]] della @def:phpl-conservative con potenziale $V = U/m$. Quindi l'energia $E = \frac12 m x'^2 + U(x)$ è costante e il moto rimane dove $U(x) \le E$.

::: proposition prop:nwtn-period (Il periodo di un'orbita chiusa)
Siano $a < b$ con $U(a) = U(b) = E$, $U(x) < E$ per $a < x < b$ e $U'(a) < 0 < U'(b)$. Allora il moto dell'@eq:nwtn-one-degree con energia $E$ tra $a$ e $b$ è periodico, con periodo
$$ T = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$ {#eq:nwtn-period}
:::

::: proof
Con $V = U/m$ ed $e = E/m$ valgono le ipotesi della @prop:phpl-period. Quindi il moto è periodico con periodo
$$ T = 2 \int_a^b \frac{dx}{\sqrt{2(e - V(x))}} = 2 \int_a^b \frac{\sqrt{m} \, dx}{\sqrt{2(E - U(x))}} = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$
:::

::: lean prop:nwtn-period
:::

## Il pendolo

Un pendolo di lunghezza $\ell$ nella gravità $g$ forma l'angolo $q$ con la posizione più bassa, e $q'' = -(g/\ell) \sin q$. Una scelta dell'unità di tempo rende $g/\ell = 1$:
$$ q'' = -\sin q , \qquad H(q, p) = \frac12 p^2 - \cos q , \qquad p = q' . $$ {#eq:nwtn-pendulum}
La @fig:nwtn-pendulum-phase mostra le curve di livello di $H$. Il livello $H = -\cos A$ con $0 < A < \pi$ è l'oscillazione di ampiezza $A$. Il livello $H = 1$ è la separatrice che passa per le posizioni verticali $\pm\pi$. Al di sopra di essa il pendolo compie giri completi.

::: figure fig:nwtn-pendulum-phase {fig=c8-nwtn-pendulum-phase width=1.0}
Il ritratto di fase del pendolo. Le oscillazioni con ampiezze $0.8$, $1.6$ e $2.4$ circondano l'origine. La separatrice $H = 1$ (in colore) unisce i punti di sella in $\pm\pi$, e le rotazioni con $H = 1.5$ e $2.4$ stanno sopra e sotto di essa. Lungo il calcolo di Runge-Kutta di ogni orbita, $H$ resta costante a meno di $10^{-8}$.
:::

L'equazione lineare $q'' = -q$ ha periodo $2\pi = 6.283185$ per ogni ampiezza. Il pendolo è più lento. Sia
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad 0 \le k < 1 , $$ {#eq:nwtn-k}
l'integrale ellittico completo di prima specie.

::: proposition prop:nwtn-pendulum-period (Il periodo del pendolo)
L'oscillazione dell'@eq:nwtn-pendulum con ampiezza $0 < A < \pi$ ha periodo $T(A) = 4 K(\sin(A/2))$. In particolare $T(0.1) = 6.287115$, $T(1) = 6.699976$ e $T(\pi/2) = 7.416299$.
:::

::: proof
L'oscillazione ha $E = -\cos A$, si inverte in $\pm A$, e $U'(\pm A) = \pm\sin A \ne 0$. Per la @prop:nwtn-period con $m = 1$ e per la simmetria di $U$,
$$ T(A) = 2\sqrt{2} \int_0^A \frac{dq}{\sqrt{\cos q - \cos A}} . $$
Sia $k = \sin(A/2)$. Allora $\cos q - \cos A = 2(k^2 - \sin^2(q/2))$. Sostituisci $\sin(q/2) = k \sin\varphi$ con $0 \le \varphi \le \pi/2$. Allora $\cos q - \cos A = 2k^2 \cos^2\varphi$ e $\frac12 \cos(q/2) \, dq = k \cos\varphi \, d\varphi$, con $\cos(q/2) = \sqrt{1 - k^2 \sin^2 \varphi}$. Quindi la funzione integranda diventa $\sqrt2 \, d\varphi / \sqrt{1 - k^2\sin^2\varphi}$ e $T(A) = 4K(k)$. I numeri vengono dal capoverso successivo.
:::

::: lean prop:nwtn-pendulum-period
:::

Questa è l'@eq:phpl-pendulum-period di N4. I numeri provengono dalla formula dei trapezi applicata all'@eq:nwtn-k con $400$ passi uguali, e $200$ passi danno le stesse cifre stampate. Un metodo più veloce usa la media aritmetico-geometrica $M$: $K(\sin(A/2)) = \pi / (2 M(1, \cos(A/2)))$. Questo è un teorema di Gauss, e un test del pacchetto Go confronta tutti e due i metodi. Per ogni ampiezza fino a $3$, cinque passi delle medie forniscono la piena precisione doppia. La funzione Go `PendulumPeriod` calcola $T$ in questo modo.

::: example ex:nwtn-pendulum-periods (Tre ampiezze)
Per $A = 0.1$, $K = 1.571779$ e $T = 6.287115$, solo lo $0.06$ percento sopra $2\pi$. Per $A = 1$, $K = 1.674994$ e $T = 6.699976$, il $6.6$ percento sopra. Per $A = \pi/2$, $k = 1/\sqrt2$, $K = 1.854075$ e $T = 7.416299$, il $18$ percento sopra. La @fig:nwtn-period mostra $T(A)$. Per $A = 3$ vale $16.155539$, e $T \to \infty$ per $A \to \pi$.
:::

::: figure fig:nwtn-period {fig=c8-nwtn-period width=0.85}
Il periodo $T(A) = 4K(\sin(A/2))$ del pendolo in funzione dell'ampiezza. Parte da $2\pi$ (tratteggiata) e cresce senza limite per $A \to \pi$. I punti indicano $A = 0.1$, $1$ e $\pi/2$. Il programma verifica $T$ mediante una quadratura e mediante il metodo di Runge-Kutta.
:::

::: pitfall pit:nwtn-small-angle (La legge delle piccole oscillazioni ha dei limiti)
La legge $T = 2\pi$ appartiene a $q'' = -q$, non al pendolo. Per $A$ piccolo, $T(A) \approx 2\pi(1 + A^2/16)$, il che dà $6.287112$ per $A = 0.1$. Un orologio la cui ampiezza cresce da $0.1$ a $0.2$ perde circa lo $0.19$ percento, cioè $2.7$ minuti al giorno.
:::

::: check chk:nwtn-one-degree
1. Un punto di massa 2 si muove in $U(x) = x^2$. Calcola il suo periodo mediante l'@eq:nwtn-period.
2. Una massa unitaria si muove in $U(x) = x^4/4$ con $E = 1/4$. Dove si inverte il moto? Scrivi il suo periodo come integrale su $[0, 1]$.
3. Che cosa succede a $K(k)$ per $k \to 1$? Che cosa dice questo sul moto sulla separatrice?
:::
