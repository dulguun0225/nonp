# Spec — Каталогийн аудит ба ул мөр

| | |
|---|---|
| **Feature** | `007-catalog-audit-traceability` |
| **Repository** | `product-catalog` |
| **Authored** | `2026-08-19` |
| **Source material** | `raw/spec.md` (NC-02 concept draft: US-NC02-014 · CAP-07 FT-701/702/703 · §1.2) · DOC-0193 · DOC-0247 · EXT-06 · TE-01 · NC-19 |
| **Signer** | spec gate — the domain owner (T1). At T2 the plan signer asserts this too. |
| **Assertion** | *This is the right problem, and this is what "done" means.* |

## 1. Purpose and scope

«Энэ бүтээгдэхүүнийг хэн, хэзээ, ямар үндэслэлээр батлав, тухайн үед нөхцөл нь юу байв» гэсэн
асуултад кодын commit хариулж чаддаггүй. Энэ feature нь каталогийн өөрчлөлт бүрийг өөрчлөгдөшгүй ул
мөр болгож, дурын өнгөрсөн огноогоор бүтээгдэхүүний бүрэн нөхцөлийг сэргээх point-in-time асуулга
гаргаж, батламжийн нотолгоог (хорооны шийдвэр, compliance clearance, exception) аудит ба зохицуулагчид
гарах хэлбэрээр export хийж, DOC-0247-ийн хуваарийн дагуу хадгална. Ул мөр бичигдэж чадахгүй бол
өөрчлөлт өөрөө хийгдэхгүй — энэ бол feature-ийн цөм зан үйл.

**Out of scope:** энэ feature нь бүтээгдэхүүний нөхцөлийг эзэмшихгүй, шийдвэр гаргахгүй, ажил
хэрэгч `as_of` уншилтыг эзэмшихгүй (`003`), gate-ийн нотолгоог өөрөө бүрдүүлэхгүй (`008`), NC-19
Chronicle-ийн хадгалалтыг эзэмшихгүй, зохицуулагчийн тайлангийн агуулгын шаардлагыг зохиохгүй.

| Excluded | Where it lives instead | Boundary rule |
|---|---|---|
| Ажил хэрэгч `as_of` уншилт, хувилбарын diff | `003-effective-dated-versioning` | `as_of` нь «тэр өдөр ямар нөхцөл хүчинтэй байв»-д хариулна; энэ feature «хэн, хэзээ, ямар үндэслэлээр»-д хариулна. |
| Бүтээгдэхүүний нөхцөл, төлөв ба шилжилтийн guard | `001-catalog-record-core` | 001 шилжилт бүрд үйлдэгчийг бүртгэнэ; түүнийг өөрчлөгдөшгүй болгож, сэргээж, export хийх нь энд. |
| Батламжийн шийдвэр гаргах, эрхийн матриц | `002-parameter-change-approval` | 002 шийдвэрийг гаргана; энэ feature түүнийг нотолгоо болгон гаргана. |
| Gate-ийн нотолгоо, exception-ийн мөчлөг | `008-development-stage-evidence` | 008 нотолгоог бүрдүүлнэ; энэ feature export-д хамруулна. |
| Байгууллагын хэмжээний Chronicle хадгалалт | NC-19 | Энэ feature event нийтлэнэ; хадгалалт NC-19-д. |
| Зохицуулагчийн тайлангийн агуулгын шаардлага | EXT-06 · LCD | Энэ feature хэлбэр ба бүрдлийг гаргана; юу шаардагдахыг EXT-06/LCD зарлана. |
| Дүр ба эрхийн бүртгэл | TE-01 | Энэ feature аудит эрхийг шаардана; дүрүүдийг TE-01 зарлана. |

## 2. Definitions

### Actors

*Actors:* Аудитор (Auditor), Зохицуулагч (Regulator), Compliance officer.

### Terms

- **Аудитор** — нотолгоо шалгадаг дотоод эсвэл гадаад тал (`raw/spec.md` P9).
- **Зохицуулагч** — EXT-06-ийн дагуу нотолгоо шаардах эрх бүхий байгууллага.
- **Compliance officer** — LCD-ийн нийцлийн эзэн (P3).
- **Audit бичилт** — каталогийн нэг өөрчлөлтийн өөрчлөгдөшгүй бүртгэл: объектын identity, үйлдэгчийн
  identity, цаг, өмнөх утга, дараах утга, шалтгаан ба зөвшөөрсөн шийдвэрийн лавлагаа.
