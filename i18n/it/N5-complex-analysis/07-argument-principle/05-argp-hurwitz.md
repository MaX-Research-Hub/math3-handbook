---
title: Il teorema di Hurwitz
source: content/N5-complex-analysis/07-argument-principle/05-argp-hurwitz.md
source_hash: "08911af2"
translator: agent
reviewed_by: ""
---

Per il @thm:cif-weierstrass, un limite localmente uniforme di funzioni olomorfe è olomorfo. Il teorema di Hurwitz aggiunge che gli zeri del limite sono i limiti degli zeri. Un limite di funzioni prive di zeri non ha zeri, a meno che non sia $0$, e un limite di funzioni iniettive è iniettivo, a meno che non sia costante.

## Il teorema

::: theorem thm:argp-hurwitz (Teorema di Hurwitz)
Sia $U$ una regione e siano $f_n$ olomorfe su $U$ con $f_n \to f$ localmente uniformemente su $U$ (@def:cif-locally-uniform). Supponi che $f$ non sia identicamente $0$.

1. Se $\bar D(a, r) \subseteq U$ e $f$ non ha zeri su $C(a, r)$, allora esiste $N$ tale che per $n \ge N$ le funzioni $f_n$ e $f$ hanno lo stesso numero di zeri in $D(a, r)$, contati con i loro ordini.
2. Se nessuna $f_n$ ha uno zero in $U$, allora $f$ non ha zeri in $U$.
:::

::: proof
Punto 1. Il limite $f$ è olomorfa per il @thm:cif-weierstrass. La circonferenza è compatta e $|f|$ è continua e positiva su di essa, quindi $\delta = \min_{C(a, r)} |f| > 0$. La convergenza è uniforme sulla circonferenza, quindi esiste $N$ tale che $|f_n(z) - f(z)| < \delta \le |f(z)|$ per $z \in C(a, r)$ e $n \ge N$. Per il @thm:argp-rouche, $f_n$ e $f$ hanno lo stesso numero di zeri in $D(a, r)$.

Punto 2. Supponi che $f(a) = 0$. Poiché $f$ non è identicamente $0$ nella regione $U$, i suoi zeri sono isolati (@prop:cif-zeros-isolated), quindi esiste $r > 0$ tale che $\bar D(a, r) \subseteq U$ e $f$ non ha zeri su $\bar D(a, r)$ tranne $a$. Per il punto 1, $f_n$ ha uno zero in $D(a, r)$ per $n$ sufficientemente grande, una contraddizione.
:::

::: lean thm:argp-hurwitz
:::

Chiamiamo il @thm:argp-hurwitz **teorema di Hurwitz**. Il punto 1 con $r$ piccolo dice che gli zeri di $f_n$ convergono agli zeri di $f$, e che ogni zero di $f$ attira tanti zeri di $f_n$ quanti è il suo ordine.

::: example ex:argp-hurwitz-examples (Le ipotesi sono necessarie)
Le funzioni $f_n(z) = z^2 + 1/n$ hanno i due zeri semplici $\pm i/\sqrt n$ e convergono a $z^2$, che ha uno zero di ordine $2$ in $0$. Entrambi gli zeri di $f_n$ tendono a $0$, come dice il punto 1. Le funzioni $f_n(z) = e^{z}/n$ non hanno zeri e convergono a $0$, quindi l'eccezione $f = 0$ nel punto 2 è necessaria. Sulla retta reale il teorema non vale: $x^2 + 1/n$ non ha zeri reali e il suo limite $x^2$ ne ha uno.
:::

## Limiti di funzioni iniettive

::: corollary cor:argp-univalent-limits (Limiti di funzioni iniettive) {lean="none: needs the theorem of Hurwitz on a region without one point and the connectedness of that region, which Mathlib does not have"}
Sia $U$ una regione e siano $f_n$ iniettive su $U$ con $f_n \to f$ localmente uniformemente su $U$. Allora $f$ è iniettiva oppure costante.
:::

::: proof
Supponi che $f$ non sia costante e che $f(z_1) = f(z_2)$ con $z_1 \ne z_2$. Le funzioni $g_n = f_n - f_n(z_1)$ convergono localmente uniformemente a $g = f - f(z_1)$, che non è identicamente $0$ e si annulla in $z_2$. Scegli $r < |z_2 - z_1|$ con $\bar D(z_2, r) \subseteq U$ e nessun zero di $g$ su $C(z_2, r)$. Per il @thm:argp-hurwitz, $g_n$ ha uno zero $w_n$ in $D(z_2, r)$ per $n$ sufficientemente grande. Allora $f_n(w_n) = f_n(z_1)$ e $w_n \ne z_1$, il che contraddice l'iniettività di $f_n$.
:::

Il caso costante si presenta davvero: $f_n(z) = z/n$ è iniettiva su $\mathbb{C}$ e converge a $0$. Il Capitolo 10 usa il @cor:argp-univalent-limits per dimostrare che un limite di applicazioni iniettive di una regione nel disco unitario è di nuovo iniettivo, il passaggio che rende possibile il teorema di rappresentazione conforme di Riemann.

## Le somme parziali della serie esponenziale

Sia $s_n(z) = \sum_{k = 0}^{n} z^k/k!$. Per il teorema fondamentale dell'algebra, $s_n$ ha $n$ zeri. Le somme parziali convergono a $e^{z}$ uniformemente su ogni disco, e $e^{z}$ non ha zeri. Fissa $R > 0$ e applica il punto 1 del @thm:argp-hurwitz a $D(0, R)$: per $n$ sufficientemente grande, $s_n$ non ha zeri in $D(0, R)$. Quindi gli zeri di $s_n$ tendono all'infinito.

Tendono all'infinito con una velocità dell'ordine di $n$. Scrivi gli zeri di $s_n$ come $n z$. Nel 1924 Szegő dimostrò che i punti $z$ si accumulano sulla curva
$$ |z e^{1 - z}| = 1 , \qquad |z| \le 1 , $$ {#eq:argp-szego}
e che ogni punto di questa curva è un loro punto limite. La @fig:argp-szego mostra gli zeri riscalati per tre valori di $n$.

::: figure fig:argp-szego {fig=n5-argp-szego width=0.55}
Gli zeri di $s_n(nz)$ per $n = 10$, $20$ e $40$, e la curva $|z e^{1 - z}| = 1$, $|z| \le 1$. Gli zeri riscalati stanno all'esterno della curva e le si avvicinano al crescere di $n$: entro $0.18$ per $n = 10$ ed entro $0.1$ per $n = 40$.
:::

Un ragionamento informale spiega la curva. Per $|z| < 1$, $s_n(nz)$ è $e^{nz}$ meno una coda della grandezza del termine $(nz)^n/n!$. Per la formula di Stirling, il rapporto tra la coda e $|e^{nz}|$ è circa $|z e^{1 - z}|^n$, quindi i due possono cancellarsi solo dove $|z e^{1 - z}|$ è vicino a $1$. L'@exr:argp-szego lo rende preciso.

::: check chk:argp-hurwitz
1. Dimostra che $f_n(z) = \cos(z/n)$ non ha zeri in $D(0, R)$ per $n > 2R/\pi$, e spiega il risultato con il @thm:argp-hurwitz.
2. Sia $f_n(z) = z^3 - 3z/n$ su $\mathbb{D}$. Trova gli zeri di $f_n$ e quelli del limite, e verifica il punto 1 del @thm:argp-hurwitz su $D(0, 1/2)$.
3. Il limite delle funzioni iniettive $f_n(z) = z + z^2/n$, $n \ge 2$, su $\mathbb{D}$ è iniettivo?
:::
