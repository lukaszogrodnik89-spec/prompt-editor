<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Prompt Enhancer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }

        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        main {
            padding: 40px;
        }

        .prompt-section {
            margin-bottom: 40px;
        }

        .section-title {
            font-size: 1.5em;
            color: #333;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .input-area {
            position: relative;
            margin-bottom: 20px;
        }

        textarea {
            width: 100%;
            min-height: 150px;
            padding: 20px;
            border: 2px solid #e0e0e0;
            border-radius: 15px;
            font-size: 16px;
            font-family: inherit;
            resize: vertical;
            transition: border-color 0.3s ease;
        }

        textarea:focus {
            outline: none;
            border-color: #667eea;
        }

        .char-count {
            position: absolute;
            bottom: 10px;
            right: 15px;
            font-size: 12px;
            color: #999;
        }

        .button-group {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        button {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .primary-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .primary-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .secondary-btn {
            background: #f5f5f5;
            color: #333;
        }

        .secondary-btn:hover {
            background: #e8e8e8;
        }

        .result-section {
            background: #f9f9f9;
            border-radius: 15px;
            padding: 30px;
            min-height: 200px;
            position: relative;
        }

        .result-placeholder {
            text-align: center;
            color: #999;
            padding: 60px 20px;
        }

        .result-content {
            display: none;
        }

        .result-content.active {
            display: block;
        }

        .refined-prompt {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        .prompt-label {
            font-weight: 600;
            color: #667eea;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .prompt-text {
            color: #333;
            line-height: 1.6;
            white-space: pre-wrap;
        }

        .suggestions {
            margin-top: 20px;
        }

        .suggestion-item {
            background: white;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 10px;
            border-left: 4px solid #667eea;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .suggestion-item:hover {
            transform: translateX(5px);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .loading {
            text-align: center;
            padding: 40px;
        }

        .spinner {
            border: 3px solid #f3f3f3;
            border-top: 3px solid #667eea;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .prompt-templates {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .template-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            border: 2px solid #e0e0e0;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .template-card:hover {
            border-color: #667eea;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .template-title {
            font-weight: 600;
            color: #333;
            margin-bottom: 8px;
        }

        .template-desc {
            font-size: 14px;
            color: #666;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2em;
            }
            
            main {
                padding: 20px;
            }
            
            .button-group {
                flex-direction: column;
            }
            
            button {
                width: 100%;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🚀 AI Prompt Enhancer</h1>
            <p>Transform your prompts into powerful AI instructions</p>
        </header>
        
        <main>
            <section class="prompt-section">
                <h2 class="section-title">
                    <span>✏️</span>
                    Enter Your Prompt
                </h2>
                
                <div class="prompt-templates">
                    <div class="template-card" onclick="useTemplate('creative-writing')">
                        <div class="template-title">Creative Writing</div>
                        <div class="template-desc">Story, poem, or creative content</div>
                    </div>
                    <div class="template-card" onclick="useTemplate('code-assistant')">
                        <div class="template-title">Code Assistant</div>
                        <div class="template-desc">Programming help and debugging</div>
                    </div>
                    <div class="template-card" onclick="useTemplate('analysis')">
                        <div class="template-title">Analysis</div>
                        <div class="template-desc">Data analysis and insights</div>
                    </div>
                    <div class="template-card" onclick="useTemplate('marketing')">
                        <div class="template-title">Marketing</div>
                        <div class="template-desc">Content and campaign ideas</div>
                    </div>
                </div>
                
                <div class="input-area">
                    <textarea 
                        id="promptInput" 
                        placeholder="Type your prompt here... For example: 'Write a story about a time traveler' or 'Help me debug this Python code'"
                    ></textarea>
                    <div class="char-count">
                        <span id="charCount">0</span> / 1000
                    </div>
                </div>
                
                <div class="button-group">
                    <button class="primary-btn" onclick="enhancePrompt()">
                        <span>✨</span>
                        Enhance Prompt
                    </button>
                    <button class="secondary-btn" onclick="clearAll()">
                        <span>🗑️</span>
                        Clear All
                    </button>
                    <button class="secondary-btn" onclick="copyResult()">
                        <span>📋</span>
                        Copy Result
                    </button>
                </div>
            </section>
            
            <section class="result-section">
                <h2 class="section-title">
                    <span>🎯</span>
                    Enhanced Prompt & Suggestions
                </h2>
                
                <div id="resultContainer">
                    <div class="result-placeholder">
                        <p>Your enhanced prompt will appear here</p>
                        <p style="font-size: 14px; margin-top: 10px;">Enter a prompt and click "Enhance Prompt" to get started</p>
                    </div>
                    
                    <div id="loading" class="loading" style="display: none;">
                        <div class="spinner"></div>
                        <p>Enhancing your prompt...</p>
                    </div>
                    
                    <div id="resultContent" class="result-content">
                        <div class="refined-prompt">
                            <div class="prompt-label">
                                <span>🌟</span>
                                Enhanced Prompt
                            </div>
                            <div id="refinedPromptText" class="prompt-text"></div>
                        </div>
                        
                        <div class="suggestions">
                            <div class="prompt-label">
                                <span>💡</span>
                                Additional Suggestions
                            </div>
                            <div id="suggestionsList"></div>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <script>
        // Character counter
        const promptInput = document.getElementById('promptInput');
        const charCount = document.getElementById('charCount');
        
        promptInput.addEventListener('input', function() {
            charCount.textContent = this.value.length;
            if (this.value.length > 1000) {
                this.value = this.value.substring(0, 1000);
                charCount.textContent = 1000;
            }
        });

        // Template suggestions
        const templates = {
            'creative-writing': {
                prompt: "Write a creative story about",
                enhancement: "Write a compelling narrative with vivid descriptions, engaging characters, and a clear plot structure. Include sensory details and emotional depth."
            },
            'code-assistant': {
                prompt: "Help me with this code",
                enhancement: "Provide a detailed code solution with explanations, best practices, error handling, and optimization suggestions. Include comments and documentation."
            },
            'analysis': {
                prompt: "Analyze this data",
                enhancement: "Perform comprehensive data analysis including trends, patterns, correlations, and actionable insights. Provide visualizations and statistical summaries."
            },
            'marketing': {
                prompt: "Create marketing content for",
                enhancement: "Develop targeted marketing content with clear value propositions, audience segmentation, compelling CTAs, and multi-channel distribution strategy."
            }
        };

        function useTemplate(type) {
            const template = templates[type];
            promptInput.value = template.prompt + " ";
            promptInput.focus();
            charCount.textContent = promptInput.value.length;
        }

        function enhancePrompt() {
            const input = promptInput.value.trim();
            
            if (!input) {
                alert('Please enter a prompt first!');
                return;
            }

            showLoading();
            
            // Simulate AI processing
            setTimeout(() => {
                const enhanced = generateEnhancedPrompt(input);
                displayResults(enhanced);
            }, 1500);
        }

        function generateEnhancedPrompt(input) {
            // Simple enhancement logic (in real app, this would call an AI API)
            const enhancements = {
                refined: enhancePromptLogic(input),
                suggestions: generateSuggestions(input)
            };
            
            return enhancements;
        }

        function enhancePromptLogic(prompt) {
            // Add context, clarity, and structure
            let enhanced = prompt;
            
            // Add context if not present
            if (!prompt.toLowerCase().includes('context') && !prompt.toLowerCase().includes('background')) {
                enhanced = "Provide comprehensive context and background information. " + enhanced;
            }
            
            // Add specificity
            if (prompt.length < 50) {
                enhanced += " Include specific examples, detailed explanations, and practical applications.";
            }
            
            // Add structure requests
            if (!prompt.toLowerCase().includes('format') && !prompt.toLowerCase().includes('structure')) {
                enhanced += " Organize the response with clear headings, bullet points, and logical flow.";
            }
            
            // Add quality indicators
            enhanced += " Ensure accuracy, provide credible sources where applicable, and maintain professional quality.";
            
            return enhanced;
        }

        function generateSuggestions(prompt) {
            const suggestions = [];
            const lowerPrompt = prompt.toLowerCase();
            
            if (lowerPrompt.includes('write') || lowerPrompt.includes('story')) {
                suggestions.push("Specify the genre (sci-fi, romance, thriller, etc.) and target audience");
                suggestions.push("Include character development guidelines and plot structure preferences");
                suggestions.push("Request specific tone (humorous, serious, dramatic) and writing style");
            }
            
            if (lowerPrompt.includes('code') || lowerPrompt.includes('programming')) {
                suggestions.push("Specify the programming language and version");
                suggestions.push("Include performance requirements and constraints");
                suggestions.push("Request unit tests and documentation standards");
            }
            
            if (lowerPrompt.includes('analyze') || lowerPrompt.includes('data')) {
                suggestions.push("Define the analysis scope and key metrics to focus on");
                suggestions.push("Specify the time period and data sources");
                suggestions.push("Request visualization types and reporting format");
            }
            
            if (lowerPrompt.includes('marketing') || lowerPrompt.includes('content')) {
                suggestions.push("Define target audience demographics and psychographics");
                suggestions.push("Include brand voice guidelines and messaging framework");
                suggestions.push("Specify distribution channels and campaign objectives");
            }
            
            // General suggestions
            suggestions.push("Add specific output format requirements (length, style, structure)");
            suggestions.push("Include examples of desired quality or similar successful outputs");
            suggestions.push("Specify any constraints or limitations to consider");
            
            return suggestions.slice(0, 3); // Return top 3 most relevant
        }

        function showLoading() {
            document.querySelector('.result-placeholder').style.display = 'none';
            document.getElementById('loading').style.display = 'block';
            document.getElementById('resultContent').classList.remove('active');
        }

        function displayResults(enhanced) {
            document.getElementById('loading').style.display = 'none';
            
            // Display refined prompt
            document.getElementById('refinedPromptText').textContent = enhanced.refined;
            
            // Display suggestions
            const suggestionsList = document.getElementById('suggestionsList');
            suggestionsList.innerHTML = '';
            
            enhanced.suggestions.forEach(suggestion => {
                const item = document.createElement('div');
                item.className = 'suggestion-item';
                item.textContent = suggestion;
                item.onclick = function() {
                    addSuggestionToPrompt(this.textContent);
                };
                suggestionsList.appendChild(item);
            });
            
            document.getElementById('resultContent').classList.add('active');
        }

        function addSuggestionToPrompt(suggestion) {
            promptInput.value += "\n\n" + suggestion;
            promptInput.focus();
            charCount.textContent = promptInput.value.length;
        }

        function clearAll() {
            promptInput.value = '';
            charCount.textContent = '0';
            document.getElementById('resultContent').classList.remove('active');
            document.querySelector('.result-placeholder').style.display = 'block';
            promptInput.focus();
        }

        function copyResult() {
            const refinedText = document.getElementById('refinedPromptText').textContent;
            if (refinedText) {
                navigator.clipboard.writeText(refinedText).then(() => {
                    // Show feedback
                    const copyBtn = document.querySelector('button[onclick="copyResult()"]');
                    const originalText = copyBtn.innerHTML;
                    copyBtn.innerHTML = '<span>✅</span>Copied!';
                    setTimeout(() => {
                        copyBtn.innerHTML = originalText;
                    }, 2000);
                }).catch(err => {
                    alert('Failed to copy text: ' + err);
                });
            } else {
                alert('No result to copy!');
            }
        }

        // Initialize
        promptInput.focus();
    </script>
</body>
</html>
