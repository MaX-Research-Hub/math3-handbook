---
title: Estensioni ciclotomiche
source: content/A5-galois-theory/07-cyclotomic/index.md
source_hash: "037a6bda"
translator: agent
reviewed_by: ""
---

Il campo $\mathbb{Q}(\zeta_n)$, generato da $\zeta_n = e^{2\pi i/n}$, è la seconda famiglia dopo i campi finiti in cui il teorema fondamentale si può applicare a mano. Il suo gruppo di Galois è il gruppo degli elementi invertibili modulo $n$. Così ogni sottogruppo si può elencare, e ogni sottocampo si trova come somma di radici dell'unità su una classe laterale.

Per $n = 7$ il gruppo è ciclico di ordine 6, e ha un sottogruppo di ordine 2 e uno di ordine 3. Il sottogruppo $\{1, -1\}$ accoppia ogni radice con la sua coniugata, e le somme delle coppie sono i numeri $2\cos(2\pi k/7)$. Il sottogruppo $\{1, 2, 4\}$ divide le sei radici in due terne, e le somme delle terne sono $(-1 \pm \sqrt{-7})/2$ (@fig:cycl-opening).

::: figure fig:cycl-opening {fig=a5-cycl-opening width=0.95}
Le sei radici primitive settime dell'unità $\zeta^k$, $\zeta = e^{2\pi i/7}$, raggruppate in due modi. A sinistra: le terne $\{\zeta, \zeta^2, \zeta^4\}$ e $\{\zeta^3, \zeta^5, \zeta^6\}$, le cui somme $(-1 \pm \sqrt{-7})/2$ generano $\mathbb{Q}(\sqrt{-7})$. A destra: le coppie $\{\zeta^k, \zeta^{-k}\}$, le cui somme $2\cos(2\pi k/7)$ generano il campo cubico $\mathbb{Q}(\cos(2\pi/7))$.
:::

Il capitolo costruisce dapprima il polinomio ciclotomico $\Phi_n$, il polinomio minimo di $\zeta_n$, e dimostra che è irriducibile su $\mathbb{Q}$ per ogni $n$. La dimostrazione riduce modulo molti primi, uno alla volta, e usa l'applicazione di Frobenius. Poi il gruppo di Galois è $(\mathbb{Z}/n\mathbb{Z})^\times$, e le somme su classi laterali, i periodi di Gauss, generano i sottocampi.

Seguono tre risultati classici. I periodi di Gauss per $p = 17$ danno una torre di quattro passi quadratici, e quindi una costruzione del poligono regolare di 17 lati. Il poligono regolare di $n$ lati è costruibile esattamente quando $\varphi(n)$ è una potenza di 2. E ogni campo quadratico è contenuto in un campo ciclotomico. Il teorema di Kronecker e Weber, enunciato qui, afferma lo stesso per ogni campo con gruppo di Galois abeliano. Le ultime due sezioni riducono $\Phi_n$ modulo un primo e collegano il capitolo alla reciprocità quadratica.

## Obiettivi

Dopo questo capitolo saprai:

- contare le radici dell'unità in un campo e riconoscere quelle primitive;
- calcolare $\Phi_n$ da $x^n - 1 = \prod_{d \mid n} \Phi_d$, e spiegare perché i suoi coefficienti sono interi;
- dimostrare che $\Phi_n$ è irriducibile su $\mathbb{Q}$, così che $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$;
- identificare $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$ con $(\mathbb{Z}/n\mathbb{Z})^\times$, e disegnare i reticoli di sottogruppi e sottocampi per $n$ piccoli;
- trovare un sottocampo di $\mathbb{Q}(\zeta_p)$ dai periodi di Gauss, ed esprimere $\cos(2\pi/17)$ con radici quadrate;
- decidere quali poligoni regolari sono costruibili;
- trovare il sottocampo quadratico di $\mathbb{Q}(\zeta_p)$, e collocare un campo quadratico dentro un campo ciclotomico;
- prevedere come $\Phi_n$ si scompone modulo un primo $q$, e dimostrare che esistono infiniti primi $q \equiv 1 \pmod n$.

## Prerequisiti

Dal Capitolo 6 servono il [[galois-group|gruppo di Galois]], le [[galois-extension|estensioni di Galois]] (@thm:ftgt-galois-equiv) e il teorema fondamentale (@thm:ftgt-fundamental). Dal Capitolo 5 servono l'[[frobenius-automorphism|automorfismo di Frobenius]] e i coniugati di un elemento di un campo finito (@prop:ffld-conjugates). Dal Capitolo 3 servono i [[constructible-number|numeri costruibili]] e i [[fermat-prime|primi di Fermat]] (@thm:rcc-polygon-necessary). Da A4 servono il [[gauss-lemma|lemma di Gauss]] (@prop:pring-irreducible-over-fraction-field), l'[[frobenius-map|applicazione di Frobenius]] e la riduzione di un polinomio modulo un primo (@thm:irrt-mod-p). Dal Capitolo 4 serve il criterio della derivata per le radici multiple (@thm:sepn-multiple-root). Da A3 servono la funzione di Eulero $\varphi$ (@def:euler-phi), il [[group-of-units|gruppo degli elementi invertibili]] $U(n)$ (@def:grp-units-mod-n), i [[cyclic-group|gruppi ciclici]] e il fatto che un sottogruppo finito di $F^\times$ è ciclico (@prop:fab-field-cyclic).
