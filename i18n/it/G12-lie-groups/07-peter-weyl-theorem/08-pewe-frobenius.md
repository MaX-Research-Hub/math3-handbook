---
title: Funzioni su $G/H$
source: content/G12-lie-groups/07-peter-weyl-theorem/08-pewe-frobenius.md
source_hash: "0a53843b"
translator: agent
reviewed_by: ""
---

Sia $H$ un sottogruppo chiuso del gruppo compatto $G$. Una funzione su $G/H$ è la stessa cosa di una funzione $f$ su $G$ tale che $f(gh) = f(g)$ per ogni $h \in H$. Sia quindi $L^2(G/H)$ il sottospazio chiuso di tutte le $f \in L^2(G)$ con $R_hf = f$ per ogni $h \in H$. Per un gruppo di Lie questo è lo spazio $L^2$ rispetto alla misura invariante su $G/H$ di massa totale $1$ (@eq:lhaa-weil). Le applicazioni $L_a$ conservano questo sottospazio.

La sfera è un esempio: $S^2 = SO(3)/SO(2)$, dove $SO(2)$ è il gruppo delle rotazioni attorno all'asse $z$ (@prop:lgp-sphere-quotient). Quali rappresentazioni irriducibili di $SO(3)$ compaiono in $L^2(S^2)$? La risposta richiede solo la restrizione di $V_{2l}$ al gruppo piccolo $SO(2)$.

## Rappresentazioni indotte