- **Append-only** — бичилтийг зөвхөн нэмэх боломжтой, өөрчлөх ба устгах боломжгүй хадгалалт.
- **Бүрэн бүтэн байдлын шалгах утга** — audit бичилтийг өмнөх бичилттэй холбож, дараа нь өөрчлөгдсөн
  эсэхийг илрүүлэх боломж гаргах утга.
- **Point-in-time асуулга** — дурын өнгөрсөн огноогоор бүтээгдэхүүний нөхцөл, төлөв ба батламжийн
  лавлагааг сэргээх асуулга.
- **Нотолгооны export** — нэг бүтээгдэхүүний батламжийн нотолгооны эмхэтгэл: хорооны шийдвэрийн код,
  compliance clearance, exception ба тэдгээрийн лавлагаанууд.
- **Нотолгооны бүрдэл** — export-д агуулагдах ёстой элементүүдийн жагсаалт.
- **Retention хуваарь** — DOC-0247-д зарласан хадгалах хугацаа ба хугацаа дууссаны дараах үйлдэл.
- **Аудит эрх** — audit асуулга ба export хийх зөвшөөрөл (TE-01).
- **Бизнес алдаа** — юуг татгалзсаныг тодорхойлсон шалтгаантай татгалзал.

## 3. Functional requirements

### State model

This feature has no externally visible states.

### Requirements — өөрчлөгдөшгүй ул мөр

- **FR-001** WHEN каталогийн өгөгдөл өөрчлөгдөхөд, the service shall үйлдэгчийн identity, цаг, өмнөх утга, дараах утга ба шалтгааныг агуулсан audit бичилт хийх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-1 · DOC-0193
- **FR-002** The service shall audit бичилтийг зөвхөн нэмэх (append-only) хэлбэрээр хадгалах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-1
- **FR-003** IF audit бичилтийг өөрчлөх эсвэл устгах хүсэлт ирвэл, THEN the service shall татгалзаж хүсэлтийг өөрөө audit бичилт болгон хадгалах.
  *Priority:* `Must` · *Source:* DOC-0193
- **FR-004** IF audit бичилт хийгдэж чадахгүй бол, THEN the service shall тухайн өөрчлөлтийг бүхэлд нь татгалзах.
  *Priority:* `Must`
- **FR-005** IF өөрчлөлт хийж байгаа identity тодорхойгүй бол, THEN the service shall өөрчлөлтөөс татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must`
- **FR-006** WHEN audit бичилт хийгдэхэд, the service shall NC-19 Chronicle-д event нийтлэх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-1
- **FR-007** The service shall audit бичилт бүрд өмнөх бичилттэй холбогдох бүрэн бүтэн байдлын шалгах утга агуулах.
  *Priority:* `Should`
- **FR-008** IF бүрэн бүтэн байдлын шалгах утга зөрчигдсөн байвал, THEN the service shall анхааруулга гаргах.
  *Priority:* `Should`
- **FR-009** The service shall бүтээгдэхүүний бичлэг, нөхцөлийн хувилбар, хүртээмжийн дүрмийн олонлог, tenant-ийн offering ба override, бүтээгдэхүүний холбоос ба батламжийн шийдвэр бүрийн өөрчлөлтөд audit бичилт хийх.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-1

### Requirements — point-in-time сэргээлт

- **FR-010** WHEN аудитор бүтээгдэхүүний тодорхой огноогоор бүрэн нөхцөлийг хүсэхэд, the service shall тэр үед хүчинтэй байсан нөхцөл, төлөв ба батламжийн лавлагааг буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-2
- **FR-011** IF хүссэн огноо тухайн бүтээгдэхүүн үүсэхээс өмнө байвал, THEN the service shall өгөгдөл агуулаагүй not-found хариулт буцаах.
  *Priority:* `Must`
- **FR-012** WHEN аудитор бүтээгдэхүүний өөрчлөлтийн түүхийг хүсэхэд, the service shall өөрчлөлт бүрийг цагийн дарааллаар үйлдэгч, шалтгаан ба өмнөх/дараах утгатай хамт буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-1
- **FR-013** The service shall point-in-time хариулт бүрд түүнийг үүсгэсэн audit бичилтүүдийн identifier-ийг агуулах.
  *Priority:* `Should`
- **FR-014** WHEN аудитор бүтээгдэхүүнээр эсвэл огнооны хүрээгээр эсвэл үйлдэгчээр audit асуулга тавихад, the service shall шалгуурт тохирох бичилт бүрийг буцаах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-2

### Requirements — нотолгооны export

- **FR-015** WHEN аудитор эсвэл зохицуулагч бүтээгдэхүүний батламжийн нотолгооны export хүсэхэд, the service shall хорооны шийдвэрийн код, compliance clearance ба exception-ийн бүртгэлийг агуулсан эмхэтгэл гаргах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-3
- **FR-016** IF export хүссэн бүтээгдэхүүнд нотолгооны бүрдэл дутуу бол, THEN the service shall дутуу бүрдэл бүрийг нэрлэсэн export гаргаж дутууг чимээгүй хасахгүй байх.
  *Priority:* `Must`
- **FR-017** The service shall export-ыг машин уншихуйц хэлбэрээр гаргах.
  *Priority:* `Must` · *Source:* `raw/spec.md` US-NC02-014 AC-3
- **FR-018** The service shall export-ыг хүн уншихуйц хэлбэрээр гаргах.
  *Priority:* `Should` · *Source:* EXT-06
- **FR-019** WHEN export гаргагдахад, the service shall хэн, хэзээ, ямар хүрээнд export хийснийг audit бичилт болгон хадгалах.
  *Priority:* `Must` · *Source:* DOC-0193

### Requirements — retention ба хандах эрх

- **FR-020** The service shall audit бичилтийг DOC-0247-ийн retention хуваарийн дагуу хадгалах.
  *Priority:* `Must` · *Source:* DOC-0247 · `raw/spec.md` US-NC02-014 AC-4
- **FR-021** IF retention хугацаа дуусаагүй audit бичилтийг устгах хүсэлт ирвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Must` · *Source:* DOC-0247
- **FR-022** WHEN audit бичилтийн retention хугацаа дуусахад, the service shall хуваарьт заасан үйлдлийг гүйцэтгэж үйлдлийг бүртгэх.
  *Priority:* `Should` · *Source:* DOC-0247
