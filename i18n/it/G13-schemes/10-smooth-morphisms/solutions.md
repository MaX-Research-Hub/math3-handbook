---
title: Soluzioni
source: content/G13-schemes/10-smooth-morphisms/solutions.md
source_hash: "b7e04105"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:smo-opening
1. $f(1 + \varepsilon) = (1 + 4\varepsilon) + (1 + \varepsilon) = 2 + 5\varepsilon$. Quindi $f'(1) = 5$ in $\mathbb{Z}/6$.
2. Per ogni $u$, poiché $(a + u\varepsilon)^p = a^p + pa^{p - 1}u\varepsilon = a^p$.
3. Le derivate di $xy$ sono $y$ e $x$. In $(0, 0)$ ogni vettore è un vettore tangente. In $(1, 0)$ la condizione è $v = 0$, quindi i vettori tangenti sono quelli della forma $(u, 0)$.
4. No. La derivata di $x^5 - x$ è $5x^4 - 1 = -1$. La derivata appartiene al polinomio e non alla funzione su $\mathbb{F}_5$.
:::

::: answer chk:smo-kaehler
1. Per $B = A/I$ tutti i $db$ sono $0$, perché ogni $b$ proviene da $A$. Per $B = A[x]/(x^2 - x)$ la relazione è $(2x - 1)\,dx = 0$. Poiché $(2x - 1)^2 = 4(x^2 - x) + 1 = 1$, il fattore è un'unità. Quindi $\Omega_{B/A} = 0$ in entrambi i casi.
2. Prendi $\omega = x\,dy = -y\,dx$. Allora $x\omega = -xy\,dx = 0$ e $y\omega = xy\,dy = 0$. Se $\omega = 0$, allora $(0, x) = c\,(y, x)$ per qualche $c \in B$. Da $cy = 0$ ottieni $c \in (x)$, e da $cx = x$ ottieni $c - 1 \in (y)$. Allora $1 \in (x, y)$, il che è falso.
3. La regola del prodotto dà $d(b^p) = pb^{p - 1}\,db = 0$.
4. $\delta(x^2) = y^2 - x^2 = (y - x)(y + x) \equiv 2x\,(y - x)$, poiché $y + x = 2x + (y - x)$. Quindi $d(x^2) = 2x\,dx$.
:::

::: answer chk:smo-sequences
1. Con $C = \mathbb{Z}[x, y]$ si ha $0 \to C\,dx \to C\,dx \oplus C\,dy \to C\,dy \to 0$. È esatta e scinde.
2. Qui $J/J^2 = k \cdot x$, $C \otimes_B \Omega_{B/A} = k\,dx$ e $\Omega_{k/k} = 0$. L'applicazione $\beta$ manda $x$ in $dx$ ed è un isomorfismo. L'applicazione $s$ è l'inclusione $k \to k[x]/(x^2)$.
3. Un omomorfismo di anelli $\mathbb{F}_p \to \mathbb{Z}/p^2$ manderebbe $p = 0$ in $p \neq 0$, quindi non esiste nessuno. L'applicazione $\beta$ parte da $(p)/(p^2) \cong \mathbb{F}_p$ e arriva in $\mathbb{F}_p \otimes \Omega_{\mathbb{Z}/\mathbb{Z}} = 0$. Non è iniettiva, come afferma il teorema.
4. Si ha $\Omega_{B/k} = B\,dx/(nx^{n - 1}dx)$. Per $n = 1$ è $0$ e non è libero di rango $1$ su $B = k$. Per $n \ge 2$ si ha $x^{n - 1} \neq 0$. Quindi $\Omega_{B/k}$ è libero di rango $1$ esattamente quando $n = 0$ in $k$. In tutti i casi la risposta è: le caratteristiche che dividono $n$.
:::

::: answer chk:smo-fields
1. Una base è $dx$, e $y^2 = x^3 - x$ dà $dy = \frac{3x^2 - 1}{2y}\,dx$.
2. Per $\mathbb{F}_p$ è $2$, con base $ds$, $dt$. Per $\mathbb{F}_p(s)$ è $1$, con base $dt$. Per $\mathbb{F}_p(s^p, t^p)$ è $2$: per l'@eq:smo-first dividiamo $\Omega_{K/\mathbb{F}_p}$ solo per $d(s^p) = 0$ e $d(t^p) = 0$.
3. Usa $g'(\theta) \neq 0$. Per un $\theta$ inseparabile questa è $0$, e allora una derivazione di $L$ può non avere estensione, oppure averne più di una.
:::

