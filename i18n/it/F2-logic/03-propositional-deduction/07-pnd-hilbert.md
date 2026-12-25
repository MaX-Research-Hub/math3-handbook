---
title: Altri sistemi di dimostrazione
source: content/F2-logic/03-propositional-deduction/07-pnd-hilbert.md
source_hash: "58757dca"
translator: agent
reviewed_by: ""
---

La deduzione naturale ha molte regole e un solo assioma, l'ipotesi. Lo stile più antico ha molti assiomi e una sola regola. Il *Begriffsschrift* di G. Frege del 1879 derivava formule da un elenco di assiomi mediante il modus ponens [@frege1879], e sistemi di questo genere prendono il nome da D. Hilbert. Questa sezione ne presenta uno piccolo, ne dimostra il teorema di deduzione e mostra che deriva le stesse formule della deduzione naturale.

## Un sistema di Hilbert

::: definition def:pnd-hilbert-system (Sistema di Hilbert)
In questa sezione le formule sono costruite dalle variabili e da $\bot$ solo con $\to$, e $\neg \varphi$ sta per $\varphi \to \bot$. Gli assiomi sono tutte le istanze degli schemi
$$ \begin{aligned} &\mathrm{H1} \quad \varphi \to (\psi \to \varphi) \\ &\mathrm{H2} \quad (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi)) \\ &\mathrm{H3} \quad \neg \neg \varphi \to \varphi \end{aligned} $$
e l'unica regola è il modus ponens: da $\varphi \to \psi$ e $\varphi$, concludi $\psi$. Una derivazione di Hilbert da un insieme $\Gamma$ è un elenco finito di formule $\varphi_1, \dots, \varphi_m$. Ogni $\varphi_i$ dell'elenco è un membro di $\Gamma$, un assioma, oppure segue per modus ponens da $\varphi_j$ e $\varphi_k$ con $j, k < i$. Qui il modus ponens significa che $\varphi_j = \varphi_k \to \varphi_i$. Scriviamo $\Gamma \vdash_{\mathrm{H}} \varphi$ se qualche derivazione di Hilbert da $\Gamma$ termina con $\varphi$. Questo è un **sistema di Hilbert**.
:::

::: lean def:pnd-hilbert-system
:::

Una derivazione di Hilbert è un elenco, non un albero, e nulla viene mai scaricato. Una riga può essere usata più volte senza essere copiata. Il prezzo è che le derivazioni sono difficili da trovare, anche per formule piccole.

