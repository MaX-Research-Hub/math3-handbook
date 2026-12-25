---
title: Soluzioni
source: content/F7-type-theory/06-girard-normalization/solutions.md
source_hash: "0f2280f9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:girsn-candidates
1. $(\lambda x.x)\,y$ sta in $\mathrm{N}_0$: le sue riduzioni terminano in $(\lambda x.x)\,y$ oppure in $y$. $(\lambda x.x)\,(\lambda y.y)$ non ci sta, poiché si riduce all'astrazione $\lambda y.y$.
2. Il termine $x\,y$ è neutro e normale, quindi non ha ridotti, e CR3 lo mette in ogni candidato.
3. CR2 non vale: $(\lambda x.x)\,(\lambda y.y)$ è neutro e sta in SN, ma il suo ridotto $\lambda y.y$ non è neutro.
:::

::: answer chk:girsn-interpretation
1. No. L'insieme è $\mathrm{SN} \to \mathrm{SN}$, e $\lambda x.x\,x \in \mathrm{SN}$, ma $(\lambda x.x\,x)\,(\lambda x.x\,x)$ è $\Omega$, che non sta in SN.
2. $[\![\forall Y.X]\!]\rho[X \mapsto R] = \bigcap_{S \in \mathcal{C}} R = R$, poiché $Y$ non è libera in $X$. Quindi $[\![\forall X.\forall Y.X]\!]\rho = \bigcap_{R \in \mathcal{C}} R = \mathrm{N}_0$ per la @prop:girsn-forall.
3. Per la parte 1 della @prop:girsn-substitution: due valutazioni coincidono sull'insieme vuoto $\operatorname{FTV}(A)$.
:::

## Esercizi

::: solution exr:girsn-sets
1. Non è un candidato. CR3 non vale per $(\lambda x.x)\,y$, che è neutro e ha l'unico ridotto $y$ nell'insieme, come mostra `ExampleUniverse`.
2. Non è un candidato. CR2 non vale per $(\lambda x.x)\,(\lambda y.y)$, con il ridotto $\lambda y.y$.
3. È un candidato. CR1 vale per definizione, e CR2 vale perché un termine e il suo ridotto hanno la stessa forma normale. Per CR3, sia $M$ neutro con tutti i suoi ridotti nell'insieme. Allora $M \in \mathrm{SN}$. Se $M$ è normale, la sua forma normale è $M$, che è neutro. Altrimenti la sua forma normale è quella di un ridotto, che non è $\lambda x.\lambda y.y$.
4. Non è un candidato. CR3 non vale per $(\lambda z.z)^4\,x$, l'applicazione di quattro copie di $\lambda z.z$ una dopo l'altra a $x$, scritta $(\lambda z.z)\,((\lambda z.z)\,(\cdots\,x))$. È neutro con $\nu = 4$, e ciascuno dei suoi ridotti ne ha tre copie, con $\nu = 3$.
:::

::: solution exr:girsn-universe
L'universo di $(\lambda x.x\,x)\,(\lambda y.y)$ è questo termine, $(\lambda y.y)\,(\lambda y.y)$ e $\lambda y.y$, e nessuno di essi sta in $\mathrm{N}_0$: l'astrazione non è neutra, e le due applicazioni vi si riducono. L'universo di $(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$ è questo termine, $(\lambda x.\lambda y.y)\,w$ e $\lambda y.y$, e nessuno di essi sta in $\mathrm{N}_0$ per lo stesso motivo. Nell'universo di $x\,((\lambda y.y)\,z)$ entrambi i termini, quello dato e $x\,z$, stanno in $\mathrm{N}_0$: sono neutri e ogni ridotto ha la variabile di testa $x$.
:::

::: solution exr:girsn-arrow-example
Sia $N \in \mathrm{N}_0$. Il termine $(\lambda x.x\,x)\,N$ è neutro, quindi per CR3 per $\mathrm{N}_0$ basta che i suoi ridotti stiano in $\mathrm{N}_0$, e procediamo per induzione su $\nu(N)$. I ridotti sono $(\lambda x.x\,x)\,N'$ con $N \to_\beta N'$, che sta in $\mathrm{N}_0$ per l'ipotesi induttiva, e $N\,N$. Il termine $N\,N$ sta in SN: una riduzione di $N\,N$ non crea mai un redex alla radice, poiché $N$ non si riduce mai a un'astrazione, quindi è formato da riduzioni delle due copie di $N$. Per lo stesso motivo non termina mai in un'astrazione. Quindi $N\,N \in \mathrm{N}_0$. Per la seconda parte, $\lambda x.x\,x \in \mathrm{SN}$ e $(\lambda x.x\,x)\,(\lambda x.x\,x) = \Omega \notin \mathrm{SN}$.
:::

