# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж (ОК-13)

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

| Поле | Значення |
|---|---|
| Студент (прізвище, ім'я, по батькові) | Михайлов Кирилл |
| Група | ІПЗ 2.01 |
| Номер варіанта | 20 |
| Індивідуальний домен | `w3.org` |
| «Чужий» домен для завдання A.3.1 (варіант ± 15) | `postgresql.org` (№ 5; 20 − 15 за п. A.3.1 методичних вказівок) |
| Середовище виконання | Windows, PowerShell (VS Code), A.6 — Ubuntu 24.04 (Killercoda) |
| Дата виконання | 20.12.2026 |



---

## Частина A. Збір експериментальних даних

### Завдання A.1. Формування запиту вручну

Для A.1–A.4 використано PowerShell за принципом Додатка Г: сирий TCP-запит сформовано у змінній, а для повторних проб застосовано одну функцію.

**Підготовка середовища:**

```powershell
$d = "w3.org"
$folder = "$HOME\Desktop\PR02"
New-Item -ItemType Directory -Force $folder | Out-Null

function Send-Request($request, $file) {
    $c = New-Object System.Net.Sockets.TcpClient($d, 80)
    $s = $c.GetStream()
    $s.ReadTimeout = 15000
    $w = New-Object System.IO.StreamWriter($s)
    $w.Write($request)
    $w.Flush()
    (New-Object System.IO.StreamReader($s)).ReadToEnd() | Tee-Object -FilePath "$folder\$file"
    $c.Close()
}
```

**Команда:**

```
Send-Request "GET / HTTP/1.1`r`nHost: $d`r`nConnection: close`r`n`r`n" "A1.txt"
```

**Сформований запит (у змінній PowerShell):**

```
GET / HTTP/1.1
Host: w3.org
Connection: close

```

**Відповідь:**

```
HTTP/1.1 301 Moved Permanently
Date: Sun, 20 Dec 2026 12:11:44 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=.P5lmakOC_39qFMQD8bvyXfo6QSmXVEXueA6B1RIIko-1797768704.872334-1.0.1.1-IdTOp0aYrb9HlRICJasyQXQ5PMSfEe_flgg.CfOVSq1YeWZNntRsY14ZZtTuw7RDcAowEGz0q2tDffcLW7CLDmRp4WnV2ZmVz4vLq52rQjjML4T1VVtzHtkd59ssp0aM; HttpOnly; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:41:44 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a6ce8d257ea4e5d6-WAW
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0



```

---

### Завдання A.2. Запит без поля `Host` у версії 1.1

**Команда:**

```
Send-Request "GET / HTTP/1.1`r`nConnection: close`r`n`r`n" "A2.txt"
```

**Вивід:**

```
HTTP/1.1 400 Bad Request
Server: cloudflare
Date: Sun, 20 Dec 2026 12:11:45 GMT
Content-Type: text/html
Content-Length: 155
Connection: close
CF-RAY: -

<html>
<head><title>400 Bad Request</title></head>
<body>
<center><h1>400 Bad Request</h1></center>
<hr><center>cloudflare</center>
</body>
</html>


```

---

### Завдання A.3. Вплив поля `Host` на відповідь сервера

#### A.3.1. Чуже доменне ім'я в полі `Host`

**Команда:**

```
Send-Request "GET / HTTP/1.1`r`nHost: postgresql.org`r`nConnection: close`r`n`r`n" "A3-1.txt"
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Sun, 20 Dec 2026 12:11:45 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a6ce8d291c005142-WAW

error code: 1001


```

#### A.3.2. Неіснуюче ім'я в полі `Host`

**Команда:**

```
Send-Request "GET / HTTP/1.1`r`nHost: opism-pr02.invalid`r`nConnection: close`r`n`r`n" "A3-2.txt"
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Sun, 20 Dec 2026 12:11:45 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a6ce8d2a789aecb6-WAW

error code: 1001


```

#### A.3.3. Запит без поля `Host` у версії 1.0

**Команда:**

```
Send-Request "GET / HTTP/1.0`r`n`r`n" "A3-3.txt"
```

**Вивід:**

```
HTTP/1.1 403 Forbidden
Date: Sun, 20 Dec 2026 12:11:45 GMT
Content-Length: 57
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Referrer-Policy: same-origin
Expires: Thu, 01 Jan 1970 00:00:01 GMT
CF-RAY: a6ce8d2bdb3831d9-WAW

Cloudflare encountered an error processing this request: 

```

Зведення результатів наведено в **Додатку Д**.

---

### Завдання A.4. Два запити в одному з'єднанні

**Команда:**

```
Send-Request "GET /opism-pr02-12345 HTTP/1.1`r`nHost: $d`r`n`r`nGET / HTTP/1.1`r`nHost: $d`r`nConnection: close`r`n`r`n" "A4.txt"
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Sun, 20 Dec 2026 12:11:47 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Location: https://www.w3.org/opism-pr02-12345
set-cookie: __cf_bm=RLSdblIRoF4XZs.07njF7Xgq1FV7EaVcNsJhZLtjPJ4-1797768707.3613179-1.0.1.1-dGrTR.3N4xn2vxb11.IH5ovd6hvPFolsWuy0_NpTSSyqxPRJpDdY_O8wSGKDIOlcZNwoEGB0I.4hmFuZKBfLpZmvCpW_z_STMoT77gusmGOgmlOVUim3G4Ic_M5QhhUJ; HttpOnly; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:41:47 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a6ce8d34fbb0722f-WAW
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0

HTTP/1.1 301 Moved Permanently
Date: Sun, 20 Dec 2026 12:11:47 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=_3GC95NC4WMoAXv4D9fTakvthJ1vz3a36X.zJ.eS3Hk-1797768707.3805723-1.0.1.1-Twe_5UfVUVyjIF1JZCNG.JQbXJHA3A3LV.0ldrYpLervgpcyKKFmhC.CfMl.oITaNSzH4w45f86Eok1uNfqEIUp__k.rQ5EJ4QYuwH0ihUL1VZ8AhWo1.SRZ9rFpu61K; HttpOnly; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:41:47 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a6ce8d351bfd722f-WAW
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0



```

**Кількість отриманих відповідей:** 2

**Коди стану отриманих відповідей:** 301, 301

---

### Завдання A.5. Запит за допомогою клієнтської програми

**Команда:**

```
curl.exe -v --http1.1 http://w3.org/ -o NUL > "$folder\A5.txt" 2>&1
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host w3.org:80 was resolved.
* IPv6: (none)
* IPv4: 104.18.22.19, 104.18.23.19
*   Trying 104.18.22.19:80...
* Connected to w3.org (104.18.22.19) port 80
* using HTTP/1.x
> GET / HTTP/1.1

> Host: w3.org

> User-Agent: curl/8.13.0

> Accept: */*

> 

* Request completely sent off
< HTTP/1.1 301 Moved Permanently

< Date: Sun, 20 Dec 2026 12:13:41 GMT

< Content-Type: text/html; charset=UTF-8

< Transfer-Encoding: chunked

< Connection: keep-alive

< Location: https://www.w3.org/

< set-cookie: __cf_bm=8E6AjqSLv.IEFLPLD4tzfDufmp1MvSybLoz7XzBUIWM-1797768821.501993-1.0.1.1-k9BAwHRjrKfHvbklVMGk9ZqxUgY8DNUHrNdvzsTXywxjIbFtk2WAzM09_D.0N275Y189Yv1.u74fXFSyZ9Yr1v5mauC1t9Pl817ypm35pryf34s3ZHXL1aqjGyxywQCE; HttpOnly; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:43:41 GMT

< X-Content-Type-Options: nosniff

< Server: cloudflare

< CF-RAY: a6ce8ffe6acc352d-WAW

< alt-svc: h3=":443"; ma=86400

< 

{ [173 bytes data]

100   167    0   167    0     0   1972      0 --:--:-- --:--:-- --:--:--  2141
* Connection #0 to host w3.org left intact

```

---

### Завдання A.6. Запит через захищене з'єднання

**Ресурс, на якому виконано завдання:** `w3.org`

**Підстава для використання резервного ресурсу:** не застосовано. У A.1 отримано 301. OpenSSL у Windows не знайдено, тому виконано в Killercoda.

**Команда:**

```
printf 'GET / HTTP/1.1\r\nHost: w3.org\r\nConnection: close\r\n\r\n' | openssl s_client -connect w3.org:443 -servername w3.org -quiet 2>&1 | tee A6.txt
```

**Набраний запит:**

```
GET / HTTP/1.1
Host: w3.org
Connection: close

```

**Вивід:**

```
depth=2 C = US, O = Google Trust Services LLC, CN = GTS Root R4
verify return:1
depth=1 C = US, O = Google Trust Services, CN = WE1
verify return:1
depth=0 CN = w3.org
verify return:1
HTTP/1.1 301 Moved Permanently
Date: Sun, 20 Dec 2026 12:19:45 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=0VGpBdeovxyXVri3gDE_Ccy36AQJ66OpLcL3yncnJmA-1797769185.1517398-1.0.1.1-dUbKq1Aur5mQSESnzCJ9mp7VMz6qYrE2KXCaiO_tMNu6JDe27rdPp_c1wrx2Z9pCCvmQGfecVHY1rUz.JikZgnp8y1xPrpeQZipPKBvQm4sK5C8mEjyKgld1f.itf5MJ; HttpOnly; Secure; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:49:45 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a6ce98df2dd7fcd1-FRA
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0


```

Вивід A.6 перенесено зі знімка термінала після команди `cat A6.txt`; довге значення cookie потребує звірення з оригінальним файлом.

---

## Частина B. Розбір полів заголовка

Розбирається відповідь, отримана в завданні A.1.

**Загальна кількість полів заголовка у відповіді:** 10

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження: сервер / проміжний вузол / не визначено | Обґрунтування |
|---|---|---|---|---|---|
| 1 | `Date` | `Sun, 20 Dec 2026 12:11:44 GMT` | Час формування відповіді. | не визначено | Date може бути створене кінцевим сервером або проміжним вузлом. |
| 2 | `Content-Type` | `text/html; charset=UTF-8` | Тип і кодування вмісту. | не визначено | Саме значення поля не вказує, хто його додав. |
| 3 | `Transfer-Encoding` | `chunked` | Тіло передається частинами (chunks). | не визначено | Проміжний вузол може змінювати спосіб передачі. |
| 4 | `Connection` | `close` | Вказує, що з'єднання закриється. | проміжний вузол | Відповідь згенерована або передана Cloudflare; поле стосується поточного з'єднання. |
| 5 | `Location` | `https://www.w3.org/` | Адреса, на яку слід перейти. | проміжний вузол (імовірно) | Відповідь 301 містить сторінку Cloudflare; точне місце налаштування невідоме. |
| 6 | `set-cookie` | `__cf_bm=.P5lmakOC_39qFMQD8bvyXfo6QSmXVEXueA6B1RIIko-1797768704.872334-1.0.1.1-IdTOp0aYrb9HlRICJasyQXQ5PMSfEe_flgg.CfOVSq1YeWZNntRsY14ZZtTuw7RDcAowEGz0q2tDffcLW7CLDmRp4WnV2ZmVz4vLq52rQjjML4T1VVtzHtkd59ssp0aM; HttpOnly; Path=/; Domain=w3.org; Expires=Sun, 20 Dec 2026 12:41:44 GMT` | Задає cookie для браузера. | проміжний вузол | Назва __cf_bm та Server: cloudflare вказують на Cloudflare. |
| 7 | `X-Content-Type-Options` | `nosniff` | Забороняє браузеру самостійно визначати тип вмісту. | не визначено | Може бути задано сервером або проміжним вузлом. |
| 8 | `Server` | `cloudflare` | Назва програмного забезпечення, яке відповіло. | проміжний вузол | Значення cloudflare вказує на проміжний сервіс. |
| 9 | `CF-RAY` | `a6ce8d257ea4e5d6-WAW` | Ідентифікатор запиту Cloudflare. | проміжний вузол | Назва CF-RAY та позначення WAW пов'язані з Cloudflare. |
| 10 | `alt-svc` | `h3=":443"; ma=86400` | Повідомляє про можливість використання HTTP/3 через порт 443. | проміжний вузол (імовірно) | Сервіс Cloudflare відповідає клієнту; точне походження не підтверджено. |



---

## Частина D. Висновки

Обсяг — 150–300 слів. Висновки спираються на власні спостереження.

**D.1.** Що з поведінки сервера виявилося неочевидним або несподіваним. Конкретно, з посиланням на рядок виводу.

Несподіваним було те, що при зміні лише поля Host сервер відповів зовсім інакше. У A.1 запит до w3.org дав код 301 та адресу переходу https://www.w3.org/. Без Host у HTTP/1.1 отримано рядок `HTTP/1.1 400 Bad Request`. Коли в Host було вказано postgresql.org або opism-pr02.invalid, сервер повернув 409 Conflict і текст `error code: 1001`. У HTTP/1.0 без Host відповідь також була негативною — 403 Forbidden. У A.4 обидва запити дали 301, навіть запит до вигаданого шляху. У полі Location при цьому зберігся шлях ресурсу.

**D.2.** Яке з полів заголовка викликало найбільше утруднення при визначенні походження (частина B) та з якої причини.

Найбільше питань викликало поле Location. За виводом видно, що відповідь проходила через Cloudflare: у заголовку є Server: cloudflare і CF-RAY. Однак не можна точно встановити, хто налаштував перенаправлення на www.w3.org — Cloudflare чи кінцевий сервер. Поле лише вказує клієнту, куди перейти. Тому його походження визначено як імовірне, а не як доведений факт. Інші поля, наприклад Date, також не дають достатньо інформації про вузол, що їх створив.

**D.3.** Яке питання залишилося без відповіді після виконання роботи.

Після експерименту залишилося питання: чому сервер повертає 409 для чужого та неіснуючого імені, хоча для відсутнього Host у HTTP/1.1 повертає 400? З отриманих відповідей можна побачити різницю, але не внутрішні правила Cloudflare, за якими обирається конкретний код.

---

## Контрольні питання

**1.** У завданні A.1 сервер не надсилав відповіді, доки не було введено порожній рядок. Чим це зумовлено?

Порожній рядок (CRLF CRLF) означає кінець заголовків HTTP-запиту. Після нього сервер може почати обробку запиту. У PowerShell цю послідовність було додано у сформований запит, тому інтерактивного очікування не спостерігалося.

**2.** Порівняйте результати завдань A.1, A.2 та A.3.1–A.3.3 (таблиця Додатка Д). За яких значень поля `Host` і за якої версії протоколу сервер обслуговує запит, а за яких — ні? Яку задачу розв'язує поле `Host`? Відповідь має посилатися на конкретні рядки ваших виводів.

Для `Host: w3.org` у HTTP/1.1 отримано `HTTP/1.1 301 Moved Permanently`. Без Host — `400 Bad Request`, зі значеннями postgresql.org та opism-pr02.invalid — `409 Conflict`, а без Host у HTTP/1.0 — `403 Forbidden`. У версії 1.1 Host є обов'язковим: за ним сервер визначає, до якого сайту звертається клієнт, навіть якщо кілька сайтів мають одну IP-адресу. У HTTP/1.0 поле Host не є обов'язковим за протоколом, але цей сервер запит не обслужив.

**3.** Скільки відповідей надійшло у завданні A.4 і з якими кодами стану? Чи залежить відповідь сервера на порту 80 від запитаного шляху — і що це говорить про роль цього сервера? Якщо надійшла одна відповідь, знайдіть у ній поле заголовка, яке це пояснює, або зазначте, що такого поля немає. Якщо надійшло дві — що це означає для клієнтської програми, яка завантажує сторінку з великою кількістю вкладених ресурсів?

Отримано дві відповіді з кодом 301. Для першої є `Location: https://www.w3.org/opism-pr02-12345`, для другої — `Location: https://www.w3.org/`. Сервер перенаправляє обидва шляхи на HTTPS з www, не перевіряючи на порту 80, чи існує ресурс. У першій відповіді `Connection: keep-alive`, у другій — `Connection: close`. Отже, кілька запитів можна передавати через одне з'єднання, що зменшує витрати на створення нових з'єднань.

**4.** Які поля заголовка програма `curl` додала самостійно (завдання A.5)? Ці поля не є обов'язковими — сервер відповів і без них у завданні A.1. З якою метою їх додано?

curl додав `> User-Agent: curl/8.13.0` (назва та версія клієнта) і `> Accept: */*` (клієнт приймає будь-який тип вмісту). Host також сформовано автоматично, але для HTTP/1.1 це обов'язкове поле.

**5.** За якими ознаками у вашому виводі виявляється присутність проміжного вузла? Якщо таких ознак не виявлено, поясніть, що з цього випливає.

У виводі A.1 є `Server: cloudflare`, `CF-RAY: a6ce8d257ea4e5d6-WAW` і cookie з назвою __cf_bm. Ці ознаки вказують на присутність проміжного вузла Cloudflare. Проте за ними не можна точно визначити всі інші вузли або адресу кінцевого сервера.

**6.** Три рядки, про які не йшлося на лекції, наведено в **Додатку В**.

---

## Додаток В. Відповіді на питання 6

| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | `error code: 1001` | A.3.1 |
| 2 | `CF-RAY: a6ce8d257ea4e5d6-WAW` | A.1 |
| 3 | `depth=2 C = US, O = Google Trust Services LLC, CN = GTS Root R4` | A.6 |

---

## Додаток Д. Зведення результатів завдання A.3

**Вузол, з яким установлювалося з'єднання (у всіх пробах однаковий домен):** `w3.org:80` (Cloudflare; A.5 зафіксував 104.18.22.19, точну IP-адресу кожної проби A.1–A.3 не записано).

| Проба | Значення поля `Host` | Версія | Код стану | Обсяг тіла відповіді | Збігається з A.1 (так / ні) |
|---|---|---|---|---|---|
| A.1 (вихідна) | w3.org | 1.1 | 301 | 167 байтів (a7 у шістнадцятковій системі) | — |
| A.2 | поле відсутнє | 1.1 | 400 | 155 байтів | ні |
| A.3.1 | postgresql.org | 1.1 | 409 | 17 байтів | ні |
| A.3.2 | `opism-pr02.invalid` | 1.1 | 409 | 17 байтів | ні |
| A.3.3 | поле відсутнє | 1.0 | 403 | 57 байтів | ні |

**Висновок за таблицею (2–4 речення):** що саме змінювалося у запиті від проби до проби і як на це реагував сервер.

У пробах змінювалося поле Host або версія HTTP, але домен для TCP-з'єднання залишався w3.org. Лише правильне ім'я дало код 301, а неправильні імена або відсутність Host призвели до помилок. Чуже та неіснуюче ім'я дали однаковий код 409 і той самий обсяг тіла.

---

## Декларування використання технологій штучного інтелекту

Для цієї роботи встановлено **рівень Р3 — ШІ як співвиконавець**.

Виводи команд частини A не можуть бути згенеровані та мають бути отримані внаслідок фактичного виконання команд.

**Чи використовувалися технології ШІ під час виконання роботи:** так



| № | Інструмент (назва, версія) | Етап роботи | Дослівний текст запиту (промпту) | Як використано результат |
|---|---|---|---|---|
| 1 | ChatGPT, GPT-6.2 | Планування роботи | погнали к второй практической работе | Визначення порядку виконання. |
| 2 | ChatGPT, GPT-6.2 | Визначення варіанта | там -20 походу,как мне подсказали | Звірено правило з методичкою: 20 − 15 = 5. |
| 3 | ChatGPT, GPT-6.2 | Частина A | давай еще раз,что мне сейчас делать | Отримано інструкції та команди PowerShell; виконано їх у VS Code. |

ШІ також використано для вибору способу запуску OpenSSL, перенесення власних виводів у звіт, підготовки таблиць і чернеток відповідей та висновків. Надано знімки термінала та TXT-файли. Запит із посиланням на роботу іншої студентки не наведено дослівно з міркувань приватності; саму роботу не використано. За вимогою викладача повний текст можна надати окремо.

**Підтвердження:** усі виводи команд, наведені в частині A, отримано внаслідок фактичного виконання команд на зазначеному індивідуальному домені.

---

*ОПІСМ (ОК-13) · Практична робота № 2 · бланк звіту*
