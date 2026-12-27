# China Commercial Vehicle OE Part Number Cross-Reference (6-Language Open Dataset)

Open technical dataset and OE prefix decoding guide maintained by **HaohaiParts** ([Jinan Haohai Auto Parts Co., Ltd.](https://haohaiparts.com)) covering **185 benchmark fast-moving OE numbers across 77 heavy-truck subsystems** in **English, Russian (Русский), French (Français), Spanish (Español), Arabic (العربية), and Portuguese (Português)**.

- **Machine-Readable JSON**: [`data/oe-cross-reference-6lang.json`](./data/oe-cross-reference-6lang.json) (185 entries × 6 languages + fitment models + VIN verification warnings)
- **Spreadsheet CSV (UTF-8 BOM)**: [`data/oe-cross-reference-6lang.csv`](./data/oe-cross-reference-6lang.csv)
- **OE Prefix Decoding Guide**: [`docs/oe-prefix-decoding-guide.md`](./docs/oe-prefix-decoding-guide.md)
- **Live Online OE Lookup & 24h BOM Desk**: [https://haohaiparts.com/parts](https://haohaiparts.com/parts) · [https://haohaiparts.com/bom-rfq](https://haohaiparts.com/bom-rfq)

---

## 1. Quick OE Prefix Architecture (China Heavy-Duty Trucks & Powertrains)

| OE Prefix Pattern | Primary Platform / Subsystem | Engineering Hub |
| :--- | :--- | :--- |
| `WG9...`, `AZ9...`, `WG22...`, `AZ22...` | SINOTRUK HOWO A7 / T7H / 371 / TX chassis, cab & HW gearbox | [SINOTRUK Parts Hub](https://haohaiparts.com/brands/sinotruk) |
| `200V...`, `712W...`, `080V...`, `810W...` | SINOTRUK SITRAK C7H / G7 (MAN MC11 / MC13 engine & chassis) | [SINOTRUK / SITRAK Hub](https://haohaiparts.com/brands/sinotruk) |
| `DZ9...`, `SXQ...`, `DZ13...`, `81.5...` | SHACMAN F2000 / F3000 / X3000 / M3000 cab, suspension & electrical | [SHACMAN Parts Hub](https://haohaiparts.com/brands/shacman) |
| `6126...`, `615...`, `VG15...`, `130...` | WEICHAI WD615 / WP10 / WP12 / WP13 diesel engine assemblies | [WEICHAI Powertrain Hub](https://haohaiparts.com/powertrain/weichai-engine-parts) |
| `12JS...`, `9JS...`, `C010...`, `F96...`, `JS...` | FAST Gear 9/12/16-speed twin-countershaft heavy transmissions | [FAST Gearbox Hub](https://haohaiparts.com/powertrain/fast-gearbox-parts) |
| `HD9...`, `DZ90...`, `199...` | HANDE Axle 13T / 16T hub-reduction & single-reduction drive axles | [HANDE Axle Hub](https://haohaiparts.com/powertrain/hande-axle-parts) |
| `100...`, `110...`, `350...`, `240...` (7-digit + suffix) | FAW Jiefang J6P / JH6, FOTON Auman EST/GTL, DONGFENG Kinland/KC | [All Vehicle Brands](https://haohaiparts.com/brands) |

---

## 2. Featured 24 High-Turnover OE Technical Specification Benchmarks

| OE Number | Platform | English Name | Русское наименование | الاسم بالعربية | Primary Fitment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`VG1560090001`](https://haohaiparts.com/parts/vg1560090001-starter-motor-24v) | SINOTRUK | Starter Motor Assembly 24V 7.5kW (11-Tooth) | Стартер в сборе 24В 7,5 кВт (11 зубьев, холодный пуск) | سلف تشغيل 24V بقدرة 7.5 كيلوواط (11 سناً) | HOWO 371 / 420 (HW76), HOWO A7 |
| [`VG1540080110`](https://haohaiparts.com/parts/vg1540080110-fuel-injector-wd615) | SINOTRUK | Mechanical Fuel Injector Assembly (Euro-II WD615) | Механическая топливная форсунка в сборе (Евро-2 WD615) | بخاخ ديزل ميكانيكي كامل (محرك WD615 Euro-II) | HOWO 371 Euro-II Tipper, HOWO 336 / 371 Tractor |
| [`WG9725478037`](https://haohaiparts.com/parts/wg9725478037-power-steering-pump) | SINOTRUK | Hydraulic Power Steering Pump Assembly (150-165 Bar) | Насос гидроусилителя руля (ГУР) в сборе (150–165 бар) | طلمبة دركسيون هيدروليك كاملة (150–165 بار) | HOWO 371 / 420, HOWO A7 |
| [`WG9725520288`](https://haohaiparts.com/parts/wg9725520288-rear-balance-shaft-assembly) | SINOTRUK | Heavy-Duty Rear Suspension Balance Shaft Assembly | Балансирная ось задней подвески в сборе (усиленная) | محور توازن سست خلفية مقوى للشاحنات القلابة | HOWO 371 / 420 6x4 Tipper, HOWO 8x4 Mining Dump |
| [`WG9725160002`](https://haohaiparts.com/parts/wg9725160002-clutch-pressure-plate-430mm) | SINOTRUK | 430mm Pull-Type Clutch Pressure Plate Cover Assembly | Корзина сцепления вытяжного типа 430 мм в сборе | ديسك / صحن كلتش سحب مقوى 430 ملم | HOWO 371 / 420, HOWO A7 |
| [`WG9000360524`](https://haohaiparts.com/parts/wg9000360524-four-circuit-protection-valve) | SINOTRUK | Four-Circuit Pneumatic Protection Valve (WABCO-Spec) | Четырёхконтурный защитный пневмоклапан (кросс WABCO) | صمام حماية هواء رباعي الدوائر (مطابق لمواصفات WABCO) | HOWO 371 / 420 / A7 / T7H, SHACMAN F2000 / F3000 |
| [`200V06330-5041`](https://haohaiparts.com/parts/200v06330-5041-electronic-viscous-fan-clutch) | SINOTRUK | Electronic Viscous Cooling Fan Clutch (MC11 / MC13) | Электронная вискомуфта вентилятора охлаждения (MC11 / MC13) | كلتش مروحة التبريد اللزج الإلكتروني (MC11 / MC13) | SITRAK C7H / G7, HOWO T7H / TX / MAX |
| [`712W06100-0045`](https://haohaiparts.com/parts/712w06100-0045-sitrak-c7h-aluminum-radiator) | SINOTRUK | Heavy-Duty Brazed Aluminum Engine Radiator (SITRAK C7H) | Паяный алюминиевый радиатор охлаждения ДВС (SITRAK C7H) | رديتر تبريد ألمنيوم ملحوم للصحراء (SITRAK C7H) | SITRAK C7H 6x4 / 4x2 Tractor, SITRAK G7 |
| [`DZ9114160028`](https://haohaiparts.com/parts/dz9114160028-shacman-430mm-clutch-disc) | SHACMAN | 430mm Heavy-Duty Clutch Driven Disc (10-Spline) | Усиленный ведомый диск сцепления 430 мм (10 шлицов) | أسطوانة دبرياج / كلتش مقوى 430 ملم (10 سنون) | SHACMAN F2000 / F3000, SHACMAN M3000 / H3000 |
| [`DZ9112340061`](https://haohaiparts.com/parts/dz9112340061-shacman-rear-brake-drum) | SHACMAN | Heavy-Duty HT250 Rear Cast-Iron Brake Drum (10-Stud) | Задний чугунный тормозной барабан HT250 (10 шпилек) | طبلة / هوب فرامل خلفية زهر HT250 (10 مسامير) | SHACMAN F2000 / F3000 6x4 Tipper, HANDE STR 13T / 16T |
| [`DZ95259510215`](https://haohaiparts.com/parts/dz95259510215-shacman-charge-air-intercooler) | SHACMAN | Brazed Aluminum Charge-Air Intercooler Assembly | Паяный алюминиевый охладитель наддувочного воздуха (интеркулер) | مبرد هواء إنتركولر ألمنيوم ملحوم للخدمة الشاقة | SHACMAN M3000, SHACMAN H3000 |
| [`DZ96259720015`](https://haohaiparts.com/parts/dz96259720015-shacman-x3000-front-headlamp) | SHACMAN | Front Combination Headlamp Assembly (SHACMAN X3000) | Передняя комбинированная блок-фара в сборе (SHACMAN X3000) | فانوس / نور أمامي مجمّع كامل (SHACMAN X3000) | SHACMAN X3000 Tractor / Tipper, SHACMAN X5000 (Verify Plug) |
| [`612600081335`](https://haohaiparts.com/parts/612600081335-weichai-fuel-water-separator) | SHACMAN | Common-Rail Fuel-Water Separator Filter Element (4-Micron) | Фильтр-сепаратор топлива Common Rail (4 мкм, водоотделитель) | فلتر فاصل ماء ووقود كومون ريل (4 ميكرون) | WEICHAI WP10 / WP12 / WD615 CR, SHACMAN F3000 / X3000 |
| [`612630060015`](https://haohaiparts.com/parts/612630060015-weichai-wp12-water-pump) | SHACMAN | High-Flow Engine Coolant Water Pump (WP10 / WP12 / WP13) | Водяной насос (помпа) повышенной производительности (WP10 / WP12 / WP13) | طلمبة مياه تبريد عالية التدفق (WP10 / WP12 / WP13) | WEICHAI WP10 / WP12 / WP13, SHACMAN F3000 / X3000 / X5000 |
| [`612600114993`](https://haohaiparts.com/parts/612600114993-weichai-wp12-turbocharger) | SHACMAN | Holset-Spec Exhaust Turbocharger Assembly (WP10 / WP12) | Турбокомпрессор в сборе Holset-спецификации (WP10 / WP12) | شاحن توربيني تيربو بمواصفات Holset (WP10 / WP12) | WEICHAI WP10.336 / WP10.380, WEICHAI WP12.400 / WP12.430 |
| [`12JS160T-1701105`](https://haohaiparts.com/parts/12js160t-1701105-fast-gearbox-mainshaft) | SHACMAN | Heavy-Duty Transmission Mainshaft (FAST 12JS160T / 12JS180T) | Усиленный вторичный вал КПП (FAST 12JS160T / 12JS180T) | عمود رئيسي لقير فاست الثقيل (FAST 12JS160T / 12JS180T) | FAST 12JS160T, FAST 12JS180T |
| [`QH50-4211101`](https://haohaiparts.com/parts/qh50-4211101-fast-rear-tipper-pto-unit) | SHACMAN | Rear Gearbox Hydraulic Power Take-Off (QH50 PTO Assembly) | Коробка отбора мощности задняя (КОМ QH50 под гидронасос) | وحدة مأخذ قدرة هيدروليك خلفية للقلابات (QH50 PTO) | FAST 9JS119 / 12JS160T / 12JS200T, SHACMAN F3000 Tipper |
| [`HD90129340039`](https://haohaiparts.com/parts/hd90129340039-hande-16t-planetary-carrier) | SHACMAN | 16T Planetary Wheel-Hub Reduction Carrier Assembly (HANDE MAN) | Планетарный бортовой редуктор ступицы в сборе 16 т (HANDE MAN) | حامل تروس التخفيض الكوكبي 16T (HANDE MAN) | HANDE MAN 16T HDZ300, SHACMAN F3000 / X3000 6x4 & 8x4 Mining |
| [`HD90009410165`](https://haohaiparts.com/parts/hd90009410165-hande-front-kingpin-kit) | SHACMAN | Front 7.5T / 9.5T Steering Kingpin & Knuckle Repair Kit | Ремкомплект шкворней поворотного кулака передней оси 7,5 т / 9,5 т | طقم إصلاح مسمار الدنجل والركبة الأمامية (7.5T / 9.5T) | HANDE MAN 7.5T / 9.5T Front Axle, SHACMAN F2000 / F3000 / M3000 / X3000 |
| [`1301010-600`](https://haohaiparts.com/parts/1301010-600-faw-j6p-aluminum-radiator) | FAW | Heavy-Duty Brazed Aluminum Cooling Radiator (FAW J6P) | Паяный алюминиевый радиатор охлаждения ДВС (FAW J6P) | رديتر تبريد ألمنيوم ملحوم للخدمة الشاقة (FAW J6P) | FAW J6P 6x4 Tractor / Tipper, FAW J6M |
| [`1601090-A5R`](https://haohaiparts.com/parts/1601090-a5r-faw-j6p-430mm-clutch-disc) | FAW | 430mm Heavy-Duty Clutch Driven Plate (FAW J6P / JH6) | Усиленный ведомый диск сцепления 430 мм (FAW J6P / JH6) | أسطوانة كلتش مقوى 430 ملم (FAW J6P / JH6) | FAW J6P CA6DM2 / CA6DM3, FAW JH6 |
| [`H4372010002A0`](https://haohaiparts.com/parts/h4372010002a0-foton-auman-gtl-headlamp) | FOTON | Front Combination Headlamp Assembly (FOTON Auman GTL / EST) | Передняя комбинированная блок-фара в сборе (FOTON Auman GTL / EST) | فانوس / نور أمامي مجمّع كامل (FOTON Auman GTL / EST) | FOTON Auman GTL, FOTON Auman EST / EST-A |
| [`4937305`](https://haohaiparts.com/parts/4937305-dongfeng-cummins-isl-head-gasket) | DONGFENG | Multi-Layer Steel Cylinder Head Gasket (Cummins ISL / L375) | Многослойная стальная прокладка ГБЦ (Cummins ISL / L375) | جوان رأس سلندر فولاذي متعدد الطبقات (Cummins ISL / L375) | Dongfeng Kinland DFL / DFH, Dongfeng KC Hercules Tipper |
| [`3833500139`](https://haohaiparts.com/parts/3833500139-beiben-hub-reduction-planetary-gear) | JAC-BEIBEN | Heavy Rear Hub-Reduction Planetary Gear Set (BEIBEN Benz-Tech) | Комплект планетарных шестерён бортового редуктора (BEIBEN Benz-техн.) | طقم تروس التخفيض الكوكبي الخلفي (BEIBEN بتقنية بنز) | BEIBEN NG80 / NG80B 6x4 Tipper, BEIBEN V3 / V3ET |

---

## 3. 90-Day Fleet Overhaul & Container Consolidation Kits

- [Engine Overhaul Kits (Liner, Piston, Ring, Bearing & Full Gasket Sets)](https://haohaiparts.com/assemblies/engine-overhaul-kits)
- [Fuel Injection & Common-Rail System](https://haohaiparts.com/assemblies/fuel-injection-common-rail)
- [Clutch & FAST Gearbox Synchronization Assemblies](https://haohaiparts.com/assemblies/clutch-and-gearbox-assemblies)
- [Pneumatic Brake Chambers, Valves & Slack Adjusters](https://haohaiparts.com/assemblies/brake-valves-and-chambers)
- [Heavy Mining Bogie Suspension, Trunnion Shafts & V-Stay Rods](https://haohaiparts.com/assemblies/mining-suspension-and-trunnion)
- [HANDE & STR Wheel-End Hub Reduction Assemblies](https://haohaiparts.com/assemblies/hub-reduction-and-axle-gears)
- [Cab Collision, Cooling & Air Filtration Packages](https://haohaiparts.com/assemblies/cab-cooling-and-filtration)
- [Mixed-Brand Container Consolidation Program](https://haohaiparts.com/fleet-consolidation)

---

## 4. Regional Native Catalogs

- Русский (СНГ): [https://haohaiparts.com/ru](https://haohaiparts.com/ru) ([SINOTRUK RU](https://haohaiparts.com/ru/brands/sinotruk) · [SHACMAN RU](https://haohaiparts.com/ru/brands/shacman) · [WEICHAI RU](https://haohaiparts.com/ru/powertrain/weichai-engine-parts) · [FAST Gear RU](https://haohaiparts.com/ru/powertrain/fast-gearbox-parts))
- العربية (الشرق الأوسط): [https://haohaiparts.com/ar](https://haohaiparts.com/ar) ([SINOTRUK AR](https://haohaiparts.com/ar/brands/sinotruk) · [SHACMAN AR](https://haohaiparts.com/ar/brands/shacman) · [WEICHAI AR](https://haohaiparts.com/ar/powertrain/weichai-engine-parts))
- Français (Afrique): [https://haohaiparts.com/fr](https://haohaiparts.com/fr) ([SINOTRUK FR](https://haohaiparts.com/fr/brands/sinotruk) · [SHACMAN FR](https://haohaiparts.com/fr/brands/shacman) · [WEICHAI FR](https://haohaiparts.com/fr/powertrain/weichai-engine-parts))
- Español (Latinoamérica): [https://haohaiparts.com/es](https://haohaiparts.com/es) ([SINOTRUK ES](https://haohaiparts.com/es/brands/sinotruk) · [SHACMAN ES](https://haohaiparts.com/es/brands/shacman))
- Português (África Lusófona & Brasil): [https://haohaiparts.com/pt](https://haohaiparts.com/pt) ([SINOTRUK PT](https://haohaiparts.com/pt/brands/sinotruk) · [SHACMAN PT](https://haohaiparts.com/pt/brands/shacman))

---

## License & Attribution

Published under CC-BY-4.0 / MIT for fleet maintenance engineering and AI technical search citation. Attribute **HaohaiParts — Jinan Haohai Auto Parts Co., Ltd. (https://haohaiparts.com)**. Independent aftermarket exporter; manufacturer names and OE codes are referenced strictly for fitment identification.
