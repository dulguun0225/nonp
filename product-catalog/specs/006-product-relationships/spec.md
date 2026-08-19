# Spec — Бүтээгдэхүүний холбоос ба багц

| | |
|---|---|
| **Feature** | `006-product-relationships` |
| **Repository** | `product-catalog` |
| **Authored** | `2026-08-19` |
| **Source material** | `raw/spec.md` (NC-02 concept draft: US-NC02-010 · US-NC02-011 · CAP-04 FT-401/402/403 · §1.5) · DOC-0287 · 58_EC |
| **Signer** | spec gate — the domain owner (T1). At T2 the plan signer asserts this too. |
| **Assertion** | *This is the right problem, and this is what "done" means.* |

## 1. Purpose and scope

«Зээл + credit-life даатгал» шиг заавал хамт байх нөхцөл өнөөдөр систем дээр биелдэггүй, харин
процессын зааварт л байдаг. Энэ feature нь бүтээгдэхүүн хоорондын холбоосыг каталогийн бичлэг
болгоно: холбоосын төрлүүд (`bundle_component`, `prerequisite`, `cross_sell`, `upgrade`,
`downgrade`, `substitute`), заавал компонентыг read API-д илэрхий зарлах, циклт холбоосыг блоклох,
компонентын төлөв өөрчлөгдөхөд багцын төлөвийг дүрмээр тодорхойлох, мөн cross-sell боломжийг trigger
event-тэй хамт статик хэлбэрээр зарлах. NC-02 нь боломжийг зарлана — хэнд, хэзээ санал болгохыг
зарлахгүй.

**Out of scope:** энэ feature нь харилцагчид хэзээ юу санал болгохыг шийдэхгүй, багцын үнэ ба хямдралыг
эзэмшихгүй, instance үүсгэх үед заавал компонентыг албадах хэрэгжүүлэлтийг гүйцэтгэхгүй (зарлана,
NC-06/NC-07 хэрэгжүүлнэ), даатгалын бүтээгдэхүүний өөрийн нөхцөлийг эзэмшихгүй.

| Excluded | Where it lives instead | Boundary rule |
|---|---|---|
| Хэнд, хэзээ санал болгох, эрэмбэ ба journey | NA-05 · CS-03/04 | Энэ feature статик боломж ба trigger-ийн бүртгэлийг буцаана; сонголт нь NA-05/CS-04-д. |
| Багцын үнэ, хямдрал, cross-subsidy | NC-04 | Холбоос нь бүтэц; түүнээс гарах үнийн эффект NC-04-т. |
| Instance үүсэх үед заавал компонентыг албадах | NC-06 / NC-07 / NC-09 | Энэ feature шаардлагыг contract дээр зарлана; данс/зээл үүсгэхэд шалгахыг instance сервис хэрэгжүүлнэ. |
| Компонент бүтээгдэхүүний өөрийн тодорхойлолт ба төлөв | `001-catalog-record-core` · IN-04 | Холбоос нь заасан бүтээгдэхүүн байгааг шаардана; түүний нөхцөл 001/даатгалын сервист. |
| Хэн батлах эрхтэй | `002-parameter-change-approval` | Холбоосын өөрчлөлт нь батламжийн шийдвэрийн бичлэг шаардана; түүнийг 002 гаргана. |
| Харилцагчийн хүртээмж | `004-product-eligibility` | Багц харагдах эсэх нь хүртээмжид; багцын бүтэц энд. |
| Аудитын trail ба export | `007-catalog-audit-traceability` | Холбоосын өөрчлөлтийн сэргээлт ба export 007-д. |

## 2. Definitions

### Actors

*Actors:* Бэлтгэгч (Preparer), Хэрэглэгч сервис (Consumer service).

### Terms

