# Spec — Хүчинтэй огноот хувилбарчлал

| | |
|---|---|
| **Feature** | `003-effective-dated-versioning` |
| **Repository** | `product-catalog` |
| **Authored** | `2026-08-19` |
| **Source material** | `raw/spec.md` (NC-02 concept draft: US-NC02-005 · US-NC02-006 · US-NC02-012 AC-1 · §6-Q12) · DOC-0284 §5.1 · DOC-0291 · EXT-18 |
| **Signer** | spec gate — the domain owner (T1). At T2 the plan signer asserts this too. |
| **Assertion** | *This is the right problem, and this is what "done" means.* |

## 1. Purpose and scope

Нөхцөлийн өөрчлөлт хийхэд аль хэдийн борлуулагдсан гэрээний нөхцөл чимээгүй давхарлагдан бичигдэх нь
энэ сервисийн хамгийн эрсдэлтэй зан үйл. Энэ feature нь бүтээгдэхүүний нөхцөлийг **хувилбар** болгож,
хувилбар бүрд хүчинтэй хугацаа тавьж, хугацаа давхцахыг блоклож, effective date хүрэхэд автоматаар
хүчин төгөлдөр болгож, өмнөх хувилбарыг уншигдахаар үлдээж, үүссэн instance-д `product_version_id`
өгч тухайн гэрээг өөрийн хувилбарт бэхлэнэ. Хоёр хувилбарын хоорондох diff нь «юу өөрчлөгдсөн»-ийг
харилцагчид тайлбарлах эх болно (EXT-18).

**Out of scope:** энэ feature нь хүү/шимтгэлийн утга агуулахгүй ба гэрээ борлуулагдсан **үнийг**
бэхлэхгүй (§6-Q12, OI-001), хэн батлахыг шийдэхгүй, бүтээгдэхүүний бичлэгийн өөрийн төлөвийг
эзэмшихгүй, аудитын нотолгооны сэргээлт ба export-ыг эзэмшихгүй, хүртээмжийн дүрмийг
хувилбарчлахгүй.

| Excluded | Where it lives instead | Boundary rule |
|---|---|---|
| Хүү/шимтгэлийн утга ба pricing профайлын хувилбар | NC-04 | Хувилбар нь pricing профайлын лавлагаа агуулна; тэр лавлагааны цаадах утга ба түүний хувилбар NC-04-т. |
| Бүтээгдэхүүний бичлэгийн төлөв (`draft` … `sunset`) | `001-catalog-record-core` | Бичлэгийн төлөв нь бүтээгдэхүүнд хамаарна; энд зарлагдсан төлөв нь хувилбарт хамаарна. |
| Хэн батлах эрхтэй, батламжийн дараалал | `002-parameter-change-approval` | Энэ feature нь батламжийн шийдвэрийн бичлэг байгааг шаардана; хэн гаргахыг 002 шийднэ. |
| Батламжийн нотолгооны сэргээлт, аудитад гаргах export, retention хуваарь | `007-catalog-audit-traceability` | `as_of` нь ажил хэрэгч уншилт; хэн, хэзээ, ямар үндэслэлээр гэсэн нотолгооны сэргээлт 007-д. |
| Eligibility дүрмийн хувилбар ба түүх | `004-product-eligibility` | Нөхцөлийн хувилбар энд; дүрмийн хувилбар 004-д. |
| Данс/зээлийн instance дээр `product_version_id` хадгалах | NC-06 / NC-07 / NC-09 | Энэ feature pin-ийг гаргана; instance түүнийг хадгална. |

## 2. Definitions

### Actors

*Actors:* Бэлтгэгч (Preparer), Хэрэглэгч сервис (Consumer service), Instance сервис (Instance service).

### Terms

- **Бэлтгэгч** — нөхцөлийн өөрчлөлтийг үүсгэдэг хүн: Credit Product Analyst (`raw/spec.md` P2) эсвэл
  Product Manager (P1).
- **Хэрэглэгч сервис** — каталогийг уншдаг сервис эсвэл суваг (P8).
- **Instance сервис** — данс, зээл, карт үүсгэдэг сервис: NC-06, NC-07, NC-09.
- **Хувилбар (version)** — нэг бүтээгдэхүүний нөхцөлийн нэг тодорхой олонлог: нөхцөлийн параметрийн
  утга ба бүтэц, pricing профайлын лавлагаа, effective date ба хувилбарын төлөв. Нэг бүтээгдэхүүн
  олон хувилбартай.
