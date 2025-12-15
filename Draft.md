



body: Container(
width:200,
height: 200,
// margin:EdgeInsets.all(16),
// padding:EdgeInsets.symmetric(horizontal: 20, vertical: 10),
// padding: const EdgeInsets.only(
//   left: 20.0,   // Apply padding only to the left side
//   // top: 10.0,   // Uncomment to add top padding
//   // right: 30.0, // Uncomment to add right padding
//   // bottom: 5.0, // Uncomment to add bottom padding
// ),
// color:Colors.red, // if decoration is exist this must be inside it
// alignment:Alignment.centerLeft, // topLeft , topRight , topCenter ....
decoration:BoxDecoration(
// borderRadius: BorderRadius.circular(16),
// borderRadius: BorderRadius.only(
//   topLeft: Radius.circular(40),
//   bottomRight: Radius.circular(40),
// ),
// border: Border.all(color: Colors.white, width: 2),
// border:Border.only() // Learn Moer About
// boxShadow: [
//   BoxShadow(
//     blurRadius: 10,
//     offset: Offset(0, 4),
//     color: Colors.yellow
//   ),
// ],
// gradient: LinearGradient(
//   begin: Alignment.topLeft,
//   end: Alignment.bottomRight,
//   colors: [Colors.blue, Colors.indigo],
// ),
image: DecorationImage(
image: NetworkImage('https://images.unsplash.com/photo-1765249456442-f51badd803b4?q=80&w=735&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'),
fit: BoxFit.cover,
),
// color:Colors.red,
),
child:Text('Test Text'),
foregroundDecoration: BoxDecoration(
// gradient: LinearGradient(
//   colors: [Colors.transparent, Colors.black.withOpacity(0.7)],
//   begin: Alignment.topCenter,
//   end: Alignment.bottomCenter,
// ),
color: Colors.red.withOpacity(0.7),
borderRadius: BorderRadius.circular(12), // Can also apply border radius
),
// constraints: BoxConstraints(
//   minWidth: 100.0,
//   maxWidth: 200.0,
//   minHeight: 50.0,
//   maxHeight: 150.0,
// ),
// transform /// read more about
//clipBehavior: Clip.none, // .hardEdge, .antiAlias, .antiAliasWithSaveLayer
)



body: Row(
mainAxisAlignment:MainAxisAlignment.center, // spaceBetween , start , end , center , spaceAround , spaceEvenly / x-axis alignment
crossAxisAlignment: CrossAxisAlignment.center, // x-axis alignment
children: [
Container(width: 50,height: 50, color:Colors.amber),
Container(width: 50,height: 50, color:Colors.white),
Container(width: 50,height: 50, color:Colors.red),
Container(width: 50,height: 50, color:Colors.blue),
Container(width: 50,height: 50, color:Colors.purple),
Container(width: 50,height: 50, color:Colors.orange),
Container(width: 50,height: 50, color:Colors.green),
Container(width: 50,height: 50, color:Colors.indigo),
Container(width: 50,height: 50, color:Colors.cyan),
Container(width: 50,height: 50, color:Colors.yellow),
Container(width: 50,height: 50, color:Colors.red),
],
)

✅ ما هي؟ SingleChildScrollView
ودجت تسمح بتمرير (Scroll) لـ child واحد فقط (عادةً Column أو Row أو Container كبير).
✅ تستخدم في ماذا؟
لما عندك صفحة فيها عناصر ثابتة (مش لستة كبيرة وديناميكية) مثل:


فورم تسجيل


صفحة بروفايل


محتوى نص طويل


لما تخاف يصير Overflow في الأجهزة الصغيرة.


      home: SingleChildScrollView( // ودجت تسمح بتمرير (Scroll) لـ child واحد فقط (عادةً Column أو Row أو Container كبير).
        scrollDirection: Axis.vertical, // vertical , .horizontal
        padding:EdgeInsets.all(0),
        physics:BouncingScrollPhysics(), // نوع الحركة
        reverse:true,
        child:Container(
          height: 1200,
          width:1200,
          color:Colors.amber,
          padding:EdgeInsets.all(10),
          child:Text('Test',style: TextStyle(color:Colors.white))
        )
      ),


ودجت ترتيب أفقي/عمودي تلتف (wrap) تلقائيًا لما تخلص المساحة في السطر.
✅ تستخدم في ماذا؟
عرض Tags أو Chips.


أي عناصر حجمها غير ثابت مثل أزرار ديناميكية.

home: Container(
child: Wrap(
direction: Axis.horizontal,
spacing:10, //  المسافة بين العناصر في نفس السطر
runSpacing: 20, // المسافة بين الأسطر (الصفوف).
alignment: WrapAlignment.end, // محاذاة العناصر داخل السطر start , center , end , spaceBetween , spaceAround , spaceEvenly
runAlignment: WrapAlignment.end, // محاذاة الأسطر داخل العمود. start , center , end , spaceBetween , spaceAround , spaceEvenly
children:[
Container(width: 200,height:200, color:Colors.amber),
Container(width: 200,height:200, color:Colors.red),
Container(width: 200,height:200, color:Colors.black),
Container(width: 200,height:200, color:Colors.indigo),
Container(width: 200,height:200, color:Colors.purple),
]
),
),
