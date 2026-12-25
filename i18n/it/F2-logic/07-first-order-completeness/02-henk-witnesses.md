---
title: Testimoni di Henkin
source: content/F2-logic/07-first-order-completeness/02-henk-witnesses.md
source_hash: "e1631f05"
translator: agent
reviewed_by: ""
---

In una dimostrazione in F1, un enunciato «esiste un $x$ tale che $P(x)$» viene usato dando un nome a un elemento così: «sia $c$ tale che $P(c)$». La regola ${\exists}\mathrm{E}$ del Capitolo 6 è la forma formale di questa mossa all'interno di una derivazione. In questa sezione facciamo la mossa una volta per tutte, per l'intera teoria. A ogni enunciato $\exists x \, \varphi$ viene assegnata una propria nuova costante, e un assioma afferma che la costante è un esempio, se ne esiste uno.

## Il linguaggio dei testimoni

Quando aggiungiamo costanti per gli enunciati di $\mathcal{L}$, il nuovo linguaggio contiene nuovi enunciati $\exists x \, \varphi$ che menzionano le nuove costanti, e questi hanno a loro volta bisogno di testimoni. Le costanti si aggiungono quindi per stadi, e la @fig:henk-witness-chain mostra la catena dei linguaggi.

::: definition def:henk-witness (Linguaggio dei testimoni e assiomi dei testimoni)
Sia $\mathcal{L}$ un linguaggio. Definiamo i linguaggi $\mathcal{L}_0 \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$ per ricorsione. Sia $\mathcal{L}_0 = \mathcal{L}$. Per ogni enunciato $\sigma$ di $\mathcal{L}_n$ della forma $\exists x \, \varphi$ che non è un enunciato di $\mathcal{L}_{n - 1}$ (per $n \geq 1$), prendiamo un nuovo simbolo di costante $c_\sigma$, e sia $\mathcal{L}_{n + 1}$ l'insieme $\mathcal{L}_n$ con l'aggiunta di tutte queste costanti. Il *linguaggio dei testimoni* è l'unione $\mathcal{L}^{+} = \mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2 \cup \cdots$. Per un enunciato $\sigma = \exists x \, \varphi$ di $\mathcal{L}^{+}$, la costante $c_\sigma$ è il **testimone di Henkin** di $\sigma$, e l'enunciato
$$ \exists x \, \varphi \to \varphi[c_\sigma/x] $$
è l'*assioma del testimone* di $\sigma$. L'insieme di tutti gli assiomi dei testimoni è $W$.
:::

Ogni enunciato $\exists x \, \varphi$ di $\mathcal{L}^{+}$ è una stringa di un numero finito di simboli, quindi è un enunciato di qualche $\mathcal{L}_n$, e il primo $n$ di questo tipo gli dà un testimone in $\mathcal{L}_{n + 1}$. Poiché $\exists x \, \varphi$ è un enunciato, $\varphi$ non ha variabili libere diverse da $x$, e $\varphi[c_\sigma/x]$ è un enunciato. Una costante è sostituibile per ogni variabile, quindi non è necessaria alcuna condizione.

::: figure fig:henk-witness-chain {fig=f2-henk-witness-chain width=0.95}
La catena dei linguaggi per $\mathcal{L} = \{P\}$ con un simbolo di relazione unario. Gli enunciati $\exists x \, P(x)$, $\exists x \, \neg P(x)$ e $\exists x \, (x = x)$ di $\mathcal{L}_0$ ricevono i testimoni $c_1$, $c_2$ e $c_3$ in $\mathcal{L}_1$. Gli enunciati $\exists x \, (x = c_1)$ e $\exists x \, (P(x) \wedge x \neq c_2)$ di $\mathcal{L}_1$ menzionano le nuove costanti, e ricevono testimoni in $\mathcal{L}_2$. Ogni enunciato di $\mathcal{L}^{+}$ riceve il proprio testimone uno stadio dopo lo stadio delle sue costanti.
:::

L'assioma del testimone non afferma che $\varphi[c_\sigma/x]$ sia vero. Afferma che se qualche elemento soddisfa $\varphi$, allora anche $c_\sigma$ lo soddisfa. In una struttura in cui $\exists x \, \varphi$ è vero, possiamo interpretare $c_\sigma$ come uno di questi elementi, e allora l'assioma è vero. In una struttura in cui $\exists x \, \varphi$ è falso, l'assioma è vero per ogni valore di $c_\sigma$. Questo dà un motivo semantico per il teorema successivo: ogni modello di $T$ diventa un modello di $T \cup W$ quando interpretiamo correttamente i testimoni (@exr:henk-witness-semantic). Ma non possiamo usare i modelli per dimostrare il teorema di completezza, poiché l'esistenza dei modelli è proprio ciò che vogliamo dimostrare. La dimostrazione deve essere sintattica.

## Una nuova costante agisce come una variabile

Una costante che non compare in nessuna ipotesi non porta alcuna informazione, quindi si comporta come una variabile. Il lemma successivo lo dice con precisione.

