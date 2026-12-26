---
title: Soluzioni
source: content/A9-lie-algebras/08-weyl-group/solutions.md
source_hash: "b738a4f2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wgrp-opening
1. $s_1s_2 = (1\ 2)(2\ 3)$ manda $1$ in $2$, $2$ in $3$ (prima in $3$, poi $3$ resta) e $3$ in $1$ (prima in $2$, poi in $1$). Quindi è $(1\ 2\ 3)$. Il prodotto $s_2s_1$ è la sua inversa $(1\ 3\ 2)$.
2. I gruppi di $B_2$ e $G_2$. Contengono rotazioni di $90^\circ$ e $60^\circ$, e le potenze di queste includono la rotazione di $180^\circ$. Le rotazioni per $A_2$ sono multipli di $120^\circ$, quindi $-1$ non è tra queste.
3. Le rotazioni di $60^\circ$, $180^\circ$ e $300^\circ$, e le riflessioni nelle tre rette per vertici opposti.
:::

::: answer chk:wgrp-definition
1. $w\alpha = \varepsilon_2 - \varepsilon_3$. La riflessione $s_\alpha$ è $(1\ 2)$, e $w(1\ 2)w^{-1}$ scambia $w(1) = 2$ e $w(2) = 3$. Quindi è $(2\ 3) = s_{w\alpha}$.
2. Per l'@eq:wgrp-product l'ordine è $6 \cdot 8 = 48$.
3. Non appartiene a $W(D_3)$, poiché ha tre cambi di segno. Appartiene a $W(D_4)$, poiché ne ha quattro.
:::

::: answer chk:wgrp-simple
1. La riflessione $s_1$ scambia le coordinate. Quindi $\alpha_1 \mapsto -\alpha_1$, $\varepsilon_2 \mapsto \varepsilon_1$, $\varepsilon_1 \mapsto \varepsilon_2$ e $\varepsilon_1 + \varepsilon_2$ resta fissa. Le ultime tre radici positive sono permutate, come afferma il lemma.
2. $\alpha_1 + \alpha_2 = s_1(\alpha_2)$, quindi la riflessione è $s_1s_2s_1$. Da $\alpha_1 + \alpha_2 = s_2(\alpha_1)$ si ottiene anche $s_2s_1s_2$.
3. Quattro. Il punto è $v = \tfrac12(\varepsilon_1 + \varepsilon_2)$, poiché $\langle v, \alpha_1\rangle = 0$ e $\langle v, \varepsilon_2\rangle = 1$. L'orbita è costituita dai punti $(\pm\tfrac12, \pm\tfrac12)$.
:::

::: answer chk:wgrp-length
1. In $W(B_2)$ si ha $(s_1s_2)^2 = -1$ e il prodotto è $-s_1$. Questa è la riflessione $s_1s_2s_1s_2s_1 = s_2s_1s_2$, che rende negative tre radici positive. Quindi la lunghezza è $3$. In $W(A_2)$ si usa $s_1s_2s_1 = s_2s_1s_2$ e si ottiene $s_2s_1s_2s_2s_1 = s_2$, di lunghezza $1$.
2. Le coppie di valori nell'ordine sbagliato sono $42$, $43$, $41$, $21$ e $31$. Quindi la lunghezza è $5$.
3. $\ell(ws_1) = 4$ e $\ell(w^{-1}) = 5$. Sì: prendiamo una parola minima di $ws_1$ e aggiungiamo la lettera $1$. Ha cinque lettere e il prodotto $w$.
:::

::: answer chk:wgrp-chambers
1. Le camere vicine a $wC$ sono $ws_1C$ e $ws_2C$. Per $w = s_1s_2$ queste sono $s_1s_2s_1C$ e $s_1C$. La camera $s_1(s_1s_2C)$ è $s_2C$.
2. La camera chiusa è $v_1 \geq v_2 \geq v_3 \geq 0$. Quindi rendiamo tutte le coordinate positive e le ordiniamo: $(4, 2, 1)$.
3. Il punto appartiene alla camera chiusa. È ortogonale a $\varepsilon_2 - \varepsilon_3$ e a $\varepsilon_3$. Quindi lo stabilizzatore è generato da $s_2$ e $s_3$ e consiste nelle $8$ permutazioni segnate delle ultime due coordinate. L'orbita ha $48/8 = 6$ punti.
:::

::: answer chk:wgrp-longest
1. $w_0 = 4321$ ha $6$ inversioni. Una parola minima è $s_1s_2s_1s_3s_2s_1$. Per verificarlo, ordina l'elenco $4321$ con sei scambi di elementi adiacenti.
2. $N$ vale $9$ per $B_3$, $12$ per $D_4$ e $n(n + 1)/2$ per $A_n$.
3. Per la @prop:wgrp-longest e $\ell(w^{-1}) = k$, l'elemento $w^{-1}w_0$ ha lunghezza $N - k$. Aggiungiamo una sua parola minima alla parola data. Il risultato ha prodotto $w_0$ e $N$ lettere.
:::