::: solution exr:girsn-church-steps
Sia $z : B$ e $M = (\Lambda X.\lambda x{:}X.x)\,[B]\,((\Lambda Y.\lambda y{:}Y.y)\,[B]\,z)$, di tipo $B$. La riduzione contrae prima il redex $\beta\forall$, poi il secondo, e poi il redex $\beta$ $(\lambda x{:}B.x)\,((\lambda y{:}B.y)\,z)$, che dà $(\lambda y{:}B.y)\,z$. Le cancellazioni dei quattro termini sono $(\lambda x.x)\,((\lambda y.y)\,z)$, la stessa altre due volte, e $(\lambda y.y)\,z$: un passo. I due passi $\beta\forall$ abbassano $\Lambda$ da $2$ a $1$ e a $0$, e il passo $\beta$ la lascia a $0$.
:::

::: solution exr:girsn-k
Siano $R$ e $S$ candidati. Per $N \in R$ il termine $\lambda y.N$ sta in $S \to R$ per il @lem:girsn-abstraction, poiché $N[y := P] = N \in R$ per ogni $P \in S$, con $y$ non libera in $N$ dopo una rinominazione. Quindi $x[x := N] = N$ dà, ancora per il lemma, $\lambda x.\lambda y.x \in R \to (S \to R)$. Questo vale per tutti gli $R$ e $S$, quindi il termine sta in entrambe le intersezioni. Per $\lambda x.\lambda y.y$, prendi $R = \mathrm{N}_0$, $S = \mathrm{SN}$, $N = x \in \mathrm{N}_0$ e $P = \lambda z.z \in \mathrm{SN}$. Il termine $(\lambda x.\lambda y.y)\,x\,(\lambda z.z)$ si riduce all'astrazione $\lambda z.z$, quindi non sta in $\mathrm{N}_0$.
:::

::: solution exr:girsn-neutral
I termini neutri sono $x$, $x\,(\lambda y.y)$, $(\lambda x.\lambda y.y)\,z$ e $(\lambda x.x\,x)\,y$: una variabile e tre applicazioni. I termini $\lambda x.x$ e $\lambda x.(\lambda y.y)\,x$ sono astrazioni. La riduzione vuota di un termine termina nel termine stesso, quindi nessuna astrazione sta in $\mathrm{N}_0$. I termini $x$ e $x\,(\lambda y.y)$ sono normali e non sono astrazioni, quindi stanno in $\mathrm{N}_0$. Il termine $(\lambda x.x\,x)\,y$ ha l'unico ridotto $y\,y$, che è normale, quindi sta in $\mathrm{N}_0$. Il termine $(\lambda x.\lambda y.y)\,z$ è neutro, ma si riduce all'astrazione $\lambda y.y$, quindi non sta in $\mathrm{N}_0$.
:::

::: solution exr:girsn-cr-graph
Scrivi $I$ per $\lambda z.z$ e per $\lambda u.u$, che differiscono solo per il nome della variabile legata, quindi $M = (\lambda x.x\,y)\,(I\,(I\,w))$. Il grafo ha sei termini. Il termine $M$ ha due ridotti: $I\,(I\,w)\,y$, dal redex esterno, e $(\lambda x.x\,y)\,(I\,w)$, da uno qualsiasi dei due redex di $I\,(I\,w)$. Entrambi i redex di $I\,(I\,w)\,y$ danno $I\,w\,y$. Il termine $(\lambda x.x\,y)\,(I\,w)$ ha i ridotti $I\,w\,y$ e $(\lambda x.x\,y)\,w$. Ciascuno tra $I\,w\,y$ e $(\lambda x.x\,y)\,w$ ha l'unico ridotto $w\,y$, che è normale. Quindi $\nu(w\,y) = 0$, i due termini sopra di esso hanno $\nu = 1$, i due ridotti di $M$ hanno $\nu = 2$ e $\nu(M) = 3$. Tutti e sei i termini sono applicazioni, quindi sono neutri. Sia $R$ un candidato. CR3 mette $w\,y$ in $R$, poiché non ha ridotti. Allora $I\,w\,y$ e $(\lambda x.x\,y)\,w$ hanno tutti i loro ridotti in $R$, quindi CR3 mette in $R$ anche questi. Poi CR3 mette in $R$ i due ridotti di $M$ e infine $M$. L'ordine è quello di $\nu$ crescente.
:::

