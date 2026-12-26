---
title: La formula di Mackey
source: content/A8-representations-of-finite-groups/06-mackey-theory/02-mck-formula.md
source_hash: "13d5978e"
translator: agent
reviewed_by: ""
---

La reciprocità di Frobenius trasforma la norma di un carattere indotto in $\langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$. Ci serve quindi la restrizione di un carattere indotto a un sottogruppo. Questa sezione calcola $\operatorname{Res}_K \operatorname{Ind}_H \psi$ per due sottogruppi qualsiasi $H$ e $K$, con un termine per ogni classe laterale doppia $KsH$.

## Rappresentazioni coniugate

Un elemento $s \in G$ manda $H$ nel sottogruppo $sHs^{-1}$, e porta con sé anche le rappresentazioni di $H$.

::: definition def:mck-conjugate (Rappresentazione coniugata)
Sia $\sigma: H \to \mathrm{GL}(W)$ una rappresentazione e sia $s \in G$. La **rappresentazione coniugata** ${}^s\sigma$ è la rappresentazione di $sHs^{-1}$ sullo stesso spazio $W$ definita da
$$ {}^s\sigma(x) = \sigma(s^{-1}xs) \qquad (x \in sHs^{-1}). $$
Scriviamo ${}^sW$ per $W$ con questa azione. Per una funzione di classe $\psi$ su $H$, la funzione coniugata ${}^s\psi$ è la funzione di classe $x \mapsto \psi(s^{-1}xs)$ su $sHs^{-1}$.
:::

::: lean def:mck-conjugate
:::

L'applicazione $x \mapsto s^{-1}xs$ è un isomorfismo da $sHs^{-1}$ su $H$, e ${}^s\sigma$ è $\sigma$ composta con essa. Quindi ${}^sW$ è irriducibile esattamente quando lo è $W$, e ${}^s\psi$ è il carattere di ${}^sW$. Vale la regola ${}^{st}\psi = {}^s({}^t\psi)$, poiché $(st)^{-1}x(st) = t^{-1}(s^{-1}xs)t$. Per $h \in H$ si ha ${}^h\psi = \psi$, dato che $\psi$ è una funzione di classe. Quando $H$ è normale, $sHs^{-1} = H$, quindi ${}^s\psi$ è di nuovo una funzione di classe su $H$ e $G$ agisce sui caratteri di $H$.

## La formula

Sia $S$ un insieme di rappresentanti delle classi laterali doppie $K \backslash G / H$. Per $s \in S$ poniamo
$$ K_s = K \cap sHs^{-1}, $$
un sottogruppo di $K$. La funzione coniugata ${}^s\psi$ è definita su $sHs^{-1}$, quindi si restringe a $K_s$. La @fig:mck-formula mostra i gruppi in gioco.

::: figure fig:mck-formula {fig=a8-mck-formula width=0.85}
I sottogruppi nella formula di Mackey. Il gruppo $K_s = K \cap sHs^{-1}$ è contenuto sia in $K$ sia nel coniugato $sHs^{-1}$ di $H$. Il percorso della formula va da $H$ a $sHs^{-1}$ per coniugio con $s$, poi scende a $K_s$ per restrizione e risale a $K$ per induzione.
:::

::: theorem thm:mck-formula (Formula di Mackey) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
Sia $W$ una rappresentazione di $H$ con carattere $\psi$. Allora
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G W \cong \bigoplus_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}^{sHs^{-1}}_{K_s}{}^sW. $$
Per ogni funzione di classe $\psi$ su $H$,
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G\psi = \sum_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi. $$
:::

Il secondo membro non dipende dalla scelta di $S$, poiché non ne dipende il primo. Chiamiamo questa la **formula di Mackey**. La dimostriamo due volte: una volta per le funzioni di classe, con la formula di Frobenius, e una volta per i moduli.

::: proof
Scriviamo dapprima la funzione di classe indotta come somma sulle classi laterali. Nella @def:indr-induced-character, i termini per $x$ e per $xh$ con $h \in H$ coincidono, poiché $\psi$ è una funzione di classe su $H$. Quindi
$$ \operatorname{Ind}_H^G\psi(g) = \sum_{xH \in G/H,\ gxH = xH}\psi(x^{-1}gx), \qquad (\ast) $$
dato che $gxH = xH$ esattamente quando $x^{-1}gx \in H$.

Sia $k \in K$. Le classi laterali $xH$ in $G/H$ si raggruppano nelle classi laterali doppie $KsH$, quindi la somma $(\ast)$ si spezza in una parte per ogni $s \in S$. Le classi laterali dentro $KsH$ sono le classi $k'sH$ con $k' \in K$. Due di esse coincidono, $k'sH = k''sH$, esattamente quando $k''^{-1}k' \in sHs^{-1}$, cioè quando $k''^{-1}k' \in K_s$. Quindi l'applicazione $k'K_s \mapsto k'sH$ è una biiezione da $K/K_s$ sulle classi laterali in $KsH$.