::: answer chk:wgrp-presentation
1. Per $B_3$: $m_{12} = 3$, $m_{23} = 4$, $m_{13} = 2$. Per $D_4$: $m_{12} = m_{23} = m_{24} = 3$ e $m_{13} = m_{14} = m_{34} = 2$. Tutti gli $m_{ii}$ valgono $1$.
2. Per $B_2$ le immagini di $s_1$ e $s_2$ possono essere due segni qualsiasi, poiché $(x_1x_2)^4$ va in $1$. Quindi ci sono quattro omomorfismi. Per $A_2$ la relazione $(x_1x_2)^3$ impone segni uguali, quindi ce ne sono due.
3. $x_1(x_3x_2x_3)x_2 = x_1(x_2x_3x_2)x_2 = x_1x_2x_3$. Questa parola è la più corta, poiché la permutazione $s_1s_2s_3$ è l'elenco $2341$ con $3$ inversioni.
:::

::: answer chk:wgrp-orders
1. Per $k = 3$ il punto ha $p = (0, 0, 1)$. In coordinate possiamo prendere $(0, 0, 0, -1)$, a meno di un vettore fissato da $W$. La sua orbita ha $4$ punti. Per $k = 2$ il sottogruppo permuta le prime tre coordinate e il punto $(0, 0, -1)$ ha $3$ immagini. Per $k = 1$ ce ne sono $2$. Il prodotto è $24$.
2. $2N = \ell h_W = 7 \cdot 18 = 126$.
3. $c$ è la rotazione di $90^\circ$ con $c\varepsilon_1 = \varepsilon_2$ e $c\varepsilon_2 = -\varepsilon_1$. Le sue potenze sono $c$, $c^2 = -1$, $c^3 = c^{-1} = s_2s_1$ e $c^4 = e$. Quindi $w_0 = c^2$.
:::

## Esercizi

::: solution exr:wgrp-a2-elements

| $w$ | Elenco | $w\alpha_1$ | $w\alpha_2$ | $\ell(w)$ |
| --- | --- | --- | --- | --- |
| $e$ | $123$ | $\alpha_1$ | $\alpha_2$ | $0$ |
| $s_1$ | $213$ | $-\alpha_1$ | $\alpha_1 + \alpha_2$ | $1$ |
| $s_2$ | $132$ | $\alpha_1 + \alpha_2$ | $-\alpha_2$ | $1$ |
| $s_1s_2$ | $231$ | $\alpha_2$ | $-\alpha_1 - \alpha_2$ | $2$ |
| $s_2s_1$ | $312$ | $-\alpha_1 - \alpha_2$ | $\alpha_1$ | $2$ |
| $s_1s_2s_1$ | $321$ | $-\alpha_2$ | $-\alpha_1$ | $3$ |

Usiamo $w\alpha_1 = \varepsilon_{w(1)} - \varepsilon_{w(2)}$ e $w\alpha_2 = \varepsilon_{w(2)} - \varepsilon_{w(3)}$. Le lunghezze sono le distanze da $e$ nell'esagono.
:::

::: solution exr:wgrp-b2-lengths
Qui $s_1(v_1, v_2) = (v_2, v_1)$ e $s_2(v_1, v_2) = (v_1, -v_2)$.

| Parola | Immagine di $(v_1, v_2)$ | Radici positive che diventano negative | Lunghezza |
| --- | --- | --- | --- |
| $e$ | $(v_1, v_2)$ | nessuna | $0$ |
| $s_1$ | $(v_2, v_1)$ | $\varepsilon_1 - \varepsilon_2$ | $1$ |
| $s_2$ | $(v_1, -v_2)$ | $\varepsilon_2$ | $1$ |
| $s_1s_2$ | $(-v_2, v_1)$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ | $2$ |
| $s_2s_1$ | $(v_2, -v_1)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$ | $2$ |
| $s_1s_2s_1$ | $(-v_1, v_2)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_2s_1s_2$ | $(-v_2, -v_1)$ | $\varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_1s_2s_1s_2$ | $(-v_1, -v_2)$ | tutte e quattro | $4$ |

Il numero di lettere è uguale al numero di radici in ogni riga. Quindi per la @prop:wgrp-length-inversions tutte le parole sono parole minime.
:::

::: solution exr:wgrp-minus-one
1. $s_1s_2$ manda $(v_1, v_2)$ in $s_1(v_1, -v_2) = (-v_2, v_1)$. Applicandolo due volte si ottiene $(-v_1, -v_2)$.
2. Un elemento di $W(A_2)$ manda $\varepsilon_1 - \varepsilon_2$ in $\varepsilon_{w(1)} - \varepsilon_{w(2)}$. Per $w = -1$ si deve avere $w(1) = 2$ e $w(2) = 1$. Allo stesso modo $\varepsilon_2 - \varepsilon_3$ dà $w(2) = 3$. Questo è una contraddizione.
3. Per $\beta \in \Phi^+$ la radice $-w\beta$ è negativa esattamente quando $w\beta$ è positiva. Quindi $n(-w) = N - n(w)$, e $n$ è la lunghezza per la @prop:wgrp-length-inversions.
:::

