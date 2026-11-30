# Noslēguma darba T1 melnraksts — Tēmas pieteikums (K1)

## 1. Darba nosaukums

**Daudzvalodu sapulču protokolētājs: lokāla runas atpazīšana un tulkošana, MI protokols un publicēšana Confluence** (*Meeting Minutes Assistant*)

## 2. Tehnoloģiskais steks

- **Ierīce:** NVIDIA Jetson AGX Orin (64 GB) ar NVMe disku modeļu un datu glabāšanai.
- **Lokālie modeļi:** Whisper large-v3 (runas atpazīšana), NVIDIA NeMo Sortformer (runātāju noteikšana pa segmentiem), Hy-MT3-7B / Hy-MT3-30B-A3B (daudzvalodu tulkošana, GGUF formātā ar llama.cpp). Modeļi darbojas Jetson GPU, izmantojot saderīgus Docker konteinerus (jetson-containers).
- **Backend:** Python, Flask, Anthropic API (Claude Sonnet), Confluence REST API.
- **Frontend:** HTML, CSS, JavaScript bez ietvariem.
- **Izstrādes rīki:** Git, GitHub, automatizēti testi (pytest / assert).

## 3. Problēma un aktualitāte

Pēc katras projekta sapulces protokols un uzdevumi jāpieraksta manuāli. Tas aizņem laiku, un uzdevumi bieži pazūd vai paliek bez atbildīgā un termiņa. Sapulcēs mēdz runāt dažādās valodās (latviešu, angļu u. c.), bet protokols vajadzīgs vienā valodā.

Lokālie runas atpazīšanas modeļi latviešu valodai jau pastāv, bet to rezultāts ir neprecīzs: nepareizi atpazīti vārdi, troksnis, vairāki runātāji vienlaikus. Bez labošanas šādu tekstu nevar izmantot protokolam, savukārt pilnībā mākonī balstīta apstrāde nozīmētu sūtīt sapulces audio ārējiem pakalpojumiem.

## 4. Mērķis un paredzētais rezultāts

Izstrādāt tīmekļa lietotni (MVP), kas no sapulces audio ieraksta lokāli izveido transkripciju ar runātājiem un, ja vajag, to iztulko, ar Claude Sonnet palīdzību izlabo kļūdas un sagatavo trīs rezultātus: tulkotu transkripciju, sapulces protokolu un rīcības plānu (uzdevums, atbildīgais, termiņš). Rezultāti tiek parādīti tīmekļa lapā un pēc lietotāja apstiprinājuma publicēti Confluence.

## 5. Funkcionalitāte un darba robežas

### Iekļauts MVP apjomā

1. **Ievade:** sapulces audio faila augšupielāde ar pārbaudi (tukšs vai nepareiza formāta fails → saprotama kļūda); latviešu, angļu vai citas valodas runa.
2. **Runas atpazīšana:** Whisper large-v3 lokāli pārvērš runu tekstā ar laika atzīmēm; audio nepamet lokālo tīklu.
3. **Runātāju noteikšana:** NeMo Sortformer katram segmentam piešķir runātāju (Runātājs 1, Runātājs 2 …).
4. **Tulkošana (ja sapulces valoda atšķiras no protokola valodas):** Hy-MT3 lokāli iztulko transkripciju protokola valodā.
5. **MI labošana un protokols:** Claude Sonnet saņem oriģinālo un tulkoto tekstu, labo atpazīšanas un tulkošanas kļūdas, nemainot teikto saturu; neskaidras vietas atzīmē kā `[neskaidrs: …]`, nevis izdomā.
6. **Cilvēka pārbaude:** lietotājs precizē atzīmētās vietas un piešķir runātājiem vārdus (Runātājs 1 → Jānis).
7. **Rezultāti:** tulkota transkripcija, protokols (tēmas, lēmumi, katra dalībnieka atbildība) un rīcības plāns; ja termiņš nav nosaukts, rāda „nav norādīts”.
8. **Publicēšana:** rezultāti redzami tīmekļa lapā; pēc apstiprinājuma tie tiek publicēti Confluence; ja publicēšana neizdodas, tie tiek saglabāti lokāli Markdown formātā.

### Ārpus sākotnējā MVP (iespējamie paplašinājumi)

- Jira uzdevumu automātiska izveide no rīcības plāna.
- Ierakstīšana tieši pārlūkā un reāllaika transkripcija sapulces laikā.
- Dalībnieku atpazīšana pēc balss.
- Transkripcijas un tulkošanas izdalīšana atsevišķā servisā, lai tīmekļa lietotne varētu darboties uz cita servera.

## 6. MI loma, drošība un kvalitātes pārbaude

- **Lokālie modeļi + mākoņa MI:** audio apstrāde un tulkošana notiek lokāli; Claude saņem tikai tekstu un tiek izmantots labošanai un strukturētam protokolam.
- **Cilvēks kontrolē rezultātu:** neskaidrās vietas apstiprina lietotājs, un nekas netiek publicēts bez apstiprinājuma.
- **Drošība:** API atslēgas glabā `.env` failā, kas nav iekļauts Git repozitorijā; sapulces dalībniekiem jāzina par ierakstu un apstrādi.
- **Testēšana (robežgadījumi):** klusums vai tukšs ieraksts; viens runātājs; vairāk par 4 runātājiem; runātāji runā vienlaikus; troksnis (jāparādās `[neskaidrs]` atzīmēm); jaukta valoda vienā sapulcē; sapulce bez uzdevumiem; termiņš formā „līdz nākamajai reizei”; ļoti gara sapulce (teksts jāsadala daļās); Claude vai Confluence API nav pieejams.
- **Riski:** zema latviešu valodas atpazīšanas kvalitāte; kļūdu uzkrāšanās (atpazīšanas kļūda → tulkošanas kļūda), tāpēc Claude saņem abas teksta versijas un cilvēks pārbauda rezultātu; Sortformer runātāju skaita ierobežojums (līdz 4); trīs lokālo modeļu atmiņas patēriņš un Jetson programmatūras saderība (JetPack versija, GPU atbalsts bibliotēkām).

## 7. Plānotais izstrādes grafiks

- **1. posms:** Whisper transkripcija un Sortformer runātāju noteikšana uz Jetson; pārbaude ar 5 minūšu latviešu sapulces ierakstu.
- **2. posms:** Claude teksta labošana, neskaidro vietu atzīmēšana, protokols un rīcības plāns.
- **3. posms:** Flask tīmekļa saskarne augšupielādei, pārbaudei, apstiprināšanai un rezultātu skatīšanai.
- **4. posms:** Hy-MT3 tulkošana (sākumā 7B, pēc tam 30B-A3B salīdzinājums).
- **5. posms:** publicēšana Confluence, testi ar reālistiskiem scenārijiem, dokumentācija un aizstāvēšanas sagatavošana.

Posmus 2–3 var izstrādāt paralēli uz parasta datora, izmantojot gatavu transkripcijas teksta failu.