---
title: Rappresentazioni indotte
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/02-indr-induced.md
source_hash: "772762ed"
translator: agent
reviewed_by: ""
---

Sia $\sigma: H \to \mathrm{GL}(W)$ una rappresentazione di $H$. Nella @def:hadj-induced-module abbiamo costruito il modulo indotto $\operatorname{Ind}_H^G W = \mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$. In questa sezione scriviamo le sue matrici e poi determiniamo il suo carattere senza usare affatto le matrici.

## Matrici a blocchi

Scegliamo dei rappresentanti $g_1, \dots, g_t$ delle classi laterali sinistre di $H$, in modo che $G = g_1H \cup \dots \cup g_tH$ e $t = [G : H]$. In A6 abbiamo dimostrato che
$$ \operatorname{Ind}_H^G W = \bigoplus_{i=1}^t g_i \otimes W, \qquad \dim \operatorname{Ind}_H^G W = [G : H]\dim W. $$
Per $g \in G$ e per ogni $i$, scriviamo $gg_i = g_jh$ con $h \in H$. Allora $g(g_i \otimes w) = g_j \otimes \sigma(h)w$. Quindi $g$ manda la copia $g_i \otimes W$ nella copia $g_j \otimes W$ e vi agisce tramite $\sigma(h)$.

Scegliamo una base di $W$ e usiamo le copie di questa base nei $t$ addendi. La matrice $\rho(g)$ di $g$ su $\operatorname{Ind}W$ è allora una matrice $t \times t$ a blocchi, con ogni blocco di dimensione $\dim W$. Sia $\sigma^{\circ}$ la funzione su $G$ che coincide con $\sigma$ su $H$ e con la matrice nulla fuori da $H$. L'elemento $g_j^{-1}gg_i$ appartiene a $H$ esattamente quando $gg_iH = g_jH$. Quindi il blocco in riga $j$ e colonna $i$ è
$$ \rho(g)_{ji} = \sigma^{\circ}(g_j^{-1}gg_i). $$
Ogni colonna di blocchi ha esattamente un blocco non nullo, e lo stesso vale per ogni riga. Se $\dim W = 1$, allora $\rho(g)$ è una matrice di permutazione con gli elementi $1$ sostituiti da valori di $\sigma$.

## Da $C_3$ a $S_3$

Sia $H = C_3 = \langle r \rangle$ in $S_3$, con $r = (1\ 2\ 3)$, e sia $W$ la retta con $\sigma(r) = \omega$, il carattere $\lambda$ della Sezione 5.1. Prendiamo $g_1 = 1$ e $g_2 = s = (1\ 2)$. Poiché $s^{-1}rs = r^2$, l'elemento $r$ manda $g_1$ in $g_1 \cdot r$ e $s$ in $s \cdot r^2$. L'elemento $s$ scambia le due classi laterali. Quindi
$$ \rho(r) = \begin{pmatrix} \omega & 0 \\ 0 & \omega^2 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
La @fig:indr-blocks mostra le sei matrici. Le loro tracce sono $2$ in $1$, $-1$ in $r$ e $r^2$, e $0$ nelle tre riflessioni. Questo è il carattere $\chi = 2, 0, -1$ del piano. Quindi la rappresentazione indotta $\operatorname{Ind}_{C_3}^{S_3}\lambda$ è il piano del triangolo ed è irriducibile.

::: figure fig:indr-blocks {fig=a8-indr-blocks width=0.95}
Le sei matrici di $\operatorname{Ind}_{C_3}^{S_3}\lambda$, con $\lambda(r) = \omega$, nella base $1 \otimes 1$, $s \otimes 1$. Le rotazioni danno matrici diagonali e le riflessioni danno matrici con diagonale nulla. Gli elementi colorati sono i blocchi diagonali non nulli, e il numero sotto ogni matrice è la sua traccia.
:::

## Il carattere di una rappresentazione indotta

Nella traccia di $\rho(g)$ contano solo i blocchi diagonali. Il blocco in riga $i$ e colonna $i$ è $\sigma^{\circ}(g_i^{-1}gg_i)$. Sia $\psi$ il carattere di $W$ e sia $\psi^{\circ}$ la funzione che coincide con $\psi$ su $H$ e con $0$ fuori da $H$. Allora
$$ \chi_{\operatorname{Ind}W}(g) = \sum_{i=1}^t \psi^{\circ}(g_i^{-1}gg_i). $$
Se sostituiamo $g_i$ con $g_ih$ con $h \in H$, il termine non cambia, poiché $\psi^{\circ}(h^{-1}yh) = \psi^{\circ}(y)$ per ogni $y \in G$. Quindi possiamo sommare su tutto $G$ e dividere per $|H|$. Il risultato ha senso per ogni funzione di classe su $H$.

