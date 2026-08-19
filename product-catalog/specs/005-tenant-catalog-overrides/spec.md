# Spec — Tenant-ийн каталог ба override

| | |
|---|---|
| **Feature** | `005-tenant-catalog-overrides` |
| **Repository** | `product-catalog` |
| **Authored** | `2026-08-19` |
| **Source material** | `raw/spec.md` (NC-02 concept draft: US-NC02-013 · CAP-06 FT-601/602/603 · §1.5) · DEC-015 · DEC-016 · `plan/decision-gates.md` G11/G12 · compliance-enablement CE-02 |
| **Signer** | spec gate — the domain owner (T1). At T2 the plan signer asserts this too. |
| **Assertion** | *This is the right problem, and this is what "done" means.* |

## 1. Purpose and scope

SaaS модельд tenant бүр өөрийн бүтээгдэхүүний олонлогтой байх шаардлагатай ч платформын нэг base
каталогаас гажихдаа хяналтгүй болох эрсдэлтэй. Энэ feature нь tenant тус бүрд base каталогийн
дээр **offering** бичлэг гаргана: tenant аль бүтээгдэхүүнийг өөртөө идэвхжүүлснийг, ямар нөхцөлийн
override хийснийг, override нь base-ийн зөвшөөрөгдөх хүрээнд байгаа эсэхийг, override бүрийн
батламжийн ул мөрийг барина. Tenant-ийн өгөгдөл бүрэн тусгаарлагдана: өөр tenant-ийн offering
байгаа эсэх нь ч уншигдахгүй. G11 хаагдаагүй байхад зөвхөн дотоод tenant-д хэрэглэгдэнэ.

**Out of scope:** энэ feature нь base бүтээгдэхүүнийг тодорхойлохгүй, base-ийн нөхцөлийг
өөрчлөхгүй, батламжийн эрхийн матрицыг эзэмшихгүй, tenant-ийн identity/эрхийн системийг
хэрэгжүүлэхгүй, tenant-ийн үнэлгээг (NC-04) удирдахгүй, tenant-ийн харилцагчийн хүртээмжийн дүрмийг
эзэмшихгүй.

| Excluded | Where it lives instead | Boundary rule |
|---|---|---|
| Base бүтээгдэхүүний тодорхойлолт, нөхцөл ба төлөв | `001-catalog-record-core` | Платформын base каталог 001-д; tenant-ийн offering ба override энд. |
| Нөхцөлийн хувилбар ба effective date | `003-effective-dated-versioning` | Offering нь base-ийн хувилбарыг заана; хувилбарын мөчлөг 003-д. |
| Хэн батлах эрхтэй, батламжийн дараалал | `002-parameter-change-approval` | Override нь батламжийн шийдвэрийн бичлэг шаардана; түүнийг 002 гаргана. |
| Харилцагчийн хүртээмжийн дүрэм ба сегментийн шүүлт | `004-product-eligibility` | Дүрэмд tenant-ийн шалгуур байж болно; tenant-ийн offering олонлог энд. |
| Tenant-ийн хүү/шимтгэл | NC-04 | Override нь нөхцөлийн параметрт хамаарна; үнийн утга NC-04-т. |
| Tenant-ийн identity, дүр ба эрх | TE-01 · DEC-015 | Энэ feature хүсэгчийн tenant-ийн хүрээг шаардана; identity-г TE-01 гаргана. |
| Аудитын trail ба нотолгооны export | `007-catalog-audit-traceability` | Override-ийн батламжийн лавлагаа энд бүртгэгдэнэ; сэргээлт ба export 007-д. |

## 2. Definitions

### Actors

*Actors:* Tenant админ (Tenant administrator), Платформын бүтээгдэхүүний эзэн (Platform product owner), Хэрэглэгч сервис (Consumer service).

### Terms

