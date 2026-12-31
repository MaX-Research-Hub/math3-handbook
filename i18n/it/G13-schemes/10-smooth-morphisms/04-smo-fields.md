---
title: Differenziali di un campo
source: content/G13-schemes/10-smooth-morphisms/04-smo-fields.md
source_hash: "932303a5"
translator: agent
reviewed_by: ""
---

Il campo residuo di un punto è un'estensione finitamente generata del campo base, e più avanti confrontiamo i suoi differenziali con quelli dello schema. Quando $\Omega_{K/k}$ misura il numero di parametri indipendenti di $K$? In caratteristica $p$ bisogna fare attenzione: la derivata di $x^p - t$ è $0$.

::: proposition prop:smo-fields (Differenziali di un'estensione) {lean="none: the proof is long and is left to a later pass"}
Sia $K/k$ un'estensione finitamente generata di campi.

1. Sia $k \subseteq L \subseteq K$ con $K/L$ finita e separabile. Allora $K \otimes_L \Omega_{L/k} \to \Omega_{K/k}$ è un isomorfismo. In particolare $\Omega_{K/L} = 0$.
2. Se $k$ è perfetto, allora $\dim_K \Omega_{K/k} = \operatorname{trdeg}_k K$.
3. Se $\Omega_{K/k} = 0$, allora $K/k$ è finita e separabile.
:::

::: proof
1. Per il @thm:sepn-primitive-element si ha $K = L[x]/(g)$ con $g$ irriducibile e separabile. Sia $\theta$ la classe di $x$, quindi $g'(\theta) \neq 0$. Sia $D : L \to M$ una $k$-derivazione in uno spazio vettoriale su $K$, e sia $g^D \in M[x]$ il polinomio con coefficienti $D(g_i)$. Un'estensione di $D$ a $K$ è determinata da $D(\theta)$, e l'unica condizione è $g^D(\theta) + g'(\theta)D(\theta) = 0$. Questa ha esattamente una soluzione. Quindi ogni derivazione si estende in un solo modo. Per il @thm:smo-sequences l'applicazione $\alpha$ è iniettiva con immagine addendo diretto. Ogni applicazione lineare sul conucleo $\Omega_{K/L}$ è un'estensione della derivazione $0$, quindi è $0$. Quindi $\Omega_{K/L} = 0$.
2. Per il @lem:vdim-separating esiste una base di trascendenza $x_1, \dots, x_d$ di $K/k$ tale che $K$ sia finita e separabile su $L = k(x_1, \dots, x_d)$. Il campo $L$ è una localizzazione di un anello di polinomi. Quindi $dx_1, \dots, dx_d$ è una base di $\Omega_{L/k}$ per la @prop:smo-jacobian e la @prop:smo-base-change. Per la parte 1 è una base anche di $\Omega_{K/k}$.
3. In caratteristica $0$ il campo $k$ è perfetto. Per la parte 2 l'estensione è algebrica, quindi è finita, ed è separabile. Ora sia la caratteristica $p$.

    *Affermazione:* $K = k(K^p)$. Altrimenti ottieni $K$ da $k(K^p)$ aggiungendo un numero finito di elementi, uno alla volta, e saltando quelli inutili. Sia $\theta$ l'ultimo, aggiunto al campo $L$. Allora $\theta \notin L$ e $\theta^p \in L$, quindi $K = L[x]/(x^p - \theta^p)$. La derivata di $x^p - \theta^p$ è $0$, quindi $\Omega_{K/L} \cong K$. Ma $\Omega_{K/L}$ è un quoziente di $\Omega_{K/k} = 0$. Questo dimostra l'affermazione.

    Ripetendo l'affermazione ottieni $K = k(K^{p^m})$ per ogni $m$. Sia $x_1, \dots, x_d$ una base di trascendenza di $K/k$ e $L = k(x_1, \dots, x_d)$. Il polinomio minimo di un elemento $\theta \in K$ su $L$ è $h(x^{p^m})$ con $h$ separabile, per la @prop:sepn-inseparable-form, applicata più volte. Quindi $\theta^{p^m}$ è separabile su $L$. Poiché $K/L$ è finita, un unico $m$ basta per un insieme finito di generatori, e quindi per tutti gli elementi di $K$. Quindi $K = k(K^{p^m})$ è separabile su $L$. Per la parte 1, $\Omega_{K/k}$ ha dimensione $d$. Quindi $d = 0$, e $K$ è finito e separabile su $k$.
:::

::: example ex:smo-inseparable-field (Un'estensione con un differenziale)
Sia $k = \mathbb{F}_p(t^p) \subset K = \mathbb{F}_p(t)$. Allora $K = k[x]/(x^p - t^p)$, e la derivata di $x^p - t^p$ è $0$. Quindi $\Omega_{K/k} = K\,dt$ ha dimensione $1$, ma il grado di trascendenza è $0$. Il campo $k$ non è perfetto, quindi la parte 2 non si applica. La funzione $t$ non è costante nel senso delle derivazioni, benché $t^p \in k$.

Geometricamente questa è l'applicazione di Frobenius della retta, $t \mapsto t^p$, nel punto generico. È biiettiva sui punti, ma la sua derivata è $0$ in ogni punto.
:::

::: check chk:smo-fields
1. Trova una base di $\Omega_{K/k}$ per $k = \mathbb{Q}$ e $K = \mathbb{Q}(x, \sqrt{x^3 - x})$. Esprimi $dy$ per $y = \sqrt{x^3 - x}$.
2. Sia $K = \mathbb{F}_p(s, t)$. Trova la dimensione di $\Omega_{K/k}$ per $k = \mathbb{F}_p$, $\mathbb{F}_p(s)$, $\mathbb{F}_p(s^p, t^p)$.
3. Dove si usa, nella dimostrazione della parte 1, che $K/L$ è separabile?
:::
