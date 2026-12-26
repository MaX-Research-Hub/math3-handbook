---
title: La regola di ramificazione e la regola di Young
source: content/A8-representations-of-finite-groups/09-young-tableaux/05-ytab-rules.md
source_hash: "822b8a40"
translator: agent
reviewed_by: ""
---

La base standard ci dice come si comporta $S^\lambda$ rispetto al sottogruppo $S_{n - 1}$ delle permutazioni che fissano $n$. Un secondo conteggio con i tableaux determina le molteplicità dei caratteri $\chi^\lambda$ nei caratteri di permutazione $\xi^\mu$.

## Togliere il numero più grande

Una casella di $\lambda$ è un **angolo** se è l'ultima casella della sua riga e della sua colonna. Siano $r_1 < r_2 < \dots < r_m$ le righe degli angoli, e sia $\lambda^i$ la partizione $\lambda$ con l'angolo della riga $r_i$ rimosso. In un tableau standard, $n$ è il numero più grande, quindi si trova in un angolo. Rimuovendolo si ottiene un tableau standard di forma $\lambda^i$, e ogni tableau standard di forma $\lambda^i$ compare una volta in questo modo.

::: theorem thm:ytab-branching (La regola di ramificazione) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Sia $\lambda$ una partizione di $n \ge 2$, con $\lambda^1, \dots, \lambda^m$ come sopra. Allora
$$ \operatorname{Res}^{S_n}_{S_{n - 1}} S^\lambda \cong S^{\lambda^1} \oplus \dots \oplus S^{\lambda^m}, \qquad \operatorname{Res}^{S_n}_{S_{n - 1}}\chi^\lambda = \sum_{i = 1}^m \chi^{\lambda^i} . $$
:::

::: proof
Per $i = 0, \dots, m$, sia $V^{(i)}$ il sottospazio generato dagli $e_t$ per i $t$ standard con $n$ in una delle righe $r_1, \dots, r_i$. Quindi $V^{(0)} = 0$ e $V^{(m)} = S^\lambda$. Per il @thm:ytab-standard-basis, $\dim V^{(i)} = f^{\lambda^1} + \dots + f^{\lambda^i}$.

Definiamo un'applicazione lineare $\theta_i: M^\lambda \to M^{\lambda^i}$ sui tabloidi: $\theta_i\{t\}$ è $\{t\}$ con $n$ rimosso se $n$ si trova nella riga $r_i$ di $\{t\}$, e $0$ altrimenti. Un $\sigma \in S_{n - 1}$ fissa $n$, quindi $\theta_i$ è un omomorfismo di rappresentazioni di $S_{n - 1}$. Sia $t$ un tableau standard, con $n$ nell'angolo della riga $r_j$ e colonna $c = \lambda_{r_j}$. I tabloidi di $e_t$ sono i $\{qt\}$ per $q \in C_t$, e $n$ si trova nella colonna $c$ di $qt$.

- Se $j = i$, allora $n$ si trova nella riga $r_i$ di $qt$ esattamente quando $q$ fissa $n$. Questi $q$ formano il gruppo di colonna del tableau $t'$ ottenuto da $t$ senza $n$. Quindi $\theta_i(e_t) = e_{t'}$.
- Se $j < i$, allora $\lambda_{r_i} < \lambda_{r_j} = c$, quindi la colonna $c$ non ha caselle nella riga $r_i$, e $\theta_i(e_t) = 0$.

Quindi $\theta_i$ manda $V^{(i)}$ sul sottospazio generato dai politabloidi standard di forma $\lambda^i$, che è $S^{\lambda^i}$, e $V^{(i - 1)}$ è contenuto nel nucleo. Il nucleo di $\theta_i$ su $V^{(i)}$ ha dimensione $\dim V^{(i)} - f^{\lambda^i} = \dim V^{(i - 1)}$, quindi è $V^{(i - 1)}$.

Ora $V^{(m)} = S^\lambda$ è invariante rispetto a $S_{n - 1}$. Se $V^{(i)}$ è invariante, allora anche $V^{(i - 1)}$ lo è, essendo il nucleo di un omomorfismo su $V^{(i)}$. Per induzione discendente, ogni $V^{(i)}$ è invariante, e $\theta_i$ induce $V^{(i)}/V^{(i - 1)} \cong S^{\lambda^i}$. Per il teorema di Maschke (@thm:msk-maschke), $V^{(i)} \cong V^{(i - 1)} \oplus S^{\lambda^i}$, e la tesi segue.
:::

Questa è la **regola di ramificazione**. Le componenti irriducibili sono distinte, quindi nella restrizione ogni componente ha molteplicità $1$. La @fig:ytab-branching mostra la regola con i segmenti del reticolo di Young della @sec:symr-lattice. Restringiamo $\chi^\lambda$ da $S_n$ a $S_{n - 1}$, poi a $S_{n - 2}$, e così via fino a $S_1$. Le componenti alla fine sono i cammini da $\emptyset$ a $\lambda$, quindi si ritrova $\chi^\lambda(1) = f^\lambda$. Nella base standard, ogni cammino è un tableau standard.

