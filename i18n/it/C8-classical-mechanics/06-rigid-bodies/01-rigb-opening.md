---
title: Le posizioni di un corpo rigido
source: content/C8-classical-mechanics/06-rigid-bodies/01-rigb-opening.md
source_hash: "45fe6071"
translator: agent
reviewed_by: ""
---

Un libro ha troppi atomi da seguire, ma la sua posizione richiede pochi numeri. In questa sezione sostituiamo il libro con una sola rotazione [@arnold1989, §28].

## Una sola rotazione per tutto il corpo

::: definition def:rigb-rigid-body (Corpo rigido con un punto fisso)
Un **corpo rigido** con il punto fisso $\mathbf{0}$ è un sistema finito di punti con masse $m_i > 0$ e vettori $\mathbf{b}_i \in \mathbb{R}^3$, non tutti su una retta passante per $\mathbf{0}$. Le sue posizioni sono
$$ \mathbf{x}_i = R\,\mathbf{b}_i \qquad \text{per ogni } i, \text{ con un'unica rotazione } R \in SO(3) . $$ {#eq:rigb-position}
Il vettore $\mathbf{b}_i$ non dipende dal tempo.
:::

::: lean def:rigb-rigid-body
:::

Un corpo con densità continua $\rho$ su una regione $D$ viene trattato allo stesso modo. Le somme $\sum_i m_i(\dots)$ diventano integrali $\int_D (\dots)\,\rho\,d\mathbf{b}$, e scriviamo somme per tutti e due i casi.

Per la parte 4 dell'@ex:lagm-spaces lo spazio delle configurazioni è $Q = SO(3)$. Qui la condizione sulla retta è necessaria. Se tutti i $\mathbf{b}_i$ stanno su una retta, una rotazione attorno a questa retta non sposta alcun punto, e diverse matrici $R$ danno la stessa posizione. Nell'altro caso due dei vettori $\mathbf{b}_i$ sono indipendenti, e le loro immagini determinano $R$. Inoltre $R \mapsto (R\mathbf{b}_i)_i$ è un embedding della varietà compatta $SO(3)$ del @thm:smf-so3. Il suo differenziale è iniettivo, poiché $\mathbf{w} \times \mathbf{b}_i = \mathbf{0}$ per ogni $i$ richiede $\mathbf{w} = \mathbf{0}$. Quindi $Q$ ha dimensione $3$.

Un libro nell'aria non ha un punto fisso. Il suo centro di massa si muove come un punto di massa $m$, e la rotazione attorno al centro di massa è un problema a sé: l'@exr:rigb-konig divide la lagrangiana in due parti. Quindi per un corpo libero poni $\mathbf{0}$ nel centro di massa.

## Due sistemi di riferimento

::: definition def:rigb-frames (Sistema del corpo e sistema dello spazio)
Il **sistema dello spazio** è la base ortonormale fissa $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ di $\mathbb{R}^3$. Il **sistema del corpo** nella posizione $R$ è la base $R\mathbf{e}_1, R\mathbf{e}_2, R\mathbf{e}_3$, che ruota con il corpo. Se un vettore ha componenti $\mathbf{v}$ nel sistema dello spazio, allora le sue componenti nel sistema del corpo sono $R^{\mathsf T}\mathbf{v}$.
:::

::: lean def:rigb-frames
:::

Quindi un punto del corpo ha componenti costanti $\mathbf{b}$ nel sistema del corpo e componenti variabili $\mathbf{x} = R\mathbf{b}$ nel sistema dello spazio, come nella @fig:rigb-frames. La matrice $R$ trasforma le componenti del corpo in componenti dello spazio. In questo capitolo un vettore con indice $s$ è scritto in componenti dello spazio, mentre $\boldsymbol{\Omega}$, $\mathbf{M}$ e $\boldsymbol{\gamma}$ sono in componenti del corpo.

::: figure fig:rigb-frames {fig=c8-rigb-frames width=0.7}
Il sistema dello spazio (linea sottile) e il sistema del corpo (linea spessa) in una posizione $R$. Il punto ha componenti $\mathbf{b} = (0.7, 0.5, 0.6)$ nel sistema del corpo, che si leggono lungo $R\mathbf{e}_1$ e poi lungo il percorso tratteggiato. Nel sistema dello spazio le sue componenti sono $\mathbf{x} = R\mathbf{b}$.
:::

## Angoli di Eulero

Tre angoli sono un modo comune di scrivere $R$.

::: definition def:rigb-euler-angles (Angoli di Eulero)
Gli **angoli di Eulero** $\varphi, \theta, \psi$ di una rotazione sono numeri con $0 \le \theta \le \pi$ e
$$ R = R(\mathbf{e}_3, \varphi)\,R(\mathbf{e}_1, \theta)\,R(\mathbf{e}_3, \psi) . $$ {#eq:rigb-euler-angles}
:::

::: lean def:rigb-euler-angles
:::

Leggendo da destra: ruota di $\psi$ attorno al terzo asse, inclina di $\theta$ attorno al primo asse, e ruota di $\varphi$ attorno al terzo asse, sempre con gli assi del sistema dello spazio. La @fig:rigb-euler-angles mostra il risultato. Altri libri usano altre terne di assi, quindi controlla la formula prima di usare una tabella. Il terzo asse del corpo punta nella direzione
$$ R\mathbf{e}_3 = (\sin\theta\sin\varphi, \; -\sin\theta\cos\varphi, \; \cos\theta) . $$ {#eq:rigb-axis}
Quindi $\theta$ è il suo angolo con la verticale.

::: figure fig:rigb-euler-angles {fig=c8-rigb-euler-angles width=0.65}
Gli angoli di Eulero $\varphi = 50°$, $\theta = 40°$, $\psi = 60°$. L'angolo $\varphi$ ruota $\mathbf{e}_1$ verso la retta tratteggiata dove si incontrano il disco orizzontale e il disco inclinato, $\theta$ inclina l'asse attorno a questa retta, e $\psi$ ruota il corpo attorno al suo asse.
:::

::: proposition prop:rigb-euler-chart (Dove gli angoli di Eulero sono coordinate)
Siano $C_+$ e $C_-$ gli insiemi di tutti gli $R \in SO(3)$ con $R\mathbf{e}_3 = \mathbf{e}_3$ e con $R\mathbf{e}_3 = -\mathbf{e}_3$. Sono due circonferenze. La formula @eq:rigb-euler-angles dà un diffeomorfismo di $S^1 \times (0, \pi) \times S^1$ su $SO(3)$ senza $C_+$ e $C_-$.
:::

::: proof
Una rotazione che fissa $\mathbf{e}_3$ è $R(\mathbf{e}_3, \alpha)$ con un $\alpha$ modulo $2\pi$. Quindi $C_+$ è una circonferenza, e anche $C_- = R(\mathbf{e}_1, \pi)\,C_+$.

Sia $R \notin C_+ \cup C_-$. Per l'@eq:rigb-axis il vettore $R\mathbf{e}_3 \ne \pm\mathbf{e}_3$ determina $\theta \in (0, \pi)$, e poi $\varphi$ modulo $2\pi$. La rotazione $R(\mathbf{e}_1, \theta)^{\mathsf T}R(\mathbf{e}_3, \varphi)^{\mathsf T}R$ fissa $\mathbf{e}_3$, quindi è $R(\mathbf{e}_3, \psi)$ con un $\psi$ modulo $2\pi$. Quindi l'applicazione liscia è una biiezione. Il suo differenziale è invertibile per l'@eq:rigb-euler-omega qui sotto: le tre colonne dei coefficienti di $\varphi', \theta', \psi'$ hanno determinante $-\sin\theta \ne 0$. Per il teorema della funzione inversa anche l'applicazione inversa è liscia.
:::

::: lean prop:rigb-euler-chart
:::

Con $\theta = 0$ la rotazione è $R(\mathbf{e}_3, \varphi + \psi)$, e solo la somma dei due angoli è determinata. Con $\theta = \pi$ lo è solo $\varphi - \psi$. Un corpo il cui terzo asse passa vicino alla verticale ha un moto liscio con angoli $\varphi$ e $\psi$ che variano rapidamente. Questo è un difetto delle coordinate, non del corpo.

::: check chk:rigb-opening
1. Un'asta è sottile e può ruotare attorno al suo estremo in ogni direzione. Qual è il suo spazio delle configurazioni?
2. In una posizione il sistema del corpo è $R\mathbf{e}_1 = \mathbf{e}_2$, $R\mathbf{e}_2 = -\mathbf{e}_1$, $R\mathbf{e}_3 = \mathbf{e}_3$. Quali componenti dello spazio ha il punto del corpo $\mathbf{b} = (1, 0, 2)$? Quali componenti del corpo ha il vettore dello spazio $\mathbf{e}_1$?
3. Trova $\theta$ e tutte le coppie $(\varphi, \psi)$ per la rotazione della domanda 2.
:::
