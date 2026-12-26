---
title: Il caos nei sistemi conservativi
source: content/N10-dynamical-systems/12-area-preserving/07-apm-chaos.md
source_hash: "4b07eff7"
translator: agent
reviewed_by: ""
---

Il pendolo forzato $\theta'' + \sin\theta = 0.2\cos t$ della @fig:stm-homoclinic ha hamiltoniana $H = \frac12 v^2 - \cos\theta - 0.2\,\theta\cos t$, con $v = \theta'$, di periodo $2\pi$ in $t$. Per la @sec:apm-liouville la sua applicazione di Poincaré conserva l'area. La sua sella vicino a $(\pi, 0)$ ha moltiplicatori circa $531$ e $1/531$, il cui prodotto è $1$, come vuole il @thm:apm-eigenvalues. Le curve stabile e instabile della sella si incontrano in modo trasversale (@thm:stm-melnikov) e il teorema di Smale-Birkhoff (@thm:hors-smale-birkhoff) dà un ferro di cavallo vicino a ogni punto omoclinico. Nella @fig:stm-tangle i archi tra intersezioni consecutive si allungano e si piegano e, poiché l'applicazione conserva l'area, ogni lobo ha la stessa area della sua immagine.

Così un'applicazione che conserva l'area può avere i due tipi di orbita uno accanto all'altro. Vicino a un punto ellittico stabile, le curve invarianti racchiudono isole di moto regolare. Attorno alle isole, gli intrecci omoclinici delle orbite iperboliche riempiono un mare caotico, in cui le orbite vagano e quelle vicine si separano in modo esponenziale. La @fig:apm-standard mostra questa convivenza per l'applicazione standard: per $K = 0.5$ il cilindro è in gran parte regolare, per $K = 0.97$ isole e mare se lo dividono, e per $K = 2$ il mare ne copre più della metà.

## Il sistema di Hénon-Heiles

Hénon e Heiles studiarono il moto di una stella nel piano di una galassia con l'hamiltoniana [@henon1964]
$$ H = \tfrac12 (p_x^2 + p_y^2) + \tfrac12 (x^2 + y^2) + x^2 y - \tfrac13 y^3 . $$ {#eq:apm-henon-heiles}
Si chiedevano se ci fosse un secondo integrale primo, oltre a $H$, come avviene per gli due oscillatori dell'@ex:apm-oscillators. Sul livello $H = E$ il piano $x = 0$ con $p_x > 0$ è una sezione, e lì $p_x$ è determinato da $y$ e $p_y$. Per il @thm:apm-poincare-section la sua applicazione di Poincaré conserva l'area $dy \, dp_y$. Con un secondo integrale ogni orbita starebbe su una curva. Per $E$ piccolo trovarono curve dappertutto. Per $E = 1/8$, la @fig:apm-henon-heiles mostra curve intorno alle isole e un mare riempito dalle orbite caotiche. La figura è un forte indizio che un secondo integrale non esiste.

::: figure fig:apm-henon-heiles {fig=n10-apm-henon-heiles panels=1 width=1.0}
La sezione $x = 0$, $p_x > 0$ del sistema di Hénon-Heiles all'energia $1/8$, nelle coordinate $(y, p_y)$. Sono $29$ orbite, ognuna con $1500$ intersezioni, calcolate con il metodo di Runge-Kutta con passo $0.04$; l'energia cambia meno di $10^{-5}$. Scure: le $19$ orbite regolari, su curve invarianti attorno alle isole. Chiare: le $10$ orbite caotiche, che coprono più di $0.45$ delle celle interne alla curva di bordo.
:::

L'applicazione di Hénon della @def:hors-henon-map ha determinante $-b$ e conserva l'area quando $b = -1$. È allora un'applicazione quadratica del piano che conserva l'area, un modello di un'applicazione di Poincaré come questa, e per valori adatti di $a$ mostra anche lei isole e mare.

## Diffusione di Arnold

Con due gradi di libertà il livello di energia ha dimensione $3$, e i tori invarianti del teorema KAM, le cui sezioni sono curve come quelle del @thm:apm-kam, hanno dimensione $2$. Dividono il livello, così un'orbita compresa tra due tori resta lì per sempre. Con $n \ge 3$ gradi di libertà il livello ha dimensione $2n - 1$ e i tori hanno dimensione $n$, troppo piccola per dividerlo. Arnold diede nel 1964 un esempio in cui le orbite vanno lentamente alla deriva attraverso i vuoti tra i tori: è la diffusione di Arnold [@meiss1992]. In questo quadro rientra la stabilità del sistema solare, argomento di C20, *Matematica della Terra e del cielo*.

::: check chk:apm-chaos
1. Perché un'applicazione di Poincaré di un sistema hamiltoniano con due gradi di libertà non può avere un punto fisso iperbolico con moltiplicatori $2$ e $3$?
2. Dimostra che l'applicazione di Hénon con $b = -1$ conserva area e orientamento.
3. Quali orbite della @fig:apm-billiard-phase sono caotiche?
:::
