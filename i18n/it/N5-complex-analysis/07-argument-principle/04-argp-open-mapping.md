---
title: L'immagine locale e il teorema dell'applicazione aperta
source: content/N5-complex-analysis/07-argument-principle/04-argp-open-mapping.md
source_hash: "2e933fc6"
translator: agent
reviewed_by: ""
---

Una funzione reale non costante come $x^2$ può mandare un intervallo aperto su uno semiaperto: $(-1, 1)$ va in $[0, 1)$. Una funzione olomorfa non costante su una regione non può farlo. Vicino a ogni punto ha l'aspetto di una potenza $z \mapsto z^m$ dopo un cambio di coordinate, e $z^m$ copre un disco intero centrato in $0$.

## La forma locale

::: theorem thm:argp-local-form (Forma locale di una funzione olomorfa)
Sia $f$ olomorfa vicino a $a$ e supponi che $f - f(a)$ abbia uno zero di ordine $m \ge 1$ in $a$.

1. Esistono un disco $D(a, \rho)$ e una funzione $\varphi$ olomorfa su di esso con $\varphi(a) = 0$, $\varphi'(a) \ne 0$ e $f(z) = f(a) + \varphi(z)^m$.
2. Esistono $\varepsilon > 0$ e $\delta > 0$ tali che ogni $w$ con $0 < |w - f(a)| < \delta$ abbia esattamente $m$ controimmagini in $D(a, \varepsilon)$, e $f' \ne 0$ in ciascuna di esse.
:::

::: proof
Punto 1. Per la @prop:cif-factor, $f(z) - f(a) = (z - a)^m g(z)$ con $g$ olomorfa e $g(a) \ne 0$. Scegli $\rho$ tale che $g$ non abbia zeri su $D(a, \rho)$ e che $D(a, \rho)$ sia contenuto nel dominio. Un disco è semplicemente connesso, quindi per il @cor:cint-log-simply-connected esiste una funzione olomorfa $h$ su $D(a, \rho)$ con $h^m = g$ e $h(a) \ne 0$. La funzione $\varphi(z) = (z - a) h(z)$ soddisfa $\varphi^m = (z - a)^m g$, $\varphi(a) = 0$ e $\varphi'(a) = h(a) \ne 0$.

Punto 2. Gli zeri di $f - f(a)$ e, per $m \ge 2$, quelli di $f'$ sono isolati (@prop:cif-zeros-isolated); per $m = 1$ si ha $f'(a) \ne 0$. Esiste quindi $\varepsilon > 0$ tale che $\bar D(a, \varepsilon)$ sia contenuto nel dominio, con $f(z) \ne f(a)$ per $0 < |z - a| \le \varepsilon$ e $f'(z) \ne 0$ per $0 < |z - a| \le \varepsilon$. Sia $\delta = \min_{|z - a| = \varepsilon} |f(z) - f(a)| > 0$. Per $|w - f(a)| < \delta$, confronta $F = f - f(a)$ e $G = f - w$ su $C(a, \varepsilon)$: $|F - G| = |w - f(a)| < \delta \le |F|$. Per il @thm:argp-rouche, $f - w$ ha $m$ zeri in $D(a, \varepsilon)$, contati con i loro ordini. Per $w \ne f(a)$ nessuno di essi è $a$, quindi $f' \ne 0$ in ciascuno e ogni zero è semplice. Dunque ci sono $m$ controimmagini distinte.
:::

::: lean thm:argp-local-form
:::

Così, nella coordinata $\zeta = \varphi(z)$, l'applicazione è $\zeta \mapsto f(a) + \zeta^m$. La @fig:argp-local-form mostra $w = z^3$: ciascuno dei tre settori di angolo $2\pi/3$ in $0$ viene mandato su un disco privato di un raggio, e ogni $w_0 \ne 0$ ha una controimmagine in ogni settore.

::: figure fig:argp-local-form {fig=n5-argp-local-form width=1}
(a) Il disco unitario diviso in tre settori di angolo $2\pi/3$, e le tre radici cubiche $z_1$, $z_2$, $z_3$ di $w_0 = \frac12 e^{0.6 i}$. (b) Il disco immagine di $w = z^3$. Ogni settore viene mandato sul disco privato del raggio tratteggiato, quindi ogni $w_0 \ne 0$ ha tre controimmagini.
:::

## Il teorema dell'applicazione aperta

