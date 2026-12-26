---
title: Riepilogo
source: content/N7-functional-analysis/04-hahn-banach/summary.md
source_hash: "12532c82"
translator: agent
reviewed_by: ""
---

- Il problema dell'estensione chiede un funzionale limitato su $X$ che estenda un funzionale limitato $f$ su un sottospazio, con la stessa norma (@sec:hahn-examples). Nel piano l'estensione può essere unica oppure no, a seconda della norma (@ex:hahn-plane). Il limite su $c \subseteq \ell^\infty$ non ha un'estensione ovvia (@ex:hahn-limit).
- Un funzionale sublineare è subadditivo e omogeneo per fattori positivi (@def:hahn-sublinear). Un passo estende un funzionale $f \le p$ a una dimensione in più, con qualunque valore nell'intervallo $[a, b]$ (@prop:hahn-one-step), e l'@alg:hahn-one-step calcola l'intervallo per un $p$ poliedrale. Il lemma di Zorn dà il teorema di Hahn-Banach, un'estensione $F \le p$ a tutto $X$ (@thm:hahn-dominated). In uno spazio separabile l'assioma di scelta non serve (@prop:hahn-separable-case), e la forma complessa segue da quella reale (@thm:hahn-complex).
- Ogni funzionale limitato su un sottospazio si estende con la stessa norma, e ogni $x_0 \ne 0$ ha un funzionale normante (@thm:hahn-norming). Dunque il duale separa i punti, e $\lVert x \rVert$ è il massimo di $|f(x)|$ con $\lVert f \rVert \le 1$ (@cor:hahn-separates-points). La distanza da un sottospazio è un massimo sul suo annullatore (@prop:hahn-distance). I sottospazi di dimensione finita sono complementati (@prop:hahn-finite-complemented), e uno spazio con duale separabile è separabile (@prop:hahn-dual-separable).
- Il biduale $X^{**}$ è il duale del duale, e l'immersione canonica $J$ manda $X$ nel biduale con $(J x)(f) = f(x)$ (@def:hahn-bidual). $J$ conserva le norme (@prop:hahn-bidual-isometry). È suriettiva per $\ell^p$ con $1 < p < \infty$, ma non per $c_0$, il cui biduale è $\ell^\infty$ (@ex:hahn-bidual-c0). La chiusura di $J(X)$ è un completamento di $X$.
- Il funzionale di Minkowski $p_C$ di un insieme convesso assorbente $C$ è sublineare (@def:hahn-gauge, @prop:hahn-gauge). Per un $C$ aperto, $C = \{ p_C < 1 \}$. L'@alg:hahn-gauge calcola il funzionale di Minkowski di un poligono convesso.
- Un insieme convesso aperto e un insieme convesso disgiunto dal primo stanno dalle due parti di un iperpiano chiuso (@thm:hahn-separation-open). Un insieme chiuso e convesso e un insieme convesso compatto disgiunto dal primo si possono separare strettamente (@thm:hahn-separation-strict), quindi ogni insieme chiuso e convesso è un'intersezione di semispazi chiusi (@cor:hahn-closed-convex). Un sottospazio denso non si può separare da un punto (@ex:hahn-dense-subspace). L'@alg:hahn-separate trova una retta tra due insiemi finiti del piano.
- Un limite di Banach è un funzionale positivo su $\ell^\infty$ con $L(\mathbf{1}) = 1$ che è invariante per traslazioni (@def:hahn-banach-limit). I limiti di Banach esistono, e stanno tra $\liminf$ e $\limsup$ (@thm:hahn-banach-limit-exists). I quadrati hanno limite $0$ rispetto a ogni limite di Banach (@ex:hahn-squares). Il duale di $\ell^\infty$ è più grande di $\ell^1$ (@cor:hahn-ellinfty-dual).
- In $\mathbb{R}^n$ i teoremi di separazione dell'ottimizzazione convessa seguono dai punti più vicini. In uno spazio normato serve il teorema di Hahn-Banach, e alcuni non valgono in dimensione infinita.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p_C$ | il funzionale di Minkowski di un insieme $C$, $p_C(x) = \inf \{ t > 0 : x \in tC \}$ | @sec:hahn-minkowski |
| $X^{**}$ | il biduale di uno spazio normato $X$, il duale del suo duale | @sec:hahn-bidual |
| $J$ | l'immersione canonica di uno spazio normato $X$ nel suo biduale, $(Jx)(f) = f(x)$ | @sec:hahn-bidual |
