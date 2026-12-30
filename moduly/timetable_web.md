# Rozvrh – webová aplikace

## Požadavek

`POST /Timetable/GetContentData`

Požadavek načítá data rozvrhu pro vybrané období a osobu. Vyžaduje přihlášenou
webovou session; autentizace se předává pomocí session cookie.

Příklad HTTP požadavku:

```http
POST /Timetable/GetContentData
Content-Type: application/json
X-Requested-With: XMLHttpRequest
Cookie: <authenticated-session-cookie>
Referer: https://<school-domain>/Timetable
```

Tělo požadavku:

```jsonc
{
  "term": "cal",
  "date": "2026-12-14",
  "selectedClassId": ""
}
```

### Parametry

| Parametr          | Popis                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| `term`            | `now` načte aktuální rozvrh, `cal` načte rozvrh pro datum z kalendáře.                                                |
| `date`            | Datum vybrané v kalendáři ve formátu `YYYY-MM-DD`.                                                                    |
| `selectedClassId` | ID vybrané třídy. Pro osobní rozvrh se předává prázdný řetězec; při zobrazení rozvrhu třídy se předává ID této třídy. |

Webová aplikace odesílá `selectedClassId` vždy. Hodnota se odvozuje od režimu
zobrazení rozvrhu: pro osobní rozvrh je `""`, pro rozvrh třídy je to ID vybrané
třídy.

## Odpověď

Odpověď je JSON objekt s obálkou `success`, `error` a `data`. Samotná data
rozvrhu jsou v `data`.

Zkrácený příklad odpovědi:

```jsonc
{
  "success": true,
  "error": "",
  "data": {
    "TimetableDataAvailable": true,
    "Days": [
      {
        "DayAbbrev": "po",
        "Date": "14.12.",
        "DayOff": false,
        "DayOffName": "",
        "Hours": [
          {
            "Type": "atoms",
            "Index": 7,
            "Begin": "11:45:00",
            "End": "12:30:00",
            "Atoms": [
              {
                "Type": "atom",
                "IdentCode": "<LESSON_IDENT_CODE>",
                "Day": "14.12.2026 (pondělí)",
                "Time": "11:45 - 12:30",
                "SubjectText": "Elektronika",
                "SubjectAbbrev": "ELT",
                "StudentAbsence": "AbsentSchool",
                "StudentAbsenceText": "Nezapočtená absence",
                "HasAbsent": false,
                "AtomAbsenceText": "",
                "TooltipDetails": "{\"type\":\"atom\",\"subjecttext\":\"Elektronika\",\"day\":\"14.12.2026 (pondělí)\",\"time\":\"5 (11:45 - 12:30)\",\"IdentCode\":\"<LESSON_IDENT_CODE>\",\"absenceType\":\"AbsentSchool\",\"absencetext\":\"Nezapočtená absence\"}"
              }
            ],
            "HourText": null,
            "InfoRemoved": null,
            "InfoAbsent": null,
            "InfoAbsentName": null,
            "BeginTimeValue": 705,
            "EndTimeValue": 750,
            "BeginNoFlexi": "06:25:00",
            "EndNoFlexi": "07:10:00",
            "CssX": null,
            "CssWidth": null,
            "TooltipDetails": null
          }
        ],
        "PauseGuards": [],
        "HourGuards": [],
        "GeneralGuards": [],
        "Absences": []
      }
    ],
    "Hours": [
      {
        "Caption": "<HOUR_LABEL>",
        "BeginTime": "11:45",
        "EndTime": "12:30",
        "CssX": "42.67%",
        "CssWidth": "6.67%",
        "StackLevel": 0
      }
    ],
    "Raster": [
      {
        "CssX": "89.33%",
        "CssWidth": "0.67%",
        "Time": "11:45:00",
        "IsFullHour": false
      }
    ],
    "SelectedTeacher": null,
    "ShowTeacherAbsenceReason": false,
    "ShowGroups": false,
    "ShowRooms": false,
    "ShowTeachers": false,
    "IsTeachingOverviewEnabled": true,
    "ShowTimeline": false,
    "UserType": 0,
    "ShowBakaLogo": false,
    "IsIFrame": false
  }
}
```