::: figure fig:ytab-branching {fig=a8-ytab-branching width=0.95}
Il reticolo di Young dal livello $0$ al livello $5$. Un segmento unisce $\mu$ a $\lambda$ quando $\mu$ è $\lambda$ con una casella rimossa. Per la regola di ramificazione, le componenti della restrizione di $\chi^\lambda$ a $S_{n - 1}$ sono i diagrammi del livello inferiore uniti a $\lambda$. I segmenti spessi sotto $(3, 2)$ mostrano che la restrizione di $\chi^{(3, 2)}$ a $S_4$ è $\chi^{(3, 1)} + \chi^{(2, 2)}$.
:::

::: proposition prop:ytab-sum-squares (La somma dei quadrati) {lean="none: the proof needs the dimensions of the Specht modules or the Robinson-Schensted correspondence, which Mathlib does not have, and is left to a later pass"}
Per ogni $n \ge 1$,
$$ \sum_{\lambda \vdash n} (f^\lambda)^2 = n! . $$
:::

::: proof
Per il @thm:ytab-irreducible e il @cor:ytab-dimension, i caratteri irriducibili di $S_n$ sono i $\chi^\lambda$ con $\chi^\lambda(1) = f^\lambda$. Applichiamo il @cor:chor-sum-squares a $G = S_n$.
:::

Per $n = 4$, si ha $1 + 9 + 4 + 9 + 1 = 24$. L'@exr:ytab-sum-squares-lattice dimostra l'identità dal reticolo, e la sezione Link fornisce una biiezione.

## Numeri di Kostka

Sia $\mu = (\mu_1, \dots, \mu_l)$ una partizione di $n$. Un riempimento di $\lambda$ di **contenuto** $\mu$ mette il numero $i$ in $\mu_i$ caselle di $\lambda$, per $i = 1, \dots, l$.

::: definition def:ytab-kostka (Numero di Kostka)
Siano $\lambda$ e $\mu$ partizioni di $n$. Il **numero di Kostka** $K_{\lambda\mu}$ è il numero di riempimenti di $\lambda$ di contenuto $\mu$ le cui righe crescono debolmente da sinistra a destra e le cui colonne crescono strettamente dall'alto in basso.
:::

::: lean def:ytab-kostka
:::

Un riempimento di contenuto $(1^n)$ è un riempimento con $1, \dots, n$, quindi $K_{\lambda(1^n)} = f^\lambda$. Per $\lambda = (3, 1)$ e $\mu = (2, 1, 1)$, i due $1$ riempiono le prime due caselle della prima riga, e i riempimenti sono $112|3$ e $113|2$. Quindi $K_{(3, 1)(2, 1, 1)} = 2$.

In un riempimento di questo tipo gli elementi della colonna $c$ crescono strettamente, quindi l'elemento nella riga $r$ è almeno $r$. Quindi gli elementi $\le k$ si trovano nelle prime $k$ righe, e $\mu_1 + \dots + \mu_k \le \lambda_1 + \dots + \lambda_k$. Dunque $K_{\lambda\mu} \ne 0$ implica $\lambda \trianglerighteq \mu$. Se $\lambda = \mu$, gli elementi $\le k$ riempiono le prime $k$ righe per ogni $k$, quindi la riga $i$ contiene solo $i$, e $K_{\lambda\lambda} = 1$. La matrice dei numeri di Kostka è unitriangolare nell'ordine di dominanza.

## La regola di Young

