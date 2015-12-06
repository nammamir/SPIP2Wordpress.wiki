<div dir="rtl">														<p>یکی از کارهای طاقت‌فرسایی که وقتم رو برای مدت زیادی گرفت، مهاجرت کردن از تارنمای مبتنی بر SPIP بوده. شاید یه دلیل خیلی ساده‌اش اینه که اسپیپ رو یه تیم فرانسوی نوشته و با تاکید زیاد فرانسوی‌ها بر زبانشون سخت بشه جوابی برای پرسش‌ها پیدا کرد.</p>
<p>چند ماه پیش یه تارنمای مبتنی بر اسپیپ با چند-ده-هزار مقاله رو منتقل کردم به وردپرس. انتقال داده‌ها اون‌قدر سخت نیست به ویژه اگه کسی بتونه منطق پایگاه داده‌ی اسپیپ به عنوان پایگاه داده‌ی مبدا و وردپرس، جوملا، دروپال یا &#8230; رو به عنوان پایگاه داده‌ی قصد خوب درک کنه. مشکل بزرگ من در آن پروژه این بود که چه طور نوشته‌ها را نمایش بدهم که هیچ خطای ۴۰۴ دریافت نکنم. مسئله ساده بود: وقتی هسته‌ی یک تارنما (این‌جا اسپیپ) به هسته‌ای دیگر تغییر پیدا می‌کند (این‌جا وردپرس) شکل نمایش داده‌ها در خروجی نیز تغییر می‌کند. برای مثال پیوند زیر، خروجی است از یک نوشته در اسپیپ بدون فعال بودن SEF برای پیوند‌ها. در این پیوند ۱۱۰ شناسه‌ی مقاله است.</p>
<p style="direction:ltr;">http://www.spip-site.com/spip.php?article110</p>
<p>و پیوند‌های زیر می‌توانند مربوط به صفحه () یا نوشته‌ای () در وردپرس باشند که شناسه‌ی آن ۱۱۰ است. دقت کنید که در وردپرس شناسه‌های نوشته و صفحه از یک ترتیب استفاده می‌کنند و از نظر ساختاری در پایگاه داده‌ها تفاوتی بین آن‌ها وجود ندارد.</p>
<p style="direction:ltr;">http://www.wordpress-site.com/?page_id=110</p>
<p style="direction:ltr;">http://www.wordpress-site.com/?p=110</p>
<p>پس متوجه شدیم که برای ایجاد ارتباط بین نوشته‌های اسپیپ و وردپرس بهتر است که ربط بین شناسه‌ی نوشته‌ها در هر دو پایگاه داده‌ها حفظ شود. پیش از بحث در مورد ساختار پیوند و شیوه‌ی حل آن به مسئله‌ی انتقال نوشته‌ها بپردازیم.</p>
<p>برای این کار لازم است که ستون‌های یکسان در هر دو پایگاه داده‌ها را پیدا کنیم و موقع انتقال داده‌ها، ستون‌های نظیر را مشخص کنیم و داده‌ها را از ستون نظیر در پایگاه داده‌ی مبدا به ستون نظیر در پایگاه داده‌ی مقصد منتقل کنیم.</p>
<p>جدول زیر ارتباط را نشان می‌دهد:</p>
<table style="width: 100%;">
<tbody>
<tr style="text-align: center;">
<td colspan="2">WordPress</td>
<td colspan="2">SPIP</td>
<td rowspan="2">توضیح</td>
</tr>
<tr style="text-align: center;">
<td>Table</td>
<td>Field</td>
<td>Table</td>
<td>Field</td>
</tr>
<tr>
<td rowspan="2">wp_terms</td>
<td>term_id</td>
<td rowspan="2">spip_rubriques</td>
<td>id_rubrique</td>
<td></td>
</tr>
<tr>
<td>name</td>
<td>titre</td>
<td></td>
</tr>
<tr>
<td rowspan="7">wp_posts</td>
<td>ID</td>
<td rowspan="7">spip_articles</td>
<td>id_article</td>
<td></td>
</tr>
<tr>
<td>post_title</td>
<td>titre</td>
<td></td>
</tr>
<tr>
<td>-N/A-</td>
<td>surtitre</td>
<td><a title="اضافه کردن روتیتر و زیرتیتر در وردپرس" href="http://blog.namnam.ir/%d8%a7%d8%b6%d8%a7%d9%81%d9%87-%da%a9%d8%b1%d8%af%d9%86-%d8%b1%d9%88%d8%aa%db%8c%d8%aa%d8%b1-%d9%88-%d8%b2%db%8c%d8%b1%d8%aa%db%8c%d8%aa%d8%b1-%d8%af%d8%b1-%d9%88%d8%b1%d8%af%d9%be%d8%b1%d8%b3/">این مقاله را بخوانید</a></td>
</tr>
<tr>
<td>-N/A-</td>
<td>soustitre</td>
<td><a title="اضافه کردن روتیتر و زیرتیتر در وردپرس" href="http://blog.namnam.ir/%d8%a7%d8%b6%d8%a7%d9%81%d9%87-%da%a9%d8%b1%d8%af%d9%86-%d8%b1%d9%88%d8%aa%db%8c%d8%aa%d8%b1-%d9%88-%d8%b2%db%8c%d8%b1%d8%aa%db%8c%d8%aa%d8%b1-%d8%af%d8%b1-%d9%88%d8%b1%d8%af%d9%be%d8%b1%d8%b3/">این مقاله را بخوانید</a></td>
</tr>
<tr>
<td>post_content</td>
<td>texte</td>
<td></td>
</tr>
<tr>
<td>post_date</td>
<td>date</td>
<td></td>
</tr>
<tr>
<td>post_type</td>
<td>-N/A-</td>
<td>باید بین دو حالت post یا page باشد</td>
</tr>
<tr>
<td rowspan="4">wp_users</td>
<td>ID</td>
<td rowspan="4">spip_auteurs</td>
<td>id_auteur</td>
<td></td>
</tr>
<tr>
<td>user_email</td>
<td>email</td>
<td></td>
</tr>
<tr>
<td>user_login</td>
<td>login</td>
<td></td>
</tr>
<tr>
<td>user_pass</td>
<td>pass</td>
<td></td>
</tr>
<tr>
<td>wp_posts</td>
<td>post_author</td>
<td>spip_auteurs_articles</td>
<td>post_author</td>
<td></td>
</tr>
<tr>
<td>wp_term_relationships</td>
<td>term_taxonomy_id</td>
<td>spip_articles</td>
<td>id_rubrique</td>
<td>باید object_id که شناسه‌ی نوشته یا دسته یا غیره است را به term_taxonomy_id وصل کرد</td>
</tr>
<tr>
<td>wp_term_taxonomy</td>
<td>paremt</td>
<td>spip_rubriques</td>
<td>id_parent</td>
<td></td>
</tr>
</tbody>
</table>
<p>حالا باید دنبال راه حلی باشیم که بتوان داده‌ها را به این ترتیب وارد کرد. برای این کار من از پایگاه داده‌های اسپیپ سه جدول spip_rubriques و spip_articles و spip_auteurs_articles و spip_auteurs را export می‌کنم و در پایگاه داده‌های وردپرس import می‌کنم.</p>
<p>حال با استفاده از دستورهای زیر</p>
</div>
`INSERT INTO wp_posts (ID, post_title, post_content, post_date, post_type, post_author)`
`SELECT id_article, titre, texte, date, &#8216;post&#8217;, &#8216;1&#8217;`
`FROM spip_articles`
<div dir="rtl">
<p>تا این‌جا نوشته‌ها به پایگاه داده‌ی جدید منتقل شدند. حال باید آن‌ها را در دسته‌ی () خود جای داد. برای این کار من دست‌ها را به صورت دستی ساختم. همان طور که در عکس‌های زیر می‌بینید، ربط بین دسته‌ها در اسپیپ و وردپرس مشخص شده است. کافی است در دستور زیر به جای A در خط دوم شناسه‌ی دسته که در جدول wp_term_taxonomy آمده بگذارید و به جای B شناسه‌ی بخش اسپیپ را بگذارید.</p>
</div>
`INSERT INTO wp_term_relationships (object_id, term_taxonomy_id, term_order)`

`SELECT id_article, &#8216;A&#8217; , &#8216;0&#8217;`
`FROM spip_articles`
`Where spip_articles.id_rubrique = &#8216;B&#8217;`
<div dir="rtl">
<p>در حال حاضر نوشته‌ها منتقل شده‌اند، حال مسئله‌ی بعدی درست کردن عکس‌های نوشته است. برای این کار پوشه‌ی IMG مربوط به اسپیپ را به پوشه‌ی root مربوط به وردپرس منتقل کنید. مرحله‌ی بعدی درست کردن پیوند عکس‌هاست.</p>
<p>منبع‌ها: <a href="http://www.spip.net/en_article4939.html" target="_blank">۱</a> و <a href="http://stackoverflow.com/questions/7482443/how-to-copy-data-from-one-table-to-another-new-table-in-mysql" target="_blank">۲</a></p></div>