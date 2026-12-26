---
title: La continuità assoluta
source: content/N6-measure/09-radon-nikodym/04-radn-absolute.md
source_hash: "256929d9"
translator: agent
reviewed_by: ""
---

Una misura con densità, $\nu = g \cdot \mu$, assegna il valore $0$ a ogni insieme $A$ con $\mu(A) = 0$ (@prop:mct-density-measure). La sezione successiva trasforma questa proprietà in un criterio per l'esistenza di una densità.

::: definition def:radn-absolutely-continuous (Continuità assoluta)
Sia $\mu$ una misura su $\mathcal{A}$ e sia $\nu$ una misura o una misura con segno su $\mathcal{A}$. Allora $\nu$ è **assolutamente continua** rispetto a $\mu$ se $\nu(A) = 0$ per ogni $A \in \mathcal{A}$ con $\mu(A) = 0$. Scriviamo $\nu \ll \mu$.
:::

Se $\mu(A) = 0$, allora ogni sottoinsieme misurabile di $A$ ha anch'esso misura $\mu$ nulla. Quindi per una misura con segno, $\nu \ll \mu$ significa che gli insiemi di misura $\mu$ nulla sono di misura nulla per $\nu$. Questo vale esattamente quando $|\nu| \ll \mu$, ed esattamente quando $\nu^+ \ll \mu$ e $\nu^- \ll \mu$.

La continuità assoluta e la mutua singolarità sono nozioni opposte. Se $\nu \ll \mu$ e $\nu \perp \mu$, prendi $E$ con $\mu(E) = 0$ e $\nu(X \setminus E) = 0$. Allora anche $\nu(E) = 0$, quindi $\nu = 0$. La @fig:radn-singular mostra tre misure su $[0, 1]$, ciascuna singolare rispetto alle altre due.

::: figure fig:radn-singular {fig=n6-radn-singular width=0.95}
Le funzioni di ripartizione $x \mapsto \lambda([0, x])$ di tre misure su $[0, 1]$. A sinistra: la misura di Lebesgue $m$, la retta $y = x$. Al centro: la massa puntuale $\delta_{1/2}$, un solo salto. A destra: la misura di Cantor $\mu_c$, la funzione di Cantor $c$. Sotto ciascun grafico, una linea spessa o un punto indica un insieme che porta l'intera misura: $[0, 1]$ per $m$, poi $\{\frac12\}$, poi l'insieme di Cantor $C$. L'insieme $C$ è disegnato al livello 4 della sua costruzione, come 16 intervalli. Poiché $m(C \cup \{\frac12\}) = 0$, l'insieme $[0, 1] \setminus (C \cup \{\frac12\})$ porta anch'esso $m$.
:::

::: example ex:radn-lebesgue-dirac-cantor (Tre misure singolari)
1. $\delta_{1/2}$ non è assolutamente continua rispetto a $m$: $m(\{\frac12\}) = 0$ ma $\delta_{1/2}(\{\frac12\}) = 1$. La sua funzione di ripartizione ha un salto.
2. La misura di Cantor $\mu_c$ della @prop:omeas-cantor-measure soddisfa $\mu_c([0, 1] \setminus C) = 0$ e $m(C) = 0$, quindi $\mu_c \perp m$. La sua funzione di ripartizione $c$ è continua, quindi $\mu_c$ non ha masse puntuali. La continuità della funzione di ripartizione non implica la continuità assoluta.
3. Il punto $\frac12$ appartiene al terzo medio, quindi non appartiene a $C$. Perciò anche $\delta_{1/2} \perp \mu_c$.
:::

Il nome viene da una condizione $\varepsilon$-$\delta$, come per la continuità assoluta dell'integrale (@thm:lint-absolute-continuity).

::: theorem thm:radn-epsilon-delta (La forma ε-δ della continuità assoluta)
Sia $\mu$ una misura e sia $\nu$ una misura con segno tale che $\nu \ll \mu$. Per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che $|\nu|(A) < \varepsilon$ per ogni $A \in \mathcal{A}$ con $\mu(A) < \delta$.
:::

L'@exr:radn-epsilon-delta-proof dà la dimostrazione. Se l'enunciato fosse falso, esisterebbero insiemi $A_n$ con $\mu(A_n) < 2^{-n}$ e $|\nu|(A_n) \ge \varepsilon$. Per il primo lemma di Borel-Cantelli $\limsup_n A_n$ ha misura $\mu$ nulla, mentre la continuità dall'alto gli assegna misura $|\nu|$ almeno $\varepsilon$. Questo passo richiede che $|\nu|$ sia finita. Per la misura infinita $\nu(A) = \int_A \frac{dx}{x}$ su $(0, 1)$, che è assolutamente continua rispetto a $m$, il teorema non vale: gli intervalli $(0, \delta)$ hanno lunghezza piccola ma misura $\nu$ infinita.

::: check chk:radn-absolute
1. La misura $m$ è assolutamente continua rispetto a $\delta_0$ su $\mathcal{B}(\mathbb{R})$? La misura di conteggio su $\mathcal{B}(\mathbb{R})$ è assolutamente continua rispetto a $m$?
2. Sia $\nu = f \cdot m$ con $f \ge 0$ integrabile. Dimostra che $\nu \ll m$ e che $\nu \perp \mu_c$.
3. Dai un insieme che porta $\mu_c$ e ha misura di Lebesgue $0$, e un insieme che porta $m$ e ha misura $\mu_c$ uguale a $0$.
:::
