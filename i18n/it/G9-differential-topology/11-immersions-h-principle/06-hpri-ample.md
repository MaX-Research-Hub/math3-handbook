---
title: Il teorema per le relazioni ampie
source: content/G9-differential-topology/11-immersions-h-principle/06-hpri-ample.md
source_hash: "267d90f0"
translator: agent
reviewed_by: ""
---

La corrugazione ripara la derivata in una direzione. Questa sezione la applica a una coordinata dopo l'altra e poi a una carta dopo l'altra. Il risultato è un teorema su tutte le relazioni che lasciano ai lacci abbastanza spazio.

## Relazioni ampie

::: definition def:hpri-ample (Relazione ampia) {lean="none: Mathlib has no jets and no ample relations; the Lean project on the sphere eversion defines them outside of Mathlib"}
Sia $\mathcal{R} \subseteq J^1(M, N)$. Sia $x \in M$ e $y \in N$, sia $L \colon T_xM \to T_yN$ lineare, sia $H \subset T_xM$ un iperpiano e sia $v \in T_xM$ un vettore fuori da $H$. La *fetta* $\mathcal{R}(L, H, v)$ è l'insieme di tutti i $w \in T_yN$ per cui l'applicazione lineare $L'$ con $L'|_H = L|_H$ e $L'(v) = w$ soddisfa $(x, y, L') \in \mathcal{R}$.

La relazione $\mathcal{R}$ è una **relazione ampia** se per tutti questi dati l'inviluppo convesso di ogni componente di $\mathcal{R}(L, H, v)$ è tutto $T_yN$. Una fetta vuota non ha componenti, quindi è ammessa.
:::

