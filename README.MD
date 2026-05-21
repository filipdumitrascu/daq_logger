# DAQ Logger
### 343C3 Dumitrascu Filip-Teodor

Sistem simulat de achizitie si logare de date, implementat in LabVIEW.
Aplicatia genereaza periodic masuratori simulate, le acumuleaza printr-un
state machine, le scrie pe loturi intr-un fisier (ASCII sau binar), si
afiseaza in paralel starea sistemului.

## Structura proiectului

- **Main.vi** — VI-ul de top. Contine cele trei bucle paralele (Producer,
  Consumer, Monitor), gestioneaza Queue / Notifier / Semaphore si trateaza
  erorile la final.
- **Write Measurements.vi** — subVI care primeste array-ul de masuratori si
  formatul de fisier, deschide fisierul, scrie datele in formatul ales,
  inchide fisierul. Are connector pane cu error in / error out expuse.
- **typedefs/Measurement.ctl** — cluster (Type Def) cu Timestamp (DBL),
  Value (DBL), Channel ID (enum). Elementul transportat de Queue.
- **typedefs/State.ctl** — enum (Type Def) cu starile masinii de stari:
  Idle, Acquiring, Logging, Stopping.
- **typedefs/FileFormat.ctl** — enum (Type Def) cu valorile ASCII si
  Binary, citit de subVI-ul de scriere pentru a alege formatul.

## Cele trei bucle (in Main.vi)

- **Producer** — While Loop care, la fiecare 200 ms, construieste un
  Measurement cu Bundle By Name (Tick Count pentru Timestamp, Random
  Number * 100 pentru Value) si il pune in coada cu Enqueue Element.
  Se opreste la apasarea butonului Stop.
- **Consumer / State Machine** — While Loop cu Case Structure pe enumul
  State si doua shift registers (starea curenta, array-ul de masuratori
  acumulate). Scoate masuratori din coada in starea Acquiring, le
  acumuleaza cu Build Array; cand array-ul ajunge la 10 elemente,
  tranzitioneaza la Logging, scrie pe disc, goleste array-ul si revine in
  Acquiring. La eroare (coada eliberata) tranzitioneaza la Stopping.
- **Monitor** — While Loop care asculta cu Wait on Notification si
  actualizeaza indicatorul Status de pe front panel cu ultimul mesaj
  primit.

## Mecanisme de sincronizare

- **Queue** (element type: Measurement) — comunicare producator-consumator
  intre Producer si Consumer. Fiecare masuratoare este consumata exact o
  data.
- **Notifier** (element type: string) — broadcast de mesaje text catre
  Monitor. Consumer trimite "Acquiring started" (in Idle), "Logging done"
  (in Logging, dupa scriere), si "Stopped" (in Stopping).
- **Semaphore** (size = 1) — protejeaza apelul subVI-ului de scriere.
  Acquire inainte de scriere, Release dupa Send Notification, ambele in
  cazul Logging. Demonstrativ pentru un singur writer; arhitectura suporta
  scriere concurenta daca s-ar adauga un al doilea writer.

## Flow de rulare

**La pornire (apesi Run):**

1. Obtain Queue, Obtain Notifier, Obtain Semaphore Reference se executa
   in afara buclelor si pregatesc refnum-urile.
2. Cele trei bucle pornesc in paralel.
3. Consumer porneste in starea Idle, trimite imediat "Acquiring started"
   prin Notifier si tranzitioneaza la Acquiring.
4. Monitor afiseaza "Acquiring started" pe front panel, in indicatorul
   Status.

**In timpul rularii:**

5. Producer genereaza la fiecare 200 ms un Measurement si il pune in
   coada.
6. Consumer scoate masuratorile din coada in starea Acquiring si le adauga
   in array-ul din shift register. Indicatorul Measurement (element) de pe
   front panel afiseaza ultima masuratoare scoasa.
7. Cand array-ul ajunge la 10 elemente, Consumer trece in Logging.
8. In Logging: Acquire Semaphore, apoi subVI-ul de scriere deschide
   fisierul (in calea configurata in subVI), scrie cele 10 masuratori in
   formatul ales prin controlul FileFormat (ASCII sau Binary), inchide
   fisierul. Apoi Send Notification "Logging done", apoi Release
   Semaphore. Array-ul este golit cu Initialize Array si starea revine la
   Acquiring.
9. Monitor afiseaza "Logging done" in Status.
10. Ciclul se repeta: dupa fiecare 10 masuratori, se face inca un lot.

**La apasarea butonului Stop:**

11. Producer iese din bucla.
12. Release Queue elibereaza coada, refnum-ul devine invalid.
13. Consumer, la urmatorul Dequeue Element, primeste eroare (refnum
    invalid). Status-ul erorii forteaza, prin Select, tranzitia la
    Stopping.
14. In Stopping: Send Notification "Stopped", apoi conditional terminal-ul
    primeste True si Consumer iese din bucla.
15. Monitor afiseaza "Stopped".
16. Release Notifier elibereaza notifier-ul. Wait on Notification din
    Monitor primeste eroare, conditional terminal-ul devine True si
    Monitor iese din bucla.
17. Release Semaphore Reference elibereaza semaphore-ul.
18. Simple Error Handler primeste eroarea finala. Daca nu sunt erori
    neasteptate, programul se termina curat.

## Pe front panel (ce vizualizezi)

- **Stop** (buton) — opreste Producer si declanseaza secventa de oprire.
- **FileFormat** (enum control) — alegi ASCII sau Binary inainte de Run.
- **element** (indicator Measurement) — ultima masuratoare scoasa din
  coada.
- **Status** (indicator string) — ultimul mesaj primit prin Notifier.

## Format fisiere de iesire

- **ASCII** — array-ul de Measurement este transformat in array de
  numere (Value) cu un For Loop si Unbundle By Name, apoi convertit in
  string cu Array To Spreadsheet String (format "%.3f"), apoi scris cu
  Write to Text File.
- **Binary** — array-ul de numere este scris direct cu Write to Binary
  File.