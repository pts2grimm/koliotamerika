# Възстановяване на редакционния график — 01.12.2026

Собственикът поиска „оправи ги“ и „и ги насрочи“ след обяснението за неслетите статии и пропуснатите дати. Това разрешава настоящата редакционна партида, пренасрочването, сливането и прилагането ѝ; не е общо разрешение за несвързани или бъдещи промени.

## Обхват

Обединени материали от #107, #108, #109, #110, #111, #113, #114, #115, #116, #117 и #118. Запазени са точните slug адреси и оригиналните изображения от техните head commits. Няма второ копие на статия. #112 и историческите #18/#19 са извън обхвата.

Всички 11 източникови набора и 15 уникални вътрешни адреса са повторно отворени на 01.12.2026. FordDirect PDF беше достъпен в уеб представянето; допълнителното отваряне върна timeout. Използваният пример за Explorer 2026 е проверен в наличния официален PDF текст, без копиране на изображението. Изображенията се пренасят чрез същите blob SHA, без промяна; предишният им преглед и произход са документирани в оригиналните PR, а CI проверява наличност/размери/описания.

Всички добавени чернови имат sourcesCheckedAt 2026-12-01 и обновена видима дата на проверка. Материалът за Honda е датиран практически преглед; уведомяването на 14.12 е описано като план в документа, а не потвърдено изпълнение. Manheim е датиран образователен обзор на 1–15.11, без твърдение за текущи цени или за резултата от пълния месечен отчет. NHTSA AEB остава ясно обозначено предложение: съобщение 24.11, NPRM 27.11, публикация 07.12 (13 дни след съобщението).

## График

Всички часове са **09:00 Europe/Sofia = 07:00 UTC**. Проверени са базовият график и всички отворени PR. Няма наличен удостоверен CMS достъп, следователно евентуални CMS-only резервации не са проверени. Съществуващият импорт запазва всяка вече зададена CMS дата.

| Източников PR | Материал | Стара дата | Нова дата |
| --- | --- | --- | --- |
| #107 | Ford 2024 от САЩ: важи ли гаранцията след внос в България? | 2026-11-16 | 2026-12-11 |
| #108 | 87, 91 или 93 октана: какъв бензин да зареждаме в кола от САЩ? | 2026-11-18 | 2026-12-14 |
| #109 | MPG при кола от САЩ или Канада: колко е разходът в л/100 км? | 2026-11-20 | 2026-12-16 |
| #110 | Honda Pilot и Acura: проверка по акция 26V721 преди покупка | 2026-11-23 | 2026-12-18 |
| #111 | Window sticker при Ford от САЩ: как да проверим оборудването | 2026-11-25 | 2026-12-21 |
| #113 | Tesla Model 3 от САЩ: какво показва Battery Health Test? | 2026-11-27 | 2026-12-23 |
| #114 | Как се чете индексът Manheim: пример от ноември 2026 | 2026-11-30 | 2026-12-25 |
| #115 | Lemon Law Buyback: какво да проверим при кола от Калифорния | 2026-12-02 | 2026-12-28 |
| #116 | Може ли да изпратиш багаж и части в кола от САЩ? | 2026-12-04 | 2026-12-04 |
| #117 | NHTSA предлага срок до 2031 г. за новите изисквания към AEB | 2026-12-07 | 2026-12-07 |
| #118 | DOT на гумите: как да провериш възрастта им при кола от САЩ | 2026-12-09 | 2026-12-09 |

Датите 04, 07 и 09.12 са запазени. Седем изминали слота и слотът 02.12 (под 24 часа от настоящата подготовка) са преразпределени в първите свободни M/W/F слотове след тях, по реда на първоначалната опашка. Всичките 11 предишни чернови, 11 изображения и 10 дати от базовия клон са неизменени.

## Първични източници

### #107