::: answer chk:smo-sheaf
1. È $0$ in entrambi i casi. Per un'immersione aperta la diagonale è un isomorfismo e il suo ideale è $0$. Per un'immersione chiusa si ha $\Omega_{B/B'} = 0$ per il quoziente $B$ di $B'$.
2. Si ha $\theta(dt) = (-x_1/x_0^2, 1/x_0) = x_0^{-2}(-x_1, x_0)$. Quindi mediante $\Omega_{P/A} \cong \mathcal{O}(-2)$ l'applicazione $\theta$ è $h \mapsto (-x_1h, x_0h)$. La stessa formula vale su $U_1$, poiché $\theta(ds) = -x_1^{-2}(-x_1, x_0)$.
3. La proiezione $p : X \to Y$ induce $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$. Il conucleo è $\Omega_{X/Y} \cong q^\ast\Omega_{Z/S}$, per le parti 1 e 3 della @prop:smo-sheaf-rules.
4. È lo spazio vettoriale $(x, y)/(x, y)^2$ su $k$, di dimensione $2$ con base $x$, $y$.
:::

::: answer chk:smo-smooth
1. Esattamente per gli anelli $A$ in cui $2$ è un elemento invertibile. Se $2$ è invertibile, allora la derivata $2x$ è invertibile in $B$, perché $(2x)^2 = 8$. Se $2$ non è invertibile, allora $2 \in \mathfrak{p}$ per qualche primo $\mathfrak{p}$ di $A$. La fibra sopra $\mathfrak{p}$ è $\operatorname{Spec}\kappa[x]/(x^2)$ con $\kappa$ di caratteristica $2$. Ha dimensione $0$ e $\Omega$ ha rango $1$. Quindi non è liscia su $\kappa$ (@thm:smo-regular). Dei tre anelli solo $\mathbb{Z}[1/2]$ funziona.
2. Sopra $\operatorname{Spec} A$ prendi $A[x, y]/(xy - 1)$ con $n = 2$ e $r = 1$. La derivata $\partial/\partial y = x$ è invertibile. La dimensione relativa è $1$.
3. Esattamente dove $x \neq 0$. Abbiamo $B = k[x][y]/(xy)$ e $\Omega_{B/k[x]} = B\,dy/(x\,dy)$. Per $x \neq 0$ la proiezione è un'immersione aperta. Per $x = 0$ la fibra di $\Omega$ ha dimensione $1$. Supponi che la proiezione sia liscia in un punto chiuso con $x = 0$. Intorno a questo punto il nodo è dato da $n - 1$ equazioni in $n$ variabili su $k[x]$. Per il @thm:kpit-height il suo anello locale ha dimensione almeno $(n + 1) - (n - 1) = 2$. Ma il nodo ha dimensione $1$. I punti lisci formano un aperto, quindi non ce ne sono con $x = 0$.
4. Sì. Prendi $S = \mathbb{A}^1_k$, $X = \mathbb{A}^d \times \mathbb{G}_m$ con la proiezione su $\mathbb{G}_m \subset S$, e sia $S'$ l'origine. Lo schema vuoto è liscio di dimensione relativa $d$ per ogni $d$, poiché non c'è alcun punto da verificare.
:::

::: answer chk:smo-regular
1. Nessuna delle due. Sia $\mathfrak{n} = (2, x - 1)$ in $\mathbb{Z}[x]$. Allora $x^2 - 5 = (x - 1)^2 + 2(x - 1) - 4 \in \mathfrak{n}^2$. L'anello $\mathbb{Z}[x]_{\mathfrak{n}}$ è regolare, quindi per il @cor:rlr-hypersurface il quoziente non è regolare. La fibra sopra $2$ è $\operatorname{Spec}\mathbb{F}_2[x]/(x - 1)^2$. Non è ridotta, quindi non è liscia su $\mathbb{F}_2$, per la parte 2 del @thm:smo-regular.
2. Tutti gli anelli locali sono regolari, quindi sono domini (@thm:rlr-domain). Una funzione nilpotente è $0$ in ogni anello locale, quindi $X$ è ridotta. Se due componenti irriducibili si incontrano in $x$, allora $\mathcal{O}_{X,x}$ ha due primi minimali. Questo è impossibile in un dominio. Un $X$ noetheriano ha un numero finito di componenti, e qui sono disgiunte e chiuse. Quindi un $X$ connesso ne ha esattamente una e $X$ è integra (@prop:schm-integral).
3. Per $f = y^2 - x^3 - tx$ in caratteristica $2$ le derivate parziali sono $\partial f/\partial y = 0$ e $\partial f/\partial x = x^2 + t$. Si annullano per $x^2 = t$. Allora $y^2 = x(x^2 + t) = 0$, quindi $y = 0$. Si tratta di un punto chiuso $z$ con ideale massimale $\mathfrak{m} = (x^2 + t, y)$ e campo residuo $k(\sqrt{t})$. Nell'anello locale del piano, $x$ è un'unità, e $f = y^2 - x(x^2 + t)$ non sta in $\mathfrak{m}^2$. Quindi la curva è regolare in $z$ (@cor:rlr-hypersurface).
4. Il campo residuo $\kappa = k(t^{1/p})$ non è separabile su $k$. Quindi $\Omega_{\kappa/k}$ ha dimensione $1$, mentre $\operatorname{trdeg}_k\kappa = 0$.
:::

::: answer chk:smo-etale
1. La derivata è $3(x^2 - 1)$. Quindi è étale fuori da $x = 1$ e $x = -1$. Le immagini di questi punti sono $-2$ e $2$.
2. La prima è étale, poiché la derivata è $-1$. Per la seconda la derivata è $0$, e $x^p - 1 = (x - 1)^p$. Non è étale.
3. Modulo $x^2 - x + 5$ si ha $(2x - 1)^2 = 4(x^2 - x) + 1 = -19$. Quindi la derivata $2x - 1$ è un'unità esattamente quando $p \neq 19$.
4. Su $xy = 1$ prendi $x$, poiché $dy = -x^{-2}\,dx$. Sul piano privato dell'origine prendi $x$ e $y$: l'inclusione in $\mathbb{A}^2_k$ è un'immersione aperta.
:::

::: answer chk:smo-lifting
1. Ci sono $4$ soluzioni modulo $3$, ovvero $(0, \pm 1)$ e $(\pm 1, 0)$. Ogni passo da $3$ a $9$ e da $9$ a $27$ moltiplica il numero per $3$. Otteniamo così $36$.
2. No, i quadrati modulo $8$ sono $0$, $1$ e $4$. La derivata $2x$ è $0$ modulo $2$. Quindi $\operatorname{Spec}\mathbb{Z}_2[x]/(x^2 - 5)$ non è liscia su $\mathbb{Z}_2$ nel punto della fibra chiusa.
3. Sia $X$ uno schema aperto di $S$. Un sollevamento è una fattorizzazione del morfismo dato $T \to S$ attraverso $X$. I punti di $T$ sono quelli di $T_0$ e vanno in $X$. Esiste quindi esattamente una fattorizzazione e un'immersione aperta è étale.
4. Sia $R = k[t]/(t^3)$, $I = (t^2)$ e sia $T_0$ che va al nodo con $x \mapsto t$, $y \mapsto t$. Questo è lecito poiché $t^2 = 0$ in $R/I$. Un sollevamento manda $x$ in $t + at^2$ e $y$ in $t + bt^2$ con $a, b \in k$. Il prodotto è $t^2 \neq 0$ in $R$. Quindi non esiste alcun sollevamento. Poiché $T$ ha un solo punto, non esiste alcun sollevamento vicino a questo punto.
:::

::: answer chk:smo-canonical
1. Siano $e_1, e_2$ una base di $\mathcal{E}$ e $l$ una base di $\mathcal{L}$ su un aperto. Manda $(e_1 \otimes l) \wedge (e_2 \otimes l)$ in $(e_1 \wedge e_2) \otimes (l \otimes l)$. Se $l$ diventa $ul$, entrambi i membri vengono moltiplicati per $u^2$. Se gli $e_i$ cambiano per una matrice, entrambi i membri vengono moltiplicati per il suo determinante. Quindi le applicazioni si incollano.
2. Abbiamo $\omega_Y \cong \mathcal{O}(d - 5)|_Y$, e questo è banale per $d = 5$. Per altri valori di $d$ non è banale. Per vederlo, sia $m = d - 5 \neq 0$ e supponi che $\mathcal{O}(m)|_Y \cong \mathcal{O}_Y$. Possiamo assumere $k$ algebricamente chiusa e $m > 0$, poiché il duale è banale pure. Le sezioni $x_i^m$ diventano funzioni su $Y$. Su una componente connessa $Y'$ sono costanti $c_i$ (@prop:vlc-constants). Quindi $c_ix_j^m = c_jx_i^m$ su $Y'$, e non tutti i $c_i$ sono $0$. Quindi $Y'$ è finita. Ma la sua dimensione è $3$.
3. Il corollario con $n = 2$ e $d = 1$ dà $\mathcal{O}(-2)|_Y$. La retta è isomorfa a $\mathbb{P}^1_k$, e $\omega_{\mathbb{P}^1_k} \cong \mathcal{O}(-2)$.
4. Le derivate sono $3x_i^2$. Su $\mathbb{F}_2$ e $\mathbb{F}_5$ non hanno zero comune, e la curva è liscia. Su $\mathbb{F}_3$ la forma è $(x_0 + x_1 + x_2)^3$, e la curva non è liscia.
:::

::: answer chk:smo-link-g4
1. Sì, poiché la derivata $(2x, 2y)$ è $(2, 2i) \neq 0$ in quel punto. Il valore è $1 + i^2 = 0$. La fibra è $x^2 + y^2 = (x + iy)(x - iy) = 0$. Questa è unione di due rette e il punto appartiene a una di esse.
2. No. La derivata $3x^2$ è $0$ in $0$, quindi la fibra di $\Omega$ ha dimensione $1$ in quel punto. Un omeomorfismo sui punti reali non dice nulla a riguardo.
:::

::: answer chk:smo-computing
1. Le derivate di $y^2 - x^3 - 1$ sono $2y$ e $-3x^2$. Per $p \ge 5$ un zero comune ha $x = y = 0$, e questo punto non appartiene alla curva. Per $p = 2$ il punto $(0, 1)$ è singolare. Per $p = 3$ il punto $(-1, 0)$ è singolare. Quindi i primi cattivi sono $2$ e $3$.
2. Qui $e = 1$ e $\partial g/\partial y = 1$. Quindi $R_1 = 1$ e $N = 1$, e non ci sono primi cattivi.
3. Nel piano affine $2x = 2y = 0$ sulla curva è possibile solo per $p = 2$, dove l'equazione è $(x + y + 1)^2 = 0$. Quindi $2$ è l'unico primo cattivo. Per la chiusura $x^2 + y^2 = z^2$ le derivate $2x$, $2y$, $-2z$ non hanno uno zero comune per $p$ dispari. Quindi la risposta è di nuovo $2$.
4. Si ottiene $16Y^2 = 16X^3 - X$. Su $\mathbb{F}_2$ questa è la retta $X = 0$, che è liscia. La chiusura proiettiva è $16Y^2Z = 16X^3 - XZ^2$, e su $\mathbb{F}_2$ è $XZ^2 = 0$. Questa è singolare: la retta $Z = 0$ compare due volte. Quindi la parte affine può nascondere un primo cattivo. L'ultima domanda riguarda tutte le equazioni cubiche della curva proiettiva. Per una risposta «no» serve un numero che si può calcolare da ogni equazione, che contiene i primi cattivi e che cambia in modo controllato sotto un cambiamento di coordinate. Per le equazioni cubiche il discriminante ha questa proprietà. La teoria delle curve ellittiche mostra così che la risposta è «no». Noi non lo dimostriamo qui.
:::

## Esercizi

::: solution exr:smo-seven
Per l'@eq:smo-dual, $(a + \varepsilon)^7 = a^7 + 7a^6\varepsilon = a^7$, e $a^7 = a$ per il teorema di Fermat. Quindi $x^7$ ha valore $a$ e derivata $0$ in ogni $a$. Per $x^7 - x$ ottieni $a - (a + \varepsilon) = 6\varepsilon$, quindi il valore è $0$ e la derivata è $-1$.

Il morfismo $x \mapsto f(x)$ è $\operatorname{Spec}\mathbb{F}_7[t][x]/(f(x) - t) \to \operatorname{Spec}\mathbb{F}_7[t]$. Per $f = x^7$ la relazione è $0 \cdot dx = 0$. Quindi $\Omega$ è libero di rango $1$ e il morfismo non è étale in nessun punto. Per $f = x^7 - x$ la derivata è l'unità $-1$ e il morfismo è étale in ogni punto.
:::

::: solution exr:smo-double-point
Per la @prop:smo-jacobian, $\Omega_{B/k} = B\,dx/(2x\,dx)$. In caratteristica $2$ la relazione è $0$, quindi $\Omega_{B/k} = B\,dx$ è libero di rango $1$, di dimensione $2$ su $k$. In caratteristica $3$ il numero $2$ è invertibile, quindi $x\,dx = 0$. Il modulo è $k\,dx$, di dimensione $1$. Lo stesso vale in ogni caratteristica diversa da $2$. Un $B$-modulo libero di rango finito ha dimensione pari su $k$, quindi $\Omega_{B/k}$ è libero solo in caratteristica $2$.
:::

::: solution exr:smo-nodal-five
Sia $g = y^2 - x^3 - x^2$. Le derivate parziali sono $2y$ e $-3x^2 - 2x = -x(3x + 2)$. Per il @thm:smo-regular, $X$ non è liscia esattamente negli zeri comuni su $X$. Hanno $y = 0$ e $x = 0$ oppure $3x = -2 = 3$, quindi $x = 1$. In $(1, 0)$ si ha $g = -2 \neq 0$. Quindi l'unico punto è $(0, 0)$.

In $(0, 0)$ tutti i vettori $(u, v)$ sono vettori tangenti. In $(-1, 0)$ si ha $\partial g/\partial x = -3 + 2 = -1$, quindi la condizione è $u = 0$. I vettori tangenti sono i $(0, v)$.
:::

::: solution exr:smo-cubic-quintic
1. Per il @cor:smo-hypersurface con $n = 2$ ottieni $\mathcal{O}(d - 3)|_Y$. Questo è $\mathcal{O}_Y$ per la cubica e $\mathcal{O}(2)|_Y$ per la quintica.
2. Le derivate parziali sono $5x_i^4$. Per $p \neq 5$ non hanno uno zero comune in $\mathbb{P}^2$, quindi la curva è liscia su $\mathbb{F}_p$. Per $p = 5$ la forma è $(x_0 + x_1 + x_2)^5$. La curva non è ridotta, quindi non è liscia (@thm:smo-regular). La risposta è: tutti i $p \neq 5$.
:::

::: solution exr:smo-quadratic-rings
1. Abbiamo $B = \mathbb{Z}[x]/(x^2 - d)$, quindi $\Omega_{B/\mathbb{Z}} \cong B/(2\sqrt{d})$. L'ideale ha per elementi $2\sqrt{d}(a + b\sqrt{d}) = 2db + 2a\sqrt{d}$. Quindi come gruppo $\Omega_{B/\mathbb{Z}} \cong \mathbb{Z}/2d \oplus \mathbb{Z}/2$, con $4\lvert d\rvert$ elementi. La lunghezza di un gruppo abeliano finito è il numero dei fattori primi del suo ordine. Quindi qui è il numero dei fattori primi di $4d$, contati con molteplicità. Per $d = -1$ questo è l'@ex:smo-gaussian.
2. Per i primi $p$ che non dividono $2d$ la derivata $2\sqrt{d}$ è un'unità, poiché il suo quadrato è $4d$. Quindi il morfismo è étale lì. Se $p \mid 2d$, allora $\Omega_{B/\mathbb{Z}} \otimes \mathbb{F}_p \neq 0$. Quindi il morfismo è ramificato in qualche punto sopra $p$.
3. Il numero $\varphi = \frac{1 + \sqrt{5}}{2}$ è una radice di $x^2 - x - 1$, con derivata $2\varphi - 1 = \sqrt{5}$. Quindi $\Omega \cong \mathbb{Z}[\varphi]/(\sqrt{5})$ ha $5$ elementi e lunghezza $1$. Il morfismo è étale fuori dal primo $5$. Per $\mathbb{Z}[\sqrt{5}]$ ci sono $20$ elementi, la lunghezza è $3$, e il primo $2$ è ramificato anche. I due anelli sono uguali dopo aver invertito $2$. L'anello più grande è regolare sopra $2$, poiché è étale sopra $\mathbb{Z}$ lì, mentre il più piccolo non lo è, per la domanda 1 del @chk:smo-regular.
:::

::: solution exr:smo-conic-three
Le derivate di $F = x^2 + y^2 - 3z^2$ sono $2x$, $2y$ e $-6z$. Un morfismo liscio ha fibre lisce (@prop:smo-permanence). Viceversa, supponi che una derivata dell'equazione in una carta sia diversa da $0$ in un punto. Allora il morfismo è liscio lì, per il @lem:smo-minor.

Quindi esaminiamo le carte. Nella carta $z = 1$ le derivate parziali sono $2x$ e $2y$. Per $p \ge 5$ e in caratteristica $0$ si annullano solo nell'origine, e lì $-3 \neq 0$. Per $p = 3$ si annullano nell'origine, e questo punto appartiene alla conica. Nella carta $x = 1$ l'equazione è $1 + y^2 - 3z^2 = 0$ con derivate parziali $2y$ e $-6z$. Per $p = 3$ entrambe si annullano per $y = 0$, ma allora $1 = 0$. Per $p \ge 5$ entrambe si annullano solo per $y = z = 0$, e $1 \neq 0$. La carta $y = 1$ è identica.

Per $p = 2$ l'equazione è $(x + y + z)^2 = 0$. La fibra non è ridotta in nessun punto, quindi non è liscia in nessun punto. Quindi $2$ e $3$ sono i primi cattivi di $X$ e della parte affine. I punti in cui $X \to \operatorname{Spec}\mathbb{Z}$ non è liscio sono tutti i punti della fibra sopra $2$, e il punto $(0 : 0 : 1)$ sopra $3$.
:::

::: solution exr:smo-etale-field
Un'unione disgiunta come nell'esercizio è étale per l'@ex:smo-etale, ed è di tipo finito.

Sia $X$ étale di tipo finito su $k$. Per la @prop:smo-unramified ogni anello locale $\mathcal{O}_{X,x}$ è un campo, precisamente $\kappa(x)$, ed è finito e separabile su $k$. Sia $U = \operatorname{Spec} B$ un aperto affine. L'anello $B$ è noetheriano e ogni ideale primo è massimale, poiché tutti gli anelli locali sono campi. Quindi $B$ è artiniano e per il @thm:nart-structure è un prodotto finito dei suoi anelli locali $B_i = \kappa(x_i)$. Quindi $U$ è uno spazio discreto finito. Poiché $X$ è unione di un numero finito di aperti di questo tipo, anche $X$ è uno spazio discreto finito. Quindi è unione disgiunta dei suoi punti $\operatorname{Spec}\kappa(x)$.
:::

::: hint exr:smo-composition
Innanzitutto fai coincidere gli aperti affini per $f$ e $g$ su $Y$. Poi unisci le due presentazioni in una sola. La matrice jacobiana ha un blocco di zeri.
:::

::: solution exr:smo-composition
*Insiemi affini comuni.* Sia $y = f(x)$. Esiste un aperto affine $\operatorname{Spec} B \ni y$ in $Y$ con $B$ standard liscio su un anello $A$, dove $\operatorname{Spec} A \subseteq S$. Esiste un aperto affine $\operatorname{Spec} B' \ni y$ e un aperto affine $\operatorname{Spec} C' \ni x$ su di esso con $C'$ standard liscio su $B'$. Per la parte 3 della @prop:schm-basis esiste un aperto $W \ni y$ nell'intersezione che è elementare in entrambi. Quindi $W = \operatorname{Spec} B_b = \operatorname{Spec} B'_{b'}$ per opportuni $b \in B$ e $b' \in B'$. Per il @lem:smo-minor l'anello $B_b$ è standard liscio su $A$. Il cambio di base $C = C'_{b'}$ è standard liscio su $B'_{b'} = B_b$, e $x \in \operatorname{Spec} C$. Quindi possiamo scrivere $B$ al posto di $B_b$.

