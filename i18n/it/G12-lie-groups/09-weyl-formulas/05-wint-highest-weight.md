---
title: Il teorema del peso massimo
source: content/G12-lie-groups/09-weyl-formulas/05-wint-highest-weight.md
source_hash: "90d0c645"
translator: agent
reviewed_by: ""
---

Quali pesi sono pesi massimi, e il peso massimo determina la rappresentazione?

## L'elenco delle rappresentazioni irriducibili

::: theorem thm:wint-highest-weight (Teorema del peso massimo) {lean="none: the proof needs the Weyl character formula and the Peter-Weyl theorem, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso con un toro massimale $T$, e fissa le radici positive. L'applicazione che associa a $V$ il suo peso massimo è una biiezione dall'insieme $\widehat G$ delle rappresentazioni irriducibili a meno di isomorfismo all'insieme dei pesi dominanti in $X^*(T)$.
:::

Scrivi $V(\lambda)$ per la rappresentazione con peso massimo $\lambda$, e $\chi_\lambda$ per il suo carattere.

::: proof
*Rappresentazioni diverse hanno pesi diversi.* Il peso massimo $\lambda$ determina $\chi_V$ sugli elementi regolari di $T$ (per il @thm:wint-character-formula). Questi sono densi in $T$, perché il loro complementare è chiuso e ha misura $0$, e $\chi_V$ è continua. Quindi $\lambda$ determina $\chi_V$ su $T$ e su $G$, e quindi $V$ (per il @cor:pewe-characters).

*Ogni peso dominante compare.* Supponi che un peso dominante $\lambda \in X^*(T)$ non sia il peso massimo di nessuna $V \in \widehat G$. Cerchiamo una funzione di classe che contraddica il @cor:pewe-class-functions.

Per una funzione di classe continua $F$ su $G$ sia
$$ \Lambda(F) = \frac{1}{|W|}\int_T F|_T\,A_\rho\,\overline{A_{\lambda + \rho}} \, dt . $$ {#eq:wint-functional}
Per l'@eq:wint-class e l'@eq:wint-a-rho la media di $|F|_T A_\rho|^2$ su $T$ è $|W|\,\lVert F \rVert^2$. Quindi per la disuguaglianza di Cauchy-Schwarz $|\Lambda(F)| \le \lVert F \rVert$. Sia $V \in \widehat G$ con peso massimo $\mu$. Allora $\chi_VA_\rho = A_{\mu + \rho}$ e $\mu \ne \lambda$, quindi $\Lambda(\chi_V) = 0$ per il @lem:wint-alternating. Per il @cor:pewe-class-functions esistono combinazioni finite $s_n$ dei $\chi_V$ con $\lVert F - s_n \rVert \to 0$. Sono continue e $\Lambda(s_n) = 0$. Quindi $|\Lambda(F)| = |\Lambda(F - s_n)| \le \lVert F - s_n \rVert \to 0$, e $\Lambda(F) = 0$ per ogni $F$ continua.

Considera ora la somma sul gruppo di Weyl
$$ S_\lambda = \sum_{u \in W} e^{u\lambda} . $$ {#eq:wint-orbit-sum}
È una funzione continua su $T$ invariante per $W$. Per il @cor:mtor-classes è una funzione continua sullo spazio delle classi di coniugio, quindi si estende a una funzione di classe continua $F$ su $G$. La funzione $S_\lambda A_\rho$ è alternante con coefficienti interi. Calcola il coefficiente di $e^{\lambda + \rho}$. Un prodotto $e^{u\lambda}e^{w\rho}$ dà questo termine se $u\lambda = \lambda + (\rho - w\rho) \ge \lambda$. Ma $u\lambda \le \lambda$. Quindi $u\lambda = \lambda$ e $w = e$. Il coefficiente è il numero $k$ degli $u \in W$ con $u\lambda = \lambda$, e $k \ge 1$. Per il @lem:wint-alternating $\Lambda(F) = k \ne 0$. Questa è e questa è e questa è una contraddizione.
:::

La dimostrazione non costruisce $V(\lambda)$. Mostra che i caratteri non costituirebbero un sistema completo senza di essa. La Sezione 9.8 trova $V(\lambda)$ come spazio di funzioni su $G$.

::: example ex:wint-lists (Gli elenchi per alcuni gruppi)
- *$SU(2)$.* I pesi dominanti sono gli $m\frac\alpha2$ con $m \ge 0$, e $V(m\frac\alpha2) = V_m$. Questo è l'elenco del @thm:sutw-irreducible e del @thm:sutw-complete.
- *$SO(3)$.* I pesi dominanti sono gli $l\alpha$ con $l \ge 0$. Sono i $V_m$ con $m = 2l$ pari.
- *$SU(3)$.* C'è una rappresentazione $V(a, b)$ per ogni coppia di interi $a, b \ge 0$, con peso massimo $a\omega_1 + b\omega_2$.
- *$U(n)$.* C'è una rappresentazione per ogni successione di interi $\lambda_1 \ge \dots \ge \lambda_n$. La successione $(1, \dots, 1)$ sta nel determinante, e $(-1, \dots, -1)$ al suo inverso.
:::

Sia $G$ semisemplice. La derivata di $V(\lambda)$ è un modulo irriducibile dell'algebra di Lie complessa $\mathfrak{g}_{\mathbb{C}}$ con gli stessi pesi. Quindi è il modulo $L(\lambda)$ di A9. L'algebra $\mathfrak{g}_{\mathbb{C}}$ ha un modulo irriducibile di dimensione finita per ogni peso dominante di $P$. Il gruppo conserva solo quelli in $X^*(T)$. Per la @prop:wint-lattices il reticolo $X^*(T)$ ha indice finito in $P$. Il Capitolo 10 mostra che questo indice è l'ordine del gruppo fondamentale di $G$.

## I pesi di $V(\lambda)$

Tutti i pesi $\mu$ di $V(\lambda)$ soddisfano $\mu \le \lambda$. L'insieme dei pesi è invariante per $W$, quindi $w\mu \le \lambda$ per ogni $w$. Per $SU(3)$ vedi la @fig:wint-weights.

::: figure fig:wint-weights {fig=g12-wint-weights width=1.0}
I pesi delle rappresentazioni $V(1, 1)$, $V(3, 0)$ e $V(2, 2)$ di $SU(3)$, che hanno dimensioni $8$, $10$ e $27$. I numeri sono le multiplicities.Negli esagoni crescono di $1$ da uno strato al successivo.
:::

Se $\mu$ è un peso massimale di una rappresentazione $U$, non per forza irriducibile, allora $V(\mu)$ è contenuta in $U$: qualche parte irriducibile ha il peso $\mu$, e il suo peso massimo non può essere maggiore. Per esempio, $V(\lambda) \otimes V(\mu)$ contiene $V(\lambda + \mu)$. Il duale di $V(\lambda)$ ha i pesi $-\mu$ per i pesi $\mu$ di $V(\lambda)$. Il suo peso massimo è l'elemento dominante dell'orbita di $-\lambda$. Per $U(n)$ è $(-\lambda_n, \dots, -\lambda_1)$, e $V(a, b)^* \cong V(b, a)$ per $SU(3)$.

::: pitfall pit:wint-integral (Integrale per l'algebra o per il gruppo)
Un peso dominante in $P$ non basta. Sia $G = SO(3)$ e $\lambda = \frac\alpha2$. Allora $A_{\lambda + \rho}/A_\rho = e^{i\theta/2} + e^{-i\theta/2}$ è una buona funzione su $\mathfrak{t}$, ma non è una funzione su $T$: cambia segno quando $\theta$ cresce di $2\pi$. Quindi controlla i valori di $\lambda$ su $X_*(T)$ e non solo sulle coradici.
:::

::: check chk:wint-highest-weight
1. Quali $V(\lambda)$ di $U(n)$ hanno dimensione $1$?
2. Dimostra che $\Lambda^2\mathbb{C}^4$ è isomorfa al suo duale come rappresentazione di $SU(4)$.
3. Quale rappresentazione irriducibile di $SU(3)$ ha peso massimo $\rho$? Qual è il suo spazio dei pesi nulli?
:::
