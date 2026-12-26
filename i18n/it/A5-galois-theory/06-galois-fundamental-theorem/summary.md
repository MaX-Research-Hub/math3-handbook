---
title: Riepilogo
source: content/A5-galois-theory/06-galois-fundamental-theorem/summary.md
source_hash: "18e8f3a2"
translator: agent
reviewed_by: ""
---

- Il gruppo di Galois $\operatorname{Gal}(L/K)$ di un'estensione finita è il suo gruppo di $K$-automorfismi (@def:ftgt-galois-group). Il gruppo $\operatorname{Gal}(f)$ di un polinomio separabile è il gruppo del suo campo di spezzamento e agisce fedelmente sulle radici (@def:ftgt-poly-group). Le radici di un fattore irriducibile formano un'orbita, quindi $f$ è irriducibile esattamente quando l'azione è transitiva, e allora $\deg f$ divide $\lvert\operatorname{Gal}(f)\rvert$ (@prop:ftgt-transitive).
- Gli esempi che seguiamo sono $V_4$ per $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $S_3$ per $\mathbb{Q}(\sqrt[3]{2}, \omega)$, il gruppo ciclico di ordine $n$ per $\mathbb{F}_{p^n}/\mathbb{F}_p$ e $(\mathbb{Z}/7)^\times$ per $\mathbb{Q}(\zeta_7)$ (@ex:ftgt-four-groups).
- Il campo fisso $L^H$ di un gruppo $H$ di automorfismi è l'insieme degli elementi fissati da ogni $h \in H$ (@def:ftgt-fixed-field). Caratteri distinti di un gruppo a valori in un campo sono linearmente indipendenti (@thm:ftgt-dedekind). Per un gruppo finito $H$, $[L : L^H] = \lvert H\rvert$ e $\operatorname{Gal}(L/L^H) = H$ (@thm:ftgt-artin).
- Un'estensione finita è di Galois quando è normale e separabile (@def:ftgt-galois-extension). Ciò avviene esattamente quando $L$ è il campo di spezzamento di un polinomio separabile, quando $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ e quando il campo fisso di $\operatorname{Aut}(L/K)$ è $K$ (@thm:ftgt-galois-equiv). Il polinomio minimo di $\alpha$ è il prodotto di $x - \sigma(\alpha)$ lungo la sua orbita (@prop:ftgt-orbit-minpoly). $L/E$ è di Galois per ogni campo intermedio $E$ (@prop:ftgt-galois-over-intermediate).
- Il teorema fondamentale: per $L/K$ finita di Galois con gruppo $G$, le applicazioni $H \mapsto L^H$ ed $E \mapsto \operatorname{Gal}(L/E)$ sono biiezioni inverse che invertono l'inclusione. $[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$ e $[E : K]$ è l'indice. $E/K$ è di Galois esattamente quando $\operatorname{Gal}(L/E)$ è normale in $G$, e allora $\operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E)$ (@thm:ftgt-fundamental). Campi coniugati corrispondono a sottogruppi coniugati (@prop:ftgt-conjugate-fields).
- Un generatore di $L^H$ è una somma orbitale, cioè la somma dei valori distinti $h(\alpha)$ per $h \in H$, di un opportuno $\alpha$, verificato tramite il grado del suo polinomio minimo (@alg:ftgt-fixed-generator). $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ha cinque campi intermedi (@prop:ftgt-v4) e $\mathbb{Q}(\sqrt[3]{2}, \omega)$ ne ha sei, di cui $\mathbb{Q}(\omega)$ è l'unico che sta strettamente tra $\mathbb{Q}$ e $L$ ed è di Galois su $\mathbb{Q}$ (@prop:ftgt-s3).
- Il campo di spezzamento di $x^4 - 2$ ha grado 8 e gruppo $D_4$, che agisce sul quadrato delle radici. I suoi dieci sottogruppi danno dieci campi, tra cui $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(i)$, $\mathbb{Q}(i\sqrt 2)$, $\mathbb{Q}(\sqrt[4]{2})$ e $\mathbb{Q}((1 + i)\sqrt[4]{2})$ (@prop:ftgt-d4).
- Ogni polinomio a coefficienti complessi non costante ha una radice complessa (@thm:ftgt-fta). La dimostrazione usa un 2-sottogruppo di Sylow, le radici reali dei polinomi reali di grado dispari e le radici quadrate in $\mathbb{C}$.
- Un elemento algebrico $z \in \mathbb{C}$ è costruibile esattamente quando il campo di spezzamento del suo polinomio minimo ha grado una potenza di 2 (@thm:ftgt-constructible-2group).
- Per $L/K$ di Galois e un qualsiasi $F$, $\operatorname{Gal}(LF/F) \cong \operatorname{Gal}(L/L \cap F)$. Quando anche $F/K$ è di Galois, $\operatorname{Gal}(LF/K)$ si immerge nel prodotto dei due gruppi, e lo riempie esattamente quando $L \cap F = K$ (@prop:ftgt-compositum).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Gal}(.)$ | il gruppo di Galois di un'estensione $L/K$, come $\operatorname{Gal}(L/K)$, oppure di un polinomio separabile $f$, come $\operatorname{Gal}(f)$ | @sec:ftgt-group |
| $L^{H}$ | il campo fisso di un gruppo $H$ di automorfismi di un campo $L$ | @sec:ftgt-fixed |