- **FR-023** The service shall audit асуулга ба export-ыг зөвхөн аудит эрх бүхий дүрд зөвшөөрөх.
  *Priority:* `Must` · *Source:* TE-01
- **FR-024** IF аудит эрхгүй identity audit асуулга эсвэл export хүсвэл, THEN the service shall татгалзаж хүсэлтийг audit бичилт болгон хадгалах.
  *Priority:* `Must` · *Source:* TE-01 · DOC-0193

## 4. Non-functional requirements

| ID | Property | Metric | Threshold | Window | Scope | Enforcement |
|---|---|---|---|---|---|---|
| NFR-001 | trail completeness | `audit-write-failure-count` | = 0 | 5m | сервис | `canary` |
| NFR-002 | latency | `point-in-time-query-duration` | p99 ≤ 2 s | 5m | point-in-time асуулга | `canary` |
| NFR-003 | atomicity | named test `audit-failure-blocks-change` | audit бичилт бүтэлгүйтэхэд өөрчлөлт хийгдэхгүй | release тутам 1 удаа | бичих зам | `test` |
| NFR-004 | export completeness | named test `evidence-export-gaps` | дутуу бүрдэл бүр export-д нэрлэгдэнэ | release тутам 1 удаа | export | `test` |
| NFR-005 | tamper detection | named test `audit-chain-tamper` | бичилтийн гажилт илрүүлэгдэж анхааруулга гарна | release тутам 1 удаа | ул мөрийн бүрэн бүтэн байдал | `test` |
| NFR-006 | retention correctness | named test `retention-schedule` | хугацаа дуусаагүй бичилт устгагдахгүй | release тутам 1 удаа | retention | `test` |

Босго бүр нь ноорог бичсэн талын санал (`raw/spec.md` §6-Q5 — тоон SLO байхгүй).

## 5. Success criteria

- **SC-001** Аудитор «хэн, хэзээ, ямар үндэслэлээр батлав, тухайн үед нөхцөл юу байв» гэдгийг инженерийн оролцоогүйгээр асуулгаар хариулна.
- **SC-002** Нэг квартал дахь каталогийн өөрчлөлт бүрд audit бичилт байна (ул мөргүй өөрчлөлт тэг).
- **SC-003** Зохицуулагчид гаргасан нотолгооны export нэмэлт баримт шаардуулахгүйгээр хүлээн авагдана.
- **SC-004** Retention хуваарийн зөрчил дотоод аудитаар илрээгүй.
- **SC-005** Ул мөрийн гажилтын дасгал (drill) явуулахад гажилт илэрч анхааруулга гарна.

## 6. Key entities

- **Audit бичилт** — нэг өөрчлөлтийн өөрчлөгдөшгүй бүртгэл: объектын төрөл ба identity, үйлдэгч, цаг,
  өмнөх/дараах утга, шалтгаан, зөвшөөрсөн шийдвэрийн лавлагаа, бүрэн бүтэн байдлын шалгах утга.
