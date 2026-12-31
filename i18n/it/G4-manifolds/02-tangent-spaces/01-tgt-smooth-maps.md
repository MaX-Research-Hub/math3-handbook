---
title: Applicazioni lisce
source: content/G4-manifolds/02-tangent-spaces/01-tgt-smooth-maps.md
source_hash: "c85edc78"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha dato a una varietà le carte, così possiamo farci sopra dell'analisi. Il primo uso è stabilire quando una funzione su una varietà è liscia e quando un'applicazione tra due varietà è liscia. La regola è la stessa in tutti e due i casi: si guarda l'applicazione attraverso le carte e si chiede se il risultato è liscio nel senso di N2.

## Applicazioni lisce in carte

Sia $M$ una varietà liscia di dimensione $m$ e $N$ una varietà liscia di dimensione $n$. Un'applicazione $F \colon M \to N$ è un applicazione tra insiemi di punti, senza alcuna formula. Una coppia di carte $(U, \varphi)$ di $M$ e $(V, \psi)$ di $N$ la trasforma in un'applicazione tra insiemi aperti di $\mathbb{R}^m$ e $\mathbb{R}^n$, che possiamo derivare.

::: definition def:tgt-smooth-map (Applicazione liscia)
Siano $M$ e $N$ varietà lisce, di dimensioni $m$ e $n$. Un'applicazione $F \colon M \to N$ è una **applicazione liscia** quando ogni punto $p \in M$ ha una carta liscia $(U, \varphi)$ in $p$ e una carta liscia $(V, \psi)$ in $F(p)$ con $F(U) \subseteq V$ tali che il rappresentante locale
$$ \hat{F} = \psi \circ F \circ \varphi^{-1} \colon \varphi(U) \to \psi(V) $$ {#eq:tgt-local-rep}
sia liscia come applicazione tra insiemi aperti di $\mathbb{R}^m$ e $\mathbb{R}^n$. Un'applicazione liscia $f \colon M \to \mathbb{R}$, dove $\mathbb{R}$ ha la carta $\mathrm{id}$, è una **funzione liscia su una varietà**. Le funzioni lisce su $M$ formano l'insieme $C^\infty(M)$.
:::

::: lean def:tgt-smooth-map
:::

La @fig:tgt-smooth-in-charts disegna il quadrato di applicazioni dell'@eq:tgt-local-rep. L'applicazione $F$ passa in alto, le carte scendono ai lati e $\hat{F}$ passa in basso. Per una funzione $f$ la carta di $\mathbb{R}$ è l'identità, e il rappresentante locale è $\hat{f} = f \circ \varphi^{-1}$.

::: figure fig:tgt-smooth-in-charts {fig=g4-tgt-smooth-in-charts width=1.0}
Un'applicazione liscia in carte. (a) Un intorno $U$ di un punto $p$ di $S^2$, con una griglia di curve. (b) La sua immagine $\varphi(U)$ nella carta stereografica $\varphi_N$. (c) L'immagine della griglia sotto il rappresentante locale $\hat{F} = \psi \circ F \circ \varphi^{-1}$, per la rotazione $F$ di $S^2$ di $\pi/3$ attorno all'asse $x$ e $\psi = \varphi_N$. (d) L'immagine $F(U)$ sulla sfera. L'applicazione $F$ è liscia perché l'applicazione da (b) a (c) è liscia.
:::

La definizione richiede una coppia di carte in ogni punto. La risposta dipende dalla coppia? No, e il motivo è la compatibilità delle carte. Siano $(U', \varphi')$ e $(V', \psi')$ altre due carte lisce in $p$ e $F(p)$ con $F(U') \subseteq V'$. Intorno a $\varphi'(p)$,
$$ \psi' \circ F \circ \varphi'^{-1} = (\psi' \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1}) . $$
Le due applicazioni esterne sono applicazioni di transizione tra carte lisce, quindi sono lisce. Una composizione di applicazioni lisce tra aperti di spazi euclidei è liscia, per la [[chain-rule|regola della catena]] di N2. Quindi il rappresentante locale è liscio in una coppia di carte in $p$ esattamente quando lo è in ogni coppia. È per questo che nel Capitolo 1 si è insistito su carte compatibili in modo liscio.

La condizione $F(U) \subseteq V$ richiede un po' di attenzione. Se $F$ è continua, possiamo restringere $U$ a $U \cap F^{-1}(V)$, un insieme aperto, e la condizione è soddisfatta. Un'applicazione liscia è continua: vicino a $p$ è $\psi^{-1} \circ \hat{F} \circ \varphi$, una composizione di applicazioni continue. In pratica verifichiamo prima che $F$ sia continua e poi controlliamo i rappresentanti locali.

::: proposition prop:tgt-composition (Composizioni di applicazioni lisce)
Siano $F \colon M \to N$ e $G \colon N \to P$ applicazioni lisce. Allora $G \circ F$ è liscia. L'identità di $M$ è liscia, e ogni carta liscia $\varphi \colon U \to \varphi(U)$ è un'applicazione liscia con inversa liscia.
:::

::: proof
Sia $p \in M$. Prendi una carta $(W, \chi)$ in $G(F(p))$, una carta $(V, \psi)$ in $F(p)$ con $G(V) \subseteq W$, e una carta $(U, \varphi)$ in $p$ con $F(U) \subseteq V$. Queste esistono per continuità, come sopra. Allora
$$ \chi \circ (G \circ F) \circ \varphi^{-1} = (\chi \circ G \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) $$
è una composizione di applicazioni lisce tra insiemi aperti di spazi euclidei, quindi è liscia. Per l'identità, il rappresentante locale nelle carte $\varphi$ e $\varphi$ è l'identità di $\varphi(U)$. Per una carta $\varphi$, diamo a $U$ la carta $\varphi$ e a $\varphi(U)$ la carta $\mathrm{id}$. Tutti e due i rappresentanti locali di $\varphi$ e $\varphi^{-1}$ sono allora l'identità di $\varphi(U)$.
:::

::: lean prop:tgt-composition
:::

L'ultimo enunciato dice che, nel nuovo linguaggio, una carta liscia è un'applicazione liscia con inversa liscia. Ora verifichiamo la definizione sugli spazi del Capitolo 1.

## Quattro esempi

::: example ex:tgt-height (La funzione altezza della sfera)
La funzione altezza $h(x, y, z) = z$ su $S^2$ è liscia. Nella carta stereografica $\varphi_N$, con $\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, s - 1 \big)/(s + 1)$ e $s = \lVert \mathbf{u} \rVert^2$ (@ex:smf-stereographic), il rappresentante locale è
$$ \hat{h}(\mathbf{u}) = h \circ \varphi_N^{-1}(\mathbf{u}) = \frac{s - 1}{s + 1} . $$ {#eq:tgt-height-north}
Questo è un quoziente di polinomi con denominatore almeno $1$, quindi è liscia su $\mathbb{R}^2$. La carta $\varphi_N$ esclude il polo nord $N$. In $\varphi_S$, con $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$, ottieni $\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$, che è liscia vicino a $\mathbf{0} = \varphi_S(N)$.
:::

Gli insiemi di livello di $\hat{h}$ nell'@eq:tgt-height-north sono le circonferenze $s = \text{const}$: le circonferenze di latitudine che si vedono nel piano. Lo stesso ragionamento funziona per ogni polinomio $f(x, y, z)$, o più generalmente per ogni funzione liscia $f$ su un insieme aperto di $\mathbb{R}^3$ che contiene $S^2$. Il rappresentante locale $f \circ \varphi^{-1}$ è la composizione di $f$ con l'applicazione liscia $\varphi^{-1}$ in $\mathbb{R}^3$. Quindi la restrizione di una funzione liscia di $\mathbb{R}^3$ a $S^2$ è liscia. Lo stesso vale per $S^n$, per $SO(3)$ nello spazio delle matrici e per ogni varietà le cui carte hanno inverse lisce nello spazio ambiente.

::: example ex:tgt-inclusion (L'inclusione della sfera)
L'inclusione $\iota \colon S^2 \to \mathbb{R}^3$ è liscia. Con la carta $\mathrm{id}$ di $\mathbb{R}^3$, il suo rappresentante locale in $\varphi_N$ è $\varphi_N^{-1}$ stessa, che è liscia. La sua immagine non è aperta, quindi $\iota$ non è un diffeomorfismo su un aperto di $\mathbb{R}^3$. Il Capitolo 3 chiama embedding un'applicazione di questo tipo.
:::

::: example ex:tgt-quotient (L'applicazione quoziente del piano proiettivo)
Sia $\pi \colon S^2 \to \mathbb{R}P^2$, $\pi(\mathbf{x}) = [\mathbf{x}]$, l'applicazione quoziente della @def:smf-real-projective-space. È liscia. Prendi la carta affine $\varphi_3[x : y : z] = (x/z, y/z)$ su $U_3 = \{ z \ne 0 \}$ (@eq:smf-affine-chart), e la carta $\varphi_N$ di $S^2$. Sull'insieme aperto $\{ s \ne 1 \}$, dove $z \ne 0$,
$$ \hat{\pi}(\mathbf{u}) = \varphi_3 \circ \pi \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s - 1} . $$ {#eq:tgt-quotient-local}
Questa è liscia dove $s \ne 1$. In generale, $\varphi_i \circ \pi$ è la restrizione a $S^2$ dell'applicazione liscia $\mathbf{x} \mapsto (x^j/x^i)_{j \ne i}$ su $\{ x^i \ne 0 \}$, quindi ogni rappresentante locale di $\pi$ è liscio.
:::

::: example ex:tgt-column (Il gruppo di rotazioni che agisce sul polo nord)
Sia $F \colon SO(3) \to S^2$, $F(A) = A\mathbf{e}_3$, l'immagine del polo nord. La terza colonna di $A$ è un versore, quindi $F$ ha valori in $S^2$. È la restrizione di un'applicazione lineare delle matrici. In una carta di Cayley $c$ di $SO(3)$ (@prop:smf-cayley), $F \circ c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}\mathbf{e}_3$ è liscia in $\mathbb{R}^3$, poiché l'inversa di una matrice è una funzione liscia dei suoi elementi. Seguendola con una carta stereografica si ottiene un rappresentante locale liscio. Quindi $F$ è liscia. La @sec:tgt-differential calcola il suo differenziale in $I$.
:::

## Diffeomorfismi

::: definition def:tgt-diffeomorphism (Diffeomorfismo)
Un **diffeomorfismo tra varietà** è un'applicazione liscia $F \colon M \to N$ che è una biiezione e la cui inversa $F^{-1} \colon N \to M$ è liscia. Due varietà sono **diffeomorfe** quando esiste un diffeomorfismo tra loro.
:::

::: lean def:tgt-diffeomorphism
:::

Per insiemi aperti di $\mathbb{R}^n$ con le loro carte identità, questo è il [[diffeomorphism|diffeomorfismo]] di N2. Varietà diffeomorfe sono la stessa cosa per l'analisi. Un diffeomorfismo è un omeomorfismo, e la @prop:tgt-composition mostra che la composizione di due diffeomorfismi e l'inversa di un diffeomorfismo sono diffeomorfismi. Ogni carta liscia $\varphi \colon U \to \varphi(U)$ è un diffeomorfismo, per la @prop:tgt-composition.

Ecco alcuni primi esempi. Le rotazioni di $S^2$ sono diffeomorfismi di $S^2$, poiché una rotazione $A$ e la sua inversa $A^{\mathsf T}$ sono applicazioni lineari di $\mathbb{R}^3$. L'applicazione antipodale $\mathbf{x} \mapsto -\mathbf{x}$ è un diffeomorfismo di $S^2$ per lo stesso motivo. In carte stereografiche si scrive $\varphi_S \circ (-\mathrm{id}) \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$. Il toro $S^1 \times S^1 \subseteq \mathbb{R}^4$ e il toro di rotazione in $\mathbb{R}^3$ sono diffeomorfi, per l'applicazione che manda i due angoli dell'uno nei due angoli dell'altro.

Il Capitolo 1 ha lasciato una domanda sulla retta. Le carte $\varphi(t) = t$ e $\psi(t) = t^3$ danno due atlanti massimali diversi sull'insieme $\mathbb{R}$ (@prop:smf-cube-root). Sia $\mathbb{R}_\psi$ la retta con l'atlante di $\psi$, e $\mathbb{R}$ la retta con l'atlante usuale.

::: proposition prop:tgt-cube-root (Le due rette sono diffeomorfe) {lean="none: this library has not stated it yet"}
L'applicazione $F \colon \mathbb{R}_\psi \to \mathbb{R}$, $F(t) = t^3$, è un diffeomorfismo. Quindi due strutture lisce diverse su uno stesso insieme possono dare varietà diffeomorfe.
:::

::: proof
L'applicazione $F$ è una biiezione con inversa $F^{-1}(t) = t^{1/3}$. Nelle carte $\psi$ e $\mathrm{id}$, il suo rappresentante locale è $\mathrm{id} \circ F \circ \psi^{-1}(s) = (s^{1/3})^3 = s$. Il rappresentante locale di $F^{-1}$ nelle carte $\mathrm{id}$ e $\psi$ è $\psi \circ F^{-1}(t) = (t^{1/3})^3 = t$. Tutti e due sono l'identità di $\mathbb{R}$, che è liscia.
:::

Nota che $F$ non è l'applicazione identità dell'insieme $\mathbb{R}$. L'applicazione identità $\mathbb{R}_\psi \to \mathbb{R}$ ha rappresentante locale $s \mapsto s^{1/3}$, che non è liscio in $0$. Quindi l'identità è un omeomorfismo ma non un diffeomorfismo, mentre l'applicazione $t \mapsto t^3$ è un diffeomorfismo. I due atlanti sono diversi, ma le varietà hanno le stesse proprietà.

Due strutture lisce su uno stesso spazio sono sempre diffeomorfe in questo modo? In basse dimensioni la risposta è spesso sì. Milnor dimostrò nel 1956 che la risposta in generale è no [@milnor1956]. Costruì varietà lisce di dimensione $7$ omeomorfe a $S^7$ ma non diffeomorfe ad essa, le prime sfere esotiche. Kervaire trovò nel 1960 una varietà topologica di dimensione $10$ che non ha struttura liscia [@kervaire1960]. Quindi una varietà topologica può non avere nessuna struttura liscia, averne una, o averne diverse non diffeomorfe tra loro. Questi risultati richiedono strumenti ben oltre questo libro, e qui li enunciamo soltanto.

::: check chk:tgt-smooth-maps
1. Scrivi la funzione altezza $h(x, y, z) = z$ nella carta stereografica $\varphi_S$ e trova i punti dove il suo gradiente si annulla.
2. L'applicazione $\mathbb{R}_\psi \to \mathbb{R}_\psi$, $t \mapsto 2t$, è liscia? Usa la carta $\psi(t) = t^3$ da tutte e due le parti.
3. Perché l'applicazione $S^2 \to \mathbb{R}P^2$ è continua? Usa la topologia della @def:smf-real-projective-space.
:::
