---
title: Un'azione di $\mathbb{R}^n$
source: content/C8-classical-mechanics/10-liouville-arnold/03-larn-action.md
source_hash: "0c4c7a7b"
translator: agent
reviewed_by: ""
---

Su una componente regolare compatta $\mathcal{T}$ ci sono $n$ flussi che commutano tra loro. Insieme formano un unico oggetto: il gruppo $\mathbb{R}^n$ muove i punti di $\mathcal{T}$. Questo passaggio non richiede una forma simplettica, quindi lo enunciamo per una qualsiasi varietà.

In questa sezione e nella successiva, $Y$ è una varietà connessa di dimensione $n$. Su di essa sono dati campi lisci completi $X_1, \dots, X_n$ con $[X_i, X_j] = 0$ per ogni $i, j$, linearmente indipendenti in ogni punto. Sia $g_i^s$ il flusso di $X_i$. Per $\tau = (\tau_1, \dots, \tau_n) \in \mathbb{R}^n$ poni
$$ g^\tau = g_1^{\tau_1} \circ g_2^{\tau_2} \circ \dots \circ g_n^{\tau_n} . $$ {#eq:larn-action}

::: proposition prop:larn-action (L'azione di $\mathbb{R}^n$)
L'applicazione $(\tau, x) \mapsto g^\tau(x)$ è un'azione liscia del gruppo $\mathbb{R}^n$ su $Y$: $g^0 = \mathrm{id}$ e $g^{\tau + \sigma} = g^\tau \circ g^\sigma$. Per $a \in \mathbb{R}^n$ la curva $s \mapsto g^{sa}(x)$ è la curva integrale di $\sum_ia_iX_i$ per $x$.
:::

::: proof
L'applicazione è liscia come composizione di flussi lisci. Per il @thm:vff-commuting-flows le applicazioni $g_i^s$ e $g_j^r$ commutano. Possiamo quindi raggruppare i fattori:
$$ g^\tau \circ g^\sigma = (g_1^{\tau_1} \circ g_1^{\sigma_1}) \circ \dots \circ (g_n^{\tau_n} \circ g_n^{\sigma_n}) = g^{\tau + \sigma} . $$
Ogni fattore può essere messo al primo posto. Quindi la derivata di $\tau \mapsto g^\tau(x)$ nella direzione $e_i$ è $X_i(g^\tau(x))$ e per la regola della catena $\frac{d}{ds}g^{sa}(x) = \sum_ia_iX_i(g^{sa}(x))$.
:::

Fissa un punto $x_0 \in Y$. L'applicazione dell'orbita è
$$ \Theta \colon \mathbb{R}^n \to Y , \qquad \Theta(\tau) = g^\tau(x_0) , \qquad d\Theta_\tau(e_i) = X_i(\Theta(\tau)) . $$ {#eq:larn-orbit-map}
Il suo differenziale manda una base in una base. Per il @thm:inverse-function in carte, $\Theta$ è un [[local-diffeomorphism|diffeomorfismo locale]].

::: lemma lem:larn-open-orbit (Un'orbita)
L'azione è transitiva: $\Theta$ è suriettiva.
:::

Lo dimostri fatto nell'@exr:larn-open-orbit. L'idea è semplice. Ogni orbita è aperta, poiché l'applicazione dell'orbita è un diffeomorfismo locale. Il complementare di un'orbita è unione di altre orbite, quindi è anch'esso aperto. Una varietà connessa non è unione di due insiemi aperti non vuoti e disgiunti.

Quindi $\Theta$ avvolge lo spazio $\mathbb{R}^n$ attorno a $Y$. Non può essere iniettiva se $Y$ è compatta, perché allora $\mathbb{R}^n$ sarebbe [[homeomorphism|omeomorfa]] a $Y$. Nella sezione successiva determiniamo quante volte $\Theta$ assume ogni valore.

::: example ex:larn-action-oscillators (Due oscillatori)
Sia $\mathcal{T}$ il prodotto delle circonferenze $F_i = f_i > 0$ dell'@ex:larn-oscillators con $n = 2$. Ogni $g_i^s$ ruota la coppia $(q^i, p_i)$ e non tocca l'altra coppia. Il flusso di $F_i$ risolve $(q^i)' = p_i$, $p_i' = -\nu_i^2q^i$, quindi ha periodo $2\pi/\nu_i$. Quindi $g^\tau(x) = x$ esattamente quando $\tau_1 \in \frac{2\pi}{\nu_1}\mathbb{Z}$ e $\tau_2 \in \frac{2\pi}{\nu_2}\mathbb{Z}$.
:::

::: check chk:larn-action
1. I campi $\partial_x$ e $x\,\partial_y$ su $\mathbb{R}^2$ non commutano. Calcola tutte e due le composizioni dei loro flussi.
2. Sia $Y = \mathbb{R} \times S^1$ con i campi $\partial_x + \partial_\theta$ e $\partial_\theta$. Calcola $g^\tau$ e tutti i $\tau$ tali che $g^\tau(x_0) = x_0$.
3. Quale parte della dimostrazione del @lem:larn-open-orbit non vale per $\mathbb{R}$ che agisce su $\mathbb{R}^2$ per traslazioni lungo il primo asse?
:::
