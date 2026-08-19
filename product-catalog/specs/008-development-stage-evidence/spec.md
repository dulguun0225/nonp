# Spec — Хөгжүүлэлтийн шат ба gate-ийн нотолгоо

| | |
|---|---|
| **Feature** | `008-development-stage-evidence` |
| **Repository** | `product-catalog` |
| **Authored** | `2026-08-19` |
| **Source material** | `raw/spec.md` (NC-02 concept draft: US-NC02-007 · §1.4 · §6-Q1 · §6-Q2) · TBD-149 §8.1, §9.1, §9.2 · TBD-152 §5.2, §5.3 · TBD-192 §3.1, §3.2 · TBD-197 §3.3 |
| **Signer** | spec gate — the domain owner (T1). At T2 the plan signer asserts this too. |
| **Assertion** | *This is the right problem, and this is what "done" means.* |

## 1. Purpose and scope

Бүтээгдэхүүн launch болохын тулд байгууллага PG-0…PG-5 gate-үүдийг хаах ёстой ч тэр нотолгоо
өнөөдөр committee pack, имэйл ба Kanban-д тархсан байдаг тул «PG-3-гүй launch» гэсэн зөрчил
илэрхий болдоггүй. Энэ feature нь бүтээгдэхүүний бичлэг бүрд **gate-ийн бүртгэл** нэмнэ: аль gate
хаагдсан, ямар нотолгооны лавлагаатай, LCD-ийн compliance clearance байгаа эсэх, TBD-197-ийн
exception-аар алгассан бол ямар identifier, ямар хугацаа ба ямар compensating control-тай гэдгийг
барина. Хугацаа дуусахад анхааруулга гарна; gate хаагдаагүй байж `active` болсон бүтээгдэхүүн бүр
зөрчлийн тайланд гарна.

**Out of scope:** энэ feature нь бүтээгдэхүүн хөгжүүлэх процессыг удирдахгүй (Portfolio Kanban,
DOC-0176), gate-ийн нотолгоог өөрөө үүсгэхгүй (лавлагааг л барина), exception-ийг олгохгүй, каталогийн
бичлэгийн `draft`…`sunset` мөчлөгийг эзэмшихгүй, батламжийн шийдвэр гаргахгүй.

| Excluded | Where it lives instead | Boundary rule |
|---|---|---|
| Бүтээгдэхүүн хөгжүүлэх процессын удирдлага, PI planning, Kanban | Portfolio Kanban · DOC-0176 | Энэ feature шатны **тэмдэглэгээ ба нотолгоог** барина; процессыг өөрийг нь удирдахгүй. |
| Каталогийн бичлэгийн `draft` … `sunset` төлөв | `001-catalog-record-core` | Энэ бол `raw/spec.md` §1.4-ийн хоёр өөр мөчлөг: A (энд) ба B (001). |
| Батламжийн шийдвэр, эрхийн матриц, хорооны шийдвэрийн код | `002-parameter-change-approval` | Go/No-Go шийдвэрийн **лавлагааг** энд барина; шийдвэрийг 002 гаргана. |
| Exception-ийг хэлэлцэх ба олгох | TBD-197 процесс · LCD | Энэ feature exception-ийн бүртгэлийг шаардана; олгох эрх нь TBD-197-д. |
| Нотолгооны баримтын хадгалалт (pack, тайлан, тест тайлан) | баримтын систем · NC-19 | Энэ feature лавлагаа ба шийдэгдэх эсэхийг барина; агуулгыг хадгалахгүй. |
| Аудитын trail ба нотолгооны export | `007-catalog-audit-traceability` | Gate-ийн бүртгэл энд; export-д хамруулах нь 007-д. |

## 2. Definitions

### Actors

*Actors:* Compliance officer, Эрсдэлийн офицер (Risk officer), Бэлтгэгч (Preparer).

### Terms

- **Compliance officer** — LCD-ийн нийцлийн эзэн, PG-3-ийн clearance-ийг гаргадаг тал
  (`raw/spec.md` P3).
