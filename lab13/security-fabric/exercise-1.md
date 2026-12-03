# LAB-13: Local-FortiGate ve ISFW Üzerinde Security Fabric Yapılandırması

Bu laboratuvarda, Local-FortiGate (kök cihaz) ile ISFW (alt cihaz)
arasında Security Fabric yapısını yapılandıracaksınız.

## 1. Local-FortiGate (Root) Üzerinde FortiAnalyzer Loglamasını Yapılandırma

Security Fabric'in kök cihazını, tüm logları FortiAnalyzer'a gönderecek
şekilde yapılandıracaksınız. Alt cihazlar Security Fabric üyesi
olduklarında bu ayarlar otomatik olarak diğer cihazlara aktarılır.

> **Bilgi:** Bu laboratuvar için FortiAnalyzer, topolojideki tüm
> FortiGate cihazlarından gelen kayıt isteklerini kabul edecek şekilde
> önceden yapılandırılmıştır.

### Local-FortiGate cihazını FortiAnalyzer'a log gönderecek şekilde yapılandırma

1.  Local-FortiGate GUI arayüzüne `admin` kullanıcı adı ve `password`
    parolasıyla giriş yapın.
2.  **Security Fabric \> Fabric Connectors** menüsüne tıklayın.
3.  **Logging & Analytics** seçeneğini belirleyin ve **Edit** düğmesine
    tıklayın.
    ![](/lab13/security-fabric/images/1_FAZ_config1.png)
4.  **FortiAnalyzer Logging** seçeneğini etkinleştirin 
 ![](/lab13/security-fabric/images/1_FAZ_config3.png)
5.  Ayarları, laboratuvar kılavuzundaki örnek ekran görüntüsünde
    gösterildiği şekilde düzenleyin.
    ![](/lab13/security-fabric/images/1_FAZ_config2.png)
6.  **OK** düğmesine tıklayın.
7.  Açılan doğrulama penceresinde **Accept** düğmesine tıklayın.
     ![](/lab13/security-fabric/images/1_FAZ_config4.png)
8.  **Security Fabric \> Fabric Connectors \> Logging & Analytics**
    bölümündeki durumun **Connected** olduğunu doğrulayın.![](/lab13/security-fabric/images/1_FAZ_config5.png)

## 2. Local-FortiGate (Root) Üzerinde Security Fabric Yapılandırması

Bu bölümde Security Fabric'in kök cihazını yapılandıracaksınız.

### Local-FortiGate arayüzlerinde Security Fabric bağlantısını etkinleştirme

1.  Local-FortiGate GUI arayüzüne `admin` kullanıcı adı ve `password`
    parolasıyla giriş yapın.
2.  **Network \> Interfaces** menüsüne tıklayın.
3.  **port3** arayüzünü seçin ve **Edit** düğmesine tıklayın.
4.  **Administrative Access** bölümünde **Security Fabric Connection**
    kutusunu işaretleyin.
5.  **Network** bölümünde **Device detection** seçeneğini etkinleştirin.![](/lab13/security-fabric/images/2_Security_Fabric_1_a.png)
6.  **OK** düğmesine tıklayın.
7.  **Network \> Interfaces** menüsüne dönün ve **port1** arayüzünü
    genişletin.
8.  **To-Remote-HQ2** arayüzünü seçin ve **Edit** düğmesine tıklayın.
9.  **Administrative Access** bölümünde **Security Fabric Connection**
    kutusunu işaretleyin.
10. **OK** düğmesine tıklayın.

### Durup düşünün!

**Security Fabric Connection** seçeneğini Local-FortiGate üzerindeki hem
**port3** hem de **To-Remote-HQ2** arayüzlerinde neden etkinleştirmeniz
gerekiyor?

Çünkü iki alt FortiGate cihazı, sırasıyla bu arayüzler üzerinden kök
FortiGate olan Local-FortiGate'e bağlanır. Alt cihazların Security
Fabric'e katılabilmesi için kök FortiGate'in bu arayüzlerde Security
Fabric bağlantılarına izin vermesi gerekir.

### Local-FortiGate üzerinde Security Fabric'i etkinleştirme

1.  Local-FortiGate GUI arayüzünde **Security Fabric \> Fabric
    Connectors** menüsüne tıklayın.
