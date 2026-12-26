---
title: Caratteri di Brauer
source: content/A8-representations-of-finite-groups/11-modular-representations/04-modr-brauer.md
source_hash: "62d322ae"
translator: agent
reviewed_by: ""
---

La traccia di un $k[G]$-modulo è un invariante povero in caratteristica $p$. Per esempio, la traccia di $1$ su $k^p$ è $0$. Brauer sollevò gli autovalori a $\mathbb{C}$ e li sommò lì.

## Sollevamento delle radici dell'unità

Sia $|G| = n = p^am$ con $p \nmid m$, e sia $\zeta = e^{2\pi i/n}$. Sia $P$ il polinomio monico di minimo grado su $\mathbb{Q}$ tale che $P(\zeta) = 0$. Per la @prop:bpq-rational ha coefficienti interi. Sia $f$ un fattore irriducibile monico di $P$ modulo $p$, e sia $F = \mathbb{F}_p[x]/(f)$. Fissiamo questa scelta per il resto del capitolo.

Ogni elemento di $\mathbb{Z}[\zeta]$ è $h(\zeta)$ per un certo $h \in \mathbb{Z}[x]$. Poniamo $\theta(h(\zeta)) = \bar h(\bar x)$, dove $\bar h$ è $h$ modulo $p$ e $\bar x$ è la classe di $x$ in $F$. Questa definizione è ben posta. Se $h(\zeta) = 0$, allora $P$ divide $h$, e poiché $P$ è monico il quoziente sta in $\mathbb{Z}[x]$. Quindi $f$ divide $\bar h$. Così $\theta: \mathbb{Z}[\zeta] \to F$ è un omomorfismo di anelli suriettivo. Sia $\mathfrak{p}$ il suo nucleo, e sia $R$ l'insieme dei $a/b$ con $a, b \in \mathbb{Z}[\zeta]$ e $b \notin \mathfrak{p}$. Allora $\theta(a/b) = \theta(a)/\theta(b)$ estende $\theta$ a $R$.

Sia $\mu_m$ il gruppo delle radici $m$-esime dell'unità complesse. Allora $\theta$ è iniettiva su $\mu_m$. Infatti, $\prod_{j=1}^{m-1}(1 - \zeta_m^j) = m$, il valore in $1$ di $(x^m - 1)/(x - 1)$, dove $\zeta_m = \zeta^{p^a}$. Poiché $\theta(m) \ne 0$, nessun fattore $1 - \zeta_m^j$ sta in $\mathfrak{p}$, quindi $\theta(\zeta_m^i) \ne \theta(\zeta_m^{i+j})$ per $0 < j < m$. Così $F$ ha $m$ radici distinte di $x^m - 1$, le immagini $\theta(\mu_m)$. Sia $\iota$ l'inversa di $\theta: \mu_m \to \theta(\mu_m)$.

Qui non serve che $p$ divida $|G|$. Per $|G| = 7$, $\Phi_7 \equiv (x^3 + x + 1)(x^3 + x^2 + 1)$ modulo $2$, in accordo con la @prop:irrt-cyclotomic-mod-q, poiché $2$ ha ordine $3$ modulo $7$. Con $f = x^3 + x + 1$ otteniamo $F = \mathbb{F}_8$, e $\iota$ manda $\bar x^j$ in $\zeta^j$ (@fig:modr-lift).

::: figure fig:modr-lift {fig=a8-modr-lift width=0.9}
Le sette radici di $x^7 - 1$ in $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$, scritte come vettori di bit, associate alle radici settime dell'unità sulla circonferenza secondo $\bar x^j \mapsto \zeta^j$.
:::

## Il carattere di Brauer

Sia $k$ un campo che contiene $F$. Sia $V$ un $k[G]$-modulo e sia $g$ un elemento $p$-regolare. L'ordine di $g$ divide $m$, quindi $\rho(g)$ è una radice di $x^m - 1$. Questo polinomio ha $m$ radici distinte in $F$. Quindi $\rho(g)$ è diagonalizzabile, con autovalori $\lambda_1, \dots, \lambda_d$ in $\theta(\mu_m)$.

::: definition def:modr-brauer-character (Carattere di Brauer)
Il **carattere di Brauer** di $V$ è la funzione $\varphi_V(g) = \iota(\lambda_1) + \dots + \iota(\lambda_d)$ sugli elementi $p$-regolari di $G$.
:::

::: lean def:modr-brauer-character
:::

È una funzione di classe con $\varphi_V(1) = \dim V$. Un sottomodulo $U$ dà una base in cui $\rho(g)$ è triangolare a blocchi, quindi $\varphi_V = \varphi_U + \varphi_{V/U}$. Così $\varphi_V$ è la somma dei caratteri di Brauer dei fattori di composizione. Un modulo su un sottocampo di $F$, come $\mathbb{F}_p$, richiede prima un'estensione degli scalari a $F$.

