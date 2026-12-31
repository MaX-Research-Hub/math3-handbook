---
title: Note
source: content/T1-elementary-number-theory/02-primitive-roots/notes.md
source_hash: "4e46f54a"
translator: agent
reviewed_by: ""
---

## Storia

Eulero diede il nome alle radici primitive in un articolo scritto nel 1772 e pubblicato nel 1774 [@euler1774]. Studiò i resti delle potenze $a^k$ modulo un primo $p$ e dimostrò che il loro numero divide $p - 1$. Affermò poi che per ogni primo esistono elementi invertibili le cui potenze danno tutti i $p - 1$ resti e che ce ne sono $\varphi(p - 1)$. Il suo ragionamento contava le radici di $x^d \equiv 1$, ma presentava una lacuna, e anche il tentativo successivo di Legendre ne presentava una.

Gauss diede le prime dimostrazioni complete nella Sezione 3 delle sue *Disquisitiones Arithmeticae* del 1801 [@gauss1801]. Dimostrò l'esistenza delle radici primitive modulo un primo con il conteggio del @thm:ord-sum-phi e trattò le potenze di primi e il fattore 2 come nella @sec:ord-which-n. Introdusse la parola indice e le regole della @prop:ord-index-rules e paragonò gli indici con i logaritmi. Nella Sezione 6 usò gli indici per calcolare gli sviluppi decimali delle frazioni, argomento della @sec:ord-decimals. Jacobi pubblicò tavole degli indici per tutti i primi minori di 1000 nel suo *Canon Arithmeticus* del 1839 e queste tavole furono usate per i calcoli finché i computer non le sostituirono.

Robert Carmichael introdusse la funzione $\lambda_C$ nel 1910 [@carmichael1910]. Nella stessa nota dimostrò che $a^{560} \equiv 1 \pmod{561}$ per ogni elemento invertibile $a$, sebbene $561 = 3 \cdot 11 \cdot 17$ sia composto. Questi numeri portano ora il suo nome e il Capitolo 11 torna su di essi.

Whitfield Diffie e Martin Hellman pubblicarono il loro scambio nel 1976 [@diffie1976]. Il loro articolo propose anche l'idea di una chiave pubblica, che RSA rese concreta un anno dopo. Il metodo dei passi piccoli e passi grandi, l'@alg:ord-bsgs, fu descritto da Daniel Shanks intorno al 1971. Mostra perché il primo $p$ deve essere grande: un indice modulo $p$ richiede circa $\sqrt p$ passi con tale metodo.

Emil Artin formulò la sua congettura in una conversazione con Helmut Hasse nel 1927, con un'ipotesi sulla proporzione dei primi. I calcoli mostrarono successivamente che l'ipotesi richiede una correzione per alcuni valori di $a$ e la forma corretta è tuttora una congettura. Christopher Hooley la dimostrò nel 1967 sotto l'ipotesi di Riemann generalizzata [@hooley1967]. Senza tale ipotesi, Roger Heath-Brown dimostrò nel 1986 che al più due primi non la soddisfano [@heathbrown1986], a partire dal lavoro di Rajiv Gupta e Ram Murty. Ma a dicembre 2026 nessuna dimostrazione passata al vaglio dei revisori mostra per un singolo intero $a$ che è una radice primitiva modulo infiniti primi (@sec:ord-decimals).

## Dove porta

Il Capitolo 3 usa una radice primitiva per dimostrare il criterio di Eulero: un elemento invertibile modulo $p$ è un quadrato esattamente quando il suo indice è pari, il caso $k = 2$ del @thm:ord-power-residue. Il Capitolo 11 dimostra che $n$ è primo trovando un elemento invertibile di ordine $n - 1$, come nella @prop:ord-test, e studia i numeri di Carmichael. Il Capitolo 12 usa gli ordini per risolvere problemi con le potenze. Al di fuori di questo volume, A3 mostra che i gruppi del @thm:ord-which-n sono gruppi ciclici e che ogni gruppo abeliano finito è un prodotto di gruppi ciclici. Le funzioni su $(\mathbb{Z}/n\mathbb{Z})^{\times}$ costruite dagli indici conducono ai caratteri che Dirichlet usò per dimostrare che ogni progressione $a, a + n, a + 2n, \dots$ con $\gcd(a, n) = 1$ contiene infiniti primi.

## Altri libri

[@irelandrosen1990, Capitolo 4] dimostra la struttura di $(\mathbb{Z}/n\mathbb{Z})^{\times}$ per ogni $n$, con più algebra e meno esempi. [@nivenzuckerman1991, Sezione 2.8] tratta le radici primitive e i residui di potenza con molti esercizi. [@knuth1997, Sezione 3.2.1.2] usa $\lambda_C$ e le radici primitive per scegliere il moltiplicatore di un generatore di numeri casuali.
