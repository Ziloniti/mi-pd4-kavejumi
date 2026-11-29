# Uzvedņu veidnes (PD4)

Atkārtoti izmantojamas uzvednes darbam ar MI svešā kodā.
Kvadrātiekavās `[...]` ieraksti savu saturu.

---

## 1. Koda skaidrošana trīs līmeņos

**Kad lietot:** saņemts svešs kods, kas jāsaprot pirms labošanas.

```text
Paskaidro šo [valoda, piem. JavaScript] kodu trīs līmeņos:
1) viens teikums: ko dara visa programma;
2) katrai funkcijai: ievade, izvade, viens piemērs ar konkrētām vērtībām;
3) rindas, kuras iesācējs visdrīzāk saprastu nepareizi, un kāpēc.
NEMAINI kodu.

[ielīmē kodu]
```

**Turpinājums tajā pašā čatā (salīdzināšana ar prasībām):**

```text
Šie ir [projekta / klienta] noteikumi. Kuras funkcijas tos neizpilda?
Katram gadījumam dod: noteikuma numuru, konkrētu ievadi,
ko kods atgriež un kas būtu pareizi pēc noteikuma.

[ielīmē noteikumus]
```

**Pēc atbildes:** katru MI apgalvojumu pārbaudi terminālī, piem.
`node -e "console.log(require('./[fails].js').[funkcija]([ievade]))"`.

---

## 2. Labošana pēc neveiksmīga testa

**Kad lietot:** tests neizdodas; labo vienu funkciju vienā reizē.

```text
Noteikums [Nr.]: [noteikuma teksts vai prasība].
Tests neizdevās:
[ielīmē KĻŪDA rindu no termināļa, piem. KĻŪDA f(x) gaidīts A ir B]
Funkcija:
[ielīmē TIKAI šo vienu funkciju]
Paskaidro, kāpēc rezultāts ir [B], un dod TIKAI izlaboto funkciju [nosaukums].
Nemaini nosaukumu un parametrus.
```

**Pēc atbildes:** ievieto funkciju tās vietā, palaid testus, pārbaudi `git diff`,
izveido atsevišķu commit „[uzdevums]: labots [funkcija]”.

---

## 3. Jautājumi pirms algoritma

**Kad lietot:** jauna funkcija no neprecīzas cilvēka prasības.

**1. solis: tikai jautājumi**

```text
[Kam] prasība: „[prasības teksts]”
NERAKSTI KODU. Vispirms uzdod līdz [skaits] jautājumiem par neskaidrajiem
nosacījumiem, kas jāprecizē pirms algoritma izstrādes.

[ielīmē esošo kodu, ja jaunajai funkcijai tas jāizmanto]
```

**2. solis: algoritms vārdos**

```text
[Atbildes uz jautājumiem / precizētā specifikācija]
Tagad uzraksti algoritmu vārdos (soli pa solim, bez koda) un norādi:
1) cik operāciju tas veic atkarībā no [ievades lieluma];
2) kuras esošās [fails] funkcijas tas izmanto;
3) robežgadījumus ar gaidāmo rezultātu.
```

**3. solis: kods tikai pēc apstiprināšanas**

```text
Uzraksti funkciju [nosaukums] pēc apstiprinātā algoritma.
Izmanto esošo [funkcija] un saglabā parametrus ([parametri]).
Atgriez tikai jauno funkciju un atjaunināto [module.exports / eksporta] izteiksmi.
```

**Pēc atbildes:** salīdzini MI robežgadījumus ar saviem testiem; ja kāds trūkst,
palūdz to izskaidrot pirms koda.