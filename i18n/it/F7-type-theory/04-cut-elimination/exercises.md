---
title: Esercizi
source: content/F7-type-theory/04-cut-elimination/exercises.md
source_hash: "b28b8102"
translator: agent
reviewed_by: ""
---

::: exercise exr:cutel-swap {level=1}
Trova a mano una derivazione in LJ di $(p \vee q) \wedge r \Rightarrow r \wedge (q \vee p)$. Quali regole possono essere l'ultima regola di una derivazione di questo sequente? Controlla la tua derivazione con `seq -prove`.
:::

::: exercise exr:cutel-last-rule {level=1}
Per ogni sequente, elenca le regole di LJ che hanno una conclusione di questa forma, con la formula principale di ciascuna, e indica quali di esse possono terminare una derivazione del sequente.

1. $p \wedge q \Rightarrow p \vee q$
2. $p \to q, p \Rightarrow q$
3. $\bot \Rightarrow p \wedge q$
:::

::: exercise exr:cutel-cut-formula {level=1}
Il comando `seq -cut "(λx:p → p.x) (λy:p.y)"` stampa una derivazione con un taglio. Senza eseguirlo, di' qual è la formula di taglio e perché, sulla base della dimostrazione del @thm:cutel-translation. Quale passo di riduzione del Capitolo 2 corrisponde all'eliminazione di questo taglio?
:::

::: exercise exr:cutel-translate {level=2}
Traduci il termine $\lambda x{:}q \to r.\lambda y{:}p \wedge q.x\,(\operatorname{snd} y)$ in una derivazione in LJ seguendo la dimostrazione del @thm:cutel-translation. Quanti tagli ha? Poi ricava di nuovo il termine dalla tua derivazione. Controlla entrambi con `seq -cut`.
:::

::: exercise exr:cutel-eliminate-hand {level=2}
Il termine $\lambda x{:}p.\operatorname{fst}\langle x, x \rangle$ si traduce in una derivazione con un taglio, su $p \wedge p$, tra una derivazione di $p \Rightarrow p \wedge p$ mediante $\mathrm{R}{\wedge}$ su due assiomi e una derivazione di $p, p \wedge p \Rightarrow p$ mediante $\mathrm{L}{\wedge}$ sull'assioma $p, p, p \Rightarrow p$. Elimina il taglio a mano con i casi della dimostrazione del @lem:cutel-cut. Nomina il caso di ogni passo, conta i passi e scrivi il risultato. Confronta con `seq -cut "λx:p.fst ⟨x, x⟩"`.
:::

::: exercise exr:cutel-not-invertible {level=2}
1. Dimostra che la premessa sinistra di $\mathrm{L}{\to}{\to}$ in G4ip può non essere derivabile anche se lo è la conclusione: trova un sequente $\Gamma, (A \to B) \to E \Rightarrow C$ derivabile in G4ip la cui premessa sinistra $\Gamma, B \to E \Rightarrow A \to B$ non è derivabile. Usa `seq -prove` su entrambi.
2. Perché l'@alg:cutel-g4ip trova comunque una derivazione del tuo sequente?
:::

::: exercise exr:cutel-interpolant {level=2}
Trova interpolanti a mano e controllali con `seq -interpolate`.

1. $p \wedge (p \to q) \mid q \to r \wedge s \Rightarrow r$.
2. $p \wedge q \mid \; \Rightarrow q \vee r$.
3. Dimostra che $p \Rightarrow q \to q$ ha un interpolante e che ogni suo interpolante non ha atomi. Trovane uno.
:::

::: exercise exr:cutel-de-morgan {level=2 compute=true}
Usa `seq -prove` sulle quattro leggi di De Morgan $\neg(p \vee q) \to \neg p \wedge \neg q$, $\neg p \wedge \neg q \to \neg(p \vee q)$, $\neg p \vee \neg q \to \neg(p \wedge q)$ e $\neg(p \wedge q) \to \neg p \vee \neg q$. Quali deriva? Per quella che fallisce, leggi il ramo fallito e usalo per spiegare perché la legge non ha una dimostrazione intuizionistica. Poi deriva la stessa legge in LK con `seq -lk`.
:::

::: exercise exr:cutel-growth-g4ip {level=2 compute=true}
L'ultima colonna della tabella della @sec:cutel-hauptsatz dà le dimensioni $g_n$ delle derivazioni che G4ip trova per $\Gamma_n \Rightarrow q_n$. Esegui `seq -growth 12`, trova una forma chiusa per $g_n$ con $n \geq 1$ e verificala su tutti i valori. Confronta la sua crescita con il $10 \cdot 2^n - 9$ della @prop:cutel-growth.
:::

::: exercise exr:cutel-lean-term {level=2 lean=true}
In Lean con Mathlib, dimostra $\neg\neg(\neg\neg A \to A)$ (formula 16 delle venti) con `itauto` e stampa i suoi assiomi. Poi scrivi a mano un termine di prova e controllalo con `#print axioms`. Esegui `itauto` sulla formula 20, $((A \to B) \to B) \to (B \to A) \to A$, e di' perché fallisce.
:::

