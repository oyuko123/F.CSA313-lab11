
# Лаборатори №11 — Mutation Testing (PIT)

## Оюутны мэдээлэл
- **Овог, нэр:** [Т. Оюунжаргал]
- **Оюутны код:** [B232270149]
- **Java:** 21.0.2
- **Maven:** 3.9.9
- **Git:** 2.47.1

## Part A — Амьд мутантуудын ангилал

### Эхний PIT хэмжилт

- Generated mutations: 63
- Killed mutations: 17
- Survived mutations: 46
- Mutation Coverage: 27%
- Test Strength: 27%
- Line Coverage: 100% (25/25)

### Амьд мутантуудын ангиллын хүснэгт

| Мөр | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Арга хэмжээ |
|---:|---|---:|---|---|
| 20 | Changed conditional boundary | 2 | Тест дутуу | Оролтын хязгаарын тест нэмэх |
| 23 | Replaced return value with empty string; changed conditional boundary; removed conditional (true/false) | 4 | Тест дутуу | Яг утгын assertion болон заагийн тест нэмэх |
| 24 | Removed conditional (true/false); changed conditional boundary; replaced return value with empty string | 4 | Тест дутуу | B1 assertion, B2 заагийн тест |
| 25 | Removed conditional (true/false); replaced return value with empty string; changed conditional boundary | 4 | Тест дутуу | B1 assertion, B2 заагийн тест |
| 26 | Removed conditional (true/false); replaced return value with empty string; changed conditional boundary | 4 | Тест дутуу | B1 assertion, B2 заагийн тест |
| 27 | Replaced return value with empty string | 1 | Тест дутуу | Яг утгын assertion нэмэх |
| 36 | Changed switch default to be first case | 1 | Тест дутуу | GPA-ийн бүх үсгэн дүнг шалгах |
| 38 | Replaced double addition with subtraction | 1 | Тест дутуу | GPA-ийн яг тооцооллыг шалгах |
| 40 | Replaced double addition with subtraction | 1 | Тест дутуу | GPA-ийн яг тооцооллыг шалгах |
| 44 | Replaced double return with 0.0 | 1 | Тест дутуу | GPA-ийн яг утгыг шалгах |
| 48 | Changed conditional boundary; removed conditional | 3 | Тест дутуу | GPA болон credits-ийн хязгаарын тест нэмэх |
| 51 | Removed conditional (equality check) | 2 | Тест дутуу | hasViolation нөхцөлийг шалгах |
| 52 | Replaced int return with 0; removed conditional; changed conditional boundary | 7 | Тест дутуу | Scholarship-ийн 3.8, 15 заагийг шалгах |
| 53 | Replaced int return with 0; removed conditional; changed conditional boundary | 7 | Тест дутуу | Scholarship-ийн 3.4, 12 заагийг шалгах |
| 54 | Replaced int return with 0; removed conditional; changed conditional boundary | 4 | Тест дутуу | Scholarship-ийн 3.0 заагийг шалгах |
| **Нийт** | | **46** | **Тест дутуу** | |

### Ангиллын үндэслэл

- **Changed conditional boundary:** Нөхцөлийн заагийг өөрчилснөөр тухайн хязгаарын оролтын үр дүн өөрчлөгдөх боломжтой тул зааг утгын тест дутуу.
- **Removed conditional:** Нөхцөлийг устгаснаар програмын шийдвэрлэх логик өөрчлөгдөх тул тухайн нөхцөлийг шалгах тест дутуу.
- **Replaced return value:** Буцаах утгыг өөрчилснөөр функцийн бодит үр дүн өөрчлөгдөх тул яг утгын assertion дутуу.
- **Changed switch default:** Switch-ийн default үйлдэл өөрчлөгдсөн тул GPA-ийн бүх үсгэн дүнгийн хувилбарыг шалгах тест дутуу.
- **Replaced addition with subtraction:** Нэмэх үйлдлийг хасах үйлдлээр сольсноор GPA-ийн тооцоолол өөрчлөгдөх тул яг утгын тест дутуу.

