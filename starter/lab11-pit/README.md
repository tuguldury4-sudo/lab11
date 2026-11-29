# Лаборатори №11 — Mutation testing (PIT)

**Оюутны нэр:** Я. Төгөлдөр  
**Оюутны код:** B242270806

## Ажлын орчин

```text
openjdk version "21.0.13.1" 2026-11-17 LTS
OpenJDK Runtime Environment Microsoft-16059585 (build 21.0.13.1+2-LTS)
OpenJDK 64-Bit Server VM Microsoft-16059585 (build 21.0.13.1+2-LTS, mixed mode, sharing)

Apache Maven 3.9.9
Java version: 21.0.13.1, vendor: Microsoft
OS name: "windows 11", version: "10.0", arch: "amd64"
```

## Эхний хэмжилт

![JaCoCo эхний тайлан](screenshots/jacoco-start.png)

JaCoCo тайлангаар мөрийн хамралт **25/25 (100%)**, салааны хамралт **38/41 (92%)** гарсан. Харин PIT **63** мутаци үүсгэснээс зөвхөн **17**-г устгаж, Mutation Coverage болон Test Strength хоёулаа **27%** байв. Иймээс кодын мөр бүрийг ажиллуулсан нь үр дүнг зөв шалгасан гэсэн үг биш; сул `assertNotNull` болон муж шалгасан assertion-ууд олон алдаатай хувилбарыг ялгаж чадаагүй байна.

Нотолгоо:

- [Maven verify-ийн бүтэн гаралт](results/mvn-verify-start.txt)
- [JaCoCo CSV](results/jacoco-start.csv)
- [PIT эхний бүтэн гаралт](results/pit-start.txt)

## A. Амьд мутантуудын ангилал

Эхний тайланд амьд үлдсэн **46** мутантыг нэг мөрөнд ижил шалтгаантайгаар нь нэгтгэв. Эдгээр нь бүгд бодит буцаах утга, зөвшөөрөгдөх оролт эсвэл заагийн зан төлөвийг өөрчилж байгаа тул equivalent биш, **тест дутуу** мутантууд юм.

| Кодын мөр | PIT мутаци (тоо) | Ангилал | Үндэслэл ба арга хэмжээ |
|---:|---|---|---|
| 20 | `changed conditional boundary` (2) | Тест дутуу | `0` ба `100`-г буруу хүчингүй болгох бодит өөрчлөлт тул хоёр хүчинтэй заагийн тест нэмнэ. |
| 23 | `replaced return value with ""`, `changed conditional boundary`, `removed conditional → true/false` (4) | Тест дутуу | A ангиллын утга болон 90-ийн зааг өөрчлөгдөх тул `95`, `90`, `89.99` дээр exact oracle хэрэглэнэ. |
| 24 | `replaced return value with ""`, `changed conditional boundary`, `removed conditional → true/false` (4) | Тест дутуу | B ангиллын утга болон 80-ийн зааг өөрчлөгдөх тул `85`, `80`, `79.99`-г яг утгаар шалгана. |
| 25 | `replaced return value with ""`, `changed conditional boundary`, `removed conditional → true/false` (4) | Тест дутуу | C ангиллын утга болон 70-ийн зааг өөрчлөгдөх тул `75`, `70`, `69.99`-г яг утгаар шалгана. |
| 26 | `replaced return value with ""`, `changed conditional boundary`, `removed conditional → true/false` (4) | Тест дутуу | D ангиллын утга болон 60-ийн зааг өөрчлөгдөх тул `65`, `60`, `59.99`-г яг утгаар шалгана. |
| 27 | `replaced return value with ""` (1) | Тест дутуу | F-ийн бодит үр дүн хоосон мөр болох тул F утгыг `assertEquals`-оор шалгана. |
| 36 | `Changed switch default to be first case` (1) | Тест дутуу | F дүнг A мэт тооцох бодит өөрчлөлт тул бүх үсгэн дүн орсон GPA тест нэмнэ. |
| 38 | `Replaced double addition with subtraction` (1) | Тест дутуу | B-ийн 3 оноо хасагдвал голч өөрчлөгдөх тул exact GPA oracle хэрэглэнэ. |
| 40 | `Replaced double addition with subtraction` (1) | Тест дутуу | D-ийн 1 оноо хасагдвал голч өөрчлөгдөх тул exact GPA oracle хэрэглэнэ. |
| 44 | `replaced double return with 0.0d` (1) | Тест дутуу | Эерэг голчийг 0 болгох бодит өөрчлөлт тул 0-ээс ялгаатай голчийг яг утгаар шалгана. |
| 48 | `changed conditional boundary` (2), `removed conditional → true` (1) | Тест дутуу | `gpa=0`, `gpa=4`, `credits=0` хүчинтэй эсэх өөрчлөгдөх тул оролтын бүх заагийг шалгана. |
| 51 | `removed equality check → true/false` (2) | Тест дутуу | Зөрчилтэй болон зөрчилгүй тохиолдлын тэтгэлэг өөрчлөгдөх тул хоёр замын exact үр дүнг шалгана. |
| 52 | `replaced int return with 0`, `changed conditional boundary` (2), `removed conditional → true/false` (4) | Тест дутуу | 100%-ийн дүрэм болон `3.8/15` заагууд өөрчлөгдөх тул exact болон хосолсон заагийн тест нэмнэ. |
| 53 | `replaced int return with 0`, `changed conditional boundary` (2), `removed conditional → true/false` (4) | Тест дутуу | 70%-ийн дүрэм болон `3.4/12` заагууд өөрчлөгдөх тул exact болон хосолсон заагийн тест нэмнэ. |
| 54 | `replaced int return with 0`, `changed conditional boundary`, `removed conditional → true/false` (4) | Тест дутуу | 50%-ийн дүрэм болон `3.0` зааг өөрчлөгдөх тул яг зааг ба доод хөрш утгыг шалгана. |

