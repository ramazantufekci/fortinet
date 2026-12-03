# LAB-14 > Configuring HA (HA Yapılandırması)

## Exercise 1: HA Yapılandırması

FortiGate HA (High Availability - Yüksek Erişilebilirlik), FGCP (FortiGate Clustering Protocol) protokolünü kullanır.

FGCP, HA ile ilgili iletişim için Heartbeat bağlantısını kullanır. Bu bağlantı sayesinde aynı HA grubundaki diğer FortiGate cihazları keşfedilir, Primary cihaz seçilir, yapılandırmalar senkronize edilir ve HA kümesindeki arızalı cihazlar tespit edilir.

Bu alıştırmada her iki FortiGate cihazı üzerinde HA ayarlarının nasıl yapılandırılacağını öğreneceksiniz.

Ayrıca HA senkronizasyon durumunu inceleyecek ve her iki FortiGate cihazındaki yapılandırmaların senkronize olduğunu doğrulamak için `diagnose` komutlarını kullanacaksınız.

> **Önemli:** Aksi belirtilmediği sürece CLI erişimi için Local-FortiGate ve Remote-FortiGate cihazlarının konsol bağlantılarını kullanın. Böylece HA rolü ne olursa olsun ilgili cihazın CLI arayüzüne erişebilirsiniz.

---

## 1. Local-FortiGate Üzerinde HA Ayarlarının Yapılandırılması

Local-FortiGate cihazının HA ayarlarını GUI (Web Arayüzü) üzerinden yapılandıracaksınız.

### Local-FortiGate HA Yapılandırması

1. Local-FortiGate GUI arayüzüne bağlanın.
2. Aşağıdaki kullanıcı bilgileriyle giriş yapın:

   - **Username:** `admin`
   - **Password:** `password`

3. **System > HA** menüsüne gidin.
4. Aşağıdaki HA ayarlarını yapılandırın.

### HA Yapılandırma Parametreleri

| Alan | Değer |
|---|---|
| Mode | Active-Passive |
| Device priority | 200 |
| Group ID | 5 |
| Group name | Training |
| Password | Fortinet |
| Session pickup | Enable |
| Monitor interfaces | Seçili tüm portları kaldırın |
| Heartbeat interfaces | port4 bağlantısını kaldırın ve port2 seçin |

**Password yapılandırması:**

1. Password alanındaki **Change** butonuna tıklayın.
2. Şifre olarak `Fortinet` girin.

**Monitor interfaces yapılandırması:**

- Seçili olan tüm portları kaldırmak için ilgili portların yanındaki **X** simgesine tıklayın.

**Heartbeat interfaces yapılandırması:**

- `port4` bağlantısını kaldırın.
- Heartbeat arayüzü olarak `port2` seçin.

Yapılandırmanız aşağıdaki örneğe benzer olmalıdır:

![Local-FortiGate HA Yapılandırması](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_1_Configuring_HA_1.png)

5. Yapılandırmayı kaydetmek için **OK** butonuna tıklayın.

---

## 2. Remote-FortiGate Üzerinde HA Ayarlarının Yapılandırılması

Remote-FortiGate cihazının HA ayarlarını CLI (Command Line Interface) üzerinden yapılandıracaksınız.

### Remote-FortiGate HA Yapılandırması

1. Remote-FortiGate CLI konsoluna bağlanın.
2. Aşağıdaki kullanıcı bilgileriyle giriş yapın:

   - **Username:** `admin`
   - **Password:** `password`

3. Aşağıdaki komutları sırasıyla çalıştırın:

```bash
config system ha

    set mode a-p
    set group-name Training
    set group-id 5
    set password Fortinet
    set hbdev port2 0
    set session-pickup enable
    set override disable
    set priority 100

end
```

### Komutların Açıklamaları

