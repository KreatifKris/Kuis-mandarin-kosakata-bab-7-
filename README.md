<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Interaktif Mandarin - Bab 7</title>
    <style>
        :root {
            --primary: #4a90e2;
            --success: #2ecc71;
            --danger: #e74c3c;
            --background: #f5f7fa;
            --card-bg: #ffffff;
            --text: #2c3e50;
            --border: #e2e8f0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--background);
            color: var(--text);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .quiz-container {
            background-color: var(--card-bg);
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            width: 100%;
            max-width: 600px;
            padding: 30px;
            transition: all 0.3s ease;
        }

        .header {
            margin-bottom: 24px;
        }

        .progress-bar-container {
            background-color: var(--border);
            height: 8px;
            border-radius: 4px;
            margin-bottom: 15px;
            overflow: hidden;
        }

        .progress-bar {
            background-color: var(--primary);
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }

        .quiz-info {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            color: #7f8c8d;
            font-weight: 600;
        }

        .question {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 24px;
            line-height: 1.4;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 24px;
        }

        .option-btn {
            background-color: var(--card-bg);
            border: 2px solid var(--border);
            border-radius: 12px;
            padding: 16px;
            font-size: 16px;
            text-align: left;
            cursor: pointer;
            transition: all 0.2s ease;
            font-weight: 500;
            display: flex;
            align-items: center;
        }

        .option-btn:hover:not(:disabled) {
            border-color: var(--primary);
            background-color: rgba(74, 144, 226, 0.05);
        }

        .option-btn:disabled {
            cursor: not-allowed;
        }

        .option-btn.correct {
            border-color: var(--success);
            background-color: rgba(46, 204, 113, 0.1);
            color: #27ae60;
            font-weight: 700;
        }

        .option-btn.wrong {
            border-color: var(--danger);
            background-color: rgba(231, 76, 60, 0.1);
            color: #c0392b;
        }

        .feedback {
            background-color: #f8f9fa;
            border-left: 4px solid var(--primary);
            padding: 15px;
            border-radius: 0 8px 8px 0;
            margin-bottom: 24px;
            display: none;
        }

        .feedback.show {
            display: block;
        }

        .feedback-title {
            font-weight: 700;
            margin-bottom: 4px;
        }

        .feedback.correct-style {
            border-left-color: var(--success);
            background-color: rgba(46, 204, 113, 0.05);
        }

        .feedback.wrong-style {
            border-left-color: var(--danger);
            background-color: rgba(231, 76, 60, 0.05);
        }

        .action-container {
            display: flex;
            justify-content: flex-end;
        }

        .next-btn {
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 12px;
            padding: 14px 28px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.2s;
            display: none;
        }

        .next-btn:hover {
            background-color: #357abd;
        }

        /* Result Screen Styles */
        .result-screen {
            text-align: center;
            display: none;
        }

        .result-title {
            font-size: 28px;
            font-weight: 800;
            margin-bottom: 16px;
            color: var(--primary);
        }

        .score-display {
            font-size: 48px;
            font-weight: 800;
            margin-bottom: 24px;
        }

        .restart-btn {
            background-color: var(--success);
            color: white;
            border: none;
            border-radius: 12px;
            padding: 14px 28px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.2s;
        }

        .restart-btn:hover {
            background-color: #27ae60;
        }
    </style>
</head>
<body>

    <div class="quiz-container" id="quiz-box">
        <div id="game-screen">
            <div class="header">
                <div class="progress-bar-container">
                    <div class="progress-bar" id="progress"></div>
                </div>
                <div class="quiz-info">
                    <span id="question-number">Pertanyaan 1/16</span>
                    <span id="score-track">Skor: 0</span>
                </div>
            </div>

            <div class="question" id="question-text">Memuat pertanyaan...</div>

            <div class="options-container" id="options-box">
                </div>

            <div class="feedback" id="feedback-box">
                <div class="feedback-title" id="feedback-title">Benar!</div>
                <div id="feedback-text">Penjelasan lengkap di sini.</div>
            </div>

            <div class="action-container">
                <button class="next-btn" id="next-button" onclick="nextQuestion()">Selanjutnya</button>
            </div>
        </div>

        <div class="result-screen" id="result-screen">
            <div class="result-title">Kuis Selesai! 🎉</div>
            <div class="score-display" id="final-score">0 / 100</div>
            <p style="margin-bottom: 24px; color: #7f8c8d;" id="result-comment">Kerja bagus!</p>
            <button class="restart-btn" onclick="restartQuiz()">Ulangi Kuis</button>
        </div>
    </div>

    <script>
        // Data pertanyaan kuis terintegrasi dari lembar latihan soal
        const quizData = [
            {
                question: "Apa arti bahasa Mandarin dari kata \"jalan\"?",
                options: ["路 (lù)", "教 (jiāo)", "寄 (jì)", "说 (shuō)"],
                correct: 0,
                rationale: "路 (lù) berarti jalan, rute, atau lintasan rute bus umum."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"waktu\"?",
                options: ["邮局 (yóujú)", "语法 (yǔfǎ)", "时间 (shíjiān)", "车站 (chēzhàn)"],
                correct: 2,
                rationale: "时间 (shíjiān) digunakan untuk menyatakan waktu secara umum."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"mengajar\"?",
                options: ["说 (shuō)", "教 (jiāo)", "姓 (xìng)", "寄 (jì)"],
                correct: 1,
                rationale: "教 (jiāo) adalah kata kerja dasar yang berarti mengajar."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"perhentian bus / halte\"?",
                options: ["汉字 (hànzì)", "口语 (kǒuyǔ)", "时间 (shíjiān)", "车站 (chēzhàn)"],
                correct: 3,
                rationale: "车站 (chēzhàn) dibentuk dari kata kendaraan (车) dan stasiun/pemberhentian (站)."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"mengirim (surat)\"?",
                options: ["从 (cóng)", "寄 (jì)", "教 (jiāo)", "说 (shuō)"],
                correct: 1,
                rationale: "寄 (jì) adalah kata kerja untuk mengirim surat (寄信) atau paket pos."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"tata bahasa\"?",
                options: ["车站 (chēzhàn)", "语音 (yǔyīn)", "时间 (shíjiān)", "语法 (yǔfǎ)"],
                correct: 3,
                rationale: "语法 (yǔfǎ) adalah istilah tata bahasa (语 = bahasa, 法 = hukum/aturan)."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"nama marga\"?",
                options: ["第 (dì)", "节 (jié)", "姓 (xìng)", "从 (cóng)"],
                correct: 2,
                rationale: "姓 (xìng) merujuk pada nama keluarga atau nama marga."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"kantor pos\"?",
                options: ["汉字 (hànzì)", "语法 (yǔfǎ)", "口语 (kǒuyǔ)", "邮局 (yóujú)"],
                correct: 3,
                rationale: "邮局 (yóujú) merupakan tempat operasional pelayanan logistik pos."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"dari\"?",
                options: ["寄 (jì)", "路 (lù)", "第 (dì)", "从 (cóng)"],
                correct: 4, // Penanganan dinamis indeks di JS
                correct: 3,
                rationale: "从 (cóng) adalah preposisi penting untuk menyatakan titik awal mula (dari)."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"bahasa lisan\"?",
                options: ["汉字 (hànzì)", "口语 (kǒuyǔ)", "时间 (shíjiān)", "语音 (yǔyīn)"],
                correct: 1,
                rationale: "口语 (kǒuyǔ) tersusun atas komponen mulut (口) dan bahasa (语)."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"huruf Mandarin\"?",
                options: ["口语 (kǒuyǔ)", "语音 (yǔyīn)", "汉字 (hànzì)", "语法 (yǔfǎ)"],
                correct: 2,
                rationale: "汉字 (hànzì) merujuk langsung kepada aksara logogram tertulis Tiongkok."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"Pelafalan\"?",
                options: ["语音 (yǔyīn)", "时间 (shíjiān)", "汉字 (hànzì)", "口语 (kǒuyǔ)"],
                correct: 0,
                rationale: "语音 (yǔyīn) bermakna tata bunyi, lafal bunyi fonetis, atau pengucapan."
            },
            {
                question: "Kata satuan untuk surat adalah...",
                options: ["姓 (xìng)", "路 (lù)", "节 (jié)", "封 (fēng)"],
                correct: 3,
                rationale: "封 (fēng) merupakan klasifikator (kata satuan) khusus benda tersegul rapat seperti surat."
            },
            {
                question: "Kata satuan untuk jam pelajaran adalah...",
                options: ["封 (fēng)", "第 (dì)", "从 (cóng)", "节 (jié)"],
                correct: 3,
                rationale: "节 (jié) diaplikasikan sebagai ukuran satuan sesi periodik pelajaran di sekolah."
            },
            {
                question: "Apa arti bahasa Mandarin dari kata \"berkata\"?",
                options: ["寄 (jì)", "说 (shuō)", "从 (cóng)", "教 (jiāo)"],
                correct: 1,
                rationale: "说 (shuō) adalah kata kerja utama yang mengekspresikan tindakan berbicara/berkata."
            },
            {
                question: "“Pelajaran pertama” disebut “____ yī jié kè”. Kata yang hilang adalah...",
                options: ["第 (dì)", "姓 (xìng)", "路 (lù)", "从 (cóng)"],
                correct: 0,
                rationale: "第 (dì) dipakai sebagai prefiks pembentuk numeralia ordinal (tingkatan urutan)."
            }
        ];

        let currentQuestionIndex = 0;
        let score = 0;

        const gameScreen = document.getElementById('game-screen');
        const resultScreen = document.getElementById('result-screen');
        const questionText = document.getElementById('question-text');
        const optionsBox = document.getElementById('options-box');
        const progress = document.getElementById('progress');
        const questionNumber = document.getElementById('question-number');
        const scoreTrack = document.getElementById('score-track');
        const feedbackBox = document.getElementById('feedback-box');
        const feedbackTitle = document.getElementById('feedback-title');
        const feedbackText = document.getElementById('feedback-text');
        const nextButton = document.getElementById('next-button');

        function initQuiz() {
            currentQuestionIndex = 0;
            score = 0;
            resultScreen.style.display = 'none';
            gameScreen.style.display = 'block';
            showQuestion();
        }

        function showQuestion() {
            feedbackBox.className = 'feedback';
            nextButton.style.display = 'none';
            
            let currentQuestion = quizData[currentQuestionIndex];
            questionText.innerText = currentQuestion.question;
            
            // Update Progress & Info
            questionNumber.innerText = `Pertanyaan ${currentQuestionIndex + 1}/${quizData.length}`;
            scoreTrack.innerText = `Skor: ${score}`;
            progress.style.width = `${((currentQuestionIndex) / quizData.length) * 100}%`;

            optionsBox.innerHTML = '';
            currentQuestion.options.forEach((option, index) => {
                const button = document.createElement('button');
                button.className = 'option-btn';
                button.innerText = option;
                button.onclick = () => selectOption(index);
                optionsBox.appendChild(button);
            });
        }

        function selectOption(selectedIndex) {
            const currentQuestion = quizData[currentQuestionIndex];
            const allButtons = optionsBox.querySelectorAll('.option-btn');
            
            // Nonaktifkan semua opsi agar tidak bisa klik ganda
            allButtons.forEach(btn => btn.disabled = true);

            if (selectedIndex === currentQuestion.correct) {
                allButtons[selectedIndex].classList.add('correct');
                score += 10; // 10 poin per soal benar
                feedbackTitle.innerText = "Benar! 👍";
                feedbackBox.className = "feedback show correct-style";
            } else {
                allButtons[selectedIndex].classList.add('wrong');
                allButtons[currentQuestion.correct].classList.add('correct');
                feedbackTitle.innerText = "Kurang Tepat ❌";
                feedbackBox.className = "feedback show wrong-style";
            }

            feedbackText.innerText = currentQuestion.rationale;
            scoreTrack.innerText = `Skor: ${score}`;
            nextButton.style.display = 'block';
        }

        function nextQuestion() {
            currentQuestionIndex++;
            if (currentQuestionIndex < quizData.length) {
                showQuestion();
            } else {
                showResult();
            }
        }

        function showResult() {
            gameScreen.style.display = 'none';
            resultScreen.style.display = 'block';
            
            // Maksimal nilai total dihitung proporsional (skor maksimal 160)
            let maxScore = quizData.length * 10;
            let finalPercentage = Math.round((score / maxScore) * 100);
            
            document.getElementById('final-score').innerText = `${finalPercentage} / 100`;
            
            let comment = "";
            if (finalPercentage === 100) comment = "Luar biasa sempurna! Kamu menguasai bab ini dengan sangat baik! 🌟";
            else if (finalPercentage >= 75) comment = "Hebat! Pemahaman kosakata Mandarin kamu sudah mantap! 👍";
            else if (finalPercentage >= 50) comment = "Cukup bagus! Ayo tinjau materi lagi agar ingatan makin kuat. 💪";
            else comment = "Tetap semangat! Jangan menyerah, ulangi kuis untuk melatih kembali hafalanmu! 🔥";
            
            document.getElementById('result-comment').innerText = comment;
        }

        function restartQuiz() {
            initQuiz();
        }

        // Mulai kuis secara otomatis saat halaman web diakses
        window.onload = initQuiz;
    </script>
</body>
</html>
