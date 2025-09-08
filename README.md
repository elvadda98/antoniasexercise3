<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Italian Expressions</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
            display: none;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/15</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Italian Expressions</h1>
            <p>Test your knowledge of these Italian words and expressions!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Meanings</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section active">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">affollata</span>
                    <span class="word-option">suocero</span>
                    <span class="word-option">scelta</span>
                    <span class="word-option">isola</span>
                    <span class="word-option">parole</span>
                    <span class="word-option">entrare</span>
                    <span class="word-option">suonare</span>
                    <span class="word-option">produzione</span>
                    <span class="word-option">attrezzi</span>
                    <span class="word-option">salotto</span>
                    <span class="word-option">secondo me</span>
                    <span class="word-option">partita</span>
                </div>
            </div>

            <div class="question">
                <h3>Question 1:</h3>
                <p>Puoi <input type="text" class="fill-blank" data-answer="entrare" placeholder="answer">, la porta è aperta!</p>
                <div class="feedback" id="feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2:</h3>
                <p>Mio figlio ha iniziato a <input type="text" class="fill-blank" data-answer="suonare" placeholder="answer"> il pianoforte all'età di sei anni.</p>
                <div class="feedback" id="feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3:</h3>
                <p>La <input type="text" class="fill-blank" data-answer="produzione" placeholder="answer"> di automobili è aumentata del 10% quest'anno.</p>
                <div class="feedback" id="feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4:</h3>
                <p>Mio padre tiene tutti i suoi <input type="text" class="fill-blank" data-answer="attrezzi" placeholder="answer"> in garage.</p>
                <div class="feedback" id="feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5:</h3>
                <p>Ci riuniamo sempre in <input type="text" class="fill-blank" data-answer="salotto" placeholder="answer"> per guardare la televisione insieme.</p>
                <div class="feedback" id="feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6:</h3>
                <p><input type="text" class="fill-blank" data-answer="Secondo me" placeholder="answer">, questo film è davvero ben fatto.</p>
                <div class="feedback" id="feedback-6" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 7:</h3>
                <p>La <input type="text" class="fill-blank" data-answer="partita" placeholder="answer"> di calcio inizierà alle 20:45 stasera.</p>
                <div class="feedback" id="feedback-7" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 8:</h3>
                <p>La spiaggia era molto <input type="text" class="fill-blank" data-answer="affollata" placeholder="answer"> oggi, con centinaia di persone al sole.</p>
                <div class="feedback" id="feedback-8" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 9:</h3>
                <p>Mio <input type="text" class="fill-blank" data-answer="suocero" placeholder="answer"> è venuto a cena da noi ieri sera.</p>
                <div class="feedback" id="feedback-9" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 10:</h3>
                <p>Ho fatto una <input type="text" class="fill-blank" data-answer="scelta" placeholder="answer"> difficile, ma credo sia la migliore.</p>
                <div class="feedback" id="feedback-10" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 11:</h3>
                <p>Sicilia è la più grande <input type="text" class="fill-blank" data-answer="isola" placeholder="answer"> italiana nel Mediterraneo.</p>
                <div class="feedback" id="feedback-11" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 12:</h3>
                <p>Le sue <input type="text" class="fill-blank" data-answer="parole" placeholder="answer"> mi hanno confortato in un momento difficile.</p>
                <div class="feedback" id="feedback-12" style="display: none;"></div>
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the Italian words with their meanings</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Italian Words</h4>
                    <div class="match-item" data-word="affollata" onclick="selectMatch(this)">affollata</div>
                    <div class="match-item" data-word="suocero" onclick="selectMatch(this)">suocero</div>
                    <div class="match-item" data-word="scelta" onclick="selectMatch(this)">scelta</div>
                    <div class="match-item" data-word="isola" onclick="selectMatch(this)">isola</div>
                    <div class="match-item" data-word="parole" onclick="selectMatch(this)">parole</div>
                    <div class="match-item" data-word="entrare" onclick="selectMatch(this)">entrare</div>
                    <div class="match-item" data-word="suonare" onclick="selectMatch(this)">suonare</div>
                    <div class="match-item" data-word="produzione" onclick="selectMatch(this)">produzione</div>
                    <div class="match-item" data-word="attrezzi" onclick="selectMatch(this)">attrezzi</div>
                    <div class="match-item" data-word="salotto" onclick="selectMatch(this)">salotto</div>
                    <div class="match-item" data-word="secondo me" onclick="selectMatch(this)">secondo me</div>
                    <div class="match-item" data-word="partita" onclick="selectMatch(this)">partita</div>
                </div>
                <div class="match-column">
                    <h4>English Meanings</h4>
                    <div class="match-item" data-meaning="suonare" onclick="selectMatch(this)">To play an instrument</div>
                    <div class="match-item" data-meaning="affollata" onclick="selectMatch(this)">Crowded</div>
                    <div class="match-item" data-meaning="scelta" onclick="selectMatch(this)">Choice</div>
                    <div class="match-item" data-meaning="suocero" onclick="selectMatch(this)">Father-in-law</div>
                    <div class="match-item" data-meaning="isola" onclick="selectMatch(this)">Island</div>
                    <div class="match-item" data-meaning="produzione" onclick="selectMatch(this)">Production</div>
                    <div class="match-item" data-meaning="parole" onclick="selectMatch(this)">Words</div>
                    <div class="match-item" data-meaning="entrare" onclick="selectMatch(this)">To enter</div>
                    <div class="match-item" data-meaning="attrezzi" onclick="selectMatch(this)">Tools</div>
                    <div class="match-item" data-meaning="salotto" onclick="selectMatch(this)">Living room</div>
                    <div class="match-item" data-meaning="secondo me" onclick="selectMatch(this)">In my opinion</div>
                    <div class="match-item" data-meaning="partita" onclick="selectMatch(this)">Game or match</div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: "Affollata" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Empty</div>
                    <div class="option" onclick="selectOption(this, true)">Crowded</div>
                    <div class="option" onclick="selectOption(this, false)">Beautiful</div>
                    <div class="option" onclick="selectOption(this, false)">Quiet</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: "Suocero" refers to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Brother</div>
                    <div class="option" onclick="selectOption(this, true)">Father-in-law</div>
                    <div class="option" onclick="selectOption(this, false)">Grandfather</div>
                    <div class="option" onclick="selectOption(this, false)">Uncle</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: "Scelta" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Chance</div>
                    <div class="option" onclick="selectOption(this, true)">Choice</div>
                    <div class="option" onclick="selectOption(this, false)">Change</div>
                    <div class="option" onclick="selectOption(this, false)">Challenge</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: "Isola" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A mountain</div>
                    <div class="option" onclick="selectOption(this, true)">An island</div>
                    <div class="option" onclick="selectOption(this, false)">A lake</div>
                    <div class="option" onclick="selectOption(this, false)">A river</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: "Parole" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Sentences</div>
                    <div class="option" onclick="selectOption(this, true)">Words</div>
                    <div class="option" onclick="selectOption(this, false)">Letters</div>
                    <div class="option" onclick="selectOption(this, false)">Books</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: "Entrare" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To exit</div>
                    <div class="option" onclick="selectOption(this, true)">To enter</div>
                    <div class="option" onclick="selectOption(this, false)">To wait</div>
                    <div class="option" onclick="selectOption(this, false)">To ask</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 7: "Suonare" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To sing</div>
                    <div class="option" onclick="selectOption(this, true)">To play an instrument</div>
                    <div class="option" onclick="selectOption(this, false)">To dance</div>
                    <div class="option" onclick="selectOption(this, false)">To listen</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 8: "Produzione" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Consumption</div>
                    <div class="option" onclick="selectOption(this, true)">Production</div>
                    <div class="option" onclick="selectOption(this, false)">Distribution</div>
                    <div class="option" onclick="selectOption(this, false)">Creation</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 9: "Attrezzi" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Clothes</div>
                    <div class="option" onclick="selectOption(this, true)">Tools</div>
                    <div class="option" onclick="selectOption(this, false)">Food</div>
                    <div class="option" onclick="selectOption(this, false)">Books</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 10: "Salotto" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A bedroom</div>
                    <div class="option" onclick="selectOption(this, true)">A living room</div>
                    <div class="option" onclick="selectOption(this, false)">A kitchen</div>
                    <div class="option" onclick="selectOption(this, false)">A bathroom</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 11: "Secondo me" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">After me</div>
                    <div class="option" onclick="selectOption(this, true)">In my opinion</div>
                    <div class="option" onclick="selectOption(this, false)">Before me</div>
                    <div class="option" onclick="selectOption(this, false)">With me</div>
                </div>
                <div class="feedback" id="mc-feedback-11" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 12: "Partita" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Party</div>
                    <div class="option" onclick="selectOption(this, true)">Game or match</div>
                    <div class="option" onclick="selectOption(this, false)">Part</div>
                    <div class="option" onclick="selectOption(this, false)">Participation</div>
                </div>
                <div class="feedback" id="mc-feedback-12" style="display: none;"></div>
            </div>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === 12) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            updateScore();
        }

        function updateScore() {
            // Calculate score for fill-in-the-blank
            let fillScore = 0;
            document.querySelectorAll('.fill-blank.correct').forEach(blank => {
                if (!blank.classList.contains('counted')) {
                    fillScore++;
                    blank.classList.add('counted');
                }
            });
            
            // Calculate score for matching (each pair is 1 point)
            const matchScore = matchedPairs.length;
            
            // Calculate score for multiple choice (each correct is 1 point)
            let mcScore = 0;
            document.querySelectorAll('.option.correct.selected').forEach(opt => {
                mcScore++;
            });
            
            // Total score
            score = fillScore + matchScore + mcScore;
            document.getElementById('score').textContent = score;
        }
    </script>
</body>
</html>