::: example ex:pnd-hilbert-identity (L'identità)
$\vdash_{\mathrm{H}} \varphi \to \varphi$, mediante le cinque righe della @fig:pnd-hilbert. La riga 1 è H2 con $\psi = \varphi \to \varphi$ e $\chi = \varphi$. La riga 2 è H1 con $\psi = \varphi \to \varphi$. Il modus ponens dà la riga 3, la riga 4 è H1 con $\psi = \varphi$, e il modus ponens dà la riga 5. Nella deduzione naturale la stessa formula richiede un solo passo.
:::

::: figure fig:pnd-hilbert {fig=f2-pnd-hilbert width=0.95}
La formula $\varphi \to \varphi$ nel sistema di Hilbert (a sinistra), in cinque righe con i rispettivi motivi, e nella deduzione naturale (a destra), in un solo passo di ${\to}\mathrm{I}$. Il programma della figura verifica ogni riga di assioma rispetto al suo schema e ogni riga di modus ponens rispetto alle due righe che essa cita.
:::

## Il teorema di deduzione

La regola ${\to}\mathrm{I}$ trasforma una derivazione dall'ipotesi $\varphi$ in una derivazione di $\varphi \to \psi$. Il sistema di Hilbert non ha una regola così, ma ottiene lo stesso effetto mediante un teorema su tutte le sue derivazioni, il **teorema di deduzione**.

::: theorem thm:pnd-deduction (Teorema di deduzione)
Per ogni insieme $\Gamma$ di formule e per tutte le formule $\varphi$ e $\psi$: $\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$ se e solo se $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$.
:::

::: proof
Se $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$, aggiungi le righe $\varphi$ e $\psi$ a una derivazione di $\varphi \to \psi$; la seconda segue per modus ponens. Questo dà $\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$.

Viceversa, sia $\psi_1, \dots, \psi_m$ una derivazione di Hilbert da $\Gamma \cup \{\varphi\}$. Dimostriamo per induzione forte su $i$ che $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_i$ per ogni $i$. Ci sono tre casi.

1. $\psi_i = \varphi$. Allora $\varphi \to \psi_i$ è $\varphi \to \varphi$, che l'@ex:pnd-hilbert-identity deriva senza ipotesi.
2. $\psi_i$ è un assioma o un membro di $\Gamma$. Le tre righe $\psi_i$, poi $\psi_i \to (\varphi \to \psi_i)$ per H1, poi $\varphi \to \psi_i$ per modus ponens, derivano $\varphi \to \psi_i$ da $\Gamma$.
3. $\psi_i$ segue da $\psi_j = \psi_k \to \psi_i$ e $\psi_k$ con $j, k < i$. Per l'ipotesi induttiva, $\Gamma \vdash_{\mathrm{H}} \varphi \to (\psi_k \to \psi_i)$ e $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_k$. Scriviamo le due derivazioni una dopo l'altra, e aggiungiamo l'istanza $(\varphi \to (\psi_k \to \psi_i)) \to ((\varphi \to \psi_k) \to (\varphi \to \psi_i))$ di H2 e due passi di modus ponens. L'ultima riga è $\varphi \to \psi_i$.

Per $i = m$ questo dà $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$.
:::

::: lean thm:pnd-deduction
:::

La dimostrazione è un algoritmo: trasforma una derivazione di $m$ righe da $\Gamma \cup \{\varphi\}$ in una di $\varphi \to \psi$ da $\Gamma$, e la funzione `Deduce` di examples/F2/nd la realizza. I casi 2 e 3 aggiungono tre righe per ogni riga, e il caso 1 aggiunge cinque righe una volta sola, quindi il risultato ha al massimo $3m + 2$ righe (@exr:pnd-deduce-bound). Il teorema di deduzione è il motivo per cui H1 e H2 sono gli assiomi: il caso 2 richiede H1, il caso 3 richiede H2, e il caso 1 richiede entrambi.

## I due sistemi coincidono

Confrontiamo il sistema di Hilbert con la parte della deduzione naturale che ha le stesse formule. Una derivazione in cui ogni formula è costruita da variabili e $\bot$ con $\to$ può usare solo le regole ${\to}\mathrm{I}$, ${\to}\mathrm{E}$, ${\bot}\mathrm{E}$ e RAA. In una delle due direzioni la traduzione è un algoritmo.

::: algorithm alg:pnd-hilbert-to-nd (Da una derivazione di Hilbert a un albero)
Ingresso: una derivazione di Hilbert $\varphi_1, \dots, \varphi_m$ da $\Gamma$, con il motivo di ogni riga. Uscita: un albero $T_i$ per ogni riga.

1. per $i = 1, \dots, m$:
2. se $\varphi_i \in \Gamma$: sia $T_i$ la foglia $\varphi_i$ con l'etichetta $0$
3. se $\varphi_i$ è un assioma: sia $T_i$ la derivazione dell'@ex:pnd-h1, dell'@ex:pnd-h2 o della @prop:pnd-double-negation per essa
4. se $\varphi_i$ segue da $\varphi_j = \varphi_k \to \varphi_i$ e $\varphi_k$: sia $T_i$ un ${\to}\mathrm{E}$ con premesse $T_j$ e $T_k$
5. restituisci $T_m$
:::

Il programma segue l'algoritmo riga per riga. La funzione `axiomND` costruisce le tre derivazioni del passo 3.

```go file=examples/F2/nd/hilbert.go region=hilbert-to-nd
nd := make([]*Derivation, len(lines))
for i, l := range lines {
    switch l.Why {
    case "hyp":
        nd[i] = &Derivation{Rule: "hyp", Labels: []int{0}, Concl: l.F}
    case "mp":
        nd[i] = &Derivation{Rule: "impE", Concl: l.F, Sub: []*Derivation{nd[l.From[0]], nd[l.From[1]]}}
    default:
        nd[i] = axiomND(Norm(l.F), l.Why)
    }
}
return nd[len(nd)-1]
```

::: theorem thm:pnd-hilbert-equivalent (I due sistemi coincidono)
Siano $\Gamma$ e $\varphi$ costruiti da variabili e $\bot$ con $\to$. Allora $\Gamma \vdash_{\mathrm{H}} \varphi$ se e solo se esiste una derivazione di $\varphi$ nella deduzione naturale, con tutte le sue formule costruite nello stesso modo, le cui ipotesi aperte hanno le loro formule in $\Gamma$.
:::

::: proof
Sia $\varphi_1, \dots, \varphi_m$ una derivazione di Hilbert da $\Gamma$. Dimostriamo per induzione forte su $i$ che l'albero $T_i$ dell'@alg:pnd-hilbert-to-nd è una derivazione di $\varphi_i$ le cui ipotesi aperte sono coppie $(\gamma, 0)$ con $\gamma \in \Gamma$. Per un membro di $\Gamma$ è chiaro. Per un assioma, $T_i$ è una derivazione senza ipotesi aperte. Per il modus ponens, $T_j$ e $T_k$ sono derivazioni per l'ipotesi induttiva, ${\to}\mathrm{E}$ non scarica nulla, e le ipotesi aperte di $T_i$ sono quelle di $T_j$ e $T_k$. Le formule di $T_i$ sono costruite da quelle degli assiomi e di $\Gamma$, quindi da variabili e $\bot$ con $\to$.

Viceversa, dimostriamo per induzione sulle derivazioni (@lem:pnd-induction-derivations) che per ogni derivazione $D$ di questo tipo con conclusione $\psi$, e per ogni insieme $\Delta$ che contiene le formule delle ipotesi aperte di $D$, $\Delta \vdash_{\mathrm{H}} \psi$.

1. $D$ è una foglia $\psi$. Allora $\psi \in \Delta$, e l'unica riga $\psi$ è una derivazione di Hilbert.
2. $D$ termina con ${\to}\mathrm{E}$ da $\alpha \to \psi$ e $\alpha$. Le ipotesi aperte di entrambe le premesse stanno in $\Delta$, quindi $\Delta \vdash_{\mathrm{H}} \alpha \to \psi$ e $\Delta \vdash_{\mathrm{H}} \alpha$, e il modus ponens dà $\psi$.
3. $D$ termina con ${\to}\mathrm{I}^n$, $\psi = \alpha \to \beta$. Le ipotesi aperte della premessa stanno in $\Delta \cup \{\alpha\}$, poiché solo le coppie $(\alpha, n)$ vengono scaricate. Quindi $\Delta \cup \{\alpha\} \vdash_{\mathrm{H}} \beta$, e il @thm:pnd-deduction dà $\Delta \vdash_{\mathrm{H}} \alpha \to \beta$.
4. $D$ termina con ${\bot}\mathrm{E}$. Allora $\Delta \vdash_{\mathrm{H}} \bot$. Aggiungi l'istanza $\bot \to (\neg \psi \to \bot)$ di H1, che è $\bot \to \neg \neg \psi$; il modus ponens dà $\neg \neg \psi$, e H3 con il modus ponens dà $\psi$.
5. $D$ termina con $\mathrm{RAA}^n$. Come nel caso 3, $\Delta \cup \{\neg \psi\} \vdash_{\mathrm{H}} \bot$, quindi $\Delta \vdash_{\mathrm{H}} \neg \psi \to \bot$, che è $\neg \neg \psi$. Allora H3 e il modus ponens danno $\psi$.

Per $\Delta = \Gamma$ e per una derivazione $D$ di $\varphi$ questo dà $\Gamma \vdash_{\mathrm{H}} \varphi$.
:::

::: lean thm:pnd-hilbert-equivalent
:::

La traduzione dell'@alg:pnd-hilbert-to-nd può rendere l'albero molto più grande della lista di righe, poiché una riga usata due volte viene copiata due volte. La direzione inversa, tramite il teorema di deduzione, può anch'essa allungare la lista: ogni uso di ${\to}\mathrm{I}$ la triplica. L'@exr:pnd-hilbert-all estende il sistema di Hilbert a $\wedge$ e $\vee$ con ulteriori assiomi.

## Sequenti

Nello stesso lavoro in cui presentò la deduzione naturale, G. Gentzen introdusse una terza forma di sistema di dimostrazione, il calcolo dei sequenti [@gentzen1935]. Un sequente $\Gamma \Rightarrow \Delta$ è una coppia di elenchi finiti di formule, che si legge «se tutte le formule di $\Gamma$ valgono, allora qualche formula di $\Delta$ vale». Le sue regole agiscono su entrambi i lati: ogni connettivo ha una regola che lo introduce a sinistra e una che lo introduce a destra, e nessuna regola elimina un connettivo. Una regola, il taglio, elimina invece una formula: da $\Gamma \Rightarrow \Delta, \varphi$ e $\varphi, \Gamma \Rightarrow \Delta$ dà $\Gamma \Rightarrow \Delta$, come fa la @prop:pnd-cut per la deduzione naturale. Gentzen dimostrò che ogni derivazione può essere riscritta senza taglio. Allora ogni formula in una derivazione è una sottoformula di una formula della conclusione, il che rende la ricerca di derivazioni finita nella logica proposizionale. F13 ritorna a questo teorema.

::: check chk:pnd-hilbert
1. A quale schema corrisponde $(p \to q) \to (r \to (p \to q))$?
2. Usa il @thm:pnd-deduction per dimostrare $\varphi \to \psi, \psi \to \chi \vdash_{\mathrm{H}} \varphi \to \chi$.
3. La formula $\neg \neg p \to p$ è derivabile nel sistema di Hilbert senza H3? Usa il @thm:pnd-hilbert-equivalent e la @sec:pnd-classical.
:::
