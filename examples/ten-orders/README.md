# Did lunch arrive faster? · الغدا وصل أسرع؟

A fictional sandwich shop in Cairo sends out ten lunch orders a day. Both routes get five minutes faster. Can the daily average go **up**? Make a prediction before opening the order list.

محل سندوتشات في القاهرة بيوصّل عشر طلبات كل يوم. وفّر خمس دقايق في المشوار القريب وخمس دقايق في المشوار البعيد. ممكن متوسط وقت التوصيل **يزيد**؟ اختار إجابتك قبل ما تبص على الطلبات.

| | English | العربية |
| --- | --- | --- |
| Play | [Try the ten tickets](https://omarhamdy.com/tools/delivery/?src=github-class) | [حرّك العشر تذاكر](https://omarhamdy.com/ar/tools/delivery/?src=github-class) |
| Print | [Player sheet and teacher guide](class-en.pdf) | [ورقة اللعب ودليل الميسّر](class-ar.pdf) |
| Explore | [20 fictional orders](orders-en.csv) | [٢٠ طلب من محل خيالي](orders-ar.csv) |

## Two players and a pencil

Print single-sided. Give each pair only page 1. Start with eight near tickets and two far tickets on opposite sides of a pencil. Let each player vote before seeing today’s order counts. A player can ask for more information.

Then keep the pencil still and move six tickets from near to far. How long did the average customer wait? What changed for the team? If you were the manager, which numbers would you want before giving a bonus?

## اتنين وقلم

اطبع كل صفحة لوحدها وادّي كل اتنين الصفحة الأولى بس. حطّوا ٨ تذاكر للقريب على شمال القلم وتذكرتين للبعيد على يمينه. كل واحد يتوقّع لوحده. ينفع تقول إنك محتاج تعرف أكتر.

سيب القلم مكانه وانقل ٦ تذاكر من القريب للبعيد. إيه اللي اتغيّر للزبون؟ وإيه اللي اتغيّر لفريق التوصيل؟ لو إنت المدير، هتطلب تشوف أنهي أرقام قبل ما تقرّر المكافأة؟

## Plot the orders

Both CSVs describe the same orders. Choose **one** file and use the download button on its GitHub page. Each row is one order. Ticket codes identify orders. The final column gives minutes per order. All times and tickets are invented.

1. Open [CODAP](https://codap.concord.org/app/?v=3) in English. Create a new document and choose **File → Import → Local File**. Select the CSV. Check for 20 cases.
2. Choose **Graph**. Set the horizontal axis to **Minutes** and the vertical axis to **Day**. You can click the axis labels to select a column.
3. Open **Measure**. Select **Mean** under **Measures of Center** and turn on **Show Measure Labels**. Compare yesterday with today.
4. Read the **Route** column. Count the near orders on each day. How do the two stacks of points explain the change in the average?

الملفّين فيهم نفس الطلبات. نزّل ملف واحد بس. كل سطر طلب، وكود التذكرة بيميّز الطلب عن غيره. لو اخترت الملف العربي، حطّ **الدقائق** على المحور الأفقي و**اليوم** على الرأسي. اعرض المتوسط لكل يوم، وبعدين عدّ الطلبات القريبة في عمود **المشوار**. الفرق بين عدد الطلبات في كل مجموعة بيقولك إيه؟

<details>
<summary>Teacher key and a fresh challenge · الإجابة وتحدّي جديد</summary>

| Day | Near | Far | Total time | Mean |
| --- | --- | --- | ---: | ---: |
| Yesterday | 8 × 15 | 2 × 45 | 210 min | 21 min |
| Today | 2 × 10 | 8 × 40 | 340 min | 34 min |
| Today’s times with yesterday’s counts | 8 × 10 | 2 × 40 | 160 min | 16 min |

The third row reuses yesterday’s counts to isolate the effect of faster trips. A far order costs 30 more minutes than a near one. With ten orders, moving one ticket from near to far adds 3 minutes to the daily average. Six moves add 18 minutes. Saving five minutes on each route brings the net rise to 13.

**How few far orders would take today above 21 minutes?** Three give 19 minutes. Four give 22. Ask the group to show the first split that crosses the line.

السطر التالت تجربة بنفس تقسيمة امبارح. كل ما تنقل تذكرة من القريب للبعيد، بتزوّد المجموع ٣٠ دقيقة. على عشر طلبات، المتوسط بيزيد ٣ دقايق. ست نقلات زوّدوه ١٨ دقيقة. اطرح الخمس دقايق اللي الفريق وفّرها، تلاقي المتوسط زاد ١٣ دقيقة.

**إيه أقل عدد طلبات بعيدة يخلّي متوسط النهارده أعلى من ٢١ دقيقة؟** تلاتة يخلّوه ١٩ دقيقة. أربعة يخلّوه ٢٢ دقيقة.

</details>

Created for Omar Hamdy’s bilingual teaching collection with AI assistance. The files contain no customer records.
