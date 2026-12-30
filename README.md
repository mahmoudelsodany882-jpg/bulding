<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="referrer" content="no-referrer" />
  <title>إدارة البناية والهوستل</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>body{font-family:'Cairo',sans-serif;background:#f3f4f6}.tab-active{background:#1e40af;color:#fff}</style>
</head>
<body class="text-gray-800">

<div id="loginScreen" class="min-h-screen flex items-center justify-center p-4">
  <div class="bg-white rounded-2xl shadow-xl p-8 w-full max-w-md border">
    <div class="text-center mb-6">
      <div class="w-16 h-16 bg-blue-100 text-blue-700 rounded-2xl flex items-center justify-center mx-auto text-3xl mb-3">🏢</div>
      <h1 class="text-2xl font-extrabold text-gray-900">نظام إدارة البناية والهوستل</h1>
      <p class="text-sm text-gray-500 mt-1">سجّل الدخول بحساب المدير أو موظف الاستقبال</p>
    </div>
    <form id="loginForm" class="space-y-4">
      <div><label class="block text-sm font-bold mb-1">البريد الإلكتروني</label><input type="email" id="loginEmail" required class="w-full border rounded-xl px-4 py-2.5" placeholder="mahmoudelsodany882@gmail.com"></div>
      <div><label class="block text-sm font-bold mb-1">كلمة المرور</label><input type="password" id="loginPassword" required class="w-full border rounded-xl px-4 py-2.5" placeholder="••••••••"></div>
      <div id="loginError" class="text-red-600 text-sm font-semibold hidden"></div>
      <button type="submit" class="w-full bg-blue-700 hover:bg-blue-800 text-white font-bold py-3 rounded-xl">دخول</button>
    </form>
  </div>
</div>

<div id="appScreen" class="hidden min-h-screen flex flex-col">
  <header class="bg-white border-b sticky top-0 z-30 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <span class="text-2xl">🏢</span>
        <div>
          <h1 class="font-extrabold text-lg leading-tight">إدارة البناية</h1>
          <div class="flex flex-wrap items-center gap-2 text-xs">
            <span id="userBadge" class="px-2 py-0.5 rounded-full font-bold"></span>
            <span id="userEmailLabel" class="text-gray-500 font-semibold"></span>
            <span class="text-green-600 font-semibold">● متصل لحظياً</span>
          </div>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="loadAllData()" class="px-3 py-1.5 bg-gray-100 hover:bg-gray-200 rounded-lg text-sm font-bold">🔄 تحديث</button>
        <button onclick="logout()" class="px-3 py-1.5 bg-red-50 text-red-700 hover:bg-red-100 rounded-lg text-sm font-bold">خروج</button>
      </div>
    </div>
    <nav class="max-w-7xl mx-auto px-4 pb-2 flex gap-2 overflow-x-auto text-sm font-bold">
      <button onclick="switchTab('dashboard')" id="tabBtn-dashboard" class="px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100 flex items-center gap-1.5">📊 الرئيسية <span id="alertCountBadge" class="hidden bg-red-600 text-white text-xs px-2 py-0.5 rounded-full">0</span></button>
      <button onclick="switchTab('units')" id="tabBtn-units" class="px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100">🏠 الوحدات والهوستل</button>
      <button onclick="switchTab('leases')" id="tabBtn-leases" class="px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100">👥 النزلاء والعقود</button>
      <button onclick="switchTab('utilities')" id="tabBtn-utilities" class="px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100">⚡ الكهرباء والمياه</button>
      <button onclick="switchTab('payments')" id="tabBtn-payments" class="px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100">💰 المتأخرات والتحصيل</button>
      <button onclick="switchTab('expenses')" id="tabBtn-expenses" class="admin-only hidden px-4 py-2 rounded-xl whitespace-nowrap bg-gray-100">🧾 المصروفات</button>
    </nav>
  </header>

  <main class="max-w-7xl mx-auto w-full p-4 flex-1 space-y-6">
    <section id="tab-dashboard" class="space-y-6">
      <div id="alertsPanel" class="bg-white rounded-2xl border-2 border-red-200 shadow-sm p-4 space-y-3">
        <div class="flex items-center justify-between"><h2 class="font-extrabold text-base text-red-700">🔔 تنبيهات انتهاء الإقامة والعقود والمتأخرات</h2><span id="alertsSummaryText" class="text-xs font-bold text-gray-500"></span></div>
        <div id="alertsList" class="divide-y text-sm"></div>
      </div>
      <div id="adminSummaryCards" class="admin-only hidden grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">إجمالي الإيرادات</div><div id="kpiRevenue" class="text-2xl font-extrabold text-green-600 mt-1">0</div></div>
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">إجمالي المصروفات</div><div id="kpiExpenses" class="text-2xl font-extrabold text-red-600 mt-1">0</div></div>
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">صافي الربح</div><div id="kpiProfit" class="text-2xl font-extrabold text-blue-700 mt-1">0</div></div>
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">إجمالي المتأخرات</div><div id="kpiArrearsAdmin" class="text-2xl font-extrabold text-amber-600 mt-1">0</div></div>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">الوحدات المشغولة</div><div id="kpiOccupied" class="text-2xl font-extrabold text-gray-900 mt-1">0 / 0</div></div>
        <div class="bg-white p-4 rounded-2xl border shadow-sm"><div class="text-xs text-gray-500 font-bold">متاح للتسكين الآن</div><div id="kpiAvailable" class="text-2xl font-extrabold text-emerald-600 mt-1">0</div></div>
        <div class="bg-white p-4 rounded-2xl border shadow-sm flex flex-col justify-center gap-2">
          <button onclick="openUnitModal()" class="admin-only hidden w-full bg-indigo-600 hover:bg-indigo-700 text-white py-2 rounded-xl font-bold text-sm">+ إضافة وحدة (شقة / محل / سرير)</button>
          <button onclick="openLeaseModal()" class="w-full bg-blue-700 hover:bg-blue-800 text-white py-2 rounded-xl font-bold text-sm">+ تسكين نزيل / عقد جديد</button>
          <button onclick="openUtilityModal()" class="w-full bg-yellow-500 hover:bg-yellow-600 text-white py-2 rounded-xl font-bold text-sm">⚡ تحميل فاتورة كهرباء / مياه</button>
          <button onclick="generateMonthlyRents()" class="admin-only hidden w-full bg-amber-600 hover:bg-amber-700 text-white py-2 rounded-xl font-bold text-sm">📅 توليد إيجارات الشهر الحالي</button>
        </div>
      </div>
      <div class="bg-white rounded-2xl border shadow-sm p-4"><h2 class="font-extrabold text-base mb-3">⚠️ كل العملاء اللي عليهم متأخرات مالية</h2><div id="dashArrearsList" class="divide-y text-sm"></div></div>
    </section>

    <section id="tab-units" class="hidden space-y-4">
      <div class="flex flex-wrap justify-between items-center gap-3">
        <div class="flex gap-2 flex-wrap text-xs font-bold">
          <button onclick="renderUnits('all')" class="px-3 py-1.5 bg-white border rounded-lg">الكل</button>
          <button onclick="renderUnits('apartment')" class="px-3 py-1.5 bg-white border rounded-lg">شقق</button>
          <button onclick="renderUnits('room')" class="px-3 py-1.5 bg-white border rounded-lg">غرف</button>
          <button onclick="renderUnits('shop')" class="px-3 py-1.5 bg-white border rounded-lg">محلات</button>
          <button onclick="renderUnits('hostel_bed')" class="px-3 py-1.5 bg-white border rounded-lg">أسرّة هوستل</button>
        </div>
        <button onclick="openUnitModal()" class="admin-only hidden bg-blue-700 text-white px-4 py-2 rounded-xl font-bold text-sm">+ إضافة وحدة</button>
      </div>
      <div id="unitsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <section id="tab-leases" class="hidden space-y-4">
      <div class="flex flex-wrap justify-between items-center gap-3">
        <input id="leaseSearch" oninput="renderLeases()" type="text" placeholder="ابحث بالاسم أو رقم البطاقة أو السيريال أو التليفون أو الوحدة..." class="border bg-white rounded-xl px-4 py-2 text-sm w-full sm:w-96">
        <button onclick="openLeaseModal()" class="bg-blue-700 text-white px-4 py-2 rounded-xl font-bold text-sm">+ تسجيل إقامة / عقد جديد</button>
      </div>
      <div id="leasesList" class="space-y-3"></div>
    </section>

    <section id="tab-utilities" class="hidden space-y-6">
      <div class="flex flex-wrap justify-between items-center gap-3">
        <h2 class="font-extrabold text-lg">⚡ فواتير الكهرباء والمياه والمرافق</h2>
        <div class="flex flex-wrap gap-2">
          <button onclick="openUtilityModal()" class="bg-yellow-500 text-white px-4 py-2 rounded-xl font-bold text-sm">+ تحميل فاتورة على مستأجر</button>
          <button onclick="openExpenseModal('utilities')" class="admin-only hidden bg-red-600 text-white px-4 py-2 rounded-xl font-bold text-sm">+ فاتورة مدفوعة على البناية</button>
        </div>
      </div>
      <div class="bg-white rounded-2xl border p-4 shadow-sm overflow-x-auto">
        <h3 class="font-extrabold text-base mb-3">🔌 فواتير الكهرباء والمياه المحمّلة على المستأجرين</h3>
        <table class="w-full text-sm text-right"><thead class="bg-gray-50 text-gray-600"><tr><th class="p-2.5">التاريخ</th><th class="p-2.5">العميل / الوحدة</th><th class="p-2.5">التفاصيل</th><th class="p-2.5">المبلغ</th><th class="p-2.5 admin-only hidden">حذف</th></tr></thead><tbody id="tenantUtilitiesBody" class="divide-y"></tbody></table>
      </div>
      <div class="admin-only hidden bg-white rounded-2xl border p-4 shadow-sm overflow-x-auto">
        <h3 class="font-extrabold text-base mb-3">🏢 فواتير الكهرباء والمياه المدفوعة على البناية</h3>
        <table class="w-full text-sm text-right"><thead class="bg-gray-50 text-gray-600"><tr><th class="p-2.5">التاريخ</th><th class="p-2.5">البيان</th><th class="p-2.5">الوحدة</th><th class="p-2.5">المبلغ</th><th class="p-2.5">حذف</th></tr></thead><tbody id="buildingUtilitiesBody" class="divide-y"></tbody></table>
      </div>
    </section>

    <section id="tab-payments" class="hidden space-y-6">
      <div class="bg-white rounded-2xl border p-4 shadow-sm overflow-x-auto">
        <h2 class="font-extrabold text-base mb-3">📌 حسابات العقود النشطة والمتأخرات</h2>
        <table class="w-full text-sm text-right"><thead class="bg-gray-50 text-gray-600"><tr><th class="p-2.5">العميل</th><th class="p-2.5">الوحدة</th><th class="p-2.5">المستحق</th><th class="p-2.5">المدفوع</th><th class="p-2.5">المتبقي</th><th class="p-2.5">إجراء</th></tr></thead><tbody id="arrearsTableBody" class="divide-y"></tbody></table>
      </div>
      <div class="bg-white rounded-2xl border p-4 shadow-sm overflow-x-auto">
        <h2 class="font-extrabold text-base mb-3">💵 سجل الدفعات المستلمة</h2>
        <table class="w-full text-sm text-right"><thead class="bg-gray-50 text-gray-600"><tr><th class="p-2.5">التاريخ</th><th class="p-2.5">العميل / الوحدة</th><th class="p-2.5">المبلغ</th><th class="p-2.5">الطريقة</th><th class="p-2.5">ملاحظات</th><th class="p-2.5 admin-only hidden">حذف</th></tr></thead><tbody id="paymentsTableBody" class="divide-y"></tbody></table>
      </div>
    </section>

    <section id="tab-expenses" class="admin-only hidden space-y-4">
      <div class="flex justify-between items-center"><h2 class="font-extrabold text-lg">🧾 مصروفات البناية</h2><button onclick="openExpenseModal()" class="bg-red-600 text-white px-4 py-2 rounded-xl font-bold text-sm">+ تسجيل مصروف</button></div>
      <div class="bg-white rounded-2xl border p-4 shadow-sm overflow-x-auto">
        <table class="w-full text-sm text-right"><thead class="bg-gray-50 text-gray-600"><tr><th class="p-2.5">التاريخ</th><th class="p-2.5">البند</th><th class="p-2.5">التصنيف</th><th class="p-2.5">الوحدة</th><th class="p-2.5">المبلغ</th><th class="p-2.5">حذف</th></tr></thead><tbody id="expensesTableBody" class="divide-y"></tbody></table>
      </div>
    </section>
  </main>
</div>

<!-- Modals -->
<div id="unitModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="unitForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">إضافة / تعديل وحدة</h3><input type="hidden" id="unitId">
    <div><label class="text-xs font-bold">اسم / رقم الوحدة</label><input id="unitName" required class="w-full border rounded-xl p-2 mt-1" placeholder="شقة 101 أو سرير A - غرفة 2"></div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">النوع</label><select id="unitType" class="w-full border rounded-xl p-2 mt-1"><option value="apartment">شقة</option><option value="room">غرفة</option><option value="shop">محل</option><option value="hostel_bed">سرير هوستل</option></select></div>
      <div><label class="text-xs font-bold">نظام الحساب</label><select id="unitBilling" class="w-full border rounded-xl p-2 mt-1"><option value="monthly">شهري</option><option value="daily">يومي / بالليلة</option></select></div>
    </div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">السعر الافتراضي</label><input id="unitPrice" type="number" step="0.01" min="0" required class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">الدور / الطابق</label><input id="unitFloor" class="w-full border rounded-xl p-2 mt-1" placeholder="الأول / الأرضي"></div>
    </div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-blue-700 text-white py-2.5 rounded-xl font-bold">حفظ</button><button type="button" onclick="closeModal('unitModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="leaseModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4 overflow-y-auto">
  <form id="leaseForm" class="bg-white rounded-2xl max-w-lg w-full p-6 space-y-3 my-8">
    <h3 class="font-extrabold text-lg">تسجيل عميل / إقامة جديدة</h3>
    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">اختر الوحدة المتاحة</label><select id="leaseUnit" required onchange="onLeaseUnitChange()" class="w-full border rounded-xl p-2 mt-1"></select></div>
      <div><label class="text-xs font-bold">رقم السيريال (العقد / استمارة الهوستل)</label><input id="leaseSerial" class="w-full border rounded-xl p-2 mt-1" placeholder="مثلاً: 1025 أو H-045"></div>
    </div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">اسم العميل</label><input id="tenantName" required class="w-full border rounded-xl p-2 mt-1" placeholder="الاسم ثلاثي أو رباعي"></div>
      <div><label class="text-xs font-bold">رقم التليفون</label><input id="tenantPhone" class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">رقم البطاقة / الهوية / الباسبور</label><input id="tenantIdNum" class="w-full border rounded-xl p-2 mt-1" placeholder="رقم البطاقة أو الجواز"></div>
      <div><label class="text-xs font-bold">الجنسية</label><input id="tenantNat" class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div class="grid grid-cols-3 gap-2">
      <div><label class="text-xs font-bold">الإيجار</label><input id="leaseRent" type="number" step="0.01" min="0" required class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">التأمين</label><input id="leaseDeposit" type="number" step="0.01" min="0" value="0" class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">تاريخ الدخول</label><input id="leaseStart" type="date" required class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div id="dailyNightsBox" class="hidden grid grid-cols-2 gap-3 bg-blue-50 p-3 rounded-xl">
      <div><label class="text-xs font-bold">عدد الليالي</label><input id="leaseNights" type="number" min="1" value="1" class="w-full border rounded-xl p-2 mt-1 bg-white"></div>
      <div><label class="text-xs font-bold">دفعة مقدمة</label><input id="leaseAdvanceDaily" type="number" step="0.01" min="0" value="0" class="w-full border rounded-xl p-2 mt-1 bg-white"></div>
    </div>
    <div id="monthlyInitBox" class="bg-blue-50 p-3 rounded-xl space-y-2">
      <div class="grid grid-cols-2 gap-3">
        <div><label class="text-xs font-bold">تاريخ نهاية العقد (اختياري)</label><input id="leaseEndMonthly" type="date" class="w-full border rounded-xl p-2 mt-1 bg-white"></div>
        <div><label class="text-xs font-bold">دفعة مقدمة</label><input id="leaseAdvanceMonthly" type="number" step="0.01" min="0" value="0" class="w-full border rounded-xl p-2 mt-1 bg-white"></div>
      </div>
      <label class="flex items-center gap-2 text-xs font-bold"><input type="checkbox" id="chargeFirstMonth" checked> إضافة إيجار الشهر الحالي فوراً</label>
    </div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-blue-700 text-white py-2.5 rounded-xl font-bold">تأكيد التسكين</button><button type="button" onclick="closeModal('leaseModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="utilityModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="utilityForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">⚡ تحميل فاتورة كهرباء / مياه على مستأجر</h3>
    <div><label class="text-xs font-bold">الوحدة / العميل</label><select id="utilLeaseId" required class="w-full border rounded-xl p-2 mt-1"></select></div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">النوع</label><select id="utilType" class="w-full border rounded-xl p-2 mt-1"><option value="فاتورة كهرباء">⚡ كهرباء</option><option value="فاتورة مياه">💧 مياه</option><option value="فاتورة إنترنت">🌐 إنترنت</option><option value="فاتورة غاز/خدمات">🔥 غاز</option></select></div>
      <div><label class="text-xs font-bold">المبلغ</label><input id="utilAmount" type="number" step="0.01" min="0.01" required class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">قراءة عداد (اختياري)</label><input id="utilMeter" class="w-full border rounded-xl p-2 mt-1" placeholder="1200 إلى 1450"></div>
      <div><label class="text-xs font-bold">التاريخ</label><input id="utilDate" type="date" required class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-yellow-500 text-white py-2.5 rounded-xl font-bold">إضافة الفاتورة</button><button type="button" onclick="closeModal('utilityModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="extendModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="extendForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">➕ تمديد إقامة</h3><input type="hidden" id="extLeaseId"><div id="extLabel" class="text-sm font-bold text-blue-700"></div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">عدد الليالي</label><input id="extNights" type="number" min="1" value="1" oninput="calcExtendAmount()" class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">المبلغ</label><input id="extAmount" type="number" step="0.01" min="0.01" required class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div><label class="text-xs font-bold">تاريخ الخروج الجديد</label><input id="extNewDate" type="date" required class="w-full border rounded-xl p-2 mt-1"></div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-blue-700 text-white py-2.5 rounded-xl font-bold">تأكيد</button><button type="button" onclick="closeModal('extendModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="paymentModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="paymentForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">تحصيل دفعة</h3><input type="hidden" id="payLeaseId"><div id="payTenantLabel" class="text-sm font-bold text-blue-700"></div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">المبلغ</label><input id="payAmount" type="number" step="0.01" min="0.01" required class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">الطريقة</label><select id="payMethod" class="w-full border rounded-xl p-2 mt-1"><option value="cash">كاش</option><option value="bank_transfer">تحويل بنكي</option><option value="card">بطاقة</option></select></div>
    </div>
    <div><label class="text-xs font-bold">التاريخ</label><input id="payDate" type="date" required class="w-full border rounded-xl p-2 mt-1"></div>
    <div><label class="text-xs font-bold">ملاحظات</label><input id="payNotes" class="w-full border rounded-xl p-2 mt-1"></div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-green-600 text-white py-2.5 rounded-xl font-bold">حفظ الدفعة</button><button type="button" onclick="closeModal('paymentModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="chargeModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="chargeForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">إضافة مستحق إضافي</h3><input type="hidden" id="chgLeaseId">
    <div><label class="text-xs font-bold">الوصف</label><input id="chgTitle" required class="w-full border rounded-xl p-2 mt-1"></div>
    <div><label class="text-xs font-bold">المبلغ</label><input id="chgAmount" type="number" step="0.01" min="0.01" required class="w-full border rounded-xl p-2 mt-1"></div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-amber-600 text-white py-2.5 rounded-xl font-bold">إضافة</button><button type="button" onclick="closeModal('chargeModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<div id="expenseModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
  <form id="expenseForm" class="bg-white rounded-2xl max-w-md w-full p-6 space-y-3">
    <h3 class="font-extrabold text-lg">تسجيل مصروف</h3>
    <div><label class="text-xs font-bold">البند</label><input id="expTitle" required class="w-full border rounded-xl p-2 mt-1"></div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">التصنيف</label><select id="expCategory" class="w-full border rounded-xl p-2 mt-1"><option value="utilities">كهرباء / مياه / نت</option><option value="maintenance">صيانة</option><option value="salaries">رواتب</option><option value="supplies">مستلزمات</option><option value="other">أخرى</option></select></div>
      <div><label class="text-xs font-bold">الوحدة</label><select id="expUnit" class="w-full border rounded-xl p-2 mt-1"></select></div>
    </div>
    <div class="grid grid-cols-2 gap-3">
      <div><label class="text-xs font-bold">المبلغ</label><input id="expAmount" type="number" step="0.01" min="0.01" required class="w-full border rounded-xl p-2 mt-1"></div>
      <div><label class="text-xs font-bold">التاريخ</label><input id="expDate" type="date" required class="w-full border rounded-xl p-2 mt-1"></div>
    </div>
    <div class="flex gap-2 pt-2"><button type="submit" class="flex-1 bg-red-600 text-white py-2.5 rounded-xl font-bold">حفظ</button><button type="button" onclick="closeModal('expenseModal')" class="px-4 bg-gray-100 rounded-xl font-bold">إلغاء</button></div>
  </form>
</div>

<script>
const SUPABASE_URL='https://ftfaovuvutcgwxfpnmzo.supabase.co',SUPABASE_ANON_KEY='sb_publishable_FunLpTdOBdHNIwfzO42vmA_Bvv4rfUI',CURRENCY='ر.ع';
const sb=window.supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY);
let currentUser=null,currentRole='reception',state={units:[],tenants:[],leases:[],charges:[],payments:[],expenses:[]},currentUnitFilter='all',extendingLease=null;
const TYPE_LABELS={apartment:'شقة',room:'غرفة',shop:'محل',hostel_bed:'سرير هوستل'},STATUS_LABELS={available:'متاح',occupied:'مشغول',maintenance:'صيانة'},CAT_LABELS={maintenance:'صيانة',utilities:'كهرباء / مياه / نت',salaries:'رواتب',supplies:'مستلزمات',other:'أخرى'},PAY_LABELS={cash:'كاش',bank_transfer:'تحويل بنكي',card:'بطاقة'};
const esc=s=>String(s??'').replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
const fmt=n=>`${Number(n||0).toLocaleString('en-US',{minimumFractionDigits:0,maximumFractionDigits:2})} ${CURRENCY}`;
const todayStr=()=>{const d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;};
const addDays=(s,n)=>{const[y,m,d]=s.split('-').map(Number),dt=new Date(y,m-1,d+n);return `${dt.getFullYear()}-${String(dt.getMonth()+1).padStart(2,'0')}-${String(dt.getDate()).padStart(2,'0')}`;};
const diffDays=(a,b)=>{const[y1,m1,d1]=a.split('-').map(Number),[y2,m2,d2]=b.split('-').map(Number);return Math.round((new Date(y2,m2-1,d2)-new Date(y1,m1-1,d1))/86400000);};
const closeModal=id=>document.getElementById(id).classList.add('hidden');
const showScreen=id=>{['loginScreen','appScreen'].forEach(x=>document.getElementById(x).classList.add('hidden'));document.getElementById(id).classList.remove('hidden');};

async function initAuth(){const{data:{session}}=await sb.auth.getSession();if(session)await onSignedIn(session.user);else showScreen('loginScreen');}
document.getElementById('loginForm').addEventListener('submit',async e=>{
  e.preventDefault();const errEl=document.getElementById('loginError');errEl.classList.add('hidden');
  const{data,error}=await sb.auth.signInWithPassword({email:document.getElementById('loginEmail').value.trim(),password:document.getElementById('loginPassword').value});
  if(error){errEl.textContent='خطأ: '+error.message;errEl.classList.remove('hidden');return;}
  await onSignedIn(data.user);
});
async function onSignedIn(user){
  currentUser=user;
  const{data:prof,error:profErr}=await sb.from('profiles').select('role,full_name,is_active').eq('id',user.id).maybeSingle();
  if(profErr)alert('خطأ في الصلاحية: '+profErr.message);
  if(!prof||prof.is_active===false)alert(`الحساب (${user.email}) غير مفعّل!`);
  currentRole=prof?.role||'reception';
  document.getElementById('userEmailLabel').textContent=`(${user.email})`;
  const b=document.getElementById('userBadge');
  b.textContent=currentRole==='admin'?'👑 مدير النظام':'🛎️ موظف استقبال';
  b.className=currentRole==='admin'?'px-2 py-0.5 rounded-full font-bold bg-blue-100 text-blue-800':'px-2 py-0.5 rounded-full font-bold bg-emerald-100 text-emerald-800';
  document.querySelectorAll('.admin-only').forEach(el=>el.classList.toggle('hidden',currentRole!=='admin'));
  showScreen('appScreen');switchTab('dashboard');await loadAllData();
  sb.channel('building-live').on('postgres_changes',{event:'*',schema:'public',table:'units'},loadAllData).on('postgres_changes',{event:'*',schema:'public',table:'leases'},loadAllData).on('postgres_changes',{event:'*',schema:'public',table:'charges'},loadAllData).on('postgres_changes',{event:'*',schema:'public',table:'payments'},loadAllData).subscribe();
}
async function logout(){await sb.auth.signOut();location.reload();}
function switchTab(n){
  ['dashboard','units','leases','utilities','payments','expenses'].forEach(t=>{document.getElementById(`tab-${t}`).classList.add('hidden');document.getElementById(`tabBtn-${t}`).classList.remove('tab-active');});
  document.getElementById(`tab-${n}`).classList.remove('hidden');document.getElementById(`tabBtn-${n}`).classList.add('tab-active');
}
async function loadAllData(){
  const q=[sb.from('units').select('*').order('name'),sb.from('tenants').select('*').order('created_at',{ascending:false}),sb.from('leases').select('*').order('created_at',{ascending:false}),sb.from('charges').select('*').order('charge_date',{ascending:false}),sb.from('payments').select('*').order('payment_date',{ascending:false})];
  if(currentRole==='admin')q.push(sb.from('expenses').select('*').order('expense_date',{ascending:false}));
  const r=await Promise.all(q);
  state.units=r[0].data||[];state.tenants=r[1].data||[];state.leases=r[2].data||[];state.charges=r[3].data||[];state.payments=r[4].data||[];state.expenses=currentRole==='admin'?(r[5]?.data||[]):[];
  renderAll();
}
function getLeaseFinance(id){
  const due=state.charges.filter(c=>c.lease_id===id).reduce((s,c)=>s+Number(c.amount),0);
  const paid=state.payments.filter(p=>p.lease_id===id).reduce((s,p)=>s+Number(p.amount),0);
  return{due,paid,balance:due-paid};
}
function renderAll(){renderAlerts();renderDashboard();renderUnits(currentUnitFilter);renderLeases();renderUtilities();renderPaymentsAndArrears();if(currentRole==='admin')renderExpenses();}

function renderAlerts(){
  const today=todayStr(),alerts=[];
  state.leases.filter(l=>l.status==='active').forEach(l=>{
    const t=state.tenants.find(x=>x.id===l.tenant_id)||{},u=state.units.find(x=>x.id===l.unit_id)||{},fin=getLeaseFinance(l.id);
    if(l.end_date){
      const d=diffDays(today,l.end_date);
      if(d<0)alerts.push({p:1,badge:`🔴 انتهت مدته من ${Math.abs(d)} يوم (${l.end_date})`,cls:'bg-red-100 text-red-700',l,t,u,bal:fin.balance,ex:l.billing_cycle==='daily'?`متوقع: ${fmt(Math.abs(d)*l.rent_amount)}`:''});
      else if(d===0)alerts.push({p:2,badge:`🟠 يومه بيخلص النهاردة (${l.end_date})`,cls:'bg-orange-100 text-orange-700',l,t,u,bal:fin.balance,ex:''});
      else if((l.billing_cycle==='monthly'&&d<=15)||(l.billing_cycle==='daily'&&d===1))alerts.push({p:3,badge:`🟡 قرب ينتهي (باقي ${d} يوم)`,cls:'bg-yellow-100 text-yellow-800',l,t,u,bal:fin.balance,ex:''});
    }else if(fin.balance>0)alerts.push({p:4,badge:'⚠️ عليه متأخرات',cls:'bg-amber-100 text-amber-800',l,t,u,bal:fin.balance,ex:''});
  });
  const b=document.getElementById('alertCountBadge');b.textContent=alerts.length;b.classList.toggle('hidden',!alerts.length);
  const p=document.getElementById('alertsPanel'),el=document.getElementById('alertsList');
  document.getElementById('alertsSummaryText').textContent=alerts.length?`${alerts.length} تنبيه`:'كله تمام';
  if(!alerts.length){p.classList.replace('border-red-200','border-emerald-200');el.innerHTML='<div class="py-3 text-center text-emerald-700 font-bold">✅ لا توجد إقامات منتهية أو عقود متأخرة حالياً</div>';return;}
  p.classList.replace('border-emerald-200','border-red-200');
  el.innerHTML=alerts.sort((a,b)=>a.p-b.p).map(a=>`<div class="py-3 flex flex-wrap items-center justify-between gap-3"><div class="space-y-1"><div class="flex flex-wrap items-center gap-2"><span class="font-extrabold">${esc(a.t.full_name)}</span><span class="text-xs font-bold text-gray-500">(${esc(a.u.name)})</span>${a.l.serial_number?`<span class="text-xs bg-gray-100 px-2 py-0.5 rounded font-bold">📄 ${esc(a.l.serial_number)}</span>`:''}<span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${a.cls}">${a.badge}</span></div><div class="text-xs flex flex-wrap gap-3">${a.bal>0?`<span class="font-extrabold text-red-600">💰 عليه فلوس: ${fmt(a.bal)}</span>`:`<span class="font-bold text-emerald-600">✅ خالص</span>`}${a.ex?`<span class="text-amber-700 font-bold">• ${a.ex}</span>`:''}${a.t.phone?`<span>📞 ${esc(a.t.phone)}</span>`:''}</div></div><div class="flex gap-1.5 text-xs font-bold">${a.bal>0?`<button onclick="openPaymentModal('${a.l.id}',${a.bal})" class="px-3 py-1.5 bg-green-600 text-white rounded-lg">تحصيل</button>`:''}${a.l.billing_cycle==='daily'?`<button onclick="openExtendModal('${a.l.id}')" class="px-3 py-1.5 bg-blue-600 text-white rounded-lg">+ تمديد</button>`:''}<button onclick="endLease('${a.l.id}')" class="px-3 py-1.5 bg-gray-800 text-white rounded-lg">خروج</button></div></div>`).join('');
}

function renderDashboard(){
  document.getElementById('kpiOccupied').textContent=`${state.units.filter(u=>u.status==='occupied').length} / ${state.units.length}`;
  document.getElementById('kpiAvailable').textContent=state.units.filter(u=>u.status==='available').length;
  let tot=0;const arr=[];
  state.leases.filter(l=>l.status==='active').forEach(l=>{const f=getLeaseFinance(l.id);if(f.balance>0){tot+=f.balance;arr.push({l,t:state.tenants.find(x=>x.id===l.tenant_id),u:state.units.find(x=>x.id===l.unit_id),bal:f.balance});}});
  if(currentRole==='admin'){
    const rev=state.payments.reduce((s,p)=>s+Number(p.amount),0),exp=state.expenses.reduce((s,e)=>s+Number(e.amount),0);
    document.getElementById('kpiRevenue').textContent=fmt(rev);document.getElementById('kpiExpenses').textContent=fmt(exp);document.getElementById('kpiProfit').textContent=fmt(rev-exp);document.getElementById('kpiArrearsAdmin').textContent=fmt(tot);
  }
  document.getElementById('dashArrearsList').innerHTML=arr.length?arr.sort((a,b)=>b.bal-a.bal).map(x=>`<div class="py-2.5 flex items-center justify-between gap-2"><div><span class="font-bold">${esc(x.t?.full_name)}</span> <span class="text-xs text-gray-500">(${esc(x.u?.name)})</span></div><div class="flex items-center gap-2"><span class="font-extrabold text-amber-600">${fmt(x.bal)}</span><button onclick="openPaymentModal('${x.l.id}',${x.bal})" class="px-2.5 py-1 bg-green-600 text-white rounded-lg text-xs font-bold">تحصيل</button></div></div>`).join(''):'<div class="py-4 text-center text-gray-400">لا توجد متأخرات 🎉</div>';
}

function renderUnits(f='all'){
  currentUnitFilter=f;const list=f==='all'?state.units:state.units.filter(u=>u.unit_type===f);
  document.getElementById('unitsGrid').innerHTML=list.length?list.map(u=>{
    const al=state.leases.find(l=>l.unit_id===u.id&&l.status==='active'),t=al?state.tenants.find(x=>x.id===al.tenant_id):null;
    const sc=u.status==='available'?'bg-emerald-100 text-emerald-700':(u.status==='occupied'?'bg-blue-100 text-blue-700':'bg-gray-200 text-gray-700');
    return `<div class="bg-white rounded-2xl border p-4 shadow-sm flex flex-col justify-between gap-3"><div><div class="flex justify-between"><h3 class="font-extrabold">${esc(u.name)}</h3><span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${sc}">${STATUS_LABELS[u.status]}</span></div><div class="text-xs text-gray-500 mt-1">${TYPE_LABELS[u.unit_type]} • ${u.billing_cycle==='monthly'?'شهري':'يومي'} ${u.floor?'• '+esc(u.floor):''}</div><div class="text-sm font-bold mt-2">السعر: ${fmt(u.default_price)}</div>${t?`<div class="mt-2 text-xs bg-blue-50 text-blue-800 p-2 rounded-lg font-bold">النزيل: ${esc(t.full_name)}</div>`:''}</div>${currentRole==='admin'?`<div class="flex gap-2 pt-2 border-t text-xs font-bold"><button onclick="openUnitModal('${u.id}')" class="flex-1 py-1.5 bg-gray-100 rounded-lg">تعديل</button><button onclick="deleteRecord('units','${u.id}')" class="px-3 py-1.5 bg-red-50 text-red-600 rounded-lg">حذف</button></div>`:''}</div>`;
  }).join(''):'<div class="col-span-full text-center text-gray-400 py-8">لا توجد وحدات — اضغط (+ إضافة وحدة)</div>';
}

function renderLeases(){
  const q=(document.getElementById('leaseSearch').value||'').trim().toLowerCase();
  const flt=state.leases.filter(l=>{const t=state.tenants.find(x=>x.id===l.tenant_id),u=state.units.find(x=>x.id===l.unit_id);return `${t?.full_name||''} ${t?.phone||''} ${t?.id_number||''} ${l.serial_number||''} ${u?.name||''}`.toLowerCase().includes(q);});
  document.getElementById('leasesList').innerHTML=flt.length?flt.map(l=>{
    const t=state.tenants.find(x=>x.id===l.tenant_id)||{},u=state.units.find(x=>x.id===l.unit_id)||{},f=getLeaseFinance(l.id);
    return `<div class="bg-white rounded-2xl border p-4 shadow-sm flex flex-wrap justify-between items-center gap-4"><div class="space-y-1"><div class="flex flex-wrap items-center gap-2"><span class="font-extrabold text-base">${esc(t.full_name)}</span><span class="text-xs px-2 py-0.5 rounded-full font-bold ${l.status==='active'?'bg-green-100 text-green-700':'bg-gray-100 text-gray-600'}">${l.status==='active'?'نشط':'منتهي'}</span>${l.serial_number?`<span class="text-xs px-2 py-0.5 rounded-full font-bold bg-indigo-50 text-indigo-700">📄 سيريال: ${esc(l.serial_number)}</span>`:''}</div><div class="text-xs text-gray-500">الوحدة: <b>${esc(u.name)}</b> • 🪪 البطاقة: <b>${esc(t.id_number||'-')}</b> • 📞 ${esc(t.phone||'-')}</div><div class="text-xs text-gray-500">دخول: ${l.start_date} ${l.end_date?'• انتهاء: '+l.end_date:''} • ${fmt(l.rent_amount)} / ${l.billing_cycle==='monthly'?'شهر':'ليلة'}</div></div><div class="flex flex-wrap items-center gap-2 text-xs font-bold"><div class="px-3 py-1.5 rounded-xl ${f.balance>0?'bg-amber-50 text-amber-700':'bg-emerald-50 text-emerald-700'}">المتبقي: ${fmt(f.balance)}</div><button onclick="openPaymentModal('${l.id}',${Math.max(0,f.balance)})" class="px-3 py-2 bg-green-600 text-white rounded-xl">+ دفعة</button><button onclick="openUtilityModal('${l.id}')" class="px-3 py-2 bg-yellow-500 text-white rounded-xl">⚡ فاتورة</button>${l.status==='active'&&l.billing_cycle==='daily'?`<button onclick="openExtendModal('${l.id}')" class="px-3 py-2 bg-blue-600 text-white rounded-xl">+ تمديد</button>`:''}<button onclick="openChargeModal('${l.id}')" class="px-3 py-2 bg-amber-500 text-white rounded-xl">+ مستحق</button>${l.status==='active'?`<button onclick="endLease('${l.id}')" class="px-3 py-2 bg-gray-800 text-white rounded-xl">خروج</button>`:''}${currentRole==='admin'?`<button onclick="deleteRecord('leases','${l.id}')" class="px-3 py-2 bg-red-50 text-red-600 rounded-xl">حذف</button>`:''}</div></div>`;
  }).join(''):'<div class="text-center text-gray-400 py-8 bg-white rounded-2xl border">لا توجد عقود</div>';
}

function renderUtilities(){
  const uc=state.charges.filter(c=>/كهرباء|مياه|إنترنت|غاز/.test(c.title));
  document.getElementById('tenantUtilitiesBody').innerHTML=uc.length?uc.map(c=>{const l=state.leases.find(x=>x.id===c.lease_id),t=l?state.tenants.find(x=>x.id===l.tenant_id):null,u=l?state.units.find(x=>x.id===l.unit_id):null;return `<tr><td class="p-2.5">${c.charge_date}</td><td class="p-2.5 font-bold">${esc(t?.full_name||'-')} (${esc(u?.name||'-')})</td><td class="p-2.5">${esc(c.title)}</td><td class="p-2.5 text-amber-700 font-extrabold">${fmt(c.amount)}</td>${currentRole==='admin'?`<td class="p-2.5"><button onclick="deleteRecord('charges','${c.id}')" class="text-red-600 font-bold text-xs">حذف</button></td>`:''}</tr>`;}).join(''):'<tr><td colspan="5" class="p-4 text-center text-gray-400">لا توجد فواتير</td></tr>';
  if(currentRole==='admin'){
    const bu=state.expenses.filter(e=>e.category==='utilities');
    document.getElementById('buildingUtilitiesBody').innerHTML=bu.length?bu.map(e=>{const u=e.unit_id?state.units.find(x=>x.id===e.unit_id):null;return `<tr><td class="p-2.5">${e.expense_date}</td><td class="p-2.5 font-bold">${esc(e.title)}</td><td class="p-2.5">${u?esc(u.name):'عام'}</td><td class="p-2.5 text-red-600 font-extrabold">${fmt(e.amount)}</td><td class="p-2.5"><button onclick="deleteRecord('expenses','${e.id}')" class="text-red-600 font-bold text-xs">حذف</button></td></tr>`;}).join(''):'<tr><td colspan="5" class="p-4 text-center text-gray-400">لا توجد فواتير</td></tr>';
  }
}

function renderPaymentsAndArrears(){
  const act=state.leases.filter(l=>l.status==='active');
  document.getElementById('arrearsTableBody').innerHTML=act.length?act.map(l=>{const t=state.tenants.find(x=>x.id===l.tenant_id)||{},u=state.units.find(x=>x.id===l.unit_id)||{},f=getLeaseFinance(l.id);return `<tr><td class="p-2.5 font-bold">${esc(t.full_name)} ${l.serial_number?`<span class="text-xs text-indigo-600">(#${esc(l.serial_number)})</span>`:''}</td><td class="p-2.5">${esc(u.name)}</td><td class="p-2.5">${fmt(f.due)}</td><td class="p-2.5 text-green-600 font-bold">${fmt(f.paid)}</td><td class="p-2.5 font-extrabold ${f.balance>0?'text-amber-600':'text-gray-500'}">${fmt(f.balance)}</td><td class="p-2.5"><button onclick="openPaymentModal('${l.id}',${Math.max(0,f.balance)})" class="px-2.5 py-1 bg-green-600 text-white rounded-lg text-xs font-bold">تحصيل</button></td></tr>`;}).join(''):'<tr><td colspan="6" class="p-4 text-center text-gray-400">لا توجد عقود نشطة</td></tr>';
  document.getElementById('paymentsTableBody').innerHTML=state.payments.length?state.payments.map(p=>{const l=state.leases.find(x=>x.id===p.lease_id),t=l?state.tenants.find(x=>x.id===l.tenant_id):null,u=l?state.units.find(x=>x.id===l.unit_id):null;return `<tr><td class="p-2.5">${p.payment_date}</td><td class="p-2.5 font-bold">${esc(t?.full_name||'-')} (${esc(u?.name||'-')})</td><td class="p-2.5 text-green-700 font-extrabold">${fmt(p.amount)}</td><td class="p-2.5">${PAY_LABELS[p.payment_method]||p.payment_method}</td><td class="p-2.5 text-gray-500">${esc(p.notes)}</td>${currentRole==='admin'?`<td class="p-2.5"><button onclick="deleteRecord('payments','${p.id}')" class="text-red-600 font-bold text-xs">حذف</button></td>`:''}</tr>`;}).join(''):'<tr><td colspan="6" class="p-4 text-center text-gray-400">لا توجد دفعات</td></tr>';
}

function renderExpenses(){
  document.getElementById('expensesTableBody').innerHTML=state.expenses.length?state.expenses.map(e=>{const u=e.unit_id?state.units.find(x=>x.id===e.unit_id):null;return `<tr><td class="p-2.5">${e.expense_date}</td><td class="p-2.5 font-bold">${esc(e.title)}</td><td class="p-2.5">${CAT_LABELS[e.category]||e.category}</td><td class="p-2.5">${u?esc(u.name):'عام'}</td><td class="p-2.5 text-red-600 font-extrabold">${fmt(e.amount)}</td><td class="p-2.5"><button onclick="deleteRecord('expenses','${e.id}')" class="text-red-600 font-bold text-xs">حذف</button></td></tr>`;}).join(''):'<tr><td colspan="6" class="p-4 text-center text-gray-400">لا توجد مصروفات</td></tr>';
}

function openUnitModal(id=null){
  document.getElementById('unitForm').reset();document.getElementById('unitId').value=id||'';
  if(id){const u=state.units.find(x=>x.id===id);if(u){document.getElementById('unitName').value=u.name;document.getElementById('unitType').value=u.unit_type;document.getElementById('unitBilling').value=u.billing_cycle;document.getElementById('unitPrice').value=u.default_price;document.getElementById('unitFloor').value=u.floor||'';}}
  document.getElementById('unitModal').classList.remove('hidden');
}
document.getElementById('unitForm').addEventListener('submit',async e=>{
  e.preventDefault();const id=document.getElementById('unitId').value;
  const p={name:document.getElementById('unitName').value.trim(),unit_type:document.getElementById('unitType').value,billing_cycle:document.getElementById('unitBilling').value,default_price:Number(document.getElementById('unitPrice').value),floor:document.getElementById('unitFloor').value.trim()};
  const{error}=id?await sb.from('units').update(p).eq('id',id):await sb.from('units').insert(p);
  if(error)return alert('خطأ: '+error.message);closeModal('unitModal');await loadAllData();
});

function openLeaseModal(){
  if(!state.units.length){alert('أضف الوحدات أولاً!');openUnitModal();return;}
  const av=state.units.filter(u=>u.status==='available');if(!av.length)return alert('جميع الوحدات مشغولة حالياً!');
  document.getElementById('leaseForm').reset();document.getElementById('leaseStart').value=todayStr();
  document.getElementById('leaseUnit').innerHTML=av.map(u=>`<option value="${u.id}">${esc(u.name)} (${TYPE_LABELS[u.unit_type]} - ${fmt(u.default_price)})</option>`).join('');
  onLeaseUnitChange();document.getElementById('leaseModal').classList.remove('hidden');
}
function onLeaseUnitChange(){
  const u=state.units.find(x=>x.id===document.getElementById('leaseUnit').value);if(!u)return;
  document.getElementById('leaseRent').value=u.default_price;const d=u.billing_cycle==='daily';
  document.getElementById('dailyNightsBox').classList.toggle('hidden',!d);document.getElementById('monthlyInitBox').classList.toggle('hidden',d);
}
document.getElementById('leaseForm').addEventListener('submit',async e=>{
  e.preventDefault();const uid=document.getElementById('leaseUnit').value,u=state.units.find(x=>x.id===uid),rent=Number(document.getElementById('leaseRent').value),start=document.getElementById('leaseStart').value;
  const{data:t,error:te}=await sb.from('tenants').insert({full_name:document.getElementById('tenantName').value.trim(),phone:document.getElementById('tenantPhone').value.trim(),id_number:document.getElementById('tenantIdNum').value.trim(),nationality:document.getElementById('tenantNat').value.trim(),created_by:currentUser.id}).select().single();
  if(te)return alert('خطأ: '+te.message);
  const d=u.billing_cycle==='daily',nights=Number(document.getElementById('leaseNights').value||1),endDate=d?addDays(start,nights):(document.getElementById('leaseEndMonthly').value||null);
  const{data:l,error:le}=await sb.from('leases').insert({unit_id:uid,tenant_id:t.id,serial_number:document.getElementById('leaseSerial').value.trim(),billing_cycle:u.billing_cycle,rent_amount:rent,deposit_amount:Number(document.getElementById('leaseDeposit').value||0),start_date:start,end_date:endDate,created_by:currentUser.id}).select().single();
  if(le)return alert('خطأ: '+le.message);
  if(d){
    if(nights*rent>0)await sb.from('charges').insert({lease_id:l.id,title:`إقامة ${nights} ليلة`,amount:nights*rent,charge_date:start,created_by:currentUser.id});
    const adv=Number(document.getElementById('leaseAdvanceDaily').value||0);if(adv>0)await sb.from('payments').insert({lease_id:l.id,amount:adv,payment_date:start,notes:'دفعة مقدمة',created_by:currentUser.id});
  }else{
    if(document.getElementById('chargeFirstMonth').checked&&rent>0)await sb.from('charges').insert({lease_id:l.id,title:`إيجار ${start.slice(0,7)}`,amount:rent,charge_date:start,period_key:start.slice(0,7),created_by:currentUser.id});
    const adv=Number(document.getElementById('leaseAdvanceMonthly').value||0);if(adv>0)await sb.from('payments').insert({lease_id:l.id,amount:adv,payment_date:start,notes:'دفعة مقدمة',created_by:currentUser.id});
  }
  closeModal('leaseModal');await loadAllData();
});

function openUtilityModal(lid=null){
  const act=state.leases.filter(l=>l.status==='active');if(!act.length)return alert('لا توجد عقود نشطة!');
  document.getElementById('utilityForm').reset();document.getElementById('utilDate').value=todayStr();
  document.getElementById('utilLeaseId').innerHTML=act.map(l=>`<option value="${l.id}">${esc(state.units.find(x=>x.id===l.unit_id)?.name)} — ${esc(state.tenants.find(x=>x.id===l.tenant_id)?.full_name)}</option>`).join('');
  if(lid)document.getElementById('utilLeaseId').value=lid;document.getElementById('utilityModal').classList.remove('hidden');
}
document.getElementById('utilityForm').addEventListener('submit',async e=>{
  e.preventDefault();const m=document.getElementById('utilMeter').value.trim(),ty=document.getElementById('utilType').value;
  const{error}=await sb.from('charges').insert({lease_id:document.getElementById('utilLeaseId').value,title:m?`${ty} (${m})`:ty,amount:Number(document.getElementById('utilAmount').value),charge_date:document.getElementById('utilDate').value,created_by:currentUser.id});
  if(error)return alert('خطأ: '+error.message);closeModal('utilityModal');await loadAllData();
});

function openExtendModal(lid){
  extendingLease=state.leases.find(x=>x.id===lid);if(!extendingLease)return;
  const t=state.tenants.find(x=>x.id===extendingLease.tenant_id),u=state.units.find(x=>x.id===extendingLease.unit_id);
  document.getElementById('extLeaseId').value=lid;document.getElementById('extLabel').textContent=`${t?.full_name||''} (${u?.name||''})`;
  const od=diffDays(extendingLease.end_date||todayStr(),todayStr());document.getElementById('extNights').value=od>0?od:1;calcExtendAmount();
  document.getElementById('extendModal').classList.remove('hidden');
}
function calcExtendAmount(){
  if(!extendingLease)return;const n=Number(document.getElementById('extNights').value||1);
  document.getElementById('extAmount').value=n*Number(extendingLease.rent_amount);document.getElementById('extNewDate').value=addDays(extendingLease.end_date||todayStr(),n);
}
document.getElementById('extendForm').addEventListener('submit',async e=>{
  e.preventDefault();const lid=document.getElementById('extLeaseId').value,n=Number(document.getElementById('extNights').value||1);
  const{error}=await sb.from('charges').insert({lease_id:lid,title:`تمديد ${n} ليلة`,amount:Number(document.getElementById('extAmount').value),charge_date:todayStr(),created_by:currentUser.id});
  if(error)return alert('خطأ: '+error.message);await sb.rpc('extend_lease',{p_lease_id:lid,p_new_end_date:document.getElementById('extNewDate').value});
  closeModal('extendModal');await loadAllData();
});

async function endLease(lid){
  const f=getLeaseFinance(lid);if(!confirm(f.balance>0?`العميل عليه متأخرات (${fmt(f.balance)})! تأكيد الخروج؟`:'تأكيد تسجيل خروج النزيل؟'))return;
  const{error}=await sb.rpc('end_lease',{p_lease_id:lid,p_end_date:todayStr()});if(error)return alert('خطأ: '+error.message);await loadAllData();
}

function openPaymentModal(lid,sug=0){
  const l=state.leases.find(x=>x.id===lid),t=state.tenants.find(x=>x.id===l?.tenant_id);
  document.getElementById('paymentForm').reset();document.getElementById('payLeaseId').value=lid;document.getElementById('payTenantLabel').textContent=`العميل: ${t?.full_name||''}`;
  document.getElementById('payAmount').value=sug||'';document.getElementById('payDate').value=todayStr();document.getElementById('paymentModal').classList.remove('hidden');
}
document.getElementById('paymentForm').addEventListener('submit',async e=>{
  e.preventDefault();
  const{error}=await sb.from('payments').insert({lease_id:document.getElementById('payLeaseId').value,amount:Number(document.getElementById('payAmount').value),payment_method:document.getElementById('payMethod').value,payment_date:document.getElementById('payDate').value,notes:document.getElementById('payNotes').value.trim(),created_by:currentUser.id});
  if(error)return alert('خطأ: '+error.message);closeModal('paymentModal');await loadAllData();
});

function openChargeModal(lid){document.getElementById('chargeForm').reset();document.getElementById('chgLeaseId').value=lid;document.getElementById('chargeModal').classList.remove('hidden');}
document.getElementById('chargeForm').addEventListener('submit',async e=>{
  e.preventDefault();
  const{error}=await sb.from('charges').insert({lease_id:document.getElementById('chgLeaseId').value,title:document.getElementById('chgTitle').value.trim(),amount:Number(document.getElementById('chgAmount').value),charge_date:todayStr(),created_by:currentUser.id});
  if(error)return alert('خطأ: '+error.message);closeModal('chargeModal');await loadAllData();
});

function openExpenseModal(cat='utilities'){
  document.getElementById('expenseForm').reset();document.getElementById('expCategory').value=cat;document.getElementById('expDate').value=todayStr();
  document.getElementById('expUnit').innerHTML='<option value="">عام للبناية</option>'+state.units.map(u=>`<option value="${u.id}">${esc(u.name)}</option>`).join('');
  document.getElementById('expenseModal').classList.remove('hidden');
}
document.getElementById('expenseForm').addEventListener('submit',async e=>{
  e.preventDefault();
  const{error}=await sb.from('expenses').insert({title:document.getElementById('expTitle').value.trim(),category:document.getElementById('expCategory').value,unit_id:document.getElementById('expUnit').value||null,amount:Number(document.getElementById('expAmount').value),expense_date:document.getElementById('expDate').value,created_by:currentUser.id});
  if(error)return alert('خطأ: '+error.message);closeModal('expenseModal');await loadAllData();
});

async function generateMonthlyRents(){
  const ym=todayStr().slice(0,7);if(!confirm(`توليد إيجار شهر (${ym}) لجميع العقود النشطة؟`))return;let added=0;
  for(const l of state.leases.filter(x=>x.status==='active'&&x.billing_cycle==='monthly')){
    if(!state.charges.some(c=>c.lease_id===l.id&&c.period_key===ym)&&Number(l.rent_amount)>0){
      const{error}=await sb.from('charges').insert({lease_id:l.id,title:`إيجار شهر ${ym}`,amount:l.rent_amount,charge_date:todayStr(),period_key:ym,created_by:currentUser.id});
      if(!error)added++;
    }
  }
  alert(`تم توليد ${added} إيجار جديد`);await loadAllData();
}
async function deleteRecord(t,id){if(currentRole!=='admin'||!confirm('تأكيد الحذف نهائياً؟'))return;const{error}=await sb.from(t).delete().eq('id',id);if(error)return alert('خطأ: '+error.message);await loadAllData();}
initAuth();
</script>
</body>
</html>
