# Rozvrh – klasická webová aplikace

> Tento endpoint není součástí verzovaného REST API v3. Jedná se o AJAX endpoint používaný klasickou webovou aplikací Bakaláři.

## Požadavek

POST /Timetable/GetContentData

Požadavek vyžaduje autentizovanou webovou session. Autentizace probíhá pomocí session cookie klasické webové aplikace, nikoli pomocí Bearer tokenu REST API v3.

Tělo požadavku:

    {
      "term": "cal",
      "date": "2026-12-14",
      "selectedClassId": ""
    }

### Parametry

| Parametr | Popis |
|---|---|
| `term` | `now` pro aktuální rozvrh, `cal` pro kalendářní zobrazení historického data. |
| `date` | Datum ve formátu `YYYY-MM-DD`. |
| `selectedClassId` | Identifikátor vybrané třídy; při testování osobního rozvrhu byla použita prázdná hodnota. |

U historického zobrazení je potřeba zadat datum odpovídající požadovanému školnímu týdnu. Při testování se ukázalo, že datum během prázdnin nemusí obsahovat žádné skutečné hodiny.

## Odpověď

Endpoint vrací JSON obsahující rozvrh. Hlavní struktura odpovědi:

    data
    └── Days[]
        └── Hours[]
            └── Atoms[]

`Atoms` obsahuje jednotlivé položky rozvrhu. U skutečných hodin se vyskytuje `Type: "atom"`.

### Informace o hodině

Mezi pozorovaná pole objektu hodiny patří:

| Pole | Popis |
|---|---|
| `IdentCode` | Identifikátor položky rozvrhu používaný také v navigaci klasické webové aplikace. |
| `Day` | Datum a den v týdnu. |
| `Time` | Časový rozsah hodiny. |
| `SubjectText` | Název předmětu. |
| `SubjectAbbrev` | Zkratka předmětu. |
| `StudentAbsence` | Klasifikace absence přihlášeného žáka. |
| `StudentAbsenceText` | Textový popis klasifikace absence. |
| `TooltipDetails` | Další informace používané v detailu hodiny; obsahuje také údaje o absenci. |

### Klasifikace absence žáka

V testovaných odpovědích byly pozorovány tyto hodnoty:

| `StudentAbsence` | `StudentAbsenceText` |
|---|---|
| `NoAbsent` | prázdný text |
| `AbsentSchool` | `Nezapočtená absence` |
| `AbsentOk` | `Omluvená absence` |

Nejde o potvrzený úplný seznam možných hodnot enumu. Byly ověřeny pouze hodnoty uvedené výše.

**Důležité:** `StudentAbsence` a `StudentAbsenceText` je potřeba kontrolovat přímo. V testovaných datech nebyly `HasAbsent` ani `AtomAbsenceText` spolehlivými náhradami těchto polí.

### Identifikátor hodiny

`IdentCode` se používá také při navigaci na přehled výuky v klasické webové aplikaci:

    /next/vyuka.aspx?atomIdentCode={IdentCode}

Toto použití bylo pozorováno v HTML/JavaScriptu webové aplikace. Není ověřeno, zda je `IdentCode` stabilní napříč školními roky nebo instalacemi.

## Rozdíl oproti REST API v3

Tento endpoint poskytuje informace, které nejsou dostupné ve stejné podobě v dokumentovaném REST endpointu `/api/3/absence/student`.

- `/api/3/absence/student` vrací souhrny absencí podle dnů a předmětů.
- `/Timetable/GetContentData` vrací klasifikaci absence přímo u jednotlivých hodin rozvrhu.

REST endpoint `/api/3/lesson/$ID/absence` poskytuje detailní informace o absencích v hodině, ale jeho použití je v dokumentaci spojeno s oprávněním učitele (`IsTeacher`). Nejde tedy o ekvivalent studentského pohledu v tomto endpointu.

## Omezení a ověření

- Endpoint byl ověřen na jedné instalaci Bakalářů s účtem typu student.
- Jde o interní endpoint klasické webové aplikace, nikoli o zdokumentovaný a verzovaný kontrakt REST API.
- Není ověřena kompatibilita se všemi verzemi Bakalářů ani se všemi školními instalacemi.
- Struktura odpovědi a dostupné hodnoty se mohou změnit bez zachování zpětné kompatibility.
