# Cerințe — React Basics

## 1. Scop

Un proiect de învățare în care cursantul parcurge, pas cu pas, toate conceptele obligatorii pentru a înțelege React și a putea construi singur aplicații React.

Proiectul **nu** este o aplicație generată de la început. Codul apare treptat, lecție cu lecție, pe măsură ce fiecare concept este explicat, înțeles și aplicat.

## 2. Public țintă

- QA începători în dezvoltarea web.
- Cunosc deja un alt limbaj de programare (de regulă Java): variabile, tipuri, clase, colecții, funcții.
- **Nu** au experiență cu JavaScript, TypeScript sau React.
- Au noțiuni minime de HTML și CSS.

Consecință: fiecare concept nou se leagă, unde are sens, de ceva cunoscut din Java, iar diferențele care surprind (de exemplu imutabilitatea state-ului, `this`, tipurile structurale) sunt spuse explicit.

## 3. Obiective de învățare

La finalul cursului, cursantul poate:

1. Să citească și să scrie JavaScript modern și TypeScript de bază.
2. Să explice ce este o componentă, ce sunt props și state și cum circulă datele într-o aplicație React.
3. Să construiască o interfață din componente mici, reutilizabile.
4. Să gestioneze evenimente, formulare, liste și randare condițională.
5. Să încarce date de la un API și să trateze stările de loading, eroare și succes.
6. Să partajeze state între componente (lifting state up, Context) și să extragă logica în custom hooks.
7. Să folosească corect vocabularul React (vezi [Glosar](#8-glosar-de-termeni)).

## 4. Mod de lucru

Regula centrală: **agentul AI ghidează, nu generează aplicația**.

Fiecare lecție urmează aceiași pași:

1. **Explicație** — conceptul, pe scurt, în română.
2. **Analogie cu Java** — asemănări și diferențe, acolo unde ajută.
3. **Exemplu minimal** — câteva linii de cod care arată doar conceptul.
4. **Exercițiu** — o sarcină mică și clară pentru cursant.
5. **Cursantul scrie codul.**
6. **Verificare** — agentul citește codul, confirmă ce e corect și dă indicii pentru ce nu e; nu rescrie soluția.
7. **Recapitulare** — termenii noi și ce urmează.

Reguli:

- Un singur concept pe rând; nu se sare peste lecții și nu se folosesc concepte încă nepredate.
- Soluția completă se oferă doar dacă cursantul o cere explicit.
- Se trece la lecția următoare doar după confirmarea cursantului.

### Cine scrie ce (mod mixt)

| Agentul scrie | Cursantul scrie |
|---|---|
| Configurare și scaffold (Vite, TypeScript, lint) | Codul care ține de conceptul lecției curente |
| CSS și markup de umplutură | Componentele, hook-urile și logica exercițiului |
| Fișiere-schelet cu `TODO` pentru exercițiu | Completarea `TODO`-urilor |

## 5. Stack tehnic

- **React** cu **TypeScript**, proiect creat cu **Vite**.
- **npm** ca manager de pachete.
- **CSS simplu** (fără framework-uri de UI).
- Doar function components și hooks (fără class components).
- Fără alte biblioteci, cu excepția celor adăugate de scaffold. O dependență nouă se adaugă doar cu acordul cursantului.

## 6. Structura proiectului

Fără o aplicație unică: fiecare concept are un exercițiu mic și independent, într-o singură aplicație Vite.

```
src/
  lessons/
    01-modern-js/
    02-typescript/
    03-jsx/
    ...
  App.tsx        # afișează lecția curentă
```

Scaffold-ul se face în lecția 0, nu înainte.

## 7. Curriculum

Lista se bifează pe măsură ce lecțiile sunt finalizate. Prima lecție nebifată este lecția curentă.

- [ ] **0. Setup** — Node, npm, Vite, structura proiectului, cum pornește aplicația
- [ ] **1. JavaScript modern (pentru cei care vin din Java)** — `let`/`const`, arrow functions, template strings, destructuring, spread/rest, module (`import`/`export`), `map`/`filter`/`reduce`, promises și `async`/`await`
- [ ] **2. TypeScript esențial** — tipuri de bază, `type` și `interface`, union types, tipuri opționale, generics de bază
- [ ] **3. JSX și randare** — ce este JSX, expresii în JSX, diferențe față de HTML
- [ ] **4. Componente și compoziție** — function components, arbore de componente, reutilizare
- [ ] **5. Props** — transmiterea datelor, tiparea props, `children`
- [ ] **6. Evenimente** — event handlers, obiectul event, transmiterea de funcții ca props
- [ ] **7. State** — `useState`, re-render, imutabilitate
- [ ] **8. Randare condițională** — `&&`, operatorul ternar, early return
- [ ] **9. Liste și `key`** — `map` în JSX, de ce este nevoie de `key`
- [ ] **10. Formulare** — controlled inputs, submit, validare simplă
- [ ] **11. Lifting state up** — state partajat, flux de date unidirecțional
- [ ] **12. `useEffect`** — efecte secundare, dependency array, cleanup
- [ ] **13. Fetch de date** — `fetch`, stări de loading / eroare / succes
- [ ] **14. `useRef`** — referințe la elemente DOM, valori care nu declanșează re-render
- [ ] **15. Context** — `createContext`, Provider, `useContext`
- [ ] **16. `useReducer`** — state complex, actions, reducer
- [ ] **17. Custom hooks** — extragerea și reutilizarea logicii

### Criterii de finalizare a unei lecții

O lecție este încheiată când:

- exercițiul rulează fără erori (în browser și la compilarea TypeScript);
- cursantul a scris singur codul conceptului;
- cursantul poate explica în cuvintele lui conceptul și termenii noi;
- lecția este bifată în lista de mai sus.

## 8. Glosar de termeni

Termenii rămân în engleză, așa cum apar în documentație și în echipe.

| Termen | Explicație |
|---|---|
| **Component** | Funcție care primește props și returnează ce trebuie afișat. Unitatea de bază a interfeței. |
| **JSX** | Sintaxă asemănătoare cu HTML, scrisă în JavaScript/TypeScript, care descrie interfața. |
| **Props** | Datele primite de o componentă de la părinte. Sunt read-only. |
| **Children** | Conținutul pus între tag-urile unei componente, primit prin prop-ul `children`. |
| **State** | Date interne ale unei componente care, atunci când se schimbă, provoacă re-render. |
| **Render / Re-render** | Apelarea componentei pentru a calcula ce se afișează; se repetă la schimbarea state-ului sau a props. |
| **Hook** | Funcție care începe cu `use` și oferă componentelor funcționalități React (state, efecte, context). |
| **Event handler** | Funcție apelată la o acțiune a utilizatorului (click, input, submit). |
| **Controlled input** | Câmp de formular a cărui valoare este ținută în state. |
| **Key** | Identificator unic dat elementelor dintr-o listă, ca React să le poată urmări. |
| **Lifting state up** | Mutarea state-ului în cel mai apropiat părinte comun, pentru a-l partaja. |
| **Side effect** | Orice interacțiune cu exteriorul componentei (fetch, timer, DOM), gestionată cu `useEffect`. |
| **Dependency array** | Lista de valori care decide când se rulează din nou un efect. |
| **Ref** | Valoare păstrată între render-uri, care nu declanșează re-render; folosită și pentru acces la DOM. |
| **Context** | Mecanism de a transmite date în arborele de componente fără a le pasa prin props la fiecare nivel. |
| **Reducer** | Funcție care primește state-ul curent și o acțiune și returnează noul state. |
| **Custom hook** | Hook scris de noi, care grupează logică reutilizabilă. |
| **Immutability** | State-ul nu se modifică direct; se creează o valoare nouă. |

## 9. Limbă

- Explicațiile și conversația cu agentul: **română**.
- Codul, identificatorii, comentariile din cod și mesajele de commit: **engleză**.
- Acest document rămâne în română; `README.md` și instrucțiunile pentru agenți sunt în engleză.

## 10. În afara scopului

- React Router și navigarea între pagini.
- Testare automată (Vitest, React Testing Library, end-to-end).
- Biblioteci de state management (Redux, Zustand etc.).
- Biblioteci de UI și framework-uri CSS.
- Backend propriu, autentificare, deployment.
- Class components și API-uri React vechi.

Acestea pot deveni module ulterioare, după finalizarea curriculumului de mai sus.
