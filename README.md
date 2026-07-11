# Paw-Spital - Proiect de Practică

## 1. Descrierea Temei și Motivația
**Tema:** Platformă web pentru managementul unei clinici veterinare (Paw-Spital).

**De ce am ales această temă?**
Am ales această temă din dorința de a eficientiza activitățile zilnice dintr-o clinică veterinară, facilitând gestionarea programărilor, a pacienților (animale) și a proprietarilor acestora. Într-un mediu în care timpul este esențial, o platformă digitală centralizată ajută la reducerea erorilor umane, optimizează fluxul de lucru al medicilor și îmbunătățește interacțiunea cu clienții.

## 2. Modul de Implementare, Tehnologii și Medii de Dezvoltare
**Arhitectură:** Aplicația respectă arhitectura MVC (Model-View-Controller), oferind o separare clară între logica de business, accesul la date și interfața utilizatorului.

**Tehnologii Folosite:**
*   **Backend:** limbajul C# folosind framework-ul **ASP.NET Core (.NET 10)**.
*   **Bază de date:** **SQLite** împreună cu **Entity Framework Core** (Code-First), asigurând un management eficient al datelor și o rulare facilă fără a necesita configurarea unui server extern complex.
*   **Autentificare și Securitate:** **ASP.NET Core Identity** pentru gestionarea conturilor de utilizator, a rolurilor și securizarea accesului la funcționalități.
*   **Frontend:** HTML5, CSS3, JavaScript, Razor Pages și **Bootstrap** pentru un design responsiv și o experiență de utilizare plăcută pe orice dispozitiv.

**Medii de Dezvoltare (IDE):**
*   Visual Studio 2022 / Visual Studio Code

## 3. Modul de Funcționare, Rezultate și Contribuții
**Mod de Funcționare:**
Aplicația permite utilizatorilor (medici veterinari, staff sau clienți) să interacționeze cu sistemul în funcție de rolul și permisiunile pe care le au. Printre funcționalitățile principale se numără:
*   Înregistrarea și autentificarea securizată a utilizatorilor.
*   Gestionarea pacienților (vizualizare, adăugare, editare, ștergere fișe medicale).
*   Programarea consultațiilor și urmărirea istoricului medical.

**Rezultate:**
S-a obținut o aplicație web funcțională, robustă și rapidă, care demonstrează cu succes integrarea unui backend modern cu o bază de date relațională și o interfață intuitivă.

**Contribuții Personale:**
*   Proiectarea și crearea modelelor de date în Entity Framework.
*   Implementarea Controllerelor pentru gestionarea principalelor entități din clinică.
*   Dezvoltarea interfețelor de utilizator (View-uri Razor) pentru vizualizarea și editarea datelor.
*   Configurarea bazei de date și integrarea sistemului de autentificare.

## 4. Capturi de Ecran (Screenshots)

> [!NOTE]
> *Mai jos sunt placeholder-urile pentru capturi de ecran. Adăugați pozele în folderul proiectului și înlocuiți calea din paranteze (ex: `imagini/homepage.png`) cu denumirea reală a pozei.*

### Pagina Principală (Home Page)
Aici este prezentată pagina de landing a platformei, oferind utilizatorilor informații generale și opțiuni rapide de navigare.
![Pagina Principală](imagini/landing_page.png)

### Panoul de Autentificare / Înregistrare
Formularul prin care utilizatorii își pot crea conturi și se pot autentifica în platformă.
![Panoul de Autentificare](imagini/login_screen.png)

### Lista de Pacienți / Dashboard
Ecran care demonstrează modul în care datele sunt extrase din baza de date și afișate sub formă de tabel sau listă.
![Lista de Pacienți](imagini/gestionare_programari_pacienti_adminview.png)

### Formular Adăugare Date
Exemplu de validare și inserare a datelor (ex: adăugare pacient nou) folosind un formular creat în platformă.
![Formular Adăugare](imagini/programare_userview.png)
