---
title: Misure sui quozienti
source: content/G12-lie-groups/05-haar-measure/05-lhaa-quotients.md
source_hash: "9b329304"
translator: agent
reviewed_by: ""
---

Le rotazioni muovono la sfera $S^2$, e i moti muovono le rette del piano. La sfera e l'insieme delle rette sono tutti e due spazi $G/H$. Quando $G/H$ ha una misura conservata da $G$, e che relazione ha con $\mu_G$ e $\mu_H$?

Sia $H$ un sottogruppo chiuso di $G$ e $\pi \colon G \to G/H$ l'applicazione sulle [[coset|classi laterali]]. Per il @thm:gsub-quotient $G/H$ è una varietà. Una misura di Radon $\lambda$ su $G/H$ è $G$-invariante se $\lambda(gA) = \lambda(A)$ per ogni $g \in G$ e ogni insieme di Borel $A$. Sia $C_c(M)$ lo spazio delle funzioni reali continue a supporto compatto su $M$.

## Integrali sulle classi laterali

Per $f \in C_c(G)$ integriamo sulla classe laterale $gH$:
$$ f^H(gH) = \int_H f(gh) \, d\mu_H(h) . $$ {#eq:lhaa-fiber}
Un altro elemento $gh'$ della classe laterale dà lo stesso valore, perché $\mu_H$ è invariante a sinistra.

::: lemma lem:lhaa-fiber (Integrali sulle classi laterali) {lean="none: the proof is long and is left to a later pass"}
L'applicazione $f \mapsto f^H$ è un'applicazione lineare da $C_c(G)$ su $C_c(G/H)$. Ogni $F \ge 0$ in $C_c(G/H)$ è $f^H$ per qualche $f \ge 0$.
:::

::: proof
Sia $S$ il supporto di $f$. Se $g$ resta in un compatto $C$, allora $f(gh) \ne 0$ solo per $h$ nel compatto $C^{-1}S \cap H$. Su $C$ la funzione $f(gh)$ è continua in $g$, uniformemente per $h$ in questo compatto. Quindi $g \mapsto f^H(gH)$ è continua su $G$, e quindi $f^H$ è continua su $G/H$. Il suo supporto sta in $\pi(S)$.

Sia $F \in C_c(G/H)$ con supporto $L$. Le immagini con $\pi$ degli aperti di $G$ a chiusura compatta ricoprono $L$, e un numero finito di esse basta. Esiste quindi un compatto $C \subseteq G$ con $\pi(C) \supseteq L$. Per il @thm:rmk-urysohn-lch esiste una funzione $u \ge 0$ in $C_c(G)$ con $u = 1$ su $C$. Allora $u^H > 0$ su $L$. Poni $f(g) = u(g)F(gH)/u^H(gH)$ dove $u^H(gH) > 0$, e $f(g) = 0$ altrove. La funzione $f$ è continua, perché gli aperti $\{u^H \circ \pi > 0\}$ e $G \setminus \pi^{-1}(L)$ ricoprono $G$. Il suo supporto sta nel supporto di $u$. Il fattore $F/u^H$ è costante sulle classi laterali, quindi $f^H = Fu^H/u^H = F$. Se $F \ge 0$, allora $f \ge 0$.
:::

## Il teorema

::: theorem thm:lhaa-quotient-measure (Misure invarianti sui quozienti) {lean="none: the proof is long and is left to a later pass"}
Sia $H$ un sottogruppo chiuso di un gruppo di Lie $G$. Esiste una misura di Radon $G$-invariante $\lambda \ne 0$ su $G/H$ esattamente quando
$$ \Delta_G(h) = \Delta_H(h) \qquad \text{per ogni } h \in H . $$ {#eq:lhaa-quotient-condition}
In tal caso è unica a meno di un fattore positivo. Con un opportuno fattore, per ogni $f \in C_c(G)$ e ogni funzione di Borel $f \ge 0$ su $G$,
$$ \int_G f \, d\mu_G = \int_{G/H} \Big( \int_H f(gh) \, d\mu_H(h) \Big) d\lambda(gH) . $$ {#eq:lhaa-weil}
:::

L'@eq:lhaa-weil è la **formula di integrazione di Weil**: integriamo prima sulle fibre $gH$ e poi su $G/H$ (@fig:lhaa-fibres).

::: proof
*La condizione è necessaria.* Sia $\lambda \ne 0$ invariante. Il funzionale $\Lambda(f) = \int f^H \, d\lambda$ su $C_c(G)$ è positiva. Non è $0$ per il @lem:lhaa-fiber. Non cambia se $f$ viene traslata a sinistra. Per il @thm:rmk-riesz è l'integrale di una misura di Radon, che è una misura di Haar invarianti a sinistra. Quindi possiamo moltiplicare $\lambda$ per un fattore positivo tale che $\Lambda(f) = \int f \, d\mu_G$. Questa è l'@eq:lhaa-weil per $f \in C_c(G)$. L'equazione dà il valore di $\int F \, d\lambda$ per ogni $F \in C_c(G/H)$, poiché $F = f^H$ per qualche $f$. Quindi $\lambda$ è unica a meno di un fattore.

Fissa $k \in H$ e $f \in C_c(G)$ con $\int f \, d\mu_G \ne 0$, e poni $f_1(g) = f(gk^{-1})$. Per l'@eq:lhaa-right-translate in $G$ e in $H$ si ha $\int f_1 \, d\mu_G = \Delta_G(k)\int f \, d\mu_G$ e $f_1^H = \Delta_H(k)f^H$. Ora l'@eq:lhaa-weil per $f$ e $f_1$ dà $\Delta_G(k) = \Delta_H(k)$.

*La condizione è sufficiente.* Vogliamo definire $\int f^H \, d\lambda$ come $\int f \, d\mu_G$. Per farlo dobbiamo mostrare che $f^H = 0$ implica $\int f \, d\mu_G = 0$. Sia $f^H = 0$ e $\varphi \in C_c(G)$. La funzione $\varphi(g)f(gh)$ su $G \times H$ è continua a supporto compatto, e le due misure sono σ-finite. Quindi possiamo scambiare gli integrali (@thm:fub-fubini):
$$ 0 = \int_G \varphi(g)f^H(gH) \, dg = \int_H\!\int_G \varphi(g)f(gh) \, dg \, dh = \int_H \Delta_G(h)^{-1} \int_G \varphi(gh^{-1})f(g) \, dg \, dh . $$
L'ultimo passaggio è l'@eq:lhaa-right-translate. Scambiamo di nuovo. Per la condizione possiamo scrivere $\Delta_H$ al posto di $\Delta_G$, e $\int_H \varphi(gh^{-1})\Delta_H(h)^{-1} \, dh = \varphi^H(gH)$ per l'@eq:lhaa-inversion per $H$. Quindi $0 = \int_G f(g)\varphi^H(gH) \, dg$ per ogni $\varphi$. Per il @thm:rmk-urysohn-lch e il @lem:lhaa-fiber esiste un $\varphi$ con $\varphi^H = 1$ sul compatto $\pi(\operatorname{supp} f)$. Quindi $\int f \, d\mu_G = 0$.

Quindi $f^H \mapsto \int f \, d\mu_G$ è un funzionale lineare su $C_c(G/H)$. È positiva per il @lem:lhaa-fiber, e $G$ la conserva. La misura $\lambda$ del @thm:rmk-riesz è invariante per l'unicità in quel teorema, e l'@eq:lhaa-weil vale per $f \in C_c(G)$.

*Funzioni di Borel.* Sia $A \subseteq G$ un insieme di Borel. Per il @thm:fub-tonelli su $G \times H$ la funzione $g \mapsto \int_H 1_A(gh) \, dh$ è di Borel. È costante sulle classi laterali e $\pi$ ha sezioni locali lisce per il @thm:gsub-bundle, quindi è una funzione di Borel su $G/H$. Quindi il secondo membro dell'@eq:lhaa-weil con $f = 1_A$ è una misura in $A$. Per $A$ compatto è finita, poiché $1_A \le f$ per qualche $f \in C_c(G)$. Quindi è una misura di Radon (@thm:rmk-regular) con gli stessi integrali di $\mu_G$ su $C_c(G)$, ed è $\mu_G$. Questo dà la formula per somme di funzioni indicatrici con fattori $\ge 0$, e con limiti monotoni per tutte le funzioni di Borel $f \ge 0$.
:::

::: figure fig:lhaa-fibres {fig=g12-lhaa-fibres width=1.0}
La formula di Weil per le applicazioni $ax + b$ e il sottogruppo $H$ delle traslazioni $x \mapsto x + b$. (a) Le curve di livello di una funzione $f$ su $G$ a supporto compatto. Le rette orizzontali sono le fibre $gH$. (b) Il suo integrale $f^H$ sulle fibre, funzione di $a$. L'integrale di $f^H$ rispetto a $da/a$ è l'integrale di $f$ rispetto a $da \, db/a^2$.
:::

La condizione è soddisfatta se $H$ è compatto, perché allora tutti e due i membri valgono $1$ su $H$. È soddisfatta se $G$ e $H$ sono unimodulari.

::: example ex:lhaa-quotients (Due quozienti di gruppi di matrici)
**Una sfera.** $O(n)$ agisce su $S^{n-1} = O(n)/O(n - 1)$, e la misura di superficie $\sigma$ è invariante. Quindi è l'unica misura invariante a meno di un fattore. L'@eq:lhaa-weil per $f = F \circ \pi$ è $\int_{O(n)} F(g\mathbf{e}_1) \, dg = \int F \, d\lambda$. Quindi se $g$ è casuale in $O(n)$ con legge $\mu_{O(n)}$, la sua prima colonna $g\mathbf{e}_1$ è un punto uniforme sulla sfera.

**Una retta senza misura.** $SL(2, \mathbb{R})$ agisce sulla retta proiettiva, l'insieme delle rette per $0$ in $\mathbb{R}^2$. Lo stabilizzatore $H$ di $\mathbb{R}\mathbf{e}_1$ è formato dalle matrici $h = \begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$ con $a \ne 0$. Su $\mathfrak{h}$ con la base $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, l'applicazione $\operatorname{Ad}(h)$ ha determinante $a^2$. Quindi $\Delta_H(h) = a^{-2}$, mentre $\Delta_G = 1$ per la @prop:lhaa-unimodular. Non esiste una misura di Radon invariante diversa da $0$ sulla retta proiettiva.
:::

::: example ex:lhaa-lines (Rette casuali)
Sia $M$ il gruppo dei moti $x \mapsto Ax + v$ del piano con $A \in SO(2)$. Una retta è determinata da una normale unitaria $(\cos\varphi, \sin\varphi)$ con $0 \le \varphi < \pi$ e da un numero $p \in \mathbb{R}$:
$$ \ell(p, \varphi) = \{ (x_1, x_2) : x_1\cos\varphi + x_2\sin\varphi = p \} . $$ {#eq:lhaa-line}
Il gruppo $M$ agisce transitivamente sull'insieme delle rette. La misura $dp \, d\varphi$ è invariante. Una rotazione di centro $0$ e angolo $\alpha$ aggiunge $\alpha$ a $\varphi$. Se allora $\varphi$ esce da $[0, \pi)$, sostituiamo $(p, \varphi)$ con $(-p, \varphi - \pi)$, e questo conserva la misura. Una traslazione di vettore $v$ aggiunge $v_1\cos\varphi + v_2\sin\varphi$ a $p$ e non cambia $\varphi$. Quindi conserva la misura su ogni retta $\varphi = \text{const}$.

Le rette che incontrano un disco di raggio $r$ centrato in $0$ sono quelle con $|p| \le r$. Hanno misura $2r \cdot \pi$, che è la lunghezza della circonferenza. Per un insieme convesso con bordo curvo liscio, la misura delle rette che lo incontrano è la lunghezza della curva, per l'@exr:lhaa-crofton. Quindi una retta casuale tra quelle che incontrano il disco incontra anche un insieme convesso $B$ contenuto nel disco con probabilità $L(\partial B)/(2\pi r)$ (@fig:lhaa-lines).
:::

::: figure fig:lhaa-lines {fig=g12-lhaa-lines width=0.6}
Sessanta rette casuali che incontrano il disco di raggio $1$. L'angolo $\varphi$ è uniforme su $[0, \pi)$ e $p$ è uniforme su $[-1, 1]$. L'ellisse ha semiassi $0.7$ e $0.4$ e lunghezza $3.52$. Quindi una retta la incontra con probabilità $3.52/(2\pi) \approx 0.560$. Qui $36$ delle $60$ rette la incontrano.
:::

::: check chk:lhaa-quotients
1. Sia $G = \mathbb{R}^2$ e $H = \mathbb{Z}^2$. Qual è $\lambda$ sul toro $G/H$, e che cosa dice l'@eq:lhaa-weil?
2. Sia $H$ un sottogruppo normale chiuso di $G$. Dimostra che $G/H$ ha una misura invariante, quindi $\Delta_G = \Delta_H$ su $H$.
3. Scegli due punti uniformi e indipendenti sulla circonferenza di raggio $r$ e uniscili con una retta. Questa è la legge dell'@ex:lhaa-lines?
:::
