<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بتيتي اسبورت | متجرك الرياضي الأول</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Cairo', sans-serif; }
    </style>
</head>
<body class="bg-gray-50">

    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <span class="text-2xl font-bold text-blue-600"     بتيتي اسبورت <span class="text-gray-800</span></span>
                </div>
                <div class="hidden md:flex space-x-8 space-x-reverse">
                    <a href="#home" class="text-gray-600 hover:text-blue-600">الرئيسية</a>
                    <a href="#products" class="text-gray-600 hover:text-blue-600">المنتجات</a>
                    <a href="#contact" class="text-gray-600 hover:text-blue-600">تواصل معنا</a>
                </div>
                <div class="flex items-center space-x-4 space-x-reverse">
                    <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">سلة التسوق</button>
                </div>
            </div>
        </div>
    </nav>

    <section id="home" class="relative bg-blue-900 text-white py-20">
        <div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-10 md:mb-0">
                <h1 class="text-4xl md:text-6xl font-bold mb-6">ارتقِ بأدائك الرياضي لأعلى مستوى</h1>
                <p class="text-xl mb-8 text-blue-100">أفضل المعدات الرياضية العالمية بين يديك. جودة، متانة، وأسعار تنافسية.</p>
                <a href="#products" class="bg-orange-500 text-white px-8 py-3 rounded-full text-lg font-semibold hover:bg-orange-600 transition">تطوّر الآن</a>
            </div>
            <div class="md:w-1/2">
                <img src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&q=80&w=600" alt="Gym Equipment" class="rounded-lg shadow-2xl">
            </div>
        </div>
    </section>

    <section id="products" class="py-20">
        <div class="max-w-7xl mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">أحدث المعدات الرياضية</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-xl transition">
                    <img src="https://images.unsplash.com/photo-1540497077202-7c8a3999166f?auto=format&fit=crop&q=80&w=400" alt="Dumbbells" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="font-bold text-xl mb-2">مجموعة أوزان احترافية</h3>
                        <p class="text-gray-600 mb-4">أوزان قابلة للتعديل تناسب جميع مستويات التدريب.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-blue-600 font-bold text-xl">ج.س 480</span>
                            <button class="border border-blue-600 text-blue-600 px-4 py-2 rounded hover:bg-blue-600 hover:text-white transition">أضف للسلة</button>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-xl transition">
                    <img src="https://images.unsplash.com/photo-1597452485669-2c7bb5fef90d?auto=format&fit=crop&q=80&w=400" alt="Treadmill" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="font-bold text-xl mb-2">جهاز سير كهربائي ذكي</h3>
                        <p class="text-gray-600 mb-4">شاشة LED، قياس نبضات القلب، و12 برنامج تدريبي.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-blue-600 font-bold text-xl">2,800 ج.س
                            <button class="border border-blue-600 text-blue-600 px-4 py-2 rounded hover:bg-blue-600 hover:text-white transition">أضف للسلة</button>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-xl transition">
                    <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&fit=crop&q=80&w=400" alt="Yoga Mat" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="font-bold text-xl mb-2">بساط يوغا فاخر</h3>
                        <p class="text-gray-600 mb-4">مانع للانزلاق، سمك 10 ملم لراحة قصوى للمفاصل.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-blue-600 font-bold text-xl">120.ج.س</span>
                            <button class="border border-blue-600 text-blue-600 px-4 py-2 rounded hover:bg-blue-600 hover:text-white transition">أضف للسلة</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="bg-gray-100 py-20">
        <div class="max-w-4xl mx-auto px-4 bg-white p-8 rounded-2xl shadow-lg">
            <h2 class="text-3xl font-bold text-center mb-8">تواصل معنا</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
                <div>
                    <h3 class="text-xl font-semibold mb-4">معلومات الاتصال</h3>
                    <p class="text-gray-600 mb-2">📍  ام درمان شارع الوادي </p>
                    <p class="text-gray-600 mb-2">📞 هاتف:0910850160class=""</p>
                    <p class="text-gray-600 mbclass="class="class="class="class="class="""""""-2">✉️ ايميل: mtzasmaylasmayl7@gmail.com</p>
                </div>
                <form class="space-y-4">
                    <input type="text" placeholder="الاسم الكامل" class="w-full p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <input type="email" placeholder="البريد الإلكتروني" class="w-full p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <textarea placeholder="رسالتك" class="w-full p-3 border rounded-lg h-32 focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
                    <button class="w-full bg-blue-600 text-white py-3 rounded-lg font-bold hover:bg-blue-700 transition">إرسال الطلب</button>
                </form>
            </div>
        </div>
    </section>

    <footer class="bg-gray-900 text-gray-400 py-8 text-center">
        <p>© 2026 جميع الحقوق محفوظة لمتجر  بتيتي اسبورت </p>
    </footer>

</body>
</html> f