*Una presentazione.* Sia $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ e $C = B[y_1, \dots, y_m]/(g_1, \dots, g_q).$ Solleva i coefficienti degli $g_i$ a polinomi in $A[x_1, \dots, x_n].$ Questo dà $G_i \in A[x_1, \dots, x_n, y_1, \dots, y_m]$ e
$$ C = A[x_1, \dots, x_n, y_1, \dots, y_m]/(f_1, \dots, f_r, G_1, \dots, G_q) . $$
Prendi il minore delle variabili $x_1, \dots, x_r, y_1, \dots, y_q$. Gli $f_i$ non contengono i $y_j$, quindi la matrice è
$$ \begin{pmatrix} \partial f_i/\partial x_j & 0 \\ \partial G_i/\partial x_j & \partial G_i/\partial y_j \end{pmatrix} . $$
Il suo determinante è il prodotto dei due minori dati, quindi è un'unità in $C$. Quindi $C$ è liscia standard su $A$. La dimensione relativa è $(n + m) - (r + q) = (n - r) + (m - q)$.
:::

::: solution exr:smo-product-map
La sorgente è $\operatorname{Spec} k[t][x, y]/(xy - t)$ su $\operatorname{Spec} k[t]$ e le derivate sono $y$ e $x$. Fuori dall'origine una di queste non è $0$. Quindi $m$ è liscia lì di dimensione relativa $2 - 1 = 1$ (@lem:smo-minor). Nell'origine la fibra di $\Omega$ ha dimensione $2$. Se $m$ fosse liscia nell'origine, allora $\Omega$ sarebbe libera intorno ad essa, di rango $2$. Ma ogni intorno dell'origine contiene altri punti, e lì il rango è $1$. Quindi $m$ non è liscia nell'origine.

