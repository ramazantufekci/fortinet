# LAB-14 > Configuring the HA Management Interface (HA Yönetim Arayüzünün Yapılandırılması)

## Exercise 3: HA Management Interface Yapılandırması

Bu alıştırmada, HA kümesindeki kullanılmayan bir ağ arayüzünün (spare interface) ayrılmış HA yönetim arayüzü (Reserved HA Management Interface) olarak nasıl yapılandırılacağını öğreneceksiniz.

Bu yapılandırma sayesinde HA kümesindeki her iki FortiGate cihazına da HA rolünden bağımsız olarak yönetim amacıyla erişebilirsiniz.

Reserved HA Management Interface yapılandırılmadığında, HA kümesinin yönetim bağlantılarını Primary FortiGate cihazı karşılar.

Ancak Secondary FortiGate cihazının CLI arayüzüne aşağıdaki yöntemlerle erişebilirsiniz:

- Primary FortiGate CLI üzerinden Secondary FortiGate CLI arayüzüne bağlanarak.
- Secondary FortiGate cihazının fiziksel konsol bağlantısını kullanarak.

Bunun dışında Reserved HA Management Interface alternatif olarak In-band HA Management Interface de yapılandırabilirsiniz. In-band yönetim arayüzü kullanıldığında yalnızca yönetim erişimi için ayrılmış özel bir fiziksel arayüz kullanmanız gerekmez.

> **Önemli:** Aksi belirtilmediği sürece CLI erişimi için Local-FortiGate ve Remote-FortiGate cihazlarının konsol bağlantılarını kullanın. Böylece HA rolü ne olursa olsun ilgili cihazın CLI arayüzüne erişebilirsiniz.

---

## 1. Primary FortiGate Üzerinden Secondary FortiGate CLI Erişimi

Bu bölümde Primary FortiGate CLI üzerinden Secondary FortiGate CLI arayüzüne bağlanacaksınız.

### Primary FortiGate Üzerinden Secondary CLI Erişimi

1. Local-FortiGate CLI konsoluna bağlanın.
2. Aşağıdaki kullanıcı bilgileriyle giriş yapın:

   - **Username:** `admin`
   - **Password:** `password`

3. Primary FortiGate cihazının Heartbeat arayüzünü kullanarak Secondary FortiGate CLI arayüzüne erişmek için aşağıdaki komutu çalıştırın:

```bash
execute ha manage <id> admin
```

> **İpucu:** `<id>` parametresinin alabileceği değerleri görüntülemek için `?` karakterini kullanabilirsiniz.

![Secondary FortiGate CLI Erişimi](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/3_Configuring_HA_Management_4.png)

4. Parola istendiğinde Remote-FortiGate cihazına giriş yapmak için aşağıdaki parolayı girin:

```text
password
```

![Remote-FortiGate CLI Oturumu](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/3_Configuring_HA_Management_5.png)

5. Secondary FortiGate cihazının durumunu görüntülemek için aşağıdaki komutu çalıştırın:

```bash
get system status
```

6. Komut çıktısında `Current HA mode` satırını inceleyin.

Beklenen sonuç:

```text
Current HA mode: a-p, secondary
```

Bu çıktı Remote-FortiGate cihazının Secondary rolünde olduğunu gösterir.

7. Local-FortiGate CLI arayüzüne geri dönmek için aşağıdaki komutu çalıştırın:

```bash
exit
```

---

## 2. Reserved HA Management Interface Yapılandırılması

Bu bölümde HA kümesindeki FortiGate cihazlarında kullanılmayan bir arayüzü Reserved HA Management Interface olarak yapılandıracaksınız.

Her HA üyesine farklı bir IP adresi atanacaktır. Böylece cihazların HA rolünden bağımsız olarak her birine doğrudan erişebilirsiniz.

### Reserved HA Management Interface Yapılandırması

1. Local-Client VM üzerinde bir web tarayıcısı açın.
2. Local-FortiGate GUI arayüzüne aşağıdaki bilgilerle giriş yapın:

   - **URL:** `https://10.0.1.254`
   - **Username:** `admin`
   - **Password:** `password`

3. **System > HA** menüsüne gidin.
4. `Local-FortiGate` cihazına sağ tıklayın.
5. Açılan menüden **Edit** seçeneğine tıklayın.

![Local-FortiGate HA Ayarları](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_3_HA_Management_Interface_1.png)

6. **Management Interface Reservation** seçeneğini etkinleştirin.
7. **Interface** alanından `port7` arayüzünü seçin.
8. Yapılandırmayı kaydetmek için **OK** butonuna tıklayın.

> **Bilgi:** `port7`, `port3` ile aynı LAN segmentine bağlıdır.

---

## 3. Reserved HA Management Interface Üzerinden Primary FortiGate Erişimi

Bu bölümde Reserved HA Management Interface olarak belirlenen port7 arayüzünü yapılandıracak ve Primary FortiGate cihazına bu arayüz üzerinden erişimi doğrulayacaksınız.

