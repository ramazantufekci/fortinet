# LAB-14 > High Availability (Yüksek Erişilebilirlik)

## Genel Bakış

Bu laboratuvarda, FortiGate cihazları arasında FortiGate Clustering Protocol (FGCP) kullanılarak Yüksek Erişilebilirlik (High Availability - HA) kümesinin nasıl oluşturulacağını öğreneceksiniz.

Active-Passive (Aktif-Pasif) HA modunu inceleyecek ve FortiGate HA çalışma davranışlarını gözlemleyeceksiniz.

Ayrıca, HA Failover (Yük Devretme) işlemini gerçekleştirecek ve kümede yeni Primary (Birincil) cihazın seçilme sürecini gözlemlemek için tanılama komutlarını (Diagnostic Commands) kullanacaksınız.

Son olarak, yönetim amacıyla kümedeki her bir FortiGate cihazına ayrı ayrı erişebilmek için Reserved Management Interface (Ayrılmış Yönetim Arayüzü) yapılandırmasını gerçekleştireceksiniz.

## Hedefler

Bu laboratuvarın sonunda aşağıdaki işlemleri gerçekleştirebileceksiniz:

- FortiGate cihazlarını kullanarak bir HA kümesi oluşturmak.
- HA senkronizasyonunu gözlemlemek ve tanılama komutlarının çıktılarını yorumlamak.
- HA Failover (Yük Devretme) işlemini gerçekleştirmek.
- Reserved Management Interface (Ayrılmış Yönetim Arayüzü) yapılandırarak küme üyelerini ayrı ayrı yönetmek.

## Tamamlanma Süresi

**Tahmini süre:** 40 dakika

## HA Laboratuvar Topolojisi

Gerekli yapılandırmaları her bir FortiGate cihazına yükledikten sonra mantıksal ağ topolojisi aşağıdaki şekilde değişecektir.

### HA Ağ Topolojisi

![FortiGate High Availability (HA) Ağ Topolojisi](https://flarexhtmlbucket.s3.us-west-2.amazonaws.com/operations/FortiGate_7.4_Administrator/FortiGate_Administrator/Lab_Guide/Images/HA-Network_topology.png)

## Laboratuvar Senaryosu

Bu laboratuvarda FortiGate cihazları arasında FGCP protokolü kullanılarak Active-Passive HA kümesi oluşturulacaktır.

Çalışma kapsamında aşağıdaki işlemler gerçekleştirilecektir:

1. **HA Kümesinin Oluşturulması:** FortiGate cihazları Active-Passive modunda yapılandırılarak HA kümesine dahil edilecektir.
2. **HA Senkronizasyonunun İncelenmesi:** Küme üyeleri arasındaki yapılandırma senkronizasyonu gözlemlenecek ve tanılama komutlarının çıktıları incelenecektir.
3. **Failover İşlemi:** Birincil cihazın devre dışı kalması veya rol değişimi senaryosu üzerinden HA Failover davranışı incelenecektir.
4. **Primary Seçiminin İncelenmesi:** Failover sonrasında yeni Primary cihazın nasıl seçildiği tanılama komutlarıyla analiz edilecektir.
5. **Ayrı Yönetim Erişimi:** Reserved Management Interface yapılandırılarak HA kümesindeki her FortiGate cihazına bağımsız yönetim erişimi sağlanacaktır.

## Önemli Kavramlar

| Kavram | Açıklama |
|---|---|
| FGCP | FortiGate Clustering Protocol. FortiGate HA kümesinin çalışmasını sağlayan protokoldür. |
| HA | High Availability (Yüksek Erişilebilirlik). Sistem sürekliliğini sağlamak için kullanılan mimaridir. |
| Active-Passive | Trafiği Primary cihazın işlediği, Secondary cihazın yedek olarak beklediği HA çalışma modudur. |
| Primary | HA kümesinde aktif olarak görev yapan birincil FortiGate cihazıdır. |
| Secondary | Primary cihazın yedekliğini sağlayan ikincil FortiGate cihazıdır. |
| Failover | Primary cihazın görevini başka bir küme üyesine devretmesi işlemidir. |
| HA Synchronization | Küme üyeleri arasında yapılandırma ve ilgili durum bilgilerinin senkronize edilmesidir. |
| Reserved Management Interface | HA kümesindeki cihazların her birine bağımsız yönetim erişimi sağlayan ayrılmış yönetim arayüzüdür. |

---
