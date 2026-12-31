---
title: Sottogruppi discreti e tori
source: content/C8-classical-mechanics/10-liouville-arnold/04-larn-lattices.md
source_hash: "c21ad549"
translator: agent
reviewed_by: ""
---

Manteniamo la varietà $Y$, i campi $X_i$, l'azione $g^\tau$ e il punto $x_0$ della @sec:larn-action. Due vettori $\tau$ e $\sigma$ hanno la stessa immagine con l'applicazione dell'orbita $\Theta$ esattamente quando $\tau - \sigma$ manda $x_0$ in se stesso. Quindi tutto dipende dall'insieme
$$ \Gamma = \{\tau \in \mathbb{R}^n \mid g^\tau(x_0) = x_0\} . $$ {#eq:larn-stabilizer}

::: lemma lem:larn-stabilizer-discrete (Lo stabilizzatore è discreto)
$\Gamma$ è un sottogruppo chiuso di $\mathbb{R}^n$ che non dipende dal punto $x_0 \in Y$. È discreto: una palla intorno a $0$ non contiene elementi di $\Gamma$ tranne $0$.
:::

::: proof
Innanzitutto, $0 \in \Gamma$. Per $\tau, \sigma \in \Gamma$ si ha $g^{\tau - \sigma}(x_0) = g^{-\sigma}(g^\tau(x_0)) = g^{-\sigma}(x_0) = x_0$. Quindi $\Gamma$ è un sottogruppo. È chiuso come controimmagine di un punto con l'applicazione continua $\Theta$. Sia $y = g^\sigma(x_0)$ un altro punto; per il @lem:larn-open-orbit ogni punto ha questa forma. Se $\tau \in \Gamma$, allora $g^\tau(y) = g^\sigma(g^\tau(x_0)) = y$. Per simmetria gli stabilizzatori di $x_0$ e di $y$ sono uguali. Infine, $\Theta$ è iniettiva su una palla intorno a $0$, poiché è un diffeomorfismo locale. Nessun $\tau \ne 0$ in questa palla soddisfa $\Theta(\tau) = \Theta(0) = x_0$.
:::

## Tutti i sottogruppi discreti di $\mathbb{R}^n$

::: proposition prop:larn-discrete-subgroups (Sottogruppi discreti)
Sia $\Gamma$ un sottogruppo discreto di $\mathbb{R}^n$. Allora esistono vettori linearmente indipendenti $v_1, \dots, v_d \in \Gamma$, con $0 \le d \le n$, tali che
$$ \Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_d . $$ {#eq:larn-lattice}
:::

Chiamiamo $v_1, \dots, v_d$ una base di $\Gamma$. Per $d = 0$ questo significa $\Gamma = \{0\}$. Se $d = n$, allora $\Gamma$ è un reticolo in $\mathbb{R}^n$.

::: proof
Innanzitutto, un insieme limitato contiene solo un numero finito di elementi di $\Gamma$. Altrimenti una successione infinita di elementi distinti convergerebbe, e le differenze tra i suoi elementi sarebbero elementi di $\Gamma \setminus \{0\}$ piccoli quanto si vuole.

Procedi per induzione su $n$. Per $n = 0$ non c'è nulla da dimostrare, e per $\Gamma = \{0\}$ prendi $d = 0$. Altrimenti, sia $v_1$ un vettore di norma minima di $\Gamma \setminus \{0\}$. Esiste per il primo passo. Allora $\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$: se $cv_1 \in \Gamma$, sottrai $mv_1$ con un intero $m$ tale che $\lvert c - m\rvert \le \frac12$. Il risultato è più corto di $v_1$, quindi è $0$.

Sia $\pi$ la proiezione ortogonale di $\mathbb{R}^n$ sul complemento ortogonale $v_1^\perp$, che ha dimensione $n - 1$. Affermiamo che il gruppo $\pi(\Gamma)$ è discreto. Sia $w = \pi(\gamma) \ne 0$ con $\gamma \in \Gamma$. Allora $\gamma = w + cv_1$, e dopo aver sottratto un multiplo di $v_1$ si ha $\lvert c\rvert \le \frac12$. Però $\gamma \ne 0$ appartiene a $\Gamma$, quindi
$$ \lvert v_1\rvert^2 \le \lvert\gamma\rvert^2 = \lvert w\rvert^2 + c^2\lvert v_1\rvert^2 \le \lvert w\rvert^2 + \tfrac14\lvert v_1\rvert^2 . $$ {#eq:larn-projection}
Quindi $\lvert w\rvert \ge \frac{\sqrt3}2\lvert v_1\rvert$ per ogni $w \ne 0$ in $\pi(\Gamma)$. Questo dimostra l'enunciato.

Per l'ipotesi induttiva $\pi(\Gamma)$ ha una base $w_2, \dots, w_d$. Scegli $v_j \in \Gamma$ con $\pi(v_j) = w_j$. I vettori $v_1, \dots, v_d$ sono indipendenti, poiché $w_2, \dots, w_d$ sono indipendenti e $\pi(v_1) = 0$. Sia $\gamma \in \Gamma$. Allora $\pi(\gamma) = \sum_{j \ge 2}m_jw_j$ con interi $m_j$. Quindi $\gamma - \sum_{j \ge 2}m_jv_j$ appartiene a $\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$.
:::

Il passo con la proiezione è il cuore della dimostrazione. La proiezione di un gruppo discreto lungo una direzione che non contiene elementi del gruppo può non essere discreta. Per $\Gamma = \mathbb{Z}^2$, la proiezione sul primo asse lungo $(\sqrt2, -1)$ è $m_1 + m_2\sqrt2$, e questi numeri sono densi in $\mathbb{R}$. Questo è una conseguenza della @prop:vff-kronecker.

Per $n = 1$ la proposizione afferma che un sottogruppo discreto di $\mathbb{R}$ è $\mathbb{Z}v$. Ogni altro sottogruppo di $\mathbb{R}$ è denso. Lo dimostri con Lean nell'@exr:larn-lean.

Due basi $v$ e $v'$ di un reticolo sono relate da $v_j = \sum_iA_{ij}v'_i$ con una matrice intera $A$ la cui inversa è anch'essa una matrice intera. Il gruppo di queste matrici è $\mathrm{GL}_n(\mathbb{Z})$. Sono le matrici intere con determinante $\pm1$ (@fig:larn-lattice).

::: figure fig:larn-lattice {fig=c8-larn-lattice width=0.95}
(a) Un reticolo in $\mathbb{R}^2$ con le basi $v_1 = (2, 0.4)$, $v_2 = (0.6, 1.6)$ e $v_1$, $v_1 + v_2$. Le due celle hanno la stessa area $2.96$. (b) Il toro che si ottiene incollando i lati opposti della cella. I lati diventano due curve chiuse.
:::

## La varietà è un toro per un piano

Sia $T^d = (\mathbb{R}/2\pi\mathbb{Z})^d$, con gli angoli $\varphi_1, \dots, \varphi_d$ modulo $2\pi$.

::: theorem thm:larn-tori (Varietà con n campi in commutazione)
Sia $Y$ una varietà connessa di dimensione $n$ con campi completi $X_1, \dots, X_n$ che commutano e sono indipendenti in ogni punto. Siano $v_1, \dots, v_d$ una base di $\Gamma$, e siano $v_{d + 1}, \dots, v_n$ un completamento a una base di $\mathbb{R}^n$. Allora
$$ \Psi(\varphi, y) = g^{\tau(\varphi, y)}(x_0) , \qquad \tau(\varphi, y) = \sum_{j \le d}\frac{\varphi_j}{2\pi}v_j + \sum_{j > d}y_jv_j , $$ {#eq:larn-psi}
è un diffeomorfismo ben definito da $T^d \times \mathbb{R}^{n - d}$ a $Y$. Nelle coordinate $(\varphi, y)$ ogni $X_i$ ha componenti costanti. $Y$ è compatta se e solo se $d = n$, e allora $Y$ è diffeomorfa a $T^n$.
:::

::: proof
Un aumento di $\varphi_j$ di $2\pi$ cambia $\tau$ di $v_j \in \Gamma$, e l'immagine non cambia. Quindi $\Psi$ è ben definita. Sia $\rho \colon \mathbb{R}^n \to T^d \times \mathbb{R}^{n - d}$ l'applicazione che prende le prime $d$ coordinate modulo $2\pi$, e sia $L$ l'isomorfismo lineare $(\varphi, y) \mapsto \tau(\varphi, y)$ di $\mathbb{R}^n$. Allora
$$ \Psi \circ \rho = \Theta \circ L . $$ {#eq:larn-psi-square}
Qui $\rho$ e $\Theta \circ L$ sono diffeomorfismi locali, quindi $\Psi$ è liscia e un diffeomorfismo locale. È suriettiva, poiché lo è $\Theta$. È iniettiva: se $\Theta(L(z)) = \Theta(L(z'))$, allora $L(z - z') \in \Gamma$. Quindi $L(z - z')$ è una combinazione intera di $v_1, \dots, v_d$, cioè $\rho(z) = \rho(z')$. Un diffeomorfismo locale biiettivo è un diffeomorfismo.

Per l'@eq:larn-orbit-map il campo $e_i$ su $\mathbb{R}^n$ è $\Theta$-correlato a $X_i$. L'applicazione lineare $L^{-1}$ trasporta $e_i$ in un campo costante. Se $d < n$, il fattore $\mathbb{R}^{n - d}$ non è compatto, e quindi $Y$ non è compatta.
:::

Per la regolarità di $\Psi$ è importante che $\Theta$ sia un diffeomorfismo locale. Una biiezione liscia può non avere un'inversa liscia, come mostra $s \mapsto s^3$.

::: example ex:larn-free-levels (Moto libero su un toro e nello spazio)
Per la particella libera in $\mathbb{R}^n$ il livello $p = \text{const}$ ha $\Gamma = \{0\}$ e $d = 0$. Se la particella si muove sul toro $Q = T^n$, gli integrali $p_i$ sono gli stessi. Ma ora $\Gamma = 2\pi\mathbb{Z}^n$ e i livelli sono tori. Per $Q = \mathbb{R} \times S^1$ ottieni $d = 1$, un cilindro.
:::

::: check chk:larn-lattices
1. È $\{m + n\sqrt2 \mid m, n \in \mathbb{Z}\}$ un sottogruppo discreto di $\mathbb{R}$? Che cosa afferma la @prop:larn-discrete-subgroups in questo caso?
2. Trova una base del gruppo $\Gamma$ generato da $(2, 0)$, $(0, 2)$ e $(1, 1)$ in $\mathbb{R}^2$.
3. La sfera $S^2$ è compatta, connessa e di dimensione 2. Che cosa afferma il @thm:larn-tori a proposito dei campi su di essa?
:::
