---
title: "Metateoria"
source: content/F7-type-theory/09-inductive-constructions/05-cic-metatheory.md
source_hash: "34d6d95b"
translator: agent
reviewed_by: ""
---

La metateoria del Capitolo 7 si estende al calcolo, con i casi in più per le costanti e i ricursori. Il teorema difficile, la normalizzazione, qui è solo enunciato.

::: theorem thm:cic-confluence (Confluenza) {lean="none: the proof of confluence for beta, delta and iota with eta on typed terms is long"}
1. La relazione $\to$ formata da passi β, δ e ι è confluente su tutti i termini. Quindi $A \equiv B$ vale, nella conversione senza η, esattamente quando $A$ e $B$ si riducono a un termine comune.
2. Con l'equazione η, la confluenza vale sui termini tipati del sistema del @thm:cic-sn, e non vale sui termini non tipati [@werner1994].
:::

L'idea della parte 1 è la riduzione parallela della dimostrazione di Church e Rosser nel Capitolo 1. I passi non si sovrappongono mai: un redex β ha una λ in testa, un redex δ una definizione, e un redex ι un ricursore con un costruttore come premessa principale. In ciascun lato sinistro ogni variabile compare una sola volta. Un sistema di questo genere è confluente, con lo stesso metodo. L'equazione η rompe questo risultato sui termini non tipati. Il termine $\lambda x{:}A.\,(\lambda y{:}B.\,y)\,x$ è $\lambda x{:}A.\,x$ per un passo β sotto la λ, e $\lambda y{:}B.\,y$ per η. Se $A$ e $B$ sono tipi normali distinti, i due risultati non hanno un ridotto comune. In un termine tipato $A \equiv B$, e Werner dimostra la confluenza per i termini tipati dopo la normalizzazione.

La parte 1 dà l'iniettività di Π: se $\Pi x{:}A.B \equiv \Pi x{:}A'.B'$ nella conversione senza η, allora entrambi si riducono a uno stesso tipo Π, quindi $A \equiv A'$ e $B \equiv B'$. Mostra anche che $\mathrm{Sort}\,u \equiv \mathrm{Sort}\,v$ solo per $u = v$. Il lemma di sostituzione, la generazione e il fatto che i tipi sono tipati, dal @lem:dept-pts-basic, valgono per il calcolo con le stesse dimostrazioni, con $\equiv$ al posto dell'uguaglianza β e un caso in più per la regola delle costanti.

::: theorem thm:cic-subject-reduction (Conservazione del tipo)
Se $\mathcal{E}; \Gamma \vdash t : C$ e $t \to t'$, allora $\mathcal{E}; \Gamma \vdash t' : C$.
:::

::: proof
Dimostriamo il risultato per la conversione senza η, dove l'iniettività di Π deriva dalla parte 1 del @thm:cic-confluence. Con η serve l'iniettività di Π, che la parte 2 dà solo per il sistema del @thm:cic-sn. Per induzione sulla derivazione, i casi in cui il passo avviene all'interno di una componente di $t$ si trattano come nel @thm:dept-subject-reduction. L'ipotesi induttiva tipizza di nuovo la componente, e la regola si applica con lo stesso tipo, o con un tipo convertibile con esso. Restano tre casi, con il passo alla radice.

Un passo β $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$ si tratta come nel @thm:dept-subject-reduction. La generazione dà $\Gamma, x : A' \vdash b : B'$ con $\Pi x{:}A'.B' \equiv \Pi x{:}A.B$, e $\Gamma \vdash a : A$ con $C \equiv B[x := a]$. L'iniettività di Π dà $A \equiv A'$ e $B \equiv B'$, e il lemma di sostituzione dà $b[x := a] : B'[x := a]$, che è convertibile con $C$.

Un passo δ $c \to_\delta d$ per una definizione $c : A := d$ di $\mathcal{E}$. La generazione dà $C \equiv A$. L'ambiente è ben formato, quindi $d : A$ nella parte di $\mathcal{E}$ che precede $c$, e quindi in $\mathcal{E}$ e in $\Gamma$ per indebolimento, e la conversione dà $d : C$.

Un passo ι $T.\mathrm{rec}\,\vec{p}\,M\,\vec{f}\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a}) \to_\iota f_j\,\vec{a}\,\vec{h}$. La generazione sulle applicazioni dà i tipi delle componenti e $C \equiv M\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a})$. Questo è il caso del @thm:indt-recursor-type, che mostra che il lato destro ha tipo $M\,\vec{e}\,(c_j\,\vec{p}\,\vec{a})$, dove $\vec{e}$ sono gli indici dati da $c_j$. Il tipo della premessa principale dà $T\,\vec{q}\,\vec{e} \equiv T\,\vec{p}\,\vec{\imath}$, e per la parte 1 del @thm:cic-confluence gli argomenti sono convertibili, quindi $\vec{q} \equiv \vec{p}$ e $\vec{e} \equiv \vec{\imath}$, e i due tipi sono convertibili.
:::

::: lean thm:cic-subject-reduction
:::

::: proposition prop:cic-unique-type (Unicità dei tipi)
Se $\mathcal{E}; \Gamma \vdash t : A$ e $\mathcal{E}; \Gamma \vdash t : B$, allora $A \equiv B$.
:::