- **Эрсдэлийн офицер** — RMD-ийн эрсдэлийн gate-ийн эзэн (P4).
- **Бэлтгэгч** — gate-ийн нотолгоог бүртгэдэг product manager эсвэл analyst (P1, P2).
- **Gate** — байгууллагын бүтээгдэхүүн хөгжүүлэх процессын шалгах цэг. Энэ spec-д `PG-0` … `PG-5`
  угтвартай нэрлэгдэнэ (`raw/spec.md` §1.4, §6-Q1).
- **Gate-ийн бүртгэл** — бүтээгдэхүүний бичлэгт хамаарах бөгөөд аль gate хаагдсан, ямар нотолгоотой,
  хэн, хэзээ хаасныг барих бичлэг.
- **Нотолгооны лавлагаа** — gate хаагдсаныг батлах баримтын identifier эсвэл линк. Заасан баримт
  байгаа бол лавлагаа **шийдэгдэнэ**.
- **Compliance clearance** — PG-3 gate-ийн LCD-ийн зөвшөөрлийн нотолгоо (TBD-152 §5.2).
- **Go/No-Go шийдвэрийн лавлагаа** — PG-4-ийн release readiness-ийн шийдвэрийн код (`DEC-YYYY-XXX`).
- **Exception** — TBD-197-ийн дагуу gate-ийг хаалгүй дараагийн шат руу шилжихийг зөвшөөрсөн
  бүртгэл: identifier, дуусах огноо, compensating control ба түүний эзэн.
- **Compensating control** — exception хүчинтэй байх хугацаанд эрсдэлийг нөхөх хяналтын арга.
- **Зөрчил** — gate хаагдаагүй эсвэл exception дууссан байхад бүтээгдэхүүн дараагийн шатанд эсвэл
  `active` төлөвт байгаа тохиолдол.
- **Бизнес алдаа** — юуг татгалзсаныг тодорхойлсон шалтгаантай татгалзал.

## 3. Functional requirements

### State model

*States:* `pg0`, `pg1`, `pg2`, `pg3`, `pg4`, `pg5`. *Initial:* `pg0`. *Terminal:* `pg5`.

Зарлагдсан төлөв нь **gate-ийн бүртгэлийн** төлөв — `raw/spec.md` §1.4-ийн A мөчлөг. TBD-149 ба
TBD-192-ийн зургаан шат хоёул эдгээр gate дээр зураглагдана (FR-022, §8-1).

| From | Trigger | Guard | To | FR ids |
|---|---|---|---|---|
| `pg0` | gate хаагдав | intake нотолгооны лавлагаа шийдэгдэнэ | `pg1` | FR-005, FR-003 |
| `pg1` | gate хаагдав | discovery нотолгооны лавлагаа шийдэгдэнэ | `pg2` | FR-006, FR-003 |
| `pg2` | gate хаагдав | design ба architecture нотолгооны лавлагаа шийдэгдэнэ | `pg3` | FR-007, FR-003 |
| `pg2` | exception олгогдов | exception-ийн identifier, дуусах огноо, compensating control ба түүний эзэн бүртгэгдсэн | `pg3` | FR-011, FR-012 |
| `pg3` | gate хаагдав | compliance clearance-ийн лавлагаа шийдэгдэнэ | `pg4` | FR-008, FR-003 |
| `pg3` | exception олгогдов | exception-ийн identifier, дуусах огноо, compensating control ба түүний эзэн бүртгэгдсэн | `pg4` | FR-011, FR-012 |
| `pg4` | gate хаагдав | release readiness нотолгоо ба Go/No-Go шийдвэрийн лавлагаа шийдэгдэнэ | `pg5` | FR-009, FR-003 |

Диаграм commit хийгдээгүй: энэ repository-д `statemodel-to-mermaid.mjs` generator байхгүй.

### Requirements — gate-ийн бүртгэл