### Primary FortiGate port7 Yapılandırması

1. Local-FortiGate CLI konsoluna bağlanın.
2. Aşağıdaki kullanıcı bilgileriyle giriş yapın:

   - **Username:** `admin`
   - **Password:** `password`

3. port7 arayüzünü yapılandırmak için aşağıdaki komutları çalıştırın:

```bash
config system interface

    edit port7
        set ip 10.0.1.253/24
        set allowaccess ping ssh snmp http https
    end

end
```

> **Teknik Not:** Burada kullanılan IP adresi `port3` arayüzünün bulunduğu subnet ile çakışmaktadır. FortiGate normal şartlarda çakışan subnet yapılandırmalarına izin vermez. Ancak Reserved HA Management Interface için kullanılan arayüzün routing kayıtları normal yönlendirme tablosuna dahil edilmediğinden bu yapılandırmaya izin verilir.

### Primary FortiGate Yönetim Erişiminin Test Edilmesi

4. Local-Client VM üzerinde bir web tarayıcısı açın.
5. Aşağıdaki adres üzerinden Local-FortiGate GUI arayüzüne bağlanın:

   - **URL:** `https://10.0.1.253`
   - **Username:** `admin`
   - **Password:** `password`

Bu işlem port7 arayüzüne erişimin başarılı olduğunu doğrular.

---

## 4. Reserved HA Management Interface Üzerinden Secondary FortiGate Erişimi

Bu bölümde Secondary FortiGate cihazının Reserved HA Management Interface yapılandırmasını tamamlayacak ve doğrudan yönetim erişimini doğrulayacaksınız.

### Expert Challenge! (Uzmanlık Görevi)

Remote-FortiGate CLI konsolunda aşağıdaki işlemleri gerçekleştirin:

1. Reserved HA Management Interface yapılandırmasının Secondary cihaza senkronize edildiğini doğrulayın.

```bash
show system ha
```

2. `port7` arayüzünün henüz IP yapılandırması olmadığını kontrol edin.
3. `port7` arayüzüne aşağıdaki IP adresini ve erişim izinlerini tanımlayın:

   - **IP/Netmask:** `10.0.1.252/24`
   - **Allowaccess:** Local-FortiGate port7 ile aynı.

4. Local-Client VM üzerinden Remote-FortiGate GUI arayüzüne port7 IP adresini kullanarak bağlanın.

   - **Username:** `admin`
   - **Password:** `password`

Bu işlemlerde yardıma ihtiyaç duyarsanız aşağıdaki adım adım talimatları takip edin.

### Secondary FortiGate port7 Yapılandırması

1. Remote-FortiGate CLI konsoluna bağlanın.
2. Reserved HA Management Interface yapılandırmasının Secondary cihaza senkronize edildiğini kontrol etmek için aşağıdaki komutu çalıştırın:

```bash
show system ha
```

3. Komut çıktısında aşağıdaki yapılandırma alanlarını kontrol edin:

   - `ha-mgmt-status`
   - `config ha-mgmt-interfaces`

Bu ayarların HA senkronizasyonu sonucunda zaten yapılandırılmış olması gerekir.

4. port7 arayüzünde herhangi bir yapılandırma bulunmadığını doğrulamak için aşağıdaki komutu çalıştırın:

```bash
show system interface port7
```

5. port7 arayüzünü aşağıdaki komutlarla yapılandırın:

```bash
config system interface

    edit port7
        set ip 10.0.1.252/24
        set allowaccess ping ssh snmp http https
    next

end
```

### Secondary FortiGate Yönetim Erişiminin Test Edilmesi

6. Local-Client VM üzerinde bir web tarayıcısı açın.
7. Remote-FortiGate GUI arayüzüne aşağıdaki bilgilerle bağlanın:

   - **URL:** `https://10.0.1.252`
   - **Username:** `admin`
   - **Password:** `password`

Bu işlem Secondary FortiGate cihazının port7 arayüzüne doğrudan erişilebildiğini doğrular.

### HA Yönetim IP Adresleri

Bu aşamadan sonra HA kümesindeki her cihazın kendisine ait bağımsız bir yönetim IP adresi olacaktır.

| FortiGate Cihazı | Arayüz | Yönetim IP Adresi |
|---|---|---|
| Local-FortiGate (Primary) | port7 | 10.0.1.253/24 |
| Remote-FortiGate (Secondary) | port7 | 10.0.1.252/24 |

Bu sayede her iki FortiGate cihazı da Primary veya Secondary rolünden bağımsız olarak yönetilebilir ve izlenebilir.

---

## 5. Remote-FortiGate Cihazını HA Kümesinden Ayırma

Bu bölümde Remote-FortiGate cihazını HA kümesinden çıkaracaksınız.

Cihaz HA kümesinden çıkarılırken FortiGate sizden Remote-FortiGate üzerinde bir arayüze IP adresi tanımlamanızı isteyecektir. Böylece HA bağlantısı kesildikten sonra cihaza bağımsız olarak erişmeye devam edebilirsiniz.

