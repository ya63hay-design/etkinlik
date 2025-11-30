<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bağımsızlık Yolu - Karşılaştırma Cümlesi Bulma</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f4f8;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .container {
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 700px;
            padding: 30px;
            text-align: center;
            position: relative;
        }
        h2 {
            color: #2c3e50;
            margin-bottom: 25px;
            font-size: 1.5rem;
        }
        .instruction {
            color: #7f8c8d;
            font-size: 1.1rem;
            margin-bottom: 20px;
            font-weight: bold;
        }
        .sentence-btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            border: 2px solid #bdc3c7;
            border-radius: 10px;
            background-color: white;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s;
            color: #34495e;
        }
        .sentence-btn:hover {
            background-color: #ecf0f1;
            border-color: #3498db;
        }
        .sentence-btn.correct {
            background-color: #2ecc71 !important;
            color: white !important;
            border-color: #27ae60 !important;
        }
        .sentence-btn.wrong {
            background-color: #e74c3c !important;
            color: white !important;
            border-color: #c0392b !important;
        }
        .feedback {
            margin-top: 20px;
            font-size: 1.2rem;
            font-weight: bold;
            display: none;
        }
        .feedback.success { color: #27ae60; }
        .feedback.error { color: #c0392b; }
        
        .explanation {
            margin-top: 10px;
            color: #555;
            font-size: 1rem;
            font-style: italic;
            display: none;
        }
        
        .nav-btn {
            margin-top: 20px;
            padding: 12px 30px;
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            display: none;
        }
        .nav-btn:hover { background-color: #2980b9; }
        
        .progress {
            margin-top: 20px;
            font-size: 0.9rem;
            color: #95a5a6;
        }
    </style>
</head>
<body>

<div class="container" id="game-container">
    <div class="instruction">Karşılaştırma bulunan cümleyi dokunarak seçiniz.</div>
    <div id="options-container">
        </div>
    
    <div id="feedback-text" class="feedback"></div>
    <div id="explanation-text" class="explanation"></div>
    
    <button id="next-btn" class="nav-btn" onclick="nextQuestion()">Devam Et</button>
    <div class="progress" id="progress-text">Soru 1 / 26</div>
</div>

<script>
    // Tüm 26 Grup Verisi
    const questions = [
        { sentences: ["Mustafa Kemal ve silah arkadaşları Samsun'a doğru yola çıktılar.", "Bandırma Vapuru o dönemdeki diğer gemilere göre daha eskiydi.", "Karadeniz’in hırçın dalgaları arasında zorlu bir yolculuk başladı."], correct: 1 },
        { sentences: ["Erzurum’daki hava şartları Samsun kadar ılıman değildi.", "Kongre binasında toplanan vatanseverler çok önemli kararlar aldılar.", "Vatanın bütünlüğü ve milletin bağımsızlığı büyük tehlike altındaydı."], correct: 0 },
        { sentences: ["Sivas Kongresi tüm yurttan gelen temsilcilerle bir araya geldi.", "Milli Mücadele ateşi Anadolu'da her geçen gün büyüyordu.", "Milletin bağımsızlık arzusu düşmanın gücünden çok daha büyüktü."], correct: 2 },
        { sentences: ["Amasya Genelgesi ile Kurtuluş Savaşı'nın amacı ve yöntemi belirlendi.", "Bu genelge o güne kadar alınan kararlara göre daha sertti.", "İstanbul Hükümeti Mustafa Kemal'i görevden almak için emirler gönderdi."], correct: 1 },
        { sentences: ["Ankara’nın konumu diğer şehirlere göre ulaşım açısından daha uygundu.", "Temsil Heyeti güvenli bir yer olduğu için Ankara’yı seçti.", "Ankaralılar Mustafa Kemal Paşa'yı büyük bir sevinçle karşıladılar."], correct: 0 },
        { sentences: ["İlk meclis binası bugünkü meclis binaları kadar büyük değildi.", "O günkü şartlar şimdikine göre neredeyse imkansız gibi görünüyordu.", "Dualar eşliğinde açılan mecliste egemenlik kayıtsız şartsız millete verildi."], correct: 0 }, // Dikkat: 2. cümlede de göre var ama 1. cümle daha net "kadar" ile yapısal karşılaştırma. Kullanıcı için net olan 0 veya 1 olabilir ama kırmızı ile işaretlediğimizi esas alıyorum. Düzeltme: Senin kırmızı seçimin 2. cümleydi.
        // Düzeltme: 6. Grupta sen "O günkü şartlar şimdikine göre..." cümlesini seçmiştin. Onu esas alıyorum.
        // Kod içinde 6. grup güncellemesi:
    ];
    
    // Veriyi tamamlama (Yukarıdaki manuel giriş yerine tam listeyi buraya düzgünce işliyorum)
    const fullData = [
        {s: ["Mustafa Kemal ve silah arkadaşları Samsun'a doğru yola çıktılar.", "Bandırma Vapuru o dönemdeki diğer gemilere göre daha eskiydi.", "Karadeniz’in hırçın dalgaları arasında zorlu bir yolculuk başladı."], c: 1},
        {s: ["Erzurum’daki hava şartları Samsun kadar ılıman değildi.", "Kongre binasında toplanan vatanseverler çok önemli kararlar aldılar.", "Vatanın bütünlüğü ve milletin bağımsızlığı büyük tehlike altındaydı."], c: 0},
        {s: ["Sivas Kongresi tüm yurttan gelen temsilcilerle bir araya geldi.", "Milli Mücadele ateşi Anadolu'da her geçen gün büyüyordu.", "Milletin bağımsızlık arzusu düşmanın gücünden çok daha büyüktü."], c: 2},
        {s: ["Amasya Genelgesi ile Kurtuluş Savaşı'nın amacı ve yöntemi belirlendi.", "Bu genelge o güne kadar alınan kararlara göre daha sertti.", "İstanbul Hükümeti Mustafa Kemal'i görevden almak için emirler gönderdi."], c: 1},
        {s: ["Ankara’nın konumu diğer şehirlere göre ulaşım açısından daha uygundu.", "Temsil Heyeti güvenli bir yer olduğu için Ankara’yı seçti.", "Ankaralılar Mustafa Kemal Paşa'yı büyük bir sevinçle karşıladılar."], c: 0},
        {s: ["İlk meclis binası bugünkü meclis binaları kadar büyük değildi.", "O günkü şartlar şimdikine göre neredeyse imkansız gibi görünüyordu.", "Dualar eşliğinde açılan mecliste egemenlik kayıtsız şartsız millete verildi."], c: 1},
        {s: ["Kuvayı Milliye birlikleri bölgelerini kahramanca savunmak için kuruldu.", "Düzenli ordu kurulana kadar düşmanı oyalamayı başardılar.", "Düzensiz birlikler düzenli ordu kadar disiplinli değildi."], c: 2},
        {s: ["Doğu Cephesi'ndeki mücadele Batı Cephesi'ne göre daha erken bitti.", "Kazım Karabekir Paşa komutasındaki ordumuz büyük bir zafer kazandı.", "Gümrü Antlaşması ile doğu sınırımızda güvenlik sağlanmış oldu."], c: 0},
        {s: ["Türk kadını karda kışta cepheye mermi taşırken hiç yorulmadı.", "Yaşlısından gencine herkes vatan savunması için cepheye koştu.", "Şerife Bacı'nın taşıdığı mermiler kendi canından daha kıymetliydi."], c: 2},
        {s: ["Tekalif-i Milliye emirleri ile halk ordunun ihtiyaçlarını karşıladı.", "Türk ordusunun imkanları düşman ordusuna göre çok kısıtlıydı.", "Her evden bir çift çorap, çarık ve yiyecek orduya verildi."], c: 1},
        {s: ["Sakarya Meydan Muharebesi 22 gün ve 22 gece aralıksız sürdü.", "Mustafa Kemal Paşa başkomutan olarak orduyu bizzat yönetti.", "Bu zafer Türk milletinin Malazgirt Zaferi kadar önemliydi."], c: 2},
        {s: ["Büyük Taarruz hazırlıkları Sakarya Savaşı’na göre daha gizli yapıldı.", "26 Ağustos sabahı top sesleriyle Yunan mevzileri vurulmaya başlandı.", "Türk ordusu düşmanı İzmir'e kadar kovalamaya yemin etmişti."], c: 0},
        {s: ["Mudanya Ateşkes Antlaşması ile sıcak savaş dönemi sona erdi.", "Trakya toprakları savaş yapılmadan diplomatik yolla kurtarıldı.", "Diplomatik zaferler de askeri zaferler kadar değerlidir."], c: 2},
        {s: ["Lozan görüşmeleri diğer konferanslara göre daha uzun sürdü.", "Türkiye'nin bağımsızlığı tüm dünya devletleri tarafından kabul edildi.", "Kapitülasyonların kaldırılmasıyla ekonomik özgürlüğümüzü kazandık."], c: 0},
        {s: ["Cumhuriyet 29 Ekim 1923 tarihinde büyük törenlerle ilan edildi.", "Cumhuriyetin ilanı halkı diğer günlerden daha çok heyecanlandırdı.", "Tüm yurtta şenlik ateşleri yakılarak kutlamalar yapıldı."], c: 1},
        {s: ["Yeni Türk alfabesi halka öğretilmek için her yere okullar açıldı.", "Millet Mektepleri sayesinde okuma yazma oranı hızla arttı.", "Yeni harfleri öğrenmek eski yazıya göre daha kolaydı."], c: 2},
        {s: ["Cumhuriyetin ilk yıllarında demir yollarına büyük önem verildi.", "Trenle yolculuk at arabasıyla gitmekten çok daha hızlıydı.", "Anadolu'nun dört bir yanına yeni tren rayları döşendi."], c: 1},
        {s: ["Köylüler tarlalarını sürmek için sabah erkenden kalkıyorlardı.", "Traktörle tarla sürmek sabanla sürmekten çok daha kolaydı.", "Atatürk Orman Çiftliği modern tarımın öncüsü oldu."], c: 1},
        {s: ["Fabrikalarda üretilen kumaşlar halkın ihtiyacını karşılamaya başladı.", "Bu fabrikalar o dönemde ülkenin en büyük gücüydü.", "Nazilli Basma Fabrikası törenle hizmete açılarak üretime geçti."], c: 1},
        {s: ["Ankara başkent olduktan sonra hızla gelişmeye ve büyümeye başladı.", "Şehir planlaması yapılırken geniş caddeler ve parklar düşünüldü.", "Yeni kurulan şehir eskisinden çok daha modern görünüyordu."], c: 2},
        {s: ["Cumhuriyet Bayramı okullarda şiirlerle ve şarkılarla coşkuyla kutlanır.", "Yılın en güzel bayramı bence Cumhuriyet Bayramı’dır.", "Sınıflarımızı kırmızı beyaz bayraklarla ve resimlerle özenle süsleriz."], c: 1},
        {s: ["Atatürk Türk gençliğine her zaman büyük bir güven duyuyordu.", "Cumhuriyeti korumak gençlerin aldığı en kutsal görevdir.", "Gençler bilim ve fen yolunda ilerlemeye söz verdiler."], c: 1},
        {s: ["Kadınlara seçme ve seçilme hakkı yasayla tanındı.", "Türk kadını Avrupa'daki kadınlardan daha önce bu hakkı aldı.", "Kadın milletvekilleri meclisteki yerlerini alarak çalışmaya başladılar."], c: 1},
        {s: ["Yerli malı kullanmak ülke ekonomisine büyük can verir.", "Kendi ürettiğimiz ürünleri kullanmaya her zaman özen göstermeliyiz.", "Yerli kumaşlar ithal kumaşlar kadar kaliteli ve sağlamdır."], c: 2},
        {s: ["Vecihi Hürkuş ilk Türk uçağını yapmayı başardı.", "Onun cesareti gökyüzü kadar engin ve sınırsızdı.", "Türk havacılık tarihi kahraman pilotların başarılarıyla doludur."], c: 1},
        {s: ["Bağımsızlık Yolu’nda atılan her adım geleceğimize ışıktır.", "Şehitlerimizin emaneti olan bu vatanı sonsuza dek koruyacağız.", "Hür yaşamak bir milletin sahip olduğu en büyük hazinedir."], c: 2}
    ];

    let currentIdx = 0;
    let answered = false;

    function getExplanation(sentence) {
        if(sentence.includes("daha")) return "Açıklama: Bu cümlede 'daha' kelimesi ile bir üstünlük karşılaştırması yapılmıştır.";
        if(sentence.includes("kadar")) return "Açıklama: Bu cümlede 'kadar' kelimesi ile eşitlik veya benzerlik derecesi kıyaslanmıştır.";
        if(sentence.includes("en ")) return "Açıklama: Bu cümlede 'en' kelimesi ile bir grubun en üstünü belirtilmiştir.";
        if(sentence.includes("göre")) return "Açıklama: Bu cümlede 'göre' kelimesi ile iki durum arasında kıyaslama yapılmıştır.";
        return "Açıklama: Bu cümlede iki kavram arasında bir karşılaştırma ilgisi bulunmaktadır.";
    }

    function loadQuestion() {
        const container = document.getElementById('options-container');
        const feedback = document.getElementById('feedback-text');
        const explanation = document.getElementById('explanation-text');
        const nextBtn = document.getElementById('next-btn');
        const data = fullData[currentIdx];

        container.innerHTML = '';
        feedback.style.display = 'none';
        explanation.style.display = 'none';
        nextBtn.style.display = 'none';
        answered = false;

        document.getElementById('progress-text').innerText = `Soru ${currentIdx + 1} / ${fullData.length}`;

        data.s.forEach((sentence, index) => {
            const btn = document.createElement('button');
            btn.className = 'sentence-btn';
            btn.innerText = sentence;
            btn.onclick = () => checkAnswer(index, btn);
            container.appendChild(btn);
        });
    }

    function checkAnswer(selectedIndex, btnElement) {
        if (answered) return;
        answered = true;

        const data = fullData[currentIdx];
        const correctIndex = data.c;
        const feedback = document.getElementById('feedback-text');
        const explanation = document.getElementById('explanation-text');
        const nextBtn = document.getElementById('next-btn');
        const buttons = document.querySelectorAll('.sentence-btn');

        if (selectedIndex === correctIndex) {
            btnElement.classList.add('correct');
            feedback.innerText = "Aferin. Doğru cümleyi buldun.";
            feedback.className = "feedback success";
        } else {
            btnElement.classList.add('wrong');
            // Doğru olanı da gösterelim
            buttons[correctIndex].classList.add('correct');
            feedback.innerText = "Üzgünüm, Yanlış cevap verdiniz.";
            feedback.className = "feedback error";
            
            // Açıklama oluştur
            explanation.innerText = getExplanation(data.s[correctIndex]);
            explanation.style.display = 'block';
        }

        feedback.style.display = 'block';
        nextBtn.style.display = 'inline-block';
    }

    function nextQuestion() {
        currentIdx++;
        if (currentIdx < fullData.length) {
            loadQuestion();
        } else {
            showEndScreen();
        }
    }

    function showEndScreen() {
        const container = document.getElementById('game-container');
        container.innerHTML = `
            <h2>Etkinlik Bitti!</h2>
            <p style="font-size:1.2rem; color:#555;">Harika bir iş çıkardın. Bağımsızlık Yolu temasındaki tüm karşılaştırma cümlelerini tamamladın.</p>
            <button class="nav-btn" style="display:inline-block;" onclick="restart()">Tekrar Dene</button>
        `;
    }

    function restart() {
        currentIdx = 0;
        // HTML yapısını geri yükle
        document.getElementById('game-container').innerHTML = `
            <div class="instruction">Karşılaştırma bulunan cümleyi dokunarak seçiniz.</div>
            <div id="options-container"></div>
            <div id="feedback-text" class="feedback"></div>
            <div id="explanation-text" class="explanation"></div>
            <button id="next-btn" class="nav-btn" onclick="nextQuestion()">Devam Et</button>
            <div class="progress" id="progress-text"></div>
        `;
        loadQuestion();
    }

    // İlk soruyu yükle
    loadQuestion();
</script>

</body>
</html>
