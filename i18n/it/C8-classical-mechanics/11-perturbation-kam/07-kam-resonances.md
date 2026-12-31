---
title: Risonanze e caos
source: content/C8-classical-mechanics/11-perturbation-kam/07-kam-resonances.md
source_hash: "c04605c1"
translator: agent
reviewed_by: ""
---

Il teorema KAM parla dei tori che sopravvivono. Qui consideriamo i punti in cui i tori si spezzano. Vicino a ogni risonanza il sistema si comporta come un pendolo, e il pendolo mostra quanto è grande il danno.

## La risonanza come pendolo

Sia $\langle z, \nu(I_*)\rangle = 0$ per un vettore $z \in \mathbb{Z}^n$, $z \ne 0$. Vicino a $I_*$ l'angolo $\psi = \langle z, \varphi\rangle$ è lento. Le altre combinazioni degli angoli sono rapide e, con la media, restano solo i termini di $H_1$ che dipendono da $\psi$. Tieni quello di maggiore ampiezza.

::: proposition prop:kam-resonance-pendulum (Vicino a una risonanza)
Sia $\langle z, \nu(I_*)\rangle = 0$, sia $c \ne 0$ e sia
$$ \bar H(\varphi, I) = H_0(I) + \varepsilon c\cos\langle z, \varphi\rangle , \qquad a = \Bigl\langle z, \frac{\partial^2H_0}{\partial I^2}(I_*)z\Bigr\rangle \ne 0 . $$ {#eq:kam-resonant}

1. La retta $I = I_* + Jz$ è invariante. Su di essa, $\psi = \langle z, \varphi\rangle$ e $J$ soddisfano le equazioni di Hamilton con la funzione
$$ \mathcal{K}(\psi, J) = H_0(I_* + Jz) + \varepsilon c\cos\psi = H_0(I_*) + \tfrac12aJ^2 + \varepsilon c\cos\psi + O(J^3) . $$ {#eq:kam-pendulum}

2. Per $\varepsilon > 0$ piccolo il punto $J = 0$, $\cos\psi = -\operatorname{sign}(ac)$ è un centro. Le piccole oscillazioni attorno a questo punto hanno frequenza $\sqrt{\varepsilon\lvert ac\rvert}$.
3. Per $\varepsilon > 0$ piccolo la separatrice passante per il punto di sella racchiude il centro, e la sua massima larghezza in $J$ è
$$ 4\sqrt{\varepsilon\Bigl\lvert\frac ca\Bigr\rvert} + O(\varepsilon) . $$ {#eq:kam-width}
:::

Lo dimostri nell'@exr:kam-resonance-pendulum. La larghezza è dell'ordine di $\sqrt\varepsilon$, anche se la perturbazione è dell'ordine di $\varepsilon$. Quindi una risonanza distrugge i tori in uno strato molto più spesso di quanto faccia pensare l'@eq:kam-trivial. Il moto nello strato è lento: il suo periodo è dell'ordine di $1/\sqrt\varepsilon$.

Per un $H_1$ analitico i coefficienti $c = c_z$ decrescono esponenzialmente con $\lvert z\rvert$. Quindi gli strati delle risonanze di ordine alto sono sottili e la loro misura totale è piccola. Questo è coerente con l'affermazione 2 del @thm:kam-kam.

::: example ex:kam-rotor-resonances (Le isole del rotore)
I colpi dell'@eq:kam-rotor-hamiltonian hanno serie di Fourier $\sum_m\delta(t - m) = 1 + 2\sum_{m \ge 1}\cos 2\pi mt$. Quindi
$$ H = \frac{p^2}2 + K\sum_{m \in \mathbb{Z}}\cos(q - 2\pi mt) . $$ {#eq:kam-rotor-fourier}
Ogni termine è una risonanza in $p = 2\pi m$ con $a = 1$ e $\varepsilon c = K$. La proposizione predice una larghezza pari a $4\sqrt K$. Misuriamo l'isola principale sulla retta $q = \pi$:

| $K$ | 0.1 | 0.3 | 0.5 | 0.7 |
| --- | --- | --- | --- | --- |
| larghezza dalle orbite | 1.25 | 2.13 | 2.69 | circa 3 |
| $4\sqrt K$ | 1.26 | 2.19 | 2.83 | 3.35 |

La formula è buona per $K$ piccolo. Per $K$ più grande uno strato caotico mangia il bordo dell'isola.
:::

La @fig:kam-islands confronta le orbite con il pendolo.

::: figure fig:kam-islands {fig=c8-kam-islands width=0.95}
L'isola principale del rotore a colpi. (a) Orbite per $K = 0.3$ e separatrici del pendolo (in colore) in $p = 0$ e in $p = 2\pi$. (b) La larghezza sulla retta $q = \pi$ dalle orbite (punti) e la previsione $4\sqrt K$ (in colore). La linea tratteggiata indica la distanza $2\pi$ tra risonanze vicine.
:::

## Sovrapposizione

Chirikov si chiese quando i pendoli separati smettono di essere separati [@chirikov1979]. Le risonanze del rotore distano $2\pi$. Nel quadro del pendolo, le loro isole si toccano quando
$$ 4\sqrt K = 2\pi , \qquad K = \frac{\pi^2}4 \approx 2.47 . $$ {#eq:kam-chirikov}
Oltre questo valore un'orbita può passare da una risonanza alla successiva. È una regola, non un teorema. Il valore esatto è vicino a $0.97$, quindi la regola si fida troppo dell'ordine. Trascura le risonanze intermedie fra quelle principali, come quella in $p = \pi$, e trascura gli strati caotici sulle separatrici. Il suo pregio è dare una stima rapida dove nient'altro la dà.

## Caos in un potenziale liscio

I sistemi reali si comportano come il rotore? Hénon e Heiles studiarono il moto di una stella in una galassia con il modello
$$ H = \tfrac12(p_1^2 + p_2^2 + x^2 + y^2) + x^2y - \tfrac13y^3 $$ {#eq:kam-henon-heiles}
e cercarono un secondo integrale [@henon1964]. Disegnavano i punti in cui le orbite attraversano la superficie $x = 0$. All'energia $1/12$ i punti sembravano stare su curve, come se esistesse un secondo integrale. All'energia $1/8$ c'erano curve e anche una regione in cui i punti di un'orbita erano sparsi. All'energia $1/6$, la massima energia con moto limitato, quasi tutti i punti erano sparsi. L'energia ha il ruolo di $\varepsilon$, poiché i termini cubici sono piccoli per $x$ e $y$ piccoli. Per la @prop:kam-section-area ogni figura appartiene a un'applicazione che conserva l'area, così le figure somigliano a quelle del rotore. Il pendolo doppio della @fig:lagm-chaos è un altro esempio.

## Le lacune in dimensioni superiori

Una superficie di energia ha dimensione $2n - 1$ e un toro invariante ha dimensione $n$. Per $n = 2$ queste sono $3$ e $2$. Quindi un toro divide la superficie di energia, e un'orbita compresa fra due tori non può mai uscirne. In questo caso il teorema KAM dà stabilità per tutti i punti iniziali, anche per quelli nelle lacune, purché $H$ soddisfi una condizione di non degenerazione su ogni superficie di energia.

Per $n \ge 3$ le dimensioni sono $5$ e $3$, o peggio. Un toro di dimensione $3$ non divide uno spazio di dimensione $5$, come una curva non divide $\mathbb{R}^3$. Le lacune formano una rete connessa. Arnold diede un esempio di sistema in cui un'orbita si muove attraverso la rete, così che la sua azione cambia di una quantità fissata, per piccola che sia la perturbazione [@arnold1964]. Questo moto è detto diffusione di Arnold. Se avvenga nei sistemi tipici è un problema difficile.

::: check chk:kam-resonances
1. Trova $z$, $a$ e la larghezza dello strato per $H_0 = \frac12(I_1^2 + I_2^2)$ e $\varepsilon H_1 = \varepsilon\cos(\varphi_1 - \varphi_2)$. In quale direzione si muovono le azioni?
2. Regola di Chirikov per $H = \frac12p^2 + \varepsilon\cos q + \varepsilon\cos(q - t)$: a quale $\varepsilon$ le isole si toccano?
3. Perché $a$ può essere $0$ anche se vale l'@eq:kam-nondegenerate?
:::