### Remote-FortiGate Cihazının HA Kümesinden Çıkarılması

1. Local-Client VM üzerinde bir web tarayıcısı açın.
2. Local-FortiGate GUI arayüzüne aşağıdaki bilgilerle giriş yapın:

   - **URL:** `https://10.0.1.254`
   - **Username:** `admin`
   - **Password:** `password`

3. **System > HA** menüsüne gidin.
4. `Remote-FortiGate` cihazına sağ tıklayın.
5. Açılan menüden **Remove device from HA cluster** seçeneğine tıklayın.

![Remote-FortiGate HA Kümesinden Çıkarma](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA/14_-_3_HA_Management_Interface_2.png)

6. İstendiğinde aşağıdaki arayüz ve IP yapılandırmasını girin:

| Alan | Değer |
|---|---|
| Interface | port3 |
| IP/Netmask | 10.0.1.251/24 |

7. Yapılandırmayı kaydetmek için **OK** butonuna tıklayın.

Bu işlem Remote-FortiGate cihazını HA kümesinden çıkarır.

---

## 6. Remote-FortiGate Yapılandırmasının Geri Yüklenmesi

Bu bölümde Remote-FortiGate cihazının başlangıç yapılandırmasını geri yükleyeceksiniz.

Bu işlem sonraki laboratuvar çalışmalarında Remote-FortiGate cihazını tekrar kullanabilmeniz için gereklidir.

<badge color="danger">Önemli</badge>

Bu adımları gerçekleştirmemeniz sonraki laboratuvar çalışmalarını yapmanızı engelleyebilir.

### Remote-FortiGate Başlangıç Yapılandırmasının Geri Yüklenmesi

1. Local-Client VM üzerinde bir web tarayıcısı açın.
2. Remote-FortiGate GUI arayüzüne aşağıdaki bilgilerle giriş yapın:

   - **URL:** `https://10.0.1.251`
   - **Username:** `admin`
   - **Password:** `password`

3. Arayüzün sağ üst köşesinde bulunan **admin** kullanıcı adına tıklayın.
4. **Configuration > Revisions** menüsüne gidin.

![Remote-FortiGate Configuration Revisions](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/revision-restore-remote.png)

5. Yapılandırma revizyonlarının listesini genişletmek için **+** simgesine tıklayın.
6. Açıklama (Comment) alanında `initial` yazan yapılandırmayı seçin.
7. **Revert** butonuna tıklayın.

![Remote-FortiGate Configuration Revision List](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/revision-list-remote.png)

8. Yapılandırmanın geri yüklenmesini onaylamak ve cihazı yeniden başlatmak için **OK** butonuna tıklayın.

<badge color="danger">Dikkat</badge>

Bu geri yükleme işlemi sonraki laboratuvar çalışmalarında Remote-FortiGate cihazının doğru yapılandırmayla kullanılabilmesi için zorunludur.

---

## 7. Laboratuvar Sonuçları

Bu alıştırmanın sonunda aşağıdaki işlemleri tamamlamış olmalısınız:

- [x] Primary FortiGate üzerinden Secondary FortiGate CLI erişimi gerçekleştirildi.
- [x] Reserved HA Management Interface özelliği etkinleştirildi.
- [x] Local-FortiGate üzerinde port7 yönetim arayüzü yapılandırıldı.
- [x] Local-FortiGate için `10.0.1.253/24` IP adresi tanımlandı.
- [x] Remote-FortiGate üzerinde HA yönetim yapılandırması kontrol edildi.
- [x] Remote-FortiGate üzerinde port7 yönetim arayüzü yapılandırıldı.
- [x] Remote-FortiGate için `10.0.1.252/24` IP adresi tanımlandı.
- [x] Her iki FortiGate cihazına bağımsız yönetim erişimi doğrulandı.
- [x] Remote-FortiGate HA kümesinden çıkarıldı.
- [x] Remote-FortiGate port3 arayüzüne `10.0.1.251/24` IP adresi tanımlandı.
- [x] Remote-FortiGate başlangıç yapılandırması (`initial`) geri yüklendi.

### Kullanılan Önemli CLI Komutları

| CLI Komutu | Açıklama |
|---|---|
| `execute ha manage <id> admin` | Primary cihaz üzerinden Secondary cihazın CLI arayüzüne erişir. |
| `get system status` | FortiGate cihazının genel durumunu ve HA rolünü görüntüler. |
| `show system ha` | HA yapılandırmasını görüntüler. |
| `show system interface port7` | port7 arayüzünün yapılandırmasını görüntüler. |
| `config system interface` | Ağ arayüzü yapılandırma moduna girer. |
| `set ip 10.0.1.253/24` | Arayüze IP adresi tanımlar. |
| `set allowaccess ping ssh snmp http https` | Yönetim ve erişim protokollerini etkinleştirir. |
| `exit` | Mevcut CLI oturumundan veya yönetilen cihaz oturumundan çıkar. |

**LAB-14 - Exercise 3 tamamlandı.**
