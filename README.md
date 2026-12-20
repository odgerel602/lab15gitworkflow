# Лаборатори 15 — Git workflow, PR review ба CI

F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)

## Оюутны мэдээлэл ба орчин

- GitHub хэрэглэгчийн нэр: `odgerel602`
- Бүтэн нэр: С. Одгэрэл
- Оюутны код: `B232270099`
- GitHub репозитор: <https://github.com/odgerel602/lab15gitworkflow>
- Хувилбарын бодит гаралт: [`results/versions.txt`](results/versions.txt)

```text
openjdk version "17.0.21.0.2" 2026-10-22 LTS
Apache Maven 3.9.16
Java version: 17.0.21.0.2
```

## CI-ийн хаалганууд

`mvn -B verify` нь Checkstyle (`validate`), Surefire (`test`), JaCoCo
(`verify`, line coverage хамгийн багадаа 80%) гэсэн гурван хаалгыг ажиллуулна.
Локал эхний build-ийн бүрэн гаралт [`results/mvn-verify-start.txt`](results/mvn-verify-start.txt)-д
хадгалагдсан.

## Хэсэг 1 — Main branch protection

`Protect main` ruleset идэвхтэй. `main`-д pull request заавал шаарддаг, approvals-ийн
тоо 0 (ганцаарчилсан хувилбар), `build` status check болон up-to-date branch шаардана.
Force push хориглосон бөгөөд bypass list хоосон. Шууд push-ийн туршилт
`GH013: Repository rule violations found for refs/heads/main` гэсэн хариугаар
татгалзсан; гаралт [`results/direct-push-rejected.txt`](results/direct-push-rejected.txt)-д
байна.

## Хэсэг 2–3 — PR #1: multiply, divide

[PR #1](https://github.com/odgerel602/lab15gitworkflow/pull/1) нь `multiply`,
`divide` болон эерэг, тэг, сөрөг, бутархай бүхэл хуваалт, тэгээр хуваах тестүүдийг
нэмсэн. CI амжилттай: 0 Checkstyle зөрчил, 10 тест, JaCoCo pass
([Actions run](https://github.com/odgerel602/lab15gitworkflow/actions/runs/50021022400)).
Энэ PR GitHub дээр merge commit-оор нэгтгэгдсэн.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| PR #1-ийн `multiply`: `int` үржвэр хязгаараас хэтрэх үед хөндөлтгүй эргэх (overflow). | 1. Хязгаарын утгууд; 2. Тестүүд | Зассан: `Math.multiplyExact` ашиглан overflow-д `ArithmeticException` шидэж, хязгаарын тест нэмсэн. Шийдэвр шинэ PR-аар оруулагдана. |
| PR #1-ийн `divide`: `Integer.MIN_VALUE / -1` хязгаарын комбинацид overflow-той тул explicit exception шаардлагатай. | 1. Онцгой тохиолдол; 2. Тестүүд | Зассан: хязгаарын комбинацид `ArithmeticException` шидэж, regression test нэмсэн. |
| PR #1-ийн diff-д 2 бодит inline review thread нээсэн: R22 (`multiply` overflow) болон R27 (`Integer.MIN_VALUE / -1`). | 6. Процесс | Хоёр thread-ийг хариулж resolve хийсэн. Засварын PR #5-д 2 олдворын шийдвэрийг оруулсан. |

## Хэсэг 4 — PR #2: зориудын улаан CI

[PR #2](https://github.com/odgerel602/lab15gitworkflow/pull/2) гурван commit-той;
GitHub Actions-ийн түүх улаан → улаан → ногоон дарааллыг харуулна.

1. Эхний commit Checkstyle-ийн 6 зөрчилтэй байсан. `validate` шатанд Checkstyle
   эхэлж унасан тул Maven lifecycle цааш үргэлжлээгүй; Surefire болон JaCoCo ажиллаагүй,
   иймээс энэ логт coverage-ийн мөр байхгүй. Дэлгэрэнгүй:
   [`results/pr2-1-checkstyle.txt`](results/pr2-1-checkstyle.txt) болон
   [Actions run 4](https://github.com/odgerel602/lab15gitworkflow/actions/runs/50021778821).
2. Хэв маягийг зассаны дараа тестүүд өнгөрсөн ч JaCoCo `lines covered ratio is 0.70,
   but expected minimum is 0.80` гэж унасан. Дэлгэрэнгүй:
   [`results/pr2-2-coverage.txt`](results/pr2-2-coverage.txt) болон
   [Actions run 5](https://github.com/odgerel602/lab15gitworkflow/actions/runs/50022012318).
3. `percentOf`-ийн үндсэн болон хуваагч тэг байх тестүүдийг нэмсний дараа 0 Checkstyle
   зөрчил, 12 амжилттай тест, JaCoCo pass, `BUILD SUCCESS` гарсан.
   [`results/pr2-3-green.txt`](results/pr2-3-green.txt) болон
   [Actions run 6](https://github.com/odgerel602/lab15gitworkflow/actions/runs/50022201288).

PR #2 мөн merge commit-оор нэгтгэгдсэн. CI-ийн ногоон байдал нь кодын автомат шалгалтыг
баталсан боловч хүний review-г орлохгүй.

## Дүгнэлт

Checkstyle нь буруу нэршил, хаалт, операторын зай зэрэг хэв маягийн зөрчлийг CI дээр
илрүүлж, JaCoCo тестгүй кодыг 80%-ийн босгоор хаалаа. Checkstyle унахад Maven `validate`
үе дээрээ зогссон тул coverage шалгалт эхлээгүй. Хүний review нь API-ийн ойлгомж,
шаардлага болон тестийн сонголтын талаар асуулт тавьж чадна. PR #1-д R22 болон R27
дээр хоёр бодит inline олдвор нээж, хариулж resolve хийсэн. PR #2-ын жижиг засварууд
улаанаас ногоон руу гурван commit-оор
шилжиж, хурдан эргэлтийн зарчмыг харууллаа. Энэ процессыг курсын бусад төсөлд хэрэглэх
нь ашигтай. PR #1-д олдсон overflow, хязгаарын тестийн олдворуудыг энэ засварын PR-аар
засаж, `review-ai.md`-д бодит review шийдвэр, хариултуудыг бүртгэсэн.

## Тайлангийн өөрчлөлт

Анхны тайлан ба rejection log-ийг [PR #3](https://github.com/odgerel602/lab15gitworkflow/pull/3)-аар,
оюутны мэдээллийг [PR #4](https://github.com/odgerel602/lab15gitworkflow/pull/4)-аар шинэчилж байна.
