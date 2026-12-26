---
title: L'automorfismo di Frobenius
source: content/A5-galois-theory/05-finite-fields/05-ffld-frobenius.md
source_hash: "de48cbf0"
translator: agent
reviewed_by: ""
---

In A4 abbiamo incontrato l'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ come omomorfismo di anelli in caratteristica $p$. Su un campo finito è qualcosa di più: è un automorfismo, e le sue potenze sono tutti gli automorfismi.

## Il gruppo degli automorfismi è ciclico

::: definition def:ffld-frobenius (Automorfismo di Frobenius)
Sia $q = p^n$. L'**automorfismo di Frobenius** di $\mathbb{F}_q$ è l'applicazione $\operatorname{Fr} : \mathbb{F}_q \to \mathbb{F}_q$, $\operatorname{Fr}(a) = a^p$.
:::

::: lean def:ffld-frobenius
:::

Il nome è subito giustificato. $\operatorname{Fr}$ è un omomorfismo di anelli per la @prop:idom-frobenius-hom. È iniettiva, come ogni omomorfismo di campi (@prop:fext-hom-injective). Un'applicazione iniettiva di un insieme finito in sé è suriettiva. Fissa ogni elemento di $\mathbb{F}_p$, per il piccolo teorema di Fermat. Quindi $\operatorname{Fr}$ è un elemento di $\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$. Questo spiega anche perché i campi finiti sono perfetti (@thm:sepn-perfect-fields).

::: theorem thm:ffld-galois-cyclic (Gli automorfismi di un campo finito)
Sia $q = p^n$. Il gruppo $\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$ è ciclico di ordine $n$, generato da $\operatorname{Fr}$. Più in generale, se $m$ divide $n$, allora $\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_{p^m})$ è ciclico di ordine $n/m$, generato da $\operatorname{Fr}^m$.
:::

::: proof
La potenza $\operatorname{Fr}^k$ è l'applicazione $a \mapsto a^{p^k}$. Per la @prop:ffld-roots-xq, $\operatorname{Fr}^n(a) = a^{p^n} = a$ per ogni $a$, quindi $\operatorname{Fr}^n$ è l'identità. Se $\operatorname{Fr}^k$ fosse l'identità per un certo $0 < k < n$, allora tutti i $p^n$ elementi sarebbero radici di $x^{p^k} - x$, che ha al più $p^k$ radici. Quindi $\operatorname{Fr}$ ha ordine esattamente $n$.

D'altra parte, $\mathbb{F}_q$ è il campo di spezzamento di $x^q - x$, che ha radici distinte. Per il @thm:splf-aut-bound, $\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert \leq [\mathbb{F}_q : \mathbb{F}_p] = n$. Le $n$ potenze di $\operatorname{Fr}$ riempiono il gruppo.

Per la seconda affermazione, un automorfismo fissa $\mathbb{F}_{p^m}$ esattamente quando è $\operatorname{Fr}^k$ con $a^{p^k} = a$ per ogni $a \in \mathbb{F}_{p^m}$, cioè quando $m \mid k$. L'ultimo passaggio vale perché $\operatorname{Fr}$ ha ordine $m$ su $\mathbb{F}_{p^m}$, per la prima affermazione applicata a $\mathbb{F}_{p^m}$. Le potenze di $\operatorname{Fr}$ con $m \mid k$ formano il sottogruppo generato da $\operatorname{Fr}^m$, di ordine $n/m$.
:::

::: lean thm:ffld-galois-cyclic
:::

Quindi $\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert = [\mathbb{F}_q : \mathbb{F}_p]$, e per la @prop:sepn-aut-equality l'estensione $\mathbb{F}_q/\mathbb{F}_p$ è normale e separabile. Avremmo potuto vederlo direttamente: $\mathbb{F}_q$ è un campo di spezzamento, e $\mathbb{F}_p$ è perfetto. Il Capitolo 6 chiamerà un'estensione di questo tipo di Galois, e questo teorema dice che il suo gruppo di Galois è $\mathbb{Z}/n\mathbb{Z}$.

::: example ex:ffld-frob-f9 (Sul campo con nove elementi Frobenius è il coniugio)
In $\mathbb{F}_9 = \mathbb{F}_3[i]$, si ha $\operatorname{Fr}(a + bi) = (a + bi)^3 = a^3 + b^3i^3 = a - bi$, poiché $a^3 = a$, $b^3 = b$ e $i^3 = -i$. Quindi $\operatorname{Fr}$ si comporta come il coniugio complesso, e il suo campo fisso è $\mathbb{F}_3$. Il gruppo $\operatorname{Aut}(\mathbb{F}_9/\mathbb{F}_3)$ ha due elementi, l'identità e il coniugio, come $\operatorname{Aut}(\mathbb{C}/\mathbb{R})$.
:::

## Coniugati

I coniugati di un elemento sono le altre radici del suo polinomio minimo. Su un campo finito sono le sue immagini per le potenze di $\operatorname{Fr}$.

::: proposition prop:ffld-conjugates (Coniugati e applicazione di Frobenius) {lean="none: the proof is long and is left to a later pass"}
Sia $a \in \mathbb{F}_{p^n}$, e sia $d$ il più piccolo $k \geq 1$ tale che $a^{p^k} = a$. Allora:

