# LAB-13: Local-FortiGate ve Remote-FortiGate Üzerinde Security Fabric Yapılandırması

Bu laboratuvarda Security Fabric ağacına yeni bir FortiGate cihazı
ekleyeceksiniz. Bu topolojide alt cihaz olan Remote-FortiGate, Security
Fabric'e katılmak için kök cihaz Local-FortiGate'e IPsec VPN üzerinden
bağlanır.

## 1. Uzmanlık Görevi

Remote-FortiGate GUI arayüzünde aşağıdaki işlemleri gerçekleştirin:

-   `port6` arayüzünde **Security Fabric Connection** seçeneğini
    etkinleştirin.
-   **To-Local-HQ1** VPN arayüzünde **Security Fabric Connection**
    seçeneğini etkinleştirin.
-   `port6` arayüzünde ağ cihazı algılamayı (**Device detection**)
    etkinleştirin.
-   **Security Fabric Connection** etkinleştirildikten sonra, kök
    FortiGate'e bağlanmak için tünel IP adresi `10.10.10.1` üzerinden
    Remote-FortiGate cihazını Security Fabric'e bağlayın.

Yardıma ihtiyaç duyarsanız veya yaptığınız işlemleri doğrulamak
isterseniz aşağıdaki adım adım talimatları izleyin.

## 2. Remote-FortiGate (Downstream) Üzerinde Security Fabric Yapılandırması

Bu bölümde Remote-FortiGate cihazını IPsec VPN üzerinden Security
Fabric'e alt FortiGate (downstream) olarak katılacak şekilde
yapılandıracaksınız.

### Remote-FortiGate arayüzlerinde Security Fabric bağlantısını etkinleştirme

1.  Remote-FortiGate GUI arayüzüne `admin` kullanıcı adı ve `password`
    parolasıyla giriş yapın.
2.  **Network \> Interfaces** menüsüne tıklayın.
3.  **port6** arayüzünü seçin ve **Edit** düğmesine tıklayın.
4.  **Administrative Access** bölümünde **Security Fabric Connection**
    kutusunu işaretleyin.
5.  **Network** bölümünde **Device detection** seçeneğinin etkin
    olduğundan emin olun.
6.  **OK** düğmesine tıklayın.
7.  **Network \> Interfaces** menüsüne dönün ve **port4** arayüzünü
    genişletin.
8.  **To-Local-HQ1** arayüzünü seçin ve **Edit** düğmesine tıklayın.
9.  **Administrative Access** bölümünde **Security Fabric Connection**
    kutusunu işaretleyin.
10. Değişiklikleri kaydetmek için **OK** düğmesine tıklayın.

### Remote-FortiGate üzerinde Security Fabric'i etkinleştirme

1.  Remote-FortiGate GUI arayüzünde **Security Fabric \> Fabric
    Connectors** menüsüne tıklayın.
2.  **Security Fabric Setup** seçeneğini ve ardından **Edit** düğmesini
    seçin.
3.  **Security Fabric role** alanında **Join Existing Fabric**
    seçeneğinin seçili olduğundan emin olun.
4.  **Upstream FortiGate IP** alanına `10.10.10.1` değerini girin.
5.  **SAML Single Sign-On** alanında **Manual** seçeneğini belirleyin.
6.  **Management IP/FQDN** alanında **Specify** seçeneğini belirleyin ve
    `10.10.10.3` değerini girin.
	![](/lab13/security-fabric/images/2_Security_Fabric_6_c.png)
7.  Yapılandırmayı kaydetmek için **OK** düğmesine tıklayın.
8.  Ayarları onaylamak için tekrar **OK** düğmesine tıklayın.

## 3. Local-FortiGate (Root) Üzerinde Remote-FortiGate Cihazına Yetki Verme

Bu bölümde Remote-FortiGate cihazının Security Fabric'e katılmasına
Local-FortiGate üzerinden izin vereceksiniz.

### Local-FortiGate üzerinde Remote-FortiGate cihazını yetkilendirme

1.  Local-FortiGate GUI arayüzüne `admin` kullanıcı adı ve `password`
    parolasıyla giriş yapın.