- **Tenant админ** — өөрийн tenant-ийн каталогийг удирддаг хэрэглэгч (`raw/spec.md` P7).
- **Платформын бүтээгдэхүүний эзэн** — base каталогийг эзэмшдэг тал (CPDO).
- **Base бүтээгдэхүүн** — `001-catalog-record-core`-ийн платформын бүтээгдэхүүний бичлэг.
- **Offering (tenant-ийн бүтээгдэхүүн)** — нэг tenant нэг base бүтээгдэхүүнийг өөртөө хэрэглэж
  байгаа бичлэг: tenant-ийн identity, base бүтээгдэхүүний identifier ба хувилбар, override-ууд,
  төлөв ба батламжийн лавлагаа.
- **Override** — offering дээр base-ийн нөхцөлийн параметрийн утгыг tenant-д зориулж өөрчилсөн
  тохируулга.
- **Inheritance (залгамжлал)** — override заагаагүй параметрт base каталогийн утга хүчинтэй байх
  зарчим.
- **Base-ийн зөвшөөрөгдөх хүрээ** — base бүтээгдэхүүн параметр тус бүрд зарласан хүрээ; override нь
  түүний дотор байх ёстой.
- **Base-ийн заавал шаардлага** — base бүтээгдэхүүн заавал гэж зарласан атрибут ба нөхцөл; override
  түүнийг зөрчиж болохгүй.
- **Tenant-ийн тусгаарлалт** — нэг tenant-ийн өгөгдөл өөр tenant-д ямар ч хэлбэрээр (агуулга,
  байгаа эсэх, метадата) уншигдахгүй байх шаардлага (DEC-015).
- **G11** — `plan/decision-gates.md`-ийн tenant isolation freeze gate.
- **Гадаад tenant** — платформыг эзэмшигч байгууллагаас өөр эрх бүхий tenant.
- **Seed олонлог** — шинэ tenant onboard болоход `draft` offering болгон үүсгэхээр тохируулгад
  зарласан base бүтээгдэхүүний олонлог (FT-603).
- **Бизнес алдаа** — юуг татгалзсаныг тодорхойлсон шалтгаантай татгалзал.

## 3. Functional requirements

### State model

*States:* `draft`, `active`, `suspended`, `withdrawn`. *Initial:* `draft`. *Terminal:* `withdrawn`.

| From | Trigger | Guard | To | FR ids |
|---|---|---|---|---|
| `draft` | идэвхжүүлэх | base бүтээгдэхүүн `active` ба override бүр base-ийн хүрээнд ба батламжийн шийдвэрийн бичлэг байна | `active` | FR-008, FR-007, FR-009 |
| `draft` | хаях | — | `withdrawn` | FR-014 |
| `active` | tenant түр зогсоов | зогсоох шийдвэр тэмдэглэгдсэн | `suspended` | FR-011 |
| `active` | base бүтээгдэхүүн `active` бус болов | — | `suspended` | FR-010 |
| `active` | хасах | — | `withdrawn` | FR-013 |
| `suspended` | сэргээх | base бүтээгдэхүүн `active` | `active` | FR-012 |
| `suspended` | хасах | — | `withdrawn` | FR-013 |

Диаграм commit хийгдээгүй: энэ repository-д `statemodel-to-mermaid.mjs` generator байхгүй.

### Requirements — tenant-ийн олонлог

