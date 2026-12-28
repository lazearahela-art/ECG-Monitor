# Monitor ECG — AD8232 + Arduino + Python

Un sistem de monitorizare ECG (electrocardiogramă) în timp real, realizat cu ajutorul unui senzor de ritm cardiac cu un singur canal AD8232, al unui Arduino și al unui motor de vizualizare bazat pe Python. Scopul proiectului a fost de a depăși funcționalitățile unui simplu plotter serial și de a crea un sistem care să arate și să funcționeze asemenea unui monitor clinic real, utilizat pentru monitorizarea pacienților — interfață întunecată, formă de undă în mișcare, filtrare în timp real și afișarea pulsului în BPM.

## Prezentare generală

Arduino citește tensiunea analogică brută de la senzorul AD8232 și o transmite prin intermediul comunicației seriale. Python preia acest flux de date, îl procesează printr-un lanț de procesare digitală a semnalului, calculează ritmul cardiac în timp real și afișează toate informațiile într-un panou de monitorizare inspirat de monitoarele medicale din spitale.

## Funcționalități

- **Interfață grafică în stil clinic** — fundal negru, grilă asemănătoare hârtiei ECG și o formă de undă verde fosforescentă, care se deplasează continuu și prezintă un efect de estompare progresivă (imită monitoarele medicale reale, în locul unui grafic obișnuit cu derulare).
- **Afișare prin baleiere, fără derulare** — forma de undă este desenată de la stânga la dreapta într-o fereastră fixă de 4–5 secunde, folosind o bară de ștergere progresivă, păstrând forma reală a bătăilor inimii fără distorsiunile specifice graficelor cu derulare.
- **Procesare digitală a semnalului în timp real** — un lanț de filtrare în trei etape curăță semnalul brut înainte de afișare:
  - Filtru trece-sus (aproximativ 0,5 Hz) pentru eliminarea variațiilor liniei de bază cauzate de respirație și mișcare.
  - Filtru trece-jos (aproximativ 40–150 Hz) pentru reducerea zgomotului muscular de înaltă frecvență.
  - Filtru Notch (50/60 Hz) pentru eliminarea interferențelor produse de rețeaua electrică.
- **Calcularea ritmului cardiac în timp real (BPM)** — algoritm dinamic de detectare a vârfurilor (o versiune simplificată a metodei Pan-Tompkins), care utilizează un prag variabil și măsoară intervalele R-R dintre bătăile consecutive ale inimii. Astfel, valoarea BPM se actualizează la fiecare bătaie, nu doar o dată pe minut.
- **Detectarea deconectării electrozilor** — afișează intermitent un avertisment dacă Arduino detectează un semnal liniar sau un electrod deconectat.
- **Afișarea diagnosticelor sistemului** — prezintă în timp real rata de eșantionare și rata pierderilor de date.
- **Arhitectură cu două fire de execuție (dual-thread)** — un fir de execuție secundar gestionează preluarea datelor seriale într-o coadă sigură pentru acces concurent (thread-safe queue), în timp ce firul principal rulează interfața grafică la o frecvență constantă de 60 FPS. Astfel, filtrarea și afișarea nu blochează colectarea datelor.

## Hardware

- Arduino (Uno/Nano sau compatibil).
- Modul senzor ECG AD8232 cu un singur canal.
- Electrozi ECG și cablurile aferente.
- Cablu USB pentru comunicația serială.

## Software

- **Arduino IDE** — firmware-ul care preia semnalul de la senzorul AD8232 și îl transmite prin comunicație serială.
- **Python** — pentru procesarea semnalului și interfața de vizualizare în timp real (realizată cu PyQtGraph în loc de Matplotlib, deoarece Matplotlib nu oferă performanțe suficiente pentru o afișare fluidă, în timp real și cu o rată ridicată de cadre).

## Modul de funcționare

1. **Arduino** preia semnalul ECG analogic de la AD8232 și transmite valori întregi brute prin comunicația serială.
2. **Firul de preluare a datelor (Python)** citește continuu bufferul serial și introduce eșantioanele brute într-o coadă FIFO (primul intrat, primul ieșit).
3. **Lanțul de filtrare** procesează fiecare eșantion în următoarea ordine: filtru trece-sus → filtru trece-jos → filtru Notch.
4. **Detectarea vârfurilor** urmărește forma de undă filtrată, ajustând dinamic pragul de detecție pe baza mediei ultimelor bătăi ale inimii și identificând un vârf R atunci când semnalul depășește acest prag.
5. **Calcularea BPM** măsoară timpul dintre două vârfuri R consecutive și îl transformă în bătăi pe minut:

   `BPM = 60 / (timpul dintre două vârfuri, exprimat în secunde)`

6. **Bucla de afișare** reprezintă forma de undă filtrată, valoarea curentă BPM, starea electrozilor și informațiile de diagnosticare în interfața grafică, la o frecvență de 60 FPS.

## Instalare și configurare

1. Conectează modulul AD8232 la Arduino (electrozii RA/LA/RL se conectează la electrozii corespunzători, iar ieșirea modulului se conectează la un pin analogic).
2. Încarcă programul Arduino (sketch) folosind Arduino IDE.
3. Instalează bibliotecile necesare pentru Python (de exemplu, `pyserial`, `pyqtgraph`, `numpy` și/sau `scipy` pentru filtrarea semnalului).
4. Rulează scriptul Python și selectează portul serial corespunzător.

## Observații

Acest proiect a fost realizat ca o experiență practică de explorare a achiziției semnalelor biomedicale și a procesării digitale a semnalelor în timp real (DSP). Scopul a fost utilizarea unui senzor destinat proiectelor hobby împreună cu un lanț de procesare similar celui întâlnit în echipamentele reale de monitorizare clinică, incluzând filtrarea semnalului, ajustarea dinamică a pragului de detecție și calcularea în timp real a ritmului cardiac (BPM).

**Notă:** Acest proiect are scop educațional și experimental și nu este destinat utilizării pentru diagnostic medical sau pentru monitorizarea clinică a pacienților.