<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [



  { "en": "Apa tujuan utama sistem komunikasi?", "id": "Mengirim informasi dari satu titik ke titik lain." },
  { "en": "Apa itu modulasi?", "id": "Menumpangkan sinyal informasi pada sinyal pembawa." },
  { "en": "Apa itu sinyal informasi?", "id": "Sinyal asli yang ingin dikirim (suara, data)." },
  { "en": "Apa nama lain sinyal informasi?", "id": "Sinyal pemodulasi atau baseband." },
  { "en": "Apa itu sinyal pembawa (carrier)?", "id": "Sinyal frekuensi tinggi untuk membawa informasi." },
  { "en": "Mengapa modulasi diperlukan?", "id": "Agar sinyal bisa dipancarkan secara efisien." },
  { "en": "Apa itu sinyal termodulasi?", "id": "Hasil penggabungan sinyal informasi dan pembawa." },
  { "en": "Apa itu demodulasi?", "id": "Memisahkan sinyal informasi dari sinyal pembawa." },
  { "en": "Di mana proses demodulasi terjadi?", "id": "Terjadi di sisi penerima (receiver)." },
  { "en": "Sebutkan tiga parameter sinyal pembawa?", "id": "Amplitudo, frekuensi, dan fasa." },
  { "en": "Apa kepanjangan dari AM?", "id": "Amplitude Modulation atau Modulasi Amplitudo." },
  { "en": "Apa prinsip dasar modulasi AM?", "id": "Amplitudo sinyal pembawa diubah-ubah." },
  { "en": "Apa yang mengubah amplitudo pembawa di AM?", "id": "Amplitudo dari sinyal informasi." },
  { "en": "Frekuensi sinyal pembawa pada AM bagaimana?", "id": "Frekuensi sinyal pembawa tetap konstan." },
  { "en": "Apa itu indeks modulasi AM (m)?", "id": "Ukuran seberapa dalam sinyal informasi memodulasi." },
  { "en": "Berapa nilai ideal indeks modulasi AM?", "id": "Antara 0 hingga 1." },
  { "en": "Apa yang terjadi jika m > 1 di AM?", "id": "Terjadi distorsi (overmodulation)." },
  { "en": "Apa yang terjadi jika m = 0 di AM?", "id": "Tidak ada modulasi, hanya sinyal pembawa." },
  { "en": "Apa itu 'sidebands' (pita sisi)?", "id": "Frekuensi baru yang dihasilkan oleh modulasi." },
  { "en": "Apa itu 'Upper Sideband' (USB)?", "id": "Frekuensi di atas frekuensi pembawa." },
  { "en": "Apa itu 'Lower Sideband' (LSB)?", "id": "Frekuensi di bawah frekuensi pembawa." },
  { "en": "Rumus frekuensi USB?", "id": "Frekuensi pembawa ditambah frekuensi informasi." },
  { "en": "Rumus frekuensi LSB?", "id": "Frekuensi pembawa dikurangi frekuensi informasi." },
  { "en": "Apa itu bandwidth AM?", "id": "Dua kali frekuensi informasi tertinggi." },
  { "en": "Apa isi dari spektrum sinyal AM?", "id": "Carrier, Upper Sideband, dan Lower Sideband." },
  { "en": "Berapa persen daya di carrier (m=1)?", "id": "Sekitar 66.7% dari total daya." },
  { "en": "Berapa persen daya di kedua sideband (m=1)?", "id": "Sekitar 33.3% dari total daya." },
  { "en": "Bagian mana dari sinyal AM yang membawa informasi?", "id": "Informasi dibawa oleh kedua sideband." },
  { "en": "Apa kelemahan utama modulasi AM?", "id": "Rentan terhadap gangguan noise." },
  { "en": "Mengapa AM rentan terhadap noise?", "id": "Karena noise mempengaruhi amplitudo sinyal." },
  { "en": "Apa itu DSB-SC?", "id": "Double Sideband Suppressed Carrier." },
  { "en": "Apa keuntungan dari DSB-SC?", "id": "Lebih efisien daya, carrier dihilangkan." },
  { "en": "Apa itu SSB?", "id": "Single Sideband." },
  { "en": "Apa keuntungan dari SSB?", "id": "Sangat efisien bandwidth dan daya." },
  { "en": "Berapa bandwidth dari sinyal SSB?", "id": "Sama dengan frekuensi informasi tertinggi." },
  { "en": "Apa itu VSB?", "id": "Vestigial Sideband." },
  { "en": "Di mana VSB digunakan?", "id": "Pada transmisi sinyal televisi analog." },
  { "en": "Apa itu modulator?", "id": "Rangkaian untuk melakukan proses modulasi." },
  { "en": "Apa itu demodulator (detektor)?", "id": "Rangkaian untuk melakukan proses demodulasi." },
  { "en": "Contoh detektor AM sederhana?", "id": "Detektor selubung (envelope detector)." },
  { "en": "Komponen utama detektor selubung?", "id": "Dioda, kapasitor, dan resistor." },
  { "en": "Apa itu 'penerima superheterodyne'?", "id": "Jenis arsitektur penerima radio paling umum." },
  { "en": "Apa itu 'frekuensi antara' (IF)?", "id": "Frekuensi tetap hasil proses pencampuran." },
  { "en": "Apa itu 'osilator lokal' (LO)?", "id": "Osilator internal di dalam penerima." },
  { "en": "Apa itu 'mixer'?", "id": "Rangkaian untuk mencampur dua sinyal frekuensi." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Apa kepanjangan dari FM?", "id": "Frequency Modulation atau Modulasi Frekuensi." },
  { "en": "Apa prinsip dasar modulasi FM?", "id": "Frekuensi sinyal pembawa diubah-ubah." },
  { "en": "Apa yang mengubah frekuensi pembawa di FM?", "id": "Amplitudo dari sinyal informasi." },
  { "en": "Amplitudo sinyal pembawa pada FM bagaimana?", "id": "Amplitudo sinyal pembawa tetap konstan." },
  { "en": "Apa keuntungan utama modulasi FM?", "id": "Jauh lebih tahan terhadap noise." },
  { "en": "Mengapa FM lebih tahan noise?", "id": "Karena informasi tidak ada di amplitudo." },
  { "en": "Apa itu 'deviasi frekuensi' (frequency deviation)?", "id": "Pergeseran frekuensi maksimum dari carrier." },
  { "en": "Apa yang menentukan deviasi frekuensi?", "id": "Amplitudo sinyal informasi." },
  { "en": "Apa itu 'indeks modulasi FM' (β)?", "id": "Rasio deviasi frekuensi dan frekuensi informasi." },
  { "en": "Apa itu FM 'narrowband' (pita sempit)?", "id": "FM dengan indeks modulasi sangat kecil." },
  { "en": "Apa itu FM 'wideband' (pita lebar)?", "id": "FM dengan indeks modulasi besar." },
  { "en": "Apa itu 'Aturan Carson' (Carson's Rule)?", "id": "Untuk memperkirakan bandwidth sinyal FM." },
  { "en": "Apa itu 'pre-emphasis'?", "id": "Meningkatkan amplitudo frekuensi tinggi sebelum transmisi." },
  { "en": "Apa itu 'de-emphasis'?", "id": "Mengembalikan respons frekuensi di penerima." },
  { "en": "Tujuan 'pre-emphasis' dan 'de-emphasis'?", "id": "Untuk meningkatkan rasio sinyal terhadap noise." },
  { "en": "Apa kepanjangan dari PM?", "id": "Phase Modulation atau Modulasi Fasa." },
  { "en": "Apa prinsip dasar modulasi PM?", "id": "Fasa sinyal pembawa diubah-ubah." },
  { "en": "Apa hubungan antara FM dan PM?", "id": "Sangat erat, FM adalah PM dari sinyal integral." },
  { "en": "Apa itu 'transmitter' (pemancar)?", "id": "Perangkat untuk mengirim sinyal radio." },
  { "en": "Apa itu 'receiver' (penerima)?", "id": "Perangkat untuk menerima sinyal radio." },
  { "en": "Apa itu 'transceiver'?", "id": "Gabungan transmitter dan receiver." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang radio." },
  { "en": "Apa itu 'kanal' (channel)?", "id": "Rentang frekuensi yang dialokasikan untuk transmisi." },
  { "en": "Apa itu 'noise' (derau)?", "id": "Sinyal acak yang tidak diinginkan." },
  { "en": "Sumber 'noise' dari mana saja?", "id": "Internal (komponen) dan eksternal (alam)." },
  { "en": "Apa itu 'Signal-to-Noise Ratio' (SNR)?", "id": "Rasio antara daya sinyal dan daya noise." },
  { "en": "Nilai SNR yang baik bagaimana?", "id": "Nilai SNR setinggi mungkin." },
  { "en": "Apa itu 'modulasi digital'?", "id": "Teknik modulasi untuk sinyal digital (bit)." },
  { "en": "Apa itu 'bit'?", "id": "Satuan dasar informasi digital (0 atau 1)." },
  { "en": "Apa kepanjangan dari ASK?", "id": "Amplitude Shift Keying." },
  { "en": "Prinsip dasar ASK?", "id": "Amplitudo berbeda untuk merepresentasikan bit." },
  { "en": "Apa itu 'On-Off Keying' (OOK)?", "id": "Bentuk paling sederhana dari ASK." },
  { "en": "Bagaimana cara kerja OOK?", "id": "Ada sinyal (bit 1), tidak ada sinyal (bit 0)." },
  { "en": "Apa kelemahan dari ASK?", "id": "Sangat rentan terhadap gangguan noise." },
  { "en": "Apa kepanjangan dari FSK?", "id": "Frequency Shift Keying." },
  { "en": "Prinsip dasar FSK?", "id": "Frekuensi berbeda untuk merepresentasikan bit." },
  { "en": "Bagaimana FSK merepresentasikan bit 1 dan 0?", "id": "Satu frekuensi untuk bit 1, frekuensi lain untuk bit 0." },
  { "en": "Apa kelebihan FSK dibanding ASK?", "id": "Lebih tahan terhadap gangguan noise." },
  { "en": "Apa kepanjangan dari PSK?", "id": "Phase Shift Keying." },
  { "en": "Prinsip dasar PSK?", "id": "Fasa berbeda untuk merepresentasikan bit." },
  { "en": "Apa itu BPSK?", "id": "Binary Phase Shift Keying." },
  { "en": "Berapa fasa yang digunakan BPSK?", "id": "Menggunakan dua fasa (0° dan 180°)." },
  { "en": "Satu simbol BPSK membawa berapa bit?", "id": "Satu simbol membawa satu bit informasi." },
  { "en": "Apa itu QPSK?", "id": "Quadrature Phase Shift Keying." },
  { "en": "Berapa fasa yang digunakan QPSK?", "id": "Menggunakan empat fasa (misal, 45°, 135°, 225°, 315°)." },
  { "en": "Satu simbol QPSK membawa berapa bit?", "id": "Satu simbol membawa dua bit informasi." },
  { "en": "Apa itu 'diagram konstelasi'?", "id": "Representasi grafis dari sinyal modulasi digital." },
  { "en": "Apa itu 'simbol'?", "id": "Satu keadaan sinyal yang merepresentasikan bit." },
  { "en": "Apa itu 'bit rate'?", "id": "Jumlah bit yang dikirim per detik." },
  { "en": "Apa itu 'baud rate'?", "id": "Jumlah simbol yang dikirim per detik." },
  { "en": "Kapan bit rate sama dengan baud rate?", "id": "Saat satu simbol hanya membawa satu bit." },
  { "en": "Apa itu 'Sistem Komunikasi Nirkabel'?", "id": "Komunikasi tanpa menggunakan kabel fisik." },
  { "en": "Media transmisi pada komunikasi nirkabel?", "id": "Gelombang elektromagnetik di udara." },
  { "en": "Apa itu 'spektrum frekuensi radio'?", "id": "Rentang frekuensi yang digunakan untuk komunikasi." },
  { "en": "Siapa yang mengatur spektrum frekuensi?", "id": "Badan regulasi pemerintah di setiap negara." },
  { "en": "Apa itu 'propagasi' gelombang radio?", "id": "Cara gelombang radio merambat dari pemancar." },
  { "en": "Apa itu 'propagasi garis pandang' (LoS)?", "id": "Pemancar dan penerima saling terlihat." },
  { "en": "Frekuensi apa yang menggunakan propagasi LoS?", "id": "Frekuensi sangat tinggi (VHF, UHF, microwave)." },
  { "en": "Apa itu 'gelombang tanah' (ground wave)?", "id": "Gelombang yang merambat mengikuti permukaan bumi." },
  { "en": "Frekuensi apa yang menggunakan gelombang tanah?", "id": "Frekuensi rendah (misalnya, siaran radio AM)." },
  { "en": "Apa itu 'gelombang langit' (skywave)?", "id": "Gelombang yang dipantulkan oleh lapisan ionosfer." },
  { "en": "Frekuensi apa yang menggunakan gelombang langit?", "id": "Frekuensi tinggi (HF), untuk komunikasi jarak jauh." },
  { "en": "Apa itu 'ionosfer'?", "id": "Lapisan atmosfer atas yang terionisasi." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Penyebab 'fading'?", "id": "Lintasan ganda (multipath) dan hambatan." },
  { "en": "Apa itu 'lintasan ganda' (multipath)?", "id": "Sinyal tiba melalui beberapa jalur berbeda." },
  { "en": "Apa itu 'atenuasi' atau redaman?", "id": "Pelemahan kekuatan sinyal saat merambat." },
  { "en": "Apa penyebab atenuasi?", "id": "Jarak, hambatan fisik, dan hujan." },
  { "en": "Apa itu 'zona Fresnel'?", "id": "Area berbentuk elips di sekitar jalur LoS." },
  { "en": "Mengapa zona Fresnel harus bebas hambatan?", "id": "Untuk menghindari redaman sinyal yang signifikan." },
  { "en": "Apa itu 'sistem radio simpleks'?", "id": "Komunikasi hanya bisa satu arah." },
  { "en": "Contoh sistem simpleks?", "id": "Siaran radio atau televisi." },
  { "en": "Apa itu 'sistem radio half-duplex'?", "id": "Komunikasi dua arah tapi secara bergantian." },
  { "en": "Contoh sistem half-duplex?", "id": "Walkie-talkie atau radio HT." },
  { "en": "Apa itu 'sistem radio full-duplex'?", "id": "Komunikasi dua arah secara bersamaan." },
  { "en": "Contoh sistem full-duplex?", "id": "Telepon seluler." },
  { "en": "Apa itu 'multiplexing'?", "id": "Mengirim banyak sinyal melalui satu kanal." },
  { "en": "Apa itu 'FDM (Frequency Division Multiplexing)'?", "id": "Membagi kanal berdasarkan frekuensi." },
  { "en": "Contoh FDM?", "id": "Siaran radio FM." },
  { "en": "Apa itu 'TDM (Time Division Multiplexing)'?", "id": "Membagi kanal berdasarkan slot waktu." },
  { "en": "Contoh TDM?", "id": "Jaringan telepon digital." },
  { "en": "Apa itu 'multiple access'?", "id": "Teknik agar banyak pengguna berbagi satu kanal." },
  { "en": "Apa itu 'FDMA (Frequency Division Multiple Access)'?", "id": "Setiap pengguna mendapat alokasi frekuensi." },
  { "en": "Apa itu 'TDMA (Time Division Multiple Access)'?", "id": "Setiap pengguna mendapat alokasi slot waktu." },
  { "en": "Apa itu 'CDMA (Code Division Multiple Access)'?", "id": "Setiap pengguna dibedakan oleh kode unik." },
  { "en": "Teknologi seluler 2G menggunakan apa?", "id": "Menggunakan teknologi TDMA." },
  { "en": "Teknologi seluler 3G menggunakan apa?", "id": "Menggunakan teknologi CDMA." },
  { "en": "Apa itu 'sistem seluler'?", "id": "Area layanan dibagi menjadi sel-sel kecil." },
  { "en": "Apa itu 'Base Transceiver Station' (BTS)?", "id": "Menara pemancar di setiap sel." },
  { "en": "Apa itu 'handoff' atau 'handover'?", "id": "Proses perpindahan koneksi antar sel." },
  { "en": "Apa itu 'frekuensi reuse'?", "id": "Menggunakan kembali frekuensi yang sama di sel non-berdekatan." },
  { "en": "Tujuan 'frekuensi reuse'?", "id": "Meningkatkan kapasitas total jaringan." },
  { "en": "Apa kepanjangan dari QAM?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa prinsip dasar QAM?", "id": "Menggabungkan modulasi amplitudo dan fasa." },
  { "en": "Apa keuntungan QAM?", "id": "Kecepatan data sangat tinggi." },
  { "en": "Contoh QAM?", "id": "16-QAM, 64-QAM, 256-QAM." },
  { "en": "Berapa bit per simbol pada 16-QAM?", "id": "Satu simbol membawa empat bit." },
  { "en": "Apa itu 'sampling'?", "id": "Mengubah sinyal analog menjadi sampel diskrit." },
  { "en": "Apa itu 'kuantisasi' (quantization)?", "id": "Membulatkan nilai sampel ke level tertentu." },
  { "en": "Apa itu 'encoding'?", "id": "Memberi kode biner pada setiap level kuantisasi." },
  { "en": "Tiga langkah mengubah analog ke digital?", "id": "Sampling, kuantisasi, dan encoding." },
  { "en": "Apa itu 'Teorema Sampling Nyquist'?", "id": "Frekuensi sampling minimal dua kali sinyal." },
  { "en": "Apa itu 'aliasing'?", "id": "Distorsi akibat frekuensi sampling terlalu rendah." },
  { "en": "Apa itu 'Pulse Code Modulation' (PCM)?", "id": "Metode standar untuk mengubah sinyal analog ke digital." },
  { "en": "Apa itu 'bandwidth'?", "id": "Lebar rentang frekuensi yang digunakan." },
  { "en": "Apa satuan dari bandwidth?", "id": "Hertz (Hz)." },
  { "en": "Apa itu 'laju data' (data rate)?", "id": "Kecepatan transfer data." },
  { "en": "Apa satuan dari laju data?", "id": "Bit per detik (bps)." },
  { "en": "Apa itu 'efisiensi spektral'?", "id": "Ukuran seberapa efisien bandwidth digunakan." },
  { "en": "Satuannya efisiensi spektral?", "id": "Bit per detik per Hertz." },
  { "en": "Apa itu 'error bit'?", "id": "Bit yang diterima berbeda dari yang dikirim." },
  { "en": "Apa itu 'Bit Error Rate' (BER)?", "id": "Rasio jumlah error bit terhadap total bit." },
  { "en": "Apa itu 'deteksi error'?", "id": "Teknik untuk mendeteksi adanya error." },
  { "en": "Contoh teknik deteksi error?", "id": "Parity check, Checksum, CRC." },
  { "en": "Apa itu 'koreksi error'?", "id": "Teknik untuk memperbaiki error di penerima." },
  { "en": "Contoh teknik koreksi error?", "id": "Hamming code, Reed-Solomon code." },
  { "en": "Apa itu 'Forward Error Correction' (FEC)?", "id": "Menambahkan bit redundan untuk koreksi error." },
  { "en": "Apa itu 'amplifier'?", "id": "Rangkaian untuk menguatkan sinyal." },
  { "en": "Apa itu 'filter'?", "id": "Rangkaian untuk melewatkan frekuensi tertentu." },
  { "en": "Apa itu 'osilator'?", "id": "Rangkaian untuk menghasilkan sinyal pembawa." },
  { "en": "Apa itu ' antena dipol'?", "id": "Jenis antena radio paling dasar." },
  { "en": "Apa itu 'gain antena'?", "id": "Ukuran kemampuan antena memfokuskan energi." },
  { "en": "Apa itu 'polarisasi' antena?", "id": "Orientasi medan listrik dari gelombang radio." },
  { "en": "Apa itu 'beamwidth' antena?", "id": "Lebar sudut dari pancaran utama antena." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Standar komunikasi nirkabel jarak pendek." },
  { "en": "Teknik apa yang dipakai Bluetooth?", "id": "Frequency-Hopping Spread Spectrum (FHSS)." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Standar jaringan nirkabel lokal (WLAN)." },
  { "en": "Standar IEEE untuk Wi-Fi?", "id": "Standar IEEE 802.11." },
  { "en": "Apa itu 'GPS'?", "id": "Global Positioning System." },
  { "en": "Fungsi GPS?", "id": "Menentukan lokasi di permukaan bumi." },
  { "en": "Apa itu 'satelit komunikasi'?", "id": "Stasiun relay di luar angkasa." },
  { "en": "Apa itu 'orbit geostasioner' (GEO)?", "id": "Orbit di mana satelit tampak diam." },
  { "en": "Apa itu 'uplink'?", "id": "Transmisi dari stasiun bumi ke satelit." },
  { "en": "Apa itu 'downlink'?", "id": "Transmisi dari satelit ke stasiun bumi." },
  { "en": "Apa itu 'transponder'?", "id": "Penerima dan pemancar di dalam satelit." },
  { "en": "Apa itu 'latensi'?", "id": "Waktu tunda dalam transmisi sinyal." },
  { "en": "Mengapa komunikasi satelit punya latensi tinggi?", "id": "Karena jarak tempuh sinyal sangat jauh." },
  { "en": "Apa itu 'serat optik'?", "id": "Media transmisi menggunakan pulsa cahaya." },
  { "en": "Apa keuntungan serat optik?", "id": "Bandwidth sangat besar, tahan interferensi." },
  { "en": "Apa itu 'noise termal' (thermal noise)?", "id": "Noise yang dihasilkan oleh gerakan acak elektron." },
  { "en": "Apa itu 'interferensi'?", "id": "Gangguan dari sinyal radio lain." },
  { "en": "Apa itu 'codec'?", "id": "Coder-Decoder, untuk kompresi sinyal." },
  { "en": "Apa itu 'spektrum tersebar' (spread spectrum)?", "id": "Menyebarkan sinyal ke bandwidth yang lebar." },
  { "en": "Tujuan 'spektrum tersebar'?", "id": "Tahan terhadap noise dan penyadapan." },
  { "en": "Apa itu 'OFDM'?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Di mana OFDM digunakan?", "id": "Pada teknologi 4G, 5G, dan Wi-Fi." },
  { "en": "Apa itu 'MIMO'?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Keuntungan MIMO?", "id": "Meningkatkan kecepatan dan keandalan data." },
  { "en": "Apa itu 'modulasi analog'?", "id": "Sinyal informasi berbentuk analog." },
  { "en": "Contoh modulasi analog?", "id": "AM, FM, dan PM." },
  { "en": "Apa itu 'modulasi digital'?", "id": "Sinyal informasi berbentuk digital (bit)." },
  { "en": "Contoh modulasi digital?", "id": "ASK, FSK, PSK, dan QAM." },
  { "en": "Apa itu sinyal 'baseband'?", "id": "Sinyal informasi sebelum proses modulasi." },
  { "en": "Apa itu sinyal 'passband'?", "id": "Sinyal setelah dimodulasi ke frekuensi tinggi." },
  { "en": "Apa itu 'frekuensi pembawa' (carrier)?", "id": "Frekuensi tinggi untuk membawa sinyal." },
  { "en": "Apa itu 'selubung' (envelope) sinyal AM?", "id": "Bentuknya mengikuti sinyal informasi." },
  { "en": "Apa itu 'overmodulation' di AM?", "id": "Indeks modulasi lebih besar dari 1." },
  { "en": "Akibat dari 'overmodulation'?", "id": "Menyebabkan distorsi pada sinyal informasi." },
  { "en": "Apa itu 'daya pita sisi' (sideband power)?", "id": "Daya yang terkandung dalam pita sisi." },
  { "en": "Bagian mana dari sinyal AM yang boros daya?", "id": "Bagian sinyal pembawa (carrier)." },
  { "en": "Apa itu 'DSB-SC'?", "id": "Double Sideband Suppressed Carrier." },
  { "en": "Mengapa carrier pada DSB-SC dihilangkan?", "id": "Untuk menghemat daya transmisi." },
  { "en": "Apa itu 'SSB'?", "id": "Single Sideband." },
  { "en": "Apa yang dihilangkan pada SSB?", "id": "Carrier dan salah satu pita sisi." },
  { "en": "Keuntungan utama SSB?", "id": "Sangat hemat daya dan bandwidth." },
  { "en": "Berapa bandwidth sinyal SSB?", "id": "Sama dengan bandwidth sinyal informasi." },
  { "en": "Apa itu 'demodulasi koheren'?", "id": "Demodulasi yang butuh sinyal pembawa lokal." },
  { "en": "Teknik apa yang butuh demodulasi koheren?", "id": "DSB-SC dan SSB." },
  { "en": "Apa itu 'demodulasi non-koheren'?", "id": "Demodulasi tanpa butuh pembawa lokal." },
  { "en": "Contoh demodulator non-koheren?", "id": "Detektor selubung untuk AM." },
  { "en": "Apa itu 'deviasi fasa'?", "id": "Pergeseran fasa maksimum pada modulasi PM." },
  { "en": "Apa itu 'PLL (Phase-Locked Loop)'?", "id": "Sirkuit untuk demodulasi FM atau sintesis frekuensi." },
  { "en": "Apa itu 'VCO (Voltage-Controlled Oscillator)'?", "id": "Osilator yang frekuensinya diatur oleh tegangan." },
  { "en": "Komponen utama dari PLL?", "id": "Phase Detector, Low-Pass Filter, VCO." },
  { "en": "Apa itu 'frekuensi gambar' (image frequency)?", "id": "Frekuensi tak diinginkan pada penerima superheterodyne." },
  { "en": "Bagaimana cara menekan frekuensi gambar?", "id": "Menggunakan filter RF di bagian depan." },
  { "en": "Apa itu 'selektivitas' penerima?", "id": "Kemampuan memisahkan sinyal yang diinginkan." },
  { "en": "Apa itu 'sensitivitas' penerima?", "id": "Kemampuan mendeteksi sinyal yang sangat lemah." },
  { "en": "Apa itu 'fidelitas' penerima?", "id": "Kemampuan mereproduksi sinyal informasi asli." },
  { "en": "Apa itu 'sinyal digital biner'?", "id": "Sinyal yang hanya punya dua level." },
  { "en": "Apa itu 'simbol' dalam komunikasi digital?", "id": "Satu elemen sinyal yang merepresentasikan bit." },
  { "en": "Satu simbol QPSK membawa berapa bit?", "id": "Membawa dua bit informasi." },
  { "en": "Satu simbol 8-PSK membawa berapa bit?", "id": "Membawa tiga bit informasi." },
  { "en": "Satu simbol 16-QAM membawa berapa bit?", "id": "Membawa empat bit informasi." },
  { "en": "Apa itu 'diagram konstelasi'?", "id": "Visualisasi simbol-simbol modulasi digital." },
  { "en": "Setiap titik di diagram konstelasi mewakili apa?", "id": "Mewakili satu simbol unik." },
  { "en": "Apa itu 'laju bit' (bit rate)?", "id": "Jumlah bit yang dikirim per detik (bps)." },
  { "en": "Apa itu 'laju simbol' (baud rate)?", "id": "Jumlah simbol yang dikirim per detik (baud)." },
  { "en": "Apa itu 'efisiensi bandwidth'?", "id": "Rasio antara laju bit dan bandwidth." },
  { "en": "Apa itu 'Inter-Symbol Interference' (ISI)?", "id": "Interferensi antar simbol yang berdekatan." },
  { "en": "Penyebab ISI?", "id": "Filter non-ideal dan distorsi kanal." },
  { "en": "Apa itu 'diagram mata' (eye diagram)?", "id": "Alat untuk menganalisis kualitas sinyal digital." },
  { "en": "Mata yang terbuka lebar artinya apa?", "id": "Kualitas sinyal baik, ISI rendah." },
  { "en": "Mata yang tertutup artinya apa?", "id": "Kualitas sinyal buruk, ISI tinggi." },
  { "en": "Apa itu 'filter pencocok' (matched filter)?", "id": "Filter optimal untuk memaksimalkan SNR." },
  { "en": "Apa itu 'pengkodean saluran' (channel coding)?", "id": "Menambahkan bit redundan untuk deteksi/koreksi error." },
  { "en": "Apa itu 'pengkodean sumber' (source coding)?", "id": "Menghilangkan redundansi dari sumber (kompresi)." },
  { "en": "Contoh pengkodean sumber?", "id": "Kode Huffman, Lempel-Ziv (ZIP)." },
  { "en": "Apa itu 'redudansi'?", "id": "Bit tambahan yang tidak membawa informasi baru." },
  { "en": "Apa itu 'paritas bit'?", "id": "Bit tambahan untuk membuat jumlah '1' ganjil/genap." },
  { "en": "Fungsi bit paritas?", "id": "Untuk mendeteksi jumlah error ganjil." },
  { "en": "Apa itu 'CRC (Cyclic Redundancy Check)'?", "id": "Teknik deteksi error yang lebih andal." },
  { "en": "Apa itu 'antena isotropik'?", "id": "Antena ideal yang memancar sama ke segala arah." },
  { "en": "Apa itu 'pola radiasi' antena?", "id": "Pola pancaran energi dari antena." },
  { "en": "Apa itu 'beamwidth' antena?", "id": "Lebar sudut dari pancaran utama." },
  { "en": "Apa itu 'front-to-back ratio'?", "id": "Rasio kekuatan pancaran depan dan belakang." },
  { "en": "Apa itu 'polarisasi' antena?", "id": "Orientasi medan listrik yang dipancarkan." },
  { "en": "Apa itu 'polarisasi linear'?", "id": "Medan listrik bergetar dalam satu garis." },
  { "en": "Apa itu 'polarisasi sirkular'?", "id": "Medan listrik berputar membentuk lingkaran." },
  { "en": "Apa itu 'impedansi antena'?", "id": "Impedansi yang terlihat di terminal antena." },
  { "en": "Apa itu 'panjang gelombang' (lambda)?", "id": "Jarak fisik satu siklus gelombang." },
  { "en": "Apa itu 'antena dipol setengah-gelombang'?", "id": "Antena dasar dengan panjang setengah lambda." },
  { "en": "Apa itu 'antena monopoli seperempat-gelombang'?", "id": "Setengah antena dipol di atas ground plane." },
  { "en": "Apa itu 'ground plane'?", "id": "Permukaan konduktif yang berfungsi sebagai cermin." },
  { "en": "Apa itu 'antena Yagi-Uda'?", "id": "Antena direktif dengan banyak elemen." },
  { "en": "Apa itu 'antena parabola'?", "id": "Antena gain sangat tinggi dengan reflektor." },
  { "en": "Apa itu 'antena patch'?", "id": "Antena datar yang dicetak pada PCB." },
  { "en": "Apa itu 'EIRP'?", "id": "Effective Isotropic Radiated Power." },
  { "en": "Apa itu 'persamaan transmisi Friis'?", "id": "Menghitung daya diterima antara dua antena." },
  { "en": "Apa itu 'redaman ruang bebas' (free space loss)?", "id": "Pelemahan sinyal akibat penyebaran di ruang." },
  { "en": "Apa itu 'sistem telepon seluler'?", "id": "Jaringan radio yang terbagi dalam sel-sel." },
  { "en": "Apa itu 'sel' dalam komunikasi seluler?", "id": "Area geografis yang dilayani satu BTS." },
  { "en": "Apa itu 'BTS'?", "id": "Base Transceiver Station, menara seluler." },
  { "en": "Apa itu 'handover'?", "id": "Perpindahan koneksi antar BTS saat bergerak." },
  { "en": "Apa itu 'reuse frekuensi'?", "id": "Menggunakan kembali frekuensi di sel yang tidak berdekatan." },
  { "en": "Apa itu 'cluster' sel?", "id": "Sekelompok sel di mana frekuensi dipakai sekali." },
  { "en": "Apa itu 'interferensi co-channel'?", "id": "Interferensi dari sel lain dengan frekuensi sama." },
  { "en": "Apa itu 'interferensi adjacent-channel'?", "id": "Interferensi dari kanal frekuensi di sebelahnya." },
  { "en": "Apa itu 'sektorisasi sel'?", "id": "Membagi sel menjadi beberapa sektor." },
  { "en": "Tujuan sektorisasi sel?", "id": "Mengurangi interferensi dan meningkatkan kapasitas." },
  { "en": "Apa itu 'pemisahan sel' (cell splitting)?", "id": "Membagi sel yang padat menjadi sel lebih kecil." },
  { "en": "Apa itu 'generasi' teknologi seluler (1G, 2G)?", "id": "Tahapan evolusi teknologi seluler." },
  { "en": "Teknologi 1G bersifat apa?", "id": "Bersifat analog, hanya untuk suara." },
  { "en": "Teknologi 2G bersifat apa?", "id": "Digital, suara dan pesan teks (SMS)." },
  { "en": "Teknologi 3G menawarkan apa?", "id": "Akses data internet mobile." },
  { "en": "Teknologi 4G (LTE) menawarkan apa?", "id": "Akses internet broadband berkecepatan tinggi." },
  { "en": "Teknologi 5G menawarkan apa?", "id": "Latensi sangat rendah, kecepatan sangat tinggi." },
  { "en": "Apa itu 'latensi'?", "id": "Waktu tunda dalam transmisi data." },
  { "en": "Apa itu 'throughput'?", "id": "Laju data efektif yang diterima." },
  { "en": "Apa itu 'GSM'?", "id": "Global System for Mobile Communications (standar 2G)." },
  { "en": "Apa itu 'CDMA2000'?", "id": "Standar 3G berbasis CDMA." },
  { "en": "Apa itu 'UMTS'?", "id": "Universal Mobile Telecommunications System (standar 3G)." },
  { "en": "Apa itu 'LTE'?", "id": "Long-Term Evolution (standar 4G)." },
  { "en": "Apa itu 'VoLTE'?", "id": "Voice over LTE." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Teknologi jaringan nirkabel lokal (WLAN)." },
  { "en": "Apa standar IEEE untuk Wi-Fi?", "id": "IEEE 802.11." },
  { "en": "Apa itu 'access point' (AP)?", "id": "Perangkat yang menghubungkan pengguna ke jaringan." },
  { "en": "Apa itu 'SSID'?", "id": "Service Set Identifier, nama jaringan Wi-Fi." },
  { "en": "Apa itu 'enkripsi' pada Wi-Fi?", "id": "Mengamankan data yang dikirim melalui nirkabel." },
  { "en": "Contoh enkripsi Wi-Fi?", "id": "WEP, WPA, WPA2, WPA3." },
  { "en": "Enkripsi Wi-Fi mana yang paling aman?", "id": "WPA3 adalah yang paling aman saat ini." },
  { "en": "Pita frekuensi apa yang digunakan Wi-Fi?", "id": "Pita 2.4 GHz dan 5 GHz." },
  { "en": "Kelebihan pita 2.4 GHz?", "id": "Jangkauan lebih luas, lebih baik menembus halangan." },
  { "en": "Kelemahan pita 2.4 GHz?", "id": "Lebih ramai, rentan terhadap interferensi." },
  { "en": "Kelebihan pita 5 GHz?", "id": "Kecepatan lebih tinggi, lebih sedikit interferensi." },
  { "en": "Kelemahan pita 5 GHz?", "id": "Jangkauan lebih pendek, sulit menembus halangan." },
  { "en": "Apa itu 'channel bonding'?", "id": "Menggabungkan beberapa kanal untuk meningkatkan kecepatan." },
  { "en": "Apa itu 'beamforming'?", "id": "Memfokuskan sinyal Wi-Fi ke arah perangkat." },
  { "en": "Apa itu 'MIMO'?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Fungsi MIMO pada Wi-Fi?", "id": "Menggunakan banyak antena untuk kecepatan lebih tinggi." },
  { "en": "Apa itu 'mesh Wi-Fi'?", "id": "Sistem dengan beberapa unit untuk jangkauan luas." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Standar komunikasi nirkabel jarak sangat pendek." },
  { "en": "Apa itu 'pairing' Bluetooth?", "id": "Proses menghubungkan dua perangkat Bluetooth." },
  { "en": "Teknik spektrum apa yang dipakai Bluetooth?", "id": "Frequency-Hopping Spread Spectrum (FHSS)." },
  { "en": "Apa itu 'piconet'?", "id": "Jaringan kecil perangkat Bluetooth." },
  { "en": "Apa itu 'Bluetooth Low Energy' (BLE)?", "id": "Versi Bluetooth untuk konsumsi daya sangat rendah." },
  { "en": "Apa itu 'NFC'?", "id": "Near Field Communication." },
  { "en": "Berapa jangkauan NFC?", "id": "Hanya beberapa sentimeter saja." },
  { "en": "Prinsip kerja NFC?", "id": "Berdasarkan kopling induktif." },
  { "en": "Contoh penggunaan NFC?", "id": "Pembayaran nirkontak, kartu akses." },
  { "en": "Apa itu 'RFID'?", "id": "Radio-Frequency Identification." },
  { "en": "Komponen utama sistem RFID?", "id": "Tag, pembaca (reader), dan sistem backend." },
  { "en": "Apa itu 'tag RFID pasif'?", "id": "Tag yang dayanya didapat dari sinyal pembaca." },
  { "en": "Apa itu 'tag RFID aktif'?", "id": "Tag yang memiliki sumber daya baterai sendiri." },
  { "en": "Apa itu 'GPS'?", "id": "Global Positioning System." },
  { "en": "Fungsi utama GPS?", "id": "Menentukan posisi geografis di permukaan bumi." },
  { "en": "Berapa satelit minimal untuk menentukan posisi 3D?", "id": "Minimal dibutuhkan empat satelit." },
  { "en": "Apa itu 'trilaterasi'?", "id": "Metode penentuan posisi yang digunakan GPS." },
  { "en": "Apa itu 'komunikasi satelit'?", "id": "Menggunakan satelit sebagai stasiun relay." },
  { "en": "Apa itu 'orbit geostasioner' (GEO)?", "id": "Orbit di mana satelit tampak diam dari bumi." },
  { "en": "Apa itu 'orbit LEO'?", "id": "Low Earth Orbit." },
  { "en": "Apa itu 'orbit MEO'?", "id": "Medium Earth Orbit." },
  { "en": "Keuntungan satelit GEO?", "id": "Cakupan area sangat luas." },
  { "en": "Kelemahan satelit GEO?", "id": "Latensi tinggi dan sinyal lemah." },
  { "en": "Keuntungan satelit LEO?", "id": "Latensi sangat rendah." },
  { "en": "Kelemahan satelit LEO?", "id": "Butuh banyak satelit untuk cakupan global." },
  { "en": "Apa itu 'transponder' satelit?", "id": "Unit penerima dan pemancar di satelit." },
  { "en": "Apa itu 'uplink'?", "id": "Sinyal dari stasiun bumi ke satelit." },
  { "en": "Apa itu 'downlink'?", "id": "Sinyal dari satelit ke stasiun bumi." },
  { "en": "Apa itu 'footprint' satelit?", "id": "Area di bumi yang bisa dijangkau sinyal." },
  { "en": "Apa itu 'serat optik'?", "id": "Media transmisi menggunakan pulsa cahaya." },
  { "en": "Apa komponen utama kabel serat optik?", "id": "Inti (core), selubung (cladding), dan jaket." },
  { "en": "Prinsip kerja serat optik?", "id": "Pemantulan internal total (total internal reflection)." },
  { "en": "Apa itu 'indeks bias'?", "id": "Ukuran seberapa cepat cahaya merambat." },
  { "en": "Bagaimana indeks bias core dan cladding?", "id": "Indeks bias core lebih tinggi dari cladding." },
  { "en": "Apa itu 'serat optik single-mode'?", "id": "Serat dengan inti sangat kecil, satu jalur cahaya." },
  { "en": "Apa itu 'serat optik multi-mode'?", "id": "Serat dengan inti lebih besar, banyak jalur cahaya." },
  { "en": "Mana yang lebih baik untuk jarak jauh?", "id": "Serat optik single-mode." },
  { "en": "Sumber cahaya untuk serat optik?", "id": "LED atau dioda laser." },
  { "en": "Apa itu 'fotodetektor'?", "id": "Mengubah sinyal cahaya kembali menjadi listrik." },
  { "en": "Apa itu 'dispersi' pada serat optik?", "id": "Penyebaran pulsa cahaya saat merambat." },
  { "en": "Apa itu 'atenuasi' pada serat optik?", "id": "Pelemahan intensitas cahaya saat merambat." },
  { "en": "Apa itu 'WDM (Wavelength Division Multiplexing)'?", "id": "Mengirim banyak sinyal dengan warna cahaya berbeda." },
  { "en": "Apa itu 'repeater' atau 'amplifier' optik?", "id": "Menguatkan kembali sinyal cahaya yang lemah." },
  { "en": "Contoh amplifier optik?", "id": "EDFA (Erbium-Doped Fiber Amplifier)." },
  { "en": "Apa itu 'noise' dalam sistem komunikasi?", "id": "Gangguan acak yang tidak diinginkan." },
  { "en": "Apa itu 'noise termal' (Johnson-Nyquist)?", "id": "Noise akibat gerakan termal elektron." },
  { "en": "Apa itu 'shot noise'?", "id": "Noise akibat sifat diskrit dari muatan listrik." },
  { "en": "Apa itu 'interferensi'?", "id": "Gangguan dari sinyal eksternal lain." },
  { "en": "Apa itu 'SNR (Signal-to-Noise Ratio)'?", "id": "Rasio daya sinyal terhadap daya noise." },
  { "en": "Apa itu 'noise figure' (NF)?", "id": "Ukuran seberapa banyak noise ditambahkan komponen." },
  { "en": "Apa itu 'kapasitas kanal' Shannon?", "id": "Batas atas teoritis laju data." },
  { "en": "Kapasitas kanal bergantung pada apa?", "id": "Bandwidth dan rasio sinyal terhadap noise." },
  { "en": "Apa itu 'kode Huffman'?", "id": "Teknik kompresi data lossless." },
  { "en": "Apa itu 'kompresi lossless'?", "id": "Kompresi di mana tidak ada data yang hilang." },
  { "en": "Apa itu 'kompresi lossy'?", "id": "Kompresi dengan menghilangkan beberapa data." },
  { "en": "Contoh kompresi lossy?", "id": "JPEG untuk gambar, MP3 untuk audio." },
  { "en": "Apa itu 'spektrum tersebar' (spread spectrum)?", "id": "Menyebarkan sinyal ke bandwidth yang sangat lebar." },
  { "en": "Apa keuntungan spektrum tersebar?", "id": "Tahan terhadap interferensi dan penyadapan." },
  { "en": "Apa itu 'DSSS (Direct-Sequence Spread Spectrum)'?", "id": "Salah satu teknik spektrum tersebar." },
  { "en": "Apa itu 'FHSS (Frequency-Hopping Spread Spectrum)'?", "id": "Teknik spektrum tersebar dengan melompat frekuensi." },
  { "en": "Apa itu 'kode chipping'?", "id": "Kode yang digunakan dalam DSSS." },
  { "en": "Apa itu 'orthogonalitas'?", "id": "Sifat sinyal yang tidak saling mengganggu." },
  { "en": "Apa itu 'OFDM'?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Prinsip dasar OFDM?", "id": "Membagi data ke banyak sub-pembawa orthogonal." },
  { "en": "Keuntungan OFDM?", "id": "Sangat tahan terhadap interferensi lintasan ganda." },
  { "en": "Kelemahan OFDM?", "id": "Rentan terhadap pergeseran frekuensi." },
  { "en": "Apa itu 'cyclic prefix'?", "id": "Bagian yang ditambahkan di OFDM untuk melawan ISI." },
  { "en": "Apa itu 'PAPR (Peak-to-Average Power Ratio)'?", "id": "Masalah pada sinyal OFDM." },
  { "en": "Apa itu 'SC-FDMA'?", "id": "Single-Carrier FDMA, digunakan di uplink 4G." },
  { "en": "Apa itu 'ADC'?", "id": "Analog-to-Digital Converter." },
  { "en": "Apa itu 'DAC'?", "id": "Digital-to-Analog Converter." },
  { "en": "Apa itu 'sampling rate'?", "id": "Seberapa sering sinyal analog diukur." },
  { "en": "Apa itu 'resolusi' ADC?", "id": "Jumlah bit yang digunakan untuk merepresentasikan sampel." },
  { "en": "Apa itu 'kesalahan kuantisasi' (quantization error)?", "id": "Error akibat pembulatan nilai sampel." },
  { "en": "Apa itu 'modem'?", "id": "Modulator-Demodulator." },
  { "en": "Fungsi modem?", "id": "Mengubah sinyal digital ke analog dan sebaliknya." },
  { "en": "Apa itu 'protokol' komunikasi?", "id": "Sekumpulan aturan untuk pertukaran data." },
  { "en": "Apa itu 'Model OSI'?", "id": "Model konseptual dengan tujuh lapisan jaringan." },
  { "en": "Apa itu 'lapisan fisik' (physical layer)?", "id": "Lapisan yang berurusan dengan transmisi bit." },
  { "en": "Apa itu 'jaringan ad hoc'?", "id": "Jaringan nirkabel tanpa infrastruktur terpusat." },
  { "en": "Apa itu 'frekuensi antara' (IF)?", "id": "Frekuensi tetap hasil pencampuran di penerima." },
  { "en": "Apa itu 'penerima superheterodyne'?", "id": "Arsitektur penerima radio yang paling umum." },
  { "en": "Apa itu 'osilator lokal' (LO)?", "id": "Osilator internal untuk proses pencampuran." },
  { "en": "Apa itu 'mixer' dalam radio?", "id": "Rangkaian untuk mencampur dua sinyal frekuensi." },
  { "en": "Tujuan utama proses 'superheterodyne'?", "id": "Menyederhanakan proses penguatan dan penyaringan." },
  { "en": "Apa itu 'frekuensi gambar' (image frequency)?", "id": "Frekuensi palsu yang bisa masuk ke IF." },
  { "en": "Bagaimana cara menolak 'frekuensi gambar'?", "id": "Menggunakan filter RF sebelum mixer." },
  { "en": "Apa itu 'selektivitas'?", "id": "Kemampuan penerima memilih sinyal yang diinginkan." },
  { "en": "Apa itu 'sensitivitas'?", "id": "Kemampuan penerima mendeteksi sinyal lemah." },
  { "en": "Apa itu 'fidelitas'?", "id": "Kemampuan mereproduksi sinyal asli dengan akurat." },
  { "en": "Apa itu 'modulasi amplitudo' (AM)?", "id": "Amplitudo pembawa diubah oleh sinyal informasi." },
  { "en": "Apa itu 'modulasi frekuensi' (FM)?", "id": "Frekuensi pembawa diubah oleh sinyal informasi." },
  { "en": "Mana yang lebih tahan derau, AM atau FM?", "id": "FM jauh lebih tahan terhadap derau." },
  { "en": "Apa itu 'deviasi frekuensi'?", "id": "Pergeseran frekuensi maksimum pada sinyal FM." },
  { "en": "Apa itu 'indeks modulasi' FM?", "id": "Rasio deviasi frekuensi dan frekuensi modulasi." },
  { "en": "Apa itu 'Aturan Carson'?", "id": "Memperkirakan bandwidth sinyal FM pita lebar." },
  { "en": "Apa itu 'pre-emphasis'?", "id": "Menguatkan frekuensi tinggi sebelum transmisi FM." },
  { "en": "Apa itu 'de-emphasis'?", "id": "Melemahkan kembali frekuensi tinggi di penerima." },
  { "en": "Tujuan 'pre-emphasis' dan 'de-emphasis'?", "id": "Meningkatkan SNR pada sinyal FM." },
  { "en": "Apa itu 'modulasi digital'?", "id": "Proses modulasi untuk sinyal digital (bit)." },
  { "en": "Apa itu 'Amplitude Shift Keying' (ASK)?", "id": "Bit direpresentasikan oleh level amplitudo." },
  { "en": "Apa itu 'Frequency Shift Keying' (FSK)?", "id": "Bit direpresentasikan oleh frekuensi berbeda." },
  { "en": "Apa itu 'Phase Shift Keying' (PSK)?", "id": "Bit direpresentasikan oleh fasa berbeda." },
  { "en": "Apa itu 'BPSK'?", "id": "Binary PSK, menggunakan dua fasa." },
  { "en": "Berapa bit per simbol pada BPSK?", "id": "Satu bit per simbol." },
  { "en": "Apa itu 'QPSK'?", "id": "Quadrature PSK, menggunakan empat fasa." },
  { "en": "Berapa bit per simbol pada QPSK?", "id": "Dua bit per simbol." },
  { "en": "Apa itu 'QAM'?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa yang digabungkan dalam QAM?", "id": "Menggabungkan ASK dan PSK." },
  { "en": "Berapa bit per simbol pada 16-QAM?", "id": "Empat bit per simbol." },
  { "en": "Apa itu 'diagram konstelasi'?", "id": "Peta visual dari simbol-simbol modulasi." },
  { "en": "Apa itu 'laju bit' (bit rate)?", "id": "Jumlah bit per detik (bps)." },
  { "en": "Apa itu 'laju simbol' (baud rate)?", "id": "Jumlah simbol per detik (baud)." },
  { "en": "Apa itu 'efisiensi spektral'?", "id": "Laju bit per satuan bandwidth (bps/Hz)." },
  { "en": "Apa itu 'sampling'?", "id": "Mengukur sinyal analog pada interval waktu." },
  { "en": "Apa itu 'Teorema Nyquist'?", "id": "Frekuensi sampling minimal dua kali frekuensi sinyal." },
  { "en": "Apa itu 'aliasing'?", "id": "Distorsi akibat sampling rate terlalu rendah." },
  { "en": "Apa itu 'kuantisasi'?", "id": "Membulatkan nilai sampel ke level diskrit." },
  { "en": "Apa itu 'kesalahan kuantisasi'?", "id": "Error yang timbul dari proses kuantisasi." },
  { "en": "Apa itu 'Pulse Code Modulation' (PCM)?", "id": "Metode standar konversi analog ke digital." },
  { "en": "Apa itu 'multiplexing'?", "id": "Menggabungkan beberapa sinyal dalam satu kanal." },
  { "en": "Apa itu 'FDM'?", "id": "Frequency Division Multiplexing." },
  { "en": "Apa itu 'TDM'?", "id": "Time Division Multiplexing." },
  { "en": "Apa itu 'WDM'?", "id": "Wavelength Division Multiplexing (untuk serat optik)." },
  { "en": "Apa itu 'multiple access'?", "id": "Teknik berbagi satu kanal oleh banyak pengguna." },
  { "en": "Apa itu 'FDMA'?", "id": "Frequency Division Multiple Access." },
  { "en": "Apa itu 'TDMA'?", "id": "Time Division Multiple Access." },
  { "en": "Apa itu 'CDMA'?", "id": "Code Division Multiple Access." },
  { "en": "Apa itu 'spread spectrum'?", "id": "Menyebarkan sinyal ke bandwidth yang lebar." },
  { "en": "Apa itu 'DSSS'?", "id": "Direct-Sequence Spread Spectrum." },
  { "en": "Apa itu 'FHSS'?", "id": "Frequency-Hopping Spread Spectrum." },
  { "en": "Apa itu 'kode chipping'?", "id": "Kode penyebar yang digunakan dalam DSSS." },
  { "en": "Apa itu 'orthogonalitas'?", "id": "Sifat tidak saling mengganggu antar sinyal." },
  { "en": "Apa itu 'OFDM'?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Keuntungan utama OFDM?", "id": "Sangat tahan terhadap interferensi lintasan ganda." },
  { "en": "Apa itu 'Inter-Symbol Interference' (ISI)?", "id": "Gangguan dari simbol sebelumnya pada simbol saat ini." },
  { "en": "Apa itu 'cyclic prefix'?", "id": "Melindungi sinyal OFDM dari ISI." },
  { "en": "Apa itu 'propagasi' gelombang?", "id": "Cara gelombang merambat di medium." },
  { "en": "Apa itu 'propagasi garis pandang' (LoS)?", "id": "Jalur lurus antara pemancar dan penerima." },
  { "en": "Apa itu 'gelombang tanah'?", "id": "Gelombang yang merambat mengikuti permukaan bumi." },
  { "en": "Apa itu 'gelombang langit'?", "id": "Gelombang yang dipantulkan oleh ionosfer." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Penyebab utama 'fading'?", "id": "Propagasi lintasan ganda (multipath)." },
  { "en": "Apa itu 'redaman' (attenuation)?", "id": "Pelemahan sinyal seiring jarak." },
  { "en": "Apa itu 'gain'?", "id": "Penguatan sinyal, kebalikan dari redaman." },
  { "en": "Apa itu 'antena dipol'?", "id": "Antena radio paling dasar." },
  { "en": "Apa itu 'gain antena'?", "id": "Kemampuan antena memfokuskan pancaran sinyal." },
  { "en": "Apa itu 'polarisasi' antena?", "id": "Orientasi medan listrik dari gelombang." },
  { "en": "Apa itu 'sistem seluler'?", "id": "Jaringan nirkabel yang terbagi dalam sel-sel." },
  { "en": "Apa itu 'BTS'?", "id": "Base Transceiver Station." },
  { "en": "Apa itu 'handover'?", "id": "Perpindahan koneksi antar sel saat bergerak." },
  { "en": "Apa itu 'reuse frekuensi'?", "id": "Penggunaan ulang frekuensi di sel berbeda." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Teknologi jaringan nirkabel lokal." },
  { "en": "Pita frekuensi Wi-Fi?", "id": "2.4 GHz dan 5 GHz." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Teknologi nirkabel untuk jarak pendek." },
  { "en": "Apa itu 'GPS'?", "id": "Sistem penentuan posisi global." },
  { "en": "Apa itu 'serat optik'?", "id": "Media transmisi menggunakan sinyal cahaya." },
  { "en": "Prinsip kerja serat optik?", "id": "Pemantulan internal total." },
  { "en": "Apa itu 'noise'?", "id": "Sinyal acak yang tidak diinginkan." },
  { "en": "Apa itu 'SNR'?", "id": "Signal-to-Noise Ratio." },
  { "en": "Apa itu 'Bit Error Rate' (BER)?", "id": "Persentase bit yang diterima salah." },
  { "en": "Apa itu 'kode deteksi error'?", "id": "Kode untuk mengetahui adanya error." },
  { "en": "Contoh kode deteksi error?", "id": "Bit paritas, checksum, CRC." },
  { "en": "Apa itu 'kode koreksi error'?", "id": "Kode untuk memperbaiki bit yang salah." },
  { "en": "Apa itu 'Forward Error Correction' (FEC)?", "id": "Menambahkan bit redundan untuk koreksi." },
  { "en": "Apa itu 'interleaving'?", "id": "Mengacak urutan bit untuk melawan burst error." },
  { "en": "Apa itu 'burst error'?", "id": "Sekelompok error bit yang terjadi berurutan." },
  { "en": "Apa itu 'protokol'?", "id": "Sekumpulan aturan dalam komunikasi data." },
  { "en": "Apa itu 'OSI Layer'?", "id": "Model referensi tujuh lapisan untuk jaringan." },
  { "en": "Apa itu 'lapisan fisik'?", "id": "Lapisan 1, berhubungan dengan sinyal listrik." },
  { "en": "Apa itu 'lapisan data link'?", "id": "Lapisan 2, berhubungan dengan frame dan MAC." },
  { "en": "Apa itu 'lapisan jaringan'?", "id": "Lapisan 3, berhubungan dengan routing dan IP." },
  { "en": "Apa itu 'lapisan transport'?", "id": "Lapisan 4, berhubungan dengan TCP dan UDP." },
  { "en": "Apa itu 'TCP'?", "id": "Transmission Control Protocol (andal)." },
  { "en": "Apa itu 'UDP'?", "id": "User Datagram Protocol (cepat, tidak andal)." },
  { "en": "Apa itu 'IP Address'?", "id": "Alamat unik untuk perangkat di jaringan." },
  { "en": "Apa itu 'MAC Address'?", "id": "Alamat fisik unik dari kartu jaringan." },
  { "en": "Apa itu 'frekuensi radio' (RF)?", "id": "Spektrum EM untuk komunikasi nirkabel." },
  { "en": "Rentang frekuensi VHF?", "id": "30 MHz hingga 300 MHz." },
  { "en": "Rentang frekuensi UHF?", "id": "300 MHz hingga 3 GHz." },
  { "en": "Rentang frekuensi SHF (microwave)?", "id": "3-30 GHz." },
  { "en": "Apa itu 'bandwidth' sebuah sinyal?", "id": "Lebar rentang frekuensi yang ditempati." },
  { "en": "Apa itu 'bandwidth' sebuah kanal?", "id": "Lebar rentang frekuensi yang tersedia." },
  { "en": "Apa itu 'informasi'?", "id": "Mengurangi ketidakpastian." },
  { "en": "Satuan dari informasi?", "id": "Bit adalah satuan informasi." },
  { "en": "Apa itu 'entropi' dalam informasi?", "id": "Ukuran ketidakpastian rata-rata." },
  { "en": "Apa itu 'redundansi' data?", "id": "Informasi berlebih yang tidak esensial." },
  { "en": "Apa itu 'pengkodean sumber'?", "id": "Proses menghilangkan redundansi (kompresi)." },
  { "en": "Apa itu 'pengkodean kanal'?", "id": "Menambahkan redundansi untuk melawan error." },
  { "en": "Apa itu 'laju informasi'?", "id": "Entropi per satuan waktu." },
  { "en": "Kapan laju bit maksimum?", "id": "Saat simbol 0 dan 1 muncul seimbang." },
  { "en": "Apa itu 'kapasitas kanal Shannon'?", "id": "Batas atas teoritis laju data." },
  { "en": "Apa itu 'diagram mata' (eye diagram)?", "id": "Alat visualisasi kualitas sinyal digital." },
  { "en": "Mata yang terbuka lebar artinya?", "id": "Kualitas sinyal bagus, noise rendah." },
  { "en": "Mata yang tertutup artinya?", "id": "Kualitas sinyal buruk, ISI tinggi." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi waktu sesaat pada sinyal digital." },
  { "en": "Apa itu 'filter pencocok' (matched filter)?", "id": "Filter penerima optimal untuk memaksimalkan SNR." },
  { "en": "Apa itu 'equalizer'?", "id": "Filter untuk mengkompensasi distorsi kanal." },
  { "en": "Apa itu 'distorsi amplitudo'?", "id": "Perubahan gain pada frekuensi berbeda." },
  { "en": "Apa itu 'distorsi fasa'?", "id": "Pergeseran fasa tidak linier terhadap frekuensi." },
  { "en": "Apa itu 'delay grup'?", "id": "Ukuran dari distorsi fasa." },
  { "en": "Apa itu 'diferensial PSK' (DPSK)?", "id": "PSK yang tidak butuh demodulasi koheren." },
  { "en": "Bagaimana cara kerja DPSK?", "id": "Informasi dikodekan dalam perbedaan fasa." },
  { "en": "Apa itu 'M-ary PSK'?", "id": "PSK yang menggunakan lebih dari dua fasa." },
  { "en": "Contoh M-ary PSK?", "id": "QPSK (M=4), 8-PSK (M=8)." },
  { "en": "Apa itu 'offset QPSK' (OQPSK)?", "id": "Varian QPSK untuk mengurangi perubahan fasa." },
  { "en": "Apa itu 'Minimum Shift Keying' (MSK)?", "id": "Jenis FSK dengan transisi fasa kontinu." },
  { "en": "Apa itu 'Gaussian MSK' (GMSK)?", "id": "MSK yang dilewatkan filter Gaussian." },
  { "en": "Di mana GMSK digunakan?", "id": "Pada sistem seluler GSM." },
  { "en": "Apa itu 'spektrum daya'?", "id": "Distribusi daya sinyal terhadap frekuensi." },
  { "en": "Apa itu 'kerapatan spektral daya' (PSD)?", "id": "Daya per satuan bandwidth." },
  { "en": "Apa itu 'proses acak' (random process)?", "id": "Model matematis untuk sinyal noise." },
  { "en": "Apa itu 'proses stasioner'?", "id": "Proses yang statistiknya tidak berubah waktu." },
  { "en": "Apa itu 'proses ergodik'?", "id": "Rata-rata waktu sama dengan rata-rata ansambel." },
  { "en": "Apa itu 'white noise'?", "id": "Noise yang PSD-nya datar di semua frekuensi." },
  { "en": "Apa itu 'AWGN'?", "id": "Additive White Gaussian Noise." },
  { "en": "Apa itu 'kanal AWGN'?", "id": "Model kanal komunikasi paling sederhana." },
  { "en": "Apa itu 'noise figure' (NF)?", "id": "Ukuran degradasi SNR oleh suatu komponen." },
  { "en": "Apa itu 'suhu noise'?", "id": "Representasi daya noise sebagai suhu." },
  { "en": "Hubungan NF dan suhu noise?", "id": "Keduanya mengukur hal yang sama." },
  { "en": "Apa itu 'amplifier derau rendah' (LNA)?", "id": "Penguat pertama di penerima dengan NF rendah." },
  { "en": "Mengapa LNA ditaruh paling depan?", "id": "Untuk memaksimalkan SNR keseluruhan sistem." },
  { "en": "Apa itu 'pencampuran frekuensi' (mixing)?", "id": "Proses mengalikan dua sinyal." },
  { "en": "Hasil dari pencampuran frekuensi?", "id": "Menghasilkan frekuensi jumlah dan selisih." },
  { "en": "Apa itu 'up-conversion'?", "id": "Mengubah sinyal ke frekuensi lebih tinggi." },
  { "en": "Apa itu 'down-conversion'?", "id": "Mengubah sinyal ke frekuensi lebih rendah." },
  { "en": "Apa itu 'penguat RF'?", "id": "Penguat untuk sinyal frekuensi radio." },
  { "en": "Apa itu 'penguat IF'?", "id": "Penguat untuk sinyal frekuensi antara." },
  { "en": "Apa itu 'AGC (Automatic Gain Control)'?", "id": "Menjaga level sinyal output tetap konstan." },
  { "en": "Apa itu 'demodulator FM'?", "id": "Contohnya adalah diskriminator atau PLL." },
  { "en": "Apa itu 'limitier' pada penerima FM?", "id": "Menghilangkan variasi amplitudo (noise)." },
  { "en": "Apa itu 'AFC (Automatic Frequency Control)'?", "id": "Menjaga osilator lokal tetap pada frekuensi." },
  { "en": "Apa itu 'squelch'?", "id": "Membisukan output audio saat sinyal lemah." },
  { "en": "Apa itu 'amplifier kelas A'?", "id": "Sangat linier tapi tidak efisien." },
  { "en": "Apa itu 'amplifier kelas C'?", "id": "Sangat efisien tapi tidak linier." },
  { "en": "Amplifier kelas apa untuk pemancar RF?", "id": "Sering menggunakan kelas C atau AB." },
  { "en": "Apa itu 'osilator kristal'?", "id": "Osilator sangat stabil menggunakan kristal kuarsa." },
  { "en": "Apa itu 'synthesizer frekuensi'?", "id": "Rangkaian untuk menghasilkan banyak frekuensi stabil." },
  { "en": "Apa itu 'duplexer'?", "id": "Filter untuk memisahkan sinyal pancar dan terima." },
  { "en": "Kapan duplexer digunakan?", "id": "Saat satu antena dipakai untuk pancar/terima." },
  { "en": "Apa itu 'FDD (Frequency Division Duplex)'?", "id": "Pancar dan terima di frekuensi berbeda." },
  { "en": "Apa itu 'TDD (Time Division Duplex)'?", "id": "Pancar dan terima di slot waktu berbeda." },
  { "en": "Apa itu 'propagasi gelombang radio'?", "id": "Cara gelombang radio merambat di atmosfer." },
  { "en": "Apa itu 'troposfer'?", "id": "Lapisan atmosfer paling bawah." },
  { "en": "Apa itu 'ducting' troposfer?", "id": "Menjebak gelombang radio, jangkauan lebih jauh." },
  { "en": "Apa itu 'hamburan' (scattering)?", "id": "Penyebaran gelombang radio oleh objek kecil." },
  { "en": "Apa itu 'difraksi'?", "id": "Pembelokan gelombang di sekitar tepi penghalang." },
  { "en": "Apa itu 'model propagasi'?", "id": "Model matematis untuk memprediksi kuat sinyal." },
  { "en": "Apa itu 'link budget'?", "id": "Perhitungan semua gain dan loss dalam sistem." },
  { "en": "Apa itu 'margin redaman' (fade margin)?", "id": "Daya ekstra untuk mengatasi fading." },
  { "en": "Apa itu 'diversitas' (diversity)?", "id": "Teknik untuk melawan fading." },
  { "en": "Contoh teknik diversitas?", "id": "Diversitas ruang, frekuensi, atau waktu." },
  { "en": "Apa itu 'diversitas ruang'?", "id": "Menggunakan beberapa antena di lokasi berbeda." },
  { "en": "Apa itu 'RAKE receiver'?", "id": "Penerima yang memanfaatkan sinyal lintasan ganda." },
  { "en": "Di mana RAKE receiver digunakan?", "id": "Pada sistem CDMA." },
  { "en": "Apa itu 'kode konvolusional'?", "id": "Jenis kode koreksi error (FEC)." },
  { "en": "Apa itu 'algoritma Viterbi'?", "id": "Algoritma untuk mendekode kode konvolusional." },
  { "en": "Apa itu 'turbo codes'?", "id": "Kode FEC yang performanya mendekati batas Shannon." },
  { "en": "Apa itu 'LDPC codes'?", "id": "Low-Density Parity-Check codes." },
  { "en": "Apa itu 'interleaving'?", "id": "Mengacak urutan bit untuk melawan 'burst error'." },
  { "en": "Apa itu 'burst error'?", "id": "Error bit yang terjadi secara berurutan." },
  { "en": "Apa itu 'ARQ (Automatic Repeat Request)'?", "id": "Protokol yang meminta pengiriman ulang data." },
  { "en": "Apa itu 'Hybrid ARQ'?", "id": "Menggabungkan ARQ dengan FEC." },
  { "en": "Apa itu 'flow control'?", "id": "Mengatur laju pengiriman data." },
  { "en": "Apa itu 'congestion control'?", "id": "Mencegah kepadatan berlebih di jaringan." },
  { "en": "Apa itu 'jaringan circuit-switched'?", "id": "Jalur komunikasi didedikasikan selama sesi." },
  { "en": "Contoh jaringan circuit-switched?", "id": "Jaringan telepon tradisional." },
  { "en": "Apa itu 'jaringan packet-switched'?", "id": "Data dipecah jadi paket dan dikirim." },
  { "en": "Contoh jaringan packet-switched?", "id": "Internet." },
  { "en": "Apa itu 'header' paket?", "id": "Berisi informasi alamat dan kontrol." },
  { "en": "Apa itu 'payload' paket?", "id": "Berisi data pengguna yang sebenarnya." },
  { "en": "Apa itu 'routing'?", "id": "Proses menentukan jalur terbaik untuk paket." },
  { "en": "Apa itu 'router'?", "id": "Perangkat untuk menghubungkan jaringan berbeda." },
  { "en": "Apa itu 'switch' jaringan?", "id": "Menghubungkan perangkat dalam satu jaringan lokal." },
  { "en": "Apa itu 'hub' jaringan?", "id": "Versi switch yang lebih sederhana (kurang cerdas)." },
  { "en": "Apa itu 'LAN'?", "id": "Local Area Network." },
  { "en": "Apa itu 'WAN'?", "id": "Wide Area Network." },
  { "en": "Apa contoh dari WAN?", "id": "Internet adalah contoh WAN terbesar." },
  { "en": "Apa itu 'MAN'?", "id": "Metropolitan Area Network." },
  { "en": "Apa itu 'PAN'?", "id": "Personal Area Network (misalnya, Bluetooth)." },
  { "en": "Apa itu 'topologi' jaringan?", "id": "Tata letak fisik atau logis jaringan." },
  { "en": "Contoh topologi fisik?", "id": "Bus, Bintang (Star), Cincin (Ring)." },
  { "en": "Topologi apa yang paling umum untuk LAN?", "id": "Topologi Bintang (Star)." },
  { "en": "Apa itu 'bandwidth'?", "id": "Kapasitas maksimum dari suatu kanal." },
  { "en": "Apa itu 'throughput'?", "id": "Laju transfer data aktual yang tercapai." },
  { "en": "Apa itu 'latensi'?", "id": "Waktu tunda total dari pengirim ke penerima." },
  { "en": "Apa itu 'ping'?", "id": "Waktu bolak-balik (round-trip time) ke server." },
  { "en": "Apa itu 'server'?", "id": "Komputer yang menyediakan layanan ke klien." },
  { "en": "Apa itu 'klien'?", "id": "Komputer yang meminta layanan dari server." },
  { "en": "Apa itu 'IP (Internet Protocol)'?", "id": "Protokol untuk pengalamatan dan routing." },
  { "en": "Apa itu 'TCP (Transmission Control Protocol)'?", "id": "Protokol andal berorientasi koneksi." },
  { "en": "Fitur utama TCP?", "id": "Kontrol error, kontrol aliran, koneksi andal." },
  { "en": "Apa itu 'UDP (User Datagram Protocol)'?", "id": "Protokol tidak andal tanpa koneksi." },
  { "en": "Kapan UDP digunakan?", "id": "Untuk streaming video, game online (kecepatan > keandalan)." },
  { "en": "Apa itu 'port' jaringan?", "id": "Nomor untuk mengidentifikasi aplikasi di perangkat." },
  { "en": "Port 80 untuk apa?", "id": "Untuk layanan web HTTP." },
  { "en": "Port 443 untuk apa?", "id": "Untuk layanan web aman HTTPS." },
  { "en": "Apa itu 'DNS'?", "id": "Domain Name System." },
  { "en": "Fungsi DNS?", "id": "Menerjemahkan nama domain ke alamat IP." },
  { "en": "Apa itu 'DHCP'?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Fungsi DHCP?", "id": "Memberikan alamat IP secara otomatis." },
  { "en": "Apa itu 'NAT'?", "id": "Network Address Translation." },
  { "en": "Fungsi NAT?", "id": "Memungkinkan banyak perangkat berbagi satu IP publik." },
  { "en": "Apa itu 'firewall'?", "id": "Sistem keamanan untuk menyaring lalu lintas jaringan." },
  { "en": "Apa itu 'VPN'?", "id": "Virtual Private Network." },
  { "en": "Fungsi VPN?", "id": "Membuat koneksi aman melalui jaringan publik." },
  { "en": "Apa itu 'sinyal analog'?", "id": "Sinyal kontinu dalam waktu dan amplitudo." },
  { "en": "Apa itu 'sinyal digital'?", "id": "Sinyal diskrit dalam waktu dan amplitudo." },
  { "en": "Keuntungan sinyal digital?", "id": "Tahan noise, mudah diproses dan disimpan." },
  { "en": "Apa itu 'coding'?", "id": "Representasi informasi menggunakan simbol." },
  { "en": "Apa itu 'line coding'?", "id": "Cara merepresentasikan bit sebagai sinyal listrik." },
  { "en": "Contoh 'line coding'?", "id": "NRZ, RZ, Manchester, Bipolar AMI." },
  { "en": "Apa masalah 'line coding' NRZ?", "id": "Masalah sinkronisasi dan komponen DC." },
  { "en": "Apa keuntungan kode Manchester?", "id": "Tidak ada komponen DC, sinkronisasi mudah." },
  { "en": "Apa itu 'sinkronisasi'?", "id": "Menyamakan waktu antara pengirim dan penerima." },
  { "en": "Apa itu 'transmisi asinkron'?", "id": "Menggunakan bit start/stop untuk sinkronisasi." },
  { "en": "Apa itu 'transmisi sinkron'?", "id": "Menggunakan sinyal clock bersama." },
  { "en": "Apa itu 'modulasi baseband'?", "id": "Transmisi sinyal digital tanpa modulasi carrier." },
  { "en": "Apa itu 'modulasi passband'?", "id": "Transmisi dengan menumpangkan pada carrier." },
  { "en": "Apa itu 'amplitudo'?", "id": "Kekuatan atau level maksimum sinyal." },
  { "en": "Apa itu 'frekuensi'?", "id": "Jumlah getaran atau siklus per detik." },
  { "en": "Apa itu 'fasa'?", "id": "Posisi relatif sinyal dalam satu siklus." },
  { "en": "Apa itu 'noise putih'?", "id": "Noise yang distribusinya merata di semua frekuensi." },
  { "en": "Apa itu 'interferensi'?", "id": "Gangguan dari sinyal lain yang tidak diinginkan." },
  { "en": "Apa itu 'kanal komunikasi'?", "id": "Medium fisik tempat sinyal merambat." },
  { "en": "Apa itu 'atenuasi'?", "id": "Pelemahan sinyal saat merambat melalui kanal." },
  { "en": "Apa itu 'distorsi'?", "id": "Perubahan bentuk sinyal yang tidak diinginkan." },
  { "en": "Apa itu 'amplifier'?", "id": "Perangkat untuk menaikkan kekuatan sinyal." },
  { "en": "Apa itu 'repeater'?", "id": "Menerima, membersihkan, dan mengirim ulang sinyal." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang EM." },
  { "en": "Apa itu 'gain antena'?", "id": "Ukuran seberapa fokus pancaran antena." },
  { "en": "Apa itu 'polarisasi' gelombang?", "id": "Orientasi getaran medan listrik." },
  { "en": "Apa itu 'modulator AM'?", "id": "Rangkaian untuk menghasilkan sinyal AM." },
  { "en": "Apa itu 'demodulator AM'?", "id": "Rangkaian untuk mendeteksi sinyal AM." },
  { "en": "Apa itu 'modulator FM'?", "id": "Rangkaian untuk menghasilkan sinyal FM." },
  { "en": "Apa itu 'demodulator FM'?", "id": "Rangkaian untuk mendeteksi sinyal FM." },
  { "en": "Apa itu 'PLL'?", "id": "Phase-Locked Loop." },
  { "en": "Fungsi PLL?", "id": "Demodulasi FM, sintesis frekuensi, pemulihan clock." },
  { "en": "Apa itu 'VCO'?", "id": "Voltage-Controlled Oscillator." },
  { "en": "Fungsi VCO?", "id": "Frekuensi output dikontrol oleh tegangan input." },
  { "en": "Apa itu 'diagram blok'?", "id": "Representasi sistem menggunakan blok fungsional." },
  { "en": "Apa itu 'sampling rate'?", "id": "Jumlah sampel per detik." },
  { "en": "Apa itu 'bit depth' (resolusi kuantisasi)?", "id": "Jumlah bit per sampel." },
  { "en": "Semakin tinggi bit depth, hasilnya?", "id": "Kualitas suara/gambar semakin baik." },
  { "en": "Apa itu 'codec'?", "id":- "Coder-Decoder." },
  { "en": "Fungsi codec?", "id": "Melakukan kompresi dan dekompresi data." },
  { "en": "Apa itu 'HTTP'?", "id": "Hypertext Transfer Protocol." },
  { "en": "Apa itu 'FTP'?", "id": "File Transfer Protocol." },
  { "en": "Apa itu 'SMTP'?", "id": "Simple Mail Transfer Protocol (untuk kirim email)." },
  { "en": "Apa itu 'POP3'?", "id": "Post Office Protocol 3 (untuk terima email)." },
  { "en": "Apa itu 'IMAP'?", "id": "Internet Message Access Protocol." },
  { "en": "Apa itu 'Ethernet'?", "id": "Standar umum untuk jaringan LAN kabel." },
  { "en": "Apa itu 'kabel UTP'?", "id": "Unshielded Twisted Pair." },
  { "en": "Apa itu 'konektor RJ45'?", "id": "Konektor untuk kabel Ethernet." },
  { "en": "Apa itu 'serat optik'?", "id": "Transmisi data menggunakan pulsa cahaya." },
  { "en": "Apa keuntungan serat optik?", "id": "Kecepatan tinggi, tahan interferensi." },
  { "en": "Apa itu 'single-mode fiber'?", "id": "Untuk jarak sangat jauh dan kecepatan tinggi." },
  { "en": "Apa itu 'multi-mode fiber'?", "id": "Untuk jarak lebih pendek (misalnya dalam gedung)." },
  { "en": "Apa itu 'WDM'?", "id": "Wavelength Division Multiplexing." },
  { "en": "Apa itu 'seluler'?", "id": "Jaringan nirkabel terbagi dalam area sel." },
  { "en": "Apa itu 'BTS'?", "id": "Base Transceiver Station." },
  { "en": "Apa itu 'handover'?", "id": "Perpindahan koneksi otomatis antar sel." },
  { "en": "Apa itu 'roaming'?", "id": "Menggunakan layanan di luar jaringan asal." },
  { "en": "Apa itu 'SIM card'?", "id": "Subscriber Identity Module." },
  { "en": "Apa itu 'IMEI'?", "id": "International Mobile Equipment Identity." },
  { "en": "Apa itu 'uplink'?", "id": "Komunikasi dari pengguna ke jaringan." },
  { "en": "Apa itu 'downlink'?", "id": "Komunikasi dari jaringan ke pengguna." },
  { "en": "Apa itu 'spektrum frekuensi'?", "id": "Sumber daya terbatas yang dialokasikan." },
  { "en": "Apa itu 'lisensi' spektrum?", "id": "Hak untuk menggunakan pita frekuensi tertentu." },
  { "en": "Apa itu 'pencocokan impedansi'?", "id": "Menyesuaikan impedansi antena, kabel, dan perangkat." },
  { "en": "Mengapa pencocokan impedansi penting?", "id": "Untuk transfer daya maksimum." },
  { "en": "Apa itu 'VSWR'?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Apa yang diindikasikan oleh VSWR tinggi?", "id": "Pencocokan impedansi yang buruk." },
  { "en": "Apa itu 'penerima homodyne' (direct-conversion)?", "id": "Penerima yang langsung mengubah RF ke baseband." },
  { "en": "Apa itu 'penerima heterodyne'?", "id": "Penerima yang menggunakan frekuensi antara (IF)." },
  { "en": "Apa itu 'osilator'?", "id": "Rangkaian yang menghasilkan sinyal periodik." },
  { "en": "Apa fungsi osilator di pemancar?", "id": "Menghasilkan sinyal pembawa (carrier)." },
  { "en": "Apa itu 'kristal kuarsa'?", "id": "Digunakan untuk membuat osilator sangat stabil." },
  { "en": "Apa itu 'efek piezoelektrik'?", "id": "Kristal bergetar saat diberi tegangan." },
  { "en": "Apa itu 'synthesizer frekuensi'?", "id": "Rangkaian untuk menghasilkan banyak frekuensi stabil." },
  { "en": "Apa itu 'PLL (Phase-Locked Loop)'?", "id": "Sirkuit umpan balik untuk mengunci fasa." },
  { "en": "Apa itu 'linearitas' amplifier?", "id": "Kemampuan menguatkan sinyal tanpa distorsi." },
  { "en": "Apa itu 'titik kompresi 1-dB'?", "id": "Ukuran batas linearitas sebuah penguat." },
  { "en": "Apa itu 'intermodulasi' (IMD)?", "id": "Produk distorsi dari sinyal non-linier." },
  { "en": "Apa itu 'redaman' (attenuation)?", "id": "Pelemahan sinyal saat melewati medium." },
  { "en": "Apa itu 'penguatan' (gain)?", "id": "Peningkatan kekuatan sinyal oleh amplifier." },
  { "en": "Satuan dari gain atau redaman?", "id": "Desibel (dB) adalah satuannya." },
  { "en": "Apa itu 'filter Butterworth'?", "id": "Filter dengan respons passband paling datar." },
  { "en": "Apa itu 'filter Chebyshev'?", "id": "Filter dengan roll-off curam tapi ada riak." },
  { "en": "Apa itu 'filter Bessel'?", "id": "Filter dengan respons fasa paling linier." },
  { "en": "Apa itu 'faktor Q' (quality factor)?", "id": "Ukuran selektivitas dari filter atau resonator." },
  { "en": "Apa itu 'pemrosesan sinyal digital' (DSP)?", "id": "Memanipulasi sinyal menggunakan teknik digital." },
  { "en": "Apa itu 'transformasi Fourier'?", "id": "Mengubah sinyal dari domain waktu ke frekuensi." },
  { "en": "Apa itu 'FFT (Fast Fourier Transform)'?", "id": "Algoritma efisien untuk transformasi Fourier." },
  { "en": "Apa itu 'filter digital'?", "id": "Filter yang diimplementasikan dalam perangkat lunak." },
  { "en": "Contoh filter digital?", "id": "Filter FIR dan IIR." },
  { "en": "Apa itu 'filter FIR'?", "id": "Finite Impulse Response." },
  { "en": "Apa itu 'filter IIR'?", "id": "Infinite Impulse Response." },
  { "en": "Apa itu 'software-defined radio' (SDR)?", "id": "Radio yang fungsinya ditentukan perangkat lunak." },
  { "en": "Apa itu 'cognitive radio'?", "id": "Radio cerdas yang bisa beradaptasi." },
  { "en": "Apa itu 'dupleks'?", "id": "Kemampuan komunikasi dua arah." },
  { "en": "Apa itu 'FDD (Frequency Division Duplex)'?", "id": "Menggunakan frekuensi berbeda untuk uplink/downlink." },
  { "en": "Apa itu 'TDD (Time Division Duplex)'?", "id": "Menggunakan slot waktu berbeda untuk uplink/downlink." },
  { "en": "Apa itu 'Internet of Things' (IoT)?", "id": "Jaringan perangkat fisik yang saling terhubung." },
  { "en": "Contoh protokol komunikasi IoT?", "id": "MQTT, CoAP, LoRaWAN." },
  { "en": "Apa itu 'LoRaWAN'?", "id": "Protokol nirkabel daya rendah jarak jauh." },
  { "en": "Apa itu 'propagasi gelombang mikro'?", "id": "Sangat dipengaruhi oleh hujan dan atmosfer." },
  { "en": "Apa itu 'redaman hujan' (rain fade)?", "id": "Pelemahan sinyal microwave akibat hujan." },
  { "en": "Apa itu 'polaritas silang' (cross-polarization)?", "id": "Interferensi antara sinyal polarisasi berbeda." },
  { "en": "Apa itu 'antena MIMO'?", "id": "Sistem dengan banyak antena di pemancar/penerima." },
  { "en": "Tujuan utama MIMO?", "id": "Meningkatkan kecepatan dan keandalan data." },
  { "en": "Apa itu 'beamforming'?", "id": "Mengarahkan energi antena ke pengguna tertentu." },
  { "en": "Apa itu 'sel kecil' (small cell)?", "id": "BTS daya rendah untuk meningkatkan kapasitas." },
  { "en": "Apa itu 'jaringan heterogen' (HetNet)?", "id": "Jaringan yang terdiri dari sel besar dan kecil." },
  { "en": "Apa itu 'carrier aggregation'?", "id": "Menggabungkan beberapa pita frekuensi untuk kecepatan." },
  { "en": "Apa itu 'Lisensi Pita Frekuensi'?", "id": "Hak eksklusif menggunakan pita frekuensi." },
  { "en": "Apa itu 'Pita Frekuensi Tanpa Lisensi'?", "id": "Pita frekuensi yang bebas digunakan (Wi-Fi, Bluetooth)." },
  { "en": "Contoh pita tanpa lisensi?", "id": "Pita ISM (Industrial, Scientific, and Medical)." },
  { "en": "Apa itu 'daya ekuivalen radiasi isotropik' (EIRP)?", "id": "Ukuran total daya yang dipancarkan." },
  { "en": "Apa itu 'link budget'?", "id": "Perhitungan semua gain dan loss dalam sistem." },
  { "en": "Tujuan 'link budget'?", "id": "Memastikan sinyal yang diterima cukup kuat." },
  { "en": "Apa itu 'margin redaman' (fade margin)?", "id": "Daya ekstra untuk mengatasi redaman tak terduga." },
  { "en": "Apa itu 'orthogonalitas' dalam OFDM?", "id": "Sub-carrier tidak saling mengganggu." },
  { "en": "Apa itu 'cyclic prefix' di OFDM?", "id": "Menghilangkan interferensi antar simbol." },
  { "en": "Apa itu 'modulasi adaptif'?", "id": "Mengubah skema modulasi sesuai kondisi kanal." },
  { "en": "Saat sinyal kuat, modulasi apa yang dipakai?", "id": "Modulasi orde tinggi seperti 256-QAM." },
  { "en": "Saat sinyal lemah, modulasi apa yang dipakai?", "id": "Modulasi kuat seperti QPSK atau BPSK." },
  { "en": "Apa itu 'coding adaptif'?", "id": "Mengubah laju kode FEC sesuai kondisi." },
  { "en": "Apa itu 'AMC (Adaptive Modulation and Coding)'?", "id": "Menggabungkan modulasi dan coding adaptif." },
  { "en": "Apa itu 'ARQ (Automatic Repeat Request)'?", "id": "Meminta pengiriman ulang jika data rusak." },
  { "en": "Apa itu 'Hybrid ARQ'?", "id": "Menggabungkan FEC dengan ARQ." },
  { "en": "Apa itu 'enkapsulasi' data?", "id": "Membungkus data dengan header di setiap lapisan." },
  { "en": "Apa itu 'payload'?", "id": "Data inti dalam sebuah paket." },
  { "en": "Apa itu 'header'?", "id": "Informasi kontrol di awal paket." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi waktu kedatangan paket." },
  { "en": "Apa itu 'Quality of Service' (QoS)?", "id": "Kemampuan jaringan memprioritaskan lalu lintas data." },
  { "en": "Mengapa QoS penting untuk VoIP?", "id": "Untuk memastikan percakapan suara lancar." },
  { "en": "Apa itu 'VoIP'?", "id": "Voice over IP." },
  { "en": "Apa itu 'kodek' audio?", "id": "Mengkompresi dan dekompresi data audio." },
  { "en": "Apa itu 'kodek' video?", "id": "Mengkompresi dan dekompresi data video." },
  { "en": "Apa itu 'streaming'?", "id": "Mengirim media secara kontinu." },
  { "en": "Apa itu 'buffering'?", "id": "Menyimpan sebagian data sebelum diputar." },
  { "en": "Apa itu 'komunikasi optik ruang bebas' (FSO)?", "id": "Komunikasi nirkabel menggunakan cahaya (laser)." },
  { "en": "Apa itu 'Li-Fi'?", "id": "Light Fidelity, menggunakan lampu LED untuk data." },
  { "en": "Apa itu 'satelit navigasi'?", "id": "Contohnya adalah GPS, GLONASS, Galileo." },
  { "en": "Apa itu 'transceiver'?", "id": "Perangkat yang berisi pemancar dan penerima." },
  { "en": "Apa itu 'channel sounding'?", "id": "Proses mengukur karakteristik kanal." },
  { "en": "Apa itu 'channel state information' (CSI)?", "id": "Informasi tentang kondisi kanal saat ini." },
  { "en": "Apa itu 'equalization'?", "id": "Proses untuk melawan distorsi kanal." },
  { "en": "Apa itu 'decision feedback equalizer' (DFE)?", "id": "Jenis equalizer non-linier." },
  { "en": "Apa itu 'training sequence'?", "id": "Sinyal yang diketahui untuk melatih equalizer." },
  { "en": "Apa itu 'phase noise'?", "id": "Fluktuasi fasa acak pada osilator." },
  { "en": "Apa itu 'gain-bandwidth product'?", "id": "Karakteristik dari sebuah penguat." },
  { "en": "Apa itu 'sampling' sinyal?", "id": "Mengubah sinyal kontinu menjadi diskrit." },
  { "en": "Apa itu 'aliasing'?", "id": "Distorsi akibat laju sampling terlalu rendah." },
  { "en": "Apa itu 'filter anti-aliasing'?", "id": "Filter low-pass sebelum proses sampling." },
  { "en": "Apa itu 'kuantisasi'?", "id": "Mengubah sampel menjadi level diskrit." },
  { "en": "Apa itu 'dither'?", "id": "Menambahkan noise untuk mengurangi distorsi kuantisasi." },
  { "en": "Apa itu 'noise shaping'?", "id": "Memindahkan noise kuantisasi ke frekuensi lain." },
  { "en": "Apa itu 'delta modulation'?", "id": "Teknik sederhana konversi analog ke digital." },
  { "en": "Apa itu 'modulasi sigma-delta'?", "id": "Teknik oversampling untuk ADC/DAC presisi tinggi." },
  { "en": "Apa itu 'oversampling'?", "id": "Sampling pada laju jauh di atas Nyquist." },
  { "en": "Apa itu 'downsampling' atau 'decimation'?", "id": "Mengurangi laju sampling sinyal digital." },
  { "en": "Apa itu 'upsampling' atau 'interpolation'?", "id": "Meningkatkan laju sampling sinyal digital." },
  { "en": "Apa itu 'base station'?", "id": "Nama lain untuk BTS di sistem seluler." },
  { "en": "Apa itu 'mobile station'?", "id": "Perangkat pengguna seperti ponsel." },
  { "en": "Apa itu 'backhaul'?", "id": "Koneksi antara BTS dengan jaringan inti." },
  { "en": "Apa itu 'fronthaul'?", "id": "Koneksi di dalam BTS terdistribusi." },
  { "en": "Apa itu 'frekuensi tengah' (center frequency)?", "id": "Frekuensi pusat dari sebuah sinyal atau filter." },
  { "en": "Apa itu 'sinyal pita dasar' (baseband)?", "id": "Sinyal informasi asli sebelum modulasi." },
  { "en": "Apa itu 'sinyal pita lewat' (passband)?", "id": "Sinyal yang telah dimodulasi ke frekuensi tinggi." },
  { "en": "Apa itu 'kanal pita suara' (voiceband)?", "id": "Rentang frekuensi untuk sinyal suara manusia." },
  { "en": "Berapa bandwidth kanal pita suara?", "id": "Sekitar 4 kHz." },
  { "en": "Apa itu 'modulasi'?", "id": "Menumpangkan informasi pada sinyal pembawa." },
  { "en": "Apa itu 'demodulasi'?", "id": "Memisahkan informasi dari sinyal pembawa." },
  { "en": "Apa itu 'carrier wave'?", "id": "Gelombang pembawa berfrekuensi tinggi." },
  { "en": "Mengapa carrier harus berfrekuensi tinggi?", "id": "Agar ukuran antena efisien dan praktis." },
  { "en": "Apa itu 'modulasi amplitudo' (AM)?", "id": "Amplitudo carrier diubah sesuai sinyal informasi." },
  { "en": "Apa itu 'indeks modulasi' AM?", "id": "Ukuran seberapa dalam carrier termodulasi." },
  { "en": "Apa itu 'overmodulation'?", "id": "Indeks modulasi AM lebih dari 100%." },
  { "en": "Apa itu 'pita sisi' (sidebands)?", "id": "Komponen frekuensi baru hasil modulasi." },
  { "en": "Apa itu 'pita sisi atas' (USB)?", "id": "Frekuensi di atas frekuensi carrier." },
  { "en": "Apa itu 'pita sisi bawah' (LSB)?", "id": "Frekuensi di bawah frekuensi carrier." },
  { "en": "Berapa bandwidth sinyal AM?", "id": "Dua kali frekuensi informasi maksimum." },
  { "en": "Apa itu 'SSB (Single Sideband)'?", "id": "Hanya satu pita sisi yang ditransmisikan." },
  { "en": "Apa itu 'DSB-SC'?", "id": "Double Sideband Suppressed Carrier." },
  { "en": "Apa itu 'detektor selubung'?", "id": "Demodulator sederhana untuk sinyal AM." },
  { "en": "Apa itu 'modulasi frekuensi' (FM)?", "id": "Frekuensi carrier diubah sesuai sinyal informasi." },
  { "en": "Apa keuntungan FM dibanding AM?", "id": "Lebih tahan terhadap gangguan derau." },
  { "en": "Apa itu 'deviasi frekuensi'?", "id": "Pergeseran frekuensi maksimum dari pusat." },
  { "en": "Apa itu 'Aturan Carson'?", "id": "Estimasi bandwidth untuk sinyal FM." },
  { "en": "Apa itu 'modulasi fasa' (PM)?", "id": "Fasa carrier diubah sesuai sinyal informasi." },
  { "en": "Apa itu 'modulasi digital'?", "id": "Modulasi untuk sinyal digital (bit)." },
  { "en": "Apa itu 'ASK (Amplitude Shift Keying)'?", "id": "Bit diwakili oleh amplitudo berbeda." },
  { "en": "Apa itu 'FSK (Frequency Shift Keying)'?", "id": "Bit diwakili oleh frekuensi berbeda." },
  { "en": "Apa itu 'PSK (Phase Shift Keying)'?", "id": "Bit diwakili oleh fasa berbeda." },
  { "en": "Apa itu 'BPSK'?", "id": "Binary PSK, satu bit per simbol." },
  { "en": "Apa itu 'QPSK'?", "id": "Quadrature PSK, dua bit per simbol." },
  { "en": "Apa itu 'QAM'?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Berapa bit per simbol pada 64-QAM?", "id": "Enam bit per simbol." },
  { "en": "Apa itu 'diagram konstelasi'?", "id": "Peta visual dari simbol-simbol modulasi." },
  { "en": "Apa itu 'laju data' (data rate)?", "id": "Jumlah bit per detik." },
  { "en": "Apa itu 'laju simbol' (baud rate)?", "id": "Jumlah simbol per detik." },
  { "en": "Apa itu 'sampling'?", "id": "Mengubah sinyal analog menjadi diskrit." },
  { "en": "Apa itu 'Teorema Nyquist'?", "id": "Laju sampling minimal dua kali bandwidth." },
  { "en": "Apa itu 'aliasing'?", "id": "Distorsi akibat laju sampling terlalu rendah." },
  { "en": "Apa itu 'kuantisasi'?", "id": "Proses memetakan sampel ke level diskrit." },
  { "en": "Apa itu 'derau kuantisasi'?", "id": "Error yang timbul dari proses kuantisasi." },
  { "en": "Apa itu 'PCM'?", "id": "Pulse Code Modulation." },
  { "en": "Apa itu 'multiplexing'?", "id": "Menggabungkan banyak sinyal dalam satu kanal." },
  { "en": "Apa itu 'FDM'?", "id": "Frequency Division Multiplexing." },
  { "en": "Apa itu 'TDM'?", "id": "Time Division Multiplexing." },
  { "en": "Apa itu 'multiple access'?", "id": "Teknik berbagi kanal oleh banyak pengguna." },
  { "en": "Apa itu 'FDMA'?", "id": "Frequency Division Multiple Access." },
  { "en": "Apa itu 'TDMA'?", "id": "Time Division Multiple Access." },
  { "en": "Apa itu 'CDMA'?", "id": "Code Division Multiple Access." },
  { "en": "Apa itu 'propagasi'?", "id": "Cara gelombang radio merambat." },
  { "en": "Apa itu 'propagasi garis pandang' (LoS)?", "id": "Jalur lurus antara pemancar dan penerima." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Apa itu 'redaman' (attenuation)?", "id": "Pelemahan sinyal seiring jarak." },
  { "en": "Apa itu 'sistem seluler'?", "id": "Jaringan nirkabel yang terbagi dalam sel." },
  { "en": "Apa itu 'handover'?", "id": "Perpindahan koneksi antar sel saat bergerak." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Teknologi jaringan nirkabel lokal (WLAN)." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Teknologi nirkabel untuk jarak pendek." },
  { "en": "Apa itu 'serat optik'?", "id": "Transmisi data menggunakan sinyal cahaya." },
  { "en": "Apa itu 'WDM'?", "id": "Wavelength Division Multiplexing." },
  { "en": "Apa itu 'noise'?", "id": "Sinyal acak yang tidak diinginkan." },
  { "en": "Apa itu 'SNR'?", "id": "Signal-to-Noise Ratio." },
  { "en": "Apa itu 'Bit Error Rate' (BER)?", "id": "Persentase bit yang diterima salah." },
  { "en": "Apa itu 'Forward Error Correction' (FEC)?", "id": "Menambahkan bit redundan untuk koreksi eror." },
  { "en": "Apa itu 'protokol'?", "id": "Sekumpulan aturan dalam komunikasi data." },
  { "en": "Apa itu 'Model OSI'?", "id": "Model referensi tujuh lapisan untuk jaringan." },
  { "en": "Apa itu 'Alamat IP'?", "id": "Alamat unik perangkat di jaringan." },
  { "en": "Apa itu 'Alamat MAC'?", "id": "Alamat fisik unik dari kartu jaringan." },
  { "en": "Apa itu 'OFDM'?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Apa itu 'MIMO'?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang EM." },
  { "en": "Apa itu 'gain antena'?", "id": "Kemampuan antena memfokuskan pancaran sinyal." },
  { "en": "Apa itu 'beamwidth'?", "id": "Lebar sudut dari pancaran utama antena." },
  { "en": "Apa itu 'latensi'?", "id": "Waktu tunda dalam transmisi data." },
  { "en": "Apa itu 'throughput'?", "id": "Laju data efektif yang berhasil diterima." },
  { "en": "Apa itu 'dupleks'?", "id": "Kemampuan komunikasi dua arah." },
  { "en": "Apa itu 'FDD'?", "id": "Frequency Division Duplex." },
  { "en": "Apa itu 'TDD'?", "id": "Time Division Duplex." },
  { "en": "Apa itu 'interferensi'?", "id": "Gangguan dari sinyal lain yang tidak diinginkan." },
  { "en": "Apa itu 'diversitas'?", "id": "Teknik untuk melawan efek fading." },
  { "en": "Apa itu 'equalizer'?", "id": "Sirkuit untuk mengkompensasi distorsi kanal." },
  { "en": "Apa itu 'diagram mata'?", "id": "Alat visualisasi kualitas sinyal digital." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi waktu sesaat pada sinyal digital." },
  { "en": "Apa itu 'modem'?", "id": "Perangkat Modulator-Demodulator." },
  { "en": "Apa itu 'router'?", "id": "Perangkat yang menghubungkan jaringan berbeda." },
  { "en": "Apa itu 'switch'?", "id": "Menghubungkan perangkat dalam satu LAN." },
  { "en": "Apa itu 'LAN'?", "id": "Local Area Network." },
  { "en": "Apa itu 'WAN'?", "id": "Wide Area Network." },
  { "en": "Apa itu 'VPN'?", "id": "Virtual Private Network." },
  { "en": "Apa itu 'firewall'?", "id": "Sistem keamanan untuk menyaring lalu lintas jaringan." },
  { "en": "Apa itu 'TCP'?", "id": "Transmission Control Protocol." },
  { "en": "Apa itu 'UDP'?", "id": "User Datagram Protocol." },
  { "en": "Apa itu 'port' jaringan?", "id": "Nomor identifikasi untuk sebuah aplikasi." },
  { "en": "Apa itu 'DNS'?", "id": "Domain Name System." },
  { "en": "Apa itu 'DHCP'?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Apa itu 'NAT'?", "id": "Network Address Translation." },
  { "en": "Apa itu 'VoIP'?", "id": "Voice over Internet Protocol." },
  { "en": "Apa itu 'streaming'?", "id": "Mengirim media secara kontinu." },
  { "en": "Apa itu 'codec'?", "id": "Perangkat lunak untuk kompresi/dekompresi data." },
  { "en": "Apa itu 'kompresi lossless'?", "id": "Kompresi tanpa kehilangan data." },
  { "en": "Apa itu 'kompresi lossy'?", "id": "Kompresi dengan menghilangkan sebagian data." },
  { "en": "Apa itu 'penerima superheterodyne'?", "id": "Arsitektur penerima radio paling umum." },
  { "en": "Apa itu 'frekuensi antara' (IF)?", "id": "Frekuensi tetap hasil proses pencampuran." },
  { "en": "Apa itu 'pencocokan impedansi'?", "id": "Menyesuaikan impedansi untuk transfer daya maksimal." },
  { "en": "Mengapa pencocokan impedansi penting?", "id": "Mengurangi pantulan daya, meningkatkan efisiensi." },
  { "en": "Apa itu 'Diagram Smith'?", "id": "Alat grafis untuk analisis impedansi." },
  { "en": "Apa itu 'VSWR'?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Nilai VSWR 1:1 artinya apa?", "id": "Pencocokan sempurna, tidak ada pantulan." },
  { "en": "Apa itu 'penerima homodyne'?", "id": "Langsung mengubah RF ke sinyal baseband." },
  { "en": "Apa itu 'penerima heterodyne'?", "id": "Menggunakan frekuensi antara (IF) untuk pemrosesan." },
  { "en": "Apa itu 'osilator kristal'?", "id": "Osilator sangat stabil menggunakan kristal kuarsa." },
  { "en": "Apa itu 'synthesizer frekuensi'?", "id": "Rangkaian untuk menghasilkan banyak frekuensi stabil." },
  { "en": "Apa itu 'linearitas' penguat?", "id": "Kemampuan menguatkan sinyal tanpa mengubah bentuknya." },
  { "en": "Apa itu 'titik kompresi 1-dB'?", "id": "Ukuran batas linearitas dari sebuah penguat." },
  { "en": "Apa itu 'distorsi intermodulasi' (IMD)?", "id": "Sinyal palsu akibat ketidaklinearan." },
  { "en": "Apa itu 'filter Butterworth'?", "id": "Filter dengan respons passband sangat datar." },
  { "en": "Apa itu 'filter Chebyshev'?", "id": "Filter dengan roll-off curam tapi ada riak." },
  { "en": "Apa itu 'DSP'?", "id": "Digital Signal Processing." },
  { "en": "Apa itu 'transformasi Fourier Cepat' (FFT)?", "id": "Algoritma efisien untuk analisis spektrum." },
  { "en": "Apa itu 'filter digital FIR'?", "id": "Finite Impulse Response." },
  { "en": "Apa itu 'filter digital IIR'?", "id": "Infinite Impulse Response." },
  { "en": "Apa itu 'radio terdefinisi perangkat lunak' (SDR)?", "id": "Fungsi radio ditentukan oleh perangkat lunak." },
  { "en": "Apa itu 'radio kognitif'?", "id": "Radio cerdas yang bisa beradaptasi dengan lingkungan." },
  { "en": "Apa itu 'dupleks FDD'?", "id": "Frekuensi berbeda untuk kirim dan terima." },
  { "en": "Apa itu 'dupleks TDD'?", "id": "Slot waktu berbeda untuk kirim dan terima." },
  { "en": "Apa itu 'Internet of Things' (IoT)?", "id": "Jaringan perangkat fisik yang saling terhubung." },
  { "en": "Apa itu 'LoRaWAN'?", "id": "Protokol nirkabel daya rendah jarak jauh." },
  { "en": "Apa itu 'redaman hujan'?", "id": "Pelemahan sinyal microwave akibat hujan." },
  { "en": "Apa itu 'antena MIMO'?", "id": "Sistem dengan banyak antena untuk kecepatan tinggi." },
  { "en": "Apa itu 'beamforming'?", "id": "Mengarahkan energi antena ke pengguna spesifik." },
  { "en": "Apa itu 'sel kecil' (small cell)?", "id": "BTS daya rendah untuk meningkatkan kapasitas." },
  { "en": "Apa itu 'agregasi carrier'?", "id": "Menggabungkan beberapa pita frekuensi." },
  { "en": "Apa itu 'pita frekuensi tanpa lisensi'?", "id": "Pita yang bebas digunakan (Wi-Fi, Bluetooth)." },
  { "en": "Apa itu 'EIRP'?", "id": "Effective Isotropic Radiated Power." },
  { "en": "Apa itu 'link budget'?", "id": "Perhitungan semua gain dan loss dalam sistem." },
  { "en": "Apa itu 'fade margin'?", "id": "Daya cadangan untuk mengatasi fading." },
  { "en": "Apa itu 'orthogonalitas'?", "id": "Sifat sinyal yang tidak saling mengganggu." },
  { "en": "Apa itu 'modulasi adaptif'?", "id": "Mengubah modulasi sesuai kondisi kanal." },
  { "en": "Apa itu 'coding adaptif'?", "id": "Mengubah laju kode FEC sesuai kondisi." },
  { "en": "Apa itu 'AMC'?", "id": "Adaptive Modulation and Coding." },
  { "en": "Apa itu 'ARQ'?", "id": "Automatic Repeat Request." },
  { "en": "Apa itu 'Hybrid ARQ'?", "id": "Menggabungkan FEC dan ARQ." },
  { "en": "Apa itu 'enkapsulasi'?", "id": "Membungkus data dengan header." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi waktu kedatangan paket." },
  { "en": "Apa itu 'Quality of Service' (QoS)?", "id": "Kemampuan jaringan memprioritaskan lalu lintas data." },
  { "en": "Apa itu 'VoIP'?", "id": "Voice over Internet Protocol." },
  { "en": "Apa itu 'kodek'?", "id": "Perangkat lunak untuk kompresi/dekompresi." },
  { "en": "Apa itu 'streaming'?", "id": "Mengirim dan memutar media secara kontinu." },
  { "en": "Apa itu 'buffering'?", "id": "Menyimpan data sementara sebelum diputar." },
  { "en": "Apa itu 'komunikasi optik ruang bebas' (FSO)?", "id": "Komunikasi nirkabel menggunakan laser." },
  { "en": "Apa itu 'Li-Fi'?", "id": "Komunikasi data menggunakan lampu LED." },
  { "en": "Apa itu 'satelit navigasi'?", "id": "Contohnya: GPS, GLONASS, Galileo." },
  { "en": "Apa itu 'channel sounding'?", "id": "Proses untuk mengukur karakteristik kanal." },
  { "en": "Apa itu 'CSI'?", "id": "Channel State Information." },
  { "en": "Apa itu 'equalizer'?", "id": "Filter untuk memperbaiki distorsi kanal." },
  { "en": "Apa itu 'training sequence'?", "id": "Sinyal yang diketahui untuk melatih equalizer." },
  { "en": "Apa itu 'derau fasa' (phase noise)?", "id": "Fluktuasi fasa acak pada osilator." },
  { "en": "Apa itu 'filter anti-aliasing'?", "id": "Filter low-pass sebelum proses sampling." },
  { "en": "Apa itu 'dither'?", "id": "Menambahkan noise untuk memperbaiki kuantisasi." },
  { "en": "Apa itu 'noise shaping'?", "id": "Memindahkan derau kuantisasi ke frekuensi lain." },
  { "en": "Apa itu 'modulasi delta-sigma'?", "id": "Teknik oversampling untuk ADC/DAC presisi tinggi." },
  { "en": "Apa itu 'oversampling'?", "id": "Sampling pada laju jauh di atas Nyquist." },
  { "en": "Apa itu 'desimasi' (decimation)?", "id": "Mengurangi laju sampling sinyal digital." },
  { "en": "Apa itu 'interpolasi'?", "id": "Meningkatkan laju sampling sinyal digital." },
  { "en": "Apa itu 'backhaul'?", "id": "Koneksi antara BTS dengan jaringan inti." },
  { "en": "Apa itu 'fronthaul'?", "id": "Koneksi dalam BTS terdistribusi." },
  { "en": "Apa itu 'carrier sense' dalam CSMA/CA?", "id": "Mendengarkan kanal sebelum transmisi." },
  { "en": "Apa itu 'collision avoidance' dalam CSMA/CA?", "id": "Mekanisme untuk menghindari tabrakan data." },
  { "en": "Apa itu 'RTS/CTS'?", "id": "Request to Send/Clear to Send." },
  { "en": "Apa itu 'slot waktu'?", "id": "Unit waktu dasar dalam sistem TDM." },
  { "en": "Apa itu 'frame'?", "id": "Sekelompok slot waktu dalam sistem TDM." },
  { "en": "Apa itu 'spread factor' di LoRa?", "id": "Menentukan laju data dan jangkauan." },
  { "en": "Spread factor tinggi artinya?", "id": "Jangkauan jauh, laju data rendah." },
  { "en": "Spread factor rendah artinya?", "id": "Jangkauan pendek, laju data tinggi." },
  { "en": "Apa itu 'time on air'?", "id": "Durasi sebuah paket berada di udara." },
  { "en": "Apa itu 'duty cycle' regulasi?", "id": "Batas persentase waktu transmisi." },
  { "en": "Apa itu 'amplitudo'?", "id": "Kekuatan atau level dari sebuah sinyal." },
  { "en": "Apa itu 'daya sinyal'?", "id": "Energi sinyal per satuan waktu." },
  { "en": "Satuan daya sinyal?", "id": "Watt atau dBm." },
  { "en": "Apa itu 'dBm'?", "id": "Daya dalam desibel relatif terhadap 1 mW." },
  { "en": "Apa itu 'dBW'?", "id": "Daya dalam desibel relatif terhadap 1 W." },
  { "en": "0 dBm sama dengan berapa Watt?", "id": "Sama dengan 1 miliWatt." },
  { "en": "30 dBm sama dengan berapa Watt?", "id": "Sama dengan 1 Watt." },
  { "en": "Apa itu 'sensitivitas penerima'?", "id": "Level sinyal minimum yang bisa dideteksi." },
  { "en": "Apa itu 'rentang dinamis' (dynamic range)?", "id": "Rasio antara sinyal terkuat dan terlemah." },
  { "en": "Apa itu 'kanal resiprokal'?", "id": "Karakteristik uplink dan downlink sama." },
  { "en": "Apa itu 'deep space network'?", "id": "Jaringan komunikasi untuk wahana antariksa." },
  { "en": "Apa itu 'modulasi trellis'?", "id": "Menggabungkan modulasi dengan pengkodean." },
  { "en": "Apa itu 'packet radio'?", "id": "Komunikasi data digital melalui radio amatir." },
  { "en": "Apa itu 'APRS'?", "id": "Automatic Packet Reporting System." },
  { "en": "Apa itu 'trunked radio system'?", "id": "Sistem radio yang berbagi kanal secara otomatis." },
  { "en": "Apa itu 'penerima kristal'?", "id": "Penerima radio pasif paling sederhana." },
  { "en": "Apa itu 'detektor koheren'?", "id": "Demodulator yang menggunakan sinyal referensi fasa." },
  { "en": "Apa itu 'carrier recovery'?", "id": "Proses mengekstrak kembali sinyal pembawa." },
  { "en": "Apa itu 'timing recovery'?", "id": "Proses mengekstrak kembali sinyal clock." },
  { "en": "Apa itu 'PSK diferensial' (DPSK)?", "id": "Data dikodekan dalam perubahan fasa." },
  { "en": "Apa itu 'kode blok'?", "id": "Jenis kode koreksi error (misal, Hamming)." },
  { "en": "Apa itu 'kode siklik'?", "id": "Jenis kode blok dengan sifat aljabar." },
  { "en": "Apa itu 'kode Reed-Solomon'?", "id": "Kode koreksi error yang sangat kuat." },
  { "en": "Di mana kode Reed-Solomon digunakan?", "id": "Pada CD, DVD, dan QR Code." },
  { "en": "Apa itu 'turbo equalizer'?", "id": "Menggabungkan ekualisasi dan dekode secara iteratif." },
  { "en": "Apa itu 'modulasi'?", "id": "Menumpangkan informasi pada sinyal pembawa." },
  { "en": "Mengapa modulasi dibutuhkan?", "id": "Untuk transmisi efisien melalui udara." },
  { "en": "Apa itu 'sinyal pembawa' (carrier)?", "id": "Sinyal frekuensi tinggi yang membawa informasi." },
  { "en": "Apa itu 'sinyal informasi' (baseband)?", "id": "Sinyal asli (suara, data) yang akan dikirim." },
  { "en": "Apa itu 'demodulasi'?", "id": "Memisahkan kembali informasi dari sinyal pembawa." },
  { "en": "Apa itu 'AM (Amplitude Modulation)'?", "id": "Amplitudo carrier diubah sesuai informasi." },
  { "en": "Apa itu 'FM (Frequency Modulation)'?", "id": "Frekuensi carrier diubah sesuai informasi." },
  { "en": "Mana yang lebih tahan noise, AM atau FM?", "id": "FM jauh lebih tahan terhadap noise." },
  { "en": "Apa itu 'pita sisi' (sidebands)?", "id": "Frekuensi baru yang tercipta saat modulasi." },
  { "en": "Apa itu 'SSB (Single Sideband)'?", "id": "Transmisi AM yang sangat efisien bandwidth." },
  { "en": "Apa itu 'modulasi digital'?", "id": "Modulasi yang sinyal informasinya berupa bit." },
  { "en": "Apa itu 'ASK (Amplitude Shift Keying)'?", "id": "Bit direpresentasikan oleh level amplitudo." },
  { "en": "Apa itu 'FSK (Frequency Shift Keying)'?", "id": "Bit direpresentasikan oleh frekuensi." },
  { "en": "Apa itu 'PSK (Phase Shift Keying)'?", "id": "Bit direpresentasikan oleh fasa." },
  { "en": "Apa itu 'QAM (Quadrature Amplitude Modulation)'?", "id": "Menggabungkan ASK dan PSK untuk kecepatan tinggi." },
  { "en": "Apa itu 'diagram konstelasi'?", "id": "Peta visual dari simbol-simbol modulasi digital." },
  { "en": "Apa itu 'sampling'?", "id": "Mengubah sinyal analog menjadi sampel diskrit." },
  { "en": "Apa itu 'Teorema Nyquist'?", "id": "Laju sampling minimal dua kali bandwidth sinyal." },
  { "en": "Apa itu 'aliasing'?", "id": "Distorsi akibat laju sampling terlalu rendah." },
  { "en": "Apa itu 'kuantisasi'?", "id": "Membulatkan nilai sampel ke level-level tertentu." },
  { "en": "Apa itu 'multiplexing'?", "id": "Mengirim banyak sinyal melalui satu kanal." },
  { "en": "Apa itu 'FDM'?", "id": "Frequency Division Multiplexing." },
  { "en": "Apa itu 'TDM'?", "id": "Time Division Multiplexing." },
  { "en": "Apa itu 'multiple access'?", "id": "Berbagi satu kanal oleh banyak pengguna." },
  { "en": "Apa itu 'FDMA'?", "id": "Frequency Division Multiple Access." },
  { "en": "Apa itu 'TDMA'?", "id": "Time Division Multiple Access." },
  { "en": "Apa itu 'CDMA'?", "id": "Code Division Multiple Access." },
  { "en": "Apa itu 'propagasi' gelombang?", "id": "Cara gelombang radio merambat di ruang." },
  { "en": "Apa itu 'propagasi garis pandang' (LoS)?", "id": "Jalur lurus antara pemancar dan penerima." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Apa itu 'redaman' (attenuation)?", "id": "Pelemahan sinyal seiring bertambahnya jarak." },
  { "en": "Apa itu 'sistem seluler'?", "id": "Jaringan nirkabel yang areanya terbagi dalam sel." },
  { "en": "Apa itu 'handover'?", "id": "Perpindahan koneksi otomatis antar sel." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Teknologi jaringan nirkabel lokal (WLAN)." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Teknologi nirkabel untuk koneksi jarak pendek." },
  { "en": "Apa itu 'serat optik'?", "id": "Transmisi data berkecepatan tinggi menggunakan cahaya." },
  { "en": "Apa itu 'noise'?", "id": "Sinyal acak yang mengganggu sinyal utama." },
  { "en": "Apa itu 'SNR (Signal-to-Noise Ratio)'?", "id": "Rasio antara kekuatan sinyal dan noise." },
  { "en": "Apa itu 'BER (Bit Error Rate)'?", "id": "Persentase bit yang diterima salah." },
  { "en": "Apa itu 'Forward Error Correction' (FEC)?", "id": "Menambahkan bit redundan untuk memperbaiki eror." },
  { "en": "Apa itu 'protokol'?", "id": "Sekumpulan aturan yang mengatur komunikasi." },
  { "en": "Apa itu 'Model OSI'?", "id": "Model referensi tujuh lapisan untuk jaringan." },
  { "en": "Apa itu 'Alamat IP'?", "id": "Alamat unik untuk setiap perangkat di internet." },
  { "en": "Apa itu 'Alamat MAC'?", "id": "Alamat fisik unik dari kartu jaringan." },
  { "en": "Apa itu 'OFDM'?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Apa itu 'MIMO'?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang radio." },
  { "en": "Apa itu 'gain antena'?", "id": "Kemampuan antena untuk memfokuskan pancaran." },
  { "en": "Apa itu 'polarisasi'?", "id": "Orientasi getaran medan listrik dari gelombang." },
  { "en": "Apa itu 'latensi'?", "id": "Waktu tunda dalam pengiriman data." },
  { "en": "Apa itu 'throughput'?", "id": "Laju transfer data bersih yang tercapai." },
  { "en": "Apa itu 'FDD (Frequency Division Duplex)'?", "id": "Frekuensi terpisah untuk kirim dan terima." },
  { "en": "Apa itu 'TDD (Time Division Duplex)'?", "id": "Waktu terpisah untuk kirim dan terima." },
  { "en": "Apa itu 'interferensi'?", "id": "Gangguan yang disebabkan oleh sinyal lain." },
  { "en": "Apa itu 'diversitas'?", "id": "Teknik untuk mengurangi efek fading." },
  { "en": "Apa itu 'equalizer'?", "id": "Sirkuit untuk memperbaiki distorsi sinyal." },
  { "en": "Apa itu 'diagram mata'?", "id": "Visualisasi kualitas sinyal digital." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi waktu sesaat pada sinyal." },
  { "en": "Apa itu 'modem'?", "id": "Perangkat untuk Modulasi-Demodulasi." },
  { "en": "Apa itu 'router'?", "id": "Perangkat yang menghubungkan beberapa jaringan." },
  { "en": "Apa itu 'switch'?", "id": "Menghubungkan perangkat dalam satu jaringan lokal." },
  { "en": "Apa itu 'LAN'?", "id": "Local Area Network." },
  { "en": "Apa itu 'WAN'?", "id": "Wide Area Network." },
  { "en": "Apa itu 'VPN'?", "id": "Virtual Private Network." },
  { "en": "Apa itu 'firewall'?", "id": "Sistem keamanan untuk menyaring lalu lintas." },
  { "en": "Apa itu 'TCP'?", "id": "Transmission Control Protocol (andal)." },
  { "en": "Apa itu 'UDP'?", "id": "User Datagram Protocol (cepat)." },
  { "en": "Apa itu 'port' jaringan?", "id": "Nomor identifikasi untuk sebuah aplikasi." },
  { "en": "Apa itu 'DNS'?", "id": "Domain Name System." },
  { "en": "Apa itu 'DHCP'?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Apa itu 'NAT'?", "id": "Network Address Translation." },
  { "en": "Apa itu 'VoIP'?", "id": "Voice over Internet Protocol." },
  { "en": "Apa itu 'streaming'?", "id": "Mengirim media secara kontinu dan langsung." },
  { "en": "Apa itu 'kodek'?", "id": "Perangkat lunak untuk kompresi dan dekompresi." },
  { "en": "Apa itu 'kompresi lossless'?", "id": "Kompresi data tanpa kehilangan informasi." },
  { "en": "Apa itu 'kompresi lossy'?", "id": "Kompresi dengan menghilangkan sebagian informasi." },
  { "en": "Apa itu 'penerima superheterodyne'?", "id": "Arsitektur penerima radio yang paling umum." },
  { "en": "Apa itu 'frekuensi antara' (IF)?", "id": "Frekuensi tetap hasil dari proses pencampuran." },
  { "en": "Apa itu 'bandwidth efisiensi'?", "id": "Rasio laju bit terhadap bandwidth." },
  { "en": "Apa itu 'spektrum tersebar'?", "id": "Menyebarkan sinyal ke bandwidth yang lebar." },
  { "en": "Apa itu 'DSSS'?", "id": "Direct-Sequence Spread Spectrum." },
  { "en": "Apa itu 'FHSS'?", "id": "Frequency-Hopping Spread Spectrum." },
  { "en": "Apa itu 'kanal AWGN'?", "id": "Model kanal dengan noise putih Gaussian." },
  { "en": "Apa itu 'fading Rayleigh'?", "id": "Model fading tanpa adanya jalur LoS." },
  { "en": "Apa itu 'fading Rician'?", "id": "Model fading dengan adanya jalur LoS." },
  { "en": "Apa itu 'link budget'?", "id": "Perhitungan semua gain dan loss." },
  { "en": "Apa itu 'EIRP'?", "id": "Effective Isotropic Radiated Power." },
  { "en": "Apa itu 'noise figure'?", "id": "Ukuran noise yang ditambahkan oleh perangkat." },
  { "en": "Apa itu 'suhu noise'?", "id": "Representasi daya noise sebagai suhu." },
  { "en": "Apa itu 'LNA'?", "id": "Low-Noise Amplifier." },
  { "en": "Apa itu 'AGC'?", "id": "Automatic Gain Control." },
  { "en": "Apa itu 'Q factor'?", "id": "Faktor kualitas, ukuran selektivitas filter." },
  { "en": "Apa itu 'modulasi adaptif'?", "id": "Menyesuaikan modulasi dengan kondisi kanal." },
  { "en": "Apa itu 'beamforming'?", "id": "Mengarahkan pancaran antena secara elektronik." },
  { "en": "Apa itu 'sel kecil' (small cell)?", "id": "BTS daya rendah untuk area padat." },
  { "en": "Apa itu 'agregasi carrier'?", "id": "Menggabungkan beberapa kanal frekuensi." },
  { "en": "Apa itu 'LoRa'?", "id": "Teknologi nirkabel jarak jauh daya rendah." },
  { "en": "Apa itu 'backhaul'?", "id": "Koneksi dari BTS ke jaringan inti." },
  { "en": "Apa itu 'QoS'?", "id": "Quality of Service." }






        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
