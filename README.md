Last updated: 2026-12-06

# مكتبة asyncio للغة APL

كلمات عربية إضافية للغة APL (asyncio).

## التثبيت

```
عمار مكتبة تحميل asyncio
```

أو من داخل مشروعك:

```apl
استورد asyncio
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `غير_متزامن` | `async with` | دالة |
| `أنشئ_مهمة` | `asyncio.create_task` | دالة |
| `شغل_تزامن` | `asyncio.run` | دالة |
| `انتظر` | `asyncio.wait` | دالة |
| `انتظر_أي` | `asyncio.wait_for` | دالة |
| `اجمع` | `asyncio.gather` | دالة |
| `نوم` | `asyncio.sleep` | دالة |
| `حلقة` | `asyncio.get_event_loop` | دالة |
| `حلقة_جديدة` | `asyncio.new_event_loop` | دالة |
| `اجعل_حلقة` | `asyncio.set_event_loop` | دالة |
| `مهمة_تزامن` | `asyncio.Task` | دالة |
| `حالة_مهمة` | `task.done` | دالة |
| `نتيجة_مهمة` | `task.result` | دالة |
| `استثناء_مهمة` | `task.exception` | دالة |
| `أضف_استدعاء` | `task.add_done_callback` | دالة |
| `أزل_استدعاء` | `task.remove_done_callback` | دالة |
| `مكدس_مهمة` | `task.print_stack` | دالة |
| `اسم_مهمة` | `task.get_name` | دالة |
| `ضع_اسم` | `task.set_name` | دالة |
| `Coroutine_مهمة` | `task.get_coro` | دالة |
| `قفل` | `asyncio.Lock` | دالة |
| `امتلك` | `lock.acquire` | دالة |
| `أطلق` | `lock.release` | دالة |
| `إشارة` | `asyncio.Semaphore` | دالة |
| `امتلك_إشارة` | `semaphore.acquire` | دالة |
| `أطلق_إشارة` | `semaphore.release` | دالة |
| `حدث_تزامن` | `asyncio.Event` | دالة |
| `انتظر_حدث` | `event.wait` | دالة |
| `أطلق_حدث` | `event.set` | دالة |
| `امسح_حدث` | `event.clear` | دالة |
| `طابور` | `asyncio.Queue` | دالة |
| `ضع_في_طابور` | `queue.put` | دالة |
| `احصل_من_طابور` | `queue.get` | دالة |
| `تأكد_طابور` | `queue.task_done` | دالة |
| `انضم_طابور` | `queue.join` | دالة |
| `حجم_طابور` | `queue.qsize` | دالة |
| `طابور_فارغ` | `queue.empty` | دالة |
| `طابور_ممتلئ` | `queue.full` | دالة |
| `ضع_الآن` | `queue.put_nowait` | دالة |
| `احصل_الآن` | `queue.get_nowait` | دالة |
| `شرط` | `asyncio.Condition` | دالة |
| `انتظر_شرط` | `condition.wait` | دالة |
| `أبلغ_شرط` | `condition.notify` | دالة |
| `أبلغ_الكل` | `condition.notify_all` | دالة |
| `مجرى` | `asyncio.StreamReader` | دالة |
| `اتصال_تزامن` | `asyncio.StreamWriter` | دالة |
| `اكتب_مجرى` | `writer.write` | دالة |
| `فرغ_مجرى` | `writer.drain` | دالة |
| `أغلق_مجرى` | `writer.close` | دالة |
| `انتظر_إغلاق` | `writer.wait_closed` | دالة |
| `هل_مغلق` | `writer.is_closing` | دالة |
| `عنوان_مجرى` | `writer.get_extra_info` | دالة |
| `منفذ_مجرى` | `writer.get_extra_info` | دالة |
| `قابس_مجرى` | `writer.get_extra_info` | دالة |
| `أضف_إشارة` | `loop.add_signal_handler` | دالة |
| `أزل_إشارة` | `loop.remove_signal_handler` | دالة |
| `إشارة_إنهاء` | `signal.SIGINT` | دالة |
| `إشارة_قتل` | `signal.SIGTERM` | دالة |
| `أنشئ_عملية` | `asyncio.create_subprocess_exec` | دالة |
| `أنشئ_عملية_قشرة` | `asyncio.create_subprocess_shell` | دالة |
| `انتظر_عملية` | `process.wait` | دالة |
| `تواصل_عملية` | `process.communicate` | دالة |
| `أرسل_إشارة_عملية` | `process.send_signal` | دالة |
| `اقتل_عملية` | `process.kill` | دالة |
| `انتهت_عملية` | `process.returncode` | دالة |
| `خطأ_معياري` | `process.stderr` | دالة |
| `خرج_معياري` | `process.stdout` | دالة |
| `دخل_معياري` | `process.stdin` | دالة |
| `اكتب_لعملية` | `process.stdin.write` | دالة |
| `مهلة_تزامن` | `asyncio.timeout` | دالة |
| `داخل_مهلة` | `async with asyncio.timeout` | دالة |
| `ألغى` | `asyncio.CancelledError` | دالة |
| `مهام_مكتملة` | `done` | دالة |
| `مهام_معلقة` | `pending` | دالة |
| `قياس_وقت` | `asyncio.get_event_loop().time` | دالة |
| `وقت_حلقة` | `loop.time` | دالة |
| `أنشئ_مستقبل` | `loop.create_future` | دالة |
| `مستقبل_مكتمل` | `future.done` | دالة |
| `مستقبل_ملغى` | `future.cancelled` | دالة |
| `نتيجة_مستقبل` | `future.result` | دالة |
| `استثناء_مستقبل` | `future.exception` | دالة |
| `ضع_نتيجة` | `future.set_result` | دالة |
| `ضع_استثناء` | `future.set_exception` | دالة |
| `أضف_مستقبل` | `future.add_done_callback` | دالة |
| `أزل_مستقبل` | `future.remove_done_callback` | دالة |
| `أنشئ_خادم` | `asyncio.start_server` | دالة |
| `أغلق_خادم` | `server.close` | دالة |
| `انتظر_خادم` | `server.serve_forever` | دالة |
| `أغلق_اتصالات` | `server.close_clients` | دالة |
| `افتح_اتصال` | `asyncio.open_connection` | دالة |
| `أغلق_اتصال_تزامن` | `writer.close` | دالة |
| `اكتب_اتصال` | `writer.write` | دالة |
| `اقرأ_اتصال` | `reader.read` | دالة |
| `اقرأ_سطر` | `reader.readline` | دالة |
| `اقرأ_كل` | `reader.readexactly` | دالة |
| `استثناء_تزامن` | `Exception` | دالة |
| `ألقى_استثناء` | `raise` | دالة |
| `حاول_تزامن` | `try` | دالة |
| `إلا` | `except` | دالة |
| `أخيرا_تزامن` | `finally` | دالة |
| `ضمني_تزامن` | `async with` | دالة |
| `ألغى_مهمة` | `asyncio.Task.cancel` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `asyncio_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
