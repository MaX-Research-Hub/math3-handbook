---
title: Radici quadrate e limiti di applicazioni iniettive
source: content/N5-complex-analysis/10-riemann-mapping/03-rmt-roots.md
source_hash: "c396e8e3"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema di rappresentazione conforme usa due strumenti oltre al teorema di Montel. Il primo è la radice quadrata di una funzione senza zeri, che trasforma un'applicazione iniettiva in una la cui immagine esclude un disco. Il secondo controlla i limiti di applicazioni iniettive nel disco.

## Radici quadrate

::: proposition prop:rmt-square-root (Radici quadrate di applicazioni iniettive)
Sia $U$ una regione semplicemente connessa e sia $f$ olomorfa su $U$ senza zeri. Esiste allora una funzione olomorfa $h$ su $U$ tale che $h^2 = f$. Se $f$ è iniettiva, allora $h$ è iniettiva e gli insiemi $h(U)$ e $-h(U)$ non si intersecano.
:::

::: proof
La radice $h$ esiste per il @cor:cint-log-simply-connected con $m = 2$. Sia $f$ iniettiva. Se $h(z_1) = h(z_2)$ oppure $h(z_1) = -h(z_2)$, allora $f(z_1) = h(z_1)^2 = h(z_2)^2 = f(z_2)$, quindi $z_1 = z_2$. Nel secondo caso ciò dà $h(z_1) = -h(z_1)$, quindi $h(z_1) = 0$ e $f(z_1) = 0$, che è escluso. Dunque $h$ è iniettiva e nessun valore di $h$ è l'opposto di un altro valore.
:::

::: lean prop:rmt-square-root
:::

La seconda affermazione è quella utile. L'insieme $h(U)$ è aperto per il teorema dell'applicazione aperta (@thm:argp-open-mapping), quindi contiene un disco $D(h(a), \rho)$ per ogni $a \in U$. Allora $-h(U)$ contiene $D(-h(a), \rho)$ e $h(U)$ esclude questo disco. La @fig:rmt-square-root mostra la situazione per una regione a forma di lettera C.

::: figure fig:rmt-square-root {fig=n5-rmt-square-root width=1}
(a) La regione $U = \{ \frac12 < |z| < 2 , \ |\arg z| < \frac{5\pi}{6} \}$, che esclude $0$, e il punto $b = 1$. (b) L'immagine $V$ di $U$ tramite la radice quadrata principale, e $-V$. Non si intersecano, quindi $V$ esclude il disco di centro $-1$ e raggio $\rho = 1 - \frac{1}{\sqrt 2}$, disegnato tratteggiato.
:::

## Limiti di applicazioni iniettive

Per una regione $U$ e un punto $a \in U$ sia
$$ \mathcal{S}_a = \{ g \in H(U) : g \text{ è iniettiva}, \ g(U) \subseteq \mathbb{D}, \ g(a) = 0 \} . $$ {#eq:rmt-family}
Questa è la famiglia nella quale la dimostrazione del teorema di rappresentazione conforme cerca la propria applicazione. I suoi elementi sono limitati in modulo da $1$, quindi è normale per il teorema di Montel. Il teorema seguente ne trova i limiti.

::: theorem thm:rmt-injective-limit (Limiti nella famiglia) {lean="none: rests on cor:argp-univalent-limits"}
Sia $U$ una regione, $a \in U$ e sia $g_n \in \mathcal{S}_a$ convergente localmente uniformemente a $g$. Allora o $g \in \mathcal{S}_a$ o $g$ è la funzione costante $0$. Dunque la chiusura di $\mathcal{S}_a$ in $H(U)$ è $\mathcal{S}_a \cup \{ 0 \}$.
:::

::: proof
Il limite $g$ è olomorfo, con $g(a) = \lim g_n(a) = 0$ e $|g| \le 1$ su $U$. Per il @cor:argp-univalent-limits, che deriva dal teorema di Hurwitz, $g$ è iniettiva oppure costante. Se è costante, è la costante $g(a) = 0$. Se è iniettiva, non è costante, quindi per il principio del modulo massimo (@thm:cif-maximum-modulus) $|g|$ non raggiunge il suo valore massimo in $U$. Un punto con $|g(z)| = 1$ lo raggiungerebbe, quindi $|g| < 1$ su $U$ e $g \in \mathcal{S}_a$.
:::

La costante $0$ si presenta davvero: $g_n(z) = z/n$ appartiene a $\mathcal{S}_0$ per $U = \mathbb{D}$ e $g_n \to 0$. Per tenere il limite lontano da $0$ la dimostrazione usa la derivata in $a$. Se $|g_n'(a)| \ge c > 0$ per ogni $n$, allora $|g'(a)| \ge c$ per il teorema di Weierstrass, quindi $g$ non è costante e $g \in \mathcal{S}_a$.

::: check chk:rmt-roots
Sia $U = \mathbb{C} \setminus (-\infty, 0]$ e $f(z) = z$. Indica una radice quadrata $h$ di $f$ su $U$, descrivi $h(U)$ e $-h(U)$ e determina il più grande disco di centro $-1$ che $h(U)$ esclude.
:::