Per $G = C_7 = \langle g \rangle$ e $p = 2$, il modulo $F$, con $g$ che agisce come $\bar x$, dà $\varphi(g^j) = \zeta^j$. Lo stesso spazio $F$ su $\mathbb{F}_2$ è un $\mathbb{F}_2[G]$-modulo semplice di dimensione $3$. Su $F$, $g$ ha autovalori $\bar x$, $\bar x^2$ e $\bar x^4$, quindi $\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$. Il modulo è definito su $\mathbb{F}_2$, e il suo carattere di Brauer non è reale.

## Riduzione modulo $p$

Una rappresentazione $\rho: G \to \mathrm{GL}_d(\mathbb{C})$ può essere data da matrici con elementi in $R$. Questo si basa su due fatti che non dimostriamo [@serre1977, Parti II e III]. Primo, $\rho$ è equivalente a una rappresentazione su $\mathbb{Q}(\zeta)$. Secondo, lo spazio su $\mathbb{Q}(\zeta)$ ha allora una base che genera su $R$ un reticolo mandato in sé da $G$.

::: definition def:modr-reduction (Riduzione modulo $p$)
Sia $\rho$ con le sue matrici in $\mathrm{GL}_d(R)$. Allora $\bar\rho = \theta \circ \rho: G \to \mathrm{GL}_d(F)$ è una **riduzione modulo $p$** di $\rho$. Il suo modulo è $F^d$, oppure $k^d$ per $k \supseteq F$.
:::

::: lean def:modr-reduction
:::

::: proposition prop:modr-reduction-character (Il carattere di Brauer di una riduzione) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Per ogni $g$ $p$-regolare, $\varphi_{\bar\rho}(g) = \chi_\rho(g)$.
:::

::: proof
Il polinomio caratteristico di $\rho(g)$ è $c(x) = \prod_i(x - \varepsilon_i)$ con $\varepsilon_i \in \mu_m$, e i suoi coefficienti stanno in $R$. Applichiamo $\theta$ a essi. Poiché $\theta$ è un omomorfismo di anelli, il risultato è il polinomio caratteristico di $\bar\rho(g)$, ed è $\prod_i(x - \theta(\varepsilon_i))$. Quindi gli autovalori di $\bar\rho(g)$ sono i $\theta(\varepsilon_i)$, e $\varphi_{\bar\rho}(g) = \sum_i\varepsilon_i = \chi_\rho(g)$.
:::

Una rappresentazione ha molte forme su $R$, e le loro riduzioni possono non essere isomorfe. Per $C_2$ e $p = 2$, il modulo banale più il modulo segno e il modulo di permutazione di $\mathbb{Z}^2$ sono due forme su $R$ di $1 + \operatorname{sgn}$. Le loro riduzioni sono $k \oplus k$ e $J_2$. I fattori di composizione coincidono.

::: theorem thm:modr-brauer-nesbitt (Brauer e Nesbitt) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Sia $k \supseteq F$ algebricamente chiuso. I caratteri di Brauer dei $k[G]$-moduli semplici sono linearmente indipendenti su $\mathbb{C}$. Quindi due $k[G]$-moduli hanno gli stessi fattori di composizione esattamente quando hanno lo stesso carattere di Brauer.
:::

Lo usiamo senza dimostrazione. L'@exr:modr-brauer-nesbitt guida a una dimostrazione. Con la @prop:modr-reduction-character, i fattori di composizione di $\bar\rho$ dipendono solo da $\chi_\rho$.

Su $\mathbb{R}$ un carattere irriducibile può richiedere i quaternioni per essere realizzato (il Capitolo 10 di questo volume spiega l'indice di Schur). Su un campo finito questo non può accadere. L'anello degli endomorfismi di un $\mathbb{F}_q[G]$-modulo semplice è un anello a divisione finito, quindi è un campo per il @thm:csa-little-wedderburn. Quindi ogni fattore di $\mathbb{F}_q[G]/J$ nel @thm:artw-artin-wedderburn è un anello di matrici su un campo finito.

::: check chk:modr-brauer
1. Fai agire ogni elemento di $C_7$ come identità su $V = \mathbb{F}_2^2$. Trova $\varphi_V(1)$ e la traccia di $1$ su $V$.
2. Per $p = 3$ e $|G| = 8$, quale campo $F$ risulta?
3. Se $p \nmid |G|$, su quali elementi di $G$ è definito un carattere di Brauer, e che cosa dà la @prop:modr-reduction-character in tal caso?
:::
