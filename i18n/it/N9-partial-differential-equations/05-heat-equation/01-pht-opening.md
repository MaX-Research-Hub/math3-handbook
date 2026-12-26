---
title: Una goccia d'inchiostro
source: content/N9-partial-differential-equations/05-heat-equation/01-pht-opening.md
source_hash: "0f3f4fa9"
translator: agent
reviewed_by: ""
---

## Dilatazione

Sia $u(x, t)$ la densità dell'inchiostro, o la temperatura di un corpo, per cui
$$ u_t = \Delta u . $$ {#eq:pht-heat}
Sia $u$ una soluzione, sia $\lambda > 0$ e poni $v(x, t) = u(\lambda x, \lambda^2 t)$. Allora $v_t = \lambda^2 u_t$ e $\Delta v = \lambda^2 \Delta u$ nel punto $(\lambda x, \lambda^2 t)$, quindi anche $v$ è una soluzione. Il numero $\frac{|x|^2}{t}$ non cambia, e ci aspettiamo che la risposta dipenda da questo numero.

La quantità totale di inchiostro resta la stessa, per esempio $\int u(x, t) \, dx = 1$. La funzione $u(\lambda x, \lambda^2 t)$ ha integrale $\lambda^{-n}$, quindi $\lambda^n u(\lambda x, \lambda^2 t)$ è di nuovo una soluzione con quantità totale $1$ che parte da una goccia in $0$. Se la goccia ha un solo futuro possibile, allora
$$ \lambda^n u(\lambda x, \lambda^2 t) = u(x, t) \qquad \text{per ogni } \lambda > 0 . $$ {#eq:pht-scaling}
Poni $\lambda = t^{-1/2}$. Allora $u(x, t) = t^{-n/2} \, u\big( t^{-1/2} x, 1 \big)$.

::: definition def:pht-similarity (Soluzione di similitudine)
Una **soluzione di similitudine** dell'equazione del calore è una soluzione della forma
$$ u(x, t) = t^{-\alpha} \, v\Big( \frac{x}{\sqrt t} \Big) , \qquad t > 0 , $$ {#eq:pht-similarity}
con un numero $\alpha$ e una funzione $v$ su $\mathbb{R}^n$, il profilo.
:::

::: lean def:pht-similarity
:::

A ogni istante il suo grafico è la stessa curva, a meno di una dilatazione dei due assi. Poni $\alpha = \frac n2$ e cerca un profilo che dipenda solo dalla distanza, $v(y) = w(|y|)$. Con $r = \frac{|x|}{\sqrt t}$ si ottiene
$$ u_t = -t^{-n/2 - 1} \Big( \frac n2 w + \frac r2 w' \Big) , \qquad \Delta u = t^{-n/2 - 1} \Big( w'' + \frac{n-1}{r} w' \Big) , $$
dove la seconda formula viene dalla regola della catena, usata due volte per $r = |x| t^{-1/2}$ (lo stesso calcolo dà l'@eq:plp-radial-laplacian). Quindi $u$ risolve l'@eq:pht-heat per $x \ne 0$ se e solo se $w'' + \frac{n-1}{r} w' + \frac r2 w' + \frac n2 w = 0$. Moltiplica per $r^{n-1}$ e il primo membro è una derivata:
$$ \Big( r^{n-1} w' + \tfrac12 r^n w \Big)' = 0 . $$ {#eq:pht-profile}
La funzione tra parentesi è costante. Se $w$ e $w'$ restano limitate per $r \to 0$ e $n \ge 2$, la costante è $0$. Per $n = 1$ la costante è $w'(0)$, che è $0$ per un profilo liscio e pari. Quindi $w' = -\frac r2 w$, e $w(r) = b \, e^{-r^2/4}$. La quantità totale $1$ determina il numero $b$, poiché $\int_{\mathbb{R}^n} e^{-|y|^2/4} \, dy = (4\pi)^{n/2}$ per la @prop:cvar-gaussian e la sostituzione $y = 2z$.

## Il nucleo del calore

Il [[heat-kernel|nucleo del calore]] su $\mathbb{R}^n$ è la funzione
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pht-kernel}
N8 lo trova con la trasformata di Fourier (@def:fpde-heat-kernel) e contiene il suo analogo sulla circonferenza (@def:fwrk-heat-kernel). La @fig:pht-scaling mostra come le curve della @fig:pht-opening si riducono a un'unica curva.

::: figure fig:pht-scaling {fig=n9-pht-scaling width=0.95}
(a) Il nucleo $K_t(x)$ per $n = 1$ e $t = \frac14, 1, 4$. (b) Le stesse tre curve con $\sqrt t \, K_t(x)$ disegnate in funzione di $\frac{x}{\sqrt t}$. Sono un'unica curva, il profilo $(4\pi)^{-1/2} e^{-y^2/4}$. I segni indicano i valori delle tre curve.
:::

::: proposition prop:pht-kernel (Il nucleo del calore)
1. $K_t(x)$ è positivo e ha derivate parziali continue di ogni ordine su $\mathbb{R}^n \times (0, \infty)$. Lì risolve $u_t = \Delta u$.
2. $\int_{\mathbb{R}^n} K_t(x) \, dx = 1$ e $\int_{\mathbb{R}^n} |x|^2 K_t(x) \, dx = 2nt$ per ogni $t > 0$.
3. Per ogni $\delta > 0$, $\int_{|x| > \delta} K_t(x) \, dx \to 0$ per $t \to 0$.
4. $K_s * K_t = K_{s+t}$ per $s, t > 0$.
:::

::: proof
Parte 1. La formula mostra che $K_t(x)$ è positivo e liscio. Il calcolo sopra dà l'equazione per $x \ne 0$. Entrambi i membri sono continui, quindi vale anche in $x = 0$.

Parte 2. La sostituzione $x = \sqrt{4t} \, z$ dà $\int K_t \, dx = \pi^{-n/2} \int e^{-|z|^2} \, dz = 1$ per la @prop:cvar-gaussian. Allo stesso modo $\int |x|^2 K_t \, dx = 4t \, \pi^{-n/2} \int |z|^2 e^{-|z|^2} \, dz$. Per il teorema di Fubini (@thm:fub-fubini) l'ultimo integrale è $n \pi^{(n-1)/2} \int_{\mathbb{R}} z^2 e^{-z^2} \, dz$. Un'integrazione per parti dà $\int_{\mathbb{R}} z^2 e^{-z^2} \, dz = \frac12 \int_{\mathbb{R}} e^{-z^2} \, dz = \frac12 \sqrt\pi$. Quindi il risultato è $4t \cdot \frac n2 = 2nt$.

Parte 3. Su $|x| > \delta$ vale $1 \le \frac{|x|^2}{\delta^2}$, quindi l'integrale è al più $\frac{2nt}{\delta^2}$ per la parte 2.

Parte 4. Per il @thm:ftr-gaussian e la regola di cambio di scala (@prop:ftr-rules), la trasformata di Fourier di $K_t$ è $e^{-4\pi^2 t |\xi|^2}$. La trasformata di Fourier trasforma le convoluzioni in prodotti (@thm:ftr-convolution), quindi entrambi i membri hanno trasformata $e^{-4\pi^2 (s + t) |\xi|^2}$. Per il @cor:ftr-injective sono uguali quasi ovunque, ed entrambi sono continui. L'@exr:pht-semigroup dà una dimostrazione senza trasformata.
:::

::: lean prop:pht-kernel
:::

Per la parte 4, una goccia che si diffonde per il tempo $s$ e poi per il tempo $t$ si è diffusa per il tempo $s + t$. Per la parte 3, quasi tutto l'inchiostro è vicino a $0$ per tempi piccoli. Quindi $K_t$ è la soluzione di similitudine della goccia.

::: example ex:pht-ink (Quanto lontano è l'inchiostro?)
Per la parte 2 la media del quadrato della distanza dal punto di partenza è $2nt$, oppure $2nkt$ con diffusività $k$. Per molecole piccole in acqua, $k$ è circa $10^{-9} \, \mathrm{m^2/s}$. In un tubo sottile, con $n = 1$, la radice della media quadratica dopo un giorno è $\sqrt{2 \cdot 10^{-9} \cdot 86400} \, \mathrm{m} = 0.0131 \, \mathrm{m}$. Dopo $100$ giorni è $13$ centimetri. Su una distanza di $10^{-5} \, \mathrm{m}$, la dimensione di una cellula, la diffusione impiega circa $0.05 \, \mathrm{s}$. In una tazza l'inchiostro si diffonde molto più in fretta, perché l'acqua si muove.

Metà dell'inchiostro nel tubo si trova entro $|x| \le 0.954 \sqrt{kt}$, e il $90$ per cento entro $|x| \le 2.326 \sqrt{kt}$. Per $kt = 1$ questi sono i numeri $r$ con $\int_{-r}^r K_1 \, dx = 0.5$ e $0.9$.
:::

L'inchiostro non ha un fronte netto. La distanza $\sqrt{2kt}$ cresce con velocità $\sqrt{k/(2t)}$, che è grande all'inizio e tende a $0$. Per l'equazione di trasporto del Capitolo 2 la velocità è costante.

::: check chk:pht-opening
1. Dopo un'ora metà dell'inchiostro si trova a più di un centimetro dal punto di partenza. Dopo quanto tempo metà si trova a più di tre centimetri?
2. Dimostra che $u(x, t) = x$ e $u(x, t) = x^2 + 2t$ sono soluzioni per $n = 1$. Per quali $\alpha$ nell'@eq:pht-similarity sono soluzioni di similitudine?
3. Calcola $K_t(0)$ per $n = 1$ e $t = 1$. Per quale fattore si divide quando $t$ diventa $100$ volte più grande?
:::
