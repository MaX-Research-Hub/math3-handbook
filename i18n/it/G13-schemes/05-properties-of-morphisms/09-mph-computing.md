---
title: Immagini al calcolatore e teorema principale di Zariski
source: content/G13-schemes/05-properties-of-morphisms/09-mph-computing.md
source_hash: "f375d849"
translator: agent
reviewed_by: ""
---

## Un passo di eliminazione

Un morfismo di schemi affini di tipo finito su un campo $k$ è una proiezione. Sia $X = \operatorname{Spec} k[x_1, \dots, x_n]/I_0$ e sia $f : X \to \mathbb{A}^m_k$ dato dai polinomi $f_1, \dots, f_m$. Sia $I \subseteq k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$ l'ideale generato da $I_0$ e da tutti i $y_i - f_i$. Allora $k[x, y]/I \cong k[x]/I_0$ e $f$ diventa la proiezione $\pi : V(I) \to \operatorname{Spec} k[y]$. Quindi vogliamo determinare $\pi(V(I))$ per un ideale $I$ di $k[x, y]$.

L'eliminazione trova la chiusura dell'immagine, ma non ci dice quali punti della chiusura sono raggiunti. I coefficienti iniziali della [[groebner-basis|base di Gröbner]] dicono di più. Per un polinomio $g \in k[x, y]$ che contiene qualche $x_i$, sia $c_g \in k[y]$ il coefficiente del monomio di grado massimo in $x$.