- **FR-001** The service shall tenant тус бүрд идэвхтэй бүтээгдэхүүний олонлогийг offering бичлэгээр хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013
- **FR-002** WHEN tenant админ base бүтээгдэхүүнийг өөрийн каталогт нэмэхэд, the service shall offering-ийг `draft` төлөвт үүсгэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-008** WHEN tenant админ `draft` offering-ийг идэвхжүүлэхэд, the service shall offering-ийг `active` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013
- **FR-009** IF base бүтээгдэхүүн `active` төлөвт байхгүй байхад offering идэвхжүүлэх хүсэлт ирвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-010** WHEN base бүтээгдэхүүн `active` төлөвөөс гарахад, the service shall тухайн base-д хамаарах бүх tenant-ийн `active` offering-ийг `suspended` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` §1.4
- **FR-011** WHEN tenant админ `active` offering-ийг түр зогсооход, the service shall offering-ийг `suspended` төлөвт шилжүүлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013
- **FR-012** WHEN tenant админ `suspended` offering-ийг сэргээхэд, the service shall offering-ийг `active` төлөвт шилжүүлэх.
  *Priority:* `Must`
- **FR-013** WHEN tenant админ offering-ийг каталогоосоо хасахад, the service shall offering-ийг `withdrawn` төлөвт шилжүүлэх.
  *Priority:* `Must`
- **FR-014** WHEN `draft` offering хаягдахад, the service shall offering-ийг `withdrawn` төлөвт шилжүүлэх.
  *Priority:* `Must`

### Requirements — override ба inheritance

- **FR-003** The service shall offering дээр нөхцөлийн параметрийн override хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-004** The service shall override заагаагүй нөхцөлийн параметрт base каталогийн утгыг хэрэглэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-005** IF override нь base-ийн зөвшөөрөгдөх хүрээнээс гарсан утга агуулж байвал, THEN the service shall татгалзаж хүрээ ба өгсөн утгыг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-006** IF override нь base-ийн заавал шаардлагыг зөрчиж байвал, THEN the service shall татгалзаж зөрчсөн шаардлагыг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1
- **FR-007** IF offering батламжийн шийдвэрийн бичлэггүйгээр идэвхжих гэвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-3
- **FR-015** WHEN override бүртгэгдэхэд, the service shall tenant-ийн батламжийн шийдвэрийн лавлагаа, үйлдэгчийн identity ба цагийг бүртгэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-3
- **FR-016** The service shall tenant-ийн каталогийн уншилтын хариултад суурь base бүтээгдэхүүний identifier ба хувилбарыг агуулах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-1

### Requirements — тусгаарлалт

- **FR-017** The service shall хүсэлт бүрийг зөвхөн хүсэгчийн tenant-ийн хүрээнд гүйцэтгэх.
  *Priority:* `Must` · *Source:* DEC-015 · `raw/spec.md` US-NC02-013 AC-2
- **FR-018** IF хүсэлт өөр tenant-ийн offering эсвэл override-ыг заавал, THEN the service shall тухайн бичлэг байгаа эсэхийг мэдэгдэхгүйгээр not-found хариулт буцаах.
  *Priority:* `Must` · *Source:* DEC-015 · `raw/spec.md` US-NC02-013 AC-2
- **FR-019** The service shall нэг tenant-ийн override-ыг өөр tenant-ийн уншилтын хариултаас хасах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-2
- **FR-020** WHEN tenant-ийн offering эсвэл override өөрчлөгдөхөд, the service shall өөрчлөлтийн event-ийг зөвхөн тухайн tenant-ийн хэрэглэгч сервист хүргэх.
  *Priority:* `Must` · *Source:* DEC-015
- **FR-021** IF өөр tenant-ийн өгөгдөлд хандах хүсэлт татгалзагдвал, THEN the service shall хүсэгчийн tenant, зорилтот tenant ба цагийг агуулсан бүртгэл гаргах.
  *Priority:* `Must` · *Source:* compliance-enablement CE-02

### Requirements — G11 ба tenant onboarding

- **FR-022** WHERE G11 gate хаагдсан байхад, the service shall гадаад tenant-д offering идэвхжүүлэхийг зөвшөөрөх.
  *Priority:* `Must` · *Source:* `plan/decision-gates.md` G11 · `raw/spec.md` US-NC02-013 AC-4
- **FR-023** IF G11 gate хаагдаагүй байхад гадаад tenant-д offering идэвхжүүлэх хүсэлт ирвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-013 AC-4
- **FR-024** WHEN шинэ tenant onboard болоход, the service shall тохируулгад зарласан seed олонлогийг тухайн tenant-д `draft` offering болгон үүсгэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` CAP-06 FT-603
- **FR-025** IF seed тохируулга каталогт байхгүй base бүтээгдэхүүн заасан бол, THEN the service shall seed үүсгэхээс татгалзаж байхгүй identifier-ийг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should`

## 4. Non-functional requirements

| ID | Property | Metric | Threshold | Window | Scope | Enforcement |
|---|---|---|---|---|---|---|
| NFR-001 | tenant isolation | named test `tenant-isolation-crossread` | ямар ч endpoint өөр tenant-ийн offering эсвэл override-ыг буцаахгүй | release тутам 1 удаа | бүх endpoint | `test` |
| NFR-002 | isolation observability | `cross-tenant-denied-count` | > 0 бол анхааруулга | 5m | сервис | `canary` |
| NFR-003 | latency | `tenant-catalog-read-duration` | p99 ≤ 100 ms | 5m | tenant каталогийн уншилт | `canary` |
| NFR-004 | availability | `tenant-catalog-success-rate` | ≥ 99.95% | 5m | tenant endpoint-ууд | `canary` |
| NFR-005 | override validity | named test `override-bounds` | base-ийн хүрээнээс гарсан ба заавал шаардлагыг зөрчсөн override татгалзана | release тутам 1 удаа | override бичих | `test` |

Босго бүр нь ноорог бичсэн талын санал (`raw/spec.md` §6-Q5 — тоон SLO байхгүй).

## 5. Success criteria

- **SC-001** Нэг квартал дахь өөр tenant-ийн бүтээгдэхүүн эсвэл нөхцөл харагдсан батлагдсан тохиолдол байхгүй.
- **SC-002** Tenant админ өөрийн бүтээгдэхүүний олонлог ба override-ыг платформын багт хүсэлт тавихгүйгээр удирдана.
- **SC-003** Production дахь override бүр tenant-ийн батламжийн лавлагаатай.
- **SC-004** Шинэ tenant-ийн каталогийг ашиглалтад бэлэн болгох хугацаа нэг ажлын өдрөөс хэтрэхгүй.
- **SC-005** Base-ийн заавал шаардлагыг зөрчсөн override production-д нэг ч байхгүй.

## 6. Key entities

- **Tenant offering** — нэг tenant + нэг base бүтээгдэхүүний хос: tenant identity, base identifier ба
  хувилбар, төлөв, батламжийн лавлагаа. Tenant тус бүрд base бүтээгдэхүүн тутамд хамгийн ихдээ нэг.
- **Condition override** — offering дээрх параметрийн өөрчлөлт: параметрийн нэр, tenant-ийн утга,
  батламжийн лавлагаа, үүсгэсэн цаг. Base-ийн хүрээгээр хязгаарлагдана.
- **Seed configuration** — шинэ tenant-д үүсгэх base бүтээгдэхүүний олонлогийн тохируулга.
- **Tenant scope** — хүсэлт бүрийн гүйцэтгэлийн хүрээ. Тусгаарлалтын шалгалт бүр түүнийг заана.

## 7. Open items

| ID | Item | Blocks | Owner | Due |
|---|---|---|---|---|
| OI-001 | G11 (tenant isolation freeze) хаагдаагүй тул FR-022 нь хэрэгжих боловч ашиглагдахгүй; гадаад tenant-д зөвшөөрөх хугацаа тодорхойгүй. | FR-022, SC-002-ийн гадаад tenant-ийн хэсэг | DEC-015/016 owner + EATPD | G11 gate дээр |
| OI-002 | «Base-ийн заавал шаардлага» ба «зөвшөөрөгдөх хүрээ» гэдгийг base бүтээгдэхүүн дээр хэрхэн зарлахыг `001` тодорхой заагаагүй; FR-005/FR-006 шалгах эх сурвалжгүй. | FR-005, FR-006 | CPDO | spec баталгаажихаас өмнө |
| OI-003 | Tenant-ийн override-ыг батлах эрх нь `002`-ийн эрхийн матрицад хамаарах уу, tenant-ийн өөрийн матрицаар уу — заагаагүй. Мөн батламжийн intake нь tenant-ийн offering ба override-ыг хүлээн авах эсэх шийдэгдээгүй — `002:OI-009`. | FR-007, FR-015 | CSPD (DOA owner) + CPDO | spec баталгаажихаас өмнө |
| OI-004 | Seed олонлогийг хэн эзэмших ба tenant-ийн лицензийн хүрээтэй хэрхэн уялдуулахыг заагаагүй. | FR-024, FR-025 | CPDO + commercial owner | T2 plan gate-ээс өмнө |
| OI-005 | Tenant-ийн event-ийг хүргэхдээ хэрхэн тусгаарлахыг (topic, filter, эрх) заагаагүй; FR-020 нь зорилгыг л зарлана. | FR-020 | EATPD | T2 plan gate дээр |
| OI-006 | «Гадаад tenant» ба «дотоод tenant» гэдгийн тодорхойлолт ба одоогийн дотоод tenant-ийн жагсаалт баримтжаагүй. | FR-022, FR-023 | DEC-015/016 owner | spec баталгаажихаас өмнө |
| OI-007 | Tenant-ийн offering нь base-ийн аль хувилбарыг дагахыг (хамгийн сүүлийн `effective` эсвэл бэхлэгдсэн хувилбар) заагаагүй. | FR-016, `003:FR-017` | CPDO + EATPD | spec баталгаажихаас өмнө |

## 8. Assumptions

1. **Tenant-ийн offering нь энэ feature-ийн state model.** Оролт tenant-ийн бүтээгдэхүүнд төлөв
   зарлаагүй ч tenant өөрөө идэвхжүүлэх/зогсоох боломжтой байх шаардлага (US-NC02-013) нь
   гадна харагдах бие даасан мөчлөгийг үүсгэдэг.
2. **Base зогсох нь tenant-ийн offering-ийг зогсооно** (FR-010) — платформ бүтээгдэхүүнээ зогсоосон
   үед tenant түүнийг үргэлжлүүлэн борлуулах нь base-ийн шийдвэрийг тойрох зам болно.
3. **Тусгаарлалт нь not-found буцаана, «хориотой» биш** (FR-018) — «хориотой» хариулт нь өөр
   tenant-д тухайн бичлэг байгаа гэдгийг мэдэгдэж байгаа хэлбэр юм.
4. **Seed нь `Should`** — FT-603 нь оролтод story-гүй, зөвхөн чадавхын жагсаалтад дурдагдсан.
5. **G11-ийг WHERE хэлбэрээр зарласан** — оролтын AC-4 нь G11 хаагдаагүй бол зөвхөн дотоод tenant-д
   хэрэглэгдэнэ гэсэн нөхцөлт чадамж тул EARS-ийн optional feature загвар нь энд тохирно.
6. **Priority нь оролтын story түвшний MoSCoW-г дагасан**: US-NC02-013 нь `Must`. FR-012, FR-013,
   FR-014, FR-018, FR-021 нь ноорог бичсэн талын `Must` дүгнэлт; FR-024, FR-025 нь `Should` дүгнэлт.
7. **Actor гурав** — tenant админ (P7), платформын бүтээгдэхүүний эзэн ба хэрэглэгч сервис (P8).
8. **Spec-ийн бүтцийн мөрүүд англиар хэвээр**: §-ийн гарчиг, EARS keyword, `the service shall`,
   төлөвийн нэр, `*Priority:*`/`*Source:*` ба хүснэгтийн толгой нь checker уншдаг бүтэц. Агуулга
   Монголоор.
