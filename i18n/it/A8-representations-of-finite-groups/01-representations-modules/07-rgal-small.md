---
title: Gruppi piccoli a mano
source: content/A8-representations-of-finite-groups/01-representations-modules/07-rgal-small.md
source_hash: "e18d9553"
translator: agent
reviewed_by: ""
---

Ora determiniamo tutte le rappresentazioni irriducibili di alcuni gruppi piccoli su $\mathbb{C}$, a meno di equivalenza.

## Gruppi abeliani

Per il @thm:rgal-abelian-degree-one, una rappresentazione irriducibile di $C_n = \langle g \rangle$ è una retta su cui $g$ agisce per un numero $\lambda$ con $\lambda^n = 1$. Quindi $\lambda = \zeta^m$ per un $m = 0, \dots, n - 1$, e queste $n$ rappresentazioni sono a due a due non equivalenti. Il gruppo $C_2 \times C_2 = \{1, a, b, ab\}$ ha le quattro rappresentazioni irriducibili con $a \mapsto \pm 1$ e $b \mapsto \pm 1$.

## Il gruppo $S_3$

Sia $V$ una rappresentazione irriducibile di $S_3$. Se $\dim V = 1$, allora $V$ è banale o è il segno, per la @prop:rgal-sign-standard. Ora supponiamo $\dim V \ge 2$ e poniamo $s = s_1$, così che $rs = sr^{-1}$. Sia $v$ un autovettore di $\rho(r)$, con $\rho(r)v = \lambda v$ e $\lambda^3 = 1$, e poniamo $w = \rho(s)v$. Allora
$$ \rho(r)w = \rho(rs)v = \rho(sr^{-1})v = \lambda^{-1}w, \qquad \rho(s)w = \rho(s^2)v = v. $$
Quindi il sottospazio $U$ generato da $v$ e $w$ è una sottorappresentazione, e $U = V$ poiché $V$ è irriducibile. Poiché $\dim V \ge 2$, i vettori $v$ e $w$ formano una base. Se $\lambda = 1$, allora $r$ agisce come $I$ e $s$ scambia $v$ e $w$, quindi la retta di $v + w$ è una sottorappresentazione, il che è impossibile. Quindi $\lambda$ è $\omega$ oppure $\omega^2$, e
$$ r \mapsto \begin{pmatrix} \lambda & 0 \\ 0 & \lambda^{-1} \end{pmatrix}, \qquad s \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
Scambiando $v$ e $w$ si passa da $\lambda = \omega$ a $\lambda = \omega^2$, quindi esiste una sola rappresentazione di questo tipo a meno di equivalenza. Il piano del triangolo è irriducibile di grado $2$ (@prop:rgal-s3-irreducible), quindi è questa rappresentazione. Quindi $S_3$ ha esattamente tre rappresentazioni irriducibili, di grado $1$, $1$ e $2$.

## Il gruppo $D_4$

Lo stesso ragionamento funziona per $D_4$, con $r$ di ordine $4$ e $srs^{-1} = r^{-1}$. L'@exr:rgal-linear-d4-q8 trova quattro caratteri lineari, dati da $r \mapsto \pm 1$ e $s \mapsto \pm 1$. Per una $V$ irriducibile di grado almeno $2$, un autovettore $v$ di $\rho(r)$ con autovalore $\lambda$, $\lambda^4 = 1$, e $w = \rho(s)v$ generano $V$. Se $\lambda = \pm 1$, allora $\lambda^{-1} = \lambda$, quindi $r$ agisce come lo scalare $\lambda$ e la retta di $v + w$ è una sottorappresentazione. Quindi $\lambda = \pm i$, ed entrambe le scelte danno una rappresentazione di grado $2$, il quadrato della @sec:rgal-examples. Il quadrato è irriducibile su $\mathbb{C}$: una retta invariante è un autospazio di $s = \operatorname{diag}(1, -1)$, quindi è la retta di $e_1$ o quella di $e_2$, e $r$ manda ciascuna di queste rette nell'altra. Il vettore $v = (1, -i)$ è un autovettore di $r$ con autovalore $i$, e $sv = (1, i)$, quindi il quadrato è il caso $\lambda = i$. Quindi $D_4$ ha quattro rappresentazioni irriducibili di grado $1$ e una di grado $2$.

## L'elenco è completo?

Per $S_3$ e $D_4$ il ragionamento partiva da una rappresentazione irriducibile arbitraria, quindi gli elenchi sono completi. In generale serve un criterio migliore. Osserva che $1^2 + 1^2 + 2^2 = 6 = |S_3|$ e $4 \cdot 1^2 + 2^2 = 8 = |D_4|$. Il Capitolo 3 dimostra che ciò accade sempre su $\mathbb{C}$, e che il numero delle rappresentazioni irriducibili è il numero delle classi di coniugio.

## Una retta senza complemento

Su $\mathbb{C}$ ogni rappresentazione di questi gruppi è una somma diretta di rappresentazioni irriducibili, come dimostra il Capitolo 2. Su $\mathbb{F}_2$ ciò non vale per $C_2 = \{1, g\}$. La matrice
$$ A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} $$
soddisfa $A^2 = I$ su $\mathbb{F}_2$, quindi $g \mapsto A$ è una rappresentazione su $\mathbb{F}_2^2$. La retta di $e_1$ è una sottorappresentazione. Le altre due rette sono quelle di $e_2$ e $e_1 + e_2$, e $A$ le scambia (@fig:rgal-triangular). Quindi nessuna retta è un complemento della retta di $e_1$, e $\mathbb{F}_2^2$ non è una somma diretta di rappresentazioni irriducibili. Questo è il $\mathbb{F}_2[C_2]$-modulo della @prop:ssm-f2-c2. Il Capitolo 2 mostra che la cosa fallisce perché $2$, la caratteristica, divide $|C_2|$.

::: figure fig:rgal-triangular {fig=a8-rgal-triangular width=0.95}
La matrice $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ che agisce sui quattro punti di $\mathbb{F}_2^2$. Fissa $00$ e $10$ e scambia $01$ e $11$. La retta $\{00, 10\}$ è invariante, mentre le altre due rette $\{00, 01\}$ e $\{00, 11\}$ vengono scambiate, quindi nessuna delle due è un complemento invariante.
:::

::: check chk:rgal-small
1. Elenca le rappresentazioni irriducibili di $C_4$ su $\mathbb{C}$ e indica quali sono fedeli.
2. Nella rappresentazione di $S_3$ sopra con $\lambda = \omega$, trova la matrice di $s r$.
3. Trova le sottorappresentazioni della rappresentazione $g \mapsto A$ su $\mathbb{F}_2$.
:::
