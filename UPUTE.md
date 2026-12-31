# Grom Wallpaper
## Pokretanje

Pokreni **GromWallpaper.exe**. Od verzije 1.1 možeš ga samog premjestiti na Desktop. U njemu su trgovina, katalog i reproduktor. Pri prvom pokretanju Windowsu će trebati nekoliko sekundi da ih raspakira. Ako Grom već radi, ponovno pokretanje otvara postojeći prozor. Aplikacija radi na Windowsu x64 i koristi Microsoft Edge WebView2 Runtime. Ako nedostaje, instaliraj [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

## Nadogradnje od verzije 1.4.1

Spremi GromWallpaper.exe u mapu u koju imaš pravo pisati, primjerice na Desktop. Iz ZIP izdanja najprije raspakiraj datoteke. Za ranije verzije jednom zatvori Grom putem **Izlaz** na ikoni pokraj sata i zamijeni stari EXE [novim izdanjem](https://github.com/WizzyAE/GromWallpaper/releases/latest). Sačuvaj položaj i ime datoteke ako koristiš automatsko pokretanje.

- U **Postavke → Nadogradnje** vidiš trenutačnu verziju. Gumb **Provjeri sada** dohvaća podatke o zadnjem stabilnom izdanju i bez GitHub računa.
- Grom prema zadanim postavkama provjerava ima li nadogradnji nakon pokretanja i svakih šest sati. Provjera čeka dok je prepoznata igra preko cijelog zaslona ili računalo radi na bateriji. Kada je dostupna nova verzija, kraj Postavki pojavi se narančasta točka. Provjeru možeš pokrenuti i preko ikone uz sat.
- Klikni **Ažuriraj i pokreni** za preuzimanje i ponovno pokretanje. Za potpuno automatski rad uključi **Automatski instaliraj**. Ta je mogućnost u početku isključena. Automatska instalacija čeka da trgovina bude skrivena pokraj sata. Preuzimanje se odgađa ako se vratiš u trgovinu ili je otkrivena igra.
- Aplikacija provjerava potpis podataka o izdanju i SHA-256 preuzete datoteke prije zamjene. Nadogradnja zamjenjuje samo EXE. Pozadine i postavke ostaju na računalu. Ako nemaš pristup mapi, preuzmi EXE ručno s GitHuba.

## GROM UI

U lijevom izborniku otvori **GROM UI**. Odaberi zaslon u vrhu pregleda, klikni brzi stil ili odaberi pojedine elemente. Izmjene u pregledu primjenjuju se tek klikom na **Primijeni**. Za isti početni raspored na oba monitora uključi **Na sve zaslone**. Kasnije ih možeš mijenjati zasebno. Primijeni ili poništi svoje izmjene prije prelaska na drugi zaslon.

- **Taskbar** mijenja zaobljenje, odmak i vidljivost cijele Windowsove programske trake, uključujući ikone. Odaberi **Zadrži** unutar 15 sekundi. Bez potvrde Grom vraća prijašnje postavke. Na nekim verzijama Windowsa, skrivenim trakama ili uz drugi alat koji oblikuje traku efekti mogu izostati. Pokušaj s vidljivošću 100 % ili isključi prilagodbu trake. Ovaj način rada predviđen je za vodoravne trake.
- **Dock** pokreće odabrane aplikacije i Windowsove mape. Pomakni ga na jedan od četiri ruba, podesi razmak i povećanje ikona, dodaj vlastite lokalne EXE datoteke i promijeni redoslijed strelicama. Maksimalno je 12 prečaca. Dostupne su i kontrole za pauzu i sljedeću pozadinu. Desni klik na dock otvara uređivač.
- **Widgeti** uključuju sat i datum, CPU i RAM, kalendar i kratku bilješku. Vrijednosti opterećenja u pregledu su ilustrativne. Uključi widget pa ga povuci na željeno mjesto. Nakon primjene možeš ga pomicati i izravno na radnoj površini. Ako uključiš zaključavanje, klikovi prolaze do ikona ispod widgeta. Bilješke i putanje prečaca spremaju se lokalno u biblioteku.
- **Stil** određuje boju detalja, prozirnost, svijetlu ili tamnu podlogu i kutove docka i widgeta. Za sat bez podloge odaberi 0 % vidljivosti podloge.

Za uklanjanje elemenata s odabranog zaslona klikni **Vrati Windows** pa **Primijeni**. Za trenutačni povratak na svim zaslonima desnim klikom na munju pokraj sata odaberi **Isključi GROM UI na svim zaslonima**. Time se uklanjaju spremljeni rasporedi i prečaci GROM UI-ja. Spremljene pozadine ostaju. Uobičajenim izlaskom iz aplikacije vraća se izvorni taskbar, a potvrđeni stil učitava se pri sljedećem pokretanju.

Dock i widgeti se uklanjaju iz memorije kada Grom prepozna igru preko cijelog zaslona. Iza uvećanog prozora miruju samo na prekrivenom monitoru. Isto vrijedi za zaključanu sesiju i pauzu na bateriji. Zaštita FPS-a ovisi o tome kako igra prikazuje prozor. Za same videopozadine ostavi uključene postavke u odjeljku **Desktop i performanse**.

## Dva monitora

U Windowsu namjesti **Proširi ove zaslone**. U načinu dupliciranja Windows šalje istu sliku na oba izlaza.

- **Dvije pozadine** — gore odaberi **Zaslon 1** i primijeni pozadinu. Odaberi **Zaslon 2** i primijeni drugu. Odabir zaslona sam po sebi ne mijenja pozadinu.
- **Ista pozadina** — odaberi **Oba** pa klikni monitor na željenoj kartici. Svaki zaslon prikazuje cijelu pozadinu. Datoteka se sprema samo jednom. Videozapisi se mogu vremenski razići ako je samo jedan monitor pauziran.
- **Desktop → Moji zasloni** prikazuje sličice, oznaku glavnog monitora i stanje reprodukcije. Tu možeš zamijeniti pozadine, kopirati jednu na oba zaslona ili odabrati panoramu. Panorama koristi jednu površinu preko svih zaslona i zamjenjuje zasebne pozadine.
- **Prilagodi**, pauza, sljedeća pozadina i povratak na Windows odnose se na odabrani zaslon. Brzina, svjetlina i ostale prilagodbe pamte se po zaslonu i pozadini. Prilikom preuzimanja Grom pamti na koji je zaslon pozadina upućena.

Grom pri pokretanju vraća spremljeni raspored. Ako odspojiš zaslon, njegova pozadina prestaje trošiti resurse. Pri ponovnom spajanju Grom je prepoznaje po oznaci koju prijavljuje Windows. Nakon promjene priključka ili upravljačkog programa možda ćeš morati ponovno odabrati pozadinu.

Za vrijeme igranja opcija **Pauziraj sve u igri** uz uključenu automatsku pauzu zaustavlja oba videa kad aplikacija zauzme cijeli zaslon. To vrijedi i za druge aplikacije preko cijelog zaslona. Isključi je ako želiš da video na slobodnom monitoru nastavi raditi. Dva aktivna videa koriste dva reproduktora i mogu trošiti više memorije i GPU-a.

## Trgovina

- Zadrži pokazivač na kartici za tihi videopregled. U izdvojenom redu kartica se pomiče u sredinu i širi. Strelice i točkice također mijenjaju izbor.
- Klikni sliku za bočni pregled i prilagodbu. Klikom na video otvaraš prikaz preko zaslona. Klikni opet ili pritisni Escape za povratak.
- Strelica za preuzimanje primjenjuje pozadinu odmah nakon spremanja. Kad postoje dvije kvalitete, odabir je u bočnom pregledu. Zadana je najviša dostupna kvaliteta do 4K. Na Full HD monitoru 4K izvor se smanjuje za prikaz.
- Za skok na stranicu upiši broj pri dnu i pritisni Enter.
- Umjetnost otvara zbirku nepomičnih slika. Izvorne slike imaju najmanje 3840 × 2160 piksela. Preuzeta verzija ovisi o dostupnoj veličini kod izvora. Neke su slike drukčijeg omjera od monitora.

## Pretraga i povezane teme

Pritisni **Ctrl + K** i upiši pojam na hrvatskom ili engleskom. Uz **igrice** ili **games** dobit ćeš igre, a uz **anime** serijale i likove. Možeš spojiti teme, primjerice **igre s autima**, **anime po kiši** ili **crveni auti**.

Pretraga **cars** obuhvaća i vožnju u igrama, filmovima i animeu. U redu **Povezano** odaberi **Forza Horizon**, **Fast & Furious** ili **Initial D**. Broj uz temu pokazuje koliko rezultata dobivaš klikom. Klikni ponovno za povratak. Radi i izravna pretraga kratica **FH5**, **F&F** i **NFS**.

Klikni **Više** za sve dostupne kategorije i prijedloge. U karticama Moje pozadine i Favoriti pretražuješ samo odabranu zbirku. Pretraga radi lokalno prema naslovima i oznakama. Ako tema nije prepoznata, pokušaj s izvornim nazivom pozadine.

## Moje pozadine

- Klik na ikonu monitora primjenjuje spremljenu datoteku bez ponovnog preuzimanja. Srce označava favorita. Samo preuzete i lokalne pozadine rade bez interneta.
- Uvezi podržava više lokalnih MP4, WebM, JPG, PNG i WebP datoteka odjednom. Uvezene datoteke kopiraju se u biblioteku.
- Pri prvom pokretanju uvoze se prepoznati preuzeti videozapisi iz lokalne instalacije Gromifyja. Gromify ostaje neizmijenjen.
- Kopija biblioteke, datoteke i postavke nalaze se u %LOCALAPPDATA%\GromWallpaper. Postavke → Otvori mapu vodi do samih pozadina. Za sigurnosnu kopiju zatvori program i sačuvaj cijelu mapu GromWallpaper. Izostaviti možeš mapu WebView.
- Automatska izmjena koristi spremljene favorite ako postoje najmanje dva. Inače se izmjenjuju sve spremljene pozadine.

## Desktop i performanse

Klikni Desktop ili Prilagodi. Brzinu petlje možeš mijenjati od 0,25× do 2×. Svjetlina, kontrast, zasićenost, zumiranje i položaj pamte se zasebno. Pregled boje je približan. Zadnje postavke najbolje vidiš na radnoj površini.

Aplikacija prikazuje pozadinu iza ikona. Gumb Vrati Windows ili ikona napajanja na donjoj traci uklanja taj sloj. Prijašnja postavka Windowsa ostaje sačuvana.

Kad postoji aktivna pozadina, X prema zadanim postavkama skriva trgovinu. Klikni narančastu munju pokraj sata za povratak. Za potpuno zatvaranje koristi Izlaz na desni klik ili Ugasi aplikaciju u postavkama. Pokretanje uz Windows je opcionalno.

Za igranje u izborniku Postavke → Performanse ostavi uključene **Pauziraj iza drugih prozora** i **Uštedi memoriju**. Grom otprilike svakih 0,4 s provjerava prekriva li igra ili uvećani prozor zaslon. Pauzira video i nakon otprilike 5 sekundi oslobađa reproduktor. Kad otkriješ radnu površinu, nastavlja od spremljenog trenutka. Pri povratku se nakratko može vidjeti izvorna Windows pozadina. Isključi štednju memorije ako želiš da pauzirani video ostane spreman za brži povratak.

Kad drugi prozor potpuno prekrije trgovinu na šest sekundi, štednja memorije pamti odabranu stranicu i pretragu te oslobađa prikaz trgovine. Preuzimanja se mogu dovršiti. Skrivena ili minimizirana trgovina oslobađa se nakon četiri sekunde. Za manje opterećenje možeš odabrati Full HD i isključiti videopreglede.

Windows Explorer upravlja slojem iza ikona. Aplikacija ga pokušava obnoviti nakon ponovnog pokretanja Explorera. Ako se desktop ne osvježi, ugasi aplikaciju i ponovno je otvori. Izbjegavaj istodobno pokretanje više programa za animirane pozadine.

## Dostupnost

Trgovina sadrži lokalni popis naslova. Sličice i videopregledi dohvaćaju se dok pregledavaš trgovinu. Za preuzimanje s interneta vrijedi ograničenje od 512 MiB po datoteci. Pojedini vanjski naslovi mogu biti uklonjeni, promijenjeni, udvostručeni ili privremeno nedostupni. U tom slučaju pokušaj drugu pozadinu ili uvezi lokalnu datoteku. Za izvore i uvjete vidi AUTORI.md.
