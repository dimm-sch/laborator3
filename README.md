# Raport Lucrare de Laborator Nr. 3

## Informații generale

**Student:** Darii Dumitru
**Grupa:** IAFR2301
**Profesor:** Borș Dumitru
**Disciplina:** Containerizare și virtualizare

---

## Tema lucrării

**Lucrul cu containere Docker — server web Apache într-un container Ubuntu**

---

## 1. Scopul și sarcinile lucrării

### Scopul lucrării
Însușirea operațiilor de bază cu containere Docker: crearea, configurarea și rularea unui container bazat pe Ubuntu, instalarea serverului web Apache și publicarea unei pagini HTML simple în interiorul containerului.

### Sarcinile lucrării
- Crearea și clonarea unui repozitoriu GitHub pentru lucrare
- Lansarea unui container Docker bazat pe Ubuntu în mod interactiv
- Instalarea și configurarea serverului web Apache în container
- Maparea porturilor între container și sistemul gazdă
- Modificarea conținutului web servit de Apache
- Verificarea funcționării serverului web prin browser

---

## 2. Descrierea pașilor realizați

### 2.1 Pregătirea repozitoriului
S-a creat un repozitoriu nou cu numele `laborator3` pe GitHub. Repozitoriul a fost clonat local și s-a creat structura de directoare necesară:
```bash
git clone https://github.com/<utilizatorul_tău>/laborator3.git
cd laborator3
mkdir laborator3
```

### 2.2 Lansarea containerului Ubuntu
S-a lansat un container Docker în mod interactiv cu maparea portului 80 din container la portul 8000 al gazdei:
```bash
docker run -ti -p 8000:80 --name laborator3 ubuntu bash
```

### 2.3 Configurarea containerului
În interiorul containerului s-au efectuat următoarele operații:
- Actualizarea listei de pachete: `apt update`
- Instalarea serverului Apache: `apt install apache2 -y`
- Pornirea serviciului Apache: `service apache2 start`

### 2.4 Verificarea funcționării serverului web
S-a accesat adresa `http://localhost:8000/` în browser pentru a verifica funcționarea corectă a serverului Apache.

### 2.5 Modificarea conținutului site-ului

S-a verificat conținutul directorului web cu `ls -l /var/www/html/` și s-a înlocuit pagina implicită:
```bash
echo '<h1>Hello, World!</h1>' > /var/www/html/index.html
```

Pagina a fost reîncărcată în browser pentru a verifica modificările.

### 2.6 Încheierea lucrului
S-a ieșit din sesiunea Bash cu comanda `exit`, ceea ce a oprit containerul. S-a verificat lista containerelor cu `docker ps -a`.

---

## 3. Capturi de ecran

### 3.1 Lansarea containerului

![image1](/images/image1.png)
*Comanda docker run cu parametrii specificați și intrarea în containerul Ubuntu*

### 3.2 Instalarea Apache

![image2](/images/image2.png)
*Procesul de actualizare a pachetelor și instalarea Apache2 în container*

### 3.3 Pornirea serviciului Apache

![image3](/images/image3.png)
*Comanda service apache2 start și confirmarea pornirii serviciului*

### 3.4 Pagina implicită Apache

![image4](/images/image4.png)
*Pagina standard Apache afișată în browser la adresa localhost:8000*
### 3.5 Modificarea conținutului site-ului

![image5](/images/image5.png)
*Modificarea conținutului site-ului*

![image6](/images/image6.png)
*Pagina personalizată Hello, World! afișată în browser la localhost:8000*

### 3.6 Verificarea containerelor

![image7](/images/image7.png)
*Rezultatul comenzii `docker ps -a` arătând containerul laborator3*

---

## 4. Răspunsuri la întrebările de control

### 1. Ce face comanda docker run -ti -p 8000:80 ubuntu bash?

Această comandă creează și pornește un nou container Docker cu următoarele caracteristici:

- `docker run` — creează și pornește un nou container
- `-ti` — combină două flag-uri:
  - `-t` (--tty): alocă un pseudo-terminal
  - `-i` (--interactive): menține STDIN deschis, permițând interacțiunea
- `-p 8000:80` — mapează portul 80 din container la portul 8000 al sistemului gazdă
- `ubuntu` — specifică imaginea de bază Ubuntu care va fi folosită
- `bash` — comanda care va fi executată la pornirea containerului (deschide shell-ul Bash)

În esență, comanda creează un container Ubuntu interactiv în care putem executa comenzi direct, și face serverul web din container (care ascultă pe portul 80) accesibil de pe sistemul gazdă la portul 8000.

### 2. La ce este folosit parametrul -p?

