Last updated: 2026-12-07

# مكتبة flup_py3 للغة APL

مكتبة flup للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `flup`.

## التثبيت

```
عمار مكتبة تحميل flup_py3
```

أو من داخل مشروعك:

```apl
استورد flup
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `flup`، فلازم تكون متسطبة:

```
pip install flup-py3
```

## الكلمات اللي بتضيفها

**221 عنصراً عربياً** (الدوال: 143، الثوابت: 78).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فلوب_سيرفير_اجب_WSGI_سيرفير` | `flup.server.ajp.WSGIServer` | دالة |
| `فلوب_سيرفير_اجب_WSGI_سيرفير_شغّل` | `flup.server.ajp.WSGIServer.run` | دالة |
| `فلوب_سيرفير_اجب_أساس_أساس_AJP_سيرفير` | `flup.server.ajp_base.BaseAJPServer` | دالة |
| `فلوب_سيرفير_اجب_أساس_أساس_AJP_سيرفير_خطأ` | `flup.server.ajp_base.BaseAJPServer.error` | دالة |
| `فلوب_سيرفير_اجب_أساس_أساس_AJP_سيرفير_هاندلير` | `flup.server.ajp_base.BaseAJPServer.handler` | دالة |
| `فلوب_سيرفير_اجب_أساس_باكيت` | `flup.server.ajp_base.Packet` | دالة |
| `فلوب_سيرفير_اجب_أساس_باكيت_اقرأ` | `flup.server.ajp_base.Packet.read` | دالة |
| `فلوب_سيرفير_اجب_أساس_باكيت_اكتب` | `flup.server.ajp_base.Packet.write` | دالة |
| `فلوب_سيرفير_اجب_أساس_بروتوكول_خطأ` | `flup.server.ajp_base.ProtocolError` | دالة |
| `فلوب_سيرفير_اجب_أساس_ديكود_اتريبوت` | `flup.server.ajp_base.decodeAttribute` | دالة |
| `فلوب_سيرفير_اجب_أساس_ديكود_ريكويست_هيدير` | `flup.server.ajp_base.decodeRequestHeader` | دالة |
| `فلوب_سيرفير_اجب_أساس_ديكود_نص` | `flup.server.ajp_base.decodeString` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست` | `flup.server.ajp_base.Request` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_أضف_اتريبوت` | `flup.server.ajp_base.Request.addAttribute` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_أضف_هيدير` | `flup.server.ajp_base.Request.addHeader` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_اكتب` | `flup.server.ajp_base.Request.write` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_بدء_ريسبونس` | `flup.server.ajp_base.Request.startResponse` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_شغّل` | `flup.server.ajp_base.Request.run` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_بروتوكول` | `flup.server.ajp_base.Request.setProtocol` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_ريكويست_URI` | `flup.server.ajp_base.Request.setRequestURI` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_ريموت_ادر` | `flup.server.ajp_base.Request.setRemoteAddr` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_ريموت_هوست` | `flup.server.ajp_base.Request.setRemoteHost` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_سيرفير_اسم` | `flup.server.ajp_base.Request.setServerName` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_سيرفير_بورت` | `flup.server.ajp_base.Request.setServerPort` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_ميثود` | `flup.server.ajp_base.Request.setMethod` | دالة |
| `فلوب_سيرفير_اجب_أساس_ريكويست_ضبط_هل_SSL` | `flup.server.ajp_base.Request.setIsSSL` | دالة |
| `فلوب_سيرفير_اجب_أساس_كونيكتيون` | `flup.server.ajp_base.Connection` | دالة |
| `فلوب_سيرفير_اجب_أساس_كونيكتيون_اكتب_باكيت` | `flup.server.ajp_base.Connection.writePacket` | دالة |
| `فلوب_سيرفير_اجب_أساس_كونيكتيون_بروسيس_ينبوت` | `flup.server.ajp_base.Connection.processInput` | دالة |
| `فلوب_سيرفير_اجب_أساس_كونيكتيون_شغّل` | `flup.server.ajp_base.Connection.run` | دالة |
| `فلوب_سيرفير_اجب_أساس_كونيكتيون_مهلة_هاندلير` | `flup.server.ajp_base.Connection.timeout_handler` | دالة |
| `فلوب_سيرفير_اجب_أساس_مهلة_استثناء` | `flup.server.ajp_base.TimeoutException` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق` | `flup.server.ajp_base.InputStream` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_أضف_بيانات` | `flup.server.ajp_base.InputStream.addData` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_اقرأ` | `flup.server.ajp_base.InputStream.read` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_بايتات_افيل_فور_أضف` | `flup.server.ajp_base.InputStream.bytesAvailForAdd` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_ريدلين` | `flup.server.ajp_base.InputStream.readline` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_ريدلينيس` | `flup.server.ajp_base.InputStream.readlines` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينبوت_تدفق_ضبط_بيانات_طول` | `flup.server.ajp_base.InputStream.setDataLength` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينكود_ريسبونس_هيدير` | `flup.server.ajp_base.encodeResponseHeader` | دالة |
| `فلوب_سيرفير_اجب_أساس_ينكود_نص` | `flup.server.ajp_base.encodeString` | دالة |
| `فلوب_سيرفير_اجب_فورك_WSGI_سيرفير` | `flup.server.ajp_fork.WSGIServer` | دالة |
| `فلوب_سيرفير_اجب_فورك_WSGI_سيرفير_شغّل` | `flup.server.ajp_fork.WSGIServer.run` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_اسبول` | `flup.server.paste_factory.asbool` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_اسليست` | `flup.server.paste_factory.aslist` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_اجب_ثريد` | `flup.server.paste_factory.run_ajp_thread` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_اجب_فورك` | `flup.server.paste_factory.run_ajp_fork` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_سكجي_ثريد` | `flup.server.paste_factory.run_scgi_thread` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_سكجي_فورك` | `flup.server.paste_factory.run_scgi_fork` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_فكجي_ثريد` | `flup.server.paste_factory.run_fcgi_thread` | دالة |
| `فلوب_سيرفير_باست_فاكتوري_شغّل_فكجي_فورك` | `flup.server.paste_factory.run_fcgi_fork` | دالة |
| `فلوب_سيرفير_بريفوركسيرفير_بريفورك_سيرفير` | `flup.server.preforkserver.PreforkServer` | دالة |
| `فلوب_سيرفير_بريفوركسيرفير_بريفورك_سيرفير_شغّل` | `flup.server.preforkserver.PreforkServer.run` | دالة |
| `فلوب_سيرفير_بريفوركسيرفير_ضبط_أغلق_عند_يكسيك` | `flup.server.preforkserver.setCloseOnExec` | دالة |
| `فلوب_سيرفير_ثريدبول_ثريد_بول` | `flup.server.threadpool.ThreadPool` | دالة |
| `فلوب_سيرفير_ثريدبول_ثريد_بول_أضف_جوب` | `flup.server.threadpool.ThreadPool.addJob` | دالة |
| `فلوب_سيرفير_ثريدبول_ثريد_بول_شوتدون` | `flup.server.threadpool.ThreadPool.shutdown` | دالة |
| `فلوب_سيرفير_ثريديدسيرفير_ثريديد_سيرفير` | `flup.server.threadedserver.ThreadedServer` | دالة |
| `فلوب_سيرفير_ثريديدسيرفير_ثريديد_سيرفير_شغّل` | `flup.server.threadedserver.ThreadedServer.run` | دالة |
| `فلوب_سيرفير_ثريديدسيرفير_ثريديد_سيرفير_شوتدون` | `flup.server.threadedserver.ThreadedServer.shutdown` | دالة |
| `فلوب_سيرفير_ثريديدسيرفير_ضبط_أغلق_عند_يكسيك` | `flup.server.threadedserver.setCloseOnExec` | دالة |
| `فلوب_سيرفير_سكجي_WSGI_سيرفير` | `flup.server.scgi.WSGIServer` | دالة |
| `فلوب_سيرفير_سكجي_WSGI_سيرفير_شغّل` | `flup.server.scgi.WSGIServer.run` | دالة |
| `فلوب_سيرفير_سكجي_أساس_أساس_SCGI_سيرفير` | `flup.server.scgi_base.BaseSCGIServer` | دالة |
| `فلوب_سيرفير_سكجي_أساس_أساس_SCGI_سيرفير_خطأ` | `flup.server.scgi_base.BaseSCGIServer.error` | دالة |
| `فلوب_سيرفير_سكجي_أساس_أساس_SCGI_سيرفير_هاندلير` | `flup.server.scgi_base.BaseSCGIServer.handler` | دالة |
| `فلوب_سيرفير_سكجي_أساس_اقرأ_نيتسترينج` | `flup.server.scgi_base.readNetstring` | دالة |
| `فلوب_سيرفير_سكجي_أساس_بروتوكول_خطأ` | `flup.server.scgi_base.ProtocolError` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ريكفال` | `flup.server.scgi_base.recvall` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ريكويست` | `flup.server.scgi_base.Request` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ريكويست_شغّل` | `flup.server.scgi_base.Request.run` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ستداوت_غلاف` | `flup.server.scgi_base.StdoutWrapper` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ستداوت_غلاف_اكتب` | `flup.server.scgi_base.StdoutWrapper.write` | دالة |
| `فلوب_سيرفير_سكجي_أساس_ستداوت_غلاف_وريتيلينيس` | `flup.server.scgi_base.StdoutWrapper.writelines` | دالة |
| `فلوب_سيرفير_سكجي_أساس_كونيكتيون` | `flup.server.scgi_base.Connection` | دالة |
| `فلوب_سيرفير_سكجي_أساس_كونيكتيون_بروسيس_ينبوت` | `flup.server.scgi_base.Connection.processInput` | دالة |
| `فلوب_سيرفير_سكجي_أساس_كونيكتيون_شغّل` | `flup.server.scgi_base.Connection.run` | دالة |
| `فلوب_سيرفير_سكجي_أساس_كونيكتيون_مهلة_هاندلير` | `flup.server.scgi_base.Connection.timeout_handler` | دالة |
| `فلوب_سيرفير_سكجي_أساس_مهلة_استثناء` | `flup.server.scgi_base.TimeoutException` | دالة |
| `فلوب_سيرفير_سكجي_فورك_WSGI_سيرفير` | `flup.server.scgi_fork.WSGIServer` | دالة |
| `فلوب_سيرفير_سكجي_فورك_WSGI_سيرفير_شغّل` | `flup.server.scgi_fork.WSGIServer.run` | دالة |
| `فلوب_سيرفير_سينجليسيرفير_سينجل_سيرفير` | `flup.server.singleserver.SingleServer` | دالة |
| `فلوب_سيرفير_سينجليسيرفير_سينجل_سيرفير_شغّل` | `flup.server.singleserver.SingleServer.run` | دالة |
| `فلوب_سيرفير_سينجليسيرفير_ضبط_أغلق_عند_يكسيك` | `flup.server.singleserver.setCloseOnExec` | دالة |
| `فلوب_سيرفير_فكجي_WSGI_سيرفير` | `flup.server.fcgi.WSGIServer` | دالة |
| `فلوب_سيرفير_فكجي_WSGI_سيرفير_شغّل` | `flup.server.fcgi.WSGIServer.run` | دالة |
| `فلوب_سيرفير_فكجي_أساس_CGI_ريكويست` | `flup.server.fcgi_base.CGIRequest` | دالة |
| `فلوب_سيرفير_فكجي_أساس_أساس_FCGI_سيرفير` | `flup.server.fcgi_base.BaseFCGIServer` | دالة |
| `فلوب_سيرفير_فكجي_أساس_أساس_FCGI_سيرفير_خطأ` | `flup.server.fcgi_base.BaseFCGIServer.error` | دالة |
| `فلوب_سيرفير_فكجي_أساس_أساس_FCGI_سيرفير_هاندلير` | `flup.server.fcgi_base.BaseFCGIServer.handler` | دالة |
| `فلوب_سيرفير_فكجي_أساس_اوتبوت_تدفق` | `flup.server.fcgi_base.OutputStream` | دالة |
| `فلوب_سيرفير_فكجي_أساس_اوتبوت_تدفق_أغلق` | `flup.server.fcgi_base.OutputStream.close` | دالة |
| `فلوب_سيرفير_فكجي_أساس_اوتبوت_تدفق_اكتب` | `flup.server.fcgi_base.OutputStream.write` | دالة |
| `فلوب_سيرفير_فكجي_أساس_اوتبوت_تدفق_فلوش` | `flup.server.fcgi_base.OutputStream.flush` | دالة |
| `فلوب_سيرفير_فكجي_أساس_اوتبوت_تدفق_وريتيلينيس` | `flup.server.fcgi_base.OutputStream.writelines` | دالة |
| `فلوب_سيرفير_فكجي_أساس_تي_اوتبوت_تدفق` | `flup.server.fcgi_base.TeeOutputStream` | دالة |
| `فلوب_سيرفير_فكجي_أساس_تي_اوتبوت_تدفق_اكتب` | `flup.server.fcgi_base.TeeOutputStream.write` | دالة |
| `فلوب_سيرفير_فكجي_أساس_تي_اوتبوت_تدفق_فلوش` | `flup.server.fcgi_base.TeeOutputStream.flush` | دالة |
| `فلوب_سيرفير_فكجي_أساس_تي_اوتبوت_تدفق_وريتيلينيس` | `flup.server.fcgi_base.TeeOutputStream.writelines` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ديكود_زوج` | `flup.server.fcgi_base.decode_pair` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكورد` | `flup.server.fcgi_base.Record` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكورد_اقرأ` | `flup.server.fcgi_base.Record.read` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكورد_اكتب` | `flup.server.fcgi_base.Record.write` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكويست` | `flup.server.fcgi_base.Request` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكويست_شغّل` | `flup.server.fcgi_base.Request.run` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ريكويست_مهلة_هاندلير` | `flup.server.fcgi_base.Request.timeout_handler` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ستداوت_غلاف` | `flup.server.fcgi_base.StdoutWrapper` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ستداوت_غلاف_اكتب` | `flup.server.fcgi_base.StdoutWrapper.write` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ستداوت_غلاف_وريتيلينيس` | `flup.server.fcgi_base.StdoutWrapper.writelines` | دالة |
| `فلوب_سيرفير_فكجي_أساس_كونيكتيون` | `flup.server.fcgi_base.Connection` | دالة |
| `فلوب_سيرفير_فكجي_أساس_كونيكتيون_اكتب_ريكورد` | `flup.server.fcgi_base.Connection.writeRecord` | دالة |
| `فلوب_سيرفير_فكجي_أساس_كونيكتيون_بروسيس_ينبوت` | `flup.server.fcgi_base.Connection.process_input` | دالة |
| `فلوب_سيرفير_فكجي_أساس_كونيكتيون_شغّل` | `flup.server.fcgi_base.Connection.run` | دالة |
| `فلوب_سيرفير_فكجي_أساس_كونيكتيون_نهاية_ريكويست` | `flup.server.fcgi_base.Connection.end_request` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مهلة_استثناء` | `flup.server.fcgi_base.TimeoutException` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_كونيكتيون` | `flup.server.fcgi_base.MultiplexedConnection` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_كونيكتيون_اكتب_ريكورد` | `flup.server.fcgi_base.MultiplexedConnection.writeRecord` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_كونيكتيون_نهاية_ريكويست` | `flup.server.fcgi_base.MultiplexedConnection.end_request` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_ينبوت_تدفق` | `flup.server.fcgi_base.MultiplexedInputStream` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_ينبوت_تدفق_أضف_بيانات` | `flup.server.fcgi_base.MultiplexedInputStream.add_data` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_ينبوت_تدفق_اقرأ` | `flup.server.fcgi_base.MultiplexedInputStream.read` | دالة |
| `فلوب_سيرفير_فكجي_أساس_مولتيبليكسيد_ينبوت_تدفق_ريدلين` | `flup.server.fcgi_base.MultiplexedInputStream.readline` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينبوت_تدفق` | `flup.server.fcgi_base.InputStream` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينبوت_تدفق_أضف_بيانات` | `flup.server.fcgi_base.InputStream.add_data` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينبوت_تدفق_اقرأ` | `flup.server.fcgi_base.InputStream.read` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينبوت_تدفق_ريدلين` | `flup.server.fcgi_base.InputStream.readline` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينبوت_تدفق_ريدلينيس` | `flup.server.fcgi_base.InputStream.readlines` | دالة |
| `فلوب_سيرفير_فكجي_أساس_ينكود_زوج` | `flup.server.fcgi_base.encode_pair` | دالة |
| `فلوب_سيرفير_فكجي_سينجل_WSGI_سيرفير` | `flup.server.fcgi_single.WSGIServer` | دالة |
| `فلوب_سيرفير_فكجي_سينجل_WSGI_سيرفير_شغّل` | `flup.server.fcgi_single.WSGIServer.run` | دالة |
| `فلوب_سيرفير_فكجي_فورك_WSGI_سيرفير` | `flup.server.fcgi_fork.WSGIServer` | دالة |
| `فلوب_سيرفير_فكجي_فورك_WSGI_سيرفير_شغّل` | `flup.server.fcgi_fork.WSGIServer.run` | دالة |
| `فلوب_سيرفير_كجي_WSGI_سيرفير` | `flup.server.cgi.WSGIServer` | دالة |
| `فلوب_سيرفير_كجي_WSGI_سيرفير_شغّل` | `flup.server.cgi.WSGIServer.run` | دالة |
| `فلوب_سيرفير_نو_افتراضي` | `flup.server.NoDefault` | دالة |
| `فلوب_كلينت_سكجي_اب_SCGI_اب` | `flup.client.scgi_app.SCGIApp` | دالة |
| `فلوب_كلينت_سكجي_اب_ينكود_نيتسترينج` | `flup.client.scgi_app.encodeNetstring` | دالة |
| `فلوب_كلينت_فكجي_اب_FCGI_اب` | `flup.client.fcgi_app.FCGIApp` | دالة |
| `فلوب_كلينت_فكجي_اب_ديكود_زوج` | `flup.client.fcgi_app.decode_pair` | دالة |
| `فلوب_كلينت_فكجي_اب_ريكورد` | `flup.client.fcgi_app.Record` | دالة |
| `فلوب_كلينت_فكجي_اب_ريكورد_اقرأ` | `flup.client.fcgi_app.Record.read` | دالة |
| `فلوب_كلينت_فكجي_اب_ريكورد_اكتب` | `flup.client.fcgi_app.Record.write` | دالة |
| `فلوب_كلينت_فكجي_اب_ينكود_زوج` | `flup.client.fcgi_app.encode_pair` | دالة |
| `فلوب_سيرفير_اجب_أساس_بكتيب_CPING` | `flup.server.ajp_base.PKTTYPE_CPING` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_CPONG` | `flup.server.ajp_base.PKTTYPE_CPONG` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_END_ريسبونس` | `flup.server.ajp_base.PKTTYPE_END_RESPONSE` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_FWD_REQ` | `flup.server.ajp_base.PKTTYPE_FWD_REQ` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_GET_BODY` | `flup.server.ajp_base.PKTTYPE_GET_BODY` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_PING` | `flup.server.ajp_base.PKTTYPE_PING` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_SEND_BODY` | `flup.server.ajp_base.PKTTYPE_SEND_BODY` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_SEND_هيديرس` | `flup.server.ajp_base.PKTTYPE_SEND_HEADERS` | ثابت |
| `فلوب_سيرفير_اجب_أساس_بكتيب_شوتدون` | `flup.server.ajp_base.PKTTYPE_SHUTDOWN` | ثابت |
| `فلوب_سيرفير_اجب_أساس_سيرفير_بريفيكس` | `flup.server.ajp_base.SERVER_PREFIX` | ثابت |
| `فلوب_سيرفير_اجب_أساس_كونتينير_بريفيكس` | `flup.server.ajp_base.CONTAINER_PREFIX` | ثابت |
| `فلوب_سيرفير_فكجي_FCGI_ريسبوندير` | `flup.server.fcgi.FCGI_RESPONDER` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_DEBUG` | `flup.server.fcgi_base.DEBUG` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ABORT_ريكويست` | `flup.server.fcgi_base.FCGI_ABORT_REQUEST` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_BEGIN_ريكويست` | `flup.server.fcgi_base.FCGI_BEGIN_REQUEST` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_CANT_MPX_CONN` | `flup.server.fcgi_base.FCGI_CANT_MPX_CONN` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_DATA` | `flup.server.fcgi_base.FCGI_DATA` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_END_ريكويست` | `flup.server.fcgi_base.FCGI_END_REQUEST` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_GET_قيم` | `flup.server.fcgi_base.FCGI_GET_VALUES` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_GET_قيم_نتيجة` | `flup.server.fcgi_base.FCGI_GET_VALUES_RESULT` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_KEEP_CONN` | `flup.server.fcgi_base.FCGI_KEEP_CONN` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_MAX_CONNS` | `flup.server.fcgi_base.FCGI_MAX_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_MAX_REQS` | `flup.server.fcgi_base.FCGI_MAX_REQS` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_MPXS_CONNS` | `flup.server.fcgi_base.FCGI_MPXS_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_NULL_ريكويست_ID` | `flup.server.fcgi_base.FCGI_NULL_REQUEST_ID` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_STDIN` | `flup.server.fcgi_base.FCGI_STDIN` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_اوثوريزير` | `flup.server.fcgi_base.FCGI_AUTHORIZER` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_بارامس` | `flup.server.fcgi_base.FCGI_PARAMS` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ريسبوندير` | `flup.server.fcgi_base.FCGI_RESPONDER` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ريكويست_كومبليت` | `flup.server.fcgi_base.FCGI_REQUEST_COMPLETE` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ستداوت` | `flup.server.fcgi_base.FCGI_STDOUT` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ستدير` | `flup.server.fcgi_base.FCGI_STDERR` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_صفّي` | `flup.server.fcgi_base.FCGI_FILTER` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_فيرسيون_1` | `flup.server.fcgi_base.FCGI_VERSION_1` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ليستينسوك_فيلينو` | `flup.server.fcgi_base.FCGI_LISTENSOCK_FILENO` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ماكستيب` | `flup.server.fcgi_base.FCGI_MAXTYPE` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_هيدير_LEN` | `flup.server.fcgi_base.FCGI_HEADER_LEN` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_وفيرلوديد` | `flup.server.fcgi_base.FCGI_OVERLOADED` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ونكنون_ROLE` | `flup.server.fcgi_base.FCGI_UNKNOWN_ROLE` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_FCGI_ونكنون_TYPE` | `flup.server.fcgi_base.FCGI_UNKNOWN_TYPE` | ثابت |
| `فلوب_سيرفير_فكجي_أساس_ديبوجلوج` | `flup.server.fcgi_base.DEBUGLOG` | ثابت |
| `فلوب_سيرفير_فكجي_سينجل_FCGI_MAX_CONNS` | `flup.server.fcgi_single.FCGI_MAX_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_سينجل_FCGI_MAX_REQS` | `flup.server.fcgi_single.FCGI_MAX_REQS` | ثابت |
| `فلوب_سيرفير_فكجي_سينجل_FCGI_MPXS_CONNS` | `flup.server.fcgi_single.FCGI_MPXS_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_سينجل_FCGI_ريسبوندير` | `flup.server.fcgi_single.FCGI_RESPONDER` | ثابت |
| `فلوب_سيرفير_فكجي_فورك_FCGI_MAX_CONNS` | `flup.server.fcgi_fork.FCGI_MAX_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_فورك_FCGI_MAX_REQS` | `flup.server.fcgi_fork.FCGI_MAX_REQS` | ثابت |
| `فلوب_سيرفير_فكجي_فورك_FCGI_MPXS_CONNS` | `flup.server.fcgi_fork.FCGI_MPXS_CONNS` | ثابت |
| `فلوب_سيرفير_فكجي_فورك_FCGI_ريسبوندير` | `flup.server.fcgi_fork.FCGI_RESPONDER` | ثابت |
| `فلوب_كلينت_فكجي_اب_DEBUG` | `flup.client.fcgi_app.DEBUG` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ABORT_ريكويست` | `flup.client.fcgi_app.FCGI_ABORT_REQUEST` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_BEGIN_ريكويست` | `flup.client.fcgi_app.FCGI_BEGIN_REQUEST` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_CANT_MPX_CONN` | `flup.client.fcgi_app.FCGI_CANT_MPX_CONN` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_DATA` | `flup.client.fcgi_app.FCGI_DATA` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_END_ريكويست` | `flup.client.fcgi_app.FCGI_END_REQUEST` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_GET_قيم` | `flup.client.fcgi_app.FCGI_GET_VALUES` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_GET_قيم_نتيجة` | `flup.client.fcgi_app.FCGI_GET_VALUES_RESULT` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_KEEP_CONN` | `flup.client.fcgi_app.FCGI_KEEP_CONN` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_MAX_CONNS` | `flup.client.fcgi_app.FCGI_MAX_CONNS` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_MAX_REQS` | `flup.client.fcgi_app.FCGI_MAX_REQS` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_MPXS_CONNS` | `flup.client.fcgi_app.FCGI_MPXS_CONNS` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_NULL_ريكويست_ID` | `flup.client.fcgi_app.FCGI_NULL_REQUEST_ID` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_STDIN` | `flup.client.fcgi_app.FCGI_STDIN` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_اوثوريزير` | `flup.client.fcgi_app.FCGI_AUTHORIZER` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_بارامس` | `flup.client.fcgi_app.FCGI_PARAMS` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ريسبوندير` | `flup.client.fcgi_app.FCGI_RESPONDER` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ريكويست_كومبليت` | `flup.client.fcgi_app.FCGI_REQUEST_COMPLETE` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ستداوت` | `flup.client.fcgi_app.FCGI_STDOUT` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ستدير` | `flup.client.fcgi_app.FCGI_STDERR` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_صفّي` | `flup.client.fcgi_app.FCGI_FILTER` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_فيرسيون_1` | `flup.client.fcgi_app.FCGI_VERSION_1` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ليستينسوك_فيلينو` | `flup.client.fcgi_app.FCGI_LISTENSOCK_FILENO` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ماكستيب` | `flup.client.fcgi_app.FCGI_MAXTYPE` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_هيدير_LEN` | `flup.client.fcgi_app.FCGI_HEADER_LEN` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_وفيرلوديد` | `flup.client.fcgi_app.FCGI_OVERLOADED` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ونكنون_ROLE` | `flup.client.fcgi_app.FCGI_UNKNOWN_ROLE` | ثابت |
| `فلوب_كلينت_فكجي_اب_FCGI_ونكنون_TYPE` | `flup.client.fcgi_app.FCGI_UNKNOWN_TYPE` | ثابت |
| `فلوب_كلينت_فكجي_اب_ديبوجلوج` | `flup.client.fcgi_app.DEBUGLOG` | ثابت |