- **Бэлтгэгч** — холбоос ба багцыг зарладаг хүн: Product Manager (`raw/spec.md` P1).
- **Хэрэглэгч сервис** — каталогийг уншдаг суваг эсвэл сервис (P8), CS-03/CS-04 болон NA-05 оруулан.
- **Холбоос (relationship)** — хоёр бүтээгдэхүүнийг чиглэлтэйгээр холбосон бичлэг: эх бүтээгдэхүүн,
  зорилтот бүтээгдэхүүн, төрөл ба төрлөөс хамаарах нэмэлт талбарууд.
- **Холбоосын төрөл** — `bundle_component`, `prerequisite`, `cross_sell`, `upgrade`, `downgrade`,
  `substitute` гэсэн зарлагдсан олонлог.
- **Багц (bundle)** — нэг үндсэн бүтээгдэхүүн ба түүний `bundle_component` холбоосуудын нэгдэл.
- **Заавал компонент** — `bundle_component` холбоос дээр «заавал» гэж тэмдэглэгдсэн бүтээгдэхүүн;
  түүнгүйгээр багцыг хэрэглэх боломжгүй.
- **Сонголтоор компонент** — `bundle_component` холбоос дээр «сонголтоор» гэж тэмдэглэгдсэн
  бүтээгдэхүүн.
- **Компонентын төлөвийн дүрэм** — заавал компонент `active` төлөвөөс гарахад багцын төлөвийг юу
  болгохыг зарласан дүрэм.
- **Циклт холбоос** — А → B → … → А хэлбэрээр өөр дээрээ бууж ирдэг холбоосын хэлхээ.
- **Cross-sell бичлэг** — эх бүтээгдэхүүн, санал болгох бүтээгдэхүүн, trigger event-ийн identifier,
  суваг ба priority агуулсан `cross_sell` холбоос.
- **Trigger event** — платформын event catalog (58_EC)-т бүртгэгдсэн event-ийн identifier.
- **Статик боломж** — харилцагчийн контекстээс хамаарахгүй, каталогт зарлагдсан холбоосын мэдээлэл.
- **Бизнес алдаа** — юуг татгалзсаныг тодорхойлсон шалтгаантай татгалзал.

## 3. Functional requirements

### State model

*States:* `draft`, `available`, `suspended`, `withdrawn`. *Initial:* `draft`.
*Terminal:* `withdrawn`.

Зарлагдсан төлөв нь **багцын** төлөв. Бие даасан холбоосын бичлэг нь өөрийн гадна харагдах мөчлөг
агуулахгүй — багц эсвэл бүтээгдэхүүнтэй хамт үүсч, хамт хасагдана (§8-2).

| From | Trigger | Guard | To | FR ids |
|---|---|---|---|---|
| `draft` | нийтлэх | заавал компонент бүр `active` ба циклт холбоос байхгүй ба батламжийн шийдвэрийн бичлэг байна | `available` | FR-009, FR-010, FR-004 |
| `draft` | хаях | — | `withdrawn` | FR-015 |
| `available` | заавал компонент `active`-ээс гарав | компонентын төлөвийн дүрэм зарлагдаагүй | `suspended` | FR-011 |
| `available` | хасах | — | `withdrawn` | FR-014 |
| `suspended` | заавал компонент бүр `active` болов | — | `available` | FR-013 |
| `suspended` | хасах | — | `withdrawn` | FR-014 |

Диаграм commit хийгдээгүй: энэ repository-д `statemodel-to-mermaid.mjs` generator байхгүй.

### Requirements — холбоосын модель

- **FR-001** The service shall холбоосын төрлийг `bundle_component`, `prerequisite`, `cross_sell`, `upgrade`, `downgrade` ба `substitute` гэсэн зарлагдсан олонлогоор хязгаарлах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-1
- **FR-002** The service shall `bundle_component` холбоос бүрд заавал эсвэл сонголтоор гэдгийг агуулах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-1
- **FR-003** The service shall багцын уншилтын хариултад компонент бүрийн identifier, заавал эсэх ба төлөвийг агуулах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-2
- **FR-004** IF шинэ холбоос циклт холбоос үүсгэх бол, THEN the service shall холбоосыг бичихээс татгалзаж циклийн замыг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-4
- **FR-005** IF холбоос каталогт байхгүй бүтээгдэхүүнийг заавал, THEN the service shall татгалзаж байхгүй identifier-ийг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Should`
- **FR-006** IF холбоос бүтээгдэхүүнийг өөртэй нь холбовол, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Should`
- **FR-007** IF ижил эх ба ижил зорилтот ба ижил төрлийн холбоос аль хэдийн байвал, THEN the service shall давхардсан холбоос бичихээс татгалзах.
  *Priority:* `Should`
