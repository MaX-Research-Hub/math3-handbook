---
title: Coppie di radici
source: content/A9-lie-algebras/07-root-systems/03-rsys-pairs.md
source_hash: "8cc3bf48"
translator: agent
reviewed_by: ""
---

L'assioma (R4) sembra debole. Per due radici lascia solo sette angoli.

## Sette angoli

Siano $\alpha, \beta \in \Phi$ con angolo $\theta$ fra loro. Per la definizione di angolo, $(\alpha, \beta)^2 = (\alpha, \alpha)(\beta, \beta)\cos^2\theta$. Quindi
$$ \langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = \frac{4(\alpha, \beta)^2}{(\alpha, \alpha)(\beta, \beta)} = 4\cos^2\theta . $$ {#eq:rsys-four-cos}

::: proposition prop:rsys-pairs (Angoli e lunghezze di due radici)
Siano $\alpha$ e $\beta$ radici di un sistema di radici con $\beta \neq \pm\alpha$ e $(\alpha, \alpha) \leq (\beta, \beta)$. Allora $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$ e la coppia si trova in una riga della tabella.

| $\langle\alpha, \beta\rangle$ | $\langle\beta, \alpha\rangle$ | Angolo $\theta$ | $(\beta, \beta)/(\alpha, \alpha)$ |
| --- | --- | --- | --- |
| $0$ | $0$ | $90^\circ$ | non determinato |
| $1$ | $1$ | $60^\circ$ | $1$ |
| $-1$ | $-1$ | $120^\circ$ | $1$ |
| $1$ | $2$ | $45^\circ$ | $2$ |
| $-1$ | $-2$ | $135^\circ$ | $2$ |
| $1$ | $3$ | $30^\circ$ | $3$ |
| $-1$ | $-3$ | $150^\circ$ | $3$ |
:::

::: proof
Per (R4) entrambi i fattori nell'@eq:rsys-four-cos sono interi. Per (R2) le radici non sono proporzionali, quindi $\cos^2\theta < 1$. Dunque il prodotto è un intero da $0$ a $3$.

Supponiamo prima di tutto che $(\alpha, \beta) = 0$. Allora entrambi gli interi sono $0$ e $\theta = 90^\circ$. Gli interi non dicono nulla sulle lunghezze.

Supponiamo ora che $(\alpha, \beta) \neq 0$. Allora i due interi non sono $0$ e hanno entrambi il segno di $(\alpha, \beta)$. Il loro rapporto è
$$ \frac{\langle\beta, \alpha\rangle}{\langle\alpha, \beta\rangle} = \frac{(\beta, \beta)}{(\alpha, \alpha)} \geq 1 . $$ {#eq:rsys-length-ratio}
Quindi $\langle\alpha, \beta\rangle$ è il fattore di valore assoluto minore. Il prodotto è $p \in \{1, 2, 3\}$. Questi numeri ammettono solo la scomposizione $1 \cdot p$ in interi positivi. Dunque $\langle\alpha, \beta\rangle = \pm1$ e $\langle\beta, \alpha\rangle = \pm p$ con lo stesso segno, e il rapporto è $p$. Da $\cos\theta = \pm\tfrac12\sqrt p$ si ottengono gli angoli $60^\circ$, $45^\circ$, $30^\circ$ per il segno $+$ e $120^\circ$, $135^\circ$, $150^\circ$ per il segno $-$.
:::

::: lean prop:rsys-pairs
:::

La @fig:rsys-angles disegna le sette righe. Per radici ortogonali il rapporto delle lunghezze va cercato caso per caso. In $A_1 \times A_1$ può essere qualsiasi numero positivo. In $B_2$ due radici ortogonali hanno lunghezze uguali. Consideriamo ora il sistema di radici di $\mathfrak{so}_7$, con le radici $\pm\varepsilon_i$ e $\pm\varepsilon_i \pm \varepsilon_j$ in $\mathbb{R}^3$ (chiamato $B_3$ nella Sezione 7.9). Lì le radici $\varepsilon_1$ e $\varepsilon_2 + \varepsilon_3$ sono ortogonali con rapporto $\sqrt2$ fra le lunghezze.

::: figure fig:rsys-angles {fig=a9-rsys-angles width=1}
Le sette posizioni di due radici, con $\alpha$ non più lunga di $\beta$. Sotto ogni coppia sono riportati l'angolo e il rapporto fra la lunghezza di $\beta$ e quella di $\alpha$. Per l'angolo retto il rapporto non è determinato.
:::

## Somme e differenze

::: corollary cor:rsys-difference (Differenze e somme di radici)
Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$.

1. Se $(\alpha, \beta) > 0$, allora $\alpha - \beta \in \Phi$.
2. Se $(\alpha, \beta) < 0$, allora $\alpha + \beta \in \Phi$.
:::

::: proof
1. Il prodotto degli interi positivi $\langle\alpha, \beta\rangle$ e $\langle\beta, \alpha\rangle$ è al più $3$, quindi uno di essi è $1$. Se $\langle\alpha, \beta\rangle = 1$, allora $s_\beta(\alpha) = \alpha - \beta$ è una radice per (R3). Se $\langle\beta, \alpha\rangle = 1$, allora $s_\alpha(\beta) = \beta - \alpha$ è una radice, e lo è anche il suo opposto.

2. Applichiamo il punto 1 a $\alpha$ e $-\beta$.
:::

::: lean cor:rsys-difference
:::

Il viceversa del punto 1 è falso. In $B_2$ le radici $\varepsilon_1$ e $\varepsilon_2$ sono ortogonali, e sia $\varepsilon_1 - \varepsilon_2$ che $\varepsilon_1 + \varepsilon_2$ sono radici.

Nel Capitolo 6 i moduli di $\mathfrak{sl}_2$ hanno mostrato che le stringhe di radici non hanno buchi. Ora lo deduciamo dagli assiomi.

::: proposition prop:rsys-strings (Stringhe di radici in un sistema di radici)
Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$. Gli interi $i$ tali che $\beta + i\alpha \in \Phi$ sono quelli con $-r \leq i \leq q$, per opportuni interi $r, q \geq 0$ con $r - q = \langle\beta, \alpha\rangle$. La stringa ha $r + q + 1 \leq 4$ radici.
:::

::: proof
Nessun vettore $\beta + i\alpha$ è un multiplo di $\alpha$. Siano $q$ e $-r$ il più grande e il più piccolo $i$ tale che $\beta + i\alpha \in \Phi$. Esistono poiché $\Phi$ è finito, e $-r \leq 0 \leq q$ poiché $\beta$ è una radice. Supponiamo che manchi un numero fra essi. Allora esistono interi $a < b$ con $\beta + a\alpha$ e $\beta + b\alpha$ in $\Phi$, e con $\beta + (a + 1)\alpha$ e $\beta + (b - 1)\alpha$ non in $\Phi$. Per il @cor:rsys-difference, $(\beta + a\alpha, \alpha) \geq 0$ e $(\beta + b\alpha, \alpha) \leq 0$. Ma $(\beta + b\alpha, \alpha) - (\beta + a\alpha, \alpha) = (b - a)(\alpha, \alpha) > 0$, una contraddizione.

La riflessione $s_\alpha$ manda $\beta + i\alpha$ in $\beta - (\langle\beta, \alpha\rangle + i)\alpha$. Porta la stringa in sé e ne inverte l'ordine, quindi manda l'estremo $i = q$ nell'estremo $i = -r$. Ciò dà $\langle\beta, \alpha\rangle + q = r$. Per il numero di radici, sia $\gamma = \beta - r\alpha$ la prima radice della stringa. La stringa di $\gamma$ è lo stesso insieme e inizia da $\gamma$, quindi $\langle\gamma, \alpha\rangle = 0 - (r + q)$. Per la @prop:rsys-pairs questo intero è almeno $-3$.
:::

::: lean prop:rsys-strings
:::

Il valore $3$ si presenta in $G_2$, e la @fig:rtsp-g2-strings mostra una stringa di quattro radici.

::: example ex:rsys-strings-only (Leggere le radici dagli interi)
Siano $\alpha$ e $\beta$ radici con $\langle\alpha, \beta\rangle = -1$ e $\langle\beta, \alpha\rangle = -2$. La tabella dà $\theta = 135^\circ$, e $\beta$ è più lunga del fattore $\sqrt2$. Nella stringa di $\beta$ lungo $\alpha$, $r - q = -2$ e $r + q \leq 3$. Dunque $(r, q)$ è $(0, 2)$, poiché $r = 1$ richiederebbe $q = 3$. Quindi $\beta + \alpha$ e $\beta + 2\alpha$ sono radici, mentre $\beta - \alpha$ non lo è.
:::

::: check chk:rsys-pairs
1. Due radici hanno $\langle\alpha, \beta\rangle = 1$ e $\langle\beta, \alpha\rangle = 3$. Trova quattro radici diverse da $\pm\alpha$ e $\pm\beta$.
2. Un sistema di radici può contenere due radici con rapporto $\sqrt5$ fra le lunghezze e un angolo diverso da $90^\circ$?
3. Siano $\alpha$ e $\beta$ radici con $\alpha + \beta \in \Phi$ e $\alpha - \beta \notin \Phi$. Qual è il segno di $(\alpha, \beta)$?
:::
