---
title: Quali applicazioni sono stabili
source: content/N10-dynamical-systems/04-structural-stability/01-sst-idea.md
source_hash: "3f8aa824"
translator: agent
reviewed_by: ""
---

Un modello non è mai esatto, e una conclusione che ne ricavi è utile solo se sopravvive a una piccola variazione del modello. Questa sezione dà un senso preciso a «piccola variazione» e «sopravvive» per le applicazioni, e mostra che per misurare una variazione servono anche le derivate.

## La distanza $C^1$

Lavoriamo con applicazioni di un intervallo chiuso, della circonferenza $S^1 = \mathbb{R}/\mathbb{Z}$, del toro $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ e di aperti di $\mathbb{R}^n$. Sulla circonferenza e sul toro un'applicazione è descritta da un sollevamento (@def:orb-lift), e due applicazioni dello stesso grado hanno sollevamenti la cui differenza è periodica.

::: definition def:sst-c1-distance (La distanza $C^1$)
Siano $f$ e $g$ applicazioni di classe $C^1$ di un intervallo chiuso o di un aperto $U \subseteq \mathbb{R}^n$. La loro **distanza $C^1$** è
$$ d_1(f, g) = \sup_x \lVert f(x) - g(x) \rVert + \sup_x \lVert Df(x) - Dg(x) \rVert , $$ {#eq:sst-c1-distance}
con estremo superiore sul dominio, che può essere infinito. Per applicazioni di $S^1$ o $T^2$, $d_1(f, g)$ è il valore minimo dell'@eq:sst-c1-distance sui sollevamenti $F$ di $f$ e $G$ di $g$ con $F - G$ periodica. Se questi sollevamenti non esistono, $d_1(f, g) = \infty$.
:::

Il primo termine misura quanto si spostano i valori e il secondo quanto si spostano le derivate. Per applicazioni di un intervallo con $f(x) = \frac x2$ e $g(x) = \frac x2 + 0.01 \sin 10x$, il primo termine è $0.01$ e il secondo è $0.1$ (@exr:sst-c1-distance). Per la circonferenza, la condizione sui sollevamenti dice che $f$ e $g$ hanno lo stesso grado, e il valore minimo sui sollevamenti elimina la scelta di un intero.

## Stabilità strutturale

Per il @thm:orb-conjugacy-keeps, una coniugazione manda orbite in orbite e punti periodici in punti periodici con gli stessi periodi, e conserva densità e convergenza. Due applicazioni coniugate hanno la stessa dinamica, letta in coordinate diverse. Un'applicazione è stabile quando ogni applicazione vicina ha la stessa dinamica in questo senso.

::: definition def:sst-structurally-stable (Stabilità strutturale)
Sia $M$ un intervallo chiuso, $S^1$ o $T^2$. Un'applicazione $f$ di classe $C^1$ di $M$ è **strutturalmente stabile** se esiste $\varepsilon > 0$ tale che ogni applicazione $g$ di classe $C^1$ di $M$ con $d_1(f, g) < \varepsilon$ sia coniugata a $f$ con un omeomorfismo di $M$ (@def:orb-conjugacy). Per i diffeomorfismi, $g$ varia tra i diffeomorfismi di $M$.
:::

La coniugazione è un omeomorfismo e non un diffeomorfismo. Una coniugazione liscia conserverebbe i moltiplicatori di tutti i punti periodici, ma una piccola variazione di $f$ li cambia, quindi con la coniugazione liscia quasi nessuna applicazione sarebbe stabile.

Una rotazione della circonferenza non è strutturalmente stabile. Se $\alpha$ è razionale, ogni punto di $R_\alpha$ è periodico, e se $\alpha$ è irrazionale, nessun punto lo è (@thm:orb-irrational-rotation). Ogni rotazione $R_\alpha$ ha rotazioni $R_\beta$ con $\beta$ dell'altro tipo vicine quanto vuoi, alla distanza $d_1(R_\alpha, R_\beta) = |\alpha - \beta|$ quando $|\alpha - \beta| \le \frac12$. Nemmeno l'identità di $[0, 1]$ è stabile: ogni punto è fisso, mentre $x \mapsto x + \varepsilon x(1 - x)$ ha solo $0$ e $1$ come punti fissi.

## Perché la derivata deve essere vicina

Potremmo misurare la variazione di $f$ solo con il primo termine dell'@eq:sst-c1-distance, cioè con la distanza $C^0$? L'esempio seguente mostra che così sono permesse troppe applicazioni.

::: example ex:sst-c0-too-weak (Valori vicini, molti punti fissi)
Sia $f(x) = \frac x2$ su $\mathbb{R}$ e, per $0 < \varepsilon < 1$, sia
$$ g_\varepsilon(x) = \frac x2 + \varepsilon \sin \frac{x}{\varepsilon^2} . $$
Allora $\sup |g_\varepsilon - f| = \varepsilon$, quindi $g_\varepsilon \to f$ nella distanza $C^0$. L'applicazione $f$ ha un punto fisso, il pozzo $0$. Un punto fisso di $g_\varepsilon$ soddisfa $\frac x2 = \varepsilon \sin(x/\varepsilon^2)$, quindi appartiene a $[-2\varepsilon, 2\varepsilon]$. Su questo intervallo il seno percorre circa $4\varepsilon / (2\pi\varepsilon^2) = 2/(\pi\varepsilon)$ periodi. La retta $\frac x2$ incontra ogni periodo due volte, a eccezione dei periodi agli estremi, quindi $g_\varepsilon$ ha circa $4/(\pi\varepsilon)$ punti fissi. Una coniugazione conserva il numero di punti fissi, quindi $g_\varepsilon$ non è coniugata a $f$. La derivata $g_\varepsilon'(x) = \frac12 + \varepsilon^{-1} \cos(x/\varepsilon^2)$ raggiunge valori fino a $\varepsilon^{-1}$, e $d_1(f, g_\varepsilon) = \varepsilon + \varepsilon^{-1}$ è grande.
:::

La distanza $C^1$ esclude applicazioni di questo tipo, perché una piccola variazione della derivata non può trasformare un'applicazione con $|f'| \le \frac12$ in un'applicazione con pendenze $\pm\varepsilon^{-1}$.

## Il piano del capitolo

La @sec:sst-persistence mostra che un punto fisso iperbolico sopravvive a una piccola variazione $C^1$ dell'applicazione, e questo dà la stabilità strutturale su un intervallo. L'applicazione del gatto sul toro (@sec:sst-cat-map) e le applicazioni espandenti della circonferenza (@sec:sst-expanding) hanno infiniti punti periodici e sono comunque stabili. Le ultime due sezioni trattano i flussi nel piano e sulle superfici (@sec:sst-peixoto) e i sistemi di Morse-Smale in tutte le dimensioni (@sec:sst-morse-smale).

::: check chk:sst-idea
1. Calcola $d_1(f, g)$ per $f(x) = x^2$ e $g(x) = x^2 + 0.1x$ su $[0, 1]$.
2. L'applicazione $x \mapsto 2x$ su $\mathbb{R}$ è coniugata a $x \mapsto 3x$? Contraddice l'osservazione che una coniugazione liscia conserva i moltiplicatori?
3. Dimostra che ogni rotazione della circonferenza ha rotazioni vicine quanto vuoi, nella distanza $C^1$, che non le sono coniugate.
:::
