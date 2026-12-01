# Лаборатори №11: Mutation testing — PIT

Овог нэр: Т.Төгөлдөр

Оюутны код: B242270050

## Орчин

```
java version "25.0.2" 2026-01-20 LTS
Java(TM) SE Runtime Environment (build 25.0.2+10-LTS-69)
Java HotSpot(TM) 64-Bit Server VM (build 25.0.2+10-LTS-69, mixed mode, sharing)

Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
Maven home: /opt/homebrew/Cellar/maven/3.10.0/libexec
Java version: 27.0.1.0.3, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/27.0.1.0.3/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.0", arch: "aarch64", family: "mac"
```

## 1. Эхний хэмжилт (Starter)

JaCoCo (results/mvn-verify-start.txt, results/jacoco-start.csv): Line 25/25 (100%), Branch 38/41.

![JaCoCo start](screenshots/jacoco-start.png)

PIT (results/pit-start.txt): `>> Generated 63 mutations Killed 17 (27%)`, Test strength 27%.

![PIT start](screenshots/pit-start.png)

**Ажиглалт:** Line coverage 100% байсан ч mutation coverage зөвхөн 27% байв. Тестүүд кодын мөр бүрийг ажиллуулдаг боловч assertNotNull, assertTrue(муж) гэх мэт сул шалгалттай тул кодыг өөрчилсөн мутантыг барьж чаддаггүй. Өөрөөр хэлбэл coverage нь код ажилласан эсэхийг, mutation score нь үр дүнг яг шалгаж байгааг хэмждэг.

## 2. Хэсэг A: Амьд мутантуудын ангилал

63 мутантаас 46 нь амьд үлдсэн (results/survived-start.txt).

| Мөр | Мутаци (PIT) | Тоо | Ангилал | Арга хэмжээ |
|---|---|---|---|---|
| 20 | changed conditional boundary (< → <=, > → >=) | 2 | Тест дутуу | letterGrade(0), letterGrade(100) зааг тест |
| 23-26 | changed conditional boundary (>= → >) | 4 | Тест дутуу | 90, 80, 70, 60 заагийн тест |
| 23-26 | removed conditional, replaced comparison with true/false | 8 | Тест дутуу | Зааг хоёр талын утгыг assertEquals-аар шалгана |
| 23-27 | replaced return value with "" | 5 | Тест дутуу | assertNotNull-ийг assertEquals("A".."F") болгоно |
| 36 | Changed switch default to be first case | 1 | Тест дутуу | Бүх үсгэн дүнтэй gpa тест нэмнэ |
| 38, 40 | Replaced double addition with subtraction (B, D) | 2 | Тест дутуу | gpa-гийн яг утгыг assertEquals-аар шалгана |
| 44 | replaced double return with 0.0 | 1 | Тест дутуу | gpa-гийн яг утгыг шалгана |
| 48 | changed conditional boundary (gpa<0, gpa>4, credits<0) ба removed conditional true | 3 | Тест дутуу | gpa 0 ба 4, credits 0 хязгаарын тест |
| 51 | removed conditional - replaced equality check with false/true (hasViolation) | 2 | Тест дутуу | hasViolation=true үед яг 0 буцахыг шалгана |
| 52 | changed boundary (gpa>=3.8, credits>=15), removed conditional, replaced int return with 0 | 7 | Тест дутуу | 3.8/15, 3.79/15, 3.8/14 тест |
| 53 | changed boundary (gpa>=3.4, credits>=12), removed conditional, replaced int return with 0 | 7 | Тест дутуу | 3.4/12, 3.39/12, 3.4/11 тест |
| 54 | changed boundary (gpa>=3.0), removed conditional, replaced int return with 0 | 4 | Тест дутуу | 3.0, 2.99 тест |

**Үндэслэл:**
- **Мөр 20:** 0 ба 100 нь хүчинтэй оноо тул `<=`, `>=` болговол exception шидэх бодит зан төлөв өөрчлөгддөг, зааг тест дутуу.
- **Мөр 23-26:** зааг утга (90, 89.99 гэх мэт) шалгагдаагүй тул `>=` → `>` өөрчлөлт ялгагдахгүй, тест дутуу.
- **Мөр 23-27:** return утгыг "" болгоход тестийн assertNotNull "" -ийг null биш гэж хүлээн авдаг, assertion сул тул тест дутуу.
- **Мөр 36:** эхлээд equivalent гэж таамагласан боловч B2-ийн дараа PIT үүнийг устгасан тул бодит зан төлөв өөрчлөгдсөн байсан, тест дутуу.
- **Мөр 38, 40:** тестүүд голчийг зөвхөн 0-4 мужид байгааг шалгадаг тул нэмэхийг хасахаар сольсон ч муж дотроо үлддэг, тест дутуу.
- **Мөр 44:** return утгыг 0.0 болгоход assertTrue(муж) 0-г мужид хүлээн авдаг, тест дутуу.
- **Мөр 48:** gpa 0 ба 4, credits 0 хязгаарын утга шалгагдаагүй, тест дутуу.
- **Мөр 51:** хөнгөлөлтийн өмнөх нөхцөл өөрчлөгдвөл буцах утга өөрчлөгддөг, гэхдээ тестүүд зөвхөн муж шалгадаг тул тест дутуу.
- **Мөр 52-54:** тэтгэлгийн хувь (100/70/50) яг шалгагдаагүй, зааг утгын тест дутуу.