Příklad je zkrácený: zachovává strukturu odpovědi a důležitá pole, zatímco úplné
seznamy vlastností jednotlivých objektů jsou uvedené níže.

### Struktura odpovědi

```text
success
error
data
├── TimetableDataAvailable
├── Days[]
│   ├── Hours[]
│   │   └── Atoms[]
│   └── Absences[]
├── Hours[]
└── Raster[]
```

`data.Days[].Hours[]` obsahuje časové úseky konkrétního dne a jejich položky
rozvrhu. Samostatné `data.Hours[]` definuje časové sloty společné pro zobrazení
rozvrhu. Nejde o stejnou úroveň dat.

### Obálka odpovědi

| Pole      | Popis                                        |
| --------- | -------------------------------------------- |
| `success` | Určuje, zda požadavek proběhl úspěšně.       |
| `error`   | Text chyby; při úspěšné odpovědi je prázdný. |
| `data`    | Data rozvrhu a nastavení jeho zobrazení.     |

### Pole `data`

| Pole                        | Popis                                                    |
| --------------------------- | -------------------------------------------------------- |
| `TimetableDataAvailable`    | Informace, zda jsou pro zobrazení dostupná data rozvrhu. |
| `SelectedTeacher`           | Vybraný učitel při zobrazení rozvrhu učitele.            |
| `ShowTeacherAbsenceReason`  | Příznak zobrazení důvodu absence učitele.                |
| `Days`                      | Jednotlivé dny načteného období.                         |
| `ShowGroups`                | Příznak zobrazení skupin.                                |
| `ShowRooms`                 | Příznak zobrazení učeben.                                |
| `ShowTeachers`              | Příznak zobrazení učitelů.                               |
| `Hours`                     | Definice časových slotů společné časové osy rozvrhu.     |
| `Raster`                    | Dílky časové mřížky používané při vykreslení rozvrhu.    |
| `IsTeachingOverviewEnabled` | Příznak dostupnosti přehledu výuky.                      |
| `ShowTimeline`              | Příznak zobrazení časové osy.                            |
| `UserType`                  | Číselný typ přihlášeného uživatele.                      |
| `ShowBakaLogo`              | Příznak zobrazení loga Bakalářů.                         |
| `IsIFrame`                  | Příznak, zda se rozvrh zobrazuje v rámu iframe.          |

### Pole `Days[]`

| Pole            | Popis                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| `Date`          | Datum dne ve formátu používaném v rozvrhu, například `14.12.`.                          |
| `DayAbbrev`     | Zkratka dne, například `po`.                                                            |
| `DayOff`        | Určuje, zda jde o volný den.                                                            |
| `DayOffName`    | Název volna nebo prázdnin.                                                              |
| `Hours`         | Časové úseky a položky rozvrhu daného dne. U dne bez rozvrhových hodin může být `null`. |
| `Absences`      | Samostatné absence nebo překryvné události zobrazené v rozvrhu dne.                     |
| `PauseGuards`   | Dozory během přestávek.                                                                 |
| `HourGuards`    | Dozory při vyučovacích hodinách.                                                        |
| `GeneralGuards` | Obecné dozory daného dne.                                                               |

### Pole `Days[].Hours[]`

Každý objekt v `Days[].Hours[]` představuje jeden časový úsek dne.