::: definition def:pewe-induced (Rappresentazione indotta) {lean="none: Mathlib has the L2 space of vector-valued functions, but not the induced representation"}
Sia $E$ una rappresentazione di $H$ su uno spazio di dimensione finita con un prodotto scalare invariante. La **rappresentazione indotta di un gruppo compatto** $G$ da $E$ è lo spazio
$$ \operatorname{Ind}_H^G E = \{ F \in L^2(G; E) : F(gh) = h^{-1}F(g) \text{ for each } h \in H \text{ and almost all } g \} $$ {#eq:pewe-induced}
con azione $(L_aF)(g) = F(a^{-1}g)$. Per la rappresentazione banale $E = \mathbb{C}$ ottieni $L^2(G/H)$.
:::

Questa è una rappresentazione unitaria su uno spazio di Hilbert separabile, quindi il @thm:pewe-unitary si applica.

Per un gruppo di Lie $G$ le funzioni in $\operatorname{Ind}_H^G E$ sono sezioni di un [[vector-bundle|fibrato vettoriale]]. In $G \times E$ si identifica $(gh, w)$ con $(g, hw)$ per ogni $h \in H$, e si indica con $[g, w]$ la classe. Le classi sopra la classe laterale $gH$ formano una copia di $E$, perché ognuna ha esattamente un rappresentante con prima componente $g$. Per il @thm:gsub-bundle la proiezione $G \to G/H$ è un fibrato principale, quindi queste copie formano un fibrato vettoriale su $G/H$. La funzione $F$ dà la sezione $gH \mapsto [g, F(g)]$. È ben definita: $[gh, F(gh)] = [gh, h^{-1}F(g)] = [g, F(g)]$.

::: theorem thm:pewe-frobenius (Reciprocità di Frobenius) {lean="none: the statement uses induced representations of compact groups, which this library has not defined yet"}
Sia $H$ un sottogruppo chiuso del gruppo compatto $G$, $V$ una rappresentazione irriducibile di $G$ ed $E$ una rappresentazione di $H$ di dimensione finita. Per un'applicazione $H$-equivariante $\ell \colon V \to E$ poni
$$ (S_\ell v)(g) = \ell(g^{-1}v) . $$ {#eq:pewe-frobenius}
Allora l'applicazione $\ell \mapsto S_\ell$ è una biiezione lineare da $\operatorname{Hom}_H(V, E)$ a $\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$. Quindi $V$ compare con molteplicità $\dim\operatorname{Hom}_H(V, E)$ in $\operatorname{Ind}_H^G E$. In particolare $V$ compare in $L^2(G/H)$ esattamente $\dim V^H$ volte, dove $V^H$ è lo spazio dei vettori fissati da $H$.
:::

::: proof
*L'applicazione $S_\ell$.* La funzione $F = S_\ell v$ è continua, e $F(gh) = \ell(h^{-1}g^{-1}v) = h^{-1}F(g)$. Inoltre $(S_\ell(av))(g) = \ell(g^{-1}av) = (S_\ell v)(a^{-1}g)$. Quindi $S_\ell$ è un'applicazione $G$-equivariante in $\operatorname{Ind}_H^G E$. Poiché $\ell(v) = (S_\ell v)(e)$, l'applicazione $\ell \mapsto S_\ell$ è iniettiva.

*Ogni applicazione $G$-equivariante ha valori continui.* Sia $S \colon V \to \operatorname{Ind}_H^G E$ un'applicazione $G$-equivariante. La media $\int \overline{\chi_V(a)}\,av \, da$ è $v/d_V$, perché per il lemma di Schur essa vale $cv$ con $c \, d_V = \int |\chi_V|^2 dg = 1$. Si applica $S$: se ne deduce che $Sv = d_V\int \overline{\chi_V(a)}\,L_a(Sv) \, da = d_V \, \overline{\chi_V} * Sv$, per ogni coordinata di $Sv$ in $E$. Per il teorema di Fubini l'integrale coincide con la convoluzione quasi dappertutto. Per la @prop:pewe-convolution la convoluzione è una funzione continua. Quindi d'ora in poi $Sv$ è questa funzione continua. La relazione $(Sv)(gh) = h^{-1}(Sv)(g)$ vale per quasi ogni $g$ e, per continuità, per ogni $g$.

*Ogni applicazione $G$-equivariante è un $S_\ell$.* Si ponga $\ell(v) = (Sv)(e)$. Allora $\ell(hv) = (L_hSv)(e) = (Sv)(h^{-1}) = h\,\ell(v)$, quindi $\ell$ è un'applicazione $H$-equivariante. Inoltre $(Sv)(g) = (L_{g^{-1}}Sv)(e) = (S(g^{-1}v))(e) = \ell(g^{-1}v)$.

*La molteplicità.* Essa è $\dim\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$ per il @thm:pewe-unitary. Per $E = \mathbb{C}$ lo spazio $\operatorname{Hom}_H(V, \mathbb{C})$ è formato dalle forme $v \mapsto \langle w, v \rangle$ con $w \in V^H$.
:::

## Sfere e spazi proiettivi

::: example ex:pewe-sphere (La sfera $S^2$)
Per l'@eq:pewe-chi le rotazioni di angolo $\theta$ attorno all'asse $z$ agiscono su $V_{2l}$ con autovalori $e^{ij\theta}$ per $j = -l, \dots, l$, ognuna una volta. Quindi $V_{2l}^{SO(2)}$ ha dimensione $1$ (@fig:pewe-frobenius), e
$$ L^2(S^2) = \bigoplus_{l=0}^\infty \mathcal{H}_l , \qquad \mathcal{H}_l \cong V_{2l} , \quad \dim\mathcal{H}_l = 2l + 1 . $$ {#eq:pewe-sphere}
Ogni dimensione dispari compare esattamente una volta. Per il @thm:sutw-harmonics si tratta dei polinomi armonici di grado $l$.

Sia $E_s = \mathbb{C}$ con azione di $SO(2)$ data da $e^{is\theta}$, $s \in \mathbb{Z}$. Allora $V_{2l}$ compare una volta se $l \ge |s|$ e non compare affatto se $l < |s|$. Per $E = E_1 \oplus E_{-1}$ le sezioni sono i campi vettoriali tangenti a $S^2$ a coefficienti complessi, perché una rotazione agisce su $T_{\mathbf{e}_3}S^2$ con questa rotazione. Quindi nei campi ogni $V_{2l}$ con $l \ge 1$ compare due volte, e $V_0$ non compare: nessun campo diverso da $0$ è invariante per tutte le rotazioni.
:::

::: figure fig:pewe-frobenius {fig=g12-pewe-frobenius width=1.0}
Reciprocità di Frobenius per $S^2$. A sinistra: i pesi di $V_4$ per le rotazioni attorno all'asse $z$; solo il peso $0$ appartiene a un vettore fisso $v_0$. A destra: la funzione che $v_0$ determina sulla sfera. È $P_2(z)$, positiva nella parte tratteggiata.
:::

::: example ex:pewe-projective (Spazi proiettivi)
Il piano proiettivo $\mathbb{RP}^2$ è $SO(3)/O(2)$, dove $O(2)$ è il gruppo delle rotazioni che lasciano invariante l'asse $z$ come retta. Le funzioni su $\mathbb{RP}^2$ sono le funzioni pari su $S^2$. I polinomi in $\mathcal{H}_l$ sono pari o dispari secondo la parità di $l$. Quindi $L^2(\mathbb{RP}^2)$ ha le parti di dimensione $1, 5, 9, 13, \dots$.

Per $\mathbb{CP}^2 = SU(3)/U(2)$ le parti hanno dimensione $1, 8, 27, 64, 125, \dots$, cioè i numeri $(k + 1)^3$ (@fig:pewe-projective). L'@exr:pewe-cp2 lo dimostra.
:::

::: figure fig:pewe-projective {fig=g12-pewe-projective width=0.85}
Le dimensioni delle parti irriducibili di $L^2(\mathbb{CP}^2)$ rispetto a $SU(3)$. La parte di numero $k$ è rappresentata come un cubo di $(k + 1)^3$ cubetti, per $k = 0, 1, 2, 3$.
:::

## Calcolo delle parti

Per $f \in L^2(S^2)$ la proiezione del @thm:pewe-plancherel diventa un integrale sulla sfera. Sia $v_0 \in V_{2l}$ un vettore unitario fissato da $SO(2)$. Poiché $f(gh) = f(g)$, si può sostituire $\chi_{2l}(x^{-1}g)$ in $f * \chi_{2l}$ con la sua media rispetto a $x \to xh$. La media di $h^{-1}$ su $V_{2l}$ è la proiezione su $\mathbb{C}v_0$, quindi questa media è $\langle v_0, x^{-1}gv_0 \rangle$. Si scrive $x^{-1}g$ come rotazione attorno all'asse $z$, una rotazione di angolo $\beta$ attorno all'asse $y$ e una rotazione attorno all'asse $z$ (@sec:sutw-wigner). Le rotazioni esterne fissano $v_0$. Quindi per la @prop:sutw-middle la media è $P_l(\cos\beta)$, dove $\beta$ è l'angolo tra $x\mathbf{e}_3$ e $g\mathbf{e}_3$ e $P_l$ è il polinomio di Legendre. Quindi la parte $f_l \in \mathcal{H}_l$ di $f$ è
$$ f_l(p) = (2l + 1)\int_{S^2} f(q)\,P_l(\langle p, q \rangle) \, d\sigma(q) , $$ {#eq:pewe-sphere-part}
dove $\sigma$ è l'area divisa per $4\pi$.

::: algorithm alg:pewe-fourier (Coeficienti di Fourier per $SO(3)$ e $S^2$)
**Input:** una funzione di classe su $SO(3)$ come funzione $f$ dell'angolo, oppure una funzione $f$ su $S^2$; un grado. **Output:** i coefficienti $c_l = \langle \chi_{2l}, f \rangle$, oppure il valore $f_l(p)$ in un punto $p$.

1. Per una funzione di classe si usa $c_l = \frac1\pi\int_0^\pi f(\theta)\,(\cos l\theta - \cos(l + 1)\theta) \, d\theta$, come nell'@ex:pewe-angle, con la regola di Simpson. È la funzione `ClassCoefficients` del pacchetto.
2. Per una funzione su $S^2$ si calcola la media di $f(q)\,P_l(\langle p, q \rangle)$ su $64$ punti di ogni circonferenza di altezza $z$.
3. Si integra questa media su $z \in [-1, 1]$ con la regola di Simpson e si moltiplica per $\frac12(2l + 1)$. Per Archimede $z$ è uniforme rispetto a $\sigma$.
:::

```go file=examples/G12/peterweyl/fourier.go region=sphere
func SpherePart(f func([3]float64) float64, l int, x [3]float64) float64 {
    const m = 64
    circle := func(z float64) float64 { // the mean at the height z
        r, s := math.Sqrt(math.Max(0, 1-z*z)), 0.0
        for j := range m {
            phi := 2 * math.Pi * float64(j) / m
            y := [3]float64{r * math.Cos(phi), r * math.Sin(phi), z}
            s += f(y) * Legendre(l, x[0]*y[0]+x[1]*y[1]+x[2]*y[2])
        }
        return s / m
    }
    return float64(2*l+1) / 2 * simpson(circle, -1, 1, 400)
}
```

::: example ex:pewe-lamp (Una palla bianca sotto una lampada)
Una lampada distante sopra una palla bianca dà la luminosità $f = \max(0, z)$. Il programma trova le parti $f_0 = \frac14$, $f_1 = \frac12z$, $f_2 = \frac5{16}P_2(z)$, $f_3 = 0$ e $f_4 = -\frac3{32}P_4(z)$. Il quadrato di $P_l(z)$ ha media $1/(2l + 1)$. Quindi $f_0 + f_1 + f_2$ ha norma quadrata $\frac1{16} + \frac1{12} + \frac5{256} = \frac{127}{768}$. Per $f$ essa vale $\frac16$. Quindi nove coordinate contengono $\frac{127}{128}$ della norma quadrata, cioè il $99{,}2\%$.
:::

::: check chk:pewe-frobenius
1. Quali $V_m$ compaiono in $L^2(SU(2)/T)$ per il sottogruppo diagonale $T$, e con quale molteplicità?
2. Sia $H = \{e\}$. Che cosa dice il teorema su $L^2(G)$?
3. Con quale molteplicità compare $V_{2l}$ in $L^2(SO(3)/D)$, dove $D$ ha quattro elementi: l'identità e i rotazioni di mezzo giro attorno ai tre assi?
:::
