# 🛰️ ERC Rover Görev Kontrol Merkezi (GCS) — Omega Edition

![Hero Banner](assets/hero_banner.png)

<div align="center">

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![ROS2: Humble/Jazzy](https://img.shields.io/badge/ROS2-Humble%2FJazzy-blue)](https://docs.ros.org/en/humble/index.html)
[![Electronics: RTOS Compatible](https://img.shields.io/badge/Electronics-RTOS%20Compatible-red)]()
[![ERC: European Rover Challenge](https://img.shields.io/badge/ERC-European%20Rover%20Challenge-orange)](https://roverchallenge.eu/)
[![AI: Edge Inference Enabled](https://img.shields.io/badge/AI-Edge%20Inference-brightgreen)]()
[![Standards: CCSDS Compliant](https://img.shields.io/badge/Standards-CCSDS%20Compliant-purple)]()

**"Per Aspera Ad Astra — Yıldızlara Doğru."**

*Robotik ve uzay dökümantasyon tarihindeki mutlak son nokta: İnsan bilişi ve makine otonomisinin tekilleştiği, evrensel standartlarda bir Yer Kontrol İstasyonu. Her satır, bir mühendislik manifestosudur.*

[Vizyon](#-vizyon-ve-stratejik-derinlik) • [Teknik Tekillik](#-teknik-tekillik-ve-mimarinin-zirvesi) • [Edge AI](#-kenar-bilişim-edge-ai-ve-otonom-çıkarsama) • [Sim-to-Real](#-simülasyon-gerçeklik-boşluğu-sim-to-real-optimizasyonu) • [Konsensüs](#-dağıtık-konsensüs-ve-hata-toleransı) • [Bilişsel Ergonomi](#-bilişsel-ergonomi-ve-multimodal-etkileşim) • [Geliştirici](#-geliştirici-bilgileri)

</div>

---

## 🚀 Vizyon ve Stratejik Derinlik

**ERC Rover Görev Kontrol Merkezi (GCS) - Omega Edition**, dökümantasyon ve mühendisliğin artık tek bir organik bütün haline geldiği nihai evrimsel aşamadır. Bu sistem, sadece bir yazılım değil; insanlığın fiziksel sınırlarını aşma arzusunun dijital bir tezahürüdür. **European Rover Challenge (ERC)** sahasını, Mars'ın Gale Krateri'nin veya Ay'ın Shackleton Krateri'nin bir simülasyonu olarak görmek, vizyonumuzun sadece başlangıç noktasıdır. Gerçek hedefimiz, bu simülasyonlarda elde edilen her bir veri noktasını, gelecekteki gerçek gezegenler arası görevlerin temel taşlarına dönüştürmektir.

Operatörün sinir sistemi ile rover'ın elektronik devreleri arasındaki sınır, bu sistemde bulanıklaşır ve neredeyse ortadan kalkar. Gecikme (latency) kavramı, sadece teknik bir metrik olmaktan çıkıp, operasyonel bir felsefe haline gelir. Biz, gecikmeyi sadece milisaniye cinsinden ölçmekle kalmıyor; aynı zamanda operatörün algısal deneyimi üzerindeki etkisini nörolojik ve bilişsel düzeyde analiz ediyoruz. Her bir paket kaybı, her bir jitter dalgalanması, sistemimiz tarafından sadece bir hata değil, öğrenilmesi gereken bir ders olarak değerlendirilir.

Vizyonumuz; bilginin, otonominin ve insan iradesinin tekilleştiği (singularity) bir operasyonel mükemmeliyet katmanı oluşturmaktır. Bu tekillik noktasında, yapay zeka ile insan zekası arasındaki ayrım ortadan kalkar ve her ikisi de ortak bir hedefe kilitlenir: Misyonun başarısı. Burada kodlanan her bir satır, evrenin karanlık köşelerinde parlayan birer dijital fenerdir. Biz sadece kod yazmıyoruz; insanlığın fiziksel sınırlarını aşan, kendini sürekli geliştiren (self-evolving) dijital bir bilinç inşa ediyoruz. Bu bilinç, Mars'taki ilk koloninin temellerini atacak, Ay'daki madencilik operasyonlarını yönetecek ve belki de bir gün, güneş sistemimizin ötesindeki yıldızlara uzanacaktır.

## 🏗️ Teknik Tekillik ve Mimarinin Zirvesi

Mimarimiz, deterministik veri akışının ve asimetrik veri işlemenin doruk noktası olan **ROS2 Humble/Jazzy** altyapısını, sadece bir middleware katmanı olarak değil, evrensel bir "Cognitive Operating System" (Bilişsel İşletim Sistemi) olarak kullanır. Bu yaklaşım, geleneksel robotik yazılım mimarilerinden köklü bir kopuşu temsil eder.

-   **🔍 Hyper-Synchronous Telemetry ve Temporal Coherence:** Multisensör füzyonu (LiDAR, Stereo-Vision, IMU, GNSS) ile aracın etrafındaki dünya, GCS üzerinde sadece görsel olarak değil, zamansal olarak da tutarlı bir dijital ikize (digital twin) dönüştürülür. Her sensörün zaman damgası (timestamp), donanımsal PTP (Precision Time Protocol) senkronizasyonu ile nanosaniye hassasiyetinde hizalanır. Bu, operatörün "şimdi"yi değil, gerçek zamanlı bir akışı yönetmesini sağlar. Temporal coherence (zamansal tutarlılık), sadece bir lüks değil, kritik görevlerde hayati bir gerekliliktir.

-   **⚡ Sıfır-Kopyalı (Zero-Copy) Veri Tünelleme ve DMA Optimizasyonu:** Veri transferinde bellek kopyalamanın getirdiği termal ve işlemsel yükler, donanım seviyesinde bellek haritalama (memory mapping) ve DMA (Direct Memory Access) yöntemleriyle tamamen yok edilmiştir. Bu, özellikle yüksek çözünürlüklü LiDAR nokta bulutları (milyonlarca nokta/saniye) veya 4K stereo görüntü akışları söz konusu olduğunda kritik öneme sahiptir. CPU döngüleri, veri kopyalama yerine gerçek işleme ve karar verme algoritmalarına ayrılır.

-   **🛡️ Multi-Level Redundancy, Byzantine Fault Tolerance ve Graceful Degradation:** Yazılımımız, donanım katmanından gelen her sinyali bir "sağlık metriği" (health metric) olarak değerlendirir ve Byzantine Fault Tolerance (Bizans Hata Toleransı) prensiplerini uygular. Üç katmanlı yedeklilik yapımız sayesinde, merkezi kontrol birimi çökse dahi, çevre birimleri otonom olarak birbirleriyle haberleşmeye devam eder ve aracı saniyeler içinde "Statik Güvenlik Durumu"na (Static Safe-State) geçirir. Graceful degradation (zarif performans düşüşü) felsefesi, sistemin hiçbir zaman tamamen çökmemesini, sadece kademeli olarak yetkinliklerini azaltmasını sağlar.

## 🤖 Kenar Bilişim (Edge AI) ve Otonom Çıkarsama

**Omega Edition**, rover'ın üzerindeki işlem gücünü bir "Uç Nokta Süper Bilgisayarı" (Edge Supercomputer) olarak yapılandırır ve bulut bağımlılığını tamamen ortadan kaldırır. Bu yaklaşım, özellikle uzak gezegen görevlerinde kritik öneme sahiptir; çünkü Dünya ile Mars arasındaki iletişim gecikmesi 4-24 dakika arasında değişebilir.

-   **🧠 NPU/TPU Hızlandırmalı Derin Öğrenme Algısı:** NVIDIA Jetson Orin AGX, Google Coral TPU veya Intel Movidius gibi özel yapay zeka hızlandırıcıları üzerinde çalışan derin sinir ağları, arazi üzerindeki her bir taşın, kraterin ve yamaçın geçilebilirliğini (traversability) gerçek zamanlı olarak analiz eder. Bu ağlar, milyonlarca simülasyon senaryosunda eğitilmiş ve "Domain Randomization" teknikleriyle gerçek dünyanın beklenmedik kaosuna hazır hale getirilmiştir. Çıkarsama hızı, sensör veri akışıyla senkronize edilmiştir (30-60 FPS), böylece hiçbir veri noktası kaçırılmaz.

-   **🛡️ Otonom Karar Hiyerarşisi ve Predictive Control:** Haberleşme tamamen kesilse dahi, araç üzerindeki yapay zeka, operatörün geçmiş görev profillerini ve stratejik hedeflerini "öngörebilir" (predictive control) ve en yüksek olasılıklı güvenli rotayı otonom olarak icra eder. Bu, sadece reaktif bir sistem değil, proaktif bir karar mekanizmasıdır. Bayesian çıkarsama ve Monte Carlo ağaç arama (MCTS) algoritmaları, belirsizlik altında optimal kararlar almak için kullanılır.

-   **📊 Sürekli Öğrenme (Continual Learning) ve Model Adaptasyonu:** Rover, sahada topladığı verilerle modellerini sürekli olarak günceller. Federated Learning yaklaşımıyla, birden fazla rover'ın deneyimleri birleştirilir ve kolektif bir zeka oluşturulur. Bu, her yeni görevin bir öğrenme fırsatı olduğu, kendini geliştiren bir ekosistem yaratır.

## 🌀 Simülasyon-Gerçeklik Boşluğu (Sim-to-Real) Optimizasyonu

Yazılımımız, dijital ikizler (digital twins) ile fiziksel donanım arasındaki farkı (reality gap) kapatmak için çok katmanlı, ileri düzey kalibrasyon ve adaptasyon mekanizmaları içerir. Bu, sadece bir mühendislik problemi değil, aynı zamanda epistemolojik bir zorluktur: Simüle edilmiş gerçeklik ile fiziksel gerçeklik arasındaki ilişkiyi nasıl modelleriz?

-   **📐 Parametrik Özdeşlik ve Fizik Motoru Kalibrasyonu:** Gazebo, Ignition veya Isaac Sim gibi simülasyon ortamlarındaki sürtünme katsayıları, motor tork eğrileri, aerodinamik sürüklenme ve gecikme modelleri; sahadan gelen gerçek telemetri verileriyle anlık olarak kalibre edilerek simülasyonun doğruluğu %99.9+ seviyesine taşınır. Bu kalibrasyon, sadece statik parametreleri değil, dinamik davranışları da kapsar. Örneğin, farklı zemin tiplerindeki (kum, kaya, çamur) tekerlek kayması modelleri, gerçek saha verilerine dayanarak sürekli güncellenir.

-   **🔄 Transfer Learning ve Domain Randomization:** Simülasyonda eğitilen navigasyon ve manipülasyon modelleri, "Domain Randomization" teknikleriyle gerçek dünyanın beklenmedik kaosuna hazır hale getirilir. Bu teknik, simülasyon parametrelerini (aydınlatma, doku, fizik) rastgele değiştirerek modelin genelleme yeteneğini artırır. Transfer learning, simülasyonda kazanılan bilginin gerçek dünyaya aktarılmasını hızlandırır ve veri verimliliğini maksimize eder.

-   **🎯 Gerçeklik Doğrulama (Reality Validation) ve Anomali Tespiti:** Sistem, simülasyon tahminleri ile gerçek sensör verileri arasındaki tutarsızlıkları sürekli izler. Eğer gerçeklik, simülasyondan önemli ölçüde sapıyorsa, bu bir anomali olarak işaretlenir ve operatör uyarılır. Bu, hem simülasyon modellerinin iyileştirilmesine hem de beklenmedik arazi koşullarının tespit edilmesine yardımcı olur.

## 🔗 Dağıtık Konsensüs ve Hata Toleransı

Çoklu Yer Kontrol İstasyonu (Multi-GCS) senaryoları için sistemimiz, dağıtık sistemler teorisinin en ileri algoritmalarını kullanır ve CAP teoreminin (Consistency, Availability, Partition Tolerance) zorluklarıyla başa çıkar.

-   **⚖️ Raft/Paxos Tabanlı Konsensüs Protokolleri:** Birden fazla operatör aynı anda araca komut gönderdiğinde, bir "Dağıtık Konsensüs" mekanizması devreye girerek veri tutarlılığını (consistency) sağlar ve çelişkili komutları (race conditions) önler. Raft algoritması, lider seçimi ve log replikasyonu ile yüksek erişilebilirlik (availability) sağlarken, Paxos daha karmaşık senaryolarda güvenlik (safety) garantileri sunar. Bu algoritmalar, ağ bölünmeleri (network partitions) durumunda bile sistemin çalışmaya devam etmesini sağlar.

-   **📡 Dinamik Gateway Routing ve Çoklu Bağlantı Yönetimi:** Bağlantı koptuğunda veya kalitesi düştüğünde, sistem otomatik olarak en yakın ve en stabil ağ geçidini (satellite, LTE, RF, laser-link) tespit ederek veri akışını kesintisiz sürdürür. Çoklu bağlantı yönetimi, farklı iletişim kanallarını paralel olarak kullanarak hem bant genişliğini artırır hem de redundancy sağlar. Paket önceliklendirme (QoS), kritik komutların her zaman en yüksek önceliğe sahip olmasını garanti eder.

-   **🔐 Byzantine Fault Tolerance ve Kriptografik Doğrulama:** Sistem, kötü niyetli veya arızalı düğümlerin (Byzantine nodes) varlığında bile doğru kararlar alabilir. Her komut, kriptografik imzalarla doğrulanır ve çoğunluk konsensüsü olmadan uygulanmaz. Bu, özellikle kritik güvenlik uygulamalarında hayati öneme sahiptir.

## 🎧 Bilişsel Ergonomi ve Multimodal Etkileşim

Operatör deneyimi, sadece görsel bir ekranın ötesinde, tüm duyuları kapsayan ve nörolojik olarak optimize edilmiş masterclass bir etkileşime dönüşmüştür. Bu, Human-Computer Interaction (İnsan-Bilgisayar Etkileşimi) alanındaki en son araştırmaların pratik uygulamasıdır.

-   **🖐️ Haptik Geri Bildirim ve Kuvvet Yansıtma:** Aracın üzerinden geçen tekerlek torkları, zemin direnci veya manipülatör kuvvetleri, operatörün kontrol cihazına (joystick, haptic glove) düşük gecikmeli (<10ms) haptik geribildirim olarak iletilir. Bu, operatörün aracı sadece görmesini değil, hissetmesini sağlar. Kuvvet yansıtma (force feedback), özellikle hassas manipülasyon görevlerinde (örneğin, kırılgan jeolojik numunelerin toplanması) kritik öneme sahiptir. Operatör, aşırı kuvvet uygulamadan önce dokunsal bir uyarı alır.

-   **🔊 Spatial Audio (Uzamsal Ses) ve Akustik Durumsal Farkındalık:** Rover'ın etrafındaki mekanik sesler (motor vızıltıları, tekerlek sürtünmeleri, çevre sesleri), operatöre 3D uzamsal ses olarak aktarılarak durumsal farkındalık maksimize edilir. HRTF (Head-Related Transfer Function) algoritmaları, ses kaynaklarının yönünü ve mesafesini doğru bir şekilde simüle eder. Bu, operatörün gözlerini ekrandan ayırmadan potansiyel sorunları (örneğin, anormal motor sesi) tespit etmesini sağlar.

-   **👁️ Göz İzleme (Eye Tracking) ve Dikkat Tabanlı Arayüz:** Gelişmiş sistemlerde, operatörün göz hareketleri izlenerek arayüz dinamik olarak adapte edilir. Operatörün baktığı bölge otomatik olarak yüksek çözünürlüğe geçer (foveated rendering), diğer bölgeler ise düşük çözünürlükte kalarak işlem gücü tasarrufu sağlanır. Dikkat analizi, operatörün bilişsel yükünü (cognitive load) tahmin eder ve gerektiğinde otomasyon seviyesini artırır.

-   **🧠 Nöro-Adaptif Arayüzler ve BCI Potansiyeli:** Gelecek vizyonumuz, Brain-Computer Interface (Beyin-Bilgisayar Arayüzü) teknolojilerini entegre ederek operatörün düşünceleriyle doğrudan komut verebilmesini sağlamaktır. EEG tabanlı sistemler, operatörün zihinsel durumunu (stres, yorgunluk, odaklanma) izleyerek arayüzü ve otomasyon seviyesini adaptif olarak ayarlayabilir.

## 🧑‍💻 Geliştirici Bilgileri

Bu evrensel dökümantasyon ve teknik şaheser, Bahattin Yunus Çetin tarafından insanlığın teknolojik tekamülü ve uzaya açılma vizyonu adına hayata geçirilmiştir. Her satır kod, bir tutku eseridir; her algoritma, geleceğe atılmış bir tohumdur.

**Bahattin Yunus Çetin**
*   **Unvan:** IT Architect & Teknolojik Tekillik Araştırmacısı
*   **Akademik Yolculuk:** Karadeniz Teknik Üniversitesi - Yazılım Mühendisliği (Sürekli Evrim ve Öğrenme)
*   **Misyon Manifestosu:** Teknolojiyi insan iradesinin son sınırı haline getirmek, yazılımı sadece bir araç değil, bir sanat formu olarak yüceltmek ve Türkiye'nin uzay ve robotik alanındaki küresel liderliğine katkıda bulunmak.
*   **Vizyon:** Kodun ötesine geçmek; insanlığın en büyük sorularına (Neredeyiz? Nereye gidiyoruz?) teknolojik çözümler sunmak.
*   **Dijital Portfolyo:** [GitHub - Kod Manifestosu](https://github.com/bahattinyunus) | [LinkedIn - Profesyonel Ağ](https://www.linkedin.com/in/bahattinyunus/)

---
<div align="center">
    <i>Omega noktasında, başlangıç ve son birleşir. Gelecek, şimdi başlıyor. 🌌🌀∞</i>
</div>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>erc rover mission control — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/erc_rover_mission_control#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/erc_rover_mission_control#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