La fetta dipende solo da $L|_H$. La scelta di $v$ non conta. Un altro vettore fuori da $H$ è $v' = av + z$ con $a \neq 0$ e $z \in H$, e $L'(v') = a L'(v) + L(z)$. Quindi la fetta per $v'$ è l'immagine della fetta per $v$ con la biiezione affine $w \mapsto aw + L(z)$. Questa applicazione manda componenti in componenti e inviluppi convessi in inviluppi convessi.

::: example ex:hpri-slices (Tre fette)
La @fig:hpri-ample mostra tre fette.

- Immersioni di una curva nel piano, $m = 1$ e $n = 2$. Qui $H = \{0\}$ e la fetta è $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. È connessa e il suo inviluppo è il piano.
- Immersioni di una superficie nello spazio, $m = 2$ e $n = 3$. Se $L$ è iniettiva sulla retta $H$, la fetta è il complementare della retta $L(H)$ in $\mathbb{R}^3$. È connessa e il suo inviluppo è $\mathbb{R}^3$.
- Immersioni di una superficie nel piano, $m = n = 2$. La fetta è il complementare di una retta in $\mathbb{R}^2$. Ha due componenti, e ognuna è un semipiano e il proprio inviluppo. Quindi questa relazione non è ampia.

Per le funzioni sulla circonferenza con $f' \neq 0$ la fetta è $\mathbb{R} \setminus \{0\}$, che ha due semirette come componenti. Anche questa relazione non è ampia.
:::

::: figure fig:hpri-ample {fig=g9-hpri-ample width=1.0}
Tre fette della relazione delle immersioni. (a) Per una curva nel piano la fetta è il piano senza un punto: ampia. (b) Per una superficie nello spazio è lo spazio senza una retta: ampia. (c) Per una superficie nel piano è il piano senza una retta. I due semipiani sono convessi, quindi la relazione non è ampia.
:::

## Il teorema

::: theorem thm:hpri-ample (L'h-principio per le relazioni aperte ampie) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
Siano $P$, $M$ e $N$ varietà senza bordo, compatte o no, con $N$ sottovarietà di un certo $\mathbb{R}^K$ e chiusa come sottoinsieme. Sia $\mathcal{R} \subseteq J^1(M, N)$ aperta e ampia. Sia $F_p = (f_p, A_p)$, $p \in P$, una famiglia di soluzioni formali di $\mathcal{R}$ che è liscia in $(p, x)$. Sia $C \subseteq P \times M$ chiuso e sia $F_p$ olonoma in $x$ per ogni $(p, x)$ in un intorno di $C$. Sia $\delta \colon P \times M \to (0, \infty)$ continua.

Esistono allora soluzioni formali $F_{p,t} = (f_{p,t}, A_{p,t})$ di $\mathcal{R}$ per $p \in P$ e $0 \leq t \leq 1$, lisce in $(p, x, t)$, tali che

1. $F_{p,0} = F_p$ e $F_{p,1}$ è olonoma per ogni $p$;
2. $F_{p,t} = F_p$ in $x$ per ogni $t$ e ogni $(p, x)$ in un intorno di $C$;
3. $|f_{p,t}(x) - f_p(x)| < \delta(p, x)$ per ogni $(p, x, t)$.
:::

Quindi una relazione aperta ampia soddisfa l'h-principio in tutte le versioni della @def:hpri-h-principle. Questo modo di risolvere una relazione è il metodo di Gromov dell'**integrazione convessa** [@gromov1973]. Per una singola soluzione formale prendi un punto come $P$. La dimostrazione ha un passo locale e un passo globale. Scrivi $q = (p, x)$ per i punti di $Q = P \times M$ e considera la famiglia come un'unica applicazione $f \colon Q \to N$ con applicazioni lineari $A_q \colon T_xM \to T_{f(q)}N$. Non si impone nessuna condizione sulle derivate nella direzione di $P$.

::: proposition prop:hpri-local (Il passo locale) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion has a local statement of this kind outside of Mathlib"}
Nella situazione del @thm:hpri-ample, sia $U \subseteq Q$ aperto con una carta che è prodotto di una carta di $P$ e una carta di $M$. Supponi che $f(U)$ stia nel dominio di una carta di $N$. Sia $K \subset U$ compatto e $\varepsilon > 0$. Esiste un'omotopia $F^t = (f^t, A^t)$, $0 \leq t \leq 1$, di famiglie di soluzioni formali con $F^0 = F$ tale che

1. $F^1$ è olonoma in tutti i punti vicini a $C \cup K$;
2. $F^t = F$ vicino a $C$ e fuori da un sottoinsieme compatto di $U$, per ogni $t$;
3. $|f^t - f| < \varepsilon$.
:::

::: proof
*Piano.* Nelle carte trattiamo le direzioni $1, \dots, m$ una dopo l'altra. In ogni passo prendiamo lacci dalla derivata vecchia $A_j$ con la media $\partial_jf$ e corrugiamo. L'omotopia delle applicazioni lineari scorre lungo i lacci.

*In carte.* Ora $U$ è un sottoinsieme aperto di $\mathbb{R}^d \times \mathbb{R}^m$ con punti $q = (p, x)$, e $f$ e le colonne $A_1, \dots, A_m$ di $A$ sono applicazioni lisce da $U$ a $\mathbb{R}^n$. I getti $(q, f(q), A(q))$ stanno in un insieme aperto, che chiamiamo ancora $\mathcal{R}$. Olonoma significa $A_i = \partial_i f$ per $i = 1, \dots, m$. Scegli insiemi compatti
$$ K = K_m \subset \operatorname{int} K_{m-1} \subset \dots \subset \operatorname{int} K_0 \subset K_0 \subset U . $$
Costruiamo omotopie da $F = F^{(0)}$ a $F^{(1)}$, da $F^{(1)}$ a $F^{(2)}$ e così via fino a $F^{(m)}$. Sono costanti vicino a $C$ e fuori da $K_0$, e
$$ A^{(j)}_i = \partial_i f^{(j)} \quad \text{vicino a } K_j \text{ per } i = 1, \dots, j . $$ {#eq:hpri-induction}
Per $j = m$ questa è la prima affermazione vicino a $K$. Vicino a $C$ non cambia niente, quindi anche $F^{(m)}$ è olonoma lì.

*Il passo $j$.* Sia data $F^{(j-1)}$ e scriviamo $(f, A)$ per essa. Per $q \in U$ sia $\Omega_q$ l'insieme dei vettori $w$ per cui $A(q)$ con la colonna $A_j(q)$ sostituita da $w$ dà un getto in $\mathcal{R}$. Questa è una fetta di $\mathcal{R}$, dove $H$ è generato dalle direzioni $i \neq j$. L'insieme $\Omega = \{(q, w) : w \in \Omega_q\}$ è aperto e $b(q) = A_j(q) \in \Omega_q$. Poiché $\mathcal{R}$ è ampia, la componente connessa di $b(q)$ in $\Omega_q$ ha inviluppo convesso $\mathbb{R}^n$. Quindi contiene $g(q) = \partial_j f(q)$, e vicino a $C$ si ha $g = b$. Per il @lem:hpri-loop esistono lacci $\gamma_q$ in $\Omega_q$, lisci in $(q, s)$, con
$$ \gamma_q(0) = A_j(q), \qquad \overline{\gamma_q} = \partial_j f(q), \qquad \gamma_q \text{ costante per } q \text{ vicino a } C . $$
Scegli funzioni lisce $\chi_1, \chi \colon U \to [0, 1]$ con supporto compatto in $\operatorname{int} K_{j-1}$ tali che $\chi_1 = 1$ vicino a $K_j$ e $\chi = 1$ vicino al supporto di $\chi_1$. Sia $f_N$ la corrugazione @eq:hpri-corrugation con $\chi$. Per $0 \leq t \leq 1$ poni
$$ \begin{aligned} f^t &= f + t (f_N - f) , \\ A_j^t &= \gamma_q(t \chi_1 N x_j) + t \chi_1 \bigl( \partial_j f_N - \gamma_q(N x_j) \bigr) , \\ A_i^t &= A_i + t \chi_1 (\partial_i f_N - \partial_i f) \quad \text{per } i < j , \qquad A_i^t = A_i \quad \text{per } i > j . \end{aligned} $$ {#eq:hpri-step}

*Gli estremi.* Per $t = 0$ si ha $A_j^0 = \gamma_q(0) = A_j$, quindi si parte da $(f, A)$. Per $t = 1$ e vicino a $K_j$, dove $\chi_1 = 1$, ottieni $A_j^1 = \partial_j f_N$. Per $i < j$ si ha $A_i = \partial_i f$ vicino a $K_{j-1}$ per l'@eq:hpri-induction con $j - 1$, quindi $A_i^1 = \partial_i f_N$ vicino a $K_j$. Questa è l'@eq:hpri-induction per $j$. Dove $\chi = 0$, anche $\chi_1 = 0$, e non cambia niente. Per $q$ vicino a $C$ il laccio è costante, quindi $\Gamma(q, u) = 0$, $f_N = f$ e $A_j^t = A_j + t\chi_1(\partial_j f - A_j) = A_j$. Quindi vicino a $C$ non cambia niente.

*I getti restano in $\mathcal{R}$.* Sul supporto di $\chi_1$ si ha $\chi = 1$. Quindi la @prop:hpri-corrugation, applicata al supporto compatto di $\chi$, dà una costante $c$ con
$$ |f_N - f| \leq \frac{c}{N}, \qquad \chi_1 |\partial_i f_N - \partial_i f| \leq \frac{c}{N} \ (i < j), \qquad \chi_1 |\partial_j f_N - \gamma_q(N x_j)| \leq \frac{c}{N} . $$
Quindi il getto $(q, f^t, A^t)$ è vicino quanto si vuole al getto $\bigl(q, f(q), A(q) \text{ con la colonna } \gamma_q(t\chi_1 N x_j) \text{ al posto di } A_j \bigr)$. L'insieme di tutti i getti $(q, f(q), A(q)$ con la colonna $\gamma_q(s)$ al posto di $A_j)$ per $q \in \operatorname{supp} \chi$ e $s \in [0, 1]$ è compatto e sta nell'insieme aperto $\mathcal{R}$. Quindi per $N$ grande i getti $(q, f^t, A^t)$ stanno in $\mathcal{R}$ per ogni $q$ e ogni $t$. Per $N$ grande si ha anche $|f^t - f| < \varepsilon/m$.

Alla fine si uniscono le $m$ omotopie con il passo $h$ dell'@eq:pou-step in un'unica omotopia liscia.
:::

Le due funzioni di taglio risolvono il problema dell'ultima sezione. Nella regione dove $\chi_1$ è fra $0$ e $1$, la nuova colonna non è una miscela di $A_j$ e $\gamma_q(Nx_j)$. È un punto del laccio a un istante precedente, quindi resta in $\Omega_q$ a meno di $O(1/N)$. In questa regione la coppia non è olonoma, e non deve esserlo.

::: proof (Dimostrazione del teorema)
*Piano.* Ricopriamo $Q$ con carte piccole e applichiamo il passo locale in ognuna. Un passo successivo non deve uscire dalla carta di $N$ che gli appartiene e non deve distruggere ciò che i passi precedenti hanno fatto.

*Il ricoprimento.* Ogni punto di $Q$ ha un intorno aperto con chiusura compatta che sta in una carta prodotto e che $f$ manda nel dominio di una carta di $N$. Come nel Passo 2 della dimostrazione del @lem:hpri-loop, una partizione dell'unità dà un ricoprimento localmente finito di $Q$ con una quantità numerabile di aperti $U_1, U_2, \dots$ di questo tipo, e insiemi chiusi $K_i \subset U_i$ che ricoprono ancora $Q$. I $K_i$ sono compatti. Sia $V_i$ il dominio della carta di $N$ con $f(\overline{U_i}) \subset V_i$. Poiché $f(\overline{U_i})$ è compatta, esiste un $\varepsilon_i > 0$ tale che ogni applicazione $\tilde{f} \colon Q \to N$ con $|\tilde{f} - f| < \varepsilon_i$ su $\overline{U_i}$ soddisfa $\tilde{f}(\overline{U_i}) \subset V_i$. Scegli anche $\varepsilon_i \leq \delta$ su $\overline{U_i}$. Ogni punto di $Q$ ha un intorno che incontra solo un numero finito di $\overline{U_i}$. Quindi il @lem:trnv-small-function dà una funzione continua $\eta > 0$ su $Q$ con $\eta \leq \varepsilon_i$ su $\overline{U_i}$ per ogni $i$.

*Le fasi.* Sia $F^{(0)} = F$. Supponi che $F^{(i-1)}$ sia una famiglia di soluzioni formali olonoma vicino a $C_i = C \cup K_1 \cup \dots \cup K_{i-1}$, con $|f^{(i-1)} - f| < (1 - 2^{1-i}) \eta$ se $i > 1$. Allora $f^{(i-1)}$ manda $U_i$ in $V_i$. Applica la @prop:hpri-local a $F^{(i-1)}$, all'aperto $U_i$, al compatto $K_i$, al chiuso $C_i$ e al numero $\varepsilon = 2^{-i} \min_{\overline{U_i}} \eta$. Il risultato $F^{(i)}$ è olonoma vicino a $C_i \cup K_i$, e $|f^{(i)} - f| < (1 - 2^{-i})\eta$. L'omotopia è costante vicino a $C_i$ e fuori da un sottoinsieme compatto di $U_i$.

*Il limite.* Fai correre l'omotopia della fase $i$ per $t$ nell'intervallo $[1 - 2^{1-i}, 1 - 2^{-i}]$, con il passo $h$ in modo che sia costante vicino agli estremi. Un punto di $Q$ ha un intorno che incontra solo un numero finito di $U_i$. Lì solo un numero finito di fasi cambia qualcosa, quindi la famiglia $F_{p,t}$ è costante per $t$ vicino a $1$. Si prolunga a $t = 1$ ed è liscia in $(p, x, t)$. Se $q \in K_i$, allora $F^{(i)}$ è olonoma vicino a $q$, e le fasi successive non la cambiano vicino a $q$. Quindi $F_{p,1}$ è olonoma ovunque. Vicino a $C$ tutte le fasi sono costanti. Più precisamente, vicino a un punto di $C$ agiscono solo un numero finito di fasi, e ognuna è costante vicino a quel punto. La distanza è minore di $\eta \leq \delta$.
:::

Se $P \times M$ è compatta, un numero finito di fasi basta. Il teorema non dice niente su varietà con bordo, e non ci serve.

::: pitfall pit:hpri-order (L'ordine delle scelte)
Nel passo $j$ il numero $N$ è scelto dopo i lacci, e i lacci sono scelti dopo il passo $j - 1$. Le derivate nelle direzioni $i < j$ cambiano un poco in ogni passo successivo. Quindi $A_i$ deve seguirle, come fa l'@eq:hpri-step. Se te ne dimentichi, la coppia è olonoma solo nell'ultima direzione.
:::

::: check chk:hpri-ample
1. Sia $\mathcal{R}$ la relazione $\partial_1 f \neq 0$ per le applicazioni $f \colon \mathbb{R}^2 \to \mathbb{R}^2$. È ampia?
2. La relazione delle applicazioni corte $\mathbb{R} \to \mathbb{R}^2$ è ampia?
3. Nella dimostrazione della @prop:hpri-local, perché $A_j^t$ è definita con $\gamma_q(t \chi_1 N x_j)$ e non con $\gamma_q(tNx_j)$?
:::