- **FR-001** The service shall бүтээгдэхүүний бичлэг бүрд gate-ийн бүртгэл хадгалах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-007 AC-1
- **FR-002** The service shall хаагдсан gate тус бүрд нотолгооны лавлагаа, хаасан identity ба цагийг хадгалах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-007 AC-1 · TBD-149 §9.2
- **FR-003** IF gate-ийг нотолгооны лавлагаагүйгээр хаах хүсэлт ирвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Should` · *Source:* TBD-149 §9.2
- **FR-004** IF нотолгооны лавлагаа шийдэгдэхгүй бол, THEN the service shall gate хаахаас татгалзаж шийдэгдээгүй лавлагааг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should`
- **FR-018** The service shall gate-ийн бүртгэлийг бүтээгдэхүүний бичлэгийн төлөвөөс тусад нь хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` §1.4
- **FR-017** The service shall gate-ийн нэрийг `PG-0` … `PG-5` угтвартай хэлбэрээр зарлах.
  *Priority:* `Should` · *Source:* `raw/spec.md` §6-Q1
- **FR-022** The service shall TBD-149 ба TBD-192-ийн шатуудыг PG gate-ийн нэг олонлогт зураглаж бүртгэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` §1.4 · §6-Q2
- **FR-023** WHEN gate-ийн бүртгэл өөрчлөгдөхөд, the service shall үйлдэгчийн identity, цаг ба шалтгааныг бүртгэх.
  *Priority:* `Should` · *Source:* TBD-149 §9.2

### Requirements — шатны шилжилт

- **FR-005** WHEN `pg0` дээр байгаа бүтээгдэхүүний intake gate хаагдахад, the service shall бүртгэлийг `pg1` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` §1.4
- **FR-006** WHEN `pg1` дээр байгаа бүтээгдэхүүний discovery gate хаагдахад, the service shall бүртгэлийг `pg2` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` §1.4
- **FR-007** WHEN `pg2` дээр байгаа бүтээгдэхүүний design ба architecture gate хаагдахад, the service shall бүртгэлийг `pg3` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` §1.4
- **FR-008** WHEN `pg3` дээр байгаа бүтээгдэхүүний compliance gate хаагдахад, the service shall бүртгэлийг `pg4` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* TBD-152 §5.2 · `raw/spec.md` §1.4
- **FR-009** WHEN `pg4` дээр байгаа бүтээгдэхүүний release readiness gate хаагдахад, the service shall бүртгэлийг `pg5` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* TBD-149 §9.1 · `raw/spec.md` §1.4
- **FR-010** IF gate-ийг дарааллын дагуу биш хаах хүсэлт ирвэл, THEN the service shall татгалзаж алгасагдсан gate-ийг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should` · *Source:* TBD-149 §9.2

### Requirements — exception

