---
title: I due gruppi di Weyl
source: content/G12-lie-groups/08-maximal-tori/07-mtor-weyl-roots.md
source_hash: "9e383438"
translator: agent
reviewed_by: ""
---

Ora ci sono due gruppi che agiscono su $i\mathfrak{t}$. Uno è $W = N(T)/T$, dal gruppo $G$. L'altro è generato dalle riflessioni $s_\alpha$ con $\alpha \in \Phi$. Per un sistema di radici A9 lo chiama [[weyl-group|gruppo di Weyl]]. Per il @thm:mtor-su2-root il primo gruppo contiene il secondo.

Gli specchi $\{ H \in i\mathfrak{t} : \alpha(H) = 0 \}$ tagliano $i\mathfrak{t}$ in pezzi. Le componenti connesse di $\{ H : \alpha(H) \ne 0 \text{ per ogni } \alpha \in \Phi \}$ sono le [[weyl-chamber|camere]] di $i\mathfrak{t}$. Ognuna è determinata dai segni dei numeri $\alpha(H)$, quindi è convessa. Se $G$ è un toro, non c'è nessuno specchio e $i\mathfrak{t}$ è l'unica camera.

::: theorem thm:mtor-weyl-roots (I due gruppi di Weyl coincidono) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $T$ un toro massimale di un gruppo di Lie compatto connesso $G$.

1. $W$ è generato dalle riflessioni $s_\alpha$ con $\alpha \in \Phi$.
2. Per due camere $C$ e $C'$ di $i\mathfrak{t}$ esiste esattamente un $w \in W$ tale che $wC = C'$. Quindi $|W|$ è il numero delle camere.
3. $W$ è banale esattamente quando $G$ è un toro.
:::

::: proof
*Confronto con A9.* Sia $W'$ il gruppo generato dalle $s_\alpha$. Dimostriamo che $W'$ agisce transitivamente sulle camere. Se $\Phi$ è vuoto, c'è una sola camera. Altrimenti sia $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ come nella @prop:mtor-roots-a9. Tutte le radici sono $0$ su $\mathfrak{z}$, e ogni $\alpha^\vee$ sta in $i\mathfrak{t}_{\mathfrak{s}}$, poiché è una parentesi di Lie. Quindi $W'$ fissa ogni punto di $i\mathfrak{z}$, e ogni camera è la somma di $i\mathfrak{z}$ con una camera di $i\mathfrak{t}_{\mathfrak{s}}$. A9 lavora nello spazio reale $E$ generato dalle radici di $\mathfrak{s}_{\mathbb{C}}$, con il prodotto scalare del @thm:rtsp-euclidean. A ogni $\gamma \in E$ corrisponde l'elemento $H \in i\mathfrak{t}_{\mathfrak{s}}$ tale che $\alpha(H) = (\gamma, \alpha)$ per ogni $\alpha \in \Phi$. Questo è un isomorfismo, perché le radici generano lo spazio duale di $i\mathfrak{t}_{\mathfrak{s}}$ (@thm:rtsp-euclidean, parte 1). Manda le camere della @def:rsys-chamber nelle camere di $i\mathfrak{t}_{\mathfrak{s}}$, e la riflessione di $\alpha$ in $E$ in $s_\alpha$. Per il @thm:wgrp-regular il gruppo $W'$ è transitivo sulle camere.