::: theorem thm:argp-open-mapping (Teorema dell'applicazione aperta)
Sia $U$ una regione e $f$ olomorfa e non costante su $U$. Allora $f(V)$ è aperto per ogni insieme aperto $V \subseteq U$.
:::

::: proof
Sia $a \in V$. Se $f - f(a)$ fosse identicamente $0$ su un disco centrato in $a$, allora $f$ sarebbe costante su $U$ per il @thm:cif-identity. Dunque $f - f(a)$ ha uno zero di qualche ordine finito $m \ge 1$ in $a$. Prendi $\varepsilon$ e $\delta$ dal @thm:argp-local-form, con $\varepsilon$ abbastanza piccolo che $D(a, \varepsilon) \subseteq V$. Ogni $w$ in $D(f(a), \delta)$ ha una controimmagine in $D(a, \varepsilon)$, quindi $D(f(a), \delta) \subseteq f(V)$.
:::

::: lean thm:argp-open-mapping
:::

Chiamiamo il @thm:argp-open-mapping **teorema dell'applicazione aperta per le funzioni olomorfe**. La @fig:argp-open mostra il disco immagine che la dimostrazione fornisce.

::: figure fig:argp-open {fig=n5-argp-open width=1}
(a) Il punto $a = 0.3 + 0.3i$ e il disco $D(a, 0.25)$ nel disco unitario. (b) L'immagine della circonferenza unitaria tramite $f(z) = z^2 + z$, l'immagine di $C(a, 0.25)$ e il disco $D(f(a), \delta)$ con $\delta \approx 0.36$, la distanza da $f(a)$ a tale immagine. L'immagine del disco piccolo contiene $D(f(a), \delta)$.
:::

Il teorema dà di nuovo il principio del modulo massimo (@thm:cif-maximum-modulus). Se $|f|$ avesse un massimo in $a \in U$, l'insieme aperto $f(U)$ conterrebbe un disco centrato in $f(a)$, e quel disco contiene punti di modulo maggiore. Allo stesso modo, $\operatorname{Re} f$ e $\operatorname{Im} f$ non hanno massimo locale né minimo locale su $U$, a meno che $f$ non sia costante.

## Funzioni univalenti e loro inverse

::: definition def:argp-univalent (Funzione univalente)
Una **funzione univalente** su un insieme aperto $U$ è una funzione olomorfa $f \colon U \to \mathbb{C}$ iniettiva.
:::

::: lean def:argp-univalent
:::

::: proposition prop:argp-univalent-derivative (La derivata di una funzione univalente) {lean="none: needs the exact number of the preimages near a zero of the derivative; the proof is long"}
Se $f$ è univalente su $U$, allora $f'(z) \ne 0$ per ogni $z \in U$.
:::

::: proof
Sia $a \in U$. La funzione $f$ non è costante vicino a $a$, poiché è iniettiva. Se $f'(a) = 0$, allora $f - f(a)$ ha uno zero di ordine $m \ge 2$ in $a$ e, per il @thm:argp-local-form, ogni valore vicino a $f(a)$ diverso da $f(a)$ è assunto $m$ volte vicino a $a$. Ciò contraddice l'iniettività.
:::

La funzione reale $x^3$ è iniettiva con $(x^3)' = 0$ in $0$, quindi la proposizione non ha un analogo reale. Il viceversa non vale: $(e^z)' \ne 0$, ma $e^z$ è univalente solo su insieme più piccoli, come la striscia $|\operatorname{Im} z| < \pi$.

::: theorem thm:argp-inverse (Inversa di una funzione univalente) {lean="none: rests on prop:argp-univalent-derivative"}
Sia $f$ univalente su un insieme aperto $U$. Allora $V = f(U)$ è aperto e l'inversa $f^{-1} \colon V \to U$ è olomorfa con
$$ (f^{-1})'(w) = \frac{1}{f'(f^{-1}(w))} . $$ {#eq:argp-inverse-derivative}
:::

::: proof
Su ogni componente connessa di $U$ la funzione $f$ non è costante, quindi il teorema dell'applicazione aperta vi si applica. Dunque $V$ è aperto e $f$ manda ogni sottoinsieme aperto di $U$ su un insieme aperto. Ciò dice che $g = f^{-1}$ è continua. Sia $w_0 \in V$ e $z_0 = g(w_0)$. Per $w \to w_0$ con $w \ne w_0$ si ha $z = g(w) \to z_0$ con $z \ne z_0$, e
$$ \frac{g(w) - g(w_0)}{w - w_0} = \frac{z - z_0}{f(z) - f(z_0)} \to \frac{1}{f'(z_0)} , $$
poiché $f'(z_0) \ne 0$ per la @prop:argp-univalent-derivative.
:::

Il teorema della funzione inversa (@thm:bder-inverse-function) richiede una derivata invertibile e fornisce un'inversa locale. Qui l'iniettività su $U$ dà un'inversa su tutto $f(U)$, e la condizione sulla derivata segue da sola.

::: check chk:argp-open-mapping
1. Dimostra che $f(z) = z^2$ non è univalente su alcun disco contenente $0$, e che è univalente sul semipiano destro.
2. Sia $f$ olomorfa su una regione $U$ con $|f|$ costante. Usa il @thm:argp-open-mapping per dimostrare che $f$ è costante.
3. Trova l'immagine del disco unitario tramite $z \mapsto z^2$ e verifica che sia aperta.
:::
