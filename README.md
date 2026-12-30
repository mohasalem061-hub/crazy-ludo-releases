# Crazy Ludo — releases

أرشيف نسخ لعبة **كريزي لودو** (Crazy Ludo) لأندرويد، وصفحة التحميل الرسمية.

- **صفحة التحميل:** https://mohasalem061-hub.github.io/crazy-ludo-releases/
- **آخر إصدار:** 3.4 (كود 304) · 37,665,773 بايت
- **تنزيل مباشر:** https://ludo-online.mohasalem061.workers.dev/dl/ludo-v3.4-b304.apk
- **اللعبة:** لودو · تعبان شقي · دومينو · بلياردو · هوكي — أونلاين مع أصحابك أو ضد الكمبيوتر. مجانية وبدون إعلانات.

## إزاي التحديث بيشتغل

التطبيق بيسأل سيرفر اللعبة على المانيفست:

```
GET https://ludo-online.mohasalem061.workers.dev/version
```

بيرجع `code · ver · date · size · sha256 · url · notes · patches`. التطبيق بيقارن `code` بالنسخة اللي عنده، وبعدين يا إما ينزّل **باتش دلتا** (`.ldp`) من `patches[<from_code>]`، يا إما ينزّل الـAPK الكامل من `url`. التطبيق بيقبل التحديث من دومين الوركر ده بس.

`version.json` في الريبو ده **مرآة** لنفس المانيفست: الوركر بيستخدمه لو الـKV فاضي، وصفحة التحميل بتستخدمه كـfallback تاني. التطبيق نفسه مش بيقراه.

## محتويات الريبو

| المسار | إيه ده |
| --- | --- |
| `docs/` | صفحة التحميل (GitHub Pages) |
| `ludo-v*.apk` | نسخ APK للأرشيف |
| `*.ldp` | باتشات التحديث الدلتا |
| `admin/` | أداة الإدارة (APK) + `admin-version.json` |
| `version.json` | مرآة المانيفست |
| `GAME.md` · `UPDATE-SYSTEM.md` | مراجع تقنية للعبة ونظام التحديث |

الكود المصدري مش في الريبو ده — ده أرشيف النسخ المنشورة.

الأصوات والموسيقى مضافة بمعرفة صاحب المشروع.

## Releases

كل نسخة ليها release فيه ملف الـAPK الكامل: https://github.com/mohasalem061-hub/crazy-ludo-releases/releases

## English

Official download page and APK archive for **Crazy Ludo**, an Android board-game collection (Ludo, Snake race, Dominoes, Pool, Hockey) made by one person in Egypt. Free, no ads.

The app checks `https://ludo-online.mohasalem061.workers.dev/version` for updates and accepts either a delta patch (`.ldp`) or the full APK. `version.json` in this repo mirrors that manifest (worker KV fallback and page fallback); the app does not read it.
