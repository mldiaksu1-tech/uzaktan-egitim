# uzaktan-egitim
Uzaktan eğitim sistemini anlatmış olduğum bir site tasarladım.

<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Uzaktan Eğitim Sisteminin Doğuşu</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* Genel Stil */
        body {
            background: linear-gradient(to right, #c5d6f1, #dce9ff);
            font-family: 'Roboto', sans-serif;
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        header {
            background-color: #1c2a41;
            color: #fff;
            padding: 30px 20px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        header h1 {
            margin: 0;
            font-size: 2.2em;
        }

        /* İçerik Kartları */
        .container {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .card {
            background: #fff;
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            transition: transform 0.2s ease-in-out;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h2 {
            color: #22306a;
            margin-top: 0;
            font-size: 1.6em;
            border-bottom: 2px solid #9bafcc;
            padding-bottom: 8px;
        }

        .card p {
            color: #333;
            font-size: 1.05em;
            text-align: justify;
        }

        /* Responsive Tasarım */
        @media (max-width: 768px) {
            header h1 {
                font-size: 1.8em;
            }
            .card h2 {
                font-size: 1.4em;
            }
            .card p {
                font-size: 1em;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Uzaktan Eğitim Sisteminin Doğuşu</h1>
    </header>

    <div class="container">
        <div class="card">
            <h2>Uzaktan Eğitim Sisteminin Doğuşu</h2>
            <p>Uzaktan eğitim sisteminin doğuşu 19. yüzyılın ortalarına dayanır. Bu alandaki ilk resmi girişim, 1840’larda İngiltere’de Isaac Pitman tarafından başlatılmıştır. Pitman, öğrencilere stenografi derslerini mektupla göndermiş ve öğrencilerden ödevlerini posta yoluyla geri yollamalarını istemiştir. Böylece mekân bağımsız öğrenmenin ilk örneği ortaya çıkmıştır. Daha sonraki yıllarda radyo ve televizyonun yaygınlaşmasıyla uzaktan eğitim daha geniş kitlelere ulaşmış, 1970’lerde İngiltere’de kurulan Open University gibi kurumlarla devlet destekli ve kurumsal bir eğitim modeli haline gelmiştir. 1990’lardan itibaren internetin yaygınlaşmasıyla birlikte uzaktan eğitim dijital platformlara taşınmış, çevrimiçi dersler ve e-öğrenme sistemleri modern anlamda resmi olarak uygulanmaya başlamıştır. Günümüzde ise MOOC platformları, canlı ders araçları ve üniversitelerin çevrimiçi fakülteleri sayesinde uzaktan eğitim küresel ölçekte yaygın ve kabul gören bir sistem haline gelmiştir.</p>
        </div>

        <div class="card">
            <h2>Türkiye'de Uzaktan Eğitim Sistemi</h2>
            <p>Türkiye’de uzaktan eğitim sistemi resmi olarak 1982 yılında Anadolu Üniversitesi’nin Açıköğretim Fakültesi’nin kurulmasıyla başlamıştır. Bu fakülte, televizyon ve basılı materyaller aracılığıyla öğrencilere mekân bağımsız eğitim imkânı sunmuş ve Türkiye’de uzaktan eğitimin öncüsü olmuştur. Daha sonraki yıllarda teknolojinin gelişmesiyle birlikte uzaktan eğitim internet tabanlı sistemlere taşınmış, özellikle 2000’li yıllardan itibaren üniversitelerde Uzaktan Eğitim Merkezleri (UZEM) kurulmaya başlanmıştır. Günümüzde ise İstanbul Üniversitesi, Sakarya Üniversitesi, Celal Bayar Üniversitesi, Dicle Üniversitesi, İnönü Üniversitesi gibi devlet üniversiteleri ile Maltepe Üniversitesi, Beykent Üniversitesi, İstanbul Aydın Üniversitesi ve Okan Üniversitesi gibi vakıf üniversiteleri uzaktan eğitim programları sunmaktadır. Özellikle pandemi döneminde tüm üniversitelerde zorunlu hale gelen çevrimiçi dersler, uzaktan eğitimin kalıcı ve yaygın bir sistem olarak yerleşmesini sağlamıştır.</p>
        </div>

        <div class="card">
            <h2>Uzaktan Eğitim Sisteminin Avantajları ve Dezavantajları</h2>
            <p>Uzaktan eğitim sisteminin avantajları arasında en önemlisi zaman ve mekân esnekliğidir. Öğrenciler derslere istedikleri yerden ve çoğu zaman istedikleri saatte katılabilir, bu da özellikle çalışanlar ve farklı şehirlerde yaşayanlar için büyük kolaylık sağlar. Ayrıca maliyet açısından da avantajlıdır; yol, konaklama ve kampüs masrafları ortadan kalkar, eğitim materyalleri genellikle dijital olduğundan ek giderler azalır. Uzaktan eğitim aynı zamanda bireysel öğrenme hızını destekler, öğrenciler dersleri tekrar izleyebilir ve kendi hızlarında öğrenebilir. Bunun yanında teknolojinin sunduğu imkânlarla interaktif içerikler, video dersler ve çevrimiçi sınavlar öğrenme sürecini daha zengin hale getirir.</p>
            <p>Bununla birlikte uzaktan eğitimin bazı dezavantajları da vardır. Yüz yüze iletişim eksikliği, öğrencilerin öğretmen ve arkadaşlarıyla doğrudan etkileşim kurmasını engeller ve sosyal bağların zayıflamasına yol açabilir. Ev ortamında ders çalışmak motivasyon kaybına ve dikkat dağınıklığına neden olabilir. Ayrıca uzaktan eğitim teknik altyapıya bağımlıdır; internet bağlantısı, bilgisayar veya tablet gibi araçlar olmadan eğitim mümkün değildir ve bu durum eşitsizlik yaratabilir. Uygulamalı derslerde, laboratuvar veya atölye çalışmaları gibi pratik gerektiren alanlarda uzaktan eğitim yetersiz kalır. Son olarak çevrimiçi sınavlarda kopya riski ve ölçme-değerlendirme güvenilirliği tartışmalı olabilir. Bu nedenle birçok üniversite hibrit modelleri tercih ederek avantajları korumaya, dezavantajları ise azaltmaya çalışmaktadır.</p>
        </div>
    </div>
</body>
</html>
