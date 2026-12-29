# Did lunch arrive faster? · الغدا وصل أسرع؟

A fictional sandwich shop in Cairo delivers ten lunches a day. Yesterday eight went nearby and two went far. The average was **21 minutes**. Today both routes are five minutes faster. Did the average fall, did it rise, or do you need one more fact?

تخيّل محل سندوتشات في القاهرة بيوصّل عشر طلبات كل يوم. امبارح ٨ طلبات راحوا قريب واتنين بعيد. المتوسط كان **٢١ دقيقة**. النهارده وفّر خمس دقايق في كل مشوار. المتوسط قلّ، زاد، ولّا لسه ناقصك معلومة؟

**For the group** · Share the play link or page 1 only. Open the data after the vote.

**لو هتلعبوا مع بعض** · شارك لينك اللعبة أو الصفحة الأولى بس. افتح البيانات بعد التصويت.

| | English | العربية |
| --- | --- | --- |
| Play | [Try the ten tickets](https://omarhamdy.com/tools/delivery/?src=github-class) | [حرّك العشر تذاكر](https://omarhamdy.com/ar/tools/delivery/?src=github-class) |
| Print | [Player sheet and teacher guide](class-en.pdf) | [ورقة اللعب ودليل الميسّر](class-ar.pdf) |
| Explore | [20 fictional orders](orders-en.csv) | [٢٠ طلب من محل خيالي](orders-ar.csv) |

## Two players and a pencil

Print single-sided. Give each pair only page 1. Start with eight near tickets and two far tickets on opposite sides of a pencil. Let each player vote before seeing today’s order counts. A player can ask for more information.

Ask each player to name one number they would check before deciding whether the team earned a bonus. Then open the teacher key below.

## اتنين وقلم

اطبع كل صفحة لوحدها وادّي كل اتنين الصفحة الأولى بس. حطّوا ٨ تذاكر للقريب على شمال القلم وتذكرتين للبعيد على يمينه. كل واحد يتوقّع لوحده. ينفع تقول إنك محتاج تعرف أكتر.

لو إنت المدير، إيه أول رقم هتطلب تشوفه قبل ما تقرّر المكافأة؟ اسمع إجابة كل واحد وبعدين افتح دليل الميسّر تحت.

## Plot the orders

Both CSVs describe the same orders. Choose **one** file and use the download button on its GitHub page. Each row is one order. Ticket codes identify orders. The final column gives minutes per order. All times and tickets are invented.

1. Open [CODAP](https://codap.concord.org/app/?v=3) in English. Create a new document and choose **File → Import → Local File**. Select the CSV. Check for 20 cases.
2. Choose **Graph**. Set the horizontal axis to **Minutes** and the vertical axis to **Day**. You can click the axis labels to select a column.
3. Open **Measure**. Select **Mean** under **Measures of Center** and turn on **Show Measure Labels**. Compare yesterday with today.
4. Read the **Route** column. Count the near orders on each day. How do the two stacks of points explain the change in the average?

الملفّين فيهم نفس الطلبات. نزّل ملف واحد بس. كل سطر طلب، وكود التذكرة بيميّز الطلب عن غيره. لو اخترت الملف العربي، حطّ **الدقائق** على المحور الأفقي و**اليوم** على الرأسي. اعرض المتوسط لكل يوم، وبعدين عدّ الطلبات القريبة في عمود **المشوار**. الفرق بين عدد الطلبات في كل مجموعة بيقولك إيه؟

<details>
<summary>Teacher key and a fresh challenge · الإجابة وتحدّي جديد</summary>

Keep the pencil still and move six tickets from near to far. Give near orders 10 minutes each and far orders 40. What changed for the customer? What changed for the team?

سيب القلم مكانه وانقل ٦ تذاكر من القريب للبعيد. احسب ١٠ دقايق لكل طلب قريب و٤٠ لكل طلب بعيد. إيه اللي اتغيّر للزبون؟ وإيه اللي اتغيّر لفريق التوصيل؟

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