- **Point-in-time хариулт** — сэргээгдсэн нөхцөл, төлөв ба батламжийн лавлагаа; хадгалагдахгүй,
  бичилтүүдээс гарна.
- **Нотолгооны эмхэтгэл (evidence export)** — нэг бүтээгдэхүүний нотолгооны багц ба дутуу бүрдлийн
  жагсаалт, гаргасан цаг ба хүрээ.
- **Retention бүртгэл** — бичилт тус бүрийн retention хуваарь ба хугацаа дууссаны дараах үйлдлийн
  тэмдэглэл.

## 7. Open items

| ID | Item | Blocks | Owner | Due |
|---|---|---|---|---|
| OI-001 | DOC-0247-ийн retention хуваарийг каталогийн объект тус бүрд (бичлэг, хувилбар, дүрэм, override, холбоос, шийдвэр) хэрхэн зураглахыг баримтжаагүй. | FR-020, FR-022, NFR-006 | DOC-0247 owner + CPDO | spec баталгаажихаас өмнө |
| OI-002 | NC-19 Chronicle-д нийтлэх event-ийн contract тохирогдоогүй. | FR-006 | EATPD + NC-19 owner | T2 plan gate-ээс өмнө |
| OI-003 | Зохицуулагч (EXT-06) хүлээн авах export-ийн хэлбэр ба бүрдлийн жагсаалт баримтжаагүй; FR-016 шалгах «бүрдэл» тодорхойгүй. | FR-015, FR-016, FR-018, SC-003 | LCD (compliance) | spec баталгаажихаас өмнө |
| OI-004 | TE-01-д аудит эрхийн дүр зарлагдаагүй. | FR-023, FR-024 | TE-01 owner | T2 plan gate-ээс өмнө |
| OI-005 | Audit бичилтэд агуулагдах үйлдэгчийн identity нь хувийн өгөгдөл тул retention ба хандалтын хязгаарыг тусад нь баримтжуулах шаардлагатай. | FR-001, FR-020 | LCD (compliance) | T2 plan gate-ээс өмнө |
| OI-006 | Энэ feature-ийн хамрах хүрээ `001` … `006`-ийн өгөгдлөөс хамаарна (FR-009); тэдгээрийн бичих зам audit бичилтийг ямар seam-аар хийхийг plan gate дээр тохирох шаардлагатай. | FR-009, NFR-003 | EATPD | T2 plan gate дээр |
| OI-007 | `008`-ийн gate нотолгоо ба exception-ийн бүртгэл export-д агуулагдах ёстой боловч `008` нь `Should` эрэмбэтэй; 008 ship хийгдээгүй бол export-ийн бүрдэл байнга дутуу гарна. | FR-015, FR-016 | CPDO | spec баталгаажихаас өмнө |

## 8. Assumptions

1. **Энэ feature гадна харагдах төлөвгүй.** Audit бичилт нь үүсээд өөрчлөгддөггүй; домэйны эзэн
   ажиглах мөчлөг байхгүй тул §3-д төлөвгүй гэдэг нь зарлагдсан (state-driven загвартай шаардлага нэг ч байхгүй).
2. **Ул мөр бичигдэхгүй бол өөрчлөлт хийгдэхгүй** (FR-004). Оролт үүнийг заагаагүй; ул мөрийг
   «best effort» болговол SC-002 биелэх боломжгүй болно.
3. **Нотолгоо дутуу бол export дутуугаа нэрлэнэ** (FR-016) — дутууг чимээгүй хассан export нь
   бүрэн гэж уншигдах тул илүү хортой.
4. **Point-in-time нь энд, ажил хэрэгч `as_of` нь `003`-д** — хүсэгчийн сонголт.
5. **Бүрэн бүтэн байдлын шалгах утга `Should`** — оролт tamper detection шаардаагүй; append-only
   хадгалалт нь өөрөө өөрчлөгдөөгүйг батлахгүй тул саналаа тавьсан.
6. **Priority нь оролтын story түвшний MoSCoW-г дагасан**: US-NC02-014 нь `Must`. FR-007, FR-008,
   FR-013, FR-018 ба FR-022 нь ноорог бичсэн талын `Should` дүгнэлт; FR-003, FR-004, FR-005, FR-011,
   FR-016, FR-021, FR-024 нь `Must` дүгнэлт.
7. **Actor гурав** — аудитор (P9), зохицуулагч ба compliance officer (P3).
8. **Spec-ийн бүтцийн мөрүүд англиар хэвээр**, тэр дотроо §3-ийн төлөвгүй мэдэгдэл
   («This feature has no externally visible states.») нь checker шалгадаг тодорхой мөр тул
   орчуулагдаагүй. Агуулга Монголоор.