1. gli elementi $a, a^p, a^{p^2}, \dots, a^{p^{d-1}}$ sono distinti;
2. il polinomio minimo di $a$ su $\mathbb{F}_p$ è $g = (x - a)(x - a^p)\cdots(x - a^{p^{d-1}})$, di grado $d$;
3. $\mathbb{F}_p(a) = \mathbb{F}_{p^d}$, e $d$ divide $n$.
:::

::: proof
1. Se $a^{p^i} = a^{p^j}$ con $0 \leq i < j < d$, applichiamo $\operatorname{Fr}^{n - i}$, usando $\operatorname{Fr}^n = \mathrm{id}$. Si ottiene $a = a^{p^{j-i}}$ con $0 < j - i < d$, in contraddizione con la scelta di $d$.
2. $\operatorname{Fr}$ permuta ciclicamente le $d$ radici di $g$, poiché $\operatorname{Fr}(a^{p^{d-1}}) = a^{p^d} = a$. Applicando quindi $\operatorname{Fr}$ a ogni coefficiente di $g$ si ottiene il prodotto degli stessi fattori in un ordine diverso, che è di nuovo $g$. Un coefficiente fissato da $\operatorname{Fr}$ è una radice di $x^p - x$, quindi appartiene a $\mathbb{F}_p$. Così $g \in \mathbb{F}_p[x]$ e $g(a) = 0$, quindi il polinomio minimo $m$ di $a$ divide $g$. Viceversa, ogni $a^{p^i}$ è una radice di $m$, poiché $m(a^{p^i}) = \operatorname{Fr}^i(m(a)) = 0$. Quindi $m$ ha le $d$ radici distinte di $g$, e $m = g$.
3. $[\mathbb{F}_p(a) : \mathbb{F}_p] = \deg g = d$ per il @thm:fext-degree-minpoly. Quindi $\mathbb{F}_p(a)$ ha $p^d$ elementi, e $d$ divide $n$ per il @thm:ffld-subfields.
:::

La proposizione spiega l'@ex:splf-kronecker-f2. Su $\mathbb{F}_2$, se $\beta$ è una radice del polinomio irriducibile di terzo grado $x^3 + x + 1$, allora i suoi coniugati sono $\beta^2$ e $\beta^4$. Aggiungere una radice di un polinomio irriducibile su un campo finito aggiunge tutte le radici.

::: example ex:ffld-orbits-f16 (Le orbite di Frobenius sul campo con sedici elementi)
In $\mathbb{F}_{16}$ dell'@ex:ffld-f16, $\operatorname{Fr}(\alpha^k) = \alpha^{2k}$, con esponenti modulo 15. Le orbite si trovano raddoppiando gli esponenti:
$$ \{0\},\ \{1\},\ \{\alpha^5, \alpha^{10}\},\ \{\alpha, \alpha^2, \alpha^4, \alpha^8\},\ \{\alpha^3, \alpha^6, \alpha^{12}, \alpha^9\},\ \{\alpha^7, \alpha^{14}, \alpha^{13}, \alpha^{11}\} . $$
Per la @prop:ffld-conjugates i polinomi minimi su $\mathbb{F}_2$ sono $x$, $x + 1$, $x^2 + x + 1$, $x^4 + x + 1$, $x^4 + x^3 + x^2 + x + 1$ e $x^4 + x^3 + 1$. Per l'orbita di $\alpha^3$: ha ordine 5, quindi è una radice di $(x^5 - 1)/(x - 1)$. Per l'orbita di $\alpha^7 = \alpha^{-8}$: gli inversi delle radici di $x^4 + x + 1$ sono le radici del polinomio reciproco $x^4 + x^3 + 1$. La @fig:ffld-frobenius disegna i sei cicli.
:::

::: figure fig:ffld-frobenius {fig=a5-ffld-frobenius width=0.95}
L'automorfismo di Frobenius $a \mapsto a^2$ di $\mathbb{F}_{16}$ come permutazione dei suoi sedici elementi, scritto tramite gli esponenti di $\alpha$. Ha due punti fissi, 0 e 1, un ciclo di lunghezza 2, e tre cicli di lunghezza 4. I primi tre cicli insieme formano il sottocampo $\mathbb{F}_4$. Ogni ciclo è l'insieme delle radici di un polinomio irriducibile su $\mathbb{F}_2$.
:::

La lunghezza di ogni orbita divide 4, e le orbite di lunghezza 1 o 2 formano $\mathbb{F}_4$. L'orbita di lunghezza 2 è $\mathbb{F}_4 \setminus \mathbb{F}_2$, e $\operatorname{Fr}^2$ fissa ciascuno dei suoi elementi. Questo è coerente con il @thm:ffld-galois-cyclic: $\operatorname{Fr}^2$ genera $\operatorname{Aut}(\mathbb{F}_{16}/\mathbb{F}_4)$, di ordine 2.

::: check chk:ffld-frobenius
1. Trova le orbite di $\operatorname{Fr}$ su $\mathbb{F}_8$ dell'@ex:ffld-f8, e il polinomio minimo di ogni elemento su $\mathbb{F}_2$.
2. In $\mathbb{F}_9$, quali elementi sono fissati da $\operatorname{Fr}$? Qual è il polinomio minimo di $1 + i$ su $\mathbb{F}_3$?
3. Qual è l'ordine di $\operatorname{Fr}$ su $\mathbb{F}_{3^{4}}$, e qual è il campo fisso di $\operatorname{Fr}^2$?
:::
