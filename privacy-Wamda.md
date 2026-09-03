
[9/3/2026 11:08 PM] سندأونلاين: أواجه مشكلة في عرض صور الحالات لأن كود الرفع يقوم بإنشاء مجلد فرعي داخل مجلد 'stories' الرئيسي في سوبابيس، مما يجعل المسار غير صحيح.

أريدك أن تقوم بتعديل دالة رفع الحالة (Story Upload Logic) في تطبيق الفلاتر بحيث:
1. يتم تحديد مسار الرفع (Path) بدقة ليكون داخل مجلد 'stories' مباشرة، دون إضافة أي مجلدات فرعية أخرى (مثل مجلد id المستخدم أو غيره) في بداية المسار.
2. يجب أن يتم بناء المسار بحيث يكون اسم الملف فقط مسبوقاً باسم الـ bucket:
   final path = 'story_${DateTime.now().millisecondsSinceEpoch}.jpg'; // أو أي اسم ملف فريد آخر
3. التأكد من أن الرفع يتم باستخدام الأمر:
   await supabase.storage.from('stories').upload(path, file);
4. التأكد من جلب الرابط العام الصحيح بعد الرفع وعرضه باستخدام Image.network عبر الرابط النهائي المبسط.

قم بتصحيح منطق بناء المسار في كود الرفع لضمان عمل الصور بشكل سليم.
[9/3/2026 11:14 PM] سندأونلاين: Privacy Policy - Wamda App

Wamda takes your privacy seriously. To better protect your privacy we provide this privacy policy notice explaining the way your personal information is collected and used.

Collection of Routine Information
This app tracks basic information about its users. This information includes, but is not limited to, IP addresses, app details, timestamps, and referring pages. None of this information can personally identify specific users to this app. The information is tracked for routine administration, chat synchronization, and maintenance purposes.

Messaging, Media, and Stories
* Messages and Content: Chat messages, multimedia files, and shared attachments are securely stored using cloud storage buckets (such as chat-media) to ensure instant delivery and real-time synchronization between chat participants and groups.
* Stories: User-uploaded status updates and images are stored in dedicated cloud buckets (such as stories) with appropriate security and access policies to allow seamless and private sharing.

Cookies and Session Storage
Where necessary, this app uses local storage and cookies to store information about a user’s preferences and session history in order to better serve the user, manage authentication credentials securely using standard hashing, and present customized content within chat and social features.

Advertisement and Other Third Parties
Advertising partners and other third parties may use cookies, scripts, and/or web beacons to track user activities on this app in order to display advertisements and other useful information. Such tracking is done directly by the third parties through their own servers and is subject to their own privacy policies. This app has no access or control over these cookies, scripts, and/or web beacons that may be used by third parties. Learn how to opt out of Google’s cookie usage at http://www.google.com/privacy_ads.html.

Links to Third Party Websites
We have included links on this app for your use and reference. We are not responsible for the privacy policies on these websites. You should be aware that the privacy policies of these websites may differ from our own.

Security
The security of your personal information is important to us, but remember that no method of transmission over the Internet, or method of electronic storage, is 100% secure. While we strive to use commercially acceptable means and modern encryption standards to protect your personal information, we cannot guarantee its absolute security.

Changes To This Privacy Policy
This Privacy Policy is effective as of September 2026 and will remain in effect except with respect to any changes in its provisions in the future, which will be in effect immediately after being posted on this page. We reserve the right to update or change our Privacy Policy at any time and you should check this Privacy Policy periodically. If we make any material changes to this Privacy Policy, we will notify you either through the email address you have provided us, or by placing a prominent notice on our app.

Contact Information
For any questions or concerns regarding the privacy policy, please send us an email to shukri733822@gmail.com.