::: solution exr:wgrp-reading
Nel passo $a$ la galleria attraversa lo specchio di $s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$. Per $(1, 2)$ questi sono gli specchi di $\alpha_1$ e poi di $s_1(\alpha_2) = \alpha_1 + \alpha_2$. La galleria termina in $s_1s_2C$, la camera con etichetta $(1\ 2\ 3)$. Per $(2, 1)$ sono gli specchi di $\alpha_2$ e poi di $s_2(\alpha_1) = \alpha_1 + \alpha_2$. La galleria termina in $s_2s_1C$, la camera con etichetta $(1\ 3\ 2)$. La prima galleria ruota in senso antiorario e la seconda in senso orario.
:::

::: solution exr:wgrp-finite
1. Ogni riflessione $s_\beta$ manda $\Phi$ in $\Phi$, quindi $w\alpha_j$ è una radice per ogni $j$. Per (B2) è una combinazione intera di $\Delta$. I suoi coefficienti sono la colonna $j$ della matrice di $w$. Perciò per ciascuna delle $\ell$ colonne ci sono al più $\lvert\Phi\rvert$ scelte, e ci sono al più $\lvert\Phi\rvert^\ell$ matrici. Un'applicazione lineare è determinata dalla sua matrice.
2. Sia $t = ws_\alpha w^{-1}$. Se $(v, w\alpha) = 0$, allora $(w^{-1}v, \alpha) = 0$, poiché $w$ conserva il prodotto scalare. Quindi $s_\alpha w^{-1}v = w^{-1}v$ e $tv = v$. Inoltre $t(w\alpha) = ws_\alpha(\alpha) = -w\alpha$. La riflessione $s_{w\alpha}$ ha gli stessi valori sull'iperpiano ortogonale a $w\alpha$ e su $w\alpha$. Questi generano $E$, quindi $t = s_{w\alpha}$.
:::

::: solution exr:wgrp-simple-permutes
Per un numero reale $t > 0$ sia $\gamma$ il vettore tale che $(\gamma, \alpha_i) = t$ e $(\gamma, \alpha_j) = 1$ per $j \neq i$. Esiste poiché $\Delta$ è una base di $E$, ed appartiene a $C$. Sia $\beta = \sum_j k_j\alpha_j$ una radice positiva con $\beta \neq \alpha_i$. Per (R2) qualche $k_j$ con $j \neq i$ è almeno $1$, quindi $(\gamma, \beta) \geq 1$. Il numero $\langle\gamma, \alpha_i\rangle\lvert(\alpha_i, \beta)\rvert$ è $t$ volte una costante che dipende da $\beta$. Le $\beta$ sono in numero finito, quindi per $t$ sufficientemente piccolo risulta minore di $1$ per tutte.

Allora $(s_i\gamma, \beta) = (\gamma, \beta) - \langle\gamma, \alpha_i\rangle(\alpha_i, \beta) > 0$ per ogni radice positiva $\beta \neq \alpha_i$, e $(s_i\gamma, \alpha_i) = -t < 0$. Poiché $(\gamma, s_i\beta) = (s_i\gamma, \beta) > 0$ e $\gamma \in C$, la radice $s_i\beta$ è positiva. Non è $\alpha_i$, poiché $s_i(-\alpha_i) = \alpha_i$ e $\beta \neq -\alpha_i$. Quindi $s_i$ manda $\Phi^+ \setminus \{\alpha_i\}$ in sé stesso. È iniettiva e l'insieme è finito, dunque è una permutazione dell'insieme.
:::

::: solution exr:wgrp-length-inversions
Sia $u_a = s_{i_{a+1}}\cdots s_{i_k}$. Allora $\gamma_a = u_a^{-1}(\alpha_{i_a})$.

1. Per il punto 3 della @prop:wgrp-finite, $s_{\gamma_a} = u_a^{-1}s_{i_a}u_a$. Poiché $w = s_{i_1}\cdots s_{i_a}u_a$, si ottiene $ws_{\gamma_a} = s_{i_1}\cdots s_{i_a}s_{i_a}u_a = s_{i_1}\cdots s_{i_{a-1}}u_a$.

2. Supponiamo che $\gamma_a = \pm\gamma_b$ con $a < b$. Allora $s_{\gamma_a} = s_{\gamma_b}$. Per il punto 1 la parola senza $i_a$ e la parola senza $i_b$ hanno lo stesso prodotto. Cancelliamo le lettere comuni a entrambe le estremità e otteniamo
$$ s_{i_{a+1}}\cdots s_{i_b} = s_{i_a}s_{i_{a+1}}\cdots s_{i_{b-1}} . $$
Moltiplichiamo a sinistra per $s_{i_a}$: $s_{i_a}s_{i_{a+1}}\cdots s_{i_b} = s_{i_{a+1}}\cdots s_{i_{b-1}}$. Quindi $w$ è il prodotto di una parola con $k - 2$ lettere, una contraddizione.

3. Poniamo $\beta_k = \beta$ e $\beta_{a-1} = s_{i_a}\beta_a$, così $\beta_a = u_a\beta$. Per il @lem:wgrp-simple-permutes, applicato a $\beta_a$ oppure a $-\beta_a$, i segni di $\beta_a$ e $\beta_{a-1}$ sono diversi esattamente quando $\beta_a = \pm\alpha_{i_a}$. Ciò significa che $\beta = \pm\gamma_a$. Per il punto 2 questo accade per al più un valore di $a$. Quindi $w\beta = \beta_0$ è negativo esattamente quando $\beta$ è una delle radici $\pm\gamma_a$. Per ogni $a$ esattamente una tra $\gamma_a$ e $-\gamma_a$ è positiva, e per il punto 2 queste $k$ radici positive sono distinte. Quindi $n(w) = k = \ell(w)$.
:::