- **Хувилбарын identifier (`product_version_id`)** — бүтээгдэхүүний дотор давхцахгүй хувилбарын
  identifier.
- **Effective date** — хувилбарын нөхцөл хүчин төгөлдөр болох бизнес календарийн огноо.
- **Хүчинтэй хугацааны хүрээ** — хувилбарын effective date-ээс дараагийн хувилбарын effective
  date-ээс өмнөх хүртэлх хугацаа.
- **Давхцал** — ижил бүтээгдэхүүний хоёр хувилбарын хүчинтэй хугацааны хүрээ огтлолцох тохиолдол.
- **`as_of` уншилт** — тухайн огноогоор хүчинтэй хувилбарыг хүсэх уншилт.
- **Pin (бэхлэлт)** — instance үүсэх мөчид хүчинтэй байсан хувилбарын identifier-ийг instance-д
  хадгалуулах замаар тухайн гэрээг тэр хувилбарт бэхлэх.
- **Diff** — нэг бүтээгдэхүүний хоёр хувилбарын хооронд утга зөрсөн нөхцөлийн параметр бүрийг хоёр
  утгатайгаа хамт харуулсан хариулт.
- **Батламжийн шийдвэрийн бичлэг** — `002-parameter-change-approval`-ийн гаргасан бүрдсэн шийдвэр.
- **Бизнес алдаа** — юуг татгалзсаныг тодорхойлсон шалтгаантай татгалзал.

## 3. Functional requirements

### State model

*States:* `drafted`, `scheduled`, `effective`, `superseded`, `retired`, `cancelled`.
*Initial:* `drafted`. *Terminal:* `superseded`, `retired`, `cancelled`.

| From | Trigger | Guard | To | FR ids |
|---|---|---|---|---|
| `drafted` | батламж бүртгэгдэв | гарц нь батлав ба effective date өнгөрсөн биш ба ижил бүтээгдэхүүний өөр хувилбартай давхцал байхгүй | `scheduled` | FR-004, FR-006 |
| `drafted` | цуцлах | — | `cancelled` | FR-012 |
| `scheduled` | effective date хүрэв | — | `effective` | FR-007 |
| `scheduled` | цуцлах | одоогийн огноо effective date-ээс өмнө | `cancelled` | FR-011 |
| `effective` | дараагийн хувилбар хүчинтэй болов | — | `superseded` | FR-008 |
| `effective` | бүтээгдэхүүн sunset болов | — | `retired` | FR-024 |

Диаграм commit хийгдээгүй: энэ repository-д `statemodel-to-mermaid.mjs` generator байхгүй.

### Requirements — хувилбарын identity

- **FR-001** WHEN бэлтгэгч бүтээгдэхүүний нөхцөлд өөрчлөлт үүсгэхэд, the service shall бүтээгдэхүүний дотор давхцахгүй identifier-тэй шинэ хувилбарыг `drafted` төлөвт үүсгэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005
- **FR-002** The service shall `drafted` төлөвөөс гарсан хувилбарын нөхцөлд хийх дурын өөрчлөлтөөс бизнес алдаагаар татгалзах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-2
- **FR-003** The service shall бүтээгдэхүүний уншилтын хариулт бүрд хувилбарын identifier агуулах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-1

### Requirements — хүчинтэй огноо

- **FR-004** WHEN `drafted` төлөвт байгаа хувилбар өнгөрсөн бус effective date-тэйгээр батлагдахад, the service shall хувилбарыг `scheduled` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005
- **FR-005** IF хувилбар өнгөрсөн effective date-тэйгээр өргөгдвөл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must`
- **FR-006** IF хувилбарын хүчинтэй хугацааны хүрээ ижил бүтээгдэхүүний өөр хувилбартай давхцаж байвал, THEN the service shall батламжийг блоклож бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005 AC-1
- **FR-007** WHILE `scheduled`, WHEN хувилбарын effective date хүрэхэд, the service shall хувилбарыг `effective` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005 AC-3
- **FR-008** WHEN хувилбар `effective` болоход, the service shall тухайн бүтээгдэхүүний өмнө нь `effective` байсан хувилбарыг `superseded` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005 AC-1
- **FR-009** WHEN хувилбар `effective` болоход, the service shall шинэ хувилбарын identifier-ийг нэрлэсэн `product.changed` event нийтлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005 AC-3
- **FR-010** IF `effective` төлөвт байгаа хувилбарыг цуцлах хүсэлт ирвэл, THEN the service shall цуцлахаас татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must`
- **FR-011** WHEN `scheduled` төлөвт байгаа хувилбарыг effective date хүрэхээс өмнө цуцлахад, the service shall хувилбарыг `cancelled` төлөвт шилжүүлэх.
  *Priority:* `Must`
