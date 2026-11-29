# Merhaba, ben Hazal 👋

İstanbul Üniversitesi-Cerrahpaşa'da Bilgisayar Mühendisliği 3. sınıf öğrencisiyim, bir yandan da Elektrik-Elektronik Mühendisliği'nde çift anadal yapıyorum. Yazılımın donanımla buluştuğu yer beni en çok heyecanlandıran kısım: bir sensörden ilk doğru veriyi okuduğum an hâlâ günümü güzelleştiriyor.

Bu yaz **DeltaV Uzay Teknolojileri**'nde gömülü sistemler stajı yaptım. Propulsion, NAV ve telemetri kartlarından oluşan STM32 tabanlı bir uçuş bilgisayarında, NAV kartını FreeRTOS ile geliştirdim. IMU ve GNSS sensörlerini SPI, I2C ve UART üzerinden bağlarken pin çakışmalarından yanlış SPI ayarlarına kadar epey hata ayıkladım. Öğrendiklerimi de ekip için 27 sayfalık bir rehbere döktüm.

## 🔧 Şu an üzerinde çalıştığım şey

**[Yapay zekâ destekli hedef tespit ve takip gimbalı](https://github.com/Hazi-0/ai-target-tracking-gimbal).** Bir ESP32-CAM, Edge Impulse ile eğittiğim modelle hedefi buluyor ve konumunu kendi yazdığım CRC kontrollü UART protokolüyle bir STM32'ye gönderiyor. STM32 de FreeRTOS üzerinde çalışan bir PID ile iki servoyu sürüp kamerayı hedefe kilitli tutuyor. Proje devam ediyor, ilerledikçe buraya ekleyeceğim.

## 📂 Önceki projem

**[Yedekli ve Kesintisiz Veri Akış Sistemi](https://github.com/Hazi-0/Yedekli_ve_Kesintisiz_Veri_Akis_Sistemi):** İHA komuta-kontrol mimarilerinden esinlenerek yaptığım, Redis Pub/Sub üzerinden telemetri taşıyan ve gelen veride anomali tespiti yapan bir Python simülasyonu.

## 🛠️ Kullandıklarım

- **Diller:** C, C++, Python, C#
- **Gömülü:** STM32 (HAL, CubeMX), FreeRTOS, ARM Assembly
- **Haberleşme:** SPI, I2C, UART
- **Araçlar:** STM32CubeIDE, STM32 Studio, u-center, Xilinx ISE (VHDL), Git, Redis
- **Sensörler:** IMU (MPU-9250, LSM9DS1), GNSS (u-blox)

## 🌱 İlgilendiğim alanlar

Gömülü sistemler, aviyonik ve drone sistemleri, uç cihazlarda yapay zekâ (TinyML). Savunma ve havacılık tarafında, sahada gerçekten çalışan sistemler geliştirmek istiyorum.

## 🗣️ Diller

Türkçe (anadil), İngilizce (C1), Almanca (A2)

## 📫 Bana ulaşmak için

hazalkondakci12@gmail.com — staj, proje ya da sadece gömülü sistemler üzerine sohbet için yazabilirsiniz.

![Profil görüntüleme](https://komarev.com/ghpvc/?username=Hazi-0&label=Profil%20Görüntüleme&color=0e75b6&style=flat)
