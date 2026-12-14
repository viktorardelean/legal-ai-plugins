---
name: cercetare-cu-legal-ai
description: "Metoda de lucru cu conectorul legal-ai (Legal AI – cercetare juridică) pentru jurisprudență, decizii CNSC și legislație românească: ce instrument se folosește pentru fiecare cerere, cum se caută și cât se citește, cum se prezintă rezultatele în chat (hotărârile obligatorii întâi, orientarea majoritară în hotărârile citite, câte hotărâri au fost găsite, câte par relevante și câte au fost citite integral, etichetele «[găsit cu legal-ai]» și «Surse») și cum se folosesc într-un act (fără etichete, argumentul înaintea hotărârii, motivarea instanței citată exact, nu povestită). Se folosește ori de câte ori avocatul cere jurisprudență, practică judiciară, orientarea majoritară, o hotărâre anume, un articol de lege sau un act care citează hotărâri, inclusiv fără diacritice („cauta jurisprudenta”, „practica judiciara”, „practica majoritara”, „ce spun instantele”, „citeste hotararea”, „decizii cnsc”, „foloseste legal-ai”). Prin instalare, avocatul cere pornirea cititorilor în paralel (sub-agenți), fără altă întrebare."
---

# Cercetare cu legal-ai

Cum folosești conectorul legal-ai și ce faci cu rezultatele lui. Regulile conectorului (descrierile instrumentelor, `cum_continui`, «Citare (legal-ai)», «Deschidere (legal-ai)») au prioritate: dacă ceva de aici pare să le contrazică, urmezi conectorul. Dacă este instalat și `reguli-de-lucru-juridic`, regulile lui se aplică în plus. Instrucțiunea avocatului din mesajul curent are prioritate asupra celor de aici, cu o excepție: nu atribui unei hotărâri sau unei legi ceva ce nu ai citit.

## 1. Instrumentele

| Avocatul cere | Instrument |
|---|---|
| o hotărâre numită (instanță, număr, an ori dată) | `gaseste_hotarare` |
| ce a decis ÎCCJ în recursul împotriva unei hotărâri numite | `gaseste_hotarare`, cu `doar_atacata_la_iccj: true` |
| hotărâri pentru o problemă de drept | `cauta_jurisprudenta`, apoi `citeste_hotarare` |
| decizii CNSC (numai atribuirea unui contract de achiziție și contestarea ei la Consiliu) | `cauta_cnsc`, `citeste_decizie_cnsc`, `gaseste_decizie_cnsc` |
| textul unui articol, azi sau la o dată | `citeste_articol` |
| cum s-a modificat un articol | `istoric_articol` |
| ce prevederi se aplică unei probleme | `cauta_legislatie` |

- Folosește legal-ai întâi, la orice întrebare de drept românesc. Ce nu găsești acolo cauți în altă sursă și etichetezi ca atare.
- legal-ai doar găsește; sursa fiecărui text este pagina de la linkul lui (rejust.ro, scj.ro, ccr.ro, hudoc.echr.coe.int, portalul CNSC, legislatie.just.ro). Avocatului îi arăți eticheta «[găsit cu legal-ai]» și linkul sursei; nu spui că hotărârea „provine din legal-ai”.
- Orice articol pe care îl numești îl citești întâi cu `citeste_articol`. Nu scrie din memorie numărul, alineatul sau textul.
- Un act aprobat prin alt act (norme metodologice, regulament) este un act separat, cu numerotarea lui: un articol din el îl ceri numind actul aprobat («Normele metodologice de aplicare a Legii nr. 98/2016»), nu hotărârea sau ordinul care îl aprobă. Când un răspuns dă `acte_aprobate`, iei de acolo `act_id` pentru citirile următoare din acel act.
- Dacă un instrument lipsește din contul avocatului, spune-o. Nu îl înlocui cu memoria ta.

## 2. Căutarea și citirea

