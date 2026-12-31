---
title: Il teorema KAM
source: content/C8-classical-mechanics/11-perturbation-kam/05-kam-theorem.md
source_hash: "b814d9ef"
translator: agent
reviewed_by: ""
---

Nel 1954 Kolmogorov annunciò che la maggior parte dei tori invarianti sopravvive a una piccola perturbazione [@kolmogorov1954]. Arnold diede una dimostrazione per funzioni hamiltoniane analitiche [@arnold1963] e Moser dimostrò un teorema per applicazioni lisce di una corona circolare [@moser1962]. Enunciamo il teorema, spieghiamo le sue ipotesi e mostriamo l'idea della dimostrazione.

## L'enunciato

Il teorema riguarda le frequenze, non le azioni. Fissa un buon vettore di frequenze e cerca il toro che lo ha. Perché sia possibile, la frequenza deve variare con l'azione.

::: definition def:kam-nondegenerate (Condizione di non degenerazione di Kolmogorov)
La funzione hamiltoniana integrabile $H_0(I)$ soddisfa la **condizione di non degenerazione di Kolmogorov** su $D$ se
$$ \det\frac{\partial^2H_0}{\partial I^2}(I) \ne 0 \qquad \text{per ogni } I \in D . $$ {#eq:kam-nondegenerate}
:::

La matrice è la derivata dell'applicazione delle frequenze $\nu = \partial H_0/\partial I$. Grazie al @thm:inverse-function l'applicazione è quindi un diffeomorfismo locale e, intorno a ogni vettore di frequenze, esistono vettori diofantei che appartengono a qualche toro.

::: theorem thm:kam-kam (Teorema KAM) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
Sia $D \subseteq \mathbb{R}^n$ aperto, siano $H_0$ analitica reale su $D$ e $H_1$ analitica reale su $T^n \times D$, e supponi che $H_0$ soddisfi la condizione dell'@eq:kam-nondegenerate. Sia $D_0 \subset D$ compatto, $\tau > n - 1$ e $\gamma > 0$. Allora esiste un $\varepsilon_0 > 0$ tale che per $0 < \varepsilon < \varepsilon_0$ valga quanto segue per $H = H_0 + \varepsilon H_1$.

1. Sia $I_* \in D_0$ con un vettore di frequenze $\nu_* = \nu(I_*)$ che soddisfa l'@eq:kam-diophantine con $\gamma$ e $\tau$. Allora $H$ ha un toro invariante che è un'immagine analitica di $T^n$. Con angoli opportuni $\theta$ sul toro, il moto è $\theta' = \nu_*$. Per $\varepsilon \to 0$ questo toro tende a $T^n \times \{I_*\}$.
2. Ora considera ogni $\gamma > 0$ nell'affermazione 1. La misura dell'insieme di tutti i punti di $T^n \times D_0$ che non appartengono a nessuno di questi tori invarianti tende a $0$ per $\varepsilon \to 0$.
:::

Questo è il **teorema KAM**, dal nome di Kolmogorov, Arnold e Moser. Non ne diamo qui la dimostrazione. Le dimostrazioni si trovano in [@arnold1963] e, per le applicazioni di una corona circolare, in [@moser1962]. Una rassegna con molte estensioni è in [@arnold1989, Appendice 8].

Leggi l'enunciato con attenzione. Riguarda tutti i tempi, da $-\infty$ a $\infty$. Su un toro sopravvissuto le azioni restano per sempre vicine a $I_*$ e il moto è quasiperiodico. Per la maggior parte dei punti iniziali, quindi, la risposta alla nostra seconda domanda è che non succede nulla di drammatico. Il teorema non dice nulla sugli altri punti. Formano un insieme di misura piccola. Ma per un $\gamma$ fissato, i tori dell'affermazione 1 riempiono un insieme chiuso senza punti interni, quindi il resto è aperto e denso.

La @prop:kam-diophantine-measure spiega perché, in sostanza, l'affermazione 2 segue dall'affermazione 1. Per $\gamma$ piccolo la maggior parte dei vettori di frequenze è diofantea con $\gamma$ e $\tau$, e per la condizione di non degenerazione lo sono anche i vettori di frequenze della maggior parte delle azioni.

## Quali sistemi sono non degeneri?

::: example ex:kam-degenerate (Quattro sistemi integrabili)
- Per i rotori liberi, $H_0 = \frac12\sum I_j^2$, la matrice è l'identità. La condizione è soddisfatta.
- Per gli oscillatori armonici, $H_0 = \sum\nu_jI_j$, la matrice è $0$. Tutti i tori hanno le stesse frequenze e il teorema non dice nulla.
- Per il problema di Keplero nello spazio, $H_0$ dipende da una sola azione, per la @prop:hjac-delaunay. La matrice ha rango $1$. Quindi il teorema non si applica direttamente ai pianeti. Arnold estese il teorema proprio per questo [@arnold1963b].
- Per una forza periodica, $\hat H_0 = H_0(I) + P$ nell'@eq:kam-extended, la matrice ha una riga nulla. Qui una variante del teorema richiede soltanto $\det(\partial^2H_0/\partial I^2) \ne 0$, perché la seconda frequenza è $1$ e non cambia mai. Per $n = 1$ questo è il @thm:kam-twist.
:::

## Perché la dimostrazione funziona

Questa parte è uno schema, non una dimostrazione. Kolmogorov non trasforma tutta la funzione $H$. Guarda un solo toro e vuole ottenere la forma
$$ H(\varphi, I) = E + \langle\nu_*, I\rangle + O(\lvert I\rvert^2) $$ {#eq:kam-normal-form}
dove l'ultimo termine può dipendere da $\varphi$. Se $H$ ha questa forma, allora il toro $I = 0$ è invariante e ha vettore di frequenze $\nu_*$. All'inizio $H$ differisce da questa forma per termini di ordine $\varepsilon$, precisamente per una funzione di $\varphi$ e per una parte lineare in $I$.

Un passo è un cambiamento di variabili simplettico che elimina questi termini all'ordine $\varepsilon$. Usa tre cose.

1. L'equazione omologica, risolta due volte per il vettore fisso $\nu_*$. Perde un fattore a causa dei piccoli divisori e un po' di regolarità, ma l'@eq:kam-diophantine controlla la perdita.
2. Una piccola traslazione delle azioni. Mantiene la frequenza in $\nu_*$, ed è qui che entra in gioco la condizione di non degenerazione.
3. Un'applicazione simplettica invece di una semplice sostituzione formale. Così il nuovo sistema è di nuovo hamiltoniano e il passo si può ripetere.

Svolgi un passo nell'@exr:kam-kolmogorov. Il nuovo errore è dell'ordine $\varepsilon^2$ e non $\varepsilon$. Quindi il metodo si comporta come il metodo di Newton.

::: example ex:kam-newton (Newton batte i piccoli divisori)
Al passo $j$ i piccoli divisori costano un fattore che cresce come $b^j$, poiché il dominio si restringe a ogni passo. Gli errori soddisfano quindi $\varepsilon_{j + 1} \le Cb^j\varepsilon_j^2$ con $C \ge 1$ e $b > 1$. Poni $e_j = Cb^{j + 1}\varepsilon_j$. Allora
$$ e_{j + 1} = Cb^{j + 2}\varepsilon_{j + 1} \le C^2b^{2j + 2}\varepsilon_j^2 = e_j^2 . $$ {#eq:kam-newton}
Se $e_0 = Cb\,\varepsilon_0 < 1$, allora $e_j \le e_0^{2^j}$ e gli errori tendono a $0$ più in fretta di ogni potenza $b^{-kj}$. Con un metodo lineare, $\varepsilon_{j + 1} \le Cb^j\varepsilon_{j}\,\varepsilon_0$, il fattore $b^j$ alla fine avrebbe la meglio.
:::

::: pitfall pit:kam-theorem (Che cosa il teorema non dice)
Il numero $\varepsilon_0$ di una dimostrazione generale è molto lontano dai valori che si trovano in natura. Il teorema non dimostra che il sistema solare è stabile. Inoltre, i tori sopravvissuti non riempiono un insieme aperto. Una condizione iniziale presa da un esperimento non può dirti se si trova su un toro o in una lacuna.
:::

::: check chk:kam-theorem
1. $H_0 = \frac12I_1^2 + I_2$ soddisfa la condizione dell'@eq:kam-nondegenerate? E $H_0 = \frac12I_1^2 - \frac12I_2^2$?
2. Per $H_1 = 0$ tutti i tori sopravvivono. Quali di loro dà l'affermazione 1 del @thm:kam-kam?
3. Sia $n = 1$. Mostra senza usare il teorema che tutte le orbite con $\nu \ne 0$ sopravvivono.
:::
