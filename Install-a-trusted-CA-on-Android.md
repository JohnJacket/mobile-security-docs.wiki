Начиная с версии Android N система перестала доверять пользовательским сертификатам и вручную добавленным сертификатам. Для перехвата трафика на таких системах необходимо добавить сертификат в системные.

* Сертификат, полученный от Burp Suite или похожих прокси серверов, можно вручную добавить в системные на устройстве.
* Для обхода ошибки NET::ERR_CERT_VALIDITY_TOO_LONG в некоторых браузерах необходимо сгенерировать сертификат и добавить его в системные и импортировать в Burp Suite.
#### Генерация
`openssl req -x509 -days 730 -nodes -newkey rsa:2048 -outform der -keyout server.key -out ca.der -extensions v3_ca`

#### Получение private key
`openssl rsa -in server.key -inform pem -out server.key.der -outform der`

`openssl pkcs8 -topk8 -in server.key.der -inform der -out server.key.pkcs8.der -outform der -nocrypt`

#### Получение public key
`openssl x509 -inform der -in ca.der -out ca.pem`

`openssl x509 -inform PEM -subject_hash_old -in ca.pem | head -1`

Вывод содержит hash объекта, его необходимо использовать в дальнейших командах.

`cp ca.pem <hash>.0`

`openssl x509 -inform PEM -text -in ca.pem -out /dev/null>> <hash>.0`

#### Копирование сертификата на устройство
`adb push <hash>.0 /data/local/tmp`

`adb shell`

В adb shell:

`su`

`mount -o rw,remount /system`

`mv /data/local/tmp/<hash>.0 /system/etc/security/cacerts/`

`chown root:root /system/etc/security/cacerts/<hash>.0`

`chmod 644 /system/etc/security/cacerts/<hash>.0`

`reboot`

#### Импортирование сертификата в Burp Suite

Откройте страницу Proxy и выберите "Import / Export CA Certificate” -> “Import” -> “Certificate and priate key in DER format"

![1](https://raw.githubusercontent.com/awakened1712/awakened1712.github.io/master/assets/img/burp.png)