::: definition def:indr-induced-character (Funzione di classe indotta)
Sia $\psi$ una funzione di classe su $H$ e sia $\psi^{\circ}$ la funzione su $G$ che coincide con $\psi$ su $H$ e con $0$ fuori da $H$. La **funzione di classe indotta** è
$$ \operatorname{Ind}_H^G \psi(g) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}gx). $$
Se $\psi$ è un carattere di $H$, allora $\operatorname{Ind}_H^G\psi$ si chiama **carattere indotto**.
:::

::: lean def:indr-induced-character
:::

::: theorem thm:indr-induced-character (Il carattere di una rappresentazione indotta) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
Sia $W$ una rappresentazione di $H$ con carattere $\psi$.

1. La rappresentazione $\operatorname{Ind}_H^G W$ ha carattere $\operatorname{Ind}_H^G \psi$.
2. Per ogni funzione di classe $\psi$ su $H$, $\operatorname{Ind}_H^G \psi$ è una funzione di classe su $G$, e $\operatorname{Ind}_H^G$ è lineare.
3. Sia $C$ la classe di $g$ in $G$. Allora
$$ \operatorname{Ind}_H^G \psi(g) = \frac{|G|}{|H|\,|C|}\sum_{h \in C \cap H}\psi(h). $$
In particolare, $\operatorname{Ind}\psi(1) = [G : H]\psi(1)$ e $\operatorname{Ind}\psi(g) = 0$ quando nessun coniugato di $g$ appartiene a $H$.
:::

::: proof
Il punto 1 è il calcolo qui sopra. Per il punto 2, sia $y \in G$. La sostituzione $x \mapsto yx$ è una biiezione di $G$, quindi
$$ \operatorname{Ind}\psi(ygy^{-1}) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}ygy^{-1}x) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}((y^{-1}x)^{-1}g(y^{-1}x)) = \operatorname{Ind}\psi(g). $$
La linearità segue dalla formula, poiché l'applicazione $\psi \mapsto \psi^{\circ}$ è lineare.

Per il punto 3, $G$ agisce su $C$ per coniugio e lo stabilizzatore di $g$ è il suo centralizzatore $C_G(g)$. Per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer), $|C_G(g)| = |G|/|C|$. L'applicazione $x \mapsto x^{-1}gx$ manda $G$ su $C$ e assume ogni valore $|C_G(g)|$ volte. Quindi
$$ \sum_{x \in G}\psi^{\circ}(x^{-1}gx) = \frac{|G|}{|C|}\sum_{c \in C}\psi^{\circ}(c) = \frac{|G|}{|C|}\sum_{h \in C \cap H}\psi(h). $$
Dividiamo per $|H|$. Per $g = 1$ si ha $C = \{1\}$ e la formula dà $|G|\psi(1)/|H|$.
:::

La formula delle classi ritrova l'esempio senza matrici. Per $r$, la classe è $C = \{r, r^2\}$ e $C \cap H = C$. Quindi $\operatorname{Ind}\lambda(r) = \frac{6}{3 \cdot 2}(\omega + \omega^2) = -1$. Nessuna riflessione appartiene a $H$, quindi $\operatorname{Ind}\lambda$ vale $0$ sulle riflessioni.

Per un secondo esempio, sia $H = C_2 = \{1, s\}$ e sia $\varepsilon$ il suo carattere non banale. La classe di $s$ ha tre elementi e solo $s$ appartiene a $H$. Quindi
$$ \operatorname{Ind}_{C_2}^{S_3}\varepsilon = 3, \ \tfrac{6}{2 \cdot 3}(-1), \ 0 = 3, -1, 0 = \operatorname{sgn} + \chi. $$
Qui il carattere indotto è riducibile. La Sezione 5.3 mostra come prevederlo.

## Calcolo di un carattere indotto

La formula delle classi richiede una passata sugli elementi di $G$, per trovare quelli in $H$. Il pacchetto `examples/A8/induce` la usa, con le classi e i valori esatti del pacchetto `examples/A8/characters` del Capitolo 3.

::: algorithm alg:indr-induce (Carattere indotto)
Ingressi: le classi di $G$ con le loro dimensioni, un sottogruppo $H$ con le sue classi e una funzione di classe $\psi$ su $H$. Output: $\operatorname{Ind}_H^G\psi$ sulle classi di $G$.