2.  **Security Fabric Setup** seçeneğini ve ardından **Edit** düğmesini
    seçin.
3.  **Security Fabric Settings** bölümündeki **Security Fabric role**
    alanında **Serve as Fabric Root** seçeneğini belirleyin.
4.  Aşağıdaki ayarları yapılandırın:

  -----------------------------------------------------------------------
  Alan                                Değer
  ----------------------------------- -----------------------------------
  Allow other Security Fabric devices Etkin (Enable)
  to join                             

  İzin verilen arayüzler              `port3`, `To-Remote-HQ2` (her iki
                                      arayüz de seçili olmalı)

  Fabric name                         `fortinet`
  -----------------------------------------------------------------------
![](/lab13/security-fabric/images/2_Security_Fabric_4.png)
5.  **OK** düğmesine tıklayın.

## 3. ISFW Üzerinde Security Fabric Yapılandırması

Bu bölümde ISFW cihazını, Security Fabric'e alt FortiGate (downstream)
olarak katılacak şekilde yapılandıracaksınız.

### Uzmanlık görevi

ISFW GUI arayüzünde aşağıdaki işlemleri kendiniz gerçekleştirmeyi
deneyin:

-   `port1` arayüzünde **Security Fabric Connection** seçeneğini
    etkinleştirin.
-   Bu arayüzde **Device detection** özelliğini etkinleştirin.
-   **Security Fabric Connection** etkinleştirildikten sonra ISFW
    cihazını, kök cihazı Local-FortiGate olan Security Fabric'e
    bağlayın.

Yardım almak veya yapılandırmanızı doğrulamak için aşağıdaki adımları
izleyin.

### ISFW arayüzünde Security Fabric bağlantısını etkinleştirme

1.  ISFW GUI arayüzüne `admin` kullanıcı adı ve `password` parolasıyla
    giriş yapın.
2.  **Network \> Interfaces** menüsüne tıklayın.
3.  **port1** arayüzünü seçin ve **Edit** düğmesine tıklayın.
4.  **Administrative Access** bölümünde **Security Fabric Connection**
    kutusunun işaretli olduğunu doğrulayın.
5.  **Network** bölümünde **Device detection** seçeneğini etkinleştirin.![](/lab13/security-fabric/images/2_Security_Fabric_5.png)
6.  **OK** düğmesine tıklayın.

### ISFW cihazını mevcut Security Fabric'e katma (downstream)

1.  ISFW GUI arayüzünde **Security Fabric \> Fabric Connectors**
    menüsüne tıklayın.
2.  **Security Fabric Setup** seçeneğini ve ardından **Edit** düğmesini
    seçin.
3.  **Security Fabric Settings** bölümündeki **Security Fabric role**
    alanında **Join Existing Fabric** seçeneğini belirleyin. ![](/lab13/security-fabric/images/ISFW-Telemtry.png)
4.  **Upstream FortiGate IP** alanına `10.0.1.254` IP adresini girin.
5.  **SAML Single Sign-On** alanında **Manual** seçeneğini belirleyin.
6.  **Management IP/FQDN** alanında **Specify** seçeneğini belirleyin ve
    `10.0.1.200` değerini girin.
7.  **Management port** alanında **Specify** seçeneğini belirleyin ve
    `443` değerini girin.![](/lab13/security-fabric/images/2_Security_Fabric_6a.png)
8.  **OK** düğmesine tıklayın.
9.  Ayarları onaylamak için tekrar **OK** düğmesine tıklayın.

> **Bilgi:** Security Fabric etkinleştirildikten sonra ISFW üzerinde
> FortiAnalyzer loglaması da etkinleştirilir. Alt FortiGate cihazları,
> Security Fabric'e katıldıklarında FortiAnalyzer ayarlarını kök
> FortiGate cihazından alır.

## 4. Local-FortiGate (Root) Üzerinde ISFW Cihazına Yetki Verme

Bu bölümde ISFW cihazının Security Fabric'e katılmasına Local-FortiGate
üzerinden izin vereceksiniz.

### Local-FortiGate üzerinde ISFW cihazını yetkilendirme

1.  Local-FortiGate GUI arayüzünde **System \> Firmware & Registration**
    menüsüne tıklayın.
