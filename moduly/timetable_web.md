# Rozvrh – webová aplikace

## Požadavek

`POST /Timetable/GetContentData`

Požadavek vyžaduje autentizovanou webovou session. Autentizace probíhá pomocí session cookie.

Příklad požadavku:

```http
POST /Timetable/GetContentData
Content-Type: application/json
Cookie: <authenticated-session-cookie>
Referer: https://<school-domain>/Timetable
```

`Referer` je uveden jako příklad hlavičky požadavku webového prohlížeče, nikoli jako samostatný parametr endpointu.

Tělo požadavku:

```json
{
  "term": "cal",
  "date": "2026-12-14",
  "selectedClassId": ""
}
```

### Parametry

| Parametr | Popis |
|---|---|
| `term` | `now` pro aktuální rozvrh, `cal` pro kalendářní zobrazení historického data. |
| `date` | Datum ve formátu `YYYY-MM-DD`. |
| `selectedClassId` | Identifikátor vybrané třídy. Při načítání osobního rozvrhu byla použita prázdná hodnota. |

U historického zobrazení je potřeba zadat datum odpovídající požadovanému školnímu týdnu. Datum během prázdnin nemusí obsahovat žádné skutečné hodiny.

## Odpověď

Endpoint vrací JSON obsahující rozvrh. Zjednodušený příklad struktury:

```json
{
  "data": {
    "Days": [
      {
        "Hours": [
          {
            "Atoms": [
              {
                "Type": "atom",
                "IdentCode": "<LESSON_IDENT_CODE>",
                "Day": "14.12.2026 (pondělí)",
                "Time": "11:45 - 12:30",
                "SubjectText": "Elektronika",
                "SubjectAbbrev": "ELT",
                "StudentAbsence": "AbsentSchool",
                "StudentAbsenceText": "Nezapočtená absence"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

Příklad je zkrácený a anonymizovaný. Skutečná odpověď obsahuje další pole a může obsahovat více dnů, hodin i položek rozvrhu.

`Atoms` obsahuje jednotlivé položky rozvrhu. U skutečných hodin se vyskytuje `Type: "atom"`.

### Informace o hodině

Mezi pozorovaná pole objektu hodiny patří:

| Pole | Popis |
|---|---|
| `IdentCode` | Identifikátor položky rozvrhu používaný také při navigaci na přehled výuky. |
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

`IdentCode` se používá také při navigaci na přehled výuky:

```text
/next/vyuka.aspx?atomIdentCode={IdentCode}
```

Toto použití bylo pozorováno v HTML a JavaScriptu webové aplikace.

## Porovnání s dalšími endpointy rozvrhu

- [`/Timetable/Public/`](timetable_public.md) poskytuje veřejné zobrazení rozvrhu ve formě HTML.
- `/Timetable/GetContentData` vrací data rozvrhu ve formě JSON a v pozorované odpovědi obsahuje také klasifikaci absence přihlášeného žáka u jednotlivých hodin.

`/Timetable/GetContentData` tak poskytuje strukturovaná data, ze kterých může webová aplikace sestavit zobrazení rozvrhu. Veřejný endpoint `/Timetable/Public/` je určený pro veřejné zobrazení a neposkytuje stejná data o osobní absenci žáka.

Pro souhrnné absence podle dnů a předmětů slouží také [`/api/3/absence/student`](absence.md). Na rozdíl od něj obsahuje `GetContentData` klasifikaci absence přímo u jednotlivých hodin rozvrhu.

## Ověřené chování

- Požadavek byl ověřen s účtem typu student.
- Pro osobní rozvrh byla hodnota `selectedClassId` prázdný řetězec.
- V historickém zobrazení se používá `term: "cal"` a datum požadovaného týdne.
- Struktura odpovědi a dostupné hodnoty se mohou mezi instalacemi nebo verzemi lišit.