1. Inizia con il valore $0$ per ogni classe di $G$.
2. Per ogni $x \in G$ che appartiene a $H$, aggiungi $\psi(x)$ al valore della classe di $x$ in $G$.
3. Moltiplica il valore di ogni classe $C$ per $|G|/(|H|\,|C|)$ e restituisci i valori.
:::

```go file=examples/A8/induce/induce.go region=induce
ind := make([]characters.Cyc, len(cl.Rep))
for c := range ind {
    ind[c] = characters.Int(psi[0].M, 0)
}
for x, j := range in {
    if j >= 0 {
        ind[cl.Of[x]] = ind[cl.Of[x]].Add(psi[clH.Of[j]])
    }
}
g, h := len(cl.G.Elems), len(clH.G.Elems)
for c := range ind {
    ind[c] = ind[c].Scale(big.NewRat(int64(g), int64(h*cl.Size[c])))
}
return ind
```

Qui `in[x]` è l'indice di $x \in G$ in $H$, oppure $-1$ quando $x \notin H$. Il costo è una passata su $G$. I test calcolano i caratteri indotti da $C_3$ a $S_3$ e quelli della Sezione 5.5.

## Induzione per passi

::: proposition prop:indr-transitivity (Induzione per passi) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
Siano $K \le H \le G$ e sia $\varphi$ una funzione di classe su $K$. Allora $\operatorname{Ind}_H^G\operatorname{Ind}_K^H\varphi = \operatorname{Ind}_K^G\varphi$.
:::

::: proof
Sia $\varphi' = \operatorname{Ind}_K^H\varphi$. Per $y \in G$,
$$ (\varphi')^{\circ}(y) = \frac{1}{|K|}\sum_{z \in H}\varphi^{\circ}(z^{-1}yz). $$
Per $y \in H$ questa è la definizione. Per $y \notin H$ entrambi i membri valgono $0$, poiché allora $z^{-1}yz \notin H$ e quindi $z^{-1}yz \notin K$. Perciò
$$ \operatorname{Ind}_H^G\varphi'(g) = \frac{1}{|H|\,|K|}\sum_{z \in H}\sum_{x \in G}\varphi^{\circ}((xz)^{-1}g(xz)). $$
Per ogni $z$ fissato, l'applicazione $x \mapsto xz$ è una biiezione di $G$. Quindi la somma interna è $\sum_{y \in G}\varphi^{\circ}(y^{-1}gy)$ per ciascuno dei $|H|$ valori di $z$, e il risultato è $\frac{1}{|K|}\sum_y \varphi^{\circ}(y^{-1}gy) = \operatorname{Ind}_K^G\varphi(g)$.
:::

Anche i moduli coincidono: $\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$ (@exr:indr-transitivity-modules). Per i caratteri delle rappresentazioni, ciò segue anche dalla proposizione e dal @cor:chor-determines.

## Il carattere banale

::: proposition prop:indr-induced-perm (Induzione del carattere banale) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
La rappresentazione $\operatorname{Ind}_H^G 1$ è la rappresentazione di permutazione di $G$ sull'insieme $G/H$ delle classi laterali sinistre. Il valore del suo carattere in $g$ è $|\{xH : gxH = xH\}|$, il numero delle classi laterali fissate da $g$.
:::

::: proof
Per $W = \mathbb{C}$ con l'azione banale, $\sigma^{\circ}(g_j^{-1}gg_i)$ vale $1$ quando $gg_iH = g_jH$ e $0$ altrimenti. Quindi $\rho(g)$ è la matrice della permutazione $g_iH \mapsto gg_iH$ delle classi laterali. La sua traccia è il numero delle classi laterali fissate.
:::

Questo è l'esempio iniziale. Le classi laterali di $\{1, (1\ 2)\}$ sono i vertici del triangolo e $\operatorname{Ind}_{C_2}^{S_3}1$ è il carattere $3, 1, 0$ di $S_3$ su $\{1, 2, 3\}$. Con $H = \{1\}$, le classi laterali sono gli elementi di $G$ e $\operatorname{Ind}_1^G 1$ è la rappresentazione regolare (@exr:indr-regular).

::: check chk:indr-induced
1. Sia $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ in $S_4$. Usa la formula delle classi per calcolare $\operatorname{Ind}_{V_4}^{S_4}1$ sulle cinque classi di $S_4$.
2. Sia $H$ normale in $G$. Dimostra che $\operatorname{Ind}_H^G\psi$ vale $0$ fuori da $H$ per ogni funzione di classe $\psi$ su $H$.
3. Un carattere irriducibile di grado $5$ può essere indotto da un sottogruppo di indice $2$?
:::