::: solution exr:wgrp-longest
*Esistenza.* $W$ è finito, quindi esiste $w$ con la lunghezza massima. Allora $\ell(ws_i) < \ell(w)$ per ogni $i$. Per il punto 2 della @prop:wgrp-length-inversions ogni $w\alpha_i$ è negativo. Una radice positiva è una combinazione degli $\alpha_i$ con coefficienti $\geq 0$. Quindi la sua immagine è una combinazione di radici negative con questi coefficienti, ed è negativa. Dunque $w(\Phi^+) \subseteq \Phi^-$. Entrambi gli insiemi hanno $N$ elementi, quindi sono uguali.

*Unicità.* Se $w(\Phi^+) = w'(\Phi^+) = \Phi^-$, allora $w^{-1}w'$ manda $\Phi^+$ in $\Phi^+$. Quindi la sua lunghezza è $0$ e $w = w'$.

*Lunghezza.* $\ell(w) = n(w)$ è al più $N$, ed è $N$ solo quando $w$ manda ogni radice positiva in una negativa. Quindi $\ell(w_0) = N$ e tutti gli altri elementi sono più corti.

*Quadrato.* L'elemento $w_0^{-1}$ manda $\Phi^-$ in $\Phi^+$, quindi manda $\Phi^+ = -\Phi^-$ in $-\Phi^+ = \Phi^-$. Per l'unicità $w_0^{-1} = w_0$.

*La formula.* Per $\beta \in \Phi^+$ poniamo $\beta' = -w_0\beta$. L'applicazione $\beta \mapsto \beta'$ è una permutazione di $\Phi^+$, e $ww_0\beta = -w\beta'$. Quindi $ww_0$ rende $\beta$ negativa esattamente quando $w$ lascia positiva $\beta'$, e $\ell(ww_0) = N - \ell(w)$. Applichiamo ciò a $w^{-1}$ e usiamo $\ell(x) = \ell(x^{-1})$ per $x = w_0w$. Ciò dà $\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w)$.
:::

::: solution exr:wgrp-dn
1. Per $w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$ sia $\chi(w) = c_1c_2\cdots c_n$. Se $w'\varepsilon_i = c'_i\varepsilon_{\sigma'(i)}$, allora $w'w\varepsilon_i = c_ic'_{\sigma(i)}\varepsilon_{\sigma'\sigma(i)}$. Quando $i$ percorre tutti gli indici, anche $\sigma(i)$ li percorre tutti. Quindi $\chi(w'w) = \chi(w')\chi(w)$ e $\chi$ è un omomorfismo da $W(B_n)$ a $\{1, -1\}$. È suriettivo, poiché un singolo cambio di segno ha valore $-1$. Il suo nucleo è $H$, quindi $H$ è un sottogruppo con metà degli elementi di $2^nn!$.

2. La riflessione in $\varepsilon_i - \varepsilon_j$ non ha cambio di segno, mentre la riflessione in $\varepsilon_i + \varepsilon_j$ ne ha due. Queste riflessioni sono i generatori di $W(D_n)$, quindi $W(D_n) \subseteq H$.

3. Sia $t_{ij}$ il prodotto delle riflessioni in $\varepsilon_i - \varepsilon_j$ e in $\varepsilon_i + \varepsilon_j$. La seconda manda $\varepsilon_i$ in $-\varepsilon_j$ e $\varepsilon_j$ in $-\varepsilon_i$, mentre la prima scambia $\varepsilon_i$ e $\varepsilon_j$. Quindi $t_{ij}$ cambia i segni in $i$ e $j$ e lascia fissi gli altri $\varepsilon_m$. Sia $w \in H$ e sia $\sigma$ la sua permutazione. Le riflessioni nelle radici $\varepsilon_i - \varepsilon_j$ generano tutte le permutazioni delle coordinate, quindi $\sigma \in W(D_n)$ come applicazione lineare. L'applicazione $\sigma^{-1}w$ manda ogni $\varepsilon_i$ in $c_i\varepsilon_i$, con un numero pari di $c_i = -1$. Raggruppiamo questi indici a coppie, e $\sigma^{-1}w$ è un prodotto di applicazioni $t_{ij}$. Quindi $w \in W(D_n)$.
:::

::: solution exr:wgrp-b3-orbits
Tutti e cinque i punti appartengono alla camera chiusa $v_1 \geq v_2 \geq v_3 \geq 0$. Per la @prop:wgrp-stabilizer le riflessioni semplici che fissano $v$ generano lo stabilizzatore.

| $v$ | Riflessioni semplici che fissano $v$ | Ordine dello stabilizzatore | Dimensione dell'orbita |
| --- | --- | --- | --- |
| $(1, 0, 0)$ | $s_2$, $s_3$ | $8$ | $6$ |
| $(1, 1, 0)$ | $s_1$, $s_3$ | $4$ | $12$ |
| $(1, 1, 1)$ | $s_1$, $s_2$ | $6$ | $8$ |
| $(2, 1, 0)$ | $s_3$ | $2$ | $24$ |
| $(3, 2, 1)$ | nessuna | $1$ | $48$ |