Тооллого: 2 + 4 + 4 + 4 + 4 + 1 + 1 + 1 + 1 + 1 + 3 + 2 + 7 + 7 + 4 = **46 амьд мутант**.

## B. Тестүүдийг хүчтэй болгосон нь

### B1 — Exact assertion

`assertNotNull` болон `assertTrue(муж)` шалгалтуудыг үсгэн дүн, GPA, тэтгэлгийн яг хүлээгдэж буй утгын `assertEquals` болгосон. Зөвхөн oracle-ийг ингэж чангаруулахад устгасан мутант **17-оос 45**, Mutation Coverage **27%-аас 71%** болж өсөв.

| Үе | Generated | Killed | Mutation Coverage | Test Strength | Нотолгоо |
|---|---:|---:|---:|---:|---|
| Эхлэл | 63 | 17 | 27% | 27% | [pit-start.txt](results/pit-start.txt) |
| B1 exact assertion | 63 | 45 | 71% | 71% | [pit-B1.txt](results/pit-B1.txt) |
| B2 заагийн тест | 63 | 63 | **100%** | **100%** | [pit-B2.txt](results/pit-B2.txt) |

### B2 — Зааг утгын тест

`letterGrade`-д 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0, 100; `gpa`-д A–F бүх үсгэн дүн; `scholarship`-д 3.8/15, 3.4/12, 3.0 болон оролтын 0/4/0 заагуудыг нэмсэн. Ингэснээр үлдсэн бүх 18 мутант устаж, Mutation Coverage ба Test Strength **100%** болов. Эцсийн 10 JUnit тест алдаагүй ажилласан бөгөөд `src/main` код өөрчлөгдөөгүй.

![PIT эцсийн тайлан](screenshots/pit-final.png)

Нэмэлт нотолгоо: [эцсийн Maven verify](results/mvn-verify-final.txt), [эцсийн JaCoCo CSV](results/jacoco-final.csv).

## C. Гараар хийсэн мутант

`scholarship()` доторх `gpa >= 3.8` нөхцөлийг түр хугацаанд `gpa > 3.8` болгож `mvn test` ажиллуулахад `ScholarshipCalculatorTest.scholarship_handlesAwardBoundaries` тест унав. Алдаа нь [ScholarshipCalculatorTest.java-ийн 99-р мөр](src/test/java/mn/edu/must/sqat/ScholarshipCalculatorTest.java#L99)-д `expected: <100> but was: <70>` байсан бөгөөд Maven **exit code 1** буцаасан; бүтэн нотолгоо [mvn-test-manual-mutant.txt](results/mvn-test-manual-mutant.txt)-д байна. Дараа нь `git restore -- src/main/java/mn/edu/must/sqat/ScholarshipCalculator.java` командаар кодыг буцаасан ба мутант commit-д ороогүй.

### Өөрийн equivalent мутант

`gpa()`-ийн `default: break;` мөрийг `default: total += 0; break;` болгох нь миний зохиосон equivalent мутант юм. F дүн дээр `total`-д 0 нэмэх нь анхны кодтой яг ижил ажиглагдах үр дүн гаргах тул ямар ч зөв тест энэ мутантыг ялгаж чадахгүй.

## Дүгнэлт

Мөрийн хамралт кодын аль хэсэг ажилласныг харуулдаг боловч үр дүн зөв шалгагдсан эсэхийг хэлдэггүй. Эхний багц 100% line coverage-тэй атлаа мутацийн оноо 27% байсан нь энэ ялгааг тодорхой харуулсан. Exact assertion нэмэхэд оноо 71% болсон нь тестийн oracle чанар шууд нөлөөлдгийг батлав. Заагийн тестүүд нөхцөлийн оператор өөрчлөгдөхөд гарах алдааг илрүүлж, оноог 100% хүргэсэн. Mutation score нь тестүүд бодит алдааны жижиг хувилбаруудыг таньж чадаж байгаа эсэхийг хэмждэг. AI-аар үүсгэсэн тестүүд олон мөр ажиллуулсан ч сул assertion эсвэл заагийн кейс орхих боломжтой. Тиймээс AI-ийн тестийг зөвхөн coverage-оор бус PIT-ийн амьд мутант болон mutation score-оор давхар шалгах шаардлагатай.

## Ажиллуулах

```powershell
mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

JaCoCo тайлан `target/site/jacoco/index.html`, PIT тайлан `target/pit-reports/index.html` дотор үүснэ.