- [www.fordservicecontent.com](https://www.fordservicecontent.com/Ford_Content/Catalog/owner_information/US_Ford_Car_LTtruck_Warranty_Guide_v3_9.7.23.pdf)
- [ford.bg](https://ford.bg/FAQ)

### #108

- [www.eia.gov](https://www.eia.gov/energyexplained/gasoline/octane-in-depth.php)
- [www.fueleconomy.gov](https://www.fueleconomy.gov/feg/octane.shtml)
- [www.shell.bg](https://www.shell.bg/fuels-and-oils/fuels/quality/quality-parameters-is-shell.html)
- [afdc.energy.gov](https://afdc.energy.gov/fuels/ethanol-e85)

### #109

- [prod-natural-resources.azure.cloud.nrcan-rncan.gc.ca](https://prod-natural-resources.azure.cloud.nrcan-rncan.gc.ca/sites/admin/files/documents/2026-02/2026-Fuel-Consumption-Guide.pdf)
- [www.fueleconomy.gov](https://www.fueleconomy.gov/feg/label/learn-more-gasoline-label.shtml)
- [www.fueleconomy.gov](https://www.fueleconomy.gov/mpg/MPG.do?action=calcMPG)

### #110

- [hondanews.com](https://hondanews.com/en-US/honda-corporate/releases/release-b26ae02ff5dca50cb32a1f4783135026-2022-2025-acurahonda-multi-model-electronic-power-steering-eps-software-recall)
- [static.nhtsa.gov](https://static.nhtsa.gov/odi/rcl/2026/RCLRPT-26V721-7592.pdf)
- [static.nhtsa.gov](https://static.nhtsa.gov/odi/rcl/2026/RCAK-26V721-6050.pdf)
- [www.nhtsa.gov](https://www.nhtsa.gov/recalls)

### #111

- [www.windowsticker.forddirect.com](https://www.windowsticker.forddirect.com/windowsticker.pdf?vin=1FMUK8HH8TGB90853)
- [vpic.nhtsa.dot.gov](https://vpic.nhtsa.dot.gov/decoder/)
- [consumer.ftc.gov](https://consumer.ftc.gov/articles/buying-used-car-dealer)

### #113

- [www.tesla.com](https://www.tesla.com/ownersmanual/model3/en_us/GUID-B9807218-7291-4F68-9AFF-7C525CF498F3.html)
- [www.tesla.com](https://www.tesla.com/support/range)
- [www.tesla.com](https://www.tesla.com/ownersmanual/model3/en_us/GUID-7FE78D73-0A17-47C4-B21B-54F641FFAEF4.html)

### #114

- [www.coxautoinc.com](https://www.coxautoinc.com/insights/manheim-used-vehicle-value-index-mid-november-2026-trends/)
- [site.manheim.com](https://site.manheim.com/wp-content/uploads/sites/2/2024/02/Used-Vehicle-Summary-Methodology.pdf)
- [www.coxautoinc.com](https://www.coxautoinc.com/wp-content/uploads/2025/12/2026-Manheim-Used-Vehicle-Value-Index-Release-Dates.pdf)

### #115

- [www.dmv.ca.gov](https://www.dmv.ca.gov/portal/file/ffvr17-pdf/)
- [oag.ca.gov](https://oag.ca.gov/consumers/general/cars)
- [vehiclehistory.bja.ojp.gov](https://vehiclehistory.bja.ojp.gov/nmvtis_understandingvhr)

### #116

- [www.walleniuswilhelmsen.com](https://www.walleniuswilhelmsen.com/storage/images/Costumer-guidelines-update-2025.pdf)
- [www.hoeghautoliners.com](https://www.hoeghautoliners.com/what-we-ship/automotive)
- [www.walleniuswilhelmsen.com](https://www.walleniuswilhelmsen.com/ocean-support/ship-your-private-vehicle)

### #117

- [www.nhtsa.gov](https://www.nhtsa.gov/press-releases/trumps-transportation-department-extends-automatic-emergency-braking-mandate-two)
- [www.nhtsa.gov](https://www.nhtsa.gov/sites/nhtsa.gov/files/2026-11/NPRM-fmvss-AEB-systems-light-vehicles.pdf)
- [www.nhtsa.gov](https://www.nhtsa.gov/vehicle-safety/driver-assistance-technologies)
- [public-inspection.federalregister.gov](https://public-inspection.federalregister.gov/2026-24140.pdf)

### #118

- [www.nhtsa.gov](https://www.nhtsa.gov/vehicle-safety/tires)
- [www.michelinman.com](https://www.michelinman.com/auto/auto-tips-and-advice/tire-buying-guide/when-do-i-need-new-tires)
- [www.michelinman.com](https://www.michelinman.com/auto/auto-tips-and-advice/tires-101/tire-markings-explained)

## Проверка и прилагане

Проверени JSON, уникалност на slug и слотове, HTML тагове, 2–4 вътрешни връзки на статия, SEO лимити 70/180 и UTC/Sofia. Съществуващите import-editorial-drafts и schedule-editorial не са променяни: добавят липсващи чернови и насрочват само чернови без дата с бъдещ слот. Не се възстановяват свалени статии с вече зададена дата.

Няма приложен код, secrets, DNS, индексиране или директни CMS записи. Записан график, успешен CI, merge, deployment, CMS насрочване и публична публикация се проверяват и отчитат отделно. Окончателните CI и merge идентификатори се записват в PR.