- **FR-012** WHEN `drafted` төлөвт байгаа хувилбарыг цуцлахад, the service shall хувилбарыг `cancelled` төлөвт шилжүүлэх.
  *Priority:* `Must`

### Requirements — `as_of` уншилт

- **FR-013** WHEN хэрэглэгч сервис бүтээгдэхүүнийг `as_of` огноотой хүсэхэд, the service shall тухайн огноогоор хүчинтэй байсан цорын нэг хувилбарыг буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-005 AC-2 · US-NC02-012 AC-1
- **FR-014** IF `as_of` огноо бүтээгдэхүүний бүх хувилбарын хамгийн эрт effective date-ээс өмнө байвал, THEN the service shall бүтээгдэхүүний өгөгдөл агуулаагүй not-found хариулт буцаах.
  *Priority:* `Must`
- **FR-015** WHEN хэрэглэгч сервис ирээдүйн `as_of` огноотой хүсэлт тавихад, the service shall тухайн огноонд хүчинтэй болохоор төлөвлөгдсөн хувилбарыг буцаах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-005 AC-2
- **FR-016** IF хүссэн `as_of` огноонд хүчинтэй ба төлөвлөгдсөн хувилбар байхгүй бол, THEN the service shall бүтээгдэхүүний өгөгдөл агуулаагүй not-found хариулт буцаах.
  *Priority:* `Must`

### Requirements — pin ба гэрээний бүрэн бүтэн байдал

- **FR-017** WHEN instance сервис бүтээгдэхүүн дээр данс эсвэл зээл үүсгэхэд, the service shall тэр мөчид `effective` байсан хувилбарын identifier-ийг instance хадгалахаар өгөх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-1
- **FR-018** WHEN хэрэглэгч сервис бүтээгдэхүүнийг хувилбарын identifier-ээр хүсэхэд, the service shall хувилбарын төлөвөөс үл хамааран тухайн хувилбарын нөхцөлийг буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-2 · AC-3
- **FR-019** IF `effective` бус хувилбар дээр шинэ instance үүсгэхээр pin хүсвэл, THEN the service shall pin өгөхөөс татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-3
- **FR-020** The service shall хувилбар `effective` төлөвөөс гарсны дараа ч түүнийг уншигдахаар хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-3

### Requirements — diff