::: lean exr:cutel-lean-term
:::

::: exercise exr:cutel-lk-tautology {level=2}
1. Deriva $(p \to q) \vee (q \to p)$ in LK a mano, con l'@alg:cutel-lk. Controlla con `seq -lk`.
2. Dimostra che LJ non lo deriva, con `seq -prove` e la @prop:cutel-disjunction.
:::

::: exercise exr:cutel-admissible-proof {level=3}
1. Dimostra le parti da 2 a 5 della @prop:cutel-inversion.
2. Nella dimostrazione del @thm:cutel-admissible, il caso di un'ultima regola che non agisce su una copia di $A$ è stato trattato in una sola frase. Scrivilo per $\mathrm{L}{\to}$ che agisce su una formula di $\Gamma$, e per $\mathrm{R}{\to}$.
3. Indebolimento e contrazione di una formula sul lato destro non hanno senso in LJ. Perché?
:::

::: exercise exr:cutel-hauptsatz-cases {level=3}
Nella dimostrazione del @lem:cutel-cut, scrivi per esteso questi casi e per ogni nuovo taglio verifica che la coppia $(|D|, h(d_1) + h(d_2))$ decresca.

1. Caso 1, con $d_1$ che termina con $\mathrm{L}{\to}$.
2. Caso 2, con $d_2$ che termina con $\mathrm{L}{\to}$ su una formula di $\Gamma$.
3. Caso 3, con $D = A \vee B$.
:::

::: exercise exr:cutel-interpolation-proof {level=3}
1. Nella dimostrazione del @thm:cutel-interpolation, verifica la condizione sugli atomi di $I$ nei casi di $\mathrm{L}{\vee}$ e di $\mathrm{L}{\to}$ nella parte 2.
2. Nel caso di $\mathrm{L}{\to}$ su $A \to B$ nella parte 1, la dimostrazione divide la premessa sinistra al contrario. Che cosa succede se si mantiene la stessa divisione?
3. Usa il teorema per dimostrare: se $A \Rightarrow B$ è derivabile in LJ e $A$ e $B$ non hanno atomi in comune, allora $A \Rightarrow \bot$ oppure $\Rightarrow B$ è derivabile.
:::

::: exercise exr:cutel-g4ip-terminates {level=3}
1. Assegna a $\wedge$ il peso $w(A \wedge B) = w(A) + w(B) + 1$. Quale regola di G4ip ha allora una premessa che non è più leggera della conclusione?
2. Dimostra che la somma dei pesi di un sequente può aumentare con $\mathrm{L}{\vee}{\to}$. Perché la dimostrazione del @thm:cutel-g4ip-terminates usa i multinsiemi e non le somme?
3. Dimostra che la regola $\mathrm{L}{\to}$ di LJ non rende il peso minore, con il sequente della @fig:cutel-loop.
:::

::: exercise exr:cutel-gentzen1935 {level=4 source=gentzen1935}
L'LJ di Gentzen ha la contrazione come regola. Gentzen non dimostrò direttamente l'ammissibilità del taglio, ma quella di una regola che chiamò *mix*. Da $\Gamma \Rightarrow D$ e $\Delta \Rightarrow C$, dove $D$ compare in $\Delta$, il mix dà $\Gamma, \Delta^* \Rightarrow C$, dove $\Delta^*$ è $\Delta$ con ogni copia di $D$ rimossa.

1. In un calcolo con la contrazione come regola, supponiamo che la premessa destra di un taglio termini con una contrazione di due copie di $D$. Porta il taglio sopra la contrazione e mostra che la misura del @lem:cutel-cut non decresce.
2. Mostra che il mix non ha questo problema: un mix la cui premessa destra termina con una contrazione di $D$ diventa un mix con una premessa destra minore.
3. Mostra che taglio e mix si derivano a vicenda in presenza di indebolimento e contrazione.
4. Il nostro LJ non ha la regola di contrazione. Quale risultato della @sec:cutel-structural prende il posto del mix nella nostra dimostrazione?
:::

::: exercise exr:cutel-dyckhoff1992 {level=4 source=dyckhoff1992}
La regola $\mathrm{L}{\to}$ di LJ entra in ciclo perché la sua premessa sinistra mantiene $A \to B$. Sia LJ$^-$ il calcolo LJ con $\mathrm{L}{\to}$ sostituita da
$$ \dfrac{\Gamma \Rightarrow A \qquad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}. $$

1. Dimostra che ogni ricerca in LJ$^-$ termina.
2. Dimostra che LJ$^-$ non deriva $\Rightarrow \neg\neg(p \vee \neg p)$, che LJ deriva.
3. Deriva $\Rightarrow \neg\neg(p \vee \neg p)$ in G4ip a mano e confronta con `seq -prove`. Quale regola di G4ip espande il lavoro che in LJ è fatto dal secondo uso di $\neg(p \vee \neg p)$?
:::
