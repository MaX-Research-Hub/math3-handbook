---
title: Sottomoduli di moduli liberi
source: content/A4-rings/09-pid-modules/02-snf-submodules.md
source_hash: "e62d0678"
translator: agent
reviewed_by: ""
---

Un sottospazio di $F^n$ ha una base di al più $n$ vettori. Su un anello questo può non valere. In $\mathbb{Z}[x]$ l'ideale $(2, x)$ è un sottomodulo del modulo libero $\mathbb{Z}[x]^1$, e la @pit:snf-not-pid mostra che non ha base. Su un dominio a ideali principali l'enunciato dell'algebra lineare resta vero, con una nuova dimostrazione, poiché non possiamo dividere.

::: theorem thm:snf-submodule-free (Sottomoduli di un modulo libero)
Sia $R$ un dominio a ideali principali e $N$ un sottomodulo di $R^n$. Allora $N$ è libero di rango al più $n$.
:::

::: proof
Usiamo l'induzione su $n$. Per $n = 0$ il modulo $R^0$ è $0$, e lo è anche $N$, con la base vuota.

Sia $n \geq 1$ e sia $\pi: R^n \to R$ l'applicazione che manda un vettore nella sua ultima componente. È un omomorfismo, quindi $\pi(N)$ è un sottomodulo di $R$, cioè un ideale. Poiché $R$ è un dominio a ideali principali, $\pi(N) = (d)$ per un certo $d \in R$. Il nucleo $N' = N \cap \ker \pi$ è formato dai vettori di $N$ con ultima componente $0$. È un sottomodulo di $R^{n-1} \oplus 0$, una copia di $R^{n-1}$. Per induzione $N'$ ha una base $h_1, \dots, h_k$ con $k \leq n - 1$.

Se $d = 0$, allora $N = N'$ e abbiamo finito. Altrimenti scegliamo $h \in N$ con $\pi(h) = d$. Mostriamo che $h_1, \dots, h_k, h$ è una base di $N$. Sia $v \in N$. Allora $\pi(v) = cd$ per un certo $c \in R$, quindi $v - ch$ appartiene a $N$ e ha ultima componente $0$. Quindi $v - ch \in N'$, e $v - ch = a_1 h_1 + \dots + a_k h_k$ per alcuni $a_i \in R$. Abbiamo così scritto $v$ come combinazione. Per l'indipendenza, sia $a_1 h_1 + \dots + a_k h_k + ch = 0$. Applichiamo $\pi$: $cd = 0$. Poiché $R$ è un dominio e $d \neq 0$, si ha $c = 0$. Allora $a_1 = \dots = a_k = 0$, poiché gli $h_i$ sono linearmente indipendenti. Quindi $N$ è libero di rango $k + 1 \leq n$.
:::

::: lean thm:snf-submodule-free
:::

La dimostrazione è quella del @thm:fab-subgroup-free in A3, con una variante. A3 usava che un sottogruppo di $\mathbb{Z}$ è $d\mathbb{Z}$. Qui usiamo che un ideale di $R$ è $(d)$ e che $R$ non ha divisori dello zero. Questi sono i due punti in cui entra l'ipotesi su $R$.

::: example ex:snf-submodules (Basi dei sottomoduli)
1. Sia $N = \{ (a, b) \in \mathbb{Z}^2 : a + b \text{ pari} \}$. Le ultime componenti dei vettori di $N$ riempiono $\mathbb{Z}$, poiché $(1, 1) \in N$, quindi $d = 1$ e $h = (1, 1)$. I vettori di $N$ con ultima componente $0$ sono gli $(a, 0)$ con $a$ pari, con base $(2, 0)$. Quindi $N$ ha base $(2, 0), (1, 1)$.
2. Sia $N = \{ (f, g) \in \mathbb{Q}[x]^2 : f(1) = g(1) \}$. Contiene $(1, 1)$, quindi ancora $d = 1$. I vettori $(f, 0)$ di $N$ soddisfano $f(1) = 0$, quindi $f$ è un multiplo di $x - 1$. Quindi $N$ ha base $(x - 1, 0), (1, 1)$.
3. Il sottomodulo $2\mathbb{Z}$ di $\mathbb{Z}$ è libero di rango $1$, lo stesso rango di $\mathbb{Z}$, ma non è tutto $\mathbb{Z}$. La sua base $2$ non può essere estesa a una base di $\mathbb{Z}$. Con i sottospazi di $F^n$ non succede nessuna di queste due cose.
:::

::: pitfall pit:snf-not-pid (Su altri anelli)
Sono necessarie entrambe le ipotesi.

1. Sia $R = \mathbb{Z}[x]$, un dominio che non è a ideali principali. In $R$ due elementi qualsiasi $a$ e $b$ soddisfano $b \cdot a - a \cdot b = 0$, quindi un ideale libero ha una base di un elemento ed è principale. L'ideale $(2, x)$ non è principale (Capitolo 4), quindi è un sottomodulo di $R^1$ che non è libero.
2. Sia $R = \mathbb{Z}/6$, un anello principale con divisori dello zero. Il sottomodulo $\{0, 2, 4\}$ di $R^1$ ha $3$ elementi. Un $R$-modulo libero di rango $k$ ha $6^k$ elementi, quindi questo sottomodulo non è libero.
:::

Il teorema fornisce presentazioni finite, che ci servono per il resto del capitolo.

::: proposition prop:snf-presentation-exists (Presentazioni finite)
Sia $R$ un dominio a ideali principali e $M$ un $R$-modulo generato da $n$ elementi.

1. Ogni sottomodulo di $M$ è generato da al più $n$ elementi.
2. $M$ ha una matrice di presentazione $n \times k$ con $k \leq n$ e con colonne linearmente indipendenti.
:::

::: proof
Sia $\pi: R^n \to M$ l'applicazione che manda $e_i$ nell'$i$-esimo generatore. È suriettiva, per la @prop:modh-quotient-of-free. Per un sottomodulo $L$ di $M$, la controimmagine $\pi^{-1}(L)$ è un sottomodulo di $R^n$. Per il @thm:snf-submodule-free ha una base di al più $n$ elementi, e le loro immagini generano $L$. Questo dimostra il punto 1. Per il punto 2, prendiamo $L = 0$: il nucleo $K = \ker \pi$ ha una base $c_1, \dots, c_k$ con $k \leq n$. La matrice con colonne $c_j$ genera $K$, quindi presenta $R^n / K \cong M$, e le sue colonne sono linearmente indipendenti.
:::

::: lean prop:snf-presentation-exists
:::

Su $\mathbb{Z}$ il punto 1 è il @cor:fab-subgroup-fg di A3. Su un anello che non è a ideali principali può non valere. Il Capitolo 11 studia gli anelli per cui ogni sottomodulo di un modulo finitamente generato è finitamente generato, e l'@exr:modh-not-finitely-generated dà un anello per cui questo è falso.

::: check chk:snf-submodules
1. Trova una base di $N = \{ (a, b, c) \in \mathbb{Z}^3 : a + 2b + 3c = 0 \}$ con il metodo della dimostrazione del @thm:snf-submodule-free. Qual è il suo rango?
2. L'ideale $(x^2 - 1, x - 1)$ di $\mathbb{Q}[x]$ è libero? Dai una base o spiega perché non lo è.
3. Dai un sottomodulo di $\mathbb{Z}^2$ di rango $2$ che non sia $\mathbb{Z}^2$, e un sottomodulo di rango $1$.
:::