- **FR-011** WHEN gate дээр TBD-197-ийн exception олгогдохад, the service shall бүртгэлийг дараагийн gate-ийн төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* TBD-197 §3.3 · `raw/spec.md` US-NC02-007 AC-3
- **FR-012** IF exception нь identifier эсвэл дуусах огноо эсвэл compensating control эсвэл түүний эзэнгүйгээр бүртгэгдэж байвал, THEN the service shall татгалзаж дутуу талбарыг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should` · *Source:* TBD-197 §3.3 · `raw/spec.md` US-NC02-007 AC-3
- **FR-013** The service shall exception-ийн identifier, дуусах огноо ба compensating control-ыг бүтээгдэхүүний уншилтын хариултад харуулах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-007 AC-3
- **FR-014** WHEN exception-ийн дуусах огноо дөхөхөд, the service shall exception, түүний эзэн ба хаагдаагүй gate-ийг нэрлэсэн анхааруулга гаргах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-007 AC-3
- **FR-015** IF exception-ийн дуусах огноо өнгөрсөн боловч харгалзах gate хаагдаагүй хэвээр байвал, THEN the service shall зөрчил бүртгэж анхааруулга гаргах.
  *Priority:* `Should` · *Source:* TBD-197 §3.3

### Requirements — clearance ба зөрчлийн тайлан

- **FR-016** The service shall бүтээгдэхүүн тус бүрд compliance clearance бүртгэгдсэн эсэхийг хэрэглэгч сервист зарлах.
  *Priority:* `Should` · *Source:* TBD-152 §5.2 · `raw/spec.md` US-NC02-007 AC-2
- **FR-019** IF бүтээгдэхүүний compliance gate хаагдаагүй бол, THEN the service shall тухайн бүтээгдэхүүнийг батламжид бэлэн бус гэж тайлагнах.
  *Priority:* `Should` · *Source:* TBD-152 §5.3 · `raw/spec.md` US-NC02-007 AC-2
- **FR-020** WHEN compliance officer эсвэл эрсдэлийн офицер зөрчлийн тайлан хүсэхэд, the service shall gate хаагдаагүй эсвэл exception дууссан байхад `active` болсон бүтээгдэхүүн бүрийг нэрлэсэн тайлан буцаах.
  *Priority:* `Should` · *Source:* `raw/spec.md` §1.4 · TBD-149 §9.2
- **FR-021** IF бүтээгдэхүүн `active` төлөвт байгаа боловч release readiness gate хаагдаагүй бол, THEN the service shall зөрчил бүртгэж анхааруулга гаргах.
  *Priority:* `Should` · *Source:* TBD-152 §5.3
- **FR-024** WHEN gate-ийн төлөв өөрчлөгдөхөд, the service shall gate-ийн өөрчлөлтийн event нийтлэх.
  *Priority:* `Could`

## 4. Non-functional requirements

| ID | Property | Metric | Threshold | Window | Scope | Enforcement |
|---|---|---|---|---|---|---|
| NFR-001 | evidence integrity | named test `gate-evidence-required` | нотолгооны лавлагаагүй ба шийдэгдэхгүй лавлагаатай gate хаагдахгүй | release тутам 1 удаа | gate хаах | `test` |
| NFR-002 | exception completeness | named test `exception-fields-required` | дутуу талбартай exception бүртгэгдэхгүй | release тутам 1 удаа | exception бүртгэх | `test` |
| NFR-003 | alert timeliness | `exception-expiry-alert-delay` | дуусах огнооноос ≤ 24 h өмнө анхааруулга | 24h | сервис | `canary` |
| NFR-004 | violation visibility | `unreported-gate-violation-count` | = 0 | 24h | сервис | `canary` |
| NFR-005 | latency | `gate-status-read-duration` | p99 ≤ 100 ms | 5m | gate-ийн уншилт | `canary` |

Босго бүр нь ноорог бичсэн талын санал (`raw/spec.md` §6-Q5 — тоон SLO байхгүй).

## 5. Success criteria

- **SC-001** Compliance clearance-гүйгээр `active` болсон бүтээгдэхүүн нэг ч байхгүй.
- **SC-002** Хугацаа дууссан exception-тэй бүтээгдэхүүн бүр нэг ажлын өдрийн дотор зөрчлийн тайланд гарсан.
- **SC-003** Compliance officer «аль бүтээгдэхүүн ямар gate дээр байна» гэдгийг каталогоос харна.
- **SC-004** Аудитор launch-ийн gate нотолгоог committee pack хайхгүйгээр каталогоос авна.
- **SC-005** Gate-ийн нэршлийн зөрүүгээс (`PG-*` ба платформын `G-*`) үүдсэн андуурал баримтжуулагдаагүй.

## 6. Key entities

- **Gate record (gate-ийн бүртгэл)** — бүтээгдэхүүн тус бүрд нэг: одоогийн gate-ийн төлөв, хаагдсан
  gate-үүд ба тэдгээрийн нотолгооны лавлагаа, хаасан identity ба цаг.
- **Gate evidence reference** — нэг gate-ийн нотолгооны identifier эсвэл линк ба шийдэгдэх эсэх.
- **Exception** — TBD-197-ийн бүртгэл: identifier, хамаарах gate, дуусах огноо, compensating control
  ба түүний эзэн.
- **Violation record (зөрчлийн бүртгэл)** — gate хаагдаагүй эсвэл exception дууссан байхад
  бүтээгдэхүүн шатанд ахисан эсвэл `active` болсон тохиолдол: бүтээгдэхүүн, gate, илэрсэн цаг.
- **Stage mapping** — TBD-149 ба TBD-192-ийн шатыг PG gate-т холбосон тохируулга.

## 7. Open items

| ID | Item | Blocks | Owner | Due |
|---|---|---|---|---|
| OI-001 | `raw/spec.md` §6-Q1: бүтээгдэхүүний gate G0–G5 ба платформын G0–G12 нэршил мөргөлдөж байна; `PG-*` угтварыг enterprise түвшинд батлаагүй. | FR-017, SC-005 | CPDO + EATPD | spec баталгаажихаас өмнө |
| OI-002 | `raw/spec.md` §6-Q2: TBD-149 (DPMID, 6 шат) ба TBD-192 (CPPDD, 6 шат)-ийн шатыг PG gate-т зураглах хүснэгт батлагдаагүй; FR-022 зураглал байхыг шаардана, агуулгыг нь эзэмшихгүй. | FR-022 | CPDO + CBO | spec баталгаажихаас өмнө |
| OI-003 | `001` нь батлах шилжилтийн guard-д compliance clearance-ийг шаардаагүй (`001:FR-014`-ийн guard-ууд), гэтэл US-NC02-007 AC-2 нь clearance-гүйгээр `approved` болохгүй гэж шаардаж байна. `001`-д guard нэмэх эсэхийг шийдэх; primary нь `001:OI-010`. | `001:FR-014`, FR-019, SC-001 | CPDO + LCD | spec баталгаажихаас өмнө |
| OI-004 | Gate-ийн нотолгооны баримтууд ямар системд хадгалагдах ба лавлагаа хэрхэн «шийдэгдэх»-ийг заагаагүй. | FR-004, NFR-001 | EATPD + CPDO | T2 plan gate-ээс өмнө |
| OI-005 | TBD-197-ийн exception-ийг хэн олгох, ямар шатанд олгож болохыг энэ feature-т биелүүлэх дүрэм байхгүй; FR-011 нь олгогдсоныг л хүлээн авна. | FR-011 | LCD (compliance) | T2 plan gate-ээс өмнө |
| OI-006 | Зөрчлийн тайланг хэн, ямар давтамжтай хүлээн авах ба зөрчил илэрсэн үед ямар үйлдэл шаардагдахыг заагаагүй. | FR-020, FR-021, NFR-004 | LCD + RMD | T2 plan gate-ээс өмнө |
| OI-007 | Gate-ийн өөрчлөлтийн event платформын event catalog (58_EC)-т бүртгэгдээгүй. | FR-024 | EATPD (event catalog owner) | T2 plan gate-ээс өмнө |

## 8. Assumptions

1. **Gate-ийн хаалт нь зарлагдсан төлөвийн үг** — хүсэгчийн сонголт. TBD-149 ба TBD-192-ийн хоёр
   өөр зургаан шатыг тус тусын vocabulary болгосон бол хоёр бие даасан мөчлөг болж, энэ нь хоёр
   feature болох байсан; PG gate-ийн нэг олонлог нь §1.4-ийн gate баганатай тохирч, нэг state model
   хэвээр байлгана.
2. **Энэ бол `raw/spec.md` §1.4-ийн A мөчлөг**, `001`-ийн B мөчлөгөөс тусдаа (FR-018). Хоёуланг нэг
   график болгох боломжгүй нь энэ feature-ийг `001`-ээс салгасан гол шалгуур.
3. **Exception нь дараагийн gate руу шилжихийг зөвшөөрнө, gate-ийг хаахгүй** (FR-011, FR-015) —
   TBD-197-ийн «compensating control-тай, хугацаатай» логикоос гарсан дүгнэлт.
4. **Compliance clearance-ийг энэ feature зарлана, `001` шалгах эсэх нь шийдэгдээгүй** (OI-003).
   `001` аль хэдийн ноорогдсон бөгөөд түүний guard-ыг өөрчлөх нь домэйн эзний шийдвэр.
5. **Priority нь оролтын story түвшний MoSCoW-г дагасан**: US-NC02-007 нь `Should` тул бараг бүх
   шаардлага `Should`. FR-018 нь `Must` дүгнэлт — хоёр мөчлөгийг хольсон бол оролтын §1.4-ийн
   «хамгийн их андуурагдах зүйл» дахин үүснэ. FR-024 нь `Could` дүгнэлт.
6. **Actor гурав** — compliance officer (P3), эрсдэлийн офицер (P4) ба бэлтгэгч (P1/P2).
7. **Spec-ийн бүтцийн мөрүүд англиар хэвээр**: §-ийн гарчиг, EARS keyword, `the service shall`,
   төлөвийн нэр, `*Priority:*`/`*Source:*` ба хүснэгтийн толгой нь checker уншдаг бүтэц. Агуулга
   Монголоор.