Эхний хэмжилтээр 63 мутантаас 46 нь амьд үлдсэн. Эдгээр мутантын өөрчлөлтүүд програмын бодит зан төлөвт нөлөөлөх боломжтой тул equivalent гэж ангилаагүй. Иймээс тестийн багцын assertion болон зааг утгын шалгалтыг сайжруулах шаардлагатай.


## Part B1 — Assertion-уудыг хүчтэй болгох

Анхны тестийн багцад assertNotNull(), assertTrue() зэрэг сул assertion ашигласан байсан. Эдгээр нь функц ямар нэг утга буцааж байгааг эсвэл үр дүн тодорхой мужид байгааг л шалгаж байсан.

B1 хэсэгт эдгээр assertion-уудыг яг хүлээгдэж буй утгатай assertEquals() болгон өөрчилсөн.

Хийгдсэн өөрчлөлтүүд:

- letterGrade(): A, B, C, D, F үсгэн дүнг яг утгаар шалгасан.
- gpa(): GPA тооцооллын яг утгыг assertEquals() ашиглан шалгасан.
- scholarship(): 100, 70, 50, 0 хувийн тэтгэлгийн үр дүнг яг утгаар шалгасан.
- Алдаатай оролтын assertThrows() шалгалтуудыг хэвээр хадгалсан.

### B1 PIT хэмжилтийн үр дүн

| Үзүүлэлт | Эхний хэмжилт | B1-ийн дараа |
|---|---:|---:|
| Generated mutations | 63 | 63 |
| Killed mutations | 17 | 45 |
| Survived mutations | 46 | 18 |
| Mutation Coverage | 27% | 71% |
| Line Coverage | 100% | 100% |

B1-ийн дараа mutation coverage 27%-аас 71% болж өссөн. Энэ нь яг утгын assertion ашиглах нь програмын буруу үр дүнг илрүүлэх чадварыг нэмэгдүүлж байгааг харуулж байна. Гэсэн хэдий ч 18 мутант амьд үлдсэн тул зааг утгын тестүүдийг B2 хэсэгт нэмж боловсруулах шаардлагатай.

PIT тайлангийн бүрэн гаралт: `results/pit-B1.txt`.


## Part B2 — Зааг утгын тестүүд нэмэх

B2 хэсэгт програмын үндсэн логикийн зааг утгуудыг шалгах шинэ тестүүд нэмсэн.

Хийгдсэн өөрчлөлтүүд:

- letterGrade(): 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0 болон 100 оноонуудыг шалгасан.
- gpa(): A, B, C, D, F бүх үсгэн дүнгийн GPA тооцооллыг шалгасан.
- scholarship(): GPA 3.8, 3.4, 3.0 болон credits 15, 12, 0 заагуудыг шалгасан.
- GPA-ийн 0 болон 4 хязгаарыг шалгасан.
- hasViolation=true үед тэтгэлэг 0 болохыг шалгасан.
- Сөрөг GPA болон credits зэрэг буруу оролтын шалгалтуудыг нэмсэн.

### Гурван удаагийн PIT хэмжилтийн харьцуулалт

| Үзүүлэлт | Initial | B1 | B2 |
|---|---:|---:|---:|
| Generated | 63 | 63 | 63 |
| Killed | 17 | 45 | 63 |
| Survived | 46 | 18 | 0 |
| Mutation Coverage | 27% | 71% | 100% |
| Line Coverage | 100% | 100% | 100% |
| Test Strength | 27% | 71% | 100% |

### B2-ийн үр дүн

Эцсийн PIT хэмжилтээр 63 мутантын бүх 63-ыг тестүүд амжилттай илрүүлсэн. Амьд үлдсэн мутант байхгүй бөгөөд Mutation Coverage болон Test Strength хоёулаа 100% болсон.

Энэ нь B1-д яг утгын assertion нэмэхээс гадна B2-д зааг утгуудыг системтэй шалгаснаар тестийн чанар мэдэгдэхүйц сайжирсныг харуулж байна.

PIT-ийн бүрэн гаралт: `results/pit-B2.txt`.