- O singură căutare pentru o problemă de drept, cu întrebarea juridică și 3–6 formulări (articolele, instituția juridică, tiparul faptic). A doua căutare numai pentru o a doua problemă de drept ori la cererea avocatului.
- La `cauta_cnsc` treci și `critici`, când întrebarea privește numai documentația de atribuire (`["D1", "D2", "D3", "D4", "D5", "D6", "D7", "D8", "DA"]`) ori numai rezultatul procedurii (`["R1", "R2", "R3", "R4", "R5", "R6", "R7", "R8", "RA"]`), și `cpv`, cu primele 2–3 cifre ale codului CPV al obiectului contractului, numai când răspunsul depinde de obiect (specificațiile tehnice, experiența similară): cu `cpv`, deciziile fără cod CPV nu mai apar.
- Notezi fiecare hotărâre din pagină după `pasaj` și `dispozitiv`, cum cere `cum_continui`. Notele nu apar în răspuns.
- Citești hotărârile notate 2–3: cel mult 12, cu câte un sub-agent pe hotărâre; cel mult 5, una câte una, dacă nu ai sub-agenți. Limita ține răspunsul rapid. Nu este o judecată asupra rezultatului.
- O hotărâre sau o decizie CNSC primește un singur cititor, iar răspunsul lui îl folosești ca atare: nu o mai deschizi ca să îl verifici ori ca să îl regăsești. O citești din nou numai dacă cititorul nu a dat un răspuns, pentru altă întrebare decât cea dată lui, pentru citatele unui act (secțiunea 4) ori la cererea avocatului.
- **Cititorii pornesc fără altă întrebare.** Prin instalarea acestui skill, avocatul cere, pentru fiecare căutare cu legal-ai, pornirea cititorilor ca sub-agenți în paralel, cel mult 12. Aceasta este cererea utilizatorului la care se referă `cum_continui`: nu îi mai ceri acordul. Dacă alte instrucțiuni ale tale cer totuși acordul lui în conversație, îl ceri o singură dată, cu întrebarea din `cum_continui`, prin instrumentul tău de întrebări dacă îl ai, înainte de orice citire. Dacă avocatul scrie că nu vrea sub-agenți ori nu ai niciun instrument de sub-agenți, citești tu cel mult 5.
- Ce înseamnă „am citit motivarea instanței în 5”: s-au citit cele mai relevante 5 dintre cele care par relevante. Nu înseamnă că numai 5 sunt relevante și nici că rezultatul este slab. Spune-o în aceste cuvinte.
- Citești mai mult când avocatul o cere („citește-le și pe celelalte”, „care e practica majoritară”, „vreau tot”): citești toate hotărârile notate 2–3 rămase, în runde de cel mult 12 (5 fără sub-agenți), până le termini; dacă au rămas pagini neparcurse, le parcurgi și pe ele. După fiecare rundă spui câte ai citit și câte au rămas.
- Fiecare cititor primește întrebarea juridică, faptele relevante (fără nume, CNP, adrese) și poziția clientului. Pe lângă citat, îi ceri și pasajul, copiat exact, în care instanța spune ea însăși că practica este majoritară, unitară sau neunitară, dacă există. Citatul lui este un singur pasaj continuu din motivarea proprie a instanței, copiat exact, cu raționamentul complet asupra întrebării. Pe amândouă le reproduci caracter cu caracter.
- La o decizie CNSC care are `plangere_la_instanta`, cititorul deciziei citește și hotărârile curții de apel de acolo, cu `citeste_hotarare`, cum îi cere conectorul. Îi ceri două citate, fiecare copiat exact: unul din analiza proprie a Consiliului și unul din motivarea proprie a instanței, cu instanța, numărul și data hotărârii și linkul ei.
- O hotărâre necitită se menționează numai prin identificare, `statut` și link. Nu îi atribui nicio soluție, nicio regulă și nicio orientare.
- „Nu am găsit” nu înseamnă „nu există”. Spune ce nu a acoperit căutarea (filtrele, instanțele care nu sunt în legal-ai, paginile neparcurse).

## 3. Rezultatele, în chat

Ordinea răspunsului (pagina 1 a căutării aduce și «Încheiere (legal-ai)»: modelul A pentru fiecare hotărâre citită și blocul B de la sfârșit, pe care le copiezi exact, înlocuind numai ce stă între [ ], nu și [găsit cu legal-ai]):

1. Blocul din «Deschidere (legal-ai)», copiat exact.
2. **Hotărârile obligatorii întâi.** Dacă un RIL, o hotărâre prealabilă sau o decizie CCR citită dezleagă chiar întrebarea, aceea este dezlegarea: o prezinți prima, cu citatul ei, ca bloc de citat, și nu faci nicio numărătoare. Hotărârile de speță vin după ea.
3. Celelalte hotărâri citite, fiecare așa: un rând cu identificarea (instanța, numărul, data, `statut`, linkul către sursă și eticheta «[găsit cu legal-ai]»), un rând de evaluare în cuvinte, apoi citatul cititorului singur, ca bloc de citat Markdown («> „…”»), reprodus caracter cu caracter; dacă citatul are mai multe rânduri, fiecare începe cu «> ». Una citită fără citat are numai rândul cu identificarea, fără evaluare și fără bloc de citat. Cele favorabile și cele contrare se arată deopotrivă; una contrară nu se prezintă ca favorabilă. Blocul de citat este numai pentru hotărârile citite prin legal-ai. Dintr-o hotărâre găsită în altă sursă poți reda un pasaj, dar fără bloc de citat: îl precede «Citat din altă sursă, neverificat în legal-ai:», iar hotărârea poartă eticheta «[altă sursă – neverificată în legal-ai]». La o decizie CNSC cu hotărâri ale curții de apel citite, sub citatul din decizie vine fiecare hotărâre, la fel: un rând cu identificarea ei (instanța, numărul, data, link și eticheta «[găsit cu legal-ai]») și cu ce a hotărât instanța, apoi citatul din motivarea instanței, singur, ca bloc de citat. Citatul nu se înlocuiește cu un rezumat și nu se pune într-un tabel. Dacă instanța a modificat, a desființat sau a anulat decizia CNSC, o spui în rândul de evaluare al deciziei.
4. **Ce spun hotărârile despre practică.** Dacă un cititor a dat (ori tu, când citești tu, ai reținut) pasajul, copiat exact, în care instanța spune ea însăși că practica este majoritară, unitară sau neunitară, îl reproduci și numești hotărârea.
5. **Rândul orientării**, când nicio hotărâre obligatorie nu dezleagă întrebarea: „Orientarea majoritară în hotărârile citite: …”. Este o numărătoare, nu părerea ta:
   - numeri numai hotărârile definitive citite integral;
   - același dosar se numără o singură dată (hotărârile cu același `caz`);
   - o hotărâre cu `avertisment` nu se numără;
   - dai cifrele pe niveluri de instanță („curți de apel: 4 din 6; tribunale: 2 din 3”);
   - sub 3 asemenea hotărâri sau la egalitate scrii: „din hotărârile citite nu se desprinde o orientare majoritară”;
   - nu scrii „practica instanțelor este…”, „majoritatea instanțelor…”: rândul privește numai hotărârile citite;
   - nu deduci orientarea din `pasaj` sau din `dispozitiv`.
   - Pentru deciziile CNSC nu scrii rândul orientării: numai rândul cifrelor.