::: solution exr:girsn-tait-agree
Per induzione su $A$. Per un atomo, $[\![X]\!]\rho = \mathrm{SN} = \mathrm{Red}_X$. Per $A \to B$, entrambi i membri sono l'insieme degli $M$ tali che $M N$ sta nell'insieme di $B$ per ogni $N$ nell'insieme di $A$. Per l'ipotesi induttiva i due insiemi di $A$ sono uguali, e così quelli di $B$. Allora la @prop:girsn-arrow è il caso $A \to B$ della @prop:stlc-reducible-sn, il @lem:girsn-abstraction è il @lem:stlc-abstraction, e il @thm:girsn-adequacy senza i casi di $\forall$ e per questa $\rho$ è il @thm:stlc-tait.
:::

::: solution exr:girsn-reach
1. CR1 vale per definizione. Per CR2, una riduzione di un ridotto $M'$ di $M$, con il passo $M \to_\beta M'$ davanti, è una riduzione di $M$. Per CR3, sia $M$ neutro con tutti i suoi ridotti in $R_E$. Allora $M \in \mathrm{SN}$. La riduzione vuota termina in $M$, che non è un'astrazione e quindi non sta in $E$, e ogni altra riduzione di $M$ prosegue da un ridotto, quindi non termina in $E$.
2. Per $E$ l'insieme di tutte le astrazioni questa è la definizione di $\mathrm{N}_0$. Per $E$ vuoto la condizione vale per ogni termine.
3. $E = \{\lambda a.a\}$ ed $E' = \{\lambda a.\lambda b.b\}$. Il termine $\lambda a.\lambda b.b$ sta in $R_E$ e non in $R_{E'}$, e $\lambda a.a$ sta in $R_{E'}$ e non in $R_E$.
:::

::: solution exr:girsn-nu
Sia $I = \lambda y.y$ e $M = (\lambda x.x\,x)\,(I\,z)$. La riduzione $M \to (I\,z)\,(I\,z) \to z\,(I\,z) \to z\,z$ ha tre passi. Nessuna riduzione è più lunga: l'altro primo passo dà $(\lambda x.x\,x)\,z$, poi $z\,z$, e da $(I\,z)\,(I\,z)$ ogni passo elimina uno dei due redex. Quindi $\nu(M) = 3$, e `girsn -nu` dà $\nu = 3$ con $6$ termini. Per $\overline{2}\,\overline{0} = (\lambda f.\lambda x.f\,(f\,x))\,(\lambda f.\lambda x.x)$ una riduzione di lunghezza massima è
$$ \overline{2}\,\overline{0} \to \lambda x.\overline{0}\,(\overline{0}\,x) \to \lambda x.\overline{0}\,(\lambda x'.x') \to \lambda x.\lambda x'.x', $$
con tre passi. L'ordine normale contrae prima il redex esterno $\overline{0}\,(\cdots)$, che scarta il redex interno, e richiede due passi. `girsn -nu` dà $\nu = 3$ con $4$ termini.
:::

::: solution exr:girsn-ack-steps
`girsn -ack 3,4` dà $A(3, 4) = 125$ in $15765$ passi e `girsn -ack 4,0` dà $A(4, 0) = 13$ in $195$ passi. Lungo la riga $m = 3$ il rapporto tra passi e valore è circa $7.4$, $14.7$, $30.4$, $62.2$ e $126.1$. Quindi cresce circa alla stessa velocità del valore e i passi crescono circa come il quadrato del valore. $A(4, 1) = A(3, 13) = 2^{16} - 3 = 65533$, quindi con questo andamento il calcolo richiede più di $10^9$ passi su termini con più di $10^5$ simboli, poiché il numerale di $65533$ da solo ne ha più di $1.3 \cdot 10^5$.
:::

::: solution exr:girsn-ack-stlc
In $G = \lambda f.\lambda n.n\,f\,(f\,\overline{1})$ con $f : N_A \to N_A$, il termine $n$ è applicato a $f$ e a $f\,\overline{1} : N_A$, quindi $n : (N_A \to N_A) \to N_A \to N_A = N_{N_A}$, e $G : (N_A \to N_A) \to N_{N_A} \to N_A$. Per il tipo $B \to B$ con $B = N_A \to N_A$ servirebbe $N_{N_A} = N_A$. Il tipo $N_{N_A}$ contiene $N_A$ come parte propria, quindi i due tipi differiscono. In $\mathrm{ack}$ due istanze usano l'impredicatività. In $m\,[\mathrm{Nat} \to \mathrm{Nat}]$ e in $n\,[\mathrm{Nat}]$ il quantificatore di $\mathrm{Nat} = \forall X.(X \to X) \to X \to X$ è istanziato con un tipo che contiene $\mathrm{Nat}$. L'istanza $n\,[\mathrm{Nat}]$ è quella che impedisce il tipo semplice cercato sopra, poiché rende il tipo di $n$ uguale al tipo del risultato.
:::

::: solution exr:girsn-lean-cr2
All'interno dello namespace `Girsn` della @sec:girsn-lean:

```lean
variable (App : T → T → T)

def Arrow (R S : T → Prop) : T → Prop :=
  fun m => ∀ n, R n → S (App m n)

theorem arrow_cr2 (hApp : ∀ m m' n, Step m m' → Step (App m n) (App m' n))
    (R S : T → Prop) (hS : Candidate Step Neutral S) :
    ∀ m m', Arrow App R S m → Step m m' → Arrow App R S m' :=
  fun m m' h hs n hn => hS.cr2 _ _ (h n hn) (hApp m m' n hs)
```

La dimostrazione è il caso CR2 della @prop:girsn-arrow: per `n` in `R`, `App m n` sta in `S`, e passa a `App m' n`. Lean 4.36.0 accetta il file, e `#print axioms Girsn.arrow_cr2` non riporta nessun assioma. CR1 richiede una variabile in `R`, e CR3 un'induzione su $\nu$, che usa i ridotti di `App m n` e quindi una struttura maggiore su `T`.
:::

::: solution exr:girsn-closed
1. CR1 vale per definizione. Un ridotto di un termine chiuso è chiuso, poiché la riduzione non aggiunge variabili libere, e un ridotto di un termine in SN sta in SN, quindi CR2 vale. La variabile $x$ è neutra e non ha ridotti, quindi tutti i suoi ridotti stanno in $S_c$, ma $x$ non è chiuso. Quindi CR3 non vale per $x$.
2. CR1 e CR2 valgono per l'insieme vuoto, poiché sono enunciati sui suoi elementi. CR3 non vale per $x$, come nella parte 1. La condizione di $\emptyset \to \mathrm{SN}$ chiede qualcosa a ogni $N \in \emptyset$, quindi ogni termine sta in $\emptyset \to \mathrm{SN}$, tra cui $\Omega$, che non sta in SN.
3. La dimostrazione di CR1 nella @prop:girsn-arrow mette una variabile $x$ in $R$ per ottenere $M\,x \in S$. La dimostrazione del @thm:girsn-girard mette la variabile $x_i$ in $[\![A_i]\!]\rho$ per applicare il @thm:girsn-adequacy con $N_i = x_i$. Entrambi i passi usano CR3, tramite l'osservazione dopo la @def:girsn-candidate.
:::

::: solution exr:girsn-adequacy-trace
Sia $\Gamma = f : X \to X, x : X$. La derivazione ha sette giudizi distinti: $\Gamma \vdash f : X \to X$, usato due volte, e $\Gamma \vdash x : X$ per var, $\Gamma \vdash f\,x : X$ e $\Gamma \vdash f\,(f\,x) : X$ per ${\to}\mathrm{E}$, $f : X \to X \vdash \lambda x.f\,(f\,x) : X \to X$ e $\vdash \lambda f.\lambda x.f\,(f\,x) : (X \to X) \to X \to X$ per ${\to}\mathrm{I}$, e $\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$ per ${\forall}\mathrm{I}$, poiché il contesto è vuoto. Sia $R$ un candidato e sia $\rho X = R$. Prendi $F \in R \to R$ e $N \in R$, con $x$ non libera in $F$. I tre casi var danno $F$, $N$ e di nuovo $F$. Il primo caso ${\to}\mathrm{E}$ dà $F\,N \in R$, e il secondo dà $F\,(F\,N) \in R$. Questo vale per ogni $N \in R$, quindi il primo caso ${\to}\mathrm{I}$ dà $\lambda x.F\,(F\,x) \in R \to R$ per il @lem:girsn-abstraction. Questo vale per ogni $F \in R \to R$, quindi il secondo caso ${\to}\mathrm{I}$ dà $\lambda f.\lambda x.f\,(f\,x) \in (R \to R) \to R \to R$ ancora per il lemma. Il caso ${\forall}\mathrm{I}$ prende tutti i candidati $R$, e mette il termine in $\bigcap_{R \in \mathcal{C}} (R \to R) \to R \to R = [\![\mathrm{Nat}]\!]\rho$, l'insieme alla radice della @fig:girsn-interpretation.
:::

::: solution exr:girsn-predicative
Sia $d(A)$ il numero di simboli $\forall$ in $A$. Se $C$ non ha $\forall$, allora $d(A[X := C]) = d(A) < d(\forall X.A)$, quindi la ricorsione su $d(A)$, e al suo interno su $A$, è ben fondata. Ciascun insieme $\mathrm{Red}_A$ è un candidato, per induzione nello stesso ordine. SN è un candidato (@prop:girsn-sn-candidate), la freccia per la @prop:girsn-arrow, e l'intersezione per la parte 1 della @prop:girsn-forall, poiché la famiglia è non vuota (prendi $C = X$). Sia $\theta$ una sostituzione che assegna a ogni variabile di tipo un tipo senza $\forall$. Dimostriamo per induzione sulla derivazione di $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ nel Sistema F$_0$: per ogni $\theta$ e tutti i $N_i \in \mathrm{Red}_{A_i\theta}$, $|M|[\vec{x} := \vec{N}] \in \mathrm{Red}_{B\theta}$. I casi di una variabile, ${\to}\mathrm{I}$ (con il @lem:girsn-abstraction) e ${\to}\mathrm{E}$ sono come nel @thm:girsn-adequacy. Per un tipo $\forall X.A$, rinominiamo $X$ in modo che non compaia in nessun tipo $\theta Y$ con $Y \ne X$, e sia $\theta_X$ la $\theta$ con $X$ fissata; allora $(\forall X.A)\theta = \forall X.A\theta_X$. Nel caso ${\forall}\mathrm{I}$, $B = \forall X.A$ con $X$ non libera in nessun $A_i$. Per ogni $C$ senza $\forall$, l'ipotesi con $\theta[X \mapsto C]$, che non cambia $A_i\theta$, dà il termine in $\mathrm{Red}_{(A\theta_X)[X := C]}$, quindi esso sta nell'intersezione $\mathrm{Red}_{\forall X.A\theta_X}$. Nel caso ${\forall}\mathrm{E}$, $B = A[X := C]$ con $C$ privo di $\forall$, e l'ipotesi mette il termine in $\mathrm{Red}_{\forall X.A\theta_X} \subseteq \mathrm{Red}_{(A\theta_X)[X := C\theta]} = \mathrm{Red}_{B\theta}$, poiché $C\theta$ non ha $\forall$. Prendi $\theta$ l'identità e $N_i = x_i$, che sta in ogni candidato per CR3. Allora $|M| \in \mathrm{Red}_B \subseteq \mathrm{SN}$, e il @lem:girsn-erasure dà $M \in \mathrm{SN}$. L'intersezione nella riga per $\forall$ percorre una famiglia indicizzata dai tipi senza $\forall$, ciascuno dei cui insiemi è definito prima dell'insieme di $\forall X.A$, e non su tutti i candidati. Quindi ogni $\mathrm{Red}_A$ è definito come nel metodo di Tait, a partire da insiemi che lo precedono.
:::

::: solution exr:girsn-monotone
1. Per induzione su $A$, per tutte le coppie $\rho$, $\rho'$ dell'enunciato insieme. Se $A = X$, l'occorrenza è positiva e $\rho X \subseteq \rho' X$. Se $A = Y \ne X$, entrambi i membri sono $\rho Y$. Sia $A = B \to C$ senza occorrenze libere negative di $X$. Allora $B$ non ne ha di positive e $C$ non ne ha di negative, quindi l'ipotesi induttiva dà $[\![B]\!]\rho' \subseteq [\![B]\!]\rho$ e $[\![C]\!]\rho \subseteq [\![C]\!]\rho'$. Sia $M \in [\![B \to C]\!]\rho$ e $N \in [\![B]\!]\rho'$. Allora $N \in [\![B]\!]\rho$, quindi $M\,N \in [\![C]\!]\rho \subseteq [\![C]\!]\rho'$. Quindi $M \in [\![B \to C]\!]\rho'$. Sia $A = \forall Y.B$, con $Y$ rinominata in modo da differire da $X$. Per ogni candidato $R$, le valutazioni $\rho[Y \mapsto R]$ e $\rho'[Y \mapsto R]$ coincidono tranne in $X$, e l'ipotesi induttiva dà $[\![B]\!]\rho[Y \mapsto R] \subseteq [\![B]\!]\rho'[Y \mapsto R]$. Le intersezioni su $R$ mantengono l'inclusione. Il caso senza occorrenza positiva è identico, con le inclusioni invertite; lì $A = X$ non può comparire, poiché $X$ è positiva in $X$.
2. In $(X \to Y) \to Y$, l'occorrenza di $X$ è negativa in $X \to Y$, quindi è positiva nel tipo intero. Resta positiva sotto $\forall Y$, e la parte 1 si applica.
3. Il termine $\lambda x.x\,x$ sta in $\mathrm{N}_0 \to \mathrm{N}_0$ e non in $\mathrm{SN} \to \mathrm{SN}$, per l'@exr:girsn-arrow-example. Il termine $\lambda x.\lambda y.y$ sta in $\mathrm{SN} \to \mathrm{SN}$: per $N \in \mathrm{SN}$, una riduzione di $(\lambda x.\lambda y.y)\,N$ riduce $N$ per alcuni passi e poi può contrarre il redex di testa, il che dà il termine in forma normale $\lambda y.y$, quindi è finita. Non sta in $\mathrm{N}_0 \to \mathrm{N}_0$, poiché $x \in \mathrm{N}_0$ e $(\lambda x.\lambda y.y)\,x$ si riduce all'astrazione $\lambda y.y$. Qui $X$ compare in $X \to X$ con entrambi i segni.
:::

::: solution exr:girsn-gallier1990
SN contiene ogni $x\,N_1 \cdots N_k$ con $N_i \in \mathrm{SN}$, poiché le sue riduzioni sono riduzioni degli $N_i$. Per la terza condizione, una riduzione di $(\lambda x.P)\,N\,\vec{N}$ o contrae il redex di testa in qualche punto e prosegue da un ridotto di $P[x := N]\,\vec{N}$, oppure riduce solo $P$, $N$ e gli $N_i$, e ciascuno di questi sta in SN. Quindi una riduzione infinita è impossibile. Per la freccia $S \to T$ degli insiemi saturi: una variabile $x$ sta in $S$, quindi $M \in S \to T$ dà $M\,x \in T \subseteq \mathrm{SN}$ e $M \in \mathrm{SN}$. Il termine $x\,\vec{N}$ applicato a $P \in S \subseteq \mathrm{SN}$ dà $x\,\vec{N}\,P \in T$. Se $P[x := N]\,\vec{N} \in S \to T$, allora per $Q \in S$ il termine $P[x := N]\,\vec{N}\,Q$ sta in $T$, quindi $(\lambda x.P)\,N\,\vec{N}\,Q \in T$. Ciascuna condizione passa alle intersezioni non vuote. Per il @lem:girsn-abstraction, se $P[x := N] \in T$ per tutti i $N \in S$, allora $(\lambda x.P)\,N \in T$ per la terza condizione con $k = 0$, poiché $N \in \mathrm{SN}$. Con questi tre fatti al posto della @prop:girsn-arrow, della @prop:girsn-forall e del @lem:girsn-abstraction, e con $\mathcal{C}$ sostituito dall'insieme degli insiemi saturi, il @thm:girsn-adequacy e il @thm:girsn-girard valgono senza cambiamenti. Ogni candidato $R$ è saturo. Un termine $x\,\vec{N}$ è neutro, e i suoi ridotti hanno la stessa forma, quindi sta in $R$ per CR3 e per un'induzione su $\sum \nu(N_i)$. Per $(\lambda x.P)\,N\,\vec{N}$ con $P[x := N]\,\vec{N} \in R$ e $N \in \mathrm{SN}$, usa CR3 e un'induzione su $\nu(P[x := N]\,\vec{N}) + \nu(N)$. Il passo di testa dà un termine di $R$, e ogni altro passo dà un termine della stessa forma il cui ridotto di testa sta in $R$ per CR2 e ha una misura minore. Il viceversa non vale: l'insieme saturo minimo che contiene $\lambda a.(\lambda b.b)\,a$ non contiene il suo ridotto $\lambda a.a$, quindi non è un candidato.
:::