::: lemma lem:henk-new-constant (Una nuova costante agisce come una variabile)
Sia $D$ una derivazione del primo ordine in un linguaggio con un simbolo di costante $c$, e sia $y$ una variabile che non compare in $D$. Sostituisci ogni occorrenza di $c$ in $D$ con $y$. Il risultato $D'$ è una derivazione, e la sua conclusione e le sue ipotesi aperte sono quelle di $D$ con $c$ sostituita da $y$.
:::

::: proof
Scriviamo $\psi'$ per $\psi$ con $c$ sostituita da $y$, e $t'$ per la stessa operazione su un termine $t$. Ogni formula $\psi$ di $D$ non ha occorrenze di $y$. Ogni variabile $x$ di $D$ è diversa da $y$, quindi $(\psi[t/x])' = \psi'[t'/x]$, per induzione su $\psi$. Usiamo l'induzione sulle derivazioni (@lem:pnd-induction-derivations) e verifichiamo che ogni passo di $D$ diventi un passo della stessa regola. Le regole del Capitolo 3 non hanno condizioni sui termini, e le ipotesi che scaricano non cambiano. Per ${\forall}\mathrm{E}$ e ${\exists}\mathrm{I}$ con un termine $t$ sostituibile per $x$ in $\varphi$, il passo diventa la stessa regola con il termine $t'$ in $\varphi'$. La nuova variabile $y$ di $t'$ è sostituibile, poiché nessun quantificatore di $D$ lega $y$. Lo stesso vale per ${=}\mathrm{E}$. Per ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$ su $x$, le variabili libere di $\gamma'$ sono quelle di $\gamma$, con $y$ aggiunta se $c$ compare in $\gamma$. Poiché $x \neq y$, $x$ è libera in $\gamma'$ solo se è libera in $\gamma$, quindi le condizioni sulla variabile propria sono ancora soddisfatte.
:::

::: corollary cor:henk-new-constant (Costanti che le ipotesi non menzionano)
Sia $\Gamma$ un insieme di formule e $\varphi$ una formula.

1. Se $\Gamma \vdash \varphi$, la costante $c$ non compare in $\Gamma$, e la variabile $y$ non compare in $\varphi$, allora $\Gamma \vdash \varphi[y/c]$, dove $\varphi[y/c]$ è $\varphi$ con ogni $c$ sostituita da $y$.
2. Sia $\mathcal{L}'$ il linguaggio $\mathcal{L}$ con nuovi simboli di costante aggiunti. Se $\Gamma$ e $\varphi$ sono in $\mathcal{L}$ e una derivazione in $\mathcal{L}'$ dà $\Gamma \vdash \varphi$, allora una derivazione in $\mathcal{L}$ dà $\Gamma \vdash \varphi$.
:::

::: proof
1. Sia $D$ una derivazione di $\varphi$ da $\Gamma$, e sia $z$ una variabile che non compare né in $D$ né in $\varphi$. Per il @lem:henk-new-constant, $D$ con $c$ sostituita da $z$ deriva $\varphi[z/c]$ dalle stesse ipotesi, poiché $c$ non vi compare. La variabile $z$ non è libera in tali ipotesi, quindi ${\forall}\mathrm{I}$ dà $\forall z \, \varphi[z/c]$. Poi ${\forall}\mathrm{E}$ con il termine $y$ dà $\varphi[z/c][y/z] = \varphi[y/c]$. Il termine $y$ è sostituibile, poiché $y$ non compare in $\varphi$.
2. Una derivazione $D$ in $\mathcal{L}'$ usa un numero finito di nuove costanti. Sostituiscile una alla volta con variabili che non compaiono nella derivazione corrente. Per il @lem:henk-new-constant ogni risultato è una derivazione. Le ipotesi aperte e la conclusione non cambiano, poiché sono in $\mathcal{L}$. L'ultimo risultato è una derivazione in $\mathcal{L}$.
:::

Per il punto 2, una teoria $T$ in $\mathcal{L}$ deriva gli stessi enunciati di $\mathcal{L}$ quando la consideriamo come una teoria in un linguaggio più grande con nuove costanti. In particolare, $T$ è coerente in $\mathcal{L}$ esattamente quando è coerente in $\mathcal{L}^{+}$, e non è necessario specificare in quale linguaggio si trova una derivazione di $\bot$.

## I testimoni preservano la coerenza

Il lemma successivo aggiunge un assioma del testimone. La sua dimostrazione è la forma formale del ragionamento «se $\exists x \, \varphi$ è vero, sia $c$ tale che $\varphi(c)$; non si sa nulla di $c$ se non questo, quindi non può nascere nessuna contraddizione».

::: lemma lem:henk-one-witness (Un assioma del testimone)
Sia $S$ un insieme coerente di enunciati, sia $\exists x \, \varphi$ un enunciato, e sia $c$ un simbolo di costante che non compare né in $S$ né in $\varphi$. Allora $S \cup \{\exists x \, \varphi \to \varphi[c/x]\}$ è coerente.
:::

::: proof
Supponiamo che $S \cup \{\exists x \, \varphi \to \varphi[c/x]\} \vdash \bot$. Per ${\to}\mathrm{I}$, $S \vdash \neg (\exists x \, \varphi \to \varphi[c/x])$. Sia $y$ una variabile che non compare in $\varphi$. Per il punto 1 del @cor:henk-new-constant, $S \vdash \neg (\exists x \, \varphi \to \varphi[y/x])$, poiché $c$ non compare in $\varphi$. La variabile $y$ non è libera negli enunciati di $S$, quindi ${\forall}\mathrm{I}$ dà $S \vdash \chi$ per l'enunciato
$$ \chi = \forall y \, \neg (\exists x \, \varphi \to \varphi[y/x]) . $$
Mostriamo che $\chi \vdash \bot$, quindi $S \vdash \bot$, il che è assurdo. Due brevi derivazioni del Capitolo 3 danno $\neg (\alpha \to \beta) \vdash \alpha$ e $\neg (\alpha \to \beta), \beta \vdash \bot$ per tutte le formule $\alpha$ e $\beta$ (@exr:henk-two-derivations). Da $\chi$, ${\forall}\mathrm{E}$ con il termine $y$ dà $\neg (\exists x \, \varphi \to \varphi[y/x])$, e la prima derivazione dà $\exists x \, \varphi$. Ora usa ${\exists}\mathrm{E}$ su $\exists x \, \varphi$ con l'ipotesi $[\varphi]^1$. Da $\chi$, ${\forall}\mathrm{E}$ con il termine $x$ dà $\neg (\exists x \, \varphi \to \varphi)$. Il termine $x$ è sostituibile per $y$, poiché $y$ compare solo dove $x$ era libera in $\varphi$. Con $[\varphi]^1$, la seconda derivazione dà $\bot$. Il passo ${\exists}\mathrm{E}^1$ conclude $\bot$. La sua condizione è soddisfatta, poiché $x$ non è libera né in $\bot$ né nell'enunciato $\chi$.
:::

::: theorem thm:henk-witness-conservative (I testimoni preservano la coerenza)
Sia $T$ una teoria coerente in $\mathcal{L}$. Allora $T \cup W$ è una teoria coerente in $\mathcal{L}^{+}$. Inoltre, per ogni enunciato $\sigma$ di $\mathcal{L}$, $T \cup W \vdash \sigma$ se e solo se $T \vdash \sigma$.
:::

::: proof
Se $T \cup W \vdash \bot$, allora qualche insieme finito $T \cup \{w_1, \dots, w_k\}$ con $w_i \in W$ deriva $\bot$. Elenchiamo i $w_i$ in modo che gli stadi delle loro costanti non decrescano: se $w_i$ è l'assioma di un enunciato di $\mathcal{L}_n$ che non è in $\mathcal{L}_{n - 1}$, la sua costante $c_i$ è nuova in $\mathcal{L}_{n + 1}$. Allora $c_j$ non compare in $T$, che è in $\mathcal{L}$. Non compare in $w_i$ per $i < j$, poiché $w_i$ è in $\mathcal{L}_{m + 1}$ per un certo $m \leq n$ e $c_i \neq c_j$. Né compare nella formula $\varphi_j$ di $w_j$, che è in $\mathcal{L}_n$. Per il @lem:henk-one-witness e per induzione su $j$, ogni $T \cup \{w_1, \dots, w_j\}$ è coerente. Il caso $j = k$ contraddice la scelta dei $w_i$. Qui $T$ è coerente in $\mathcal{L}^{+}$ all'inizio per il punto 2 del @cor:henk-new-constant.

Per la seconda affermazione, $T \vdash \sigma$ dà $T \cup W \vdash \sigma$ per indebolimento. Viceversa, supponiamo $T \cup W \vdash \sigma$ e $T \nvdash \sigma$. Allora $T \cup \{\neg \sigma\}$ è una teoria coerente in $\mathcal{L}$, quindi $T \cup \{\neg \sigma\} \cup W$ è coerente per la prima affermazione. Ma questa teoria deriva $\sigma$ e $\neg \sigma$, il che è una contraddizione.
:::

La seconda affermazione dice che gli assiomi dei testimoni sono *conservativi* rispetto a $T$: essi permettono a $T$ di dimostrare nuove cose sulle nuove costanti, ma nulla di nuovo sui simboli vecchi.

::: check chk:henk-witnesses
1. Nel linguaggio $\{P\}$, qual è il primo stadio che contiene il testimone di $\exists x \, (x = c_{\exists x \, P(x)})$? E il primo che contiene il testimone di $\exists x \, \exists y \, (x \neq y)$?
2. Perché il @lem:henk-one-witness non vale se $c$ compare in $S$? Prendi $S = \{\neg P(c), \exists x \, P(x)\}$.
3. Nella dimostrazione del @lem:henk-one-witness, perché $y$ non deve comparire in $\varphi$? Prova con $\varphi = \exists y \, (x \neq y)$ con $y$ al posto di una nuova variabile.
:::