| Komut | Açıklama |
|---|---|
| `set mode a-p` | HA modunu Active-Passive olarak ayarlar. |
| `set group-name Training` | HA grup adını Training olarak belirler. |
| `set group-id 5` | HA grup ID değerini 5 olarak ayarlar. |
| `set password Fortinet` | HA grubu için parola belirler. |
| `set hbdev port2 0` | Heartbeat iletişimi için port2 arayüzünü kullanır. |
| `set session-pickup enable` | Oturum bilgilerinin HA üyeleri arasında senkronize edilmesini etkinleştirir. |
| `set override disable` | Override özelliğini devre dışı bırakır. |
| `set priority 100` | Cihazın HA önceliğini 100 olarak ayarlar. |

---

## 3. HA Senkronizasyon Durumunun İncelenmesi ve Doğrulanması

Her iki FortiGate cihazında HA yapılandırması tamamlandıktan sonra HA kümesinin başarıyla oluşturulduğunu ve yapılandırmaların tamamen senkronize edildiğini doğrulayacaksınız.

**Önemli:** FortiGate cihazlarının senkronize olduğunu doğrulamak için kümedeki tüm üyelerin checksum değerlerinin eşleşmesi gerekir.

### HA Senkronizasyonunun Kontrol Edilmesi

1. Remote-FortiGate CLI konsolunda HA senkronizasyon işlemiyle ilgili debug mesajlarını inceleyin.

   Bu mesajlar, HA senkronizasyon sürecindeki durum değişiklikleri hakkında faydalı bilgiler gösterebilir.

2. FortiGate cihazlarının senkronize olması için 4-5 dakika bekleyin.

3. Senkronizasyon tamamlandığında Remote-FortiGate cihazının tüm admin kullanıcılarının oturumlarını kapattığını görebilirsiniz.

   Senkronizasyon sırasında aşağıdaki mesajlar görüntülenebilir:

```text
secondary succeeded to sync external files with primary

secondary starts to sync with primary

logout all admin users
```

4. Oturum kapatıldıktan sonra Remote-FortiGate CLI konsoluna tekrar giriş yapın.

   - **Username:** `admin`
   - **Password:** `password`

5. HA senkronizasyon durumunu kontrol etmek için aşağıdaki komutu çalıştırın:

```bash
diagnose sys ha checksum show
```

6. Local-FortiGate CLI konsoluna bağlanın ve aynı komutu çalıştırın:

```bash
diagnose sys ha checksum show
```

7. Her iki FortiGate cihazından alınan çıktıları karşılaştırın.

   - Checksum değerleri eşleşiyorsa cihazların yapılandırmaları senkronizedir.
   - Checksum değerleri farklıysa senkronizasyon henüz tamamlanmamış olabilir veya yapılandırma farklılıkları bulunabilir.

### Alternatif Kontrol Yöntemi

Kümedeki tüm üyelerin checksum değerlerini tek bir cihaz üzerinden görüntülemek için aşağıdaki komutu kullanabilirsiniz:

```bash
diagnose sys ha checksum cluster
```

Bu komut, HA kümesindeki tüm FortiGate üyelerinin checksum değerlerini görüntüler.

---

## 4. HA Kümesindeki FortiGate Rollerinin Doğrulanması

Her iki FortiGate cihazının checksum değerleri eşleştiğinde HA kümesindeki cihaz rollerini kontrol edeceksiniz.

Bu işlem sonucunda hangi cihazın Primary, hangi cihazın Secondary olarak görev yaptığını doğrulayabilirsiniz.

### HA Rollerinin Kontrol Edilmesi

1. Hem Local-FortiGate hem de Remote-FortiGate CLI konsolunda aşağıdaki komutu çalıştırın:

```bash
get system status
```

2. Komut çıktısında `Current HA mode` satırını inceleyin.

3. Ayrıca her iki cihazın seri numarasını (`Serial-Number`) not edin.

Beklenen sonuç:

| FortiGate Cihazı | HA Rolü | Priority |
|---|---|---:|
| Local-FortiGate | a-p primary | 200 |
| Remote-FortiGate | a-p secondary | 100 |

Bu sonuçta:

- Local-FortiGate, Primary cihaz olarak görev yapar.
- Remote-FortiGate, Secondary cihaz olarak görev yapar.