Nella prima riga $s_2$ e $s_3$ generano un gruppo di Weyl di tipo $B_2$. Nella seconda riga le due riflessioni commutano. Nella terza riga generano le permutazioni delle coordinate. Le dimensioni sono $48$ diviso gli ordini. Prendiamo il cubo con vertici $(\pm1, \pm1, \pm1)$. La prima orbita è formata dai centri delle $6$ facce. La seconda è formata dai punti medi dei $12$ spigoli, e la terza dagli $8$ vertici.
:::

::: solution exr:wgrp-compute
1. `Order(Pairings(rootsys.SimpleE(7)))` restituisce $2903040$. Le orbite della catena hanno dimensioni $56, 27, 16, 10, 3, 2, 2$.
2. `Orbit(a, p, 8)` con `a = Pairings(rootsys.SimpleE(8))` e `p = [0 0 0 0 0 0 0 1]` restituisce $240$ punti. Per ciascuna delle $240$ radici $\beta$ calcoliamo i numeri $\langle\beta, \alpha_j\rangle$. Una delle radici ha i numeri $(0, \dots, 0, 1)$. Quindi l'orbita è formata da radici e ha tanti elementi quanti $\Phi$. Dunque è $\Phi$.
3. Lo stabilizzatore di $v$ è generato da $s_1, \dots, s_7$ (@prop:wgrp-stabilizer), quindi è $W(E_7)$. Il teorema orbita-stabilizzatore dà $\lvert W(E_8)\rvert = 240 \cdot 2903040 = 696729600$.
:::

