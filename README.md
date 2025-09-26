
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ananda College Enhanced Debate Timer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* Dark Theme - Default */
        :root {
            --bg-color: linear-gradient(-45deg, #0c1426, #1a202c, #2d3748, #1a202c);
            --text-color: #e2e8f0;
            --container-bg: rgba(45, 55, 72, 0.95);
            --border-color: rgba(255, 255, 255, 0.1);
            --secondary-bg: rgba(74, 85, 104, 0.3);
            --input-bg: rgba(74, 85, 104, 0.8);
            --speaker-row-bg: rgba(74, 85, 104, 0.3);
            --speaker-row-hover-bg: rgba(74, 85, 104, 0.5);
            --status-stopped-bg: rgba(107, 114, 128, 0.2);
            --status-stopped-color: #9ca3af;
            --keyboard-shortcuts-bg: rgba(0, 0, 0, 0.8);
            --keyboard-shortcuts-color: #d1d5db;
        }

        /* Light Theme */
        body.light-theme {
            --bg-color: linear-gradient(-45deg, #e0eafc, #c9e4fb, #a7d3f7, #c9e4fb);
            --text-color: #1a202c;
            --container-bg: rgba(255, 255, 255, 0.95);
            --border-color: rgba(0, 0, 0, 0.1);
            --secondary-bg: rgba(237, 242, 247, 0.8);
            --input-bg: rgba(237, 242, 247, 0.8);
            --speaker-row-bg: rgba(237, 242, 247, 0.8);
            --speaker-row-hover-bg: rgba(237, 242, 247, 1);
            --status-stopped-bg: rgba(203, 213, 225, 0.5);
            --status-stopped-color: #4a5568;
            --keyboard-shortcuts-bg: rgba(255, 255, 255, 0.9);
            --keyboard-shortcuts-color: #1a202c;
        }

        @keyframes backgroundAnimation {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg-color);
            background-size: 400% 400%;
            animation: backgroundAnimation 15s ease infinite;
            color: var(--text-color);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 1rem;
            transition: background 0.5s ease;
        }

        .timer-container {
            background: var(--container-bg);
            backdrop-filter: blur(10px);
            border: 1px solid var(--border-color);
            border-radius: 1.5rem;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            padding: 2.5rem;
            max-width: 90%;
            width: 600px;
            text-align: center;
            transition: all 0.3s ease-in-out;
            animation: fadeIn 1s ease-in-out;
            position: relative; /* ADDED for absolute positioning of VS container */
        }

        .vs-logo-container {
            position: absolute;
            top: 20px; /* Adjust as needed */
            left: 20px; /* Adjust as needed */
            display: none; /* Will be set to 'flex' by JS if logos are present */
            align-items: center;
            gap: 5px;
            z-index: 50;
        }

        .vs-team-logo {
            width: 40px; /* Small size */
            height: 40px;
            object-fit: contain;
            border-radius: 0.5rem;
            border: 1px solid var(--border-color);
            background-color: var(--secondary-bg);
            padding: 3px;
            transition: all 0.3s ease;
        }
        
        .vs-text {
            font-weight: 800;
            font-size: 1.25rem;
            color: #f56565; /* A bright, contrasting color for 'VS' */
            text-shadow: 0 0 5px rgba(245, 101, 101, 0.5);
        }

        .timer-controls button, .settings-section button, .preset-button {
            transition: all 0.2s ease-in-out;
            position: relative;
            overflow: hidden;
        }

        .timer-controls button:active, .settings-section button:active, .preset-button:active {
            transform: scale(0.95);
        }

        .timer-controls button:hover, .settings-section button:hover, .preset-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
        }

        .time-up-message {
            font-size: 2rem;
            font-weight: 800;
            color: #f56565;
            margin-top: 1rem;
            opacity: 0;
            transition: all 0.5s ease-in-out;
            text-shadow: 0 0 20px rgba(245, 101, 101, 0.5);
        }

        .time-up-message.show {
            opacity: 1;
            animation: pulse 1s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .warning-flash {
            animation: flash 0.5s ease-in-out;
        }

        @keyframes flash {
            0%, 100% { background-color: transparent; }
            50% { background-color: rgba(245, 101, 101, 0.2); }
        }

        .timer-display {
            position: relative;
            width: 600px;
            height: 300px;
            margin: 0 auto 2rem;
            border-radius: 1rem;
            background-color: #4a5568;
            overflow: hidden;
        }
        
        .timer-progress {
            position: absolute;
            top: 0;
            left: 0;
            height: 100%;
            background-color: #3b82f6; /* Blue color */
            transition: width 0.8s ease-out, background-color 0.3s ease-in-out;
        }
        
        .timer-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 10rem; /* Increased font size */
            font-weight: 800;
            color: #e2e8f0;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
            letter-spacing: -0.02em;
        }
        
        .status-indicator {
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 0.875rem;
            font-weight: 600;
            padding: 0.25rem 0.75rem;
            border-radius: 9999px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }
        
        .status-running {
            background: rgba(59, 130, 246, 0.2); /* Blue status background */
            color: #3b82f6; /* Blue status color */
            border: 1px solid #3b82f6; /* Blue status border */
        }
        
        .status-paused {
            background: rgba(245, 158, 11, 0.2);
            color: #f59e0b;
            border: 1px solid #f59e0b;
        }
        
        .status-stopped {
            background: var(--status-stopped-bg);
            color: var(--status-stopped-color);
            border: 1px solid var(--status-stopped-color);
        }

        input[type="number"], input[type="text"], select {
            background: var(--input-bg);
            color: var(--text-color);
            border-radius: 0.75rem;
            padding: 0.75rem 1rem;
            border: 1px solid var(--border-color);
            outline: none;
            width: 100%;
            transition: all 0.2s ease-in-out;
        }

        input[type="number"]:focus, input[type="text"]:focus, select:focus, input[type="file"]:focus {
            border-color: #48bb78;
            box-shadow: 0 0 0 3px rgba(72, 187, 120, 0.1);
        }

        /* Styling for the file input */
        input[type="file"] {
            background: var(--input-bg);
            color: var(--text-color);
            border-radius: 0.75rem;
            padding: 0.75rem 1rem;
            border: 1px solid var(--border-color);
            outline: none;
            width: 100%;
            transition: all 0.2s ease-in-out;
        }

        .settings-section {
            background: var(--secondary-bg);
            backdrop-filter: blur(10px);
            padding: 2rem;
            border-radius: 1rem;
            margin-bottom: 2rem;
            border: 1px solid var(--border-color);
            color: var(--text-color);
        }

        .preset-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 0.75rem;
            margin-bottom: 1.5rem;
        }

        .preset-button {
            background: rgba(99, 102, 241, 0.8);
            border: 1px solid rgba(99, 102, 241, 0.5);
            color: white;
            padding: 0.75rem 1rem;
            border-radius: 0.75rem;
            font-size: 0.875rem;
            font-weight: 600;
            cursor: pointer;
        }

        .preset-button:hover {
            background: rgba(99, 102, 241, 1);
        }

        .preset-button.active {
            background: #6366f1;
            box-shadow: 0 0 0 2px rgba(99, 102, 241, 0.5);
            animation: pulse 1s infinite;
        }

        .team-display {
            background: linear-gradient(135deg, rgba(59, 130, 246, 0.2), rgba(59, 130, 246, 0.1)); /* Blue background */
            border: 1px solid rgba(59, 130, 246, 0.3); /* Blue border */
            padding: 1.5rem;
            border-radius: 1rem;
            margin-bottom: 1.5rem;
            animation: fadeIn 1.2s ease-in-out;
        }

        .team-logo {
            width: 100px;
            height: 100px;
            object-fit: contain;
            margin: 0 auto 0.75rem;
            border-radius: 0.75rem;
            display: none; /* Hidden by default */
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            background-color: rgba(255, 255, 255, 0.1);
        }

        .progress-indicators {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }

        .progress-dot {
            width: 0.75rem;
            height: 0.75rem;
            border-radius: 50%;
            background: rgba(107, 114, 128, 0.5);
            transition: all 0.3s ease;
        }

        .progress-dot.active {
            background: #3b82f6; /* Blue dot */
            box-shadow: 0 0 10px rgba(59, 130, 246, 0.5); /* Blue glow */
            animation: pulse 1.5s infinite;
        }

        .keyboard-shortcuts {
            position: fixed;
            bottom: 1rem;
            right: 1rem;
            background: var(--keyboard-shortcuts-bg);
            padding: 1rem;
            border-radius: 0.5rem;
            font-size: 0.75rem;
            opacity: 0;
            transition: opacity 0.3s ease;
            color: var(--keyboard-shortcuts-color);
        }

        .keyboard-shortcuts.show {
            opacity: 1;
        }

        .speaker-time-row {
            display: grid;
            grid-template-columns: 1fr 80px 80px;
            gap: 0.75rem;
            align-items: center;
            padding: 0.75rem;
            background: var(--speaker-row-bg);
            border-radius: 0.75rem;
            border: 1px solid var(--border-color);
            text-align: center;
            transition: transform 0.2s ease-in-out, background 0.3s ease;
        }

        .speaker-time-row:hover {
            transform: scale(1.02);
            background: var(--speaker-row-hover-bg);
        }

        .speaker-time-row label {
            text-align: left;
        }
            .timer-container {
                width: 95%;
                padding: 1.5rem;
            }

            .timer-display {
                width: 90%;
                height: 150px;
            }

            .timer-text {
                font-size: 4rem;
            }
        
        /* New Styles for Guide Button and Modal */
        #guideButton {
            position: fixed;
            top: 1rem;
            right: 1rem;
            background: #4a90e2;
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 9999px;
            font-weight: bold;
            cursor: pointer;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s ease-in-out, background 0.2s ease-in-out;
        }

        #guideButton:hover {
            background: #357bd9;
            transform: translateY(-2px);
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1001;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            overflow: auto;
            background-color: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(5px);
            animation: fadeIn 0.3s ease-in-out;
        }

        .modal-content {
            background: var(--container-bg);
            margin: 5% auto;
            padding: 2.5rem;
            border-radius: 1.5rem;
            border: 1px solid var(--border-color);
            width: 90%;
            max-width: 800px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
            position: relative;
            animation: fadeIn 0.5s ease-in-out;
        }
        
        .modal-content h2 {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            text-align: center;
            color: #4a90e2;
        }
        
        .modal-content h3 {
            font-size: 1.5rem;
            font-weight: 700;
            margin-top: 1.5rem;
            margin-bottom: 1rem;
            color: #6366f1;
        }

        .close-button {
            color: var(--text-color);
            position: absolute;
            top: 1rem;
            right: 1.5rem;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
            transition: color 0.2s;
        }

        .close-button:hover, .close-button:focus {
            color: #f56565;
            text-decoration: none;
        }

        .modal-content p, .modal-content ul {
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 1rem;
            text-align: left;
        }
        .modal-content ul {
            list-style-type: disc;
            padding-left: 2rem;
        }
        
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.min.js"></script>
</head>
<body>
    
    <button id="guideButton">Guide</button>

    <div class="timer-container">
        <h1 id="competitionTitle" class="text-3xl font-bold mb-6 text-gray-200 bg-gradient-to-r from-blue-400 to-blue-500 bg-clip-text text-transparent">
            Debate Timer
        </h1>
        
        <div id="vsLogoContainer" class="vs-logo-container">
            <img id="vsTeam1Logo" src="" alt="Team 1 Logo" class="vs-team-logo">
            <span class="vs-text">VS</span>
            <img id="vsTeam2Logo" src="" alt="Team 2 Logo" class="vs-team-logo">
        </div>
        <div id="teamDisplay" class="team-display">
            <img id="currentTeamLogo" src="" alt="Team Logo" class="team-logo">
            <h2 id="currentTeam" class="text-3xl font-bold mb-2 text-blue-300">Team 1</h2>
            <h3 id="currentSpeakerDisplay" class="text-xl font-semibold text-gray-300">Speaker 1</h3>
            
            <div id="progressIndicators" class="progress-indicators">
                <div class="progress-dot active" data-speaker="1"></div>
                <div class="progress-dot" data-speaker="2"></div>
                <div class="progress-dot" data-speaker="3"></div>
                <div class="progress-dot" data-speaker="4"></div>
                <div class="progress-dot" data-speaker="5"></div>
            </div>
        </div>

        <div class="timer-display">
            <div id="statusIndicator" class="status-indicator status-stopped">Ready</div>
            <div id="timer-progress" class="timer-progress"></div>
            <div id="timer-text" class="timer-text tabular-nums">05:00</div>
        </div>
        
        <div class="timer-controls flex flex-wrap justify-center gap-3 mb-8">
            <button id="startButton" class="bg-gradient-to-r from-green-500 to-green-600 hover:from-green-600 hover:to-green-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                ▶ Start
            </button>
            <button id="pauseButton" class="bg-gradient-to-r from-yellow-500 to-yellow-600 hover:from-yellow-600 hover:to-yellow-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                ⏸ Pause
            </button>
            <button id="resetButton" class="bg-gradient-to-r from-red-500 to-red-600 hover:from-red-600 hover:to-red-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                ⏹ Reset
            </button>
            <button id="nextSpeakerButton" class="bg-gradient-to-r from-blue-500 to-blue-600 hover:from-blue-600 hover:to-blue-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                👤 Next Speaker
            </button>
            <button id="switchButton" class="bg-gradient-to-r from-purple-500 to-purple-600 hover:from-purple-600 hover:to-purple-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                🔄 Switch Team
            </button>
        </div>
        
        <div id="timeUpMessage" class="time-up-message">⏰ Time's Up!</div>
        
        <hr id="divider" class="border-gray-600 my-8">

        <div id="settings-section" class="settings-section">
            <h2 class="text-2xl font-bold mb-6 text-center">Timer Configuration</h2>
            
            <div class="mb-6 text-center">
                <button id="themeSwitcher" class="bg-gray-500 hover:bg-gray-600 text-white font-bold py-2 px-4 rounded">
                    Toggle Theme
                </button>
            </div>

            <div class="mb-6">
                <h3 class="text-lg font-semibold mb-3">Quick Presets</h3>
                <div class="preset-grid">
                    <button class="preset-button" data-minutes="3" data-seconds="0">3:00 Opening</button>
                    <button class="preset-button active" data-minutes="5" data-seconds="0">5:00 Standard</button>
                    <button class="preset-button" data-minutes="7" data-seconds="0">7:00 Extended</button>
                    <button class="preset-button" data-minutes="2" data-seconds="0">2:00 Rebuttal</button>
                    <button class="preset-button" data-minutes="4" data-seconds="0">4:00 Summary</button>
                    <button class="preset-button" data-minutes="1" data-seconds="30">1:30 Quick</button>
                </div>
            </div>
            
            <div class="mb-6 text-center">
                <h3 class="text-lg font-semibold mb-3">Debate Configuration</h3>
                <div class="grid grid-cols-2 gap-4 mb-4">
                    <div class="text-center">
                        <label for="numSpeakers" class="block text-sm font-medium mb-2">Speakers per Team</label>
                        <select id="numSpeakers" class="w-full text-center">
                            <option value="3">3 Speakers</option>
                            <option value="4">4 Speakers</option>
                            <option value="5" selected>5 Speakers</option>
                        </select>
                    </div>
                    <div class="text-center">
                        <label for="debateFormat" class="block text-sm font-medium mb-2">Format</label>
                        <select id="debateFormat" class="w-full text-center">
                            <option value="custom" selected>Custom Times</option>
                            <option value="oxford">Oxford Style</option>
                            <option value="parliamentary">Parliamentary</option>
                            <option value="lincoln-douglas">Lincoln-Douglas</option>
                        </select>
                    </div>
                </div>
            </div>

            <div class="mb-6 text-center">
                <h3 class="text-lg font-semibold mb-3">Individual Speaker Times</h3>
                <div id="speakerTimesContainer" class="grid grid-cols-1 gap-3">
                    </div>
            </div>

            <div class="grid grid-cols-1 gap-4 mb-6">
                <div class="text-center">
                    <label for="competitionName" class="block text-sm font-medium mb-2">Competition Name</label>
                    <input type="text" id="competitionName" placeholder="e.g., National Debate Championship" value="" class="text-center">
                </div>
                <div class="text-center">
                    <label for="team1Name" class="block text-sm font-medium mb-2">Team 1 Name</label>
                    <input type="text" id="team1Name" placeholder="e.g., Ananda College Chilaw" value="Team 1" class="text-center">
                </div>
                <div class="text-center">
                    <label for="team1Logo" class="block text-sm font-medium mb-2">Team 1 Logo (Optional)</label>
                    <input type="file" id="team1Logo" accept="image/*" class="w-full p-2">
                </div>
                <div class="text-center">
                    <label for="team2Name" class="block text-sm font-medium mb-2">Team 2 Name</label>
                    <input type="text" id="team2Name" placeholder="e.g., Royal College Colombo" value="Team 2" class="text-center">
                </div>
                <div class="text-center">
                    <label for="team2Logo" class="block text-sm font-medium mb-2">Team 2 Logo (Optional)</label>
                    <input type="file" id="team2Logo" accept="image/*" class="w-full p-2">
                </div>
            </div>

            <div class="flex flex-col items-center justify-center p-4 bg-gray-700 bg-opacity-50 rounded-lg mb-6">
                <label for="timerScaleSlider" class="text-sm font-medium mb-2">Timer Scale</label>
                <input type="range" id="timerScaleSlider" min="0.5" max="1.5" value="1.0" step="0.1" class="w-full">
            </div>

            <div class="grid grid-cols-2 gap-4 mb-6">
                <div class="flex items-center justify-center p-4 bg-gray-700 bg-opacity-50 rounded-lg text-center">
                    <label class="text-sm font-medium mr-3">Sound Alerts</label>
                    <input type="checkbox" id="soundToggle" checked class="h-5 w-5 text-green-500 rounded">
                </div>
                <div class="flex items-center justify-center p-4 bg-gray-700 bg-opacity-50 rounded-lg text-center">
                    <label class="text-sm font-medium mr-3">Visual Warnings</label>
                    <input type="checkbox" id="visualToggle" checked class="h-5 w-5 text-green-500 rounded">
                </div>
            </div>

            <div class="grid grid-cols-2 gap-3">
                <button id="setTimerButton" class="bg-gradient-to-r from-purple-500 to-purple-600 hover:from-purple-600 hover:to-purple-700 text-white font-bold py-3 px-6 rounded-full shadow-lg">
                    ⚙️ Apply Settings
                </button>
            </div>
        </div>
    </div>

    <div id="keyboardShortcuts" class="keyboard-shortcuts">
        <div class="font-semibold mb-2">Keyboard Shortcuts:</div>
        <div>Space: Start/Pause • R: Reset • N: Next Speaker • S: Switch Team</div>
    </div>
    
    <div id="guideModal" class="modal">
        <div class="modal-content">
            <span class="close-button">&times;</span>
            <h2>How to Use This Timer</h2>
            
            <h3>English</h3>
            <h4>Using the Timer</h4>
            <ul>
                <li><strong>Start/Pause:</strong> Click the ▶ button or press the **Spacebar**.</li>
                <li><strong>Reset:</strong> Click the ⏹ button or press **R**. This will reset the timer to the beginning of the current speaker's time.</li>
                <li><strong>Next Speaker:</strong> Click the 👤 button or press **N**. This will advance to the next speaker on the current team.</li>
                <li><strong>Switch Team:</strong> Click the 🔄 button or press **S**. This will switch to the first speaker of the other team.</li>
            </ul>
            <h4>Timer Settings</h4>
            <ul>
                <li><strong>Quick Presets:</strong> Use these buttons to quickly set a common time like 3, 5, or 7 minutes.</li>
                <li><strong>Debate Configuration:</strong> Choose the number of speakers per team and the debate format. Selecting a format will automatically set the speaker times.</li>
                <li><strong>Individual Speaker Times:</strong> You can manually adjust the time for each speaker in minutes and seconds.</li>
                <li>**Team Logos:** Upload an image for each team using the "Team X Logo (Optional)" file inputs.</li>
                <li><strong>Competition & Team Names:</strong> Customize the names of the competition and the two teams.</li>
                <li><strong>Sound/Visual Alerts:</strong> Enable or disable sound alerts and visual flashes when the timer is about to end.</li>
                <li><strong>Apply Settings:</strong> Click the ⚙️ button to save and apply all the changes you've made in the settings.</li>
            </ul>

            <h3>සිංහල</h3>
            <h4>ටයිමරය භාවිතා කරන ආකාරය</h4>
            <ul>
                <li><strong>ආරම්භ කරන්න/නවත්වන්න:</strong> ▶ බොත්තම ක්ලික් කරන්න හෝ **Spacebar** එක ඔබන්න.</li>
                <li><strong>නැවත ආරම්භ කරන්න:</strong> ⏹ බොත්තම ක්ලික් කරන්න හෝ **R** ඔබන්න. මෙය වර්තමාන කථිකයාගේ වේලාවේ ආරම්භයට ටයිමරය නැවත සකසයි.</li>
                <li><strong>ඊළඟ කථිකයා:</strong> 👤 බොත්තම ක්ලික් කරන්න හෝ **N** ඔබන්න. මෙය වත්මන් කණ්ඩායමේ ඊළඟ කථිකයා වෙත යයි.</li>
                <li><strong>කණ්ඩායම මාරු කරන්න:</strong> 🔄 බොත්තම ක්ලික් කරන්න හෝ **S** ඔබන්න. මෙය අනෙක් කණ්ඩායමේ පළමු කථිකයා වෙත මාරු වේ.</li>
            </ul>
            <h4>ටයිමරයේ සැකසුම්</h4>
            <ul>
                <li><strong>වේලා සහ සැකසීම්:</strong> මෙම බොත්තම් භාවිතා කරමින් මිනිත්තු 3, 5, හෝ 7 වැනි පොදු වේලාවක් ඉක්මනින් සකසන්න.</li>
                <li><strong>විවාද සැකසීම්:</strong> එක් කණ්ඩායමකට කථිකයන් සංඛ්‍යාව සහ විවාද ආකෘතිය තෝරන්න. ආකෘතියක් තේරීමෙන් කථිකයාගේ වේලාවන් ස්වයංක්‍රීයව සකසනු ඇත.</li>
                <li><strong>තනි කථිකයාගේ වේලාවන්:</strong> ඔබට සෑම කථිකයෙකුටම විනාඩි සහ තත්පර වලින් වේලාව අතින් සකස් කළ හැක.</li>
                <li>**කණ්ඩායම් ලාංඡන:** "කණ්ඩායම් X ලාංඡනය (විකල්ප)" ගොනු යෙදවුම් භාවිතයෙන් එක් එක් කණ්ඩායම සඳහා රූපයක් උඩුගත කරන්න.</li>
                <li><strong>තරඟ සහ කණ්ඩායම් නම්:</strong> තරඟයේ සහ කණ්ඩායම් දෙකේ නම් වෙනස් කරන්න.</li>
                <li><strong>ශබ්ද/දෘශ්‍ය ඇඟවීම්:</strong> ටයිමරය අවසන් වීමට ආසන්න වූ විට ශබ්ද ඇඟවීම් සහ දෘශ්‍ය දැල්වීම් සක්‍රිය හෝ අක්‍රිය කරන්න.</li>
                <li><strong>සැකසීම් යොදන්න:</strong> සැකසීම් තුළ ඔබ සිදු කළ සියලුම වෙනස්කම් සුරැකීමට සහ යෙදීමට ⚙️ බොත්තම ක්ලික් කරන්න.</li>
            </ul>

            <h3>தமிழ்</h3>
            <h4>டைமரைப் பயன்படுத்துதல்</h4>
            <ul>
                <li><strong>தொடங்கு/இடைநிறுத்து:</strong> ▶ பொத்தானைக் கிளிக் செய்யவும் அல்லது **Spacebar** ஐ அழுத்தவும்.</li>
                <li><strong>மீட்டமை:</strong> ⏹ பொத்தானைக் கிளிக் செய்யவும் அல்லது **R** ஐ அழுத்தவும். இது தற்போதைய பேச்சாளரின் நேரத்தின் தொடக்கத்திற்கு டைமரை மீட்டமைக்கும்.</li>
                <li><strong>அடுத்த பேச்சாளர்:</strong> 👤 பொத்தானைக் கிளிக் செய்யவும் அல்லது **N** ஐ அழுத்தவும். இது தற்போதைய குழுவின் அடுத்த பேச்சாளருக்குச் செல்லும்.</li>
                <li><strong>குழுவை மாற்று:</strong> 🔄 பொத்தானைக் கிளிக் செய்யவும் அல்லது **S** ஐ அழுத்தவும். இது மற்ற குழுவின் முதல் பேச்சாளருக்கு மாறும்.</li>
            </ul>
            <h4>டைமர் அமைப்புகள்</h4>
            <ul>
                <li><strong>விரைவான முன்னமைவுகள்:</strong> இந்த பொத்தான்களைப் பயன்படுத்தி 3, 5 அல்லது 7 நிமிடங்கள் போன்ற பொதுவான நேரத்தை விரைவாக அமைக்கலாம்.</li>
                <li><strong>விவாதக் கட்டமைப்பு:</strong> ஒரு குழுவிற்கு பேச்சாளர்களின் எண்ணிக்கை மற்றும் விவாத வடிவத்தைத் தேர்ந்தெடுக்கவும். ஒரு வடிவத்தைத் தேர்ந்தெடுப்பது பேச்சாளரின் நேரங்களை தானாகவே அமைக்கும்.</li>
                <li><strong>தனிப்பட்ட பேச்சாளர் நேரங்கள்:</strong> ஒவ்வொரு பேச்சாளரின் நேரத்தையும் நிமிடங்கள் மற்றும் வினாடிகளில் கைமுறையாக சரிசெய்யலாம்.</li>
                <li>**குழு சின்னங்கள்:** "குழு X சின்னம் (விரும்பினால்)" கோப்பு உள்ளீடுகளைப் பயன்படுத்தி ஒவ்வொரு குழுவிற்கும் ஒரு படத்தைப் பதிவேற்றவும்.</li>
                <li><strong>போட்டி மற்றும் குழு பெயர்கள்:</strong> போட்டி மற்றும் இரண்டு குழுக்களின் பெயர்களைத் தனிப்பயனாக்கவும்.</li>
                <li><strong>ஒலி/காட்சி எச்சரிக்கைகள்:</strong> டைமர் முடியப் போகும்போது ஒலி எச்சரிக்கைகள் மற்றும் காட்சி ஒளிர்தல்களை இயக்கலாம் அல்லது முடக்கலாம்.</li>
                <li><strong>அமைப்புகளைப் பயன்படுத்து:</strong> அமைப்புகளில் நீங்கள் செய்த அனைத்து மாற்றங்களையும் சேமித்து பயன்படுத்த ⚙️ பொத்தானைக் கிளிக் செய்யவும்.</li>
            </ul>
        </div>
    </div>
    
    <div class="footer w-full text-center text-sm text-gray-400 mt-8 mb-4">
        <p>Developed By ACC Photographic Society (Ananda College Chilaw Photographic Society)</p>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // DOM elements
            const startButton = document.getElementById('startButton');
            const pauseButton = document.getElementById('pauseButton');
            const resetButton = document.getElementById('resetButton');
            const nextSpeakerButton = document.getElementById('nextSpeakerButton');
            const switchButton = document.getElementById('switchButton');
            const setTimerButton = document.getElementById('setTimerButton');
            const timeUpMessage = document.getElementById('timeUpMessage');
            const timerProgress = document.getElementById('timer-progress');
            const timerText = document.getElementById('timer-text');
            const statusIndicator = document.getElementById('statusIndicator');
            const team1NameInput = document.getElementById('team1Name');
            const team2NameInput = document.getElementById('team2Name');
            const team1LogoInput = document.getElementById('team1Logo');
            const team2LogoInput = document.getElementById('team2Logo');
            const currentTeamLogo = document.getElementById('currentTeamLogo');
            // NEW VS LOGO ELEMENTS
            const vsTeam1Logo = document.getElementById('vsTeam1Logo');
            const vsTeam2Logo = document.getElementById('vsTeam2Logo');
            const vsLogoContainer = document.getElementById('vsLogoContainer');
            
            const competitionNameInput = document.getElementById('competitionName');
            const competitionTitle = document.getElementById('competitionTitle');
            const currentTeamDisplay = document.getElementById('currentTeam');
            const currentSpeakerDisplay = document.getElementById('currentSpeakerDisplay');
            const soundToggle = document.getElementById('soundToggle');
            const visualToggle = document.getElementById('visualToggle');
            const keyboardShortcuts = document.getElementById('keyboardShortcuts');
            const presetButtons = document.querySelectorAll('.preset-button');
            const numSpeakersSelect = document.getElementById('numSpeakers');
            const debateFormatSelect = document.getElementById('debateFormat');
            const speakerTimesContainer = document.getElementById('speakerTimesContainer');
            const progressIndicators = document.getElementById('progressIndicators');
            const themeSwitcher = document.getElementById('themeSwitcher');
            const body = document.body;
            
            // Guide Modal elements
            const guideButton = document.getElementById('guideButton');
            const guideModal = document.getElementById('guideModal');
            const closeButton = document.querySelector('.close-button');

            // New timer scale element
            const timerScaleSlider = document.getElementById('timerScaleSlider');

            // Timer state
            let initialTime = 300;
            let totalSeconds = initialTime;
            let timerInterval;
            let isPaused = true;
            let currentTeam = 1;
            let currentSpeaker = 1;
            let soundEnabled = true;
            let visualWarnings = true;
            let numSpeakers = 5;
            let speakerTimes = [300, 300, 300, 300, 300]; // Default 5 minutes each
            let competitionName = 'Debate Timer';
            
            // Logo state variables (store Data URLs)
            let team1LogoURL = '';
            let team2LogoURL = '';

            // Audio setup with Tone.js
            const synth = new Tone.Synth().toDestination();
            
            function playSound(frequency, duration) {
                if (soundEnabled) {
                    synth.triggerAttackRelease(frequency, duration);
                }
            }

            // Debate format presets
            const formatPresets = {
                oxford: {
                    speakers: 4,
                    times: [420, 480, 480, 300] // 7min, 8min, 8min, 5min
                },
                parliamentary: {
                    speakers: 4,
                    times: [360, 480, 480, 240] // 6min, 8min, 8min, 4min
                },
                'lincoln-douglas': {
                    speakers: 3,
                    times: [360, 180, 240] // 6min, 3min, 4min
                }
            };

            // Generate speaker time inputs
            function generateSpeakerInputs() {
                speakerTimesContainer.innerHTML = '';
                
                for (let i = 1; i <= numSpeakers; i++) {
                    const minutes = Math.floor(speakerTimes[i-1] / 60);
                    const seconds = speakerTimes[i-1] % 60;
                    
                    const speakerRow = document.createElement('div');
                    speakerRow.className = 'speaker-time-row';
                    speakerRow.innerHTML = `
                        <label class="text-sm font-medium">Speaker ${i}</label>
                        <input type="number" id="speaker${i}Minutes" value="${minutes}" min="0" max="30" 
                               class="text-center" placeholder="Min" title="Minutes">
                        <input type="number" id="speaker${i}Seconds" value="${seconds}" min="0" max="59" 
                               class="text-center" placeholder="Sec" title="Seconds">
                    `;
                    speakerTimesContainer.appendChild(speakerRow);
                }
            }

            // Update progress indicators based on number of speakers
            function updateProgressIndicators() {
                progressIndicators.innerHTML = '';
                
                for (let i = 1; i <= numSpeakers; i++) {
                    const dot = document.createElement('div');
                    dot.className = `progress-dot ${i === currentSpeaker ? 'active' : ''}`;
                    dot.dataset.speaker = i;
                    progressIndicators.appendChild(dot);
                }
            }

            // Get current speaker time
            function getCurrentSpeakerTime() {
                return speakerTimes[currentSpeaker - 1];
            }
            // Utility functions
            function formatTime(seconds) {
                const minutes = Math.floor(seconds / 60);
                const remainingSeconds = seconds % 60;
                return `${String(minutes).padStart(2, '0')}:${String(remainingSeconds).padStart(2, '0')}`;
            }

            function updateDisplay() {
                timerText.textContent = formatTime(totalSeconds);
                
                const timeElapsed = initialTime - totalSeconds;
                const progressPercentage = timeElapsed / initialTime;
                const progressWidth = (1 - progressPercentage) * 100;
                timerProgress.style.width = `${progressWidth}%`;
                
                // Change color based on time remaining to make it more visible
                if (totalSeconds <= 10 && totalSeconds > 0) {
                    timerProgress.style.backgroundColor = '#C53030'; // Darker red
                    if (visualWarnings) {
                        document.body.classList.add('warning-flash');
                        setTimeout(() => document.body.classList.remove('warning-flash'), 500);
                    }
                } else if (totalSeconds <= 30) {
                    timerProgress.style.backgroundColor = '#DD6B20'; // Darker orange
                } else if (totalSeconds <= 60) {
                    timerProgress.style.backgroundColor = '#D69E2E'; // Darker yellow/orange
                } else {
                    timerProgress.style.backgroundColor = '#2B6CB0'; // Darker blue
                }
            }

            function updateUI() {
                let teamName = `Team ${currentTeam}`;
                
                teamName = currentTeam === 1 && team1NameInput.value.trim() 
                    ? team1NameInput.value.trim() 
                    : currentTeam === 2 && team2NameInput.value.trim() 
                    ? team2NameInput.value.trim() 
                    : teamName;
                competitionName = competitionNameInput.value || 'Debate Timer';
                
                currentTeamDisplay.textContent = teamName;
                currentSpeakerDisplay.textContent = `Speaker ${currentSpeaker}`;
                competitionTitle.textContent = competitionName;
                
                // Update progress dots
                const dots = progressIndicators.querySelectorAll('.progress-dot');
                dots.forEach((dot, index) => {
                    dot.classList.toggle('active', index + 1 === currentSpeaker);
                });
                
                // Logo Logic for large display
                let logoURL = currentTeam === 1 ? team1LogoURL : team2LogoURL;
                
                if (logoURL) {
                    currentTeamLogo.src = logoURL;
                    currentTeamLogo.style.display = 'block';
                } else {
                    currentTeamLogo.src = '';
                    currentTeamLogo.style.display = 'none';
                }

                // NEW: Logo Logic for VS display
                vsTeam1Logo.src = team1LogoURL;
                vsTeam2Logo.src = team2LogoURL;
                
                // Toggle VS container visibility based on whether any logo is present
                if (team1LogoURL || team2LogoURL) {
                    vsLogoContainer.style.display = 'flex';
                } else {
                    vsLogoContainer.style.display = 'none';
                }
            }

            function updateStatus(status) {
                statusIndicator.className = `status-indicator status-${status}`;
                statusIndicator.textContent = status.charAt(0).toUpperCase() + status.slice(1);
            }

            // Timer functions
            function startTimer() {
                if (!isPaused) return;
                isPaused = false;
                updateStatus('running');
                timeUpMessage.classList.remove('show');
                
                timerInterval = setInterval(() => {
                    if (totalSeconds > 0) {
                        totalSeconds--;
                        updateDisplay();

                        // Sound alerts
                        if (soundEnabled) {
                            const halfTime = Math.floor(initialTime / 2);
                            if (totalSeconds === halfTime && initialTime > 120) {
                                playSound("C4", "8n");
                            } else if (totalSeconds === 60) {
                                playSound("G4", "4n");
                            } else if (totalSeconds === 30) {
                                playSound("A4", "8n");
                            } else if (totalSeconds === 10) {
                                playSound("C5", "8n");
                            } else if (totalSeconds <= 5 && totalSeconds > 0) {
                                playSound("E5", "16n");
                            }
                        }
                    } else {
                        clearInterval(timerInterval);
                        updateStatus('stopped');
                        timeUpMessage.classList.add('show');
                        
                        if (soundEnabled) {
                            // Time's up sound sequence
                            playSound("C3", "4n");
                            setTimeout(() => playSound("G3", "4n"), 300);
                            setTimeout(() => playSound("C4", "2n"), 600);
                        }
                    }
                }, 1000);
            }

            function pauseTimer() {
                if (isPaused) return;
                isPaused = true;
                updateStatus('paused');
                clearInterval(timerInterval);
            }

            function resetTimer() {
                pauseTimer();
                initialTime = getCurrentSpeakerTime();
                totalSeconds = initialTime;
                updateStatus('stopped');
                updateDisplay();
                timeUpMessage.classList.remove('show');
            }

            function switchTeam() {
                currentTeam = currentTeam === 1 ? 2 : 1;
                currentSpeaker = 1;
                updateUI();
                resetTimer();
            }

            function nextSpeaker() {
                currentSpeaker = currentSpeaker >= numSpeakers ? 1 : currentSpeaker + 1;
                updateUI();
                resetTimer();
            }

            function setTimer() {
                // Update speaker times from inputs
                for (let i = 1; i <= numSpeakers; i++) {
                    const minutesInput = document.getElementById(`speaker${i}Minutes`);
                    const secondsInput = document.getElementById(`speaker${i}Seconds`);
                    
                    if (minutesInput && secondsInput) {
                        const minutes = parseInt(minutesInput.value) || 0;
                        const seconds = parseInt(secondsInput.value) || 0;
                        
                        if (minutes < 0 || seconds < 0 || seconds >= 60) {
                            alert(`Please enter valid time values for Speaker ${i}!`);
                            return;
                        }
                        
                        speakerTimes[i-1] = (minutes * 60) + seconds;
                    }
                }
                
                resetTimer();
                updateUI();
            }

            // Logo upload handler
            function handleLogoUpload(event, teamNumber) {
                const file = event.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = (e) => {
                        if (teamNumber === 1) {
                            team1LogoURL = e.target.result;
                        } else if (teamNumber === 2) {
                            team2LogoURL = e.target.result;
                        }
                        updateUI();
                    };
                    reader.readAsDataURL(file);
                } else {
                    // Clear logo if file is deselected/canceled
                    if (teamNumber === 1) {
                        team1LogoURL = '';
                    } else if (teamNumber === 2) {
                        team2LogoURL = '';
                    }
                    updateUI();
                }
            }

            // Event listeners
            startButton.addEventListener('click', () => isPaused ? startTimer() : pauseTimer());
            pauseButton.addEventListener('click', pauseTimer);
            resetButton.addEventListener('click', resetTimer);
            nextSpeakerButton.addEventListener('click', nextSpeaker);
            switchButton.addEventListener('click', switchTeam);
            setTimerButton.addEventListener('click', setTimer);
            
            // Logo event listeners
            team1LogoInput.addEventListener('change', (e) => handleLogoUpload(e, 1));
            team2LogoInput.addEventListener('change', (e) => handleLogoUpload(e, 2));

            // Number of speakers change
            numSpeakersSelect.addEventListener('change', (e) => {
                numSpeakers = parseInt(e.target.value);
                
                // Adjust speakerTimes array
                if (numSpeakers > speakerTimes.length) {
                    // Add more speakers with default 5-minute time
                    while (speakerTimes.length < numSpeakers) {
                        speakerTimes.push(300);
                    }
                } else if (numSpeakers < speakerTimes.length) {
                    // Remove excess speakers
                    speakerTimes = speakerTimes.slice(0, numSpeakers);
                }
                
                // Reset to first speaker if current speaker is beyond new range
                if (currentSpeaker > numSpeakers) {
                    currentSpeaker = 1;
                }
                
                generateSpeakerInputs();
                updateProgressIndicators();
                updateUI();
                resetTimer();
            });

            // Debate format change
            debateFormatSelect.addEventListener('change', (e) => {
                const format = e.target.value;
                
                if (format !== 'custom' && formatPresets[format]) {
                    const preset = formatPresets[format];
                    numSpeakers = preset.speakers;
                    speakerTimes = [...preset.times];
                    
                    // Update UI
                    numSpeakersSelect.value = numSpeakers;
                    generateSpeakerInputs();
                    updateProgressIndicators();
                    
                    // Reset current speaker if beyond range
                    if (currentSpeaker > numSpeakers) {
                        currentSpeaker = 1;
                    }
                    
                    updateUI();
                    resetTimer();
                }
            });

            // Preset buttons
            presetButtons.forEach(button => {
                button.addEventListener('click', () => {
                    presetButtons.forEach(b => b.classList.remove('active'));
                    button.classList.add('active');
                    
                    const minutes = parseInt(button.dataset.minutes);
                    const seconds = parseInt(button.dataset.seconds);
                    
                    speakerTimes = speakerTimes.map(() => (minutes * 60) + seconds);
                    generateSpeakerInputs();
                    
                    resetTimer();
                });
            });

            // Keyboard shortcuts
            document.addEventListener('keydown', (e) => {
                if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
                
                switch(e.code) {
                    case 'Space':
                        e.preventDefault();
                        isPaused ? startTimer() : pauseTimer();
                        break;
                    case 'KeyR':
                        e.preventDefault();
                        resetTimer();
                        break;
                    case 'KeyN':
                        e.preventDefault();
                        nextSpeaker();
                        break;
                    case 'KeyS':
                        e.preventDefault();
                        switchTeam();
                        break;
                }
            });

            // Theme switcher functionality
            themeSwitcher.addEventListener('click', () => {
                if (body.classList.contains('light-theme')) {
                    body.classList.remove('light-theme');
                    localStorage.setItem('theme', 'dark');
                } else {
                    body.classList.add('light-theme');
                    localStorage.setItem('theme', 'light');
                }
            });

            // Load theme from localStorage on page load
            const savedTheme = localStorage.getItem('theme');
            if (savedTheme === 'light') {
                body.classList.add('light-theme');
            } else {
                body.classList.remove('light-theme');
            }
            
            // Guide modal functionality
            guideButton.addEventListener('click', () => {
                guideModal.style.display = 'block';
            });

            closeButton.addEventListener('click', () => {
                guideModal.style.display = 'none';
            });
            
            window.addEventListener('click', (event) => {
                if (event.target == guideModal) {
                    guideModal.style.display = 'none';
                }
            });

            // Timer scale functionality
            timerScaleSlider.addEventListener('input', (e) => {
                const scale = parseFloat(e.target.value);
                const timerDisplay = document.querySelector('.timer-display');
                const timerText = document.getElementById('timer-text');

                // Apply transform scale to the entire timer display
                timerDisplay.style.transform = `scale(${scale})`;
                
                // Adjust text size independently for better readability
                timerText.style.fontSize = `${10 * scale}rem`;
            });

            // Initialize
            generateSpeakerInputs();
            updateProgressIndicators();
            updateDisplay();
            updateUI();
            updateStatus('stopped');

            // Show keyboard shortcuts after 3 seconds
            setTimeout(() => {
                keyboardShortcuts.classList.add('show');
                setTimeout(() => keyboardShortcuts.classList.remove('show'), 5000);
            }, 3000);
        });
    </script>
</body>
</html>