| Pole             | Popis                                                             |
| ---------------- | ----------------------------------------------------------------- |
| `Atoms`          | Položky rozvrhu v daném časovém úseku. Pole může být prázdné.     |
| `HourText`       | Text zobrazený v časovém úseku.                                   |
| `InfoRemoved`    | Informace o odstraněné nebo změněné výuce.                        |
| `InfoAbsent`     | Doplňující informace o absenci v časovém úseku.                   |
| `InfoAbsentName` | Název typu absence v časovém úseku.                               |
| `Type`           | Typ časového úseku; pro běžné skupiny položek se používá `atoms`. |
| `Index`          | Index časového úseku v rozvrhu.                                   |
| `Begin`          | Začátek časového úseku ve formátu `HH:mm:ss`.                     |
| `End`            | Konec časového úseku ve formátu `HH:mm:ss`.                       |
| `BeginTimeValue` | Začátek převedený na číselnou časovou hodnotu v minutách.         |
| `EndTimeValue`   | Konec převedený na číselnou časovou hodnotu v minutách.           |
| `BeginNoFlexi`   | Alternativní časová hodnota začátku používaná rozvrhem.           |
| `EndNoFlexi`     | Alternativní časová hodnota konce používaná rozvrhem.             |
| `CssX`           | Vodorovná pozice časového úseku v rozvrhu.                        |
| `CssWidth`       | Šířka časového úseku v rozvrhu.                                   |
| `TooltipDetails` | Doplňující data pro tooltip časového úseku.                       |

### Položky `Days[].Hours[].Atoms[]`

`Atoms` obsahuje jednotlivé položky rozvrhu. Běžná vyučovací hodina má
`Type: "atom"`. Položka s `Type: "removed"` představuje výuku odstraněnou z
rozvrhu; nejde o běžnou vyučovací hodinu a nenese klasifikaci absence žáka.

| Pole                                | Popis                                                                      |
| ----------------------------------- | -------------------------------------------------------------------------- |
| `Type`                              | Typ položky: `atom` pro vyučovací hodinu, `removed` pro odstraněnou výuku. |
| `IdentCode`                         | Identifikátor položky rozvrhu. Používá se také v odkazu na přehled výuky.  |
| `Day`                               | Datum a den v týdnu.                                                       |
| `Time`                              | Časový rozsah hodiny.                                                      |
| `HourIndex`                         | Index vyučovací hodiny v daném dni.                                        |
| `Begin`                             | Začátek hodiny ve formátu `HH:mm:ss`.                                      |
| `End`                               | Konec hodiny ve formátu `HH:mm:ss`.                                        |
| `BeginTimeValue`                    | Začátek hodiny jako číselná časová hodnota v minutách.                     |
| `EndTimeValue`                      | Konec hodiny jako číselná časová hodnota v minutách.                       |
| `SubjectText`                       | Název předmětu.                                                            |
| `SubjectAbbrev`                     | Zkratka předmětu.                                                          |
| `SubjectName`                       | Alternativní název předmětu.                                               |
| `GroupsNames`                       | Zkratky skupin přiřazených k hodině.                                       |
| `GroupsFullNames`                   | Úplné názvy skupin přiřazených k hodině.                                   |
| `Teacher`                           | Zkratka učitele.                                                           |
| `TeacherFullname`                   | Celé jméno učitele.                                                        |
| `Room`                              | Zkratka učebny.                                                            |
| `RoomFullName`                      | Úplný název učebny.                                                        |
| `Theme`                             | Téma nebo obsah hodiny.                                                    |
| `Notice`                            | Poznámka k hodině.                                                         |
| `Homeworks`                         | Seznam domácích úkolů přiřazených k hodině.                                |
| `HomeworksCount`                    | Počet domácích úkolů přiřazených k hodině.                                 |
| `StudentAbsence`                    | Klasifikace absence přihlášeného žáka.                                     |
| `StudentAbsenceText`                | Textový popis klasifikace absence přihlášeného žáka.                       |
| `AbsentInfo`                        | Doplňující informace o absenci.                                            |
| `AtomAbsenceText`                   | Text související s absencí položky rozvrhu.                                |
| `HasAbsent`                         | Příznak absence používaný pro zobrazení doplňujících informací o absenci.  |
| `StudentReleased`                   | Příznak uvolnění žáka z hodiny.                                            |
| `HasPlannedClassification`          | Určuje, zda má hodina plánovanou klasifikaci.                              |
| `PlannedClassificationCaption`      | Text plánované klasifikace.                                                |
| `HasChanged`                        | Určuje, zda byla hodina změněna.                                           |
| `ChangeInfo`                        | Textový popis změny hodiny.                                                |
| `InfoChangeCode`                    | Číselný kód změny hodiny.                                                  |
| `ChangeType`                        | Číselný typ změny hodiny.                                                  |
| `NewAtom`                           | Příznak nové položky rozvrhu.                                              |
| `OriginalTeacherCodeSameAsLoggedIn` | Určuje, zda se původní kód učitele shoduje s přihlášeným uživatelem.       |
| `BadgeChar`                         | Znak použitý jako značka změny v rozvrhu.                                  |
| `AssistancesCount`                  | Počet asistencí přiřazených k hodině.                                      |
| `Assistance`                        | Informace o asistenci.                                                     |
| `AssistancePrev`                    | Předchozí informace o asistenci.                                           |
| `WithAssistance`                    | Určuje, zda je hodina spojena s asistencí.                                 |
| `IsDistanceTeaching`                | Určuje distanční výuku.                                                    |
| `IsSelfStudy`                       | Určuje samostudium.                                                        |
| `IsLastRoomLesson`                  | Příznak poslední hodiny v učebně.                                          |
| `CycleText`                         | Text informace o cyklu hodiny.                                             |
| `SubjectColor`                      | Barva předmětu používaná při zobrazení rozvrhu.                            |
| `StackLevel`                        | Úroveň položky při vrstvení a překryvu v rozvrhu.                          |
| `CssX`                              | Vodorovná pozice položky v rozvrhu.                                        |
| `CssWidth`                          | Šířka položky v rozvrhu.                                                   |
| `TooltipDetails`                    | JSON řetězec s doplňujícími informacemi pro tooltip hodiny.                |

