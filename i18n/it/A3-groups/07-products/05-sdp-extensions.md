---
title: Estensioni che non si spezzano
source: content/A3-groups/07-products/05-sdp-extensions.md
source_hash: "c79da37f"
translator: agent
reviewed_by: ""
---

Un prodotto semidiretto ha un sottogruppo normale $N$ e un complemento $H \cong G/N$. Ogni gruppo con un sottogruppo normale $N$ ha il quoziente $G/N$, ma il quoziente può non ritrovarsi come sottogruppo. In $\mathbb{Z}/4$ il sottogruppo $N = \{0, 2\}$ ha il quoziente $\mathbb{Z}/4 / N \cong \mathbb{Z}/2$. Un complemento sarebbe un sottogruppo di ordine 2 che interseca $N$ solo in $0$. L'unico elemento di ordine 2 è $2$, che appartiene a $N$, quindi non esiste un complemento. Questa sezione dà un nome al problema e dà gli esempi principali.

## Estensioni

::: definition def:sdp-split (Estensione)
Siano $N$ e $Q$ gruppi. Un'**estensione** di $N$ per $Q$ è un gruppo $G$ con un sottogruppo normale $N'$ tale che $N' \cong N$ e $G/N' \cong Q$. L'estensione è un'**estensione che si spezza** quando $N'$ ha un complemento in $G$.
:::

Alcuni testi pongono $N$ e $Q$ nell'altro ordine e parlano di estensione di $Q$ per $N$. Per il @thm:sdp-internal-semidirect, le estensioni che si spezzano di $N$ per $Q$ sono i prodotti semidiretti $N \rtimes_\varphi Q$. Viceversa ogni $N \rtimes_\varphi Q$ è un'estensione che si spezza, per il @thm:sdp-semidirect-group. Quindi un'estensione che si spezza è determinata dall'omomorfismo $\varphi \colon Q \to \operatorname{Aut}(N)$, e la @sec:sdp-classify ci dice quando due di esse danno lo stesso gruppo.

::: example ex:sdp-extensions (Estensioni di gruppi piccoli)
1. *Estensioni di $\mathbb{Z}/2$ per $\mathbb{Z}/2$.* Un gruppo di ordine 4 ha un sottogruppo di ordine 2, che è normale, poiché ogni gruppo di ordine 4 è abeliano. Quindi le estensioni sono $\mathbb{Z}/4$ e $V_4$. Il gruppo $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ si spezza, mentre $\mathbb{Z}/4$ no.
2. *Estensioni di $\mathbb{Z}/4$ per $\mathbb{Z}/2$.* Sono i gruppi di ordine 8 con un sottogruppo ciclico di ordine 4, che è normale poiché ha indice 2. Il prodotto diretto $\mathbb{Z}/4 \times \mathbb{Z}/2$ e $D_4 \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2$ si spezzano. In $\mathbb{Z}/8$ il sottogruppo $\langle 2 \rangle$ è ciclico di ordine 4, e l'unico elemento di ordine 2 è $4 \in \langle 2 \rangle$, quindi $\mathbb{Z}/8$ non si spezza su di esso. Nel gruppo dei quaternioni $Q_8$ della @def:cos-quaternion, il sottogruppo $\langle i \rangle$ ha ordine 4, e $Q_8$ non si spezza neppure su questo, per la proposizione seguente.
:::

Il secondo esempio mostra che $N$ e $Q$ non determinano l'estensione, anche quando questa non si spezza. Sia $\mathbb{Z}/8$ sia $Q_8$ sono estensioni di $\mathbb{Z}/4$ per $\mathbb{Z}/2$ che non si spezzano, e solo il primo è abeliano.

## Il gruppo dei quaternioni

::: proposition prop:sdp-q8-non-split (Il gruppo dei quaternioni non si spezza)
Ogni sottogruppo di $Q_8$ diverso da $\{1\}$ contiene $-1$. Quindi $Q_8$ non è un prodotto semidiretto $N \rtimes H$ di due sottogruppi diversi da $\{1\}$.
:::

::: proof
L'unico elemento di ordine 2 in $Q_8$ è $-1$: gli elementi $\pm i$, $\pm j$, $\pm k$ hanno quadrato $-1$, quindi hanno ordine 4. Un sottogruppo diverso da $\{1\}$ ha ordine pari per il teorema di Lagrange, quindi ha un elemento di ordine 2 per il teorema di Cauchy (@thm:act-cauchy), e quell'elemento è $-1$. Un prodotto semidiretto di $N$ e $H$ richiede $N \cap H = \{1\}$. Se $N \neq \{1\}$ e $H \neq \{1\}$, allora $-1 \in N \cap H$, il che è impossibile.
:::

La @fig:sdp-q8-lattice confronta i sottogruppi di $Q_8$ con quelli di $D_4$. In $D_4$ i sottogruppi $\langle r \rangle$ e $\langle s \rangle$ si intersecano solo in $\{e\}$, e $D_4 = \langle r \rangle \rtimes \langle s \rangle$. In $Q_8$ ogni catena di sottogruppi che sale da $\{1\}$ passa per $\langle -1 \rangle$, quindi due sottogruppi diversi da $\{1\}$ non si intersecano mai solo in $\{1\}$.