2.  ISFW FortiGate cihazının seri numarasına sağ tıklayın.
3.  **Authorization** seçeneğini ve ardından **Authorize** komutunu
    seçin.![](/lab13/security-fabric/images/2_Security_Fabric_8_a.png)
4.  Yetkilendirme işleminin tamamlanması için birkaç dakika bekleyin.
    Gerekirse sayfayı yenileyin veya Local-FortiGate GUI oturumunu
    kapatıp yeniden açın.
5.  Yetkilendirme tamamlandığında ISFW cihazının **Security Fabric
    topology** bölümünde göründüğünü doğrulayın. Bu, ISFW cihazının
    Security Fabric'e başarıyla katıldığını gösterir.
6.  **ISFW** simgesinin üzerine gelerek güvenlik duvarı ayarlarının
    özetini görüntüleyin ve cihazın Security Fabric'e doğru şekilde
    kaydedildiğini doğrulayın.![](/lab13/security-fabric/images/1_ISFW_registered.png)

## 5. Security Fabric Dağıtım Sonucunu Kontrol Etme

Bu bölümde Local-FortiGate (root) üzerinden Security Fabric dağıtımını
kontrol edeceksiniz.

### Local-FortiGate üzerinde Security Fabric yapısını doğrulama

1.  Local-Client sanal makinesinde yeni bir tarayıcı penceresi açın.

2.  `https://www.fortinet.com` adresine gidin.

    Bu işlem, Local-Client sanal makinesinden trafik oluşturur. Böylece
    cihaz, topoloji görünümlerinde görüntülenebilir.

3.  Local-FortiGate GUI arayüzünde **Dashboard \> Status** menüsüne
    tıklayın.

4.  **Security Fabric** bileşenini kontrol edin. Bu bileşen, Security
    Fabric'e katılmış FortiGate cihazlarını gösterir.![](/lab13/security-fabric/images/2_Security_Fabric_10_a.png)

5.  Local-FortiGate GUI arayüzünde **Security Fabric \> Physical
    Topology** menüsüne tıklayın.

6.  Topoloji görünümünü güncellemek için **Update Now** düğmesine
    tıklayın.

    Bu sayfa, Security Fabric içindeki erişim katmanı cihazlarının
    görsel gösterimini sunar. Topoloji görünümünüz örnek ekran
    görüntüsüyle birebir aynı olmayabilir.
![](/lab13/security-fabric/images/2_security_1_device.png)
7.  Local-FortiGate GUI arayüzünde **Security Fabric \> Logical
    Topology** menüsüne tıklayın.

    Bu pano, Security Fabric içindeki cihazları birbirine bağlayan
    arayüzler hakkında bilgi gösterir.
![](/lab13/security-fabric/images/2_security_1_device_logicalview.png)
## 6. Laboratuvar Kontrol Listesi

  -----------------------------------------------------------------------
  Kontrol                             Beklenen sonuç
  ----------------------------------- -----------------------------------
  Local-FortiGate üzerinde            Etkin
  FortiAnalyzer Logging               

  Logging & Analytics bağlantı durumu Connected

  Local-FortiGate `port3` üzerinde    Etkin
  Security Fabric Connection          

  Local-FortiGate `port3` üzerinde    Etkin
  Device detection                    

  Local-FortiGate `To-Remote-HQ2`     Etkin
  üzerinde Security Fabric Connection 

  Local-FortiGate Security Fabric     Serve as Fabric Root
  rolü                                

  Fabric adı                          `fortinet`

  Fabric'e katılmaya izin verme       Etkin

  ISFW `port1` üzerinde Security      Etkin
  Fabric Connection                   

  ISFW `port1` üzerinde Device        Etkin
  detection                           

  ISFW Security Fabric rolü           Join Existing Fabric

  Upstream FortiGate IP               `10.0.1.254`

  Management IP/FQDN                  `10.0.1.200`

  Management port                     `443`

  ISFW yetkilendirmesi                Local-FortiGate üzerinde Authorize
                                      edilmiş

  Security Fabric topolojisi          ISFW cihazı görüntüleniyor
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**Laboratuvar tamamlandı.** ISFW cihazının Local-FortiGate kök cihazına
bağlı olarak Security Fabric topolojisinde göründüğünü ve FortiAnalyzer
loglama ayarlarının alt cihaza aktarıldığını doğrulayın.
