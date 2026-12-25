---
title: Il teorema di Ulam
source: content/F3-set-theory/09-filters-clubs/07-club-ulam.md
source_hash: "eee5096d"
translator: agent
reviewed_by: ""
---

La misura di Lebesgue assegna a ogni insieme di una vasta famiglia di sottoinsiemi di $[0, 1]$ una grandezza tra $0$ e $1$, e la grandezza di un'unione numerabile di insiemi disgiunti è la somma delle grandezze. Ogni sottoinsieme di un insieme può ricevere una grandezza con queste proprietà? Ci poniamo la domanda per le misure che assumono solo i valori $0$ e $1$. Su $\omega_1$ la risposta è no.

::: theorem thm:club-ulam (Teorema di Ulam)
Supponiamo l'assioma della scelta. Non esiste una funzione $\mu : \mathcal{P}(\omega_1) \to \{0, 1\}$ con queste tre proprietà.

1. $\mu(\omega_1) = 1$.
2. $\mu(\{\alpha\}) = 0$ per ogni $\alpha < \omega_1$.
3. $\mu(\bigcup_n A_n) = \sum_n \mu(A_n)$ per ogni successione $(A_n)_{n \in \omega}$ di sottoinsiemi a due a due disgiunti di $\omega_1$.
:::

Prima trasformiamo $\mu$ in un ultrafiltro. Sia $U = \{A : \mu(A) = 1\}$. Per la proprietà 3, $\mu(A) + \mu(\omega_1 \setminus A) = 1$, quindi $U$ contiene $A$ oppure il suo complementare, ma non entrambi. Se $A \subseteq B$, allora $\mu(B) = \mu(A) + \mu(B \setminus A) \ge \mu(A)$. Un'unione numerabile di insiemi di misura $0$ ha misura $0$: scrivila come unione disgiunta di sottoinsiemi degli insiemi dati. Quindi $U$ è un ultrafiltro chiuso per intersezioni numerabili, per le leggi di De Morgan, e non contiene alcun singletto. Viceversa, un ultrafiltro di questo tipo definisce una $\mu$ con le tre proprietà. Quindi il @thm:club-ulam dice questo:

*Non esiste un ultrafiltro non principale su* $\omega_1$ *chiuso per intersezioni numerabili.*

Un ultrafiltro di questo tipo $U$ non conterrebbe alcun insieme numerabile $A$. L'insieme $\omega_1 \setminus A$ è l'intersezione degli insiemi $\omega_1 \setminus \{\alpha\}$, in quantità numerabile, per $\alpha \in A$, ciascuno in $U$. Quindi $\omega_1 \setminus A \in U$. Lo stesso ragionamento mostra che se un'unione numerabile $\bigcup_n A_n$ sta in $U$, allora qualche $A_n$ sta in $U$.

::: proof
Supponiamo che $U$ sia un ultrafiltro non principale su $\omega_1$ chiuso per intersezioni numerabili. Ogni $\beta < \omega_1$ è numerabile. Con l'assioma della scelta, fissiamo per ogni $\beta$ un'iniezione $f_\beta : \beta \to \omega$. Per $\alpha < \omega_1$ e $n \in \omega$, poniamo
$$
A_{\alpha, n} = \{\beta < \omega_1 : \alpha < \beta \text{ e } f_\beta(\alpha) = n\}.
$$ {#eq:club-ulam-matrix}
Questa è la *matrice di Ulam*, mostrata nella @fig:club-ulam-matrix. Ha due proprietà.

1. *Gli insiemi in una riga sono disgiunti.* Sia $\alpha \ne \alpha'$. Se $\beta \in A_{\alpha, n} \cap A_{\alpha', n}$, allora $f_\beta(\alpha) = f_\beta(\alpha') = n$, il che è impossibile poiché $f_\beta$ è iniettiva.
2. *Una colonna copre quasi tutto* $\omega_1$. Per $\alpha$ fissato, $\bigcup_n A_{\alpha, n} = \{\beta : \beta > \alpha\}$, il cui complementare $\alpha + 1$ è numerabile.

Per la proprietà 2, $\bigcup_n A_{\alpha, n} \in U$ per ogni $\alpha$. Quindi qualche $A_{\alpha, n}$ sta in $U$. Sia $n_\alpha$ il più piccolo di questi $n$. L'applicazione $\alpha \mapsto n_\alpha$ va da $\omega_1$ a $\omega$, quindi non è iniettiva, ed esistono $\alpha \ne \alpha'$ con $n_\alpha = n_{\alpha'} = n$. Allora $A_{\alpha, n}$ e $A_{\alpha', n}$ sono entrambi in $U$, e sono disgiunti per la proprietà 1. Questo è impossibile.
:::

::: figure fig:club-ulam-matrix {fig=f3-club-ulam-matrix width=0.8}
La matrice di Ulam: una riga per ogni $n \in \omega$ e una colonna per ogni $\alpha < \omega_1$. Gli insiemi $A_{\alpha, n}$ in una riga sono a due a due disgiunti. Gli insiemi in una colonna coprono tutti i $\beta > \alpha$. Se $U$ sceglie un insieme da ogni colonna, in colore, due delle scelte stanno nella stessa riga.
:::

Dunque il filtro dei club su $\omega_1$ non è un ultrafiltro: è chiuso per intersezioni numerabili per il @thm:club-club-filter, e non contiene alcun insieme numerabile. La matrice di Ulam dimostra di più. Per $\alpha$ fissato, l'unione $\bigcup_n A_{\alpha, n}$ contiene una coda, quindi è stazionaria, e per la Sezione 9.5 qualche $A_{\alpha, n}$ è stazionario. Prendi il più piccolo di questi $n$ come $n_\alpha$. Per la @prop:cho-countable-union, $\omega_1$ non è un'unione numerabile di insiemi numerabili, quindi solo una quantità numerabile di $\alpha$ hanno lo stesso $n_\alpha$. I loro insiemi $A_{\alpha, n}$ sono a due a due disgiunti e stazionari. Quindi $\omega_1$ è l'unione di $\aleph_1$ insiemi stazionari a due a due disgiunti, più un insieme residuo.

La stessa dimostrazione funziona per ogni cardinale successore $\lambda^+$ al posto di $\omega_1$, con iniezioni $f_\beta : \beta \to \lambda$ (@exr:club-ulam). Un cardinale più che numerabile $\kappa$ che ammette un ultrafiltro non principale chiuso per intersezioni di meno di $\kappa$ insiemi è detto *misurabile*. Il teorema di Ulam afferma che $\omega_1$ non è misurabile, e l'@exr:club-ulam afferma lo stesso per ogni cardinale successore.

::: check chk:club-ulam
1. Sia $\mu(A) = 1$ se $\omega_1 \setminus A$ è numerabile, e $\mu(A) = 0$ in caso contrario. Quale proprietà del @thm:club-ulam non vale?
2. Quali $\beta$ stanno in $\bigcup_n A_{5, n}$? Può $A_{5, n}$ essere vuoto per un certo $n$?
3. Dove la dimostrazione usa l'assioma della scelta?
:::
