# product-catalog (NC-02) — Бүтээгдэхүүний нэгдсэн каталог

Энэ repo нь NC-02 Product Catalog Service-ийн **spec** үе шатанд байна. Код бичигдээгүй.
`specs/` дор найман feature-ийн spec байна; `raw/spec.md` (эх ойлголтын ноорог) нь `.gitignore`-д
(`/raw`) байгаа тул clone дээр байхгүй — spec-үүдийн `Source` эшлэлүүд түүнийг заана.

| Feature | Юуны талаар |
|---|---|
| `specs/001-catalog-record-core` | Бүтээгдэхүүний бичлэг, template, нөхцөлийн параметр, төлөвийн машин, read API + event |
| `specs/002-parameter-change-approval` | 4-нүд батламж, эрхийн матриц, хорооны шийдвэр, дараалал |
| `specs/003-effective-dated-versioning` | Хувилбар, effective date, `as_of`, гэрээний pin, diff |
| `specs/004-product-eligibility` | Хэнд нээлттэй: сегмент/KYC/нас/суваг/tenant, симуляци |
| `specs/005-tenant-catalog-overrides` | Tenant-ийн олонлог, override, inheritance, тусгаарлалт |
| `specs/006-product-relationships` | Холбоос, багц, заавал компонент, cross-sell |
| `specs/007-catalog-audit-traceability` | Өөрчлөгдөшгүй ул мөр, point-in-time, нотолгооны export |
| `specs/008-development-stage-evidence` | PG-0…PG-5 gate-ийн нотолгоо, exception, зөрчлийн тайлан |

ASDLC skill-үүд (`asdlc-spec`, `asdlc-plan`, `asdlc-tasks`, `asdlc-implement`) нь `skills` CLI-аар
`dulguun0225/asdlc`-аас нэвтэрсэн: `.agents/skills/`, `.claude/skills/`, `skills-lock.json`.
Тэдгээрийг **гараар засахгүй** — агент өөрийн зааврыг дахин бичиж болохгүй (T1).