Per $x^2y$ le derivate sono $2xy$ e $x^2$. Se $x \neq 0$ in un punto, allora il morfismo è regolare lì di dimensione relativa $1$. Se $x = 0$, entrambe le derivate sono $0$ e il rango di $\Omega$ è $2$. Ogni intorno di un tale punto contiene punti con $x \neq 0$, dove il rango è $1$. Come prima, il morfismo non è regolare lì. Quindi è regolare esattamente su $D(x)$, in ciascuna caratteristica.
:::

::: solution exr:smo-products
1. Le proiezioni forniscono morfismi da $p^\ast\Omega_{X/S}$ e $q^\ast\Omega_{Y/S}$ in $\Omega_{X \times_S Y/S}$ (@prop:smo-sheaf-rules), quindi forniscono un morfismo dalla somma. È sufficiente mostrare che è un isomorfismo sugli aperti affini $\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} C$, che ricoprono il prodotto. Sia $B = A[x_i]/(f_j)$ e $C = A[y_l]/(g_m)$ con qualsiasi insieme di variabili ed equazioni. Allora $B \otimes_A C = A[x_i, y_l]/(f_j, g_m)$. Per la @prop:smo-jacobian il suo modulo delle differenziali ha generatori $dx_i$, $dy_l$ e relazioni $df_j = 0$, $dg_m = 0$. Le prime relazioni contengono solo i $dx_i$, e le seconde solo i $dy_l$. Quindi il modulo è la somma di $\Omega_{B/A} \otimes_A C$ e $B \otimes_A \Omega_{C/A}$.
2. Il prodotto è liscio su $k$ di dimensione relativa $a + b$ (@prop:smo-permanence). Applica il @lem:smo-det alla somma nella parte 1. Il pullback di un determinante è il determinante del pullback, poiché una base va in una base. Questo dà $\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$. Per $\mathbb{P}^1_k \times \mathbb{P}^1_k$ otteniamo $p^\ast\mathcal{O}(-2) \otimes q^\ast\mathcal{O}(-2)$.
:::

