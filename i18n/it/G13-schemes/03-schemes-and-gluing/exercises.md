---
title: Esercizi
source: content/G13-schemes/03-schemes-and-gluing/exercises.md
source_hash: "064b65bf"
translator: agent
reviewed_by: ""
---

::: exercise exr:schm-closed-points-p1 {level=1}
Trova tutti i punti chiusi $x$ di $\mathbb{P}^1$ su $\mathbb{F}_2$ con $[\kappa(x) : \mathbb{F}_2] \le 3$. Quanti morfismi $\operatorname{Spec}\mathbb{F}_8 \to \mathbb{P}^1_{\mathbb{F}_2}$ esistono, e quali punti hanno come immagine?
:::

::: exercise exr:schm-z9 {level=1}
Elenca i punti di $\mathbb{P}^1_{\mathbb{Z}}(\mathbb{Z}/9)$. Quanti di essi si riducono a ciascun punto su $\mathbb{F}_3$?
:::

::: exercise exr:schm-disjoint {level=1}
Siano $X$ e $Y$ schemi.

1. Trova le funzioni globali sull'unione disgiunta $X \sqcup Y$.
2. Dimostra che $X \sqcup Y$ è affine esattamente quando $X$ e $Y$ sono entrambi affini.
:::

::: exercise exr:schm-axes {level=1}
Trova i punti generici delle componenti irriducibili di $\operatorname{Spec} k[x, y]/(xy)$ per un campo $k$, e gli anelli locali in questi punti. Fai lo stesso per $\operatorname{Spec}\mathbb{Z}[x]/(6x)$.
:::

::: exercise exr:schm-sections-meet {level=2}
1. Dove si intersecano le sezioni $1$ e $7$ di $\mathbb{P}^1_{\mathbb{Z}}$?
2. Dimostra che nessuna sezione di $\mathbb{P}^1_{\mathbb{Z}}$ evita tutte e tre le sezioni $0$, $1$ e $\infty$.
3. Trova tutti i numeri $t \in \mathbb{Q}$ la cui sezione non interseca nessuna di $0$, $1$ e $\infty$ sopra un primo $p \ne 2$.
:::

::: exercise exr:schm-open-noetherian {level=2}
Dimostra che ogni sottoschema aperto di uno schema noetheriano è noetheriano. Dai un esempio di uno schema quasicompatto con un sottoschema aperto che non è quasicompatto.
:::

::: exercise exr:schm-quasi-compact {level=2}
Dimostra che uno schema è quasicompatto esattamente quando è un'unione finita di aperti affini. Deduci che $X_f$ è quasicompatto quando $X$ è uno schema quasicompatto e $f \in \Gamma(X, \mathcal{O}_X)$.
:::

::: exercise exr:schm-local-maps {level=2}
1. Sia $R$ un anello locale e $X$ uno schema. Dimostra che i morfismi $\operatorname{Spec} R \to X$ sono in biiezione con le coppie $(x, \varphi)$ formate da un punto $x \in X$ e un omomorfismo locale $\varphi : \mathcal{O}_{X,x} \to R$.
2. Sia $X$ la retta con due origini su un campo $k$. Trova un morfismo $\operatorname{Spec}(k \times k) \to X$ la cui immagine non è contenuta in alcun aperto affine.
:::

::: exercise exr:schm-noetherian-qs {level=2}
Dimostra che ogni schema localmente noetheriano è quasiseparato. L'intersezione di due aperti affini di uno schema noetheriano è sempre affine?
:::

::: exercise exr:schm-two-origins-plane {level=3}
Sia $S$ un anello di polinomi su un campo in $n \ge 2$ variabili, oppure in infinite variabili $x_1, x_2, \dots$, e sia $o$ il punto dell'ideale generato da tutte le variabili. Sia $X$ lo schema incollato da due copie di $\operatorname{Spec} S$ lungo $\operatorname{Spec} S \setminus \{o\}$ con l'identità.

1. Dimostra che $X$ è quasiseparato quando le variabili sono in numero finito.
2. Dimostra che $X$ non è quasiseparato quando le variabili sono in numero infinito.
3. Dimostra che l'@eq:schm-qcqs è un isomorfismo per questo $X$ e per ogni $f$, in entrambi i casi. Quindi la condizione nel @lem:schm-qcqs è sufficiente ma non necessaria.
:::

::: exercise exr:schm-stalks {level=3}
1. Dimostra che uno schema è ridotto esattamente quando tutte le sue spighe sono ridotte.
2. Dai un esempio di uno schema che non è integro, le cui spighe sono tutte campi.
3. Sia $X$ uno schema noetheriano, connesso e non vuoto, le cui spighe sono tutte domini. Dimostra che $X$ è integro.
:::

