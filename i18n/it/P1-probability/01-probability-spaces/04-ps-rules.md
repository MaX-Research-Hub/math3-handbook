---
title: Conseguenze degli assiomi
source: content/P1-probability/01-probability-spaces/04-ps-rules.md
source_hash: "1dc5df47"
translator: agent
reviewed_by: ""
---

Una macchina ha 50 pezzi. Ogni pezzo si guasta nel corso di un anno con probabilità $0.001$, e non sappiamo niente di come i guasti dipendano l'uno dall'altro. Possiamo dire qualcosa sulla probabilità che si guasti qualche pezzo? La risposta è sì: la probabilità è al più $50 \cdot 0.001 = 0.05$, qualunque sia la dipendenza. Questa sezione dimostra questa maggiorazione e le altre regole che hai usato con i dadi, a partire dagli assiomi e da nient'altro.

## Le regole fondamentali

::: theorem thm:probability-properties (Regole della probabilità)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità e siano $A, B \in \mathcal{F}$.

1. (Complementare) $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
2. (Differenza) Se $A \subseteq B$, allora $\mathbb{P}(B \setminus A) = \mathbb{P}(B) - \mathbb{P}(A)$.
3. (Monotonia) Se $A \subseteq B$, allora $\mathbb{P}(A) \le \mathbb{P}(B)$.
4. (Inclusione-esclusione) $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
:::

::: proof
1. Gli insiemi $A$ e $A^c$ sono disgiunti, e $A \cup A^c = \Omega$. Per l'additività finita (@prop:ps-finite-additivity), $\mathbb{P}(A) + \mathbb{P}(A^c) = \mathbb{P}(\Omega) = 1$.
2. Poiché $A \subseteq B$, l'insieme $B$ è l'unione disgiunta di $A$ e $B \setminus A$. Quindi $\mathbb{P}(B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$, e sottraiamo $\mathbb{P}(A)$, che è un numero finito.
3. Per la parte 2, $\mathbb{P}(B) - \mathbb{P}(A) = \mathbb{P}(B \setminus A) \ge 0$.
4. L'insieme $A \cup B$ è l'unione disgiunta di $A$ e $B \setminus A$, e $B \setminus A = B \setminus (A \cap B)$ con $A \cap B \subseteq B$. Per l'additività finita e la parte 2,
$$ \mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus (A \cap B)) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B) . $$
:::

::: lean thm:probability-properties
:::

I valori di $\mathbb{P}$ appartengono a $[0, 1]$ per definizione. La monotonia mostra di nuovo che $\mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$, quindi questa parte della definizione potrebbe essere eliminata: segue dalle altre parti quando si sa che $\mathbb{P}(A) \ge 0$.

::: example ex:ps-at-least-one-six (Almeno un sei)
Lancia un dado quattro volte, con le 1296 sequenze di lunghezza 4 equiprobabili. Sia $A$ l'evento «almeno un sei». Il suo complementare «nessun sei» ha $5^4 = 625$ sequenze. Quindi $\mathbb{P}(A) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.518$. La regola del complementare trasforma un conteggio difficile, le sequenze con uno, due, tre o quattro sei, in uno facile.
:::

Per tre eventi, applica la parte 4 due volte. Scrivi $A \cup B \cup C = (A \cup B) \cup C$ e $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$. Allora
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C) - \mathbb{P}(A \cap B) - \mathbb{P}(A \cap C) - \mathbb{P}(B \cap C) + \mathbb{P}(A \cap B \cap C) . $$
L'@exr:ps-inclusion-exclusion-three ti chiede di completare i passaggi. Lo schema si estende a $n$ eventi, con segni che si alternano, come nel principio di inclusione-esclusione del calcolo combinatorio.

## La disuguaglianza di Boole

Il principio di inclusione-esclusione richiede le probabilità di tutte le intersezioni. Spesso non le conosciamo. Allora è utile una maggiorazione: se togliamo tutte le correzioni, la somma delle probabilità può essere troppo grande, ma mai troppo piccola. La @fig:ps-union-bound mostra perché: nella somma, le parti dove gli eventi si sovrappongono sono contate due o tre volte.

::: figure fig:ps-union-bound {fig=p1-union-bound width=1.0}
La disuguaglianza di Boole. (a) Tre eventi sovrapposti $A_1$, $A_2$ e $A_3$, con aree circa $0.18$, $0.15$ e $0.13$; la loro unione è in grigio e ha area $0.35$. (b) Le tre probabilità impilate danno $0.46$, più della probabilità $0.35$ dell'unione, perché le sovrapposizioni sono contate più di una volta.
:::

::: theorem thm:union-bound (Disuguaglianza di Boole)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità e siano $A_1, A_2, A_3, \ldots \in \mathcal{F}$. Allora
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
Lo stesso vale per un numero finito di eventi: $\mathbb{P}(A_1 \cup \cdots \cup A_n) \le \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$.
:::