::: solution exr:smo-lean
Il nome `Ω[S⁄R]` è la notazione di Mathlib per `KaehlerDifferential R S`. La base delle differenziali delle variabili è `KaehlerDifferential.mvPolynomialBasis`.

```lean
import Mathlib.RingTheory.Kaehler.Polynomial

open KaehlerDifferential in
example (R I : Type*) [CommRing R] :
    Module.Free (MvPolynomial I R) (Ω[MvPolynomial I R⁄R]) :=
  Module.Free.of_basis (KaehlerDifferential.mvPolynomialBasis R I)
```
```

Su carta: una derivazione $D$ di $B = R[x_i : i \in I]$ su $R$ a valori in un modulo $M$ è determinata dagli elementi $D(x_i)$, e ogni scelta di elementi $m_i \in M$ si realizza, con $D(f) = \sum_i (\partial f/\partial x_i)\,m_i$. Così il modulo libero con base $dx_i$ ha la proprietà universale di $\Omega_{B/R}$. Questa è la @prop:smo-jacobian senza equazioni, e $I$ può essere infinito.
:::

::: solution exr:smo-fifty
1. Il programma (o il numero nella parte 2) dà i primi cattivi. Per esempio, $a = -1$, $b = 0$ dà $37$, e $a = 2$, $b = 3$ dà $5, 7, 29$. Il primo $3$ è brutto per le $10$ curve con $a = 0$ e per nessun'altra curva. Esattamente $18$ curve hanno un solo primo cattivo. Il primo cattivo più grande è $36899$, per $a = -1$ e $b = 9$.

2. La derivata di $g = y^2 + y - x^3 - ax - b$ rispetto a $y$ è $2y + 1$. Per $p = 2$ vale $1$, quindi $2$ non è mai un cattivo. Il numero $64a^3 + 27(4b + 1)^2$ è dispari, quindi l'affermazione vale per $p = 2$. Sia $p$ dispari e poni $c = 4b + 1$. Un punto singolare ha $y = -1/2$, e $4g = (2y + 1)^2 - (4x^3 + 4ax + c)$. Quindi $x$ è radice di $h = 4x^3 + 4ax + c$ e della derivata $3x^2 + a = h'/4$. Viceversa ogni radice comune dà un punto singolare. Quindi $p$ è cattivo esattamente quando $h$ ha una radice multipla su $\overline{\mathbb{F}}_p$. Questo significa che il discriminante di $h/4 = x^3 + ax + c/4$ è $0$. Per A5, la @prop:cgal-cubic-formula, vale $-4a^3 - 27(c/4)^2 = -(64a^3 + 27c^2)/16$. Questa formula è un'identità a coefficienti interi, quindi vale in ogni caratteristica.
:::

::: hint exr:smo-open-diagonal
Nella parte 1 dimostra che l'ideale della diagonale è di tipo finito e usa il lemma di Nakayama. Nella parte 2 trova un lifting tale che $J = J^2$.
:::

::: solution exr:smo-open-diagonal
*Osservazione.* Sia $i : Z \to O$ un'immersione chiusa il cui ideale $\mathcal{I}$ è di tipo finito con $\mathcal{I} = \mathcal{I}^2$ in ogni punto di $i(Z)$. Allora $i$ è un'immersione aperta. Infatti sia $z \in i(Z)$. La fibra di $\mathcal{I}$ in $z$ è $\mathcal{I}_z/\mathfrak{m}_z\mathcal{I}_z$, e $\mathcal{I}_z = \mathcal{I}_z^2 \subseteq \mathfrak{m}_z\mathcal{I}_z$. Quindi la fibra è $0$. Per la @prop:qcoh-nakayama, $\mathcal{I} = 0$ su un intorno aperto $V$ di $z$. Quindi $V \subseteq i(Z)$, e $i$ è un isomorfismo sopra $V$. Quindi $i(Z)$ è aperto, e $i$ è un isomorfismo su questo sottoschema aperto.

1. Sia $\Delta$ un'immersione chiusa in il sottoschema aperto $O$ di $X \times_S X$, con l'ideale $\mathcal{I}$. L'insieme $\Delta(X)$ è ricoperto dagli insiemi $\operatorname{Spec} B \otimes_A B$, dove $B$ è generato da un numero finito di elementi $b_1, \dots, b_n$ su $A$. Lì l'ideale $I$ è generato da tutti i $\delta(b)$, come nella dimostrazione della @prop:smo-diagonal. La formula per $\delta(bb')$ mostra che $\delta(b_1), \dots, \delta(b_n)$ sono sufficienti. Quindi $\mathcal{I}$ è di tipo finito vicino a $\Delta(X)$. Se $f$ è non ramificata, allora $\mathcal{I}/\mathcal{I}^2 = \Omega_{X/S} = 0$, cioè $I = I^2$ su questi insiemi. Per l'osservazione $\Delta$ è un'immersione aperta. Viceversa, se $\Delta$ è un'immersione aperta, possiamo prendere $O = \Delta(X)$ e $\mathcal{I} = 0$. Quindi $\Omega_{X/S} = 0$.
2. Sia $\operatorname{Spec} B \subseteq X$ affine e aperto, e sia $\operatorname{Spec} B/J$ la sua controimmagine in $Y$. Un morfismo étale è localmente di presentazione finita, quindi $J$ è finitamente generato (@prop:mph-presentation). Considera il quadrato di prova con $T_0 = \operatorname{Spec} B/J$ e $T = \operatorname{Spec} B/J^2$, con l'identità $T_0 \to \operatorname{Spec} B/J$ e l'inclusione $T \to \operatorname{Spec} B$. Per il @thm:smo-lifting esiste un sollevamento $T \to Y$ sopra $X$. È un omomorfismo di $B$-algebre $B/J \to B/J^2$. Quindi $J$ agisce come $0$ su $B/J^2$, e $J = J^2$. Per l'osservazione $i$ è un'immersione aperta.
:::

::: solution exr:smo-etale-maps
*Presentazione finita.* Possiamo prendere $S = \operatorname{Spec} A$, $Y = \operatorname{Spec} B$ e $X = \operatorname{Spec} C$. Siano $b_1, \dots, b_m$ generatori di $B$ su $A$ e $c_1, \dots, c_n$ generatori di $C$ su $A$. La suriezione $A[y_1, \dots, y_m, x_1, \dots, x_n] \to C$ con $y_i \mapsto h^\flat(b_i)$ e $x_j \mapsto c_j$ ha nucleo finitamente generato (@prop:mph-presentation). Le immagini dei generatori generano il nucleo di $B[x_1, \dots, x_n] \to C$. Quindi $h$ è localmente di presentazione finita.

*Lifting.* Sia dato un quadrato di prova per $h$: $u : T_0 \to X$ e $v : T \to Y$ con $v|_{T_0} = h \circ u$. Componiamo $v$ con $Y \to S$. Poiché $X$ è étale su $S$, esiste un unico $S$-morfismo $w : T \to X$ con $w|_{T_0} = u$. Dobbiamo dimostrare che $h \circ w = v$. Entrambi sono $S$-morfismi $T \to Y$ con restrizione $h \circ u$ a $T_0$. Poiché $Y$ è non diramato su $S$, sono uguali. Quindi $w$ è un lifting per $h$. Un altro lifting per $h$ è anch'esso un lifting su $S$, quindi coincide con $w$. Per la parte 3 del @thm:smo-lifting, $h$ è étale.

Da $Y$ abbiamo usato solo che è non ramificata su $S$.
:::

::: solution exr:smo-not-reduced
Sia $\theta = t^{1/p}$ e $K = k(\theta)$. Il polinomio $u^p - t$ è irriducibile su $k$ (A5, @ex:sepn-xp-t), quindi $k[u]/(u^p - t) = K$.

1. Su $U$ poni $u = x/y$. Allora $U = \operatorname{Spec} k[u, y, 1/y]/(u^p - t) = \operatorname{Spec} K[y, 1/y]$. Questo è una localizzazione di un dominio a ideali principali. L'anello locale nel punto generico è il campo $K(y)$. Negli altri punti è l'anello $K[y]_{(h)}$ con $h$ irriducibile monico $h \neq y$, un anello di valutazione discreta. Quindi $U$ è regolare di dimensione $1$. All'origine sia $\mathfrak{m} = (x, y)$ nell'anello locale del piano. L'equazione $x^p - ty^p$ appartiene a $\mathfrak{m}^p \subseteq \mathfrak{m}^2$ e non è $0$. Quindi $X$ non è regolare lì (@cor:rlr-hypersurface).
2. Abbiamo $U \times_k \operatorname{Spec} k' = \operatorname{Spec} k'[u, y, 1/y]/((u - \theta)^p)$. La funzione $u - \theta$ è nilpotente e non è $0$. Quindi lo schema non è ridotto. Entrambe le derivate di $x^p - ty^p$ sono $0$. Quindi $\Omega_{X/k}$ è libero di rango $2$. Ma $X$ è una curva nel piano, di dimensione $1$. Per il @thm:smo-regular, $X$ non è liscia su $k$ in nessun punto.
3. Nella carta $z = 1$ l'anello è $k[x, y]/(x^p + sy^p + t)$. È una localizzazione di
$$ \mathbb{F}_p[s, t, x, y]/(t + x^p + sy^p) \cong \mathbb{F}_p[s, x, y] , $$
perché si invertono solo gli elementi non nulli di $\mathbb{F}_p[s, t]$. L'anello dei polinomi è regolare (@prop:rlr-polynomial), e lo sono anche le sue localizzazioni. Nella carta $y = 1$ si risolve $x^p + s + tz^p = 0$ rispetto a $s$ nello stesso modo. Un punto esterno a entrambe le carte avrebbe $y = z = 0$, quindi $x^p = 0$, e non esiste nessuno. Quindi la curva è regolare. In ogni carta entrambe le derivate sono $0$, quindi $\Omega$ ha rango $2$. La dimensione è $1$, e la curva non è liscia su $k$ in nessun punto.
:::

::: hint exr:smo-section
Negli insiemi affini la sezione è un omomorfismo $B \to A$. Che cosa dice l'@eq:smo-second per $A \to B \to A$?
:::

::: solution exr:smo-section
Scegli gli aperti affini $\operatorname{Spec} B \ni x$ in $X$ e $\operatorname{Spec} A \ni s$ in $S$ tali che $B$ sia liscia standard su $A$. L'insieme $\sigma^{-1}(\operatorname{Spec} B) \cap \operatorname{Spec} A$ è un intorno aperto di $s$, quindi contiene qualche $D(a) \ni s$ con $a \in A$. Sostituisci $A$ con $A_a$ e $B$ con $B_a$. Ora $\sigma$ manda $\operatorname{Spec} A$ in $\operatorname{Spec} B$. Se $\sigma(s') \in \operatorname{Spec} B$, allora $s'$ è la sua immagine in $\operatorname{Spec} A$. Quindi $\sigma(S) \cap \operatorname{Spec} B$ è lo schema chiuso della suriezione $\sigma^\flat : B \to A$. Sia $J$ il suo nucleo. Per $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ e $a_i = \sigma^\flat(x_i)$ è generato da $x_1 - a_1, \dots, x_n - a_n$.

Usiamo @eq:smo-second per $A \to B \to B/J = A$. L'applicazione strutturale $A \to B \to B/J^2$ è una sezione di $B/J^2 \to A$. Quindi $\beta$ è iniettiva e la sua immagine è una somma diretta. Poiché $\Omega_{A/A} = 0$, l'applicazione
$$ \beta : J/J^2 \to A \otimes_B \Omega_{B/A}, \qquad g \mapsto 1 \otimes dg , $$
è un isomorfismo. Considera il prodotto tensoriale con $\kappa(s) = \kappa(x)$. Otteniamo un isomorfismo $J \otimes_B \kappa(x) \to \Omega_{X/S} \otimes \kappa(x)$ di spazi vettoriali di dimensione $d$. Scegli $g_1, \dots, g_d \in J$ le cui classi formano una base di $J \otimes_B \kappa(x)$. Per la @prop:qcoh-nakayama esse generano $J$ intorno a $x$. Le loro differenziali formano una base di $\Omega_{X/S} \otimes \kappa(x)$, quindi per il @thm:smo-etale-local sono coordinate étale intorno a $x$. Scegli per $U$ un aperto su cui valgano entrambe le condizioni.
:::

::: solution exr:smo-dense
1. L'insieme è aperto per la @def:smo-smooth. Sia $V \subseteq X$ un aperto non vuoto e sia $\operatorname{Spec} B \subseteq V$ affine e non vuoto. Sia $\eta$ un primo minimale di $B$. L'anello locale $B_\eta$ ha un solo ideale primo ed è ridotto, quindi il suo ideale massimale è $0$. Quindi $\mathcal{O}_{X,\eta}$ è un campo e $X$ è regolare in $\eta$. Poiché $k$ è perfetta, $X$ è liscia in $\eta$ (@thm:smo-regular). Quindi $V$ contiene un punto liscio.
2. Prendi $\operatorname{Spec} k[x, y]/(x^p - t)$ con $k = \mathbb{F}_p(t)$. Questo è $\operatorname{Spec} K[y]$ con il campo $K = k(t^{1/p})$, quindi è ridotto e persino regolare, di dimensione $1$. Entrambe le derivate parziali di $x^p - t$ sono nulle, quindi $\Omega$ ha rango $2$ in ogni punto. Per il @thm:smo-regular lo schema è liscio su $k$ in nessun punto.
:::

::: hint exr:smo-minkowski
Nella parte 1 l'anello locale di $\mathbb{Z}[x_1, \dots, x_n]$ ha dimensione $n + 1$ e il suo ideale massimale è generato da $p$ e dalle $n$ equazioni. Nella parte 3 considera il discriminante di $K$.
:::

::: solution exr:smo-minkowski
1. L'immagine di un punto chiuso mediante un morfismo finito è chiusa (@prop:mph-finite-closed), quindi $x$ sta sopra un primo $p$. Per la @def:smo-smooth abbiamo $\mathcal{O}_{X,x} = R/(f_1, \dots, f_n)$, dove $R$ è l'anello locale di $P = \mathbb{Z}[x_1, \dots, x_n]$ in un ideale massimale $\mathfrak{n}$ con $p \in \mathfrak{n}$. L'anello $R$ è regolare (@prop:rlr-polynomial). L'ideale $\mathfrak{n}/(p)$ di $\mathbb{F}_p[x_1, \dots, x_n]$ ha altezza $n$ (@prop:rlr-polynomial-local), e $(0) \subset (p)$ è un passo in più. Quindi $\dim R \ge n + 1$.

Per la @prop:smo-unramified l'ideale massimale di $\mathcal{O}_{X,x}$ è generato da $p$. Quindi l'ideale massimale di $R$ è generato dagli $n + 1$ elementi $p, f_1, \dots, f_n$. Quindi $\dim R = n + 1$ e questi elementi costituiscono un sistema regolare di parametri. Per la @prop:rlr-quotient, $\mathcal{O}_{X,x}$ è regolare di dimensione $1$. Quindi è un anello di valutazione discreta (@prop:rlr-dimension-one), con ideale massimale $(p)$.
2. Poiché $f$ è finita, $X = \operatorname{Spec} B$, dove $B$ è un $\mathbb{Z}$-modulo finitamente generato. Ogni anello locale di $B$ è una localizzazione di un anello locale in un punto chiuso. Quindi tutti gli anelli locali sono domini. Poiché $X$ è connesso, noetheriano e non vuoto, è integro, come nella domanda 2 del @chk:smo-regular. Quindi $B$ è un dominio. Per la parte 1 ogni primo $p$ sotto un punto chiuso non è $0$ in $B$. Se un primo $q$ fosse $0$ in $B$, allora tutti i giacerebbero sopra $q$, e questa è una contraddizione. Quindi $\mathbb{Z} \subseteq B$, e il campo delle frazioni $K$ di $B$ è un'estensione finita di $\mathbb{Q}$. Gli anelli locali di $B$ negli ideali massimali sono integralmente chiusi, quindi $B$ è integralmente chiuso (@prop:intx-normal-local). È inoltre intero su $\mathbb{Z}$. Quindi $B = \mathcal{O}_K$. Per la parte 1 nessun primo $p$ è ramificato in $K$: gli ideali massimali di $\mathcal{O}_K$ sopra $p$ compaiono con esponente $1$ in $p\,\mathcal{O}_K$.
3. Questa è la parte di teoria dei numeri. Il teorema di Minkowski afferma che il discriminante $d_K$ di un campo di numeri $K \neq \mathbb{Q}$ soddisfa $\lvert d_K\rvert > 1$ [@minkowski1891] (T2, @thm:geon-ramified-prime). Per il teorema di Dedekind ogni divisore primo di $d_K$ è ramificato in $K$ (T2, @thm:ramk-discriminant). Quindi $K = \mathbb{Q}$ e $B = \mathbb{Z}$, e $f$ è un isomorfismo.
:::