Per $x = k's$, la condizione $gxH = xH$ con $g = k$ dice che $s^{-1}k'^{-1}kk's \in H$. Poiché $k'^{-1}kk' \in K$, ciò significa $k'^{-1}kk' \in K_s$. Il termine è allora $\psi(s^{-1}(k'^{-1}kk')s) = {}^s\psi(k'^{-1}kk')$. Quindi la parte di $(\ast)$ relativa a $s$ è
$$ \sum_{k'K_s \in K/K_s,\ k'^{-1}kk' \in K_s}{}^s\psi(k'^{-1}kk'), $$
e per $(\ast)$ con $K_s \le K$ questa è $\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi(k)$. Sommando su $s \in S$ si ottiene la formula per le funzioni di classe.
:::

::: proof
Ora i moduli. Per la @def:hadj-induced-module, $V =  \operatorname{Ind}_H^G W = \bigoplus_{xH \in G/H} x \otimes W$, e $g(x \otimes w) = gx \otimes w$. Per $s \in S$, sia $V_s$ la somma degli spazi $x \otimes W$ con $xH \subseteq KsH$. Allora $V = \bigoplus_{s \in S}V_s$. Un elemento $k \in K$ manda $x \otimes W$ in $kx \otimes W$, e $kxH \subseteq KsH$. Quindi ogni $V_s$ è un $K$-sottomodulo, e $\operatorname{Res}_K V = \bigoplus_s V_s$.

Fissiamo $s$ e poniamo $W_s = s \otimes W \subseteq V_s$. Per $k \in K_s$ scriviamo $k = shs^{-1}$ con $h \in H$. Allora
$$ k(s \otimes w) = sh \otimes w = s \otimes hw = s \otimes \sigma(s^{-1}ks)w. $$
Quindi $W_s$ è un $K_s$-sottomodulo, e l'applicazione $w \mapsto s \otimes w$ è un isomorfismo da $\operatorname{Res}_{K_s}{}^sW$ su $W_s$. L'applicazione
$$ \Phi: \mathbb{C}[K] \otimes_{\mathbb{C}[K_s]} W_s \to V_s, \qquad k \otimes u \mapsto ku, $$
è ben definita e lineare rispetto a $K$, poiché $kk_0 \otimes u$ e $k \otimes k_0u$ hanno la stessa immagine per $k_0 \in K_s$. La sua immagine contiene $k's \otimes W$ per ogni $k' \in K$, quindi $\Phi$ è suriettiva. Entrambi i membri hanno dimensione $[K : K_s]\dim W$, per il conteggio delle classi laterali fatto sopra. Quindi $\Phi$ è un isomorfismo, e $V_s \cong \operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^sW$.
:::

La prima dimostrazione non ha bisogno di moduli. La seconda dimostra qualcosa di più: individua gli addendi diretti dentro $\operatorname{Ind}W$, un blocco $V_s$ per ogni classe laterale doppia.

## Numeri di intrecciamento

La reciprocità trasforma la formula in una formula per i prodotti scalari.

::: corollary cor:mck-intertwining (Numeri di intrecciamento) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
Sia $\psi$ una funzione di classe su $H$ e $\varphi$ una funzione di classe su $K$. Allora
$$ \langle \operatorname{Ind}_H^G\psi, \operatorname{Ind}_K^G\varphi \rangle_G = \sum_{s \in S}\langle \operatorname{Res}_{K_s}{}^s\psi, \operatorname{Res}_{K_s}\varphi \rangle_{K_s}. $$
:::

::: proof
Per il @thm:indr-frobenius-reciprocity applicato a $K$, il primo membro è $\langle \operatorname{Res}_K\operatorname{Ind}_H\psi, \varphi \rangle_K$. Sviluppiamolo con il @thm:mck-formula e applichiamo la reciprocità per $K_s \le K$ a ogni termine.
:::

Con $\psi = 1$ e $\varphi = 1$, ogni termine vale $1$. Quindi $\langle \operatorname{Ind}_H^G 1, \operatorname{Ind}_K^G 1 \rangle = |K \backslash G/H|$, il numero delle classi laterali doppie. Per $H = K$ questo è il rango di $G$ su $G/H$ del Capitolo 5.

## Di nuovo il sottogruppo di Young

Prendiamo $G = S_4$ e $H = K = Y = \langle (1\ 2), (3\ 4) \rangle$, con i rappresentanti $1$, $(2\ 3)$ e $(1\ 3)(2\ 4)$ della Sezione 6.1. L'elemento $(1\ 3)(2\ 4)$ normalizza $Y$, quindi $K_s = Y$ per $s = 1$ e per $s = (1\ 3)(2\ 4)$. Per $s = (2\ 3)$, $K_s = 1$. Con $\psi = 1$, la formula dà
$$ \operatorname{Res}_Y\operatorname{Ind}_Y^{S_4}1 = 1 + \operatorname{Ind}_1^Y 1 + 1 = 1 + \chi_{\mathrm{reg}} + 1, $$
di grado $1 + 4 + 1 = 6$. I suoi valori in $1$, $(1\ 2)$, $(3\ 4)$ e $(1\ 2)(3\ 4)$ sono $6, 2, 2, 2$.

Le classi laterali sinistre di $Y$ sono le $6$ coppie $\{i, j\}$, quindi $\pi = \operatorname{Ind}_Y^{S_4}1$ è il carattere di permutazione sulle coppie. Sulle classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 2\ 3\ 4)$ si ha $\pi = 6, 2, 2, 0, 0$. La sua restrizione a $Y$ coincide con la formula. Per il @cor:mck-intertwining, $\langle \pi, \pi \rangle = 3$, e infatti $\pi = 1 + \chi_2 + \chi_3$ nella notazione del Capitolo 5. Il test del pacchetto `examples/A8/mackey` verifica la formula su $S_4$ per entrambi i sottogruppi di Young $S_2 \times S_2$ e $S_3 \times S_1$, con il carattere banale e il segno.

::: check chk:mck-formula
1. Sia $H = 1$. Che cosa dice la formula di Mackey su $\operatorname{Res}_K\chi_{\mathrm{reg}}$?
2. Sia $K = H$ normale in $G$. Dimostra che $\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{s \in G/H}{}^s\psi$.
3. Usa il @cor:mck-intertwining per calcolare $\langle \operatorname{Ind}_Y^{S_4}1, \operatorname{Ind}_{S_3}^{S_4}1 \rangle$, dove $S_3$ fissa il punto $4$.
:::