::: theorem thm:ytab-young-rule (La regola di Young) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Per ogni partizione $\mu$ di $n$,
$$ \xi^\mu = \sum_{\lambda \vdash n} K_{\lambda\mu}\,\chi^\lambda . $$ {#eq:ytab-young-rule}
:::

::: proof
Siano $R_1, \dots, R_l$ i blocchi del sottogruppo di Young $S_\mu$ (@def:symr-young-subgroup). Per il @thm:indr-frobenius-reciprocity e la @prop:msk-invariants-dim, la molteplicità di $\chi^\lambda$ in $\xi^\mu = \operatorname{Ind}_{S_\mu}^{S_n} 1$ è
$$ \langle 1, \operatorname{Res}_{S_\mu}\chi^\lambda \rangle_{S_\mu} = \dim (S^\lambda)^{S_\mu} . $$
Per un tableau $s$ di forma $\lambda$, sia $T(s)$ il riempimento che sostituisce ogni elemento con l'indice $i$ del suo blocco $R_i$. Ha contenuto $\mu$. Sia $P = \sum_{\sigma \in S_\mu}\sigma$. Allora $P/|S_\mu|$ è una proiezione di $S^\lambda$ su $(S^\lambda)^{S_\mu}$, e $E_s = Pe_s$ ha le seguenti proprietà.

1. Se $T(s) = T(s')$, allora $s' = \sigma s$ per un $\sigma \in S_\mu$, e $E_{s'} = P\sigma e_s = E_s$. Quindi scriviamo $E_T$ per $T = T(s)$.
2. Se una colonna di $s$ contiene due elementi $a, b$ dello stesso blocco, allora $\tau = (a\ b)$ appartiene a $S_\mu \cap C_s$. Per il @lem:ytab-polytabloid-action, $E_s = P\tau e_s = -E_s$, quindi $E_s = 0$.
3. Se $s$ è standard, allora le righe e le colonne di $T(s)$ crescono debolmente, poiché i blocchi sono intervalli. Inoltre, se $E_s \ne 0$, per il punto 2 le colonne crescono strettamente.

Per i punti da 1 a 3 e per il @thm:ytab-standard-basis, $(S^\lambda)^{S_\mu}$ è generato dagli $E_T$ per i $K_{\lambda\mu}$ riempimenti $T$ della @def:ytab-kostka. Resta da dimostrare che questi $E_T$ sono linearmente indipendenti.

Le orbite di $S_\mu$ sui tabloidi di forma $\lambda$ corrispondono alle classi di riga $[U]$ dei riempimenti $U$ di contenuto $\mu$, dove $[U]$ registra solo quali numeri contiene ogni riga. Sia $O_{[U]}$ la somma dei tabloidi dell'orbita. Allora $P\{s\}$ è un multiplo positivo di $O_{[T(s)]}$, quindi $E_T = \sum_{q \in C_s}\varepsilon(q)\,P\{qs\}$ è una combinazione degli $O_{[T \circ q]}$, dove $T \circ q$ è $T$ con ogni colonna permutata da $q$. Ordiniamo le classi di riga come i tabloidi della @sec:ytab-basis: sia $m_{rk}(U)$ il numero di elementi $\le k$ nelle prime $r$ righe, e poniamo $[U] \trianglerighteq [V]$ se $m_{rk}(U) \ge m_{rk}(V)$ per ogni $r, k$.

Sia $T$ uno dei nostri riempimenti, e $U = T \circ q$. Nella colonna $c$ di $T$, gli $a_c(k)$ elementi $\le k$ occupano le prime $a_c(k)$ caselle. Nella colonna $c$ di $U$ esse sono in posizione arbitraria, quindi al più $\min(a_c(k), r)$ di loro si trovano nelle prime $r$ righe. Sommando su $c$, $m_{rk}(U) \le m_{rk}(T)$. Se l'uguaglianza vale per ogni $r$ e $k$, allora ogni colonna di $U$ ha i suoi elementi $\le k$ in alto, per ogni $k$, quindi cresce e $U = T$. Gli elementi di una colonna di $T$ sono distinti, quindi ciò avviene solo per $q = 1$. Dunque $O_{[T]}$ compare in $E_T$ con coefficiente non nullo, e ogni altro $O_{[U]}$ in $E_T$ soddisfa $[U] \triangleleft [T]$. Poiché le righe di $T$ crescono, $T$ è determinato da $[T]$. Ora il ragionamento per l'indipendenza nel @thm:ytab-standard-basis si applica a un $[T]$ massimale in una relazione $\sum b_T E_T = 0$.
:::

Un vettore $v \in (S^\lambda)^{S_\mu}$ definisce l'omomorfismo $M^\mu \to S^\lambda$ che manda il tabloido con le righe $R_1, \dots, R_l$ in $v$. Passando agli aggiunti, questi sono gli omomorfismi semistandard $S^\lambda \to M^\mu$ di James, e gli $E_T$ ne forniscono una base.

Questa è la **regola di Young**. Per le osservazioni dopo la @def:ytab-kostka, raffina la @prop:symr-triangular: l'intero $m_{\mu\lambda}$ di quella proposizione è $K_{\lambda\mu}$. Per $\mu = (2, 1, 1)$, i riempimenti $1123$, $112|3$, $113|2$, $11|23$ e $11|2|3$ danno
$$ \xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)} , $$
come nella @sec:symr-tables. Per $\mu = (1^n)$, la regola di Young dice che $\chi^\lambda$ compare $f^\lambda$ volte nel carattere regolare. La funzione Go `Kostka` del pacchetto conta i riempimenti, e il test verifica l'@eq:ytab-young-rule per $n \le 7$.

::: check chk:ytab-rules
1. Restringi $\chi^{(3, 2)}$ a $S_4$ con la regola di ramificazione, e confronta i gradi.
2. Calcola $K_{(3, 2)(2, 2, 1)}$.
3. Quali $\lambda \vdash 4$ soddisfano $K_{\lambda(2, 2)} \ne 0$? Scomponi $\xi^{(2, 2)}$.
:::
