Prototipul: https://www.figma.com/site/rUUT0625NumqTO9c8M4gcZ/Untitled?node-id=0-1&t=DKyuWLVbeEwtCS8x-1
Sistem de Gestionare a unei Biblioteci (Library Management System)

O aplicație web modernă și intuitivă destinată automatizării și eficientizării activităților dintr-o bibliotecă. Sistemul permite administrarea catalogului de cărți, gestionarea utilizatorilor (cititori și bibliotecari) și urmărirea în timp real a împrumuturilor și returnărilor.


Aplicația este împărțită în funcționalități clare, adresate atât administratorilor (bibliotecarilor), cât și utilizatorilor finali (cititorilor):

* **Gestiunea Cărților (Catalog):**
  * Adăugarea, editarea și ștergerea volumelor.
  * Căutare avansată și filtrare după titlu, autor, categorie (domeniu), ISBN sau disponibilitate.
  * Evidența stocurilor (număr total de exemplare vs. exemplare disponibile).
* **Gestiunea Utilizatorilor:**
  * Autentificare și autorizare bazată pe roluri (`Administrator / Bibliotecar` și `Cititor`).
  * Administrarea profilurilor cititorilor (date de contact, istoric, status cont).
* **Fluxul de Împrumuturi și Returnări:**
  * Înregistrarea împrumuturilor cu termene limită automate.
  * Procesarea returnărilor și actualizarea instantanee a stocului.
  * Calculul penalizărilor pentru întârzieri și notificarea cărților nereturnate la timp.
* **Raportare și Statistici:**
  * Vizualizarea celor mai împrumutate cărți, a cititorilor activi și a listei de volume restante.
  * Proiectul urmează o **arhitectură stratificată (Layered Architecture)** și modulară, care separă responsabilitățile pentru o mentenanță ușoară și scalabilitate:

1. **Nivelul de Prezentare (Frontend / UI):**
   * Interfața web responsivă prin care utilizatorii interacționează cu sistemul. Comunică exclusiv prin cereri REST API (format JSON) cu serverul.
2. **Nivelul de Control (API / Controllers):**
   * Punctul de intrare în backend. Primește cererile de la client, validează datele de intrare și verifică permisiunile de acces (autentificare).
3. **Nivelul de Business (Services / Module funcționale):**
   * Conține logica propriu-zisă a aplicației, împărțită în module independente:
     * *Modulul Catalog:* gestionează regulile legate de cărți și autori.
     * *Modulul Împrumuturi:* verifică dacă un cititor poate împrumuta (ex. nu are restanțe, nu a depășit limita de cărți) și calculează datele de scadență.
     * *Modulul Utilizatori:* gestionează sesiunile și rolurile.
4. **Nivelul de Acces la Date (Data Access / Repositories & Models):**
   * Intermediază comunicarea dintre aplicație și baza de date relațională, mapând tabelele în obiecte.
5. **Nivelul de Persistență (Baza de Date):**
   * Stochează permanent datele structurate


