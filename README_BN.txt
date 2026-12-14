FundFlow Total Native Android Project

এটি Native Android WebView APK project source। অ্যাপের UI এবং CRM logic ফোনের ভেতরে bundled assets হিসেবে থাকবে; চালাতে ইন্টারনেট/Netlify প্রয়োজন হবে না। IndexedDB data Android WebView-এর app storage-এ থাকে।

APK তৈরি করার সহজ পথ (GitHub Actions):
1. GitHub-এ নতুন repository বানাও।
2. এই ZIP extract করে ভেতরের সব ফাইল repository-তে upload করো (root-এ settings.gradle ও app/ থাকতে হবে)।
3. Commit/push করো।
4. Repository > Actions > Build FundFlow APK workflow শেষ হওয়া পর্যন্ত অপেক্ষা করো।
5. Workflow run-এর নিচের Artifacts থেকে FundFlow-Total-debug-apk ডাউনলোড করো।
6. ZIP extract করে app-debug.apk ফোনে install করো। Android-এ "Install unknown apps" অনুমতি চাইতে পারে।

গুরুত্বপূর্ণ:
- এই পরিবেশে Android SDK/Gradle build toolchain নেই, তাই এখানে APK compile করা যায়নি।
- এই project build করলে debug APK তৈরি হবে; Play Store/release distribution-এর জন্য আলাদা signing দরকার।
- App-এর data local-only। App uninstall বা app data clear করলে data হারাতে পারে; নিয়মিত in-app JSON backup export করো।
- বাস্তব লেনদেনের আগে Excel-এর সঙ্গে test entries মিলিয়ে নেবে।