2.  **System \> Firmware & Registration** menüsüne tıklayın.
3.  Remote-FortiGate cihazının seri numarasına sağ tıklayın.
4.  **Authorization** seçeneğini ve ardından **Authorize** komutunu
    seçin.
	![](/lab13/security-fabric/images/2_Security_Fabric_15_a.png)
5.  Yetkilendirme işleminin tamamlanması için birkaç dakika bekleyin.
    Gerekirse sayfayı yenileyin veya Local-FortiGate GUI oturumunu
    kapatıp yeniden açın.

> **Bilgi:** Yetkilendirme tamamlandıktan sonra Remote-FortiGate
> topolojide görünür. Böylece hem ISFW hem de Remote-FortiGate, kök
> cihaz Local-FortiGate'in alt cihazları olarak listelenir. Görünümün
> güncellenmesi için sayfayı yenilemeniz gerekebilir.
![](/lab13/security-fabric/images/2_Security_Fabric_18.png)
## 4. Security Fabric Dağıtım Sonucunu Kontrol Etme

Bu bölümde Security Fabric dağıtımının sonucunu kök cihaz
Local-FortiGate üzerinden kontrol edeceksiniz.

### Local-FortiGate üzerinde Security Fabric yapısını doğrulama

1.  Local-FortiGate GUI arayüzinde **Dashboard \> Status** menüsüne
    tıklayın.

2.  **Security Fabric** bileşenini kontrol edin. Bu bileşen, Security
    Fabric içindeki tüm FortiGate cihazlarını gösterir.
	![](/lab13/security-fabric/images/2_Security_Fabric_26_a.png)

3.  **Security Fabric \> Physical Topology** menüsüne tıklayın.

    Bu sayfa, Security Fabric içindeki erişim katmanı cihazlarının
    görsel gösterimini sunar.
	![](/lab13/security-fabric/images/2_Security_Fabric_27_a.png)

4.  Topoloji görünümünü yenilemek için gerekirse **Update Now**
    düğmesine tıklayın.

    Topoloji görünümünüz örnek ekran görüntüsüyle birebir aynı
    olmayabilir.

5.  **Security Fabric \> Logical Topology** menüsüne tıklayın.

    Bu pano, Security Fabric içindeki her cihazın hangi arayüzler
    üzerinden bağlantı kurduğuna ilişkin bilgileri gösterir.
![](/lab13/security-fabric/images/2_Security_Fabric_28_a.png)
6.  Topoloji görünümünü güncellemek için gerekirse **Update Now**
    düğmesine tıklayın.

> **Bilgi:** Topoloji görünümünüz örnek ekran görüntüsüyle birebir aynı
> olmayabilir. En azından Local-FortiGate, Remote-FortiGate ve ISFW
> cihazlarını topoloji görünümünde görmelisiniz.

Linux sanal makinelerinden trafik oluşturarak bu makinelerin de topoloji
görünümünde gösterilmesini sağlayabilirsiniz.

## 5. Laboratuvar Kontrol Listesi

  -----------------------------------------------------------------------
  Kontrol                             Beklenen sonuç
  ----------------------------------- -----------------------------------
  Remote-FortiGate `port6` üzerinde   Etkin
  Security Fabric Connection          

  Remote-FortiGate `port6` üzerinde   Etkin
  Device detection                    

  Remote-FortiGate `To-Local-HQ1` VPN Etkin
  arayüzünde Security Fabric          
  Connection                          

  Remote-FortiGate Security Fabric    Join Existing Fabric
  rolü                                

  Upstream FortiGate IP               `10.10.10.1`

  SAML Single Sign-On                 Manual

  Management IP/FQDN                  `10.10.10.3`

  Local-FortiGate üzerinde            Authorize edilmiş
  Remote-FortiGate yetkilendirmesi    

  Security Fabric topolojisi          Local-FortiGate, Remote-FortiGate
                                      ve ISFW görüntüleniyor
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**Laboratuvar tamamlandı.** Remote-FortiGate cihazının IPsec VPN tüneli
üzerinden Local-FortiGate kök cihazına bağlandığını, yetkilendirildiğini
ve Security Fabric topolojisinde ISFW ile birlikte göründüğünü
doğrulayın.