::: figure fig:sdp-q8-lattice {fig=a3-sdp-q8-lattice width=0.95}
I sottogruppi di $D_4$, a sinistra, e di $Q_8$, a destra, con ogni sottogruppo collegato ai sottogruppi più grandi che lo contengono. In $D_4$ i sottogruppi colorati $\langle r \rangle$ e $\langle s \rangle$ si intersecano solo in $\{e\}$. In $Q_8$ ogni sottogruppo diverso da $\{1\}$ contiene $\langle -1 \rangle$.
:::

## Il problema delle estensioni

Il Capitolo 9 mostra che ogni gruppo finito $G$ ha una catena di sottogruppi
$$ \{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \dots \trianglelefteq G_r = G $$
in cui ogni $G_{i-1}$ è normale in $G_i$ e ogni quoziente $G_i / G_{i-1}$ è semplice. Ciascun $G_i$ è un'estensione di $G_{i-1}$ per un gruppo semplice. Quindi, per conoscere tutti i gruppi finiti, in linea di principio basta conoscere i gruppi semplici finiti e risolvere il problema delle estensioni: dati $N$ e $Q$, trovare tutte le estensioni di $N$ per $Q$. Le estensioni che si spezzano sono i prodotti semidiretti, e gli omomorfismi $Q \to \operatorname{Aut}(N)$ le descrivono. Le estensioni che non si spezzano, come $\mathbb{Z}/4$ e $Q_8$, richiedono altri strumenti, come la coomologia di gruppi, che questo libro non tratta. Il problema completo è fuori portata: ci sono 14 gruppi di ordine 16 e 56\,092 gruppi di ordine 256.

Una condizione sugli ordini obbliga l'estensione a spezzarsi.

::: theorem thm:sdp-schur-zassenhaus (Teorema di Schur-Zassenhaus)
Sia $N$ un sottogruppo normale di un gruppo finito $G$ con $\gcd(|N|, [G : N]) = 1$. Allora $N$ ha un complemento in $G$, quindi $G \cong N \rtimes_\varphi G/N$ per un certo $\varphi$.
:::

Non dimostriamo il teorema in questo libro. L'@exr:sdp-schur-zassenhaus-abelian abbozza una dimostrazione quando $N$ è abeliano. Negli esempi precedenti la condizione non è soddisfatta: $\{0, 2\}$ in $\mathbb{Z}/4$ e $\langle -1 \rangle$ in $Q_8$ hanno ordine 2 e indice 2 oppure 4. La dimostrazione della @prop:sdp-order-pq ha trovato il complemento del sottogruppo normale di ordine $q$ tramite un sottogruppo di Sylow, un caso del teorema con una dimostrazione semplice. Lo stesso ragionamento funziona per un sottogruppo di Sylow normale il cui indice è una potenza di un primo (@exr:sdp-normal-sylow).

::: example ex:sdp-order-12 (Gruppi di ordine 12 con un sottogruppo normale di ordine 3)
Sia $|G| = 12$ e sia normale il suo 3-sottogruppo di Sylow $N$. Un 2-sottogruppo di Sylow $H$ ha ordine 4 e interseca $N$ in $\{e\}$, quindi è un complemento, come prevede il teorema. Quindi $G \cong \mathbb{Z}/3 \rtimes_\varphi H$ con $H \cong \mathbb{Z}/4$ oppure $H \cong V_4$, e $\varphi \colon H \to \operatorname{Aut}(\mathbb{Z}/3) \cong \{\pm 1\}$.
1. Con $\varphi$ banale si ottengono $\mathbb{Z}/12$ e $\mathbb{Z}/3 \times V_4 \cong \mathbb{Z}/6 \times \mathbb{Z}/2$.
2. Con $H = V_4$ ci sono tre omomorfismi $\varphi$ non banali, e gli automorfismi di $V_4$ li permutano, quindi per la @prop:sdp-isomorphic-twists danno un solo gruppo. È $D_6 \cong S_3 \times \mathbb{Z}/2$ (@prop:sdp-hexagon), poiché $D_6$ ha il sottogruppo normale $\langle r^2 \rangle$ di ordine 3 e il complemento $\{e, r^3, s, r^3 s\} \cong V_4$.
3. Con $H = \mathbb{Z}/4$ e $\varphi_1(x) = -x$ si ottiene un gruppo con sei elementi di ordine 4 (@exr:sdp-compute). Non è $D_6$, che non ha elementi di ordine 4.
Il quinto gruppo di ordine 12, $A_4$, ha quattro 3-sottogruppi di Sylow, quindi non compare in questo elenco.
:::

::: check chk:sdp-extensions
1. Dimostra che $\mathbb{Z}/9$ non si spezza sul proprio sottogruppo di ordine 3.
2. $S_4$ si spezza su $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$? Prova con $H = \{\sigma \in S_4 : \sigma(4) = 4\}$.
3. Quale delle quattro estensioni di $\mathbb{Z}/4$ per $\mathbb{Z}/2$ nell'@ex:sdp-extensions è coperta dal teorema di Schur-Zassenhaus?
:::
