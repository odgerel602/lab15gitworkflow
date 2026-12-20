# PR #1 — AI code review

## Хураангуй

PR #1 нь `multiply(int, int)` болон `divide(int, int)`-ийг нэмсэн. Multiplication, divide
тор, тэгээр хуваах exception болон тестүүдийг хамарсан.

## Олдвор ба шийдвэр

| # | Checklist чиглэл | PR мөр | Олдвор | Шийдвэр |
|---|---|---|---|---|
| 1 | Correctness / BVA | `Calculator.java: multiply` | `int` үржвэр хязгаараас хэтэрсэн үед silent overflow болж, жишээ нь `Integer.MAX_VALUE * 2` нь `-2` болно. | Зассан: `Math.multiplyExact` ашиглаж, overflow-д `ArithmeticException` шиднэ. Тестээр `Integer.MAX_VALUE, 2`-ыг шалгасан. |
| 2 | Correctness / exceptions | `Calculator.java: divide` | `Integer.MIN_VALUE / -1` нь overflow дагуу Java-д шаардлагатай exception хандах хэрэгтэй; PR #1-д энэ хязгаарын тест байхгүй. | Засварын PR-д `Integer.MIN_VALUE, -1` edge case-н тестийг нэмж, өгөгдсөн төрөлд зөв exception тогтмол болгосон. |
| 3 | Tests | `CalculatorTest.java` | PR #1-ийн тестүүд эерэг, сөрөг, тэг болон divide-by-zero-г хамарсан боловч integer overflow хязгаарын тест алга байв. | `multiplyOverflowThrows` тест нэмсэн; divide edge case-г мөн иж бүрдэлд нэмсэн. |
| 4 | Readability | `Calculator.java` | Нэршил болон Javadoc ойлгомжтой; аргууд богино, нэг л зүйлийг хийж байна. | Ашиглалтыг өөрчилсөнгүй. |
| 5 | Security | PR diff | Гадны оролт/нууц, external I/O байхгүй. | Алдаагүй; нэмэлт өөрчлөлт шаардлагагүй. |
| 6 | Design | `Calculator.java` | Нийтийн API нь хэт нэмэлтгүй; integer ашиглах шийдэл баримтжсан. | Overflow-ийн тогтмол behavior-ийг нэмж, бэлэн Java API ашигласан. |
| 7 | Process | PR #1 | CI 10 тестээр ногоон байсан. R22 болон R27 дээр 2 inline олдвор нээсэн. | Олдворуудыг author response/resolve болон засварын PR #5-ээр бүртгэсэн. |

## PR #1-д бүртгэгдсэн inline review

- R22, `Calculator.java`-ийн `multiply` мөрөнд integer overflow-ын олдвор нээсэн.
- R27, `Calculator.java`-ийн `divide` мөрөнд `Integer.MIN_VALUE / -1` хязгаарын олдвор нээсэн.
- R22 thread-д author response-бээр PR #5-д засвар хийснийг хариулсан.
- Хоёр thread-ийг PR #5-ийн шийдвэрт холбож resolve хийсэн.

## Авторын хариу

1. Overflow нь бодит алдааны зам учраас утгаа хөндөлтгүй эргэхээс илүү explicit exception сонгосон.
2. Divide-by-zero-ийн одоо байгаа behavior нь `IllegalArgumentException` бөгөөд test хамарсан.
3. Хязгаарын тест нэмэх нь regression-ийг хамгаална.

## Шаардлага

Энэ review нь AI-аар хийгдсэн. Анхны PR дээр жинхэнэ хүний inline review болон author response байгаагүй
бол, засварын PR-д шаардлагатай inline олдвор/хариулт бүрэн байх ёстой.