::: proof
Per induzione su $t$, con la generazione. Un sort $\mathrm{Sort}\,u$ ha tipi convertibili con $\mathrm{Sort}\,(u+1)$, una variabile ha il suo tipo in $\Gamma$, e una costante ha il suo tipo in $\mathcal{E}$. Per $\Pi x{:}A_0.B_0$, entrambi i tipi sono convertibili con i sort $\mathrm{Sort}\,(\mathrm{imax}(u, v))$, dove $u$ e $v$ sono i livelli dei sort di $A_0$ e $B_0$. Per l'ipotesi induttiva questi sort sono convertibili, quindi i loro livelli sono uguali per la parte 1 del @thm:cic-confluence. Per $\lambda x{:}A_0.b$, entrambi i tipi sono convertibili con $\Pi x{:}A_0.B$ per tipi $B$ di $b$, e questi sono convertibili per l'ipotesi induttiva. Per $f\,a$, entrambi i tipi di $f$ sono convertibili con tipi Π, che sono convertibili tra loro per l'ipotesi induttiva. L'iniettività di Π dà codomini convertibili $B$ e $B'$, e quindi $B[x := a] \equiv B'[x := a]$.
:::

::: lean prop:cic-unique-type
:::

Il teorema successivo è quello difficile. La normalizzazione forte del calcolo delle costruzioni (@thm:dept-coc-sn) usa i candidati di riducibilità, come nel Capitolo 6. I ricursori in $\square$ definiscono tipi per ricorsione, quindi anche i candidati devono essere definiti per ricorsione. Werner lo ha fatto nella sua tesi, per il sistema seguente.

::: theorem thm:cic-sn (Normalizzazione forte, secondo Werner) {lean="none: the proof of strong normalization for the calculus with inductive types is long"}
Prendiamo il calcolo delle costruzioni della @def:dept-coc, con tipi induttivi in $*$ che soddisfano la @def:cic-inductive e i loro ricursori in $*$. Aggiungiamo ricursori in $\square$ per ogni tipo induttivo i cui costruttori non prendono argomenti di un tipo in $\square$. Con la conversione per β, ι ed η, ogni termine che ha un tipo è fortemente normalizzante per $\to$ [@werner1994].
:::

I ricursori in $\square$ corrispondono all'eliminazione grande. Il teorema non copre la gerarchia $\mathrm{Sort}\,u$ di questo capitolo, la teoria di Coq, né la teoria di Lean. Per Lean non vale, per la @prop:cic-abel-coquand. Le definizioni non aggiungono difficoltà: basta sostituire ogni costante con il suo valore, dall'ultima dichiarazione alla prima. Ogni passo δ scompare, ogni altro passo diventa almeno un passo, e i passi δ in successione sono finiti, poiché ogni definizione usa solo le costanti che la precedono.

::: theorem thm:cic-decidable (Decidibilità della verifica dei tipi)
Sia $\mathcal{E}$ un ambiente ben formato di un sistema in cui ogni termine tipato è fortemente normalizzante e i termini tipati sono confluenti, come nel @thm:cic-sn e nel @thm:cic-confluence. Allora, per un contesto $\Gamma$ e termini $t$ e $A$, si può decidere se $\mathcal{E}; \Gamma \vdash t : A$, e anche se una dichiarazione è ammissibile in $\mathcal{E}$.
:::

::: proof
La dimostrazione della parte 3 del @thm:dept-decidable si estende. Inferisci un tipo di $t$ con le regole lette dal basso verso l'alto. Un sort, una variabile o una costante ha il proprio tipo. Per Π, inferisci i sort delle due componenti e prendi $\mathrm{imax}$. Per λ, inferisci il tipo del corpo. Per $f\,a$, riduci il tipo di $f$ a un tipo $\Pi x{:}A'.B$, inferisci il tipo di $a$, verifica che sia convertibile con $A'$ e restituisci $B[x := a]$. Ogni passo è un caso di generazione, quindi il tipo trovato esiste quando $t$ ha un tipo, e per la @prop:cic-unique-type è l'unico a meno di conversione. L'algoritmo riduce solo tipi di termini tipati, che sono tipati, quindi ogni riduzione termina. Il test di conversione tra due termini tipati riduce entrambi a forme normali e li confronta a meno di η e dei nomi delle variabili legate; per la confluenza questo decide $\equiv$. Quindi $\mathcal{E}; \Gamma \vdash t : A$ vale esattamente quando $A$ ha un sort e il tipo trovato è convertibile con $A$.

Per una dichiarazione, le condizioni 1, 2 e 5 della @def:cic-inductive sono verifiche di tipo e confronti di livelli. Le condizioni 3 e 4 sono controlli sulla sintassi dei costruttori, che il programma del Capitolo 8 esegue.
:::

::: lean thm:cic-decidable
:::

Il kernel della sezione successiva non riduce a forme normali complete. Porta i due termini in forma normale debole di testa e ne confronta le parti: è più veloce e dà le stesse risposte sui termini tipati. La sua gerarchia di sort esce dal @thm:cic-sn, quindi, come nell'@rem:dept-sn-hypothesis, la terminazione poggia su un'ipotesi di normalizzazione forte.