- **FR-021** WHEN хэрэглэгч сервис нэг бүтээгдэхүүний хоёр хувилбарын diff хүсэхэд, the service shall утга зөрсөн нөхцөлийн параметр бүрийг хоёр утгатайгаа хамт буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-4 · EXT-18
- **FR-022** IF diff өөр өөр бүтээгдэхүүний хувилбаруудын хооронд хүсэгдвэл, THEN the service shall хүсэлтээс татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must`
- **FR-023** IF diff ямар ч бүтээгдэхүүнд байхгүй хувилбарын identifier нэрлэвэл, THEN the service shall not-found хариулт буцаах.
  *Priority:* `Must`

### Requirements — sunset ба үнэлгээний зааг

- **FR-024** WHEN бүтээгдэхүүний бичлэг sunset гэж бүртгэгдэхэд, the service shall тухайн бүтээгдэхүүний `effective` төлөвт байгаа хувилбар бүрийг `retired` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-3
- **FR-025** WHILE `retired`, the service shall тухайн хувилбар дээр pin өгөхөөс татгалзах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-3
- **FR-026** WHILE `retired`, the service shall хувилбарыг уншигдахаар хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-006 AC-3
- **FR-027** The service shall хадгалж байгаа хувилбар бүрээс хүү ба шимтгэлийн утгыг хасах.
  *Priority:* `Must` · *Source:* `raw/spec.md` §1.5
- **FR-028** The service shall хувилбарын үнэлгээний талаарх хүсэлтэд тухайн хувилбар агуулсан pricing профайлын лавлагааг буцааж ямар ч үнийн утга буцаахгүй байх.
  *Priority:* `Must` · *Source:* `raw/spec.md` §6-Q12

## 4. Non-functional requirements

| ID | Property | Metric | Threshold | Window | Scope | Enforcement |
|---|---|---|---|---|---|---|
| NFR-001 | latency | `as-of-read-duration` | p99 ≤ 120 ms | 5m | `as_of` уншилт | `canary` |
| NFR-002 | activation punctuality | `scheduled-activation-delay` | ≤ 60 s (өдрийн зааг дээрээс) | 5m | сервис | `canary` |
| NFR-003 | availability | `version-resolve-success-rate` | ≥ 99.95% | 5m | хувилбар шийдэх endpoint | `canary` |
| NFR-004 | overlap prevention | named test `version-overlap-rejection` | давхцсан хугацаатай хоёр хувилбар зэрэг `scheduled` эсвэл `effective` болохгүй | release тутам 1 удаа | батламж | `test` |
| NFR-005 | date boundary correctness | named test `effective-date-boundary` | activation нь бизнес календарийн өдрийн зааг дээр яг нэг удаа хийгдэнэ | release тутам 1 удаа | activation | `test` |

Босго бүр нь ноорог бичсэн талын санал (`raw/spec.md` §6-Q5 — тоон SLO байхгүй).

## 5. Success criteria

- **SC-001** Нэг квартал дахь аль ч үүссэн данс/зээлийн нөхцөл шинэ гэрээ байгуулагдалгүйгээр өөрчлөгдөөгүй.
- **SC-002** NC-06/NC-07/NC-09-д үүссэн instance бүр `product_version_id` агуулна.
- **SC-003** Төлөвлөсөн activation бүр гараар оролцохгүйгээр өөрийн effective date дээр хийгдсэн.
- **SC-004** «Миний нөхцөлд юу өөрчлөгдсөн» гэсэн харилцагчийн асуултад diff-ээс хариулагдана.
- **SC-005** Production-д хугацаа давхцсан хоёр хувилбар нэг ч удаа зэрэг оршиж байгаагүй.

## 6. Key entities

- **Product version** — нэг бүтээгдэхүүний нөхцөлийн нэг олонлог: `product_version_id`, нөхцөлийн
  параметрийн утга ба бүтэц, pricing профайлын лавлагаа, effective date, төлөв. Нэг бүтээгдэхүүнд
  олон; instance болон audit нь түүнийг заана.
- **Effective period** — хувилбарын хүчинтэй хугацааны хүрээ. Ижил бүтээгдэхүүний хүрээнүүд
  давхцахгүй.
- **Version pin** — instance үүсэх мөчид гаргасан бэхлэлт: instance-ийн identity, `product_version_id`
  ба гаргасан цаг. Instance сервис хадгална.
- **Version diff** — хоёр хувилбарын хооронд зөрсөн параметрүүдийн тооцоолсон хариулт; хадгалагдахгүй
  бөгөөд хувилбаруудаас гаргана.

## 7. Open items

| ID | Item | Blocks | Owner | Due |
|---|---|---|---|---|
| OI-001 | `raw/spec.md` §6-Q12: NC-02-ийн хувилбар нь pricing (NC-04) хувилбарыг агуулахгүй тул fixed-rate гэрээний нөхцөл бүрэн pin-лэгдэхгүй; «as-sold» term sheet-ийн snapshot-ыг хэн эзэмшихийг шийдээгүй. | FR-017, FR-028-ийн гэрээний бүрэн бүтэн байдлын хамгаалалт | EATPD (ADR) + CPDO | spec баталгаажихаас өмнө |
| OI-002 | Effective date-ийн цагийн бүс ба өдрийн зааг заагдаагүй; «тухайн шөнө автоматаар» (US-NC02-005) гэдэг нь ямар цагийн бүсийн шөнө болохыг баримтжуулаагүй. | FR-007, NFR-002, NFR-005 | CPDO + EATPD | T2 plan gate-ээс өмнө |
| OI-003 | NC-06/NC-07/NC-09 `product_version_id`-ийг хүлээн авч хадгалах contract тохирогдоогүй; хүлээж авахгүй бол FR-017 нь хэрэглэгчгүй pin болно. | FR-017, SC-002 | EATPD | T2 plan gate-ээс өмнө |
| OI-004 | `retired` ба `superseded` хувилбарын хадгалах хугацаа (DOC-0247 хуваарь) тодорхойгүй; FR-020/FR-026 «уншигдахаар» гэснээс өөр хязгаар зарлаагүй. | FR-020, FR-026 | DOC-0247 owner + CPDO | T2 plan gate-ээс өмнө |
| OI-005 | `001:FR-019` ба `003:FR-007` хоёул effective date хүрэхэд автомат шилжилтийг зарлаж байна (нэг нь бичлэгийн төлөв, нөгөө нь хувилбарын төлөв). Хоёр шилжилт нэг activation-аас гарах тул хэрэгжүүлэлтийн эзэн ба дараалал plan gate дээр шийдэгдэх ёстой. | `001:FR-019`, FR-007 | EATPD | T2 plan gate дээр |
| OI-006 | Diff-ийн үр дүнг харилцагчид тайлбарлах текст/disclosure-ийг хэн бэлтгэхийг заагаагүй (EXT-18 шаардлага нь текстийг шаарддаг). | FR-021-ийн EXT-18 нийцэл | LCD (compliance) | T2 plan gate-ээс өмнө |
| OI-007 | Батламжийн intake нь нөхцөлийн хувилбарыг хүлээн авах эсэх шийдэгдээгүй — `002:OI-009`-ыг үзнэ үү. | `drafted → scheduled` guard, FR-004 | CPDO + CSPD (DOA owner) | spec баталгаажихаас өмнө |

## 8. Assumptions

1. **Хувилбар нь зөвхөн бүтээгдэхүүний хувилбарыг pin-лэнэ** — хүсэгчийн сонголт. Борлуулсан үнийг
   бэхлэх нь NC-04/NC-09-д хамаарах ба OI-001-д гаргасан; NC-02 өөр сервисийн хувилбарын түүх дотор
   гар хүрэхгүй.
2. **`as_of` нь энд, нотолгооны сэргээлт 007-д** — хүсэгчийн сонголт. `as_of` нь «тэр өдөр ямар нөхцөл
   хүчинтэй байв»-д хариулна; «хэн зөвшөөрөв»-д 007 хариулна.
3. **Өнгөрсөн огноогоор хувилбар үүсгэхийг хориглосон** (FR-005). Оролт үүнийг заагаагүй; backdating
   зөвшөөрвөл аль хэдийн уншигдсан нөхцөл эргэн өөрчлөгдөх болно.
4. **Нэг бүтээгдэхүүнд нэг үед яг нэг хувилбар `effective`** — US-NC02-005 AC-1-ийн давхцахгүй
   шаардлагаас гарсан дүгнэлт.
5. **Effective date нь бизнес календарийн огноо** бөгөөд өдрийн зааг нь `Asia/Ulaanbaatar` гэж
   саналаа тавьсан (OI-002).
6. **Ирээдүйн `as_of` нь төлөвлөгдсөн хувилбарыг харуулна** (FR-015) — батлагдсан ирээдүйн нөхцөлийг
   урьдчилан зарлах нь disclosure-т хэрэгтэй; priority `Should` учир нь оролт үүнийг тодорхой
   шаардаагүй.
7. **Priority нь оролтын story түвшний MoSCoW-г дагасан**: US-NC02-005 ба US-NC02-006 хоёул `Must`.
   FR-005, FR-010, FR-011, FR-012, FR-014, FR-016, FR-022, FR-023 ба FR-028 нь ноорог бичсэн талын
   `Must` дүгнэлт; FR-015 нь `Should` дүгнэлт.
8. **Actor гурав** — бэлтгэгч, хэрэглэгч сервис ба instance сервис. Instance сервис нь оролтын P8-аас
   тусад нь зарлагдсан учир нь зөвхөн тэр pin хүсдэг.
9. **Spec-ийн бүтцийн мөрүүд англиар хэвээр**: §-ийн гарчиг, EARS keyword, `the service shall`,
   төлөвийн нэр, `*Priority:*`/`*Source:*` ба хүснэгтийн толгой нь checker уншдаг бүтэц. Агуулга
   Монголоор.
