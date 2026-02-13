<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ViralForge - Content Creator Studio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg-primary: #0a0a0a;
            --bg-secondary: #141414;
            --bg-card: #1a1a1a;
            --text-primary: #ffffff;
            --text-secondary: #a0a0a0;
            --accent-primary: #8b5cf6;
            --accent-secondary: #6366f1;
            --accent-gradient: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%);
            --border: #2a2a2a;
            --success: #10b981;
            --shadow: 0 20px 40px rgba(139, 92, 246, 0.15);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Background Animation */
        .bg-gradient {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .bg-gradient::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle at 20% 50%, rgba(139, 92, 246, 0.08) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(99, 102, 241, 0.05) 0%, transparent 50%);
            animation: float 20s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            33% { transform: translate(30px, -30px) rotate(120deg); }
            66% { transform: translate(-20px, 20px) rotate(240deg); }
        }

        /* Container */
        .container {
            position: relative;
            z-index: 1;
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        header {
            text-align: center;
            padding: 40px 0 30px;
        }

        .logo {
            font-size: 2.5rem;
            font-weight: 800;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 8px;
            letter-spacing: -1px;
        }

        .tagline {
            color: var(--text-secondary);
            font-size: 0.95rem;
            font-weight: 500;
        }

        /* Main Card */
        .main-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 24px;
            padding: 24px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
            backdrop-filter: blur(10px);
        }

        /* Niche Selector */
        .niche-section {
            margin-bottom: 24px;
        }

        .label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 12px;
        }

        .niche-select {
            width: 100%;
            padding: 16px 20px;
            font-size: 1rem;
            font-weight: 600;
            color: var(--text-primary);
            background: var(--bg-secondary);
            border: 2px solid var(--border);
            border-radius: 16px;
            cursor: pointer;
            appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='%238b5cf6' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 16px center;
            background-size: 20px;
            transition: all 0.3s ease;
        }

        .niche-select:focus {
            outline: none;
            border-color: var(--accent-primary);
            box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
        }

        /* Generate Button */
        .generate-btn {
            width: 100%;
            padding: 18px 32px;
            font-size: 1.1rem;
            font-weight: 700;
            color: white;
            background: var(--accent-gradient);
            border: none;
            border-radius: 16px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            box-shadow: 0 4px 20px rgba(139, 92, 246, 0.4);
        }

        .generate-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(139, 92, 246, 0.5);
        }

        .generate-btn:active:not(:disabled) {
            transform: translateY(0);
        }

        .generate-btn:disabled {
            opacity: 0.7;
            cursor: not-allowed;
        }

        .btn-text {
            position: relative;
            z-index: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .spinner {
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255, 255, 255, 0.3);
            border-top-color: white;
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
            display: none;
        }

        .generating .spinner {
            display: block;
        }

        .generating .btn-label {
            display: none;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Results Section */
        .results {
            margin-top: 24px;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            display: none;
        }

        .results.show {
            display: block;
            opacity: 1;
            transform: translateY(0);
        }

        .result-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 16px;
            position: relative;
            overflow: hidden;
        }

        .result-card::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            width: 4px;
            height: 100%;
            background: var(--accent-gradient);
        }

        .result-label {
            font-size: 0.75rem;
            font-weight: 700;
            color: var(--accent-primary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .result-content {
            font-size: 1.05rem;
            line-height: 1.5;
            color: var(--text-primary);
            word-wrap: break-word;
        }

        .hook-card .result-content {
            font-size: 1.25rem;
            font-weight: 700;
            line-height: 1.4;
        }

        .hashtags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .hashtag {
            background: rgba(139, 92, 246, 0.1);
            color: var(--accent-primary);
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
            border: 1px solid rgba(139, 92, 246, 0.2);
        }

        /* Copy Button */
        .copy-btn {
            position: absolute;
            top: 16px;
            right: 16px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border);
            color: var(--text-secondary);
            padding: 8px 12px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: all 0.2s ease;
        }

        .copy-btn:hover {
            background: rgba(139, 92, 246, 0.1);
            color: var(--accent-primary);
            border-color: var(--accent-primary);
        }

        .copy-btn.copied {
            background: rgba(16, 185, 129, 0.1);
            color: var(--success);
            border-color: var(--success);
        }

        /* Stats Bar */
        .stats {
            display: flex;
            justify-content: space-around;
            padding: 20px;
            background: var(--bg-secondary);
            border-radius: 16px;
            margin-bottom: 20px;
            border: 1px solid var(--border);
        }

        .stat {
            text-align: center;
        }

        .stat-value {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--accent-primary);
            display: block;
        }

        .stat-label {
            font-size: 0.75rem;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-top: 4px;
        }

        /* Footer */
        footer {
            margin-top: auto;
            padding: 30px 0;
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.85rem;
        }

        .upgrade-banner {
            background: var(--accent-gradient);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 20px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .upgrade-banner:hover {
            transform: scale(1.02);
        }

        .upgrade-text {
            font-weight: 700;
            font-size: 1.1rem;
            margin-bottom: 4px;
        }

        .upgrade-sub {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* Toast Notification */
        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--bg-card);
            color: white;
            padding: 16px 24px;
            border-radius: 12px;
            border: 1px solid var(--border);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 1000;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* Responsive */
        @media (max-width: 480px) {
            .container {
                padding: 16px;
            }
            
            .logo {
                font-size: 2rem;
            }
            
            .main-card {
                padding: 20px;
                border-radius: 20px;
            }
            
            .hook-card .result-content {
                font-size: 1.1rem;
            }
        }

        /* Loading Skeleton */
        .skeleton {
            background: linear-gradient(90deg, var(--bg-secondary) 25%, #2a2a2a 50%, var(--bg-secondary) 75%);
            background-size: 200% 100%;
            animation: loading 1.5s infinite;
            border-radius: 8px;
            height: 20px;
            margin-bottom: 12px;
        }

        @keyframes loading {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }
    </style>
</head>
<body>
    <div class="bg-gradient"></div>
    
    <div class="container">
        <header>
            <h1 class="logo">ViralForge</h1>
            <p class="tagline">Never run out of content ideas again</p>
        </header>

        <div class="stats">
            <div class="stat">
                <span class="stat-value" id="totalIdeas">0</span>
                <div class="stat-label">Total Ideas</div>
            </div>
            <div class="stat">
                <span class="stat-value">6</span>
                <div class="stat-label">Niches</div>
            </div>
            <div class="stat">
                <span class="stat-value">∞</span>
                <div class="stat-label">Possibilities</div>
            </div>
        </div>

        <div class="main-card">
            <div class="niche-section">
                <label class="label">Select Your Niche</label>
                <select class="niche-select" id="nicheSelect">
                    <option value="" disabled selected>Choose a category...</option>
                    <option value="gaming">🎮 Gaming</option>
                    <option value="motivation">💪 Motivation</option>
                    <option value="sad">😢 Sad Quotes</option>
                    <option value="finance">💰 Finance</option>
                    <option value="tech">💻 Tech</option>
                    <option value="love">❤️ Love</option>
                </select>
            </div>

            <button class="generate-btn" id="generateBtn" onclick="generateContent()">
                <span class="btn-text">
                    <span class="spinner"></span>
                    <span class="btn-label">⚡ Generate Viral Content</span>
                </span>
            </button>

            <div class="results" id="results">
                <div class="result-card hook-card">
                    <div class="result-label">🔥 Hook</div>
                    <button class="copy-btn" onclick="copyToClipboard('hook')">📋 Copy</button>
                    <div class="result-content" id="hookText"></div>
                </div>

                <div class="result-card">
                    <div class="result-label">📝 Script (20-30s)</div>
                    <button class="copy-btn" onclick="copyToClipboard('script')">📋 Copy</button>
                    <div class="result-content" id="scriptText"></div>
                </div>

                <div class="result-card">
                    <div class="result-label">🏷️ Hashtags</div>
                    <button class="copy-btn" onclick="copyToClipboard('hashtags')">📋 Copy</button>
                    <div class="hashtags" id="hashtagsText"></div>
                </div>
            </div>
        </div>

        <div class="upgrade-banner" onclick="showUpgrade()">
            <div class="upgrade-text">🚀 Upgrade to Pro</div>
            <div class="upgrade-sub">AI-powered generation + Unlimited daily ideas</div>
        </div>

        <footer>
            <p>Built for creators, by creators 💜</p>
            <p style="margin-top: 8px; opacity: 0.6;">v1.0 • Phase 1</p>
        </footer>
    </div>

    <div class="toast" id="toast">
        <span>✅</span>
        <span id="toastMessage">Copied to clipboard!</span>
    </div>

    <script>
        // Content Database - Expandable structure for backend integration
        const contentDB = {
            gaming: [
                { hook: "This game ruined my sleep schedule...", script: "Show gameplay of an addictive indie game. React to unexpected plot twists. End with 'just one more round' at 3 AM. Keep camera close to face for reactions.", hashtags: ["#GamingLife", "#IndieGame", "#GamerProblems", "#SleepDeprived", "#GamingCommunity"] },
                { hook: "POV: You found the secret ending", script: "Quick montage of failed attempts. Cut to the exact moment of discovery. Slow motion reaction. Text overlay: 'Worth the 47 tries?' ", hashtags: ["#SecretEnding", "#GamingSecrets", "#Speedrun", "#GamingClips", "#EasterEgg"] },
                { hook: "This controller setting changed everything", script: "Split screen: before vs after. Show settings menu. Demonstrate improved aim/controls. 'Try this tonight and thank me later.'", hashtags: ["#GamingTips", "#ControllerSettings", "#ProTips", "#GamingSetup", "#Improvement"] },
                { hook: "When the boss music hits but you're out of potions", script: "Dramatic zoom on health bar. Sweating meme insert. Clutch dodge sequence. Barely win with 1 HP remaining.", hashtags: ["#BossFight", "#GamingMemes", "#CloseCall", "#GamingSkills", "#EpicWin"] },
                { hook: "Games that defined my childhood vs now", script: "Side by side comparison. Nostalgic music for old games. Modern graphics showcase. 'Which era was better? Fight me in comments.'", hashtags: ["#Nostalgia", "#RetroGaming", "#ChildhoodGames", "#GamingEvolution", "#Throwback"] }
            ],
            motivation: [
                { hook: "The version of you that never gave up is watching", script: "Morning routine montage. Mirror pep talk. Workout clips. Desk setup with goals visible. 'Make them proud. Start today.'", hashtags: ["#Motivation", "#SelfImprovement", "#MorningRoutine", "#Discipline", "#SuccessMindset"] },
                { hook: "They told me I couldn't, so I did", script: "Start with doubters' voices (text). Show transformation timeline. Current achievements. 'Your doubt fueled my fire.'", hashtags: ["#ProveThemWrong", "#Transformation", "#SuccessStory", "#Hustle", "#Mindset"] },
                { hook: "The 5AM club isn't about waking up early", script: "Dark room alarm. Coffee pour. Quiet workspace. 'It's about choosing yourself while the world sleeps. 1 hour extra = 15 days/year.'", hashtags: ["#5AMClub", "#Productivity", "#MorningRoutine", "#SuccessHabits", "#Grind"] },
                { hook: "Your comfort zone is a beautiful place, but...", script: "Cozy room shots. Suddenly stand up. Walk out door. Adventure/training montage. '...nothing ever grows there.'", hashtags: ["#ComfortZone", "#GrowthMindset", "#ChallengeYourself", "#PersonalDevelopment", "#Motivational"] },
                { hook: "I was today years old when I realized...", script: "Split screen: old habits vs new mindset. Quick cuts of realizations. 'Success is boring habits repeated daily.'", hashtags: ["#RealTalk", "#SuccessTips", "#LifeAdvice", "#Wisdom", "#DailyHabits"] }
            ],
            sad: [
                { hook: "The 'I'm fine' hit different at 2 AM", script: "Dark room, phone glow. Sad playlist playing. Staring at ceiling. Text messages unsent. 'We good at hiding, aren't we?'", hashtags: ["#LateNightThoughts", "#SadQuotes", "#MentalHealth", "#2AMThoughts", "#Relatable"] },
                { hook: "Some people are seasons, not forever", script: "Empty chair timelapse. Seasons changing outside window. Old photos fading effect. 'And that's okay. They taught you growth.'", hashtags: ["#Healing", "#MovingOn", "#Growth", "#Quotes", "#LifeLessons"] },
                { hook: "The worst feeling? Being replaced", script: "Old spot with new person. Comparison shots. 'You gave them your spot, they gave you memories. Fair trade?'", hashtags: ["#Heartbreak", "#Replacement", "#SadTruth", "#Feelings", "#DeepQuotes"] },
                { hook: "I miss who I was before I knew loss", script: "Childhood photos vs now. Innocent smile comparison. 'But I don't miss the lessons pain taught me.'", hashtags: ["#Nostalgia", "#Growth", "#PainToPower", "#SelfReflection", "#DeepThoughts"] },
                { hook: "The messages I never sent, part 47", script: "Typing... deleting... typing. Close up of thumbs hovering. 'Some words are meant for the void, not them.'", hashtags: ["#UnsentMessages", "#Heartbreak", "#ToxicRelationships", "#LettingGo", "#Emotional"] }
            ],
            finance: [
                { hook: "I saved $10K in 6 months doing this...", script: "Bank account screenshot (blurred). Budget app tour. 'No, I didn't stop buying coffee. I stopped buying approval.'", hashtags: ["#MoneyTips", "#SavingsChallenge", "#PersonalFinance", "#FinancialFreedom", "#Budgeting"] },
                { hook: "Poor vs Rich mindset in 60 seconds", script: "Split screen scenarios. Same situation, different reactions. 'Your bank account reflects your beliefs, not just your income.'", hashtags: ["#MoneyMindset", "#WealthBuilding", "#FinancialLiteracy", "#RichDadPoorDad", "#Investing"] },
                { hook: "The 50/30/20 rule is outdated", script: "Old pie chart vs new strategy. 'In this economy? Try 60/20/20. Needs/Savings/Wants. Housing is eating budgets alive.'", hashtags: ["#BudgetingTips", "#MoneyManagement", "#GenZFinance", "#EconomicReality", "#SmartMoney"] },
                { hook: "Passive income that actually works in 2024", script: "Realistic earnings screenshots. Not Lambo promises. 'Start with $10, not $10K. Consistency > Virality.'", hashtags: ["#PassiveIncome", "#SideHustle", "#MakeMoneyOnline", "#FinancialTips", "#Wealth"] },
                { hook: "Why your tax refund is actually bad", script: "Calculator app. Interest calculations. 'You gave the government an interest-free loan. Adjust your W4.'", hashtags: ["#TaxTips", "#MoneySmart", "#PersonalFinance", "#Adulting", "#FinancialEducation"] }
            ],
            tech: [
                { hook: "iPhone settings you need to change NOW", script: "Screen recording. Privacy settings tour. Battery optimization. 'Your phone is spying on you less in 3... 2... 1...'", hashtags: ["#iPhoneTips", "#TechTips", "#Privacy", "#iOS", "#SmartphoneHacks"] },
                { hook: "This AI tool replaced my graphic designer", script: "Before/after designs. Prompt engineering demo. Cost comparison. 'Not replacing humans, multiplying output.'", hashtags: ["#AITools", "#GraphicDesign", "#Productivity", "#TechTrends", "#AI"] },
                { hook: "Coding in 2024: You don't need a degree", script: "Laptop setup. Free resources on screen. GitHub profile. 'My $0 education vs $100K debt. You choose.'", hashtags: ["#CodingLife", "#LearnToCode", "#TechCareers", "#Programming", "#Developer"] },
                { hook: "Why I switched from Mac to Windows after 10 years", script: "Unboxing sequence. Feature comparison. 'It's not about brand loyalty, it's about workflow fit.'", hashtags: ["#TechReview", "#MacVsPC", "#Windows11", "#Productivity", "#TechSetup"] },
                { hook: "The dark mode conspiracy", script: "Battery drain test. Eye strain comparison. 'It doesn't save battery on LCD screens. Stop the myth.'", hashtags: ["#DarkMode", "#TechMyths", "#BatteryLife", "#TechFacts", "#SmartphoneTips"] }
            ],
            love: [
                { hook: "Green flags I ignored that turned red", script: "Photo sequence with color filters. Warning signs explained. 'Love is blind, but hindsight is 20/20.'", hashtags: ["#GreenFlags", "#RedFlags", "#RelationshipAdvice", "#Dating", "#LoveLessons"] },
                { hook: "Date ideas that cost $0 but hit different", script: "Sunset timelapse. Park bench conversations. Stargazing. 'Money buys presence, not connection.'", hashtags: ["#DateIdeas", "#CheapDates", "#RelationshipGoals", "#LoveLanguage", "#QualityTime"] },
                { hook: "The 'ick' is actually your intuition", script: "Close-up reactions to small behaviors. Psychology text overlay. 'Your body knows before your heart admits.'", hashtags: ["#TheIck", "#Intuition", "#DatingTips", "#RelationshipAdvice", "#SelfLove"] },
                { hook: "Texting habits that show they actually care", script: "Screen recordings of good vs bad examples. Response time analysis. 'Consistency > Intensity.'", hashtags: ["#DatingAdvice", "#Texting", "#RelationshipTips", "#ModernDating", "#Communication"] },
                { hook: "POV: You found someone who matches your effort", script: "Split screen efforts. Gift exchanges. Quality time. 'Reciprocal energy hits different. No more 80/20.'", hashtags: ["#HealthyRelationship", "#Reciprocity", "#Love", "#CoupleGoals", "#Relationship"] }
            ]
        };

        // Calculate total ideas
        const totalIdeas = Object.values(contentDB).reduce((acc, arr) => acc + arr.length, 0);
        document.getElementById('totalIdeas').textContent = totalIdeas;

        let currentContent = null;

        function generateContent() {
            const niche = document.getElementById('nicheSelect').value;
            const btn = document.getElementById('generateBtn');
            const results = document.getElementById('results');

            if (!niche) {
                showToast('Please select a niche first!', 'error');
                document.getElementById('nicheSelect').focus();
                return;
            }

            // Loading state
            btn.disabled = true;
            btn.classList.add('generating');
            results.classList.remove('show');

            // Simulate API delay
            setTimeout(() => {
                const ideas = contentDB[niche];
                const randomIdea = ideas[Math.floor(Math.random() * ideas.length)];
                currentContent = randomIdea;

                // Update DOM
                document.getElementById('hookText').textContent = randomIdea.hook;
                document.getElementById('scriptText').textContent = randomIdea.script;
                
                const hashtagsContainer = document.getElementById('hashtagsText');
                hashtagsContainer.innerHTML = randomIdea.hashtags
                    .map(tag => `<span class="hashtag">${tag}</span>`)
                    .join('');

                // Show results with animation
                results.classList.add('show');
                
                // Reset button
                btn.disabled = false;
                btn.classList.remove('generating');
                
                // Track generation (future analytics)
                console.log(`Generated: ${niche} content`);
            }, 1000);
        }

        function copyToClipboard(type) {
            let text = '';
            switch(type) {
                case 'hook':
                    text = currentContent?.hook || '';
                    break;
                case 'script':
                    text = currentContent?.script || '';
                    break;
                case 'hashtags':
                    text = currentContent?.hashtags?.join(' ') || '';
                    break;
            }

            if (text) {
                navigator.clipboard.writeText(text).then(() => {
                    showToast('Copied to clipboard!');
                    
                    // Visual feedback on button
                    const btn = event.target.closest('.copy-btn');
                    const originalHTML = btn.innerHTML;
                    btn.classList.add('copied');
                    btn.innerHTML = '✓ Copied';
                    setTimeout(() => {
                        btn.classList.remove('copied');
                        btn.innerHTML = originalHTML;
                    }, 2000);
                });
            }
        }

        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const toastMessage = document.getElementById('toastMessage');
            
            toastMessage.textContent = message;
            toast.querySelector('span').textContent = type === 'error' ? '⚠️' : '✅';
            
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        function showUpgrade() {
            showToast('Pro version coming soon! 🚀', 'success');
            // Future: Redirect to payment/subscription page
        }

        // Keyboard shortcut
        document.addEventListener('keydown', (e) => {
            if (e.code === 'Space' && e.target.tagName !== 'BUTTON') {
                e.preventDefault();
                generateContent();
            }
        });

        // Future: Add service worker for PWA support
        if ('serviceWorker' in navigator) {
            // navigator.serviceWorker.register('/sw.js');
        }
    </script>
</body>
</html>