- **FR-008** IF шинэ холбоос `sunset` төлөвт байгаа бүтээгдэхүүнийг заавал, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Should`
- **FR-016** IF багцын заавал компонент өөрөө багц бол, THEN the service shall холбоосыг бичихээс татгалзах.
  *Priority:* `Should`
- **FR-017** The service shall `upgrade` ба `downgrade` холбоост зорилтот бүтээгдэхүүний identifier ба чиглэлийг агуулах.
  *Priority:* `Could` · *Source:* `raw/spec.md` US-NC02-010 AC-1
- **FR-018** The service shall `prerequisite` холбоосыг багцын уншилтын хариултад зарлах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-1

### Requirements — багцын төлөв

- **FR-009** WHEN бэлтгэгч `draft` төлөвт байгаа багцыг нийтлэхэд, the service shall багцыг `available` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010
- **FR-010** IF заавал компонент `active` төлөвт байхгүй байхад багц нийтлэх хүсэлт ирвэл, THEN the service shall татгалзаж бизнес алдаа буцаах.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-2
- **FR-011** WHEN заавал компонент `active` төлөвөөс гарахад, the service shall багцыг `suspended` төлөвт шилжүүлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-3
- **FR-012** WHERE багцад компонентын төлөвийн дүрэм зарлагдсан байхад, the service shall заавал компонентын төлөв өөрчлөгдөхөд багцын төлөвийг тэр дүрмийн дагуу тодорхойлох.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-010 AC-3
- **FR-013** WHEN багцын заавал компонент бүр `active` төлөвт эргэн орохад, the service shall багцыг `available` төлөвт шилжүүлэх.
  *Priority:* `Should`
- **FR-014** WHEN бэлтгэгч багцыг хасахад, the service shall багцыг `withdrawn` төлөвт шилжүүлэх.
  *Priority:* `Should`
- **FR-015** WHEN `draft` төлөвт байгаа багц хаягдахад, the service shall багцыг `withdrawn` төлөвт шилжүүлэх.
  *Priority:* `Should`
- **FR-019** WHEN багцын төлөв өөрчлөгдөхөд, the service shall `product.lifecycle.changed` event-ийг багцын identity-тэй нийтлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-003 AC-3
- **FR-020** WHEN холбоос үүсэх эсвэл хасагдахад, the service shall `product.changed` event-ийг эх бүтээгдэхүүний identity-тэй нийтлэх.
  *Priority:* `Should` · *Source:* `raw/spec.md` US-NC02-012 AC-2

### Requirements — cross-sell

- **FR-021** The service shall cross-sell бичлэг бүрд эх бүтээгдэхүүн, санал болгох бүтээгдэхүүн, trigger event-ийн identifier, суваг ба priority хадгалах.
  *Priority:* `Could` · *Source:* `raw/spec.md` US-NC02-011 AC-1
- **FR-022** IF cross-sell бичлэгийн trigger event платформын event catalog-т бүртгэгдээгүй бол, THEN the service shall бичихээс татгалзаж бүртгэгдээгүй identifier-ийг нэрлэсэн бизнес алдаа буцаах.
  *Priority:* `Could` · *Source:* `raw/spec.md` US-NC02-011 AC-1 · 58_EC
- **FR-023** WHEN хэрэглэгч сервис бүтээгдэхүүний cross-sell боломжийг хүсэхэд, the service shall статик cross-sell бичлэгүүдийг буцаах.
  *Priority:* `Could` · *Source:* `raw/spec.md` US-NC02-011 AC-2
- **FR-024** IF cross-sell бичлэгийн эх ба санал болгох бүтээгдэхүүн ижил бол, THEN the service shall бичихээс татгалзах.
  *Priority:* `Could`
- **FR-025** The service shall cross-sell хариултад харилцагчийн контекстээр эрэмбэлсэн эсвэл шүүсэн үр дүн буцаахгүй байх.
  *Priority:* `Could` · *Source:* `raw/spec.md` §1.5 · US-NC02-011 AC-2

## 4. Non-functional requirements

| ID | Property | Metric | Threshold | Window | Scope | Enforcement |
|---|---|---|---|---|---|---|
| NFR-001 | cycle detection | named test `relationship-cycle-rejection` | дурын урттай циклт холбоос бичигдэхгүй | release тутам 1 удаа | холбоос бичих | `test` |
| NFR-002 | bundle consistency | named test `bundle-suspend-propagation` | заавал компонент `active`-ээс гарахад багц дүрмийн дагуу төлөв авна | release тутам 1 удаа | багцын төлөв | `test` |
| NFR-003 | latency | `bundle-read-duration` | p99 ≤ 120 ms | 5m | багцын уншилт | `canary` |
| NFR-004 | propagation freshness | `component-state-propagation-delay` | ≤ 60 s | 5m | сервис | `canary` |
| NFR-005 | availability | `relationship-read-success-rate` | ≥ 99.9% | 5m | холбоосын уншилт | `canary` |

Босго бүр нь ноорог бичсэн талын санал (`raw/spec.md` §6-Q5 — тоон SLO байхгүй).

## 5. Success criteria

- **SC-001** Заавал компонентгүйгээр үндсэн бүтээгдэхүүн борлуулагдсан тохиолдол нэг квартал дахь бүртгэлээс олдохгүй.
- **SC-002** Production-д циклт холбоос нэг ч байхгүй.
- **SC-003** Заавал компонент зогсоход багцын төлөв нэг минутын дотор сувагт тусна.
- **SC-004** Cross-sell санал болгодог суваг бүр холбоосыг каталогоос уншиж, өөрийн кодод хатуу бичээгүй.
- **SC-005** «Энэ багцад юу заавал хамт байх ёстой» гэсэн асуултад каталогийн read API-аас хариулагдана.

## 6. Key entities

- **Product relationship** — чиглэлтэй холбоос: эх бүтээгдэхүүн, зорилтот бүтээгдэхүүн, төрөл,
  заавал эсэх (`bundle_component`), trigger event/суваг/priority (`cross_sell`). Хоёр
  бүтээгдэхүүнийг заана.
- **Bundle** — үндсэн бүтээгдэхүүн ба түүний компонентуудын нэгдэл: төлөв, компонентын төлөвийн
  дүрэм, батламжийн лавлагаа.
- **Component state rule** — заавал компонент `active`-ээс гарахад багцын төлөвийг юу болгохыг
  зарласан тохируулга. Багцад хамаарна; байхгүй бол `suspended` (FR-011).
- **Cross-sell record** — `cross_sell` төрлийн холбоос ба түүний trigger/суваг/priority талбарууд.
  CS-03/CS-04 ба NA-05 уншина.

## 7. Open items

| ID | Item | Blocks | Owner | Due |
|---|---|---|---|---|
| OI-001 | DOC-0287-ийн барьцааны даатгал заавал байх кейс нь NC-02-ийн `bundle_component` заавал холбоосоор бүрэн илэрхийлэгдэх эсэх батлагдаагүй. | FR-002, SC-001 | CPDO + LCD | spec баталгаажихаас өмнө |
| OI-002 | Instance үүсэх үед заавал компонентыг шалгах хэрэгжүүлэлт NC-06/NC-07/NC-09-д хамаарах гэж §1.5-д зааж байгаа боловч тэдгээр сервистэй тохирогдоогүй; тохирохгүй бол SC-001 биелэхгүй. | SC-001 | EATPD | T2 plan gate-ээс өмнө |
| OI-003 | Багцын үнэ/хямдралыг NC-04 хэрхэн барихыг заагаагүй; багцын бүтэц ба үнийн бүтэц зөрж болзошгүй. | FR-003-ийн хэрэглээ | CPDO + NC-04 owner | T2 plan gate-ээс өмнө |
| OI-004 | Cross-sell-ийн trigger event-үүд 58_EC-д бүртгэгдсэн эсэх батлагдаагүй; FR-022 шалгах бүртгэлгүй. | FR-021, FR-022 | EATPD (event catalog owner) | T2 plan gate-ээс өмнө |
| OI-005 | IN-04 credit-life бүтээгдэхүүн каталогт байх эсэх ба хэн эзэмшихийг заагаагүй (`raw/spec.md` US-NC02-010 AC-2 түүнийг жишээ болгосон). | FR-005, SC-001 | CPDO + даатгалын домэйн эзэн | T2 plan gate-ээс өмнө |
| OI-006 | Багц дотор багц (nesting) хориглосныг (FR-016) бизнесийн эзэн батлаагүй; хэрэв хэрэгтэй бол state model өргөтгөх шаардлагатай. | FR-016 | CPDO | spec баталгаажихаас өмнө |
| OI-007 | `substitute` ба `upgrade`/`downgrade` холбоосыг хэн хэрэглэхийг оролт заагаагүй; хэрэглэгчгүй бол хамрах хүрээнээс хасах нь зөв. | FR-001, FR-017 | CPDO | spec баталгаажихаас өмнө |
| OI-008 | Батламжийн intake нь холбоос ба багцын нийтлэлтийг хүлээн авах эсэх шийдэгдээгүй — `002:OI-009`-ыг үзнэ үү. | FR-009 | CPDO + CSPD (DOA owner) | spec баталгаажихаас өмнө |

## 8. Assumptions

1. **Зарлагдсан төлөв нь багцын төлөв.** Оролт багцын төлөвийг компонентоос гаргахыг шаардсан
   (US-NC02-010 AC-3) тул гадна харагдах мөчлөг нь багцын хүртээмж юм.
2. **Бие даасан холбоос өөрийн мөчлөг агуулахгүй** — холбоос нь өгөгдөл бөгөөд багц эсвэл
   бүтээгдэхүүнтэй хамт үүсч хасагдана. Ингэснээр энэ feature нэг state model-той хэвээр байна.
3. **Дүрэм байхгүй бол багц `suspended`** (FR-011) — оролтын AC-3-ийн default.
4. **Багц дотор багцыг хориглосон** (FR-016) — оролт nesting-ийг заагаагүй; зөвшөөрвөл төлөвийн
   тархалт рекурсив болж дүрмийн тодорхой байдал алдагдана (OI-006).
5. **Priority нь оролтын story түвшний MoSCoW-г дагасан**: US-NC02-010 нь `Should`, US-NC02-011 нь
   `Could` тул багц ба холбоосын шаардлага `Should`, cross-sell-ийн шаардлага `Could`. FR-017 нь
   оролтод хэрэглэгч нэрлэгдээгүй тул `Could`.
6. **Instance дээр албадах нь энэ feature-ийн гадна** — оролтын §1.5 нь NC-02-ийг «зарлана» гэж
   хязгаарласан; иймд SC-001 нь NC-06/NC-07-ийн хэрэгжүүлэлтээс хамаарна (OI-002).
7. **Actor хоёр** — бэлтгэгч (P1) ба хэрэглэгч сервис (P8, CS-03/04 ба NA-05 оруулан).
8. **Spec-ийн бүтцийн мөрүүд англиар хэвээр**: §-ийн гарчиг, EARS keyword, `the service shall`,
   төлөвийн нэр, `*Priority:*`/`*Source:*` ба хүснэгтийн толгой нь checker уншдаг бүтэц. Агуулга
   Монголоор.