Parametrul `-p` (sau `--publish`) este folosit pentru **maparea porturilor** (port mapping/port forwarding) între containerul Docker și sistemul gazdă.

**Sintaxa:** `-p [port_gazdă]:[port_container]`

**Funcții:**
- Permite accesul la serviciile care rulează în container de pe sistemul gazdă
- Expune porturile containerului către exterior
- Permite rularea mai multor containere cu același serviciu, fiecare mapat la porturi diferite pe gazdă

**În cazul nostru:** `-p 8000:80`
- Portul 80 din container (unde Apache ascultă) este mapat la portul 8000 al gazdei
- Accesând `localhost:8000` pe sistemul gazdă, ajungem efectiv la portul 80 din container
- Acest lucru este util deoarece portul 80 pe gazdă ar putea fi deja ocupat

### 3. Cum se poate verifica dacă Apache funcționează corect în container?

Există mai multe metode de verificare:

**Din browser (de pe sistemul gazdă):**
- Accesarea adresei `http://localhost:8000/`
- Dacă Apache funcționează, va apărea pagina implicită sau pagina configurată

**Din interiorul containerului:**
- Verificarea statusului serviciului:
```bash
  service apache2 status
```
- Testarea cu curl:
```bash
  curl http://localhost
```
- Verificarea proceselor:
```bash
  ps aux | grep apache2
```

**Din sistemul gazdă:**
- Folosind curl pentru a testa portul mapat:
```bash
  curl http://localhost:8000
```

**În Docker Desktop:**
- Vizualizarea containerelor active și verificarea dacă portul 8000 este listat

### 4. Unde este stocat conținutul web în containerul Apache?

Conținutul web în containerul Apache este stocat în directorul:
```
/var/www/html/
```

**Detalii:**
- Acesta este directorul de bază (document root) implicit pentru Apache pe sistemele bazate pe Debian/Ubuntu
- Fișierul principal servit este `index.html` (sau `index.php` dacă PHP este instalat)
- Apache caută automat un fișier index în acest director când se accesează domeniul fără a specifica un fișier anume
- Permisiunile directorului sunt configurate astfel încât Apache să poată citi fișierele

**Structura tipică:**
```
/var/www/html/
├── index.html      (pagina principală)
├── css/            (stiluri)
├── js/             (scripturi)
└── images/         (imagini)
```

### 5. Cum se poate înlocui pagina implicită a serverului cu una proprie?

Există mai multe metode pentru a înlocui pagina implicită:

**Metoda 1 - Editare directă (folosită în laborator):**
```bash
echo '<h1>Hello, World!</h1>' > /var/www/html/index.html
```
Această comandă suprascrie complet fișierul `index.html` cu conținutul nou.

**Metoda 2 - Folosind un editor de text:**
```bash
apt install nano -y
nano /var/www/html/index.html
```
Apoi editați conținutul și salvați fișierul.

**Metoda 3 - Copierea unui fișier pregătit:**
```bash
cp /cale/către/pagina_mea.html /var/www/html/index.html
```

**Metoda 4 - Folosind COPY în Dockerfile:**
```dockerfile
COPY ./my-page.html /var/www/html/index.html
```

**Metoda 5 - Montarea unui volum:**
```bash
docker run -v /cale/locală:/var/www/html -p 8000:80 ubuntu
```

După modificare, este recomandat să reîmprospătați pagina în browser (F5 sau Ctrl+R) pentru a vedea schimbările.

### 5. Ce se întâmplă cu modificările după ștergerea containerului?

**Toate modificările efectuate în container sunt pierdute definitiv** după ștergerea containerului.

**Explicație:**
- Containerele Docker sunt **efemere** (temporare) prin design
- Modificările făcute în sistemul de fișiere al containerului (inclusiv fișierul `index.html` modificat, pachetele instalate, configurările) sunt stocate doar în layer-ul writable al containerului
- Când containerul este șters cu `docker rm`, acest layer este eliminat complet
- Imaginea de bază (`ubuntu`) rămâne neschimbată

**Soluții pentru persistența datelor:**

1. **Docker Volumes:**
```bash
   docker run -v my-volume:/var/www/html ubuntu
```
   
2. **Bind Mounts:**
```bash
   docker run -v /cale/locală:/var/www/html ubuntu
```

3. **Crearea unei noi imagini:**
```bash
   docker commit laborator3 my-apache-image
```

4. **Folosirea Dockerfile:**
   - Documentați toate modificările într-un Dockerfile
   - Reconstruiți imaginea când este necesar

**Concluzie:** Pentru a păstra modificările, trebuie să folosim volume-uri, să creăm imagini noi sau să documentăm toate schimbările într-un Dockerfile care poate fi folosit pentru a recrea containerul cu aceleași configurări.

---