---

## 5. Primary Cihaz Neden Local-FortiGate Olarak Seçildi?

**Dur ve düşün!**

Local-FortiGate cihazının Primary olarak seçilmesinin nedeni nedir?

FGCP, Primary cihazı seçerken belirli kriterleri sırasıyla değerlendirir.

Bu laboratuvarda Primary cihazın belirlenmesi şu şekilde gerçekleşmiştir:

**1. İzlenen arayüzlerin durumu (Monitored Interfaces)**

FGCP öncelikle bağlantısı aktif olan ve izlenen portların sayısını kontrol eder.

Bu laboratuvarda Monitor interfaces yapılandırılmadığı için bu kriter üzerinden bir seçim yapılamaz.

**2. HA Override ayarı**

Override özelliği devre dışı bırakıldığı için FGCP bir sonraki kriter olan HA çalışma süresini (HA Uptime) kontrol eder.

**3. HA Uptime**

Her iki cihazda HA hemen hemen aynı zamanda etkinleştirildiği için HA uptime farkı 5 dakikadan azdır.

Bu nedenle FGCP bir sonraki seçim kriterine geçer.

**4. Device Priority**

Son kriter olarak cihazların HA priority değerleri karşılaştırılır.

| Cihaz | Priority |
|---|---:|
| Local-FortiGate | 200 |
| Remote-FortiGate | 100 |

Local-FortiGate cihazının priority değeri daha yüksek olduğu için FGCP bu cihazı Primary olarak seçer.

### Primary Seçim Nedeninin CLI Üzerinden Kontrol Edilmesi

1. Local-FortiGate CLI konsoluna bağlanın.
2. Aşağıdaki komutu çalıştırın:

```bash
get system ha status
```

3. Komut çıktısında `Primary selected using` bölümünü bulun.

Bu bölümde son Primary seçim işleminin hangi kritere göre gerçekleştirildiğini görebilirsiniz.

Örnek çıktı:

![FortiGate HA Primary Seçim Durumu](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_1_Configuring_HA_2.png)

Çıktı, FGCP'nin Local-FortiGate cihazını daha yüksek priority değerine sahip olduğu için Primary olarak seçtiğini doğrulamalıdır.

> **Not:** Eğer seçim nedeni daha yüksek HA uptime olarak görünüyorsa bunun nedeni cihazlardan birini yeniden başlatmış olmanız olabilir. Yeniden başlatılan cihazın HA uptime değeri sıfırlanır. Böylece iki cihaz arasındaki HA uptime farkı 5 dakikayı aşabilir ve FGCP seçim işlemini uptime kriterine göre gerçekleştirebilir.

---

## 6. Laboratuvar Sonuçları

Bu alıştırmanın sonunda aşağıdaki işlemleri tamamlamış olmalısınız:

- [x] Local-FortiGate üzerinde Active-Passive HA yapılandırıldı.
- [x] Remote-FortiGate üzerinde Active-Passive HA yapılandırıldı.
- [x] Her iki cihazda aynı HA Group ID ve Group Name kullanıldı.
- [x] Heartbeat iletişimi port2 üzerinden yapılandırıldı.
- [x] Session Pickup etkinleştirildi.
- [x] HA senkronizasyon durumu kontrol edildi.
- [x] Checksum değerleri karşılaştırıldı.
- [x] Primary ve Secondary cihaz rolleri doğrulandı.
- [x] Primary seçiminde Device Priority kriterinin etkisi incelendi.

### Kullanılan Önemli CLI Komutları

| CLI Komutu | Kullanım Amacı |
|---|---|
| `get system status` | Cihazın genel durumunu ve HA rolünü görüntüler. |
| `get system ha status` | HA kümesinin durumunu ve Primary seçim nedenini görüntüler. |
| `diagnose sys ha checksum show` | Cihazın HA checksum değerlerini görüntüler. |
| `diagnose sys ha checksum cluster` | Kümedeki tüm üyelerin checksum değerlerini görüntüler. |

**LAB-14 - Exercise 1 tamamlandı.**
