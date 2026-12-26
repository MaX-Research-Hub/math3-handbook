---
title: Circonferenze invarianti
source: content/N10-dynamical-systems/12-area-preserving/05-apm-kam.md
source_hash: "b9218a1c"
translator: agent
reviewed_by: ""
---

La @fig:apm-birkhoff ingrandisce una striscia del cilindro per l'applicazione standard con $K = 0.8$. Due curve attraversano la striscia da un lato all'altro, e l'applicazione le ruota di quantità diverse. Tra le due c'è una catena di tre isole attorno a un'orbita periodica, con una seconda orbita periodica nelle lacune della catena.

::: figure fig:apm-birkhoff {fig=n10-apm-birkhoff panels=1 width=1.0}
L'applicazione standard con $K = 0.8$ sulla striscia $1.2 \le r \le 3.2$. Orbite da $(\pi, r)$ per $13$ valori di $r$ da $2.1$ a $2.7$, seguite per $3000$ passi. Le orbite con $r = 2.1$ e $r = 2.7$ (in colore) riempiono circonferenze invarianti con numeri di rotazione $0.291$ e $0.425$. I punti pieni sono l'orbita di tipo $1/3$ che passa per $\theta = \pi$, con residuo $0.15$, nei centri di tre isole. I cerchietti vuoti sono l'orbita di tipo $1/3$ che passa per $\theta = 0$, con residuo $-0.15$, dove le isole si incontrano.
:::

Una **circonferenza invariante** di un'applicazione del cilindro è una curva chiusa che compie un giro attorno al cilindro e che l'applicazione manda in se stessa. Le curve $r = c$ sono circonferenze invarianti di $T_0$. Birkhoff dimostrò che una circonferenza invariante di un'applicazione a torsione è il grafico $r = g(\theta)$ di una funzione continua [@meiss1992]. La restrizione dell'applicazione a questa curva è un omeomorfismo della circonferenza, quindi ha un numero di rotazione $\rho$ (@def:rotn-rotation-number), misurato in giri completi.

## Il teorema di Poincaré-Birkhoff

A ogni passo una delle due circonferenze invarianti ruota di meno di $1/3$ di giro, e l'altra di più. Poincaré affermò nel 1912 che allora tra le due devono esserci orbite periodiche di tipo $1/3$ [@poincare1912], e Birkhoff lo dimostrò un anno dopo [@birkhoff1913a].

::: remark rem:apm-poincare-birkhoff (Il teorema di Poincaré-Birkhoff)
Sia $F$ un omeomorfismo dell'annulo $\mathbb{S} \times [a, b]$ che conserva l'area e manda in se stessa ogni circonferenza del bordo. Supponi che un sollevamento sposti i punti di $r = a$ nel verso in cui $\theta$ decresce e i punti di $r = b$ nel verso in cui $\theta$ cresce. Allora $F$ ha almeno due punti fissi.
:::

Ecco l'idea della dimostrazione per un'applicazione a torsione. Su ogni segmento radiale $\theta = c$ lo spostamento $\theta' - \theta$ cresce con $r$, da un valore negativo a uno positivo, quindi si annulla in uno e un solo punto $(c, g(c))$. La curva $C$ di questi punti compie un giro attorno all'annulo, e $F$ sposta ogni suo punto in direzione radiale. Quindi anche $F(C)$ è un grafico $r = \tilde g(\theta)$. La regione tra $r = a$ e $C$ va nella regione tra $r = a$ e $F(C)$, con la stessa area, quindi $g - \tilde g$ ha integrale $0$ su un giro completo. Se non è identicamente nulla, cambia segno, quindi ha almeno due zeri, e ogni zero è un punto fisso.

Per $F^q$, traslato di $-2\pi p$, il teorema dà orbite di tipo $p/q$ in ogni striscia tra due circonferenze invarianti con numeri di rotazione da parti opposte di $p/q$. Per le applicazioni a torsione Birkhoff ne trovò almeno due [@katok1995]. Nella @fig:apm-birkhoff sono le orbite trovate come minimo e come sella di $W$ nella @sec:apm-twist. Quindi le circonferenze invarianti con numeri di rotazione razionali sono rare: si spezzano in catene di isole. Le circonferenze con numeri di rotazione irrazionali sopravvivono quando il numero si approssima male con le frazioni.

## Il teorema di Kolmogorov, Arnold e Moser

