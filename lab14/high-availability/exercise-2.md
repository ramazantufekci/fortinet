# LAB-14 > Triggering an HA Failover (HA Devralma İşlemini Tetikleme)

## Exercise 2: HA Failover İşleminin Tetiklenmesi

Bir önceki alıştırmada FortiGate HA kümesini yapılandırdınız. Bu alıştırmada HA Failover işleminin nasıl tetikleneceğini inceleyecek ve yeni bir Primary cihaz seçmek için HA kümesindeki cihazların seçim sürecini gözlemleyeceksiniz.

Failover, mevcut Primary FortiGate cihazının görevini yerine getirememesi veya HA seçim kriterlerinin değişmesi sonucunda Secondary cihazın Primary rolünü devralmasıdır.

> **Önemli:** Aksi belirtilmediği sürece CLI erişimi için Local-FortiGate ve Remote-FortiGate cihazlarının konsol bağlantılarını kullanın. Böylece HA rolü ne olursa olsun ilgili cihazın CLI arayüzüne erişebilirsiniz.

---

## 1. Primary FortiGate Cihazını Yeniden Başlatarak Failover İşlemini Tetikleme

Bu bölümde HA kümesindeki mevcut Primary FortiGate cihazını yeniden başlatarak Failover işlemini gerçekleştireceksiniz.

### Expert Challenge! (Uzmanlık Görevi)

Aşağıdaki işlemleri gerçekleştirin:

1. Local-Client sanal makinesinde (VM) aşağıdaki işlemleri yapın:

   - [YouTube](https://www.youtube.com) adresini bir tarayıcıda açın.
   - 5 dakikadan uzun bir video oynatın.
   - Video oynatılırken `4.2.2.2` IP adresine sürekli ping gönderin.

2. Local-FortiGate CLI konsoluna bağlanın.
3. Local-FortiGate cihazını yeniden başlatın.

Bu işlemleri gerçekleştirmekte zorlanırsanız veya çalışmanızı doğrulamak isterseniz aşağıdaki adım adım talimatları takip edin.

İşlemler tamamlandıktan sonra **HA Failover ve FortiGate Rollerinin Doğrulanması** bölümüne geçin.

### Primary FortiGate Yeniden Başlatılarak Failover Nasıl Tetiklenir?

1. Local-Client VM üzerinde bir web tarayıcısı açın.
2. Aşağıdaki adrese gidin:

   https://www.youtube.com

3. 5 dakikadan uzun bir video başlatın.
4. Video oynatılırken bir terminal açın ve aşağıdaki komutu çalıştırarak sürekli ping işlemini başlatın:

```bash
ping 4.2.2.2
```

5. Local-FortiGate CLI konsoluna bağlanın.
6. Failover işlemini tetiklemek için aşağıdaki komutu çalıştırın:

```bash
execute reboot
```

7. Local-FortiGate cihazını yeniden başlatmayı onaylamak için `Y` tuşuna basın.

---

## 2. HA Failover İşleminin ve FortiGate Rollerinin Doğrulanması

Bu bölümde HA Failover işleminin başarıyla gerçekleştiğini ve HA kümesindeki FortiGate cihazlarının rollerini doğrulayacaksınız.

### HA Failover ve Cihaz Rollerinin Kontrol Edilmesi

1. Local-Client VM üzerinde daha önce başlattığınız video ve terminal penceresini kontrol edin.

   Failover sonucunda Remote-FortiGate artık ağ trafiğini işleyen Primary cihaz olmuştur.

   - Video oynatılmaya devam etmelidir.
   - Sürekli ping işlemi devam etmelidir.

   Bu durum, HA Failover sırasında ağ bağlantısının ve mevcut oturumların korunabildiğini gösterir.

2. Video oynatılan tarayıcı sekmesini kapatın.
3. Terminal penceresine dönün.
4. Ping işlemini durdurmak için `Ctrl + C` tuşlarına basın.
5. Remote-FortiGate CLI konsoluna bağlanın.
6. Remote-FortiGate cihazının Primary olarak görev yaptığını doğrulamak için aşağıdaki komutu çalıştırın:

```bash
get system status
```

### Dur ve Düşün!

Local-FortiGate yeniden başlatma işlemini tamamlayıp HA kümesine tekrar katıldığında hangi rolle katılır?

- Secondary cihaz olarak mı katılır?
- Yoksa başlangıçtaki Primary rolünü yeniden mi kazanır?

7. HA kümesindeki tüm üyelerin durumunu görmek için herhangi bir FortiGate cihazında aşağıdaki komutu çalıştırın:

```bash
get system ha status
```

Beklenen sonuç:

Local-FortiGate, HA kümesine Secondary cihaz olarak yeniden katılır. Yeniden başlatma nedeniyle önceki Primary rolünü kaybetmiştir.

![HA Failover Sonrası Cihaz Rolleri](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_2_HA_Failover_1.png)

### Local-FortiGate Neden Secondary Olarak Katıldı?

Local-FortiGate cihazının Secondary rolüne geçmesinin nedeni HA uptime değerinin Remote-FortiGate cihazından daha düşük olmasıdır.

Ayrıca iki HA üyesi arasındaki uptime farkı 5 dakikadan fazladır.

Önceki alıştırmada `override` özelliği devre dışı bırakıldığı için cihaz önceliği (Priority), HA uptime kriterinin önüne geçmez.

Dolayısıyla FGCP, daha yüksek HA uptime değerine sahip Remote-FortiGate cihazını Primary olarak tutar.

---

## 3. HA Uptime Değerini Sıfırlayarak Failover İşlemini Tetikleme

Bu bölümde mevcut Primary FortiGate cihazının (Remote-FortiGate) HA uptime değerini sıfırlayarak yeni bir Failover işlemi gerçekleştireceksiniz.

Ardından Remote-FortiGate cihazının HA kümesindeki yeni rolünü doğrulayacaksınız.

### HA Uptime Sıfırlanarak Failover Nasıl Tetiklenir?

1. Remote-FortiGate CLI konsoluna bağlanın.
2. Aşağıdaki komutu çalıştırın:

```bash
diagnose sys ha reset-uptime
```

### HA Uptime Sıfırlandıktan Sonra Ne Olur?

Remote-FortiGate cihazının HA uptime değeri sıfırlandığında Local-FortiGate, HA kümesindeki en yüksek uptime değerine sahip cihaz haline gelir.

İki cihaz arasındaki HA uptime farkı 5 dakikadan fazla olduğundan FGCP, Local-FortiGate cihazını yeni Primary olarak seçer.

Beklenen sonuç:

| FortiGate Cihazı | HA Rolü |
|---|---|
| Local-FortiGate | Primary |
| Remote-FortiGate | Secondary |

Remote-FortiGate artık HA kümesinde Secondary rolündedir.

3. Remote-FortiGate CLI konsolunda aşağıdaki komutu çalıştırarak cihazın yeni rolünü doğrulayın:

```bash
get system status
```

---

## 4. Diagnostic Komutlarıyla HA Leave ve Join Mesajlarını İnceleme

HA senkronizasyon süreci, HA kümesinin oluşturulmasını ve durum bilgilerinin iletilmesini sağlayan FGCP paketlerinden sorumludur.

Bu bölümde gerçek zamanlı diagnostic komutlarını kullanarak HA iletişim sürecini gözlemleyeceksiniz.

Özellikle bir cihazın HA kümesinden ayrılması (Leave) ve tekrar kümeye katılması (Join) sırasında gerçekleşen iletişimi inceleyeceksiniz.

### Diagnostic Komutlarıyla HA Failover Sürecini Gözlemleme

1. Local-FortiGate CLI konsoluna bağlanın.
2. Debug işlemini etkinleştirmek için aşağıdaki komutu çalıştırın:

```bash
diagnose debug enable
```

3. HA iletişim uygulaması için debug seviyesini sıfırlayın:

```bash
diagnose debug application hatalk 0
```

4. HA iletişim uygulamasının ayrıntılı debug çıktısını etkinleştirin:

```bash
diagnose debug application hatalk 255
```

> **Önemli:** `diagnose debug application hatalk 0` komutu HA iletişim uygulamasına ait debug çıktısını durdurmak için kullanılır. Laboratuvarın ilerleyen aşamasında bu komutu tekrar kullanacaksınız.

### Remote-FortiGate Cihazını Yeniden Başlatma

5. Remote-FortiGate CLI konsoluna bağlanın.
6. Remote-FortiGate cihazını yeniden başlatmak için aşağıdaki komutu çalıştırın:

```bash
execute reboot
```

7. Yeniden başlatma işlemini onaylamak için `Y` tuşuna basın.

8. Local-FortiGate CLI konsoluna geri dönün.

9. Remote-FortiGate cihazı yeniden başlatılırken ve HA kümesiyle tekrar iletişim kurmaya başlarken Local-FortiGate üzerinde oluşan debug çıktılarını inceleyin.

![HA Debug Çıktısı - 1](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_2_HA_Failover_2.png)

![HA Debug Çıktısı - 2](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_2_HA_Failover_3.png)

### Debug Çıktısının Açıklanması

Örnek debug çıktıları incelendiğinde mevcut Primary FortiGate cihazının aşağıdaki işlemleri gerçekleştirdiği görülür:

- Heartbeat paketleri gönderir.
- HA kümesinin durumunu takip eder.
- Secondary FortiGate cihazının yeniden başlatılmasını algılar.
- Secondary cihaz tekrar erişilebilir olduğunda HA iletişimini başlatır.
- Secondary cihazın yapılandırmasını kendi yapılandırmasıyla senkronize etmeye çalışır.

Bu mesajlar, FGCP protokolünün HA kümesindeki cihazlar arasında nasıl iletişim kurduğunu anlamanıza yardımcı olur.

### Debug İşlemini Durdurma

10. Local-FortiGate CLI konsolunda klavyenizin yukarı ok tuşuna iki kez basın.

11. Komut geçmişinden ikinci son komutu seçin. Bu laboratuvarda ilgili komut:

```bash
diagnose debug application hatalk 0
```

12. `Enter` tuşuna basarak debug çıktısını durdurun.

---

## 5. Laboratuvar Sonuçları

Bu alıştırmanın sonunda aşağıdaki işlemleri tamamlamış olmalısınız:

- [x] Primary FortiGate cihazını yeniden başlatarak HA Failover tetiklendi.
- [x] Failover sırasında ağ bağlantısı ve oturum sürekliliği gözlemlendi.
- [x] Remote-FortiGate cihazının Primary rolünü devraldığı doğrulandı.
- [x] Local-FortiGate cihazının kümeye Secondary olarak yeniden katıldığı gözlemlendi.
- [x] HA uptime sıfırlanarak yeni bir Failover işlemi gerçekleştirildi.
- [x] Local-FortiGate cihazının yeniden Primary olduğu doğrulandı.
- [x] Remote-FortiGate yeniden başlatılarak HA Leave ve Join süreci gözlemlendi.
- [x] Diagnostic komutlarıyla FGCP iletişimi incelendi.
- [x] Debug işlemi durduruldu.

### Kullanılan Önemli CLI Komutları

| CLI Komutu | Açıklama |
|---|---|
| `execute reboot` | FortiGate cihazını yeniden başlatır. |
| `get system status` | Cihazın genel durumunu ve HA rolünü görüntüler. |
| `get system ha status` | HA kümesinin durumunu ve üyelerin rollerini görüntüler. |
| `diagnose sys ha reset-uptime` | HA uptime değerini sıfırlar. |
| `diagnose debug enable` | Debug işlemini etkinleştirir. |
| `diagnose debug application hatalk 0` | HA iletişim uygulamasının debug çıktısını durdurur. |
| `diagnose debug application hatalk 255` | HA iletişim uygulaması için ayrıntılı debug çıktısını etkinleştirir. |

**LAB-14 - Exercise 2 tamamlandı.**