::: proof
Rendiamo gli eventi disgiunti senza cambiarne l'unione. Poni $B_1 = A_1$ e
$$ B_n = A_n \setminus (A_1 \cup \cdots \cup A_{n-1}) \quad \text{per } n \ge 2 . $$
Così $B_n$ è la parte di $A_n$ che non sta in nessun evento precedente. Ogni $B_n$ appartiene a $\mathcal{F}$ per la @prop:ps-sigma-closed.

Gli insiemi $B_n$ sono disgiunti a due a due. Sia $m < n$. Allora $B_m \subseteq A_m$, e $B_n$ non contiene nessun punto di $A_m$, quindi $B_m \cap B_n = \varnothing$.

Gli insiemi $B_n$ hanno la stessa unione degli insiemi $A_n$. Ogni $B_n \subseteq A_n$, quindi $\bigcup_n B_n \subseteq \bigcup_n A_n$. Viceversa, sia $\omega \in \bigcup_n A_n$, e sia $n$ l'indice più piccolo tale che $\omega \in A_n$. Allora $\omega$ non appartiene a nessun $A_m$ precedente, quindi $\omega \in B_n$.

Ora l'additività numerabile e la monotonia (@thm:probability-properties, parte 3, con $B_n \subseteq A_n$) danno
$$ \mathbb{P}\left(\bigcup_{n} A_n\right) = \mathbb{P}\left(\bigcup_{n} B_n\right) = \sum_{n} \mathbb{P}(B_n) \le \sum_{n} \mathbb{P}(A_n) . $$
Per un numero finito di eventi, poni $A_k = \varnothing$ per gli indici dopo l'ultimo.
:::

::: lean thm:union-bound
:::

Il metodo della dimostrazione, sostituire gli eventi con pezzi disgiunti che hanno la stessa unione, è lo strumento principale di questo capitolo. Lo useremo di nuovo per la continuità nella @sec:ps-continuity.

::: example ex:ps-machine (La macchina con 50 pezzi)
Sia $A_k$ l'evento «il pezzo $k$ si guasta», con $\mathbb{P}(A_k) = 0.001$ per $k = 1, \ldots, 50$. L'evento «si guasta qualche pezzo» è $A_1 \cup \cdots \cup A_{50}$. Per la disuguaglianza di Boole la sua probabilità è al più $50 \cdot 0.001 = 0.05$, quindi la macchina funziona con probabilità almeno $0.95$. Se i pezzi si guastano in modo indipendente, il valore esatto è $1 - 0.999^{50} \approx 0.0488$, vicino alla maggiorazione. Se il pezzo 1 si guasta esattamente quando si guastano tutti gli altri, il valore è $0.001$. La maggiorazione vale in tutti i casi.
:::

::: example ex:ps-birthday-bound (Compleanni nello stesso giorno)
Metti $n$ persone in una stanza e supponi che ogni compleanno sia uno dei 365 giorni, tutti equiprobabili e indipendenti. Per una coppia di persone, la probabilità che compiano gli anni lo stesso giorno è $\frac{1}{365}$. Ci sono $\binom{n}{2}$ coppie, quindi per la disuguaglianza di Boole
$$ \mathbb{P}(\text{due persone compiono gli anni lo stesso giorno}) \le \binom{n}{2} \frac{1}{365} . $$
Per $n = 10$ si ottiene al più $\frac{45}{365} \approx 0.123$; il valore esatto è circa $0.117$. La maggiorazione è buona quando è piccola. Per $n = 30$ dà $\frac{435}{365} > 1$, che è vero ma inutile.
:::

::: pitfall pit:ps-union-bound-equality (La disuguaglianza di Boole non è un'uguaglianza)
La disuguaglianza di Boole diventa un'uguaglianza solo quando le sovrapposizioni hanno probabilità 0. Un errore comune è sommare le probabilità di eventi non disgiunti, come «la probabilità di almeno un sei in 6 lanci è $6 \cdot \frac16 = 1$». Il valore corretto è $1 - (5/6)^6 \approx 0.665$. Una somma di probabilità maggiore di 1 è un segno sicuro che gli eventi si sovrappongono.
:::

::: check chk:ps-rules
1. Se $\mathbb{P}(A) = 0.6$, $\mathbb{P}(B) = 0.5$ e $\mathbb{P}(A \cup B) = 0.8$, trova $\mathbb{P}(A \cap B)$ e $\mathbb{P}(A \setminus B)$.
2. Possono esistere eventi con $\mathbb{P}(A) = 0.7$, $\mathbb{P}(B) = 0.6$ e $\mathbb{P}(A \cap B) = 0.2$? Perché?
3. Dimostra che $\mathbb{P}(A \cap B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$ per tutti gli eventi $A$ e $B$.
:::