Эхлээд мөр 36-г equivalent гэж таамагласан боловч B2-ийн дараа PIT үүнийг устгасан тул бүх 46 амьд мутант тест дутуу байсан нь батлагдсан.

## 3. Хэсэг B: Тестүүдээ хүчтэй болгох

**B1:** assertNotNull болон assertTrue(муж) гэсэн сул шалгалтуудыг яг утгын assertEquals болгосон (letterGrade, gpa, scholarship тус бүр). Тестийн тоо 6 хэвээр.

**B2:** зааг утгын тестүүд нэмсэн: letterGrade 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0, 100 ба хязгаараас гарсан утга; gpa-гийн бүх үсгэн дүн (A, B, C, D, F); scholarship-ийн 3.8/15, 3.4/12, 3.0 заагууд; gpa 0 ба 4, credits 0 хязгаарууд. Тестийн тоо 6 болсноос 10 болсон.

| Хэмжилт | Файл | Generated | Killed | Mutation coverage | Test strength |
|---|---|---|---|---|---|
| Эхлэл | results/pit-start.txt | 63 | 17 | 27% | 27% |
| B1-ийн дараа | results/pit-B1.txt | 63 | 45 | 71% | 71% |
| B2-ийн дараа (эцсийн) | results/pit-B2.txt | 63 | 63 | 100% | 100% |

Эцсийн PIT тайлан:

![PIT final](screenshots/pit-final.png)

Зорилт болох Mutation coverage ≥ 85% биелсэн (100%). Амьд мутант үлдээгүй тул equivalent гэж үндэслэх мутант байхгүй.

## 4. Хэсэг C: Гараар нэг мутант (PIT-гүйгээр)

scholarship() доторх `gpa >= 3.8` нөхцөлийг `gpa > 3.8` болгож гараар өөрчөөд `mvn test` ажиллуулсан (results/mvn-test-manual-mutant.txt).

- Унасан тест: `ScholarshipCalculatorTest.scholarship_boundaries` (мөр 86)
- Алдааны мөр: `expected: <100> but was: <70>`

Яагаад гэвэл B2-ийн `scholarship(3.8, 15, false)` тест голч яг 3.8 үед 100 буцаахыг шаарддаг, мутацитай код 70 буцаасан. Дараа нь `git restore src/main`-ээр буцаасан тул мутацитай код commit хийгдээгүй.

**Өөрийн equivalent мутант:** gpa() доторх switch-ийн `default: break;` мөрийг устгасан (results/equivalent-mutant-test.txt). 10 тест бүгд дамжсан (`Tests run: 10, Failures: 0`, BUILD SUCCESS). Default салаа зөвхөн break хийдэг тул устгасан ч таарахгүй үсгэн дүнд (F) total өөрчлөгдөхгүй, гаралт ба зан төлөв хэзээ ч өөрчлөгддөггүй учраас ямар ч тест үүнийг барьж чадахгүй. Дараа нь git restore src/main-ээр буцаасан.

## 5. Дүгнэлт

Line coverage нь тест кодын мөрийг ажиллуулсан эсэхийг хэмждэг бол mutation score нь тест кодыг өөрчилсөн алдааг яг барьж чаддаг эсэхийг хэмждэг. Энэ лабд starter тестийн багц Line coverage 100% байсан ч mutation score зөвхөн 27% байсан нь тестүүд кодыг ажиллуулдаг боловч үр дүнг нь нарийн шалгадаггүйг харуулсан. Шалтгаан нь assertNotNull, assertTrue(муж) гэх мэт сул assertion болон зааг утгын тест дутуу байсан явдал юм. B1-д assertion-уудыг яг утгатай болгоход mutation score 27%-иас 71% болж, B2-д зааг утгын тест нэмэхэд 100% болсон. Гар мутант туршилтаар `>=` өөрчлөлтийг зааг утгын тест шууд барьж байгааг өөрийн нүдээр харсан. Equivalent мутант нь зан төлөвийг өөрчлөхгүй тул ямар ч тест барьж чадахгүй, иймээс mutation score-оос хасаж тооцох ёстой. Эхэндээ мөр 36-г equivalent гэж таамагласан боловч PIT үүнийг устгасан нь equivalent гэж ангилахдаа болгоомжтой байх ёстойг сануулсан. AI-гаар тест бичүүлбэл тест дамжих, coverage өндөр харагдах боловч assertion сул, зааг утга дутуу байж болох тул PIT-ээр заавал шалгаж, амьд мутантуудыг нь харж сайжруулах хэрэгтэй.

## Репозиторийн бүтэц

- `pom.xml`, `README.md`, `.gitignore`
- `src/main`, `src/test` (хүчтэй болгосон тестүүд)
- `results/` (pit-start.txt, pit-B1.txt, pit-B2.txt, mvn-*.txt, jacoco-start.csv, survived-start.txt)
- `screenshots/`

PIT ажиллуулах: `mvn test-compile org.pitest:pitest-maven:mutationCoverage`