Un numero irrazionale $\omega$ soddisfa la condizione diofantea con le costanti $c > 0$ e $\nu \ge 2$ se
$$ \Big| \omega - \frac{p}{q} \Big| \ge \frac{c}{q^\nu} \qquad \text{per tutti gli interi } p \text{ e } q \ge 1 . $$ {#eq:apm-diophantine}
Il numero aureo $\omega = (\sqrt5 - 1)/2$ la soddisfa con $\nu = 2$. Per $q \le 1000$ il valore minimo di $q^2 |\omega - p/q|$ è $0.381966$, per $q = 1$. Per i denominatori di Fibonacci $q = 2, 3, 5, 8, 13$ i valori sono $0.472136$, $0.437694$, $0.450850$, $0.445825$ e $0.447744$ e tendono a $1/\sqrt5 = 0.447214$.

::: theorem thm:apm-kam (Il teorema KAM per l'applicazione standard)
Supponi che $\omega \in (0, 1)$ soddisfi la condizione diofantea. Esiste un $K_0 > 0$ tale che per $|K| < K_0$ l'applicazione standard $T_K$ ha una circonferenza invariante $r = g(\theta)$, con $g$ analitica reale, sulla quale $T_K$ è coniugata alla rotazione di $2\pi\omega$.
:::

Kolmogorov annunciò il teorema per flussi con hamiltoniane analitiche [@kolmogorov1954], e Arnold lo dimostrò [@arnold1963]. Moser dimostrò la versione per le applicazioni a torsione dell'annulo [@moser1962]. Per $K \to 0$ le circonferenze del teorema riempiono tutta una striscia limitata, tranne una parte la cui area tende a $0$ [@meiss1992]. Quindi per $K$ piccolo quasi tutte le orbite sono regolari, come con $K = 0.5$ nella @fig:apm-standard.

## L'ultima circonferenza invariante

Greene trovò un criterio per una circonferenza di numero di rotazione $\omega$ che un calcolatore può usare [@greene1979]. Fai variare $p/q$ tra le migliori approssimazioni di $\omega$, cioè i rapporti di numeri di Fibonacci se $\omega$ è il numero aureo. L'orbita di tipo $p/q$ che passa per $\theta = \pi$ ha residuo
$$ R = \frac{2 - \operatorname{tr} M}{4} , \qquad M = DT_K^q \text{ in un punto dell'orbita} . $$ {#eq:apm-residue}
Per la @prop:apm-trace l'orbita è ellittica quando $0 < R < 1$ e iperbolica quando $R < 0$ o $R > 1$. La funzione `Residue` del pacchetto `symplectic` calcola il residuo dall'orbita trovata da `PeriodicOrbit`:

| $p/q$ | $K = 0.93$ | $K = 0.95$ | $K = 0.9716$ | $K = 1$ |
|---|---|---|---|---|
| $3/5$ | $0.194$ | $0.216$ | $0.242$ | $0.2799$ |
| $8/13$ | $0.1379$ | $0.1829$ | $0.2465$ | $0.3617$ |
| $21/34$ | $0.05366$ | $0.1128$ | $0.2484$ | $0.6875$ |
| $55/89$ | $0.004404$ | $0.03101$ | $0.2487$ | $3.776$ |
| $144/233$ | $6.262 \times 10^{-6}$ | $0.001038$ | $0.2477$ | $388$ |
| $233/377$ | $9 \times 10^{-9}$ | $3.471 \times 10^{-5}$ | $0.2466$ | $4.004 \times 10^{4}$ |

Il criterio di Greene dice che la circonferenza esiste quando i residui tendono a $0$, e che si è spezzata quando crescono senza limite. Vicino al valore critico restano intorno a $0.25$. La tabella mostra i tre comportamenti, e Greene trovò il valore critico $K \approx 0.9716$. Nella @fig:apm-opening, con $K = 0.97$, l'orbita di tipo $377/610$ ha residuo $0.08$ e sta vicino alla circonferenza aurea. Molti calcoli confermano il criterio, ma in generale non è dimostrato. MacKay e Percival dimostrarono che $T_K$ non ha circonferenze invarianti per $K > 63/64$ [@mackay1985]: è un miglioramento del risultato di Mather, $K > 4/3$ [@mather1984]. Sopra il valore critico nessuna circonferenza attraversa il cilindro, e un'orbita può crescere in $r$ senza limite.

::: check chk:apm-kam
1. Quali circonferenze invarianti di $T_0$ hanno numero di rotazione $\frac13$? Sono formate da punti periodici?
2. Spiega perché nessun numero razionale soddisfa l'@eq:apm-diophantine.
3. Calcola il residuo del punto fisso $(0, 0)$ di $T_K$, visto come orbita di tipo $0/1$.
:::