*Solo $e$ fissa una camera.* Questo è il passo nuovo. Sia $u \in W$ con $uC = C$ per una camera $C$, e sia $m$ l'ordine di $u$. Prendi $v_0 \in C$ e poni
$$ v = \frac1m\big( v_0 + uv_0 + \dots + u^{m-1}v_0 \big) . $$ {#eq:mtor-average}
Poiché $C$ è convessa, $v \in C$. Quindi $uv = v$ e $\alpha(v) \ne 0$ per ogni $\alpha \in \Phi$. Sia $S$ la chiusura di $\{ \exp(isv) : s \in \mathbb{R} \}$. È un toro in $T$. Un elemento di $G$ commuta con $S$ esattamente quando commuta con tutti gli $\exp(isv)$. Quindi l'algebra di Lie di $Z_G(S)$ è formata dagli $X \in \mathfrak{g}$ con $[v, X] = 0$. Per l'@eq:mtor-root-spaces la sua complessificazione è $\mathfrak{t}_{\mathbb{C}}$, perché nessuna radice è $0$ in $v$. Quindi l'algebra di Lie di $Z_G(S)$ è $\mathfrak{t}$. Per il @thm:mtor-centralizer il gruppo $Z_G(S)$ è connesso, e quindi $Z_G(S) = T$. Sia $u = nT$. Allora $n\exp(isv)n^{-1} = \exp(is\,uv) = \exp(isv)$, quindi $n \in Z_G(S) = T$. Questo significa $u = e$.

*Parti 1, 2 e 3.* Sia $w \in W$ e sia $C$ una camera. Il gruppo $W$ permuta le radici, quindi $wC$ è una camera. Esiste un $w' \in W'$ con $w'wC = C$. Per il passo precedente $w'w = e$, quindi $w = w'^{-1} \in W'$. Questa è la parte 1. La parte 2 viene dai due passi precedenti. Se $G$ non è un toro, esiste una radice $\alpha$, e $s_\alpha \ne e$ sta in $W$.
:::

Quindi i risultati di A9 sui gruppi di Weyl valgono per $W$. Scegli una camera $C$. Le radici positive su $C$ sono le radici positive $\Phi^+$, e quelle che non sono somma di due radici positive formano una [[root-system-base|base]] $\{\alpha_1, \dots, \alpha_\ell\}$. Le riflessioni $s_{\alpha_1}, \dots, s_{\alpha_\ell}$ generano $W$ (@thm:wgrp-generated). Ogni orbita di $W$ in $i\mathfrak{t}$ incontra la camera chiusa $\overline{C}$ in un punto (@prop:wgrp-fundamental-domain).

::: example ex:mtor-weyl-orbit (L'orbita di un punto)
Sia $G = SU(3)$ e sia $H = \operatorname{diag}(a, b, c)$ con $a + b + c = 0$. L'orbita $WH$ è formata dalle matrici diagonali con gli stessi elementi in qualsiasi ordine. Se $a, b, c$ sono distinti, ha sei punti. Se esattamente due di essi coincidono, allora $H$ sta su uno specchio e l'orbita ha tre punti. Per $H = 0$ ha un punto. La @fig:mtor-weyl mostra un'orbita e i tre specchi. In ognuna delle sei camere c'è uno dei suoi sei punti.

Il gruppo $SO(5)$ ha i quattro specchi $\theta_1 = 0$, $\theta_2 = 0$, $\theta_1 = \theta_2$ e $\theta_1 = -\theta_2$ nel piano, e quindi ha otto camere. Corrispondono agli otto cambi degli angoli della Sezione 8.1. $W$ è il gruppo di simmetrie di un quadrato.
:::

::: figure fig:mtor-weyl {fig=g12-mtor-weyl width=0.6}
Il piano $i\mathfrak{t}$ di $SU(3)$ con gli specchi delle tre coppie di radici. I sei punti sono le immagini di un $H$ con gli elementi di $W$. La camera ombreggiata è $\theta_1 > \theta_2 > \theta_3$. L'esagono tratteggiato unisce i vicini, e ognuno dei suoi lati è perpendicolare a uno specchio.
:::

::: example ex:mtor-inverse (Elementi coniugati al loro inverso)
Per la @prop:mtor-conjugate-in-t gli elementi $t$ e $t^{-1}$ di $T$ sono coniugati in $G$ esattamente quando $wt = t^{-1}$ per qualche $w \in W$. Per un generatore topologico $t$ questo significa che $w$ agisce come $-1$ su $i\mathfrak{t}$. Quindi ogni elemento di $G$ è coniugato al suo inverso esattamente quando $-1$ sta in $W$. Per $SO(5)$ e $Sp(n)$ è così, grazie al cambio di tutti i segni. Per $SU(3)$ no: nessuna permutazione manda $\operatorname{diag}(3, -1, -2)$ in $\operatorname{diag}(-3, 1, 2)$.
:::

La stessa dimostrazione funziona per gli elementi dell'algebra di Lie. Siano $H, H' \in i\mathfrak{t}$ con $\operatorname{Ad}(g)H = H'$. Usa la chiusura di $\{ \exp(isH) \}$ come insieme $M$ nell'osservazione dopo la @prop:mtor-conjugate-in-t. Allora $wH = H'$ per qualche $w \in W$. Per la @prop:mtor-maximal e il @thm:mtor-conjugacy ogni $X \in \mathfrak{g}$ è coniugato a un elemento di $\mathfrak{t}$. Quindi le orbite di $G$ su $\mathfrak{g}$ corrispondono ai punti della camera chiusa $\overline{C}$.

::: check chk:mtor-weyl-roots
1. Quante camere ha $SO(4)$? Elenca gli elementi del suo gruppo di Weyl.
2. Quanti punti ha l'orbita di $\operatorname{diag}(1, 1, -2)$ rispetto al gruppo di Weyl di $SU(3)$? Quali elementi di $W$ fissano questo punto?
3. Trova $W$ per $G = SU(2) \times SU(2) \times U(1)$ e descrivi le camere.
:::
