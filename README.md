factor-builder
#<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Factor Builder - Constructor de Factorización</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .game-container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            max-width: 900px;
            width: 100%;
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .stats {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .stat-box {
            background: rgba(255,255,255,0.2);
            padding: 10px 20px;
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }

        .stat-box strong {
            display: block;
            font-size: 1.5em;
        }

        .content {
            padding: 40px;
        }

        .welcome-screen, .game-screen, .result-screen {
            text-align: center;
        }

        .welcome-screen h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 2em;
        }

        .welcome-screen p {
            font-size: 1.1em;
            line-height: 1.6;
            color: #555;
            margin-bottom: 20px;
        }

        .method-selector {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }

        .method-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            border-radius: 15px;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            border: none;
            font-size: 1em;
        }

        .method-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        .method-card h3 {
            font-size: 1.5em;
            margin-bottom: 10px;
        }

        .hint-box {
            background: #fff3cd;
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            border-left: 5px solid #ffc107;
        }

        .expression-display {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            margin: 20px 0;
        }

        .expression {
            font-size: 2.5em;
            color: #667eea;
            margin: 20px 0;
            font-weight: bold;
            font-family: 'Courier New', monospace;
        }

        .construction-area {
            background: #e3f2fd;
            border: 3px dashed #2196f3;
            border-radius: 15px;
            padding: 30px;
            margin: 20px 0;
            min-height: 150px;
        }

        .construction-area h3 {
            color: #1976d2;
            margin-bottom: 20px;
        }

        .drop-zone {
            background: white;
            border: 2px dashed #90caf9;
            border-radius: 10px;
            padding: 20px;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin: 10px 0;
        }

        .drop-zone.active {
            background: #e1f5fe;
            border-color: #2196f3;
        }

        .pieces-area {
            background: #fff3e0;
            border-radius: 15px;
            padding: 30px;
            margin: 20px 0;
        }

        .pieces-area h3 {
            color: #e65100;
            margin-bottom: 20px;
        }

        .pieces-container {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
        }

        .piece {
            background: linear-gradient(135deg, #ff9800, #ffb74d);
            color: white;
            padding: 15px 25px;
            border-radius: 10px;
            font-size: 1.3em;
            font-family: 'Courier New', monospace;
            cursor: move;
            user-select: none;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .piece:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 12px rgba(0,0,0,0.2);
        }

        .piece.dragging {
            opacity: 0.5;
        }

        .piece.placed {
            background: linear-gradient(135deg, #4caf50, #8bc34a);
            cursor: pointer;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 25px;
            font-size: 1.1em;
            cursor: pointer;
            transition: transform 0.3s;
            margin: 10px;
        }

        .btn:hover {
            transform: scale(1.05);
        }

        .btn-secondary {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .feedback {
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            font-size: 1.1em;
            display: none;
        }

        .feedback.correct {
            background: #c8e6c9;
            border: 2px solid #4caf50;
            color: #2e7d32;
            display: block;
        }

        .feedback.incorrect {
            background: #ffcdd2;
            border: 2px solid #f44336;
            color: #c62828;
            display: block;
        }

        .explanation {
            background: #e3f2fd;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            text-align: left;
            border-left: 5px solid #2196f3;
            display: none;
        }

        .explanation.show {
            display: block;
        }

        .explanation h4 {
            color: #1976d2;
            margin-bottom: 10px;
        }

        .progress-bar {
            background: #e0e0e0;
            height: 20px;
            border-radius: 10px;
            overflow: hidden;
            margin: 20px 0;
        }

        .progress-fill {
            background: linear-gradient(90deg, #4caf50, #8bc34a);
            height: 100%;
            transition: width 0.5s;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.8em;
            font-weight: bold;
        }

        .hidden {
            display: none;
        }

        .celebration {
            font-size: 4em;
            margin: 20px;
            animation: bounce 1s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        @media (max-width: 600px) {
            .header h1 {
                font-size: 1.8em;
            }
            .content {
                padding: 20px;
            }
            .expression {
                font-size: 1.8em;
            }
            .piece {
                font-size: 1.1em;
                padding: 12px 20px;
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <div class="header">
            <h1>🧩 Factor Builder</h1>
            <p>Constructor Interactivo de Factorización</p>
            <div class="stats">
                <div class="stat-box">
                    <strong id="score">0</strong>
                    <span>Puntos</span>
                </div>
                <div class="stat-box">
                    <strong id="level">1</strong>
                    <span>Nivel</span>
                </div>
                <div class="stat-box">
                    <strong id="streak">0</strong>
                    <span>Racha</span>
                </div>
            </div>
        </div>

        <div class="content">
            <!-- Welcome Screen -->
            <div id="welcomeScreen" class="welcome-screen">
                <h2>¡Bienvenido a Factor Builder! 🧩</h2>
                <p>Construye la factorización correcta arrastrando y soltando los términos en el orden adecuado.</p>
                
                <div class="hint-box">
                    <strong>💡 Cómo jugar:</strong><br>
                    • Lee la expresión algebraica que debes factorizar<br>
                    • Arrastra las piezas desde abajo hacia las zonas de construcción<br>
                    • Coloca los términos en el orden correcto<br>
                    • ¡Verifica tu respuesta y gana puntos!
                </div>

                <h3 style="margin-top: 30px; color: #667eea;">Selecciona el método de factorización:</h3>
                <div class="method-selector">
                    <button class="method-card" onclick="startGame(1)">
                        <h3>🌟 Nivel 1</h3>
                        <p>Factor Común</p>
                    </button>
                    <button class="method-card" onclick="startGame(2)">
                        <h3>⭐ Nivel 2</h3>
                        <p>Diferencia de Cuadrados</p>
                    </button>
                    <button class="method-card" onclick="startGame(3)">
                        <h3>✨ Nivel 3</h3>
                        <p>Trinomio Cuadrado Perfecto</p>
                    </button>
                    <button class="method-card" onclick="startGame(4)">
                        <h3>💫 Nivel 4</h3>
                        <p>Trinomio x² + bx + c</p>
                    </button>
                </div>
            </div>

            <!-- Game Screen -->
            <div id="gameScreen" class="game-screen hidden">
                <h2 id="levelTitle">Nivel 1: Factor Común</h2>
                
                <div class="progress-bar">
                    <div class="progress-fill" id="progressBar">0%</div>
                </div>

                <p style="color: #666; margin: 10px 0;">Pregunta <span id="questionNum">1</span> de <span id="totalQuestions">5</span></p>

                <div class="expression-display">
                    <h3>Factoriza:</h3>
                    <div class="expression" id="expression"></div>
                </div>

                <div class="construction-area">
                    <h3>🔨 Construye tu respuesta aquí:</h3>
                    <div id="constructionZone" class="construction-zone"></div>
                </div>

                <div class="feedback" id="feedback"></div>

                <div class="explanation" id="explanationBox">
                    <h4>📚 Explicación:</h4>
                    <p id="explanationText"></p>
                </div>

                <div class="pieces-area">
                    <h3>🧩 Piezas disponibles (arrastra y suelta):</h3>
                    <div class="pieces-container" id="piecesContainer"></div>
                </div>

                <div style="text-align: center; margin-top: 20px;">
                    <button class="btn" id="checkBtn" onclick="checkAnswer()">✓ Verificar Respuesta</button>
                    <button class="btn" id="clearBtn" onclick="clearConstruction()">🗑️ Limpiar</button>
                    <button class="btn btn-secondary" id="nextBtn" onclick="nextQuestion()" style="display: none;">Siguiente →</button>
                </div>
            </div>

            <!-- Result Screen -->
            <div id="resultScreen" class="result-screen hidden">
                <div class="celebration">🎉</div>
                <h2>¡Nivel Completado!</h2>
                <div class="expression-display">
                    <h3>Tu Puntuación Final</h3>
                    <div class="expression" id="finalScore">0</div>
                    <p id="resultMessage"></p>
                    <div style="margin-top: 20px;">
                        <strong>Correctas:</strong> <span id="correctCount">0</span> / <span id="totalCount">5</span>
                    </div>
                </div>
                <button class="btn" onclick="backToMenu()">🏠 Menú Principal</button>
                <button class="btn btn-secondary" onclick="restartLevel()">🔄 Repetir Nivel</button>
            </div>
        </div>
    </div>

    <script>
        let currentLevel = 1;
        let currentQuestion = 0;
        let score = 0;
        let streak = 0;
        let correctAnswers = 0;
        let placedPieces = [];

        const levels = {
            1: {
                title: "Nivel 1: Factor Común",
                questions: [
                    {
                        expression: "6x + 12",
                        structure: ["factor", "(", "term1", " + ", "term2", ")"],
                        pieces: ["6", "x", "2", "12", "3", "4"],
                        correct: ["6", "(", "x", " + ", "2", ")"],
                        explanation: "El factor común es 6. Dividimos: 6x ÷ 6 = x y 12 ÷ 6 = 2"
                    },
                    {
                        expression: "10x² - 5x",
                        structure: ["factor", "(", "term1", " - ", "term2", ")"],
                        pieces: ["5x", "2x", "1", "10x", "5", "x"],
                        correct: ["5x", "(", "2x", " - ", "1", ")"],
                        explanation: "El factor común es 5x. Dividimos: 10x² ÷ 5x = 2x y 5x ÷ 5x = 1"
                    },
                    {
                        expression: "3x²y + 6xy²",
                        structure: ["factor", "(", "term1", " + ", "term2", ")"],
                        pieces: ["3xy", "x", "2y", "3x", "6y", "xy"],
                        correct: ["3xy", "(", "x", " + ", "2y", ")"],
                        explanation: "El factor común es 3xy. Dividimos: 3x²y ÷ 3xy = x y 6xy² ÷ 3xy = 2y"
                    },
                    {
                        expression: "8a² + 12a",
                        structure: ["factor", "(", "term1", " + ", "term2", ")"],
                        pieces: ["4a", "2a", "3", "8", "6", "a"],
                        correct: ["4a", "(", "2a", " + ", "3", ")"],
                        explanation: "El factor común es 4a. Dividimos: 8a² ÷ 4a = 2a y 12a ÷ 4a = 3"
                    },
                    {
                        expression: "15x³ - 10x²",
                        structure: ["factor", "(", "term1", " - ", "term2", ")"],
                        pieces: ["5x²", "3x", "2", "15x", "10", "x²"],
                        correct: ["5x²", "(", "3x", " - ", "2", ")"],
                        explanation: "El factor común es 5x². Dividimos: 15x³ ÷ 5x² = 3x y 10x² ÷ 5x² = 2"
                    }
                ]
            },
            2: {
                title: "Nivel 2: Diferencia de Cuadrados",
                questions: [
                    {
                        expression: "x² - 9",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["x", "3", "9", "x²", "1"],
                        correct: ["(", "x", " + ", "3", ")(", "x", " - ", "3", ")"],
                        explanation: "x² - 3² = (x + 3)(x - 3). Fórmula: a² - b² = (a+b)(a-b)"
                    },
                    {
                        expression: "4x² - 25",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["2x", "5", "4x", "25", "x"],
                        correct: ["(", "2x", " + ", "5", ")(", "2x", " - ", "5", ")"],
                        explanation: "(2x)² - 5² = (2x + 5)(2x - 5)"
                    },
                    {
                        expression: "9y² - 16",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["3y", "4", "9y", "16", "y"],
                        correct: ["(", "3y", " + ", "4", ")(", "3y", " - ", "4", ")"],
                        explanation: "(3y)² - 4² = (3y + 4)(3y - 4)"
                    },
                    {
                        expression: "x² - 1",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["x", "1", "x²", "2"],
                        correct: ["(", "x", " + ", "1", ")(", "x", " - ", "1", ")"],
                        explanation: "x² - 1² = (x + 1)(x - 1)"
                    },
                    {
                        expression: "49a² - 64",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["7a", "8", "49a", "64", "a"],
                        correct: ["(", "7a", " + ", "8", ")(", "7a", " - ", "8", ")"],
                        explanation: "(7a)² - 8² = (7a + 8)(7a - 8)"
                    }
                ]
            },
            3: {
                title: "Nivel 3: Trinomio Cuadrado Perfecto",
                questions: [
                    {
                        expression: "x² + 6x + 9",
                        structure: ["(", "term1", " + ", "term2", ")²"],
                        pieces: ["x", "3", "6", "9", "2"],
                        correct: ["(", "x", " + ", "3", ")²"],
                        explanation: "x² + 2(x)(3) + 3² = (x + 3)²"
                    },
                    {
                        expression: "x² - 10x + 25",
                        structure: ["(", "term1", " - ", "term2", ")²"],
                        pieces: ["x", "5", "10", "25", "2"],
                        correct: ["(", "x", " - ", "5", ")²"],
                        explanation: "x² - 2(x)(5) + 5² = (x - 5)²"
                    },
                    {
                        expression: "4x² + 12x + 9",
                        structure: ["(", "term1", " + ", "term2", ")²"],
                        pieces: ["2x", "3", "4x", "9", "6"],
                        correct: ["(", "2x", " + ", "3", ")²"],
                        explanation: "(2x)² + 2(2x)(3) + 3² = (2x + 3)²"
                    },
                    {
                        expression: "9y² - 12y + 4",
                        structure: ["(", "term1", " - ", "term2", ")²"],
                        pieces: ["3y", "2", "9y", "4", "6"],
                        correct: ["(", "3y", " - ", "2", ")²"],
                        explanation: "(3y)² - 2(3y)(2) + 2² = (3y - 2)²"
                    },
                    {
                        expression: "x² + 8x + 16",
                        structure: ["(", "term1", " + ", "term2", ")²"],
                        pieces: ["x", "4", "8", "16", "2"],
                        correct: ["(", "x", " + ", "4", ")²"],
                        explanation: "x² + 2(x)(4) + 4² = (x + 4)²"
                    }
                ]
            },
            4: {
                title: "Nivel 4: Trinomio x² + bx + c",
                questions: [
                    {
                        expression: "x² + 5x + 6",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " + ", "term4", ")"],
                        pieces: ["x", "2", "3", "5", "6", "1"],
                        correct: ["(", "x", " + ", "2", ")(", "x", " + ", "3", ")"],
                        explanation: "Buscamos dos números que multiplicados den 6 y sumados den 5: 2 y 3"
                    },
                    {
                        expression: "x² - 7x + 12",
                        structure: ["(", "term1", " - ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["x", "3", "4", "7", "12", "1"],
                        correct: ["(", "x", " - ", "3", ")(", "x", " - ", "4", ")"],
                        explanation: "(-3)·(-4) = 12 y (-3)+(-4) = -7"
                    },
                    {
                        expression: "x² + x - 12",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " - ", "term4", ")"],
                        pieces: ["x", "4", "3", "12", "1", "2"],
                        correct: ["(", "x", " + ", "4", ")(", "x", " - ", "3", ")"],
                        explanation: "4·(-3) = -12 y 4+(-3) = 1"
                    },
                    {
                        expression: "x² - 3x - 10",
                        structure: ["(", "term1", " - ", "term2", ")(", "term3", " + ", "term4", ")"],
                        pieces: ["x", "5", "2", "10", "3", "1"],
                        correct: ["(", "x", " - ", "5", ")(", "x", " + ", "2", ")"],
                        explanation: "(-5)·(2) = -10 y (-5)+(2) = -3"
                    },
                    {
                        expression: "x² + 7x + 10",
                        structure: ["(", "term1", " + ", "term2", ")(", "term3", " + ", "term4", ")"],
                        pieces: ["x", "2", "5", "7", "10", "1"],
                        correct: ["(", "x", " + ", "2", ")(", "x", " + ", "5", ")"],
                        explanation: "2·5 = 10 y 2+5 = 7"
                    }
                ]
            }
        };

        function startGame(level) {
            currentLevel = level;
            currentQuestion = 0;
            correctAnswers = 0;
            document.getElementById('welcomeScreen').classList.add('hidden');
            document.getElementById('gameScreen').classList.remove('hidden');
            document.getElementById('level').textContent = level;
            document.getElementById('levelTitle').textContent = levels[level].title;
            document.getElementById('totalQuestions').textContent = levels[level].questions.length;
            loadQuestion();
        }

        function loadQuestion() {
            const q = levels[currentLevel].questions[currentQuestion];
            placedPieces = [];
            
            document.getElementById('questionNum').textContent = currentQuestion + 1;
            document.getElementById('expression').textContent = q.expression;
            document.getElementById('feedback').className = 'feedback';
            document.getElementById('explanationBox').classList.remove('show');
            document.getElementById('nextBtn').style.display = 'none';
            document.getElementById('checkBtn').disabled = false;
            
            // Build construction zone
            const constructionZone = document.getElementById('constructionZone');
            constructionZone.innerHTML = '';
            
            q.structure.forEach((item, index) => {
                if (item.startsWith('term') || item === 'factor') {
                    const dropZone = document.createElement('div');
                    dropZone.className = 'drop-zone';
                    dropZone.dataset.index = index;
                    dropZone.addEventListener('dragover', handleDragOver);
                    dropZone.addEventListener('drop', handleDrop);
                    dropZone.addEventListener('dragleave', handleDragLeave);
                    constructionZone.appendChild(dropZone);
                } else {
                    const fixedText = document.createElement('span');
                    fixedText.textContent = item;
                    fixedText.style.fontSize = '1.5em';
                    fixedText.style.fontFamily = "'Courier New', monospace";
                    fixedText.style.margin = '0 5px';
                    constructionZone.appendChild(fixedText);
                }
            });
            
            // Build pieces container
            const piecesContainer = document.getElementById('piecesContainer');
            piecesContainer.innerHTML = '';
            
            q.pieces.forEach((piece, index) => {
                const pieceEl = document.createElement('div');
                pieceEl.className = 'piece';
                pieceEl.textContent = piece;
                pieceEl.draggable = true;
                pieceEl.dataset.value = piece;
                pieceEl.dataset.id = 'piece-' + index;
                pieceEl.addEventListener('dragstart', handleDragStart);
                pieceEl.addEventListener('dragend', handleDragEnd);
                pieceEl.addEventListener('click', handlePieceClick);
                piecesContainer.appendChild(pieceEl);
            });
            
            updateProgress();
        }

        function handleDragStart(e) {
            e.dataTransfer.effectAllowed = 'move';
            e.dataTransfer.setData('text/plain', e.target.dataset.value);
            e.dataTransfer.setData('id', e.target.dataset.id);
            e.target.classList.add('dragging');
        }

        function handleDragEnd(e) {
            e.target.classList.remove('dragging');
        }

        function handleDragOver(e) {
            e.preventDefault();
            e.dataTransfer.dropEffect = 'move';
            e.currentTarget.classList.add('active');
        }

        function handleDragLeave(e) {
            e.currentTarget.classList.remove('active');
        }

        function handleDrop(e) {
            e.preventDefault();
            e.currentTarget.classList.remove('active');
            
            const value = e.dataTransfer.getData('text/plain');
            const id = e.dataTransfer.getData('id');
            const dropZone = e.currentTarget;
            
            if (dropZone.children.length > 0) {
                return;
            }
            
            const piece = document.createElement('div');
            piece.className = 'piece placed';
            piece.textContent = value;
            piece.dataset.value = value;
            piece.dataset.id = id;
            piece.addEventListener('click', () => removePiece(piece));
            
            dropZone.appendChild(piece);
            
            const originalPiece = document.querySelector(`[data-id="${id}"]`);
            if (originalPiece && originalPiece.parentElement.id === 'piecesContainer') {
                originalPiece.style.display = 'none';
            }
            
            placedPieces[parseInt(dropZone.dataset.index)] = value;
        }

        function handlePieceClick(e) {
            const piece = e.target;
            if (piece.parentElement.id !== 'piecesContainer') return;
            
            const dropZones = document.querySelectorAll('.drop-zone');
            for (let zone of dropZones) {
                if (zone.children.length === 0) {
                    const newPiece = document.createElement('div');
                    newPiece.className = 'piece placed';
                    newPiece.textContent = piece.dataset.value;
                    newPiece.dataset.value = piece.dataset.value;
                    newPiece.dataset.id = piece.dataset.id;
                    newPiece.addEventListener('click', () => removePiece(newPiece));
                    zone.appendChild(newPiece);
                    piece.style.display = 'none';
                    placedPieces[parseInt(zone.dataset.index)] = piece.dataset.value;
                    break;
                }
            }
        }

        function removePiece(piece) {
            const id = piece.dataset.id;
            const originalPiece = document.querySelector(`#piecesContainer [data-id="${id}"]`);
            if (originalPiece) {
                originalPiece.style.display = '';
            }
            const parent = piece.parentElement;
            if (parent.classList.contains('drop-zone')) {
                placedPieces[parseInt(parent.dataset.index)] = null;
            }
            piece.remove();
        }

        function clearConstruction() {
            const dropZones = document.querySelectorAll('.drop-zone');
            dropZones.forEach((zone, index) => {
                if (zone.children.length > 0) {
                    const piece = zone.children[0];
                    const id = piece.dataset.id;
                    const originalPiece = document.querySelector(`#piecesContainer [data-id="${id}"]`);
                    if (originalPiece) {
                        originalPiece.style.display = '';
                    }
                    zone.innerHTML = '';
                }
                placedPieces[index] = null;
            });
        }

        function checkAnswer() {
            const q = levels[currentLevel].questions[currentQuestion];
            const userAnswer = [];
            
            q.structure.forEach((item, index) => {
                if (item.startsWith('term') || item === 'factor') {
                    userAnswer.push(placedPieces[index] || '');
                } else {
                    userAnswer.push(item);
                }
            });
            
            const correctAnswer = q.correct;
            let isCorrect = true;
            
            for (let i = 0; i < q.structure.length; i++) {
                if (q.structure[i].startsWith('term') || q.structure[i] === 'factor') {
                    const correctIndex = correctAnswer.indexOf(placedPieces[i]);
                    if (correctIndex === -1 || correctAnswer[correctIndex] !== placedPieces[i]) {
                        isCorrect = false;
                        break;
                    }
                }
            }
            
            const feedback = document.getElementById('feedback');
            const explanationBox = document.getElementById('explanationBox');
            
            if (isCorrect) {
                feedback.className = 'feedback correct';
                feedback.textContent = '🎉 ¡Correcto! Excelente trabajo.';
                const points = 100 + (streak * 10);
                score += points;
                streak++;
                correctAnswers++;
                document.getElementById('score').textContent = score;
                document.getElementById('streak').textContent = streak;
            } else {
                feedback.className = 'feedback incorrect';
                feedback.textContent = '❌ Incorrecto. Revisa la explicación y vuelve a intentarlo.';
                streak = 0;
                document.getElementById('streak').textContent = 0;
            }
            
            document.getElementById('explanationText').textContent = q.explanation;
            explanationBox.classList.add('show');
            document.getElementById('checkBtn').disabled = true;
            document.getElementById('nextBtn').style.display = 'inline-block';
        }

        function nextQuestion() {
            currentQuestion++;
            if (currentQuestion < levels[currentLevel].questions.length) {
                loadQuestion();
            } else {
                showResults();
            }
        }

        function updateProgress() {
            const progress = ((currentQuestion + 1) / levels[currentLevel].questions.length) * 100;
            const progressBar = document.getElementById('progressBar');
            progressBar.style.width = progress + '%';
            progressBar.textContent = Math.round(progress) + '%';
        }

        function showResults() {
            document.getElementById('gameScreen').classList.add('hidden');
            document.getElementById('resultScreen').classList.remove('hidden');
            document.getElementById('finalScore').textContent = score + ' puntos';
            document.getElementById('correctCount').textContent = correctAnswers;
            document.getElementById('totalCount').textContent = levels[currentLevel].questions.length;
            
            const percentage = (correctAnswers / levels[currentLevel].questions.length) * 100;
            let message = '';
            
            if (percentage >= 80) {
                message = '¡Excelente trabajo! Dominas este método de factorización. 🌟';
            } else if (percentage >= 60) {
                message = '¡Bien hecho! Sigue practicando para mejorar. 👍';
            } else {
                message = 'Sigue intentando. La práctica hace al maestro. 💪';
            }
            
            document.getElementById('resultMessage').textContent = message;
        }

        function backToMenu() {
            document.getElementById('resultScreen').classList.add('hidden');
            document.getElementById('welcomeScreen').classList.remove('hidden');
        }

        function restartLevel() {
            score = 0;
            streak = 0;
            document.getElementById('score').textContent = 0;
            document.getElementById('streak').textContent = 0;
            startGame(currentLevel);
            document.getElementById('resultScreen').classList.add('hidden');
        }
    </script>
</body>
</html>