### Klasifikace absence žáka

Pro určení absence konkrétního žáka používejte přímo `StudentAbsence` a
`StudentAbsenceText`.

| `StudentAbsence` | `StudentAbsenceText`  |
| ---------------- | --------------------- |
| `NoAbsent`       | prázdný text          |
| `AbsentSchool`   | `Nezapočtená absence` |
| `AbsentOk`       | `Omluvená absence`    |

`HasAbsent` a `AtomAbsenceText` nejsou náhradou těchto polí. U položek s
`StudentAbsence: "AbsentSchool"` nebo `StudentAbsence: "AbsentOk"` mohou mít
hodnoty `false` a prázdný text.

Při zpracování absencí ignorujte položky s `Type: "removed"`; nejedná se o
vyučovací hodiny. Pro vlastní přehled absencí tedy projděte
`data.Days[].Hours[].Atoms[]` a zpracujte položky s `Type: "atom"`.

### `TooltipDetails`

`TooltipDetails` u položky `atom` je JSON serializovaný do řetězce, nikoli přímo
vnořený JSON objekt. Obsahuje údaje používané tooltipem, včetně polí:

`type`, `subjecttext`, `assistance`, `assistancePrev`, `withAssistance`,
`assistancesCount`, `teacher`, `room`, `group`, `theme`, `notice`, `changeinfo`,
`homeworks`, `absencetext`, `hasAbsent`, `absentInfoText`,
`HasPlannedClassification`, `IsLastRoomLesson`, `SubjectName`, `day`, `time`,
`IdentCode`, `absenceType`, `changeBadgeChar`, `infoChangeCode`,
`PlannedClassificationCaption`, `hourIndex`.

