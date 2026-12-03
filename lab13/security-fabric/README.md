# LAB-13 > Security Fabric (Güvenlik Yapısı)

## Genel Bakış

Bu laboratuvarda Fortinet Security Fabric (Güvenlik Yapısı) mimarisinin nasıl yapılandırılacağını öğreneceksiniz. Security Fabric yapılandırmasını tamamladıktan sonra fiziksel ve mantıksal topoloji görünümlerine erişeceksiniz.

## Hedefler

Bu laboratuvarın sonunda aşağıdaki işlemleri gerçekleştirebileceksiniz:

- Local-FortiGate (Root) ve ISFW (Downstream) cihazları arasında Security Fabric yapılandırmasını gerçekleştirmek.
- Local-FortiGate (Root) ve Remote-FortiGate (Downstream) cihazları arasında Security Fabric yapılandırmasını gerçekleştirmek.

## Tamamlanma Süresi

**Tahmini süre:** 30 dakika

## Topoloji

Bu laboratuvarda, topolojide bulunan tüm FortiGate cihazlarında Security Fabric yapılandırmasını öğreneceksiniz.

Topolojideki cihazların görevleri ve bağlantıları aşağıdaki gibidir:

- **Local-FortiGate:** Security Fabric mimarisinin Root (Kök) FortiGate cihazıdır.
- **Remote-FortiGate:** Local-FortiGate cihazına IPsec tüneli üzerinden bağlı olan Downstream (Alt Seviye) FortiGate cihazıdır.
- **ISFW:** Security Fabric mimarisinde Downstream (Alt Seviye) FortiGate cihazı olarak görev yapar.
- **FortiAnalyzer:** Local-FortiGate cihazının arkasında konumlandırılmıştır ve Security Fabric içerisinde kullanılacaktır.

Local-FortiGate, Security Fabric mimarisinin merkezi yönetim noktası olan Root FortiGate olarak yapılandırılacaktır. Remote-FortiGate ve ISFW cihazları ise bu yapıya Downstream FortiGate olarak dahil edilecektir.

Remote-FortiGate ile Local-FortiGate arasındaki bağlantı IPsec VPN tüneli üzerinden sağlanmaktadır.

### Laboratuvar Topolojisi

![FortiGate Security Fabric Topolojisi](/lab13/security-fabric/images/2_Security-Fabric-Topology-7.4.png)

## Laboratuvar Senaryosu

Bu çalışmada Security Fabric mimarisi iki farklı bağlantı üzerinden yapılandırılacaktır:

1. **Yerel bağlantı:** Local-FortiGate (Root) ile ISFW (Downstream) arasında Security Fabric yapılandırması.
2. **Uzak bağlantı:** Local-FortiGate (Root) ile IPsec VPN tüneli üzerinden bağlı Remote-FortiGate (Downstream) arasında Security Fabric yapılandırması.

Yapılandırma tamamlandıktan sonra FortiGate arayüzü üzerinden Security Fabric'in fiziksel ve mantıksal topoloji görünümleri incelenecektir.

---