::: exercise exr:schm-no-qc {level=3}
Sia $k$ un campo.

1. Sia $X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]/(t^n)$ e $f = (t, t, \dots)$. Dimostra che la parte 1 del @lem:schm-qcqs non vale per $X$ e $f$.
2. Sia $X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]$ e $f = (t, t, \dots)$. Dimostra che la parte 2 del lemma non vale, mentre la parte 1 vale.
:::

::: exercise exr:schm-class-group {level=3}
Sia $B = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ e $\bar{w} = 1 - \sqrt{-5}$, quindi $w\bar{w} = 6$.

1. Dimostra che il vettore $(2, w)$ su $D(2)$ e il vettore $(\bar{w}, 3)$ su $D(3)$ definiscono un morfismo $h : \operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$.
2. Dimostra che $h$ non è della forma $[a]$ per un vettore unimodulare $a \in B^2$. Usa il fatto che l'ideale $(2, w)$ non è principale (@prop:dede-class-z-sqrt-5).
:::

::: exercise exr:schm-finite-not-affine {level=3}
Siano $R_1$ e $R_2$ anelli di valutazione discreta con lo stesso campo delle frazioni $K$. Incolla $\operatorname{Spec} R_1$ e $\operatorname{Spec} R_2$ lungo il punto aperto $\operatorname{Spec} K$ con l'identità di $K$. Il risultato $X$ ha tre punti. Dimostra che $X$ è affine esattamente quando $R_1 \ne R_2$. Suggerimento: per $R_1 \ne R_2$ trova una funzione che vale $0$ in un punto chiuso e $1$ nell'altro.
:::

::: exercise exr:schm-origins-automorphisms {level=3}
Sia $X$ la retta con due origini su un campo $k$. Dimostra che il gruppo degli automorfismi di $X$ per cui il pullback delle funzioni è $k$-lineare è $k^\times \times \mathbb{Z}/2$.
:::

::: exercise exr:schm-no-closed-point {level=4 source=schwede2005}
1. Dimostra che ogni schema quasicompatto non vuoto ha un punto chiuso.
2. Sia $k$ un campo, $K = k(x_1, x_2, \dots)$, e sia $G$ il gruppo delle successioni di interi con un numero finito di componenti non nulle. Ordina $G$ lessicograficamente: $\alpha > 0$ se la prima componente non nulla di $\alpha$ è positiva. Costruisci una valutazione $v : K^\times \to G$ per cui $v(x_i)$ sia l'$i$-esimo vettore unitario.
3. Sia $V$ l'anello di valutazione di $v$ e $\mathfrak{m}$ il suo ideale massimale. Dimostra che lo schema $\operatorname{Spec} V \setminus \{\mathfrak{m}\}$ è non vuoto e non ha punti chiusi.
:::

::: exercise exr:schm-count {level=2 compute=true}
1. Usa l'@alg:schm-points per contare i punti di $\mathbb{P}^1$ e $\mathbb{P}^2$ su $\mathbb{Z}/m$ per ogni $m \le 100$, e confronta con la @prop:schm-counts.
2. Per quale $m \le 100$ la retta $\mathbb{P}^1$ ha il maggior numero di punti su $\mathbb{Z}/m$?
3. Trova tutti gli $m$ per cui $\mathbb{P}^1$ ha esattamente $12$ punti su $\mathbb{Z}/m$. Perché basta cercare fino a $m = 11$?
:::

::: exercise exr:schm-lean {level=2 lean=true}
Sia $U$ un aperto affine di uno schema $X$ con $U = X$ come insiemi. Dimostra in Lean che $X$ è uno schema affine.
:::

::: lean exr:schm-lean
:::

## Approfondimenti

1. Una varietà è incollata da aperti di $\mathbb{R}^n$, e tutte le sue carte si assomigliano. Che cosa sostituisce la dimensione di una carta per uno schema? Quali fatti sulle carte non valgono più?
2. I punti di uno schema, i punti con valori in un campo e i punti con valori in tutti gli anelli sono tre risposte alla domanda «che cos'è un punto?». Quando serve ciascuna di queste nozioni?
3. Perché chiediamo un anello locale nel @thm:schm-local-points? Discuti cosa misurano le unità $v_{ij}$ sulle intersezioni.

Progetto: incolla due rette affini su $\mathbb{Z}$ lungo $D(t^2 - t)$ e $D(u^2 - u)$ in tutti i modi che trovi. Trova le funzioni globali di ciascun risultato, e stabilisci quali risultati sono isomorfi.
