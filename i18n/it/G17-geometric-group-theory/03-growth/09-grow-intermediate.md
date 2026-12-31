---
title: Tra crescita polinomiale ed esponenziale
source: content/G17-geometric-group-theory/03-growth/09-grow-intermediate.md
source_hash: "4f75ad9c"
translator: agent
reviewed_by: ""
---

Nel 1968 Milnor chiese se esiste qualcosa tra la crescita polinomiale e quella esponenziale, e nel 1983 Grigorchuk trovò i primi esempi [@grigorchuk1985]. In questa sezione ci servono solo le Sezioni 3.1 e 3.2.

::: definition def:grow-intermediate (Crescita intermedia)
Un gruppo finitamente generato ha **crescita intermedia** se la sua crescita è subesponenziale ma non polinomiale.
:::

## Quattro applicazioni di un albero

I vertici dell'albero binario sono le parole finite in $0$ e $1$. Sotto la parola $w$ stanno $w0$ e $w1$. Definiamo quattro applicazioni $a, b, c, d$ dell'insieme delle parole in sé. Fissano la parola vuota e, per ogni parola $w$

$$ \begin{aligned} a(0w) &= 1w , & b(0w) &= 0\,a(w) , & c(0w) &= 0\,a(w) , & d(0w) &= 0w , \\ a(1w) &= 0w , & b(1w) &= 1\,c(w) , & c(1w) &= 1\,d(w) , & d(1w) &= 1\,b(w) . \end{aligned} $$ {#eq:grow-four-maps}

Quindi $a$ scambia le due metà dell'albero, e $b$, $c$, $d$ sono definite a vicenda, un livello più in basso (@fig:grow-tree). Per induzione sulla lunghezza delle parole, $a^2 = b^2 = c^2 = d^2 = 1$. Quindi le applicazioni sono biiezioni. Conservano la lunghezza e gli inizi delle parole, quindi sono automorfismi dell'albero. Il **gruppo di Grigorchuk** $\mathfrak{G}$ è il gruppo generato da loro.

::: figure fig:grow-tree {fig=g17-grow-tree width=1.0}
I generatori di $\mathfrak{G}$ sull'albero binario. (a) $a$ scambia le due metà. (b) $b$, $c$ e $d$ fissano il ramo destro $1, 11, 111, \dots$. Una lettera in un vertice dice che l'applicazione scambia le due metà sotto quel vertice. Sul lato sinistro del ramo $b$ ha lo schema $a, a, 1$, $c$ ha $a, 1, a$ e $d$ ha $1, a, a$, e ogni schema si ripete.
:::

Sia $\mathrm{St}$ il sottogruppo degli elementi che fissano $0$ e $1$. Un elemento di $\mathrm{St}$ agisce sulle parole $0w$ mediante un'applicazione $g_0$ e sulle parole $1w$ mediante un'applicazione $g_1$. Scrivi $g = (g_0, g_1)$. Allora i prodotti si formano in ogni parte, e
$$ b = (a, c) , \quad c = (a, d) , \quad d = (1, b) , \quad aba = (c, a) , \quad aca = (d, a) , \quad ada = (b, 1) , $$ {#eq:grow-parts}
poiché la coniugazione per $a$ scambia le due parti. Un prodotto di generatori sta in $\mathrm{St}$ esattamente quando ha un numero pari di lettere $a$. Quindi $\mathrm{St}$ ha indice $2$ ed è generato dai sei elementi nell'@eq:grow-parts. Quindi $g_0, g_1 \in \mathfrak{G}$.

I prodotti $bc = (1, cd)$, $cd = (a, db)$ e $db = (a, bc)$ mostrano per induzione sul livello che $bc = d$, $cd = b$ e $db = c$. Quindi $1, b, c, d$ formano un gruppo con quattro elementi. In una parola due vicini di $\{ b, c, d \}$ possono essere sostituiti da una lettera o da nessuna. Quindi ogni elemento ha una parola ridotta più corta in cui $a$ e le lettere di $\{ b, c, d \}$ si alternano. Chiamiamo queste parole *ridotte*, e $|g|$ è la lunghezza rispetto all'insieme $\{ a, b, c, d \}$.

::: example ex:grow-orders (Tre ordini)
Vale $(ad)^2 = ada \cdot d = (b, 1)(1, b) = (b, b)$, quindi $ad$ ha ordine $4$. Poi $(ac)^2 = aca \cdot c = (da, ad)$, e $ac$ ha ordine $8$. Infine, $(ab)^2 = aba \cdot b = (ca, ac)$, e $ab$ ha ordine $16$.
:::

::: theorem thm:grow-grigorchuk (Il gruppo di Grigorchuk)
1. $\mathfrak{G}$ è infinito.
2. L'ordine di ogni elemento di $\mathfrak{G}$ è una potenza di $2$.
3. $\mathfrak{G}$ e $\mathfrak{G} \times \mathfrak{G}$ sono commensurabili.
:::

::: proof
*1.* Le prime parti nell'@eq:grow-parts sono $a$, $a$, $1$, $c$, $d$ e $b$. Quindi $g \mapsto g_0$ manda il sottogruppo $\mathrm{St}$ di indice $2$ su $\mathfrak{G}$. Per un gruppo finito questo è impossibile.

*2.* Usiamo l'induzione su $|g|$. Per $|g| \leq 1$ l'ordine è $1$ o $2$. Sia $|g| \geq 2$ e prendi una parola ridotta più corta per $g$. Se la sua lunghezza è dispari, la prima e l'ultima lettera sono tutte e due $a$ o tutte e due in $\{ b, c, d \}$. La coniugazione per la prima lettera dà un elemento più corto dello stesso ordine. Quindi sia la lunghezza $2m$. Dopo la coniugazione per $a$, se necessario, $g = au_1au_2 \cdots au_m$ con $u_i \in \{ b, c, d \}$, oppure $g$ diventa più corto.

Sia $m$ pari. Allora $g = (au_1a)u_2(au_3a)u_4 \cdots$ sta in $\mathrm{St}$. Ognuno degli $m$ fattori dà al più una lettera a ogni parte, quindi $|g_0|, |g_1| \leq m < 2m$. L'ordine di $g$ è il maggiore tra gli ordini di $g_0$ e $g_1$, che sono potenze di $2$.

Sia $m$ dispari. Allora $g^2$ sta in $\mathrm{St}$ ed è un prodotto di $2m$ fattori $au_ia$ e $u_i$. Ogni $u_i$ appare una volta in ogni forma. Quindi le parti di $g^2$ sono parole di lunghezza al più $2m$. Se qualche $u_i = d$, allora un fattore in ogni parte è $1$ per $d = (1, b)$ e $ada = (b, 1)$. Le parti hanno lunghezze minori di $2m$, e abbiamo finito. Se nessun $u_i$ è $d$ ma qualche $u_i$ è $c$, allora ogni parte è una parola di lunghezza $2m$ in cui $a$ e le altre lettere si alternano, e $d$ vi appare. Quindi è più corta di $2m$, oppure è uno degli elementi del caso precedente, a meno di coniugazione per $a$. In tutti e due i casi il suo ordine è una potenza di $2$. Se tutti gli $u_i$ sono $b$, allora $g = (ab)^m$, e $g^{16} = 1$.

*3.* Sia $B$ il sottogruppo normale di $\mathfrak{G}$ generato dai coniugati di $b$. In $\mathfrak{G}/B$ abbiamo $c = d$, quindi questo gruppo è generato dalle immagini di $a$ e $d$ con $a^2 = d^2 = (ad)^4 = 1$. Ha al più $8$ elementi. Sia $\psi(g) = (g_0, g_1)$ l'omomorfismo iniettivo da $\mathrm{St}$ a $\mathfrak{G} \times \mathfrak{G}$. Sia $h \in \mathfrak{G}$. Poiché anche $g \mapsto g_1$ è suriettiva, esiste $g \in \mathrm{St}$ con $g_1 = h$, e $gdg^{-1} = (1, hbh^{-1})$. Quindi $\psi(\mathrm{St})$ contiene $1 \times B$, e nello stesso modo $B \times 1$. Il gruppo $B \times B$ ha indice al più $64$ in $\mathfrak{G} \times \mathfrak{G}$. Quindi $\psi(\mathrm{St})$ ha indice finito, ed è isomorfo al sottogruppo $\mathrm{St}$ di indice $2$ in $\mathfrak{G}$.
:::

Quindi $\mathfrak{G}$ è un gruppo infinito finitamente generato in cui ogni elemento ha ordine finito.

## La crescita

Un elemento di $\mathrm{St}$ ha due parti, e insieme non sono più lunghe dell'elemento, a meno di $1$. Se dividiamo tre volte, guadagniamo un fattore.

::: lemma lem:grow-contraction (Contrazione)
Sia $g \in \mathfrak{G}$ che conserva le $8$ parole $v$ di lunghezza $3$, e sia $g_v$ l'insieme delle $8$ parti di $g$ sotto di esse. Allora
$$ \sum_{|v| = 3} |g_v| \leq \frac34 |g| + 7 . $$ {#eq:grow-contraction}
:::

::: proof
Per una parola $w$ in $a, b, c, d$ sia $|w|$ la sua lunghezza e siano $|w|_b$, $|w|_c$, $|w|_d$ i numeri delle sue lettere $b$, $c$, $d$. Sia
$$ F_1(w) = |w| - \tfrac12 |w|_d , \qquad F_2(w) = |w| - \tfrac12 |w|_c - \tfrac12 |w|_d . $$
Se riduciamo una parola, nessuno di questi numeri aumenta. Se si cancella $uu$, la lunghezza cala di $2$ e gli altri termini cambiano al più di $1$. Se due lettere diverse di $\{ b, c, d \}$ diventano la terza, la lunghezza cala di $1$, e i termini con $\frac12$ cambiano al più di $1$: nel caso peggiore $cd$ diventa $b$.

Sia $w$ una parola ridotta per un elemento di $\mathrm{St}$, con $m$ lettere in $\{ b, c, d \}$. Allora $m \leq \frac12(|w| + 1)$. Scrivi $w$ come prodotto di fattori $u$ e $aua$, e siano $w_0$ e $w_1$ le parole delle due parti secondo l'@eq:grow-parts, non ancora ridotte. Una lettera $b$ di $w$ dà le lettere $a, c$, una lettera $c$ dà $a, d$, e una lettera $d$ dà solo $b$. Quindi
$$ \begin{aligned} |w_0| + |w_1| &= 2m - |w|_d &&\leq F_1(w) + 1 , \\ F_1(w_0) + F_1(w_1) &= 2m - |w|_d - \tfrac12 |w|_c &&\leq F_2(w) + 1 , \\ F_2(w_0) + F_2(w_1) &= 2m - |w|_d - \tfrac12 |w|_c - \tfrac12 |w|_b = \tfrac32 m - \tfrac12 |w|_d &&\leq \tfrac34 (|w| + 1) . \end{aligned} $$
Ora parti da una parola ridotta più corta per $g$. Dividila, riduci le parti e ripeti tre volte. La somma delle $F_2$ al primo livello è al più $\frac34(|g| + 1)$. La somma delle $F_1$ sulle quattro parole del secondo livello è al più questo numero più $2$. La somma delle lunghezze delle otto parole del terzo livello è al più questo più $4$. In tutto questo è $\frac34|g| + 6\frac34$.
:::

::: theorem thm:grow-intermediate (La crescita del gruppo di Grigorchuk)
$\mathfrak{G}$ ha crescita intermedia. Più precisamente, $\lim b(n)^{1/n} = 1$, ed esistono $\alpha, c > 0$ con $b(n) \geq 2^{cn^\alpha}$ per ogni $n$ sufficientemente grande.
:::

::: proof
*Maggiorazione.* Sia $\omega$ il tasso e $\epsilon > 0$. Esiste $C$ con $b(n) \leq C(\omega + \epsilon)^n$ per ogni $n \geq 0$. Gli elementi che fissano tutte le parole di lunghezza $3$ formano un sottogruppo $\mathrm{St}_3$ di indice finito $M$. Scegli dei rappresentanti delle sue classi laterali destre, e sia $\rho$ la loro lunghezza massima. Ogni $g \in B(n)$ è $g = hk$ con $h \in \mathrm{St}_3$, un rappresentante $k$ e $|h| \leq n + \rho$. L'elemento $h$ è determinato dalle sue $8$ parti. Per il @lem:grow-contraction la somma delle loro lunghezze $l_1, \dots, l_8$ è al più $L = \frac34(n + \rho) + 7$. Esistono al più $(L + 1)^8$ scelte delle lunghezze, e per ognuna di esse al più $b(l_1) \cdots b(l_8) \leq C^8 (\omega + \epsilon)^L$ scelte delle parti. Quindi
$$ b(n) \leq M \, (L + 1)^8 \, C^8 \, (\omega + \epsilon)^L . $$
Prendi la radice $n$-esima e fai tendere $n \to \infty$. Ottieni $\omega \leq (\omega + \epsilon)^{3/4}$ per ogni $\epsilon > 0$, quindi $\omega \leq \omega^{3/4}$. Con $\omega \geq 1$ questo dà $\omega = 1$.

*Minorazione.* Per il @thm:grow-grigorchuk e la @prop:grow-invariant i gruppi $\mathfrak{G}$ e $\mathfrak{G} \times \mathfrak{G}$ hanno lo stesso tipo di crescita. La palla di raggio $2n$ in $\mathfrak{G} \times \mathfrak{G}$, rispetto ai generatori $(s, 1)$ e $(1, s)$, contiene $B(n) \times B(n)$. Quindi esiste un intero $K \geq 2$ tale che
$$ b(n)^2 \leq K \, b(Kn) \qquad \text{per ogni } n \geq 1 . $$ {#eq:grow-square}
Sia $\beta(n) = b(n)/K$. Allora $\beta(Kn) \geq \beta(n)^2$. Poiché $\mathfrak{G}$ è infinito, esiste $n_0$ con $\beta(n_0) \geq 2$. Per induzione $\beta(K^in_0) \geq 2^{2^i}$. Per $n \geq n_0$ sia $i$ l'intero tale che $K^in_0 \leq n < K^{i+1}n_0$, e sia $\alpha = \log 2/\log K$. Allora $b(n) \geq 2^{2^i}$ e $2^i = (K^i)^\alpha > (n/(Kn_0))^\alpha$. Questa è la stima con $c = (Kn_0)^{-\alpha}$. Supera ogni $Cn^d$ per $n$ sufficientemente grande.
:::

Per il @thm:grow-milnor-wolf un gruppo di crescita intermedia non è virtualmente risolubile. La @fig:grow-grigorchuk confronta $\mathfrak{G}$ con altri due gruppi.

::: figure fig:grow-grigorchuk {fig=g17-grow-grigorchuk width=1.0}
I numeri $\log_2 b(n)$ per $1 \leq n \leq 16$. (a) Rispetto a $\log_2 n$ una potenza è una retta. I punti di $\mathfrak{G}$ e $L_2$ si curvano verso l'alto. (b) Rispetto a $n$ una funzione esponenziale è una retta. I punti di $L_2$ tendono a una retta con pendenza $\log_2 \varphi = 0.694$, e i passi di $\mathfrak{G}$ diventano nel complesso via via più piccoli.
:::

## Il problema della parola

L'@eq:grow-parts dà un test rapido per $w = 1$, senza nessun elenco di relazioni.

::: algorithm alg:grow-grigorchuk (Problema della parola nel gruppo di Grigorchuk)
*In ingresso:* una parola $w$ in $a, b, c, d$. *In uscita:* se $w = 1$ in $\mathfrak{G}$.

1. Riduci $w$. Se $w$ è vuota, restituisci sì. Se $w$ ha una lettera, o un numero dispari di lettere $a$, restituisci no.
2. Calcola le parole $w_0$ e $w_1$ delle due parti. Restituisci sì se l'algoritmo restituisce sì per tutte e due.
:::

Termina, perché ogni parte ha al più $\frac12(|w| + 1) < |w|$ lettere se $|w| \geq 2$. Ci sono circa $\log_2 |w|$ livelli.

```go file=examples/G17/growth/grigorchuk.go region=word
// IsOne says whether the word w in a, b, c, d is 1 in Grigorchuk's group.
func IsOne(w string) bool {
    w = Reduce(w)
    if len(w) < 2 {
        return w == ""
    }
    odd, w0, w1 := Split(w)
    return odd == 0 && IsOne(w0) && IsOne(w1)
}
```

Per le sfere nell'@alg:grow-spheres ci serve un nome per ogni elemento al posto di una forma normale. Il nome è un numero per una terna: la parità delle lettere $a$ e i nomi delle due parti. Le prime sfere hanno $1, 4, 6, 12, 17, 28, 40, 68, 95, 156$ elementi.

## Cosa si sa

Quattro risultati vanno oltre questo capitolo, e li enunciamo senza dimostrazione.

- *L'esponente di $\mathfrak{G}$.* Sia $\lambda_0$ la radice positiva di $X^3 - X^2 - 2X - 4$. Allora $\frac{\log \log b(n)}{\log n}$ converge a $\frac{\log 2}{\log \lambda_0} = 0.7674$ per $n \to \infty$ [@erschlerzheng2020]. La nostra dimostrazione dà un esponente minore, e l'@exr:grow-square-root lo migliora a $\frac12$.
- *La congettura del gap.* Grigorchuk chiede se un gruppo il cui tipo di crescita è strettamente inferiore a quello di $e^{\sqrt n}$ abbia sempre crescita polinomiale [@grigorchuk2014]. A dicembre 2026 non conosciamo né una dimostrazione né un controesempio.
- *Una forma finita del teorema di Gromov.* Esiste un numero $C$ con la seguente proprietà. Se una palla soddisfa $b(R) \leq R^d$ per qualche $R > \exp(\exp(Cd^C))$, allora $G$ è virtualmente nilpotente [@shalomtao2010].
- *Gruppi approssimanti.* Breuillard, Green e Tao hanno descritto gli insiemi finiti $E = E^{-1}$ con $1 \in E$ in un gruppo per cui $E \cdot E$ è coperto da un numero limitato di traslati di $E$. Il loro risultato dà una nuova dimostrazione del teorema di Gromov [@breuillardgreentao2012].

::: check chk:grow-intermediate
1. Calcola $b(110)$, $a(b(010))$ e le parti di $abab$.
2. Dimostra che $(ad)^4 = 1$ con l'@alg:grow-grigorchuk.
3. Quali valori assume $|g_0| + |g_1|$ per $g = b$, $g = d$ e $g = abab$? Perché una sola divisione non basta per ottenere un fattore minore di $1$?
:::
