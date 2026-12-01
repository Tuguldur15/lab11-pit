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
| 36 | Changed switch default to be first case | 1 | Equivalent | Тайлбарыг доор үз |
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
- **Мөр 36:** default-д `break` л байдаг тул default-ийг эхэнд нь зөөхөд ямар ч үсгэн дүн өөр салаанд орохгүй, зан төлөв ижил тул equivalent.
- **Мөр 38, 40:** тестүүд голчийг зөвхөн 0-4 мужид байгааг шалгадаг тул нэмэхийг хасахаар сольсон ч муж дотроо үлддэг, тест дутуу.
- **Мөр 44:** return утгыг 0.0 болгоход assertTrue(муж) 0-г мужид хүлээн авдаг, тест дутуу.
- **Мөр 48:** gpa 0 ба 4, credits 0 хязгаарын утга шалгагдаагүй, тест дутуу.
- **Мөр 51:** хөнгөлөлтийн өмнөх нөхцөл өөрчлөгдвөл буцах утга өөрчлөгддөг, гэхдээ тестүүд зөвхөн муж шалгадаг тул тест дутуу.
- **Мөр 52-54:** тэтгэлгийн хувь (100/70/50) яг шалгагдаагүй, зааг утгын тест дутуу.

Equivalent гэж зөвхөн мөр 36-г ангилсан. Бусад нь бүгд бодит зан төлөвийг өөрчилдөг тул тест дутуу. B2-ийн дараа PIT дахин ажиллуулж энэ ангиллыг баталгаажуулна.