::: proposition prop:mph-image-step (Coefficienti iniziali e immagine) {lean="none: the proof is long and is left to a later pass"}
Sia $I \ne (1)$ un ideale di $k[x, y]$ e sia $G$ la sua base di Gröbner ridotta nell'ordine lessicografico con $x_1 > \dots > x_n > y_1 > \dots > y_m$. Sia $G' = G \cap k[y]$, sia $J = (G') \subseteq k[y]$ e sia $h$ il prodotto dei $c_g$ per $g \in G \setminus G'$. Allora
$$ V(J) \cap D(h) \subseteq \pi(V(I)) \subseteq V(J) . $$ {#eq:mph-image-step}
Nessun $c_g$ appartiene a $I$.
:::

::: proof
Per il @thm:grob-elimination si ha $J = I \cap k[y]$ e $G'$ è una base di Gröbner di $J$. Questo dà l'inclusione destra. Sia $A = k[y]/J$ e $B = k[x, y]/I$. Sia $M$ l'insieme dei monomi in $x$ non divisibili per il monomio iniziale in $x$ di alcun $g \in G \setminus G'$. Nessuno di questi è $1$, quindi $1 \in M$. Mostriamo che $B_h$ è un $A_h$-modulo libero con base $M$. Allora $B \otimes_{k[y]} \kappa(P) \ne 0$ per ogni punto $P \in V(J) \cap D(h)$, e questa è l'inclusione sinistra.

*$M$ genera.* In $B_h$ ogni $c_g$ è invertibile. Quindi $g = 0$ esprime un multiplo del suo monomio iniziale in $x$ come combinazione di monomi più piccoli. L'ordine lessicografico è un buon ordine, quindi questo processo termina.

*$M$ è indipendente.* Una relazione su $A_h$, moltiplicata per una potenza di $h$, dà $F = \sum_\alpha c_\alpha x^\alpha \in I$ con $c_\alpha \in k[y]$ e $x^\alpha \in M$. Sostituisci ogni $c_\alpha$ col suo resto nella divisione per $G'$. Questo modifica $F$ di un elemento di $I$. Se $F \ne 0$, allora il suo monomio iniziale è $y^\beta x^\alpha$, dove $y^\beta$ è il monomio iniziale di $c_\alpha$, ed è divisibile per il monomio iniziale di qualche $g \in G$. Per $g \in G'$ ciò contraddice il fatto che $c_\alpha$ sia un resto. Per $g \notin G'$ contraddice $x^\alpha \in M$. Quindi $F = 0$ e tutti i vecchi $c_\alpha$ stanno in $J$.

*L'ultima affermazione.* La base è ridotta, quindi nessun termine di $g$ è divisibile per il monomio iniziale di un altro elemento. Quindi $c_g$ è il proprio resto nella divisione per $G'$. Non è $0$, quindi $c_g \notin J$.
:::

Su $D(h)$ conosciamo la risposta. Sul resto un $c_g$ si annulla e lo aggiungiamo all'ideale. Questa è l'induzione del @thm:mph-chevalley, con insiemi espliciti.

::: algorithm alg:mph-image (L'immagine di un'applicazione affine)
*Input:* generatori di un ideale $I$ di $k[x, y]$. *Output:* insiemi localmente chiusi la cui unione è $\pi(V(I))$.

1. Calcola la base di Gröbner ridotta $G$ di $I$. Se $G = \{1\}$, non restituire nulla.
2. Trova $G'$ e i $c_g$ come nella @prop:mph-image-step. Metti da parte l'insieme dei punti dove $G'$ si annulla e nessun $c_g$ si annulla.
3. Per ogni $c_g$ non costante, applica l'algoritmo a $I + (c_g)$ e metti da parte ciò che restituisce.
:::

*Perché è corretto.* Sia $P \in \pi(V(I))$. Se nessun $c_g$ si annulla in $P$, allora $P$ sta nell'insieme del passo 2. Altrimenti sta nell'immagine di $V(I + (c_g))$ per qualche $g$. L'algoritmo termina: in caso contrario, prendi un ideale massimale tra quelli per cui non termina. Tutti gli ideali del passo 3 sono più grandi, quindi per essi termina, una contraddizione.

```go file=examples/G13/images/images.go region=image
// Image returns pieces with the union f(V(fs)), where f is the projection to the coordinates after the first n.
func Image(n int, fs []groebner.Poly) []Piece {
    g := groebner.Order(groebner.Lex).Reduced(fs)
    var p Piece
    for _, f := range g {
        c := leading(n, f)
        switch {
        case constant(f[0].E): // the ideal is (1)
            return nil
        case constant(f[0].E[:n]): // f has no x
            p.Closed = append(p.Closed, f)
        case !constant(c[0].E):
            p.Open = append(p.Open, c)
        }
    }
    out := []Piece{p}
    for _, c := range p.Open {
        out = append(out, Image(n, append(slices.Clone(g), c))...)
    }
    return out
}
```

Per $(x, y) \mapsto (x, xy)$ l'ideale è $(u - x, v - xy)$. La base di Gröbner è $\{x - u,\ yu - v\}$ con coefficienti iniziali $1$ e $u$. Quindi il primo insieme è $D(u)$. La seconda chiamata ha la base $\{x, u, v\}$ e dà $V(u, v)$. Questo è l'insieme dell'@eq:mph-opening-image.

Il programma calcola su $\mathbb{Q}$ e per $\mathbb{F}_p$ riduce i pezzi modulo $p$. Questo è corretto per tutti tranne un numero finito di $p$, poiché le basi di Gröbner, che sono in numero finito, si riducono a basi di Gröbner modulo quasi tutti i $p$. Per i primi nella @sec:mph-opening e nell'@exr:mph-count-images il conteggio delle coppie lo conferma.

## Contare al calcolatore

I numeri $N_d$ di punti chiusi si ricavano dai numeri di punti a valori nei campi finiti.

::: algorithm alg:mph-closed-points (Punti chiusi di ogni grado)
*Input:* i numeri $|X(\mathbb{F}_{q^i})|$ per $i = 1, \dots, n$. *Output:* $N_1, \dots, N_n$.

1. Per $i = 1, \dots, n$ sottrai da $|X(\mathbb{F}_{q^i})|$ tutti i $d\,N_d$ con $d \mid i$ e $d < i$, e dividi per $i$. Il risultato è $N_i$.
:::

Questa è l'@eq:mph-count, risolta rispetto a $N_i$. Per la retta su $\mathbb{F}_2$ il programma confronta il risultato con un elenco di tutti i polinomi irriducibili, ed entrambi danno $2, 1, 2, 3, 6$. Per la circonferenza su $\mathbb{F}_7$ esamina tutte le coppie sui campi con $7$, $49$ e $343$ elementi. Trova $8$, $48$ e $344$ soluzioni, quindi $N_1, N_2, N_3 = 8, 20, 112$.

## I morfismi quasifiniti sono pezzi aperti di morfismi finiti

La proiezione dell'iperbole sulla retta è quasifinita e non finita. Ma è un pezzo aperto di un morfismo finito, l'identità della retta. Ogni morfismo quasifinito è di questo tipo? La risposta è una forma generale di un teorema di Zariski. Richiede che $f$ sia *separato*. Il Capitolo 6 definisce questa parola. Esclude schemi come la retta con due origini.

::: theorem thm:mph-zariski (Teorema principale di Zariski) {lean="none: Mathlib has Zariski's main theorem in a local form, but not the factorization into an open immersion and a finite morphism"}
Sia $Y$ uno schema noetheriano e $f : X \to Y$ un morfismo separato e quasifinito. Allora esistono un'immersione aperta $j : X \to \overline{X}$ e un morfismo finito $g : \overline{X} \to Y$ con $f = g \circ j$.
:::

Non dimostriamo il **teorema principale di Zariski** in questo capitolo. È [@grothendieck1966, Theorem 8.12.6]. Quindi un morfismo separato e quasifinito è tanto vicino a un morfismo finito quanto un aperto è allo spazio intero. L'@exr:mph-bijective e le normalizzazioni dell'ultima sezione sono esempi finiti.

::: check chk:mph-computing
1. Applica a mano l'@alg:mph-image all'inclusione dell'iperbole, $I = (xu - 1)$ in $k[x, u]$.
2. Quale insieme trova per primo l'@alg:mph-image per $(x, y) \mapsto (x, x^2y)$?
3. Sia $X$ la retta priva del punto $1$, con il morfismo nel nodo dell'@ex:mph-cusp-node, per $2 \ne 0$ in $k$. Dimostra che è biiettivo. Trova $\overline{X}$ nel @thm:mph-zariski.
4. Usa l'@alg:mph-closed-points per trovare $N_4$ per il piano su $\mathbb{F}_2$.
:::