Pro klasifikaci absence je v tomto objektu relevantní zejména `absenceType` a
text `absencetext`. Stejné údaje jsou dostupné v jednodušších polích
`StudentAbsence` a `StudentAbsenceText` na úrovni položky rozvrhu.

U položky `Type: "removed"` má `TooltipDetails` jinou strukturu a obsahuje
zejména `type`, `subjecttext`, `absentinfo`, `removedinfo`, `AbsentInfo`, `day`
a `time`.

### `Days[].Absences[]`

`Absences` obsahuje samostatné překryvné události zobrazené v rozvrhu dne. Nejde
o klasifikaci absence žáka přiřazenou ke konkrétní vyučovací hodině.

| Pole                 | Popis                                                                       |
| -------------------- | --------------------------------------------------------------------------- |
| `Caption`            | Krátký text události zobrazený v rozvrhu.                                   |
| `StudentAbsenceKind` | Typ absence související s překryvnou událostí.                              |
| `IsSupervision`      | Určuje, zda jde o dozor.                                                    |
| `Start`              | Začátek události jako číselná časová hodnota v minutách.                    |
| `Duration`           | Délka události v minutách.                                                  |
| `Begin`              | Začátek události ve formátu `HH:mm:ss`.                                     |
| `End`                | Konec události ve formátu `HH:mm:ss`.                                       |
| `HourIndex`          | Index časového úseku, ve kterém událost začíná.                             |
| `CssX`               | Vodorovná pozice události v rozvrhu.                                        |
| `CssWidth`           | Šířka události v rozvrhu.                                                   |
| `TooltipDetails`     | JSON řetězec s podrobnostmi události, například jejím názvem, dnem a časem. |

Příklady těchto událostí jsou projektový den, třídnická hodina nebo přednáška.
Nezapočítávejte je jako jednotlivé absence žáka.

### `data.Hours[]` a `data.Raster[]`

`data.Hours[]` popisuje společnou časovou osu rozvrhu.

| Pole         | Popis                                     |
| ------------ | ----------------------------------------- |
| `Caption`    | Označení vyučovací hodiny.                |
| `BeginTime`  | Začátek časového slotu ve formátu `H:mm`. |
| `EndTime`    | Konec časového slotu ve formátu `H:mm`.   |
| `CssX`       | Vodorovná pozice slotu v rozvrhu.         |
| `CssWidth`   | Šířka slotu v rozvrhu.                    |
| `StackLevel` | Úroveň slotu při vrstvení v zobrazení.    |

`data.Raster[]` definuje dílky časové mřížky použité při vykreslení rozvrhu.

| Pole         | Popis                                    |
| ------------ | ---------------------------------------- |
| `Time`       | Časový bod mřížky ve formátu `HH:mm:ss`. |
| `IsFullHour` | Určuje, zda jde o plnou hodinu.          |
| `CssX`       | Vodorovná pozice dílku mřížky.           |
| `CssWidth`   | Šířka dílku mřížky.                      |

## Identifikátor hodiny

`IdentCode` se používá také při navigaci na přehled výuky:

```text
/next/vyuka.aspx?atomIdentCode={IdentCode}
```

Webová aplikace tento odkaz zobrazuje v detailu položky rozvrhu pod názvem
`Přehled výuky`.

## Porovnání s dalšími endpointy rozvrhu

- [`/Timetable/Public/`](timetable_public.md) poskytuje veřejné zobrazení
  rozvrhu ve formě HTML.
- `/Timetable/GetContentData` vrací strukturovaná data rozvrhu ve formě JSON
  včetně klasifikace absence přihlášeného žáka u jednotlivých hodin.
- [`/api/3/absence/student`](absence.md) poskytuje souhrnné údaje o absencích
  podle dnů a předmětů. `GetContentData` na rozdíl od něj obsahuje klasifikaci
  přímo u jednotlivých hodin.

`GetContentData` je zdrojem strukturovaných dat používaných webovou aplikací pro
sestavení zobrazení rozvrhu.