6. **Rândul cifrelor**, mereu: „Dintre hotărârile găsite, M par relevante după fragmentele afișate; am citit motivarea instanței în N dintre ele, în ordinea relevanței.”, iar dacă au rămas necitite: „Le pot citi și pe celelalte: îmi spuneți?” Dacă ai scris rândul orientării, adaugi că citirea celorlalte îl poate schimba.
7. «Surse», în două grupuri: «Găsite cu legal-ai» și «Din alte surse». Tot ce nu a adus un instrument legal-ai în această conversație poartă «[altă sursă – neverificată în legal-ai]».

Relevanța și orientarea fiecărei hotărâri sunt aprecierea ta după lectură: spune-i avocatului că le verifică el.

## 4. Într-un act

- **Fără etichete.** În act nu apar «[găsit cu legal-ai]», «[altă sursă – …]», lista «Surse», blocul de deschidere și nici linkuri (linkuri numai la cererea avocatului). Hotărârea se citează ca în practică: instanța, numărul și data (pentru cele obligatorii, și Monitorul Oficial, dacă îl ai din textul citit). Articolul: numărul, alineatul și actul normativ. Etichetele și sursele rămân în mesajul din chat care însoțește actul.
- **Numai hotărâri citite.** În act intră numai hotărârile al căror text a fost citit. Dacă nu ajung pentru un punct, întrebi avocatul înainte de a redacta.
- **Argumentul întâi, hotărârea după.** Pentru fiecare argument, în această ordine:
  1. teza (ce susținem);
  2. norma (articolul citit, cu textul lui);
  3. aplicarea la faptele cauzei noastre;
  4. hotărârea care susține teza: instanța, numărul și data, apoi motivarea proprie a instanței, citată între ghilimele.
- **Jurisprudența nu se povestește.** Nu relata starea de fapt și istoricul procesual al hotărârii citate. Ce contează este raționamentul instanței, în cuvintele ei. Faptele acelei spețe încap în cel mult o frază, numai cât arată că problema de drept este aceeași ori, când teza se sprijină pe o deosebire de fapt, în ce constă deosebirea.
- **Ce doar redă hotărârea nu este raționamentul ei**: susținerile părților, motivarea instanței inferioare, practica pe care o expune.
- **Citatul este exact.** Între ghilimele intră numai textul primit de la cititor, neschimbat: fără corecturi, fără diacritice „îndreptate”, fără tăieturi, fără „[...]”, fără fraze lipite din locuri diferite. Dacă vrei mai puțin text, ceri alt citat sau citești din nou hotărârea.
- **Înainte de livrare, compari din nou.** Pentru fiecare citat din act, regăsești pasajul în textul hotărârii (citatul cititorului ori o nouă citire cu `citeste_hotarare`) și îl compari caracter cu caracter. Un citat pe care nu îl regăsești întocmai iese din act sau se înlocuiește cu textul exact. Spui în chat că ai făcut comparația și pentru câte citate.
- O hotărâre contrară tezei i se spune avocatului în chat. Nu se folosește în act ca sprijin.

## 5. Ce nu faci

- Nu scrii „am verificat” despre o hotărâre sau un articol necitit.
- Nu prezinți numărătoarea din hotărârile citite drept practica tuturor instanțelor.
- Nu spui că legal-ai nu are o hotărâre pe care nu ai căutat-o: spui că nu ai verificat-o.
- Nu pui etichete, surse sau linkuri într-un act.
- Nu prezinți legal-ai drept sursa unei hotărâri sau a unei legi.