::: solution exr:wgrp-lean
La libreria contiene questo fatto come lemma, e l'accoppiamento e l'indice sono i suoi argomenti.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  exact P.reflection_mem_weylGroup i
```

Il gruppo di Weyl è definito come il sottogruppo generato dalle riflessioni, e un generatore vi appartiene.
:::

::: solution exr:wgrp-generated
1. Sia $\gamma \in C$. Il gruppo $W' \subseteq W$ è finito, quindi possiamo scegliere $w \in W'$ tale che $(w\gamma', \gamma)$ sia il più grande possibile. Per ogni $i$ si ha pure $s_iw \in W'$. Dunque $(w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma)$, e $\langle w\gamma', \alpha_i\rangle \geq 0$. Questo numero non è $0$, poiché $w\gamma'$ è regolare. Quindi $w\gamma' \in C$.

2. Per $\delta \neq \pm\beta$ gli iperpiani $P_\delta$ e $P_\beta$ sono diversi per (R2), quindi $P_\delta \cap P_\beta$ è un sottospazio proprio di $P_\beta$. Uno spazio vettoriale reale non è unione di un numero finito di sottospazi propri. Esiste quindi $q \in P_\beta$ tale che $(q, \delta) \neq 0$ per ogni $\delta \neq \pm\beta$. Poniamo $\gamma' = q + t\beta$ con $t > 0$. Allora $(\gamma', \beta) = t(\beta, \beta)$ tende a $0$ quando $t$ tende a $0$, mentre $(\gamma', \delta)$ tende a $(q, \delta) \neq 0$. Un valore piccolo di $t$ ha quindi la proprietà richiesta. In particolare $\gamma'$ è regolare.

3. Poiché $w\gamma' \in C$ e $(w\gamma', w\beta) = (\gamma', \beta) > 0$, la radice $w\beta$ è positiva. Supponiamo che non sia semplice. La base è formata dalle radici positive che non sono somma di due radici positive (@thm:rsys-base-exists). Quindi $w\beta = \delta_1 + \delta_2$ con $\delta_1, \delta_2 \in \Phi^+$. Nessuna delle due è $\pm w\beta$: altrimenti l'altra sarebbe $0$ oppure $2w\beta$. Quindi $w^{-1}\delta_1$ e $w^{-1}\delta_2$ non sono $\pm\beta$. I numeri $(\gamma', w^{-1}\delta_1) = (w\gamma', \delta_1)$ e $(\gamma', w^{-1}\delta_2)$ sono positivi e, per il punto 2, ciascuno di essi è maggiore di $(\gamma', \beta)$. Ma la loro somma è $(\gamma', \beta)$, una contraddizione. Quindi $w\beta = \alpha_i$ per un certo $i$.

Allora $\beta = w^{-1}\alpha_i$ con $w^{-1} \in W'$, il che è il punto 1 del teorema. Per il punto 3 della @prop:wgrp-finite, $s_\beta = w^{-1}s_iw \in W'$. Quindi $W'$ contiene tutti i generatori di $W$.
:::

::: solution exr:wgrp-regular
1. Siano $P_\beta \neq P_\delta$ due specchi. Se il segmento da $\gamma$ a $\gamma'$ ha un punto $q \in P_\beta \cap P_\delta$, allora $q \neq \gamma$ e $\gamma'$ appartiene alla retta per $\gamma$ e $q$. Quindi $\gamma'$ sta nel sottospazio generato da $\gamma$ e $P_\beta \cap P_\delta$, che ha dimensione al più $\ell - 1$. Tali sottospazi sono in numero finito. La camera $C'$ è un insieme aperto non vuoto, quindi non è contenuta nella loro unione. Scegliamo $\gamma' \in C'$ fuori da essi.

2. Il segmento incontra gli specchi in un numero finito di punti $q_1, \dots, q_r$ in questo ordine, e ciascuno di essi appartiene a un solo specchio $P_{\beta_a}$. Tra due punti vicini il segmento resta in una camera. Siano $D_0 = C, D_1, \dots, D_r = C'$ queste camere. Mostriamo che $D_a = s_{\beta_a}D_{a-1}$. I punti di $D_{a-1}$ e di $D_a$ si trovano sul segmento tanto vicini a $q_a$ quanto vogliamo, su lati diversi di $P_{\beta_a}$. Per una radice $\delta \neq \pm\beta_a$ si ha $(q_a, \delta) \neq 0$, quindi vicino a $q_a$ tutti i punti stanno dallo stesso lato di $P_\delta$. La riflessione $s_{\beta_a}$ fissa $q_a$ e conserva le distanze. Quindi manda un punto $x \in D_{a-1}$ vicino a $q_a$ in un punto vicino a $q_a$ sull'altro lato di $P_{\beta_a}$, e sullo stesso lato di ogni altro specchio. Questo è un punto di $D_a$. Una riflessione manda camere in camere, quindi $s_{\beta_a}D_{a-1} = D_a$. Dunque $C' = s_{\beta_r}\cdots s_{\beta_1}C$.

3. Sia $wC = C$. Allora $w\Delta = \Delta$ per l'@eq:wgrp-equivariant, quindi $w\alpha_j$ è positivo per ogni $j$. Supponiamo $w \neq e$ e sia $(i_1, \dots, i_k)$ una parola minima di $w$ con $k \geq 1$ e $j = i_k$. L'elemento $w' = ws_j$ è il prodotto di $(i_1, \dots, i_{k-1})$ e $w'\alpha_j = -w\alpha_j$ è negativo. Per il punto 1 del @lem:wgrp-deletion, $w = w's_j$ è il prodotto di questa parola senza una lettera. Quindi $w$ ha una parola con $k - 2$ lettere, una contraddizione. Per un'altra camera $C' = uC$ l'equazione $wC' = C'$ dà $u^{-1}wuC = C$, quindi $w = e$.
:::

::: solution exr:wgrp-presentation
1. Gli elementi $us_i$ e $us_j$ stanno in $wW_{ij}$, quindi non sono più corti di $u$. Allora $u\alpha_i$ e $u\alpha_j$ sono positivi (@prop:wgrp-length-inversions). Una radice positiva nel sottospazio generato da $\alpha_i$ e $\alpha_j$ è una loro combinazione con coefficienti $\geq 0$. Quindi la sua immagine tramite $u$ è una radice con coefficienti $\geq 0$, ed è positiva. Poiché $a$ termina in $i$ e $b$ termina in $j$, si ha $\ell(ws_i) < \ell(w)$ e $\ell(ws_j) < \ell(w)$. Allora $w\alpha_i = u(v\alpha_i)$ e $w\alpha_j = u(v\alpha_j)$ sono negative. La radice $v\alpha_i$ sta nel sottospazio generato da $\alpha_i$ e $\alpha_j$. Se fosse positiva, la sua immagine tramite $u$ sarebbe positiva. Quindi $v\alpha_i$ è negativa, e allo stesso modo $v\alpha_j$. Quindi $v$ manda ogni radice positiva nel sottospazio in una negativa.

2. Le radici nel sottospazio generato formano un sistema di radici $\Psi$ di rango $2$ con base $\alpha_i, \alpha_j$ e con $m$ radici positive, secondo la tabella dei $m_{ij}$ e il @thm:rsys-rank-two. Contiamo le radici $\beta \in \Phi^+$ tali che $w\beta \in \Phi^-$. Se $\beta \in \Psi$, allora $w\beta = u(v\beta)$ è negativa per il punto 1, e ciò dà $m$ radici. L'elemento $v$ permuta le radici positive esterne a $\Psi$, poiché $s_i$ e $s_j$ lo fanno per il @lem:wgrp-simple-permutes. Quindi il numero dei $\beta$ esterni a $\Psi$ con $u(v\beta)$ negativa è uguale al numero dei $\beta'$ esterni a $\Psi$ con $u\beta'$ negativa. Per il punto 1 questo è $n(u)$. Dunque $\ell(w) = \ell(u) + m$.

Per il punto 1, $v$ è l'elemento più lungo del gruppo di Weyl $W_{ij}$ di $\Psi$, e le sue parole minime hanno $m$ lettere $i$ e $j$. Due lettere uguali adiacenti si cancellerebbero, quindi una parola di questo tipo è alternata. Le due parole alternate con $m$ lettere hanno lo stesso prodotto per l'@eq:wgrp-braid, quindi entrambe sono parole di $v$. Chiamiamole $d_i$, che termina con $i$, e $d_j$, che termina con $j$. Sia $g$ una parola minima di $u$. Allora $(g, d_i)$ e $(g, d_j)$ sono parole di $w$ con $\ell(u) + m$ lettere, quindi sono parole minime. Per l'@eq:wgrp-braid in $G$, $X(d_i) = X(d_j)$. Quindi $X(g, d_i) = X(g, d_j)$.

3. Usiamo l'induzione su $\ell(w)$. Per $\ell(w) = 0$ c'è una sola parola. Sia $\ell(w) > 0$. Se due parole minime di $w$ hanno la stessa ultima lettera $i$, omettiamola. Otteniamo parole minime di $ws_i$, e per induzione i loro $X$ coincidono. Quindi gli $X$ delle due parole coincidono. Se le ultime lettere sono $i \neq j$, allora dal punto 2
$$ X(a) = X(g, d_i) = X(g, d_j) = X(b) . $$
:::

::: solution exr:wgrp-a3-counts
Un elemento di $W(A_n) = S_{n+1}$ è un elenco dei numeri $1, \dots, n + 1$, e la sua lunghezza è il numero di coppie in ordine sbagliato. Togliamo il numero $n + 1$ dall'elenco. Rimane un elenco di $1, \dots, n$, e le coppie senza $n + 1$ non cambiano. Se $j$ numeri stanno alla destra di $n + 1$, allora $n + 1$ forma esattamente $j$ coppie in ordine sbagliato. Viceversa, $n + 1$ si può inserire in ogni elenco di $n$ numeri in esattamente un modo con $j$ numeri alla sua destra, per $j = 0, 1, \dots, n$. Quindi
$$ \sum_{w \in W(A_n)} t^{\ell(w)} = (1 + t + \dots + t^n)\sum_{w \in W(A_{n-1})} t^{\ell(w)} , $$
dove per $n = 1$ l'ultima somma è $1$. L'induzione dà il prodotto. Per $n = 3$ otteniamo
$$ (1 + t)(1 + t + t^2)(1 + t + t^2 + t^3) = (1 + 2t + 2t^2 + t^3)(1 + t + t^2 + t^3) = 1 + 3t + 5t^2 + 6t^3 + 5t^4 + 3t^5 + t^6 . $$
I coefficienti sono i numeri della @fig:wgrp-length-a3.
:::

::: solution exr:wgrp-reflection-groups
1. I vettori $u_1, \dots, u_\ell$ formano una base di $E$ e $s$ non è l'identità. Esiste quindi un $j$ tale che $su_j \neq u_j$. Il vettore $u_j - su_j$ sta in $L$, non è $0$ ed è ortogonale allo specchio di $s$. Un insieme limitato contiene solo un numero finito di punti di $L$. Esiste quindi un vettore non nullo di lunghezza minima di $L$ sulla retta ortogonale allo specchio.

2. Sia $\Phi$ l'insieme di tutti i $\pm\alpha_s$.

- Ogni vettore di $L$ sulla retta di $\alpha_s$ è un multiplo intero di $\alpha_s$. Altrimenti si sottrae il multiplo intero più vicino di $\alpha_s$ e si ottiene un vettore non nullo più corto di $L$ su questa retta.
- $\Phi$ è finito, poiché $G$ è finito, e non contiene $0$. Su ogni retta contiene due vettori opposti oppure nessuno. Ciò dà (R2), e (R1) per il sottospazio generato da $\Phi$.
- Sia $g \in G$. Allora $gL = L$, poiché $gL \subseteq L$ e $g^{-1}L \subseteq L$. L'applicazione $gsg^{-1}$ è la riflessione nell'iperpiano ortogonale a $g\alpha_s$. Appartiene a $G$, e $g$ trasforma i vettori di $L$ sulla retta di $\alpha_s$ in quelli sulla retta di $g\alpha_s$. Quindi $g\alpha_s$ è uno dei più corti, e $g\alpha_s \in \Phi$. Con $g = s'$ per una riflessione $s' \in G$ si ottiene (R3).
- Per $\alpha, \beta \in \Phi$ il vettore $\beta - s_\alpha\beta = \langle\beta, \alpha\rangle\alpha$ appartiene a $L$. Per il primo punto $\langle\beta, \alpha\rangle$ è un intero. Ciò è (R4).

Quindi $\Phi$ è un sistema di radici nel sottospazio $E'$ che genera. Le riflessioni di $\Phi$ sono le riflessioni in $G$, ed esse generano $G$. Fissano i vettori ortogonali a $E'$. Quindi $G$ è il gruppo di Weyl di $\Phi$, esteso con l'identità su questi vettori.

Viceversa, sia $W$ il gruppo di Weyl di un sistema di radici in $E$ con base $\Delta$. Il reticolo delle radici $Q$ è l'insieme delle combinazioni intere di $\Delta$ (@def:rsys-root-lattice), e ogni $s_\alpha$ lo manda in sé stesso. Quindi $Q$ è un insieme $L$ di questo tipo per $W$.

3. Una rotazione di $\mathbb{R}^3$ di $72^\circ$ ha traccia $1 + 2\cos72^\circ = \tfrac12(1 + \sqrt5)$, che non è un numero intero. Se il gruppo fosse il gruppo di Weyl di un sistema di radici in $\mathbb{R}^3$, allora per il punto 2 manderebbe un insieme $L$ in sé. La matrice di ogni elemento rispetto alla base $u_1, u_2, u_3$ avrebbe elementi interi e la sua traccia sarebbe un numero intero. La traccia non dipende dalla base: una contraddizione.

Coxeter trovò tutti i gruppi finiti generati da riflessioni [@coxeter1934]. Quelli irriducibili sono i gruppi di Weyl dei sistemi di radici irriducibili, i gruppi di simmetria dei poligoni regolari, e altri due: il gruppo dell'icosaedro, e il gruppo di un solido regolare in $\mathbb{R}^4$ con $120$ dodecaedri. Tra i gruppi degli $m$-goni regolari con $m \geq 3$, solo quelli con $m = 3, 4, 6$ sono gruppi di Weyl (@exr:rsys-coxeter).
:::

::: solution exr:wgrp-e8-eigenvalues
Sia $g_{ij} = (\alpha_i, \alpha_j)$. Tutte le radici soddisfano $(\alpha, \alpha) = 2$, quindi $\langle v, \alpha_i\rangle = (v, \alpha_i)$. La matrice dei $g_{ij}$ è $U + U^{\mathsf{T}}$.

1. Sia $v = \sum x_j\alpha_j$ e $cv = \sum y_j\alpha_j$. La riflessione $s_i$ cambia solo il coefficiente di $\alpha_i$. In $c$ la riflessione $s_8$ agisce per prima e $s_1$ per ultima. Quando $s_i$ agisce, i coefficienti con $j > i$ hanno già i loro valori finali $y_j$, mentre quelli con $j \leq i$ sono ancora $x_j$. Quindi
$$ y_i = x_i - \sum_{j \leq i} g_{ij}x_j - \sum_{j > i} g_{ij}y_j . $$
Poiché $g_{ii} = 2$, questa diventa $y_i + \sum_{j > i} g_{ij}y_j = -x_i - \sum_{j < i} g_{ij}x_j$. In termini di matrici è $Uy = -U^{\mathsf{T}}x$. Quindi $c$ ha matrice $-U^{-1}U^{\mathsf{T}}$. Con $\det U = 1$ si ottiene $\det(xI + U^{-1}U^{\mathsf{T}}) = \det(xU + U^{\mathsf{T}})$.

2. La matrice $xU + U^{\mathsf{T}}$ ha $x + 1$ sulla diagonale. Per ciascuna delle sette coppie $i < j$ essa ha $-x$ in posizione $(i, j)$ e $-1$ in posizione $(j, i)$. Disegniamo un grafo con i vertici $1, \dots, 8$ e un arco per ogni coppia: è il cammino $1, 3, 4, 5, 6, 7, 8$ con il vertice $2$ unito a $4$. La stessa regola definisce una matrice per ogni parte di questo grafo. Sia $i$ un vertice con un unico vicino $j$. Sviluppiamo il determinante lungo la riga $i$, che ha due elementi non nulli, e poi lungo la colonna $i$:
$$ p_{\text{grafo}} = (x + 1)\,p_{\text{grafo senza } i} - x\,p_{\text{grafo senza } i, j} . $$
Sia $P_n$ il determinante di un cammino con $n$ vertici, con $P_0 = 1$ e $P_1 = x + 1$. Allora $P_n = (x + 1)P_{n-1} - xP_{n-2}$ e per induzione $P_n = 1 + x + \dots + x^n$. Per il nostro grafo prendiamo $i = 2$ e $j = 4$. Rimuovendo entrambi, restano i cammini $1, 3$ e $5, 6, 7, 8$. Quindi
$$ p = (x + 1)P_7 - xP_2P_4 . $$
Qui $(x + 1)P_7 = 1 + 2x + 2x^2 + \dots + 2x^7 + x^8$ e $P_2P_4 = 1 + 2x + 3x^2 + 3x^3 + 3x^4 + 2x^5 + x^6$. La differenza è $p = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$.

3. Abbiamo $(x^5 + 1)(x^3 + 1) = x^8 + x^5 + x^3 + 1$. Moltiplichiamo $p$ per ciascuno di questi termini e sommiamo. Tutti i termini si cancellano tranne $x^{16} + x^{15} + x + 1 = (x^{15} + 1)(x + 1)$.

Le radici di $x^{15} + 1$ sono i $15$ numeri $z$ tali che $z^{15} = -1$. Il loro ordine come radici dell'unità è $2d$ con $d$ divisore di $15$, quindi $2$, $6$, $10$ oppure $30$. Le radici di $x^5 + 1$ sono quelle di ordine $2$ o $10$, e le radici di $x^3 + 1$ sono quelle di ordine $2$ o $6$. Tutti questi polinomi hanno radici semplici. A destra $-1$ è una radice doppia, e a sinistra i due fattori noti la spiegano. Quindi le radici di $p$ sono i numeri di ordine esattamente $30$. Sono $e^{2\pi ik/30}$ con $k = 1, 7, 11, 13, 17, 19, 23, 29$, otto numeri distinti.

Quindi $c$ ha otto autovalori distinti ed è diagonalizzabile su $\mathbb{C}$. La sua potenza $k$-esima è l'identità esattamente quando tutti gli autovalori hanno $k$-esima potenza uguale a $1$. Quindi l'ordine di $c$ è $30$ e $h_W = 30$.
:::
