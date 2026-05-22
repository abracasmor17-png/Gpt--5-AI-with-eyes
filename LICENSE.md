<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GPT-5 Core AI | Neon Blue</title>
    <style>
        :root {
            /* Colores Neón Eléctricos */
            --neon-blue: #00f0ff;
            --mid-blue: #00aaff;
            --deep-blue: #0044ff;
            --bg-dark: #000000;
            --card-bg: #05080f;
            --border-color: #102a45;
        }

        body {
            margin: 0;
            padding: 0;
            background-color: var(--bg-dark);
            color: #ffffff;
            font-family: '-apple-system', BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .container {
            width: 90%;
            max-width: 600px;
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 40px 30px;
            /* Resplandor neón sutil alrededor de la caja */
            box-shadow: 0 0 30px rgba(0, 240, 255, 0.15), inset 0 0 15px rgba(0, 240, 255, 0.05);
            display: flex;
            flex-direction: column;
            align-items: center;
            position: relative;
        }

        /* --- LOGO DE OPENAI ROTATIVO NEÓN --- */
        .openai-logo {
            position: absolute;
            top: 45px;
            width: 180px;
            height: 180px;
            opacity: 0.18;
            /* Filtro de brillo neón intenso */
            filter: drop-shadow(0 0 25px var(--neon-blue)) drop-shadow(0 0 50px var(--deep-blue));
            animation: rotateLogo 25s linear infinite;
        }

        @keyframes rotateLogo {
            100% { transform: rotate(360deg); }
        }

        /* --- OJOS DE LA IA NEÓN --- */
        .face {
            display: flex;
            gap: 45px;
            margin-bottom: 35px;
            z-index: 2;
        }

        .eye {
            position: relative;
            width: 110px;
            height: 60px;
            background-color: #ffffff;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            /* Brillo neón hacia afuera del ojo */
            box-shadow: 0 0 30px rgba(0, 240, 255, 0.5), 0 0 60px rgba(0, 68, 255, 0.3);
            animation: blink 5s infinite ease-in-out;
        }

        .iris {
            width: 46px;
            height: 46px;
            /* Degradado de negro a azul eléctrico puro */
            background: radial-gradient(circle, #000000 15%, var(--deep-blue) 55%, var(--mid-blue) 85%, var(--neon-blue) 100%);
            border-radius: 50%;
            /* Brillo interno del iris */
            box-shadow: 0 0 20px var(--neon-blue), inset 0 0 10px #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: all 0.3s ease;
        }

        /* Cuando está procesando datos, el neón parpadea intensamente */
        .thinking .iris {
            box-shadow: 0 0 40px #ffffff, 0 0 30px var(--neon-blue), 0 0 60px var(--deep-blue);
            animation: pulse 1.2s infinite alternate;
        }

        .pupil {
            width: 16px;
            height: 16px;
            background-color: #000000;
            border-radius: 50%;
        }

        @keyframes blink {
            0%, 95%, 100% { transform: scaleY(1); }
            97.5% { transform: scaleY(0.01); }
        }

        @keyframes pulse {
            0% { transform: scale(0.95); }
            100% { transform: scale(1.15); }
        }

        /* --- INTERFAZ DE CHAT --- */
        .output-box {
            width: 100%;
            min-height: 110px;
            max-height: 250px;
            overflow-y: auto;
            background: rgba(0, 240, 255, 0.02);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 15px;
            box-sizing: border-box;
            margin-bottom: 25px;
            font-size: 0.95rem;
            line-height: 1.6;
            color: #d1d5db;
            z-index: 2;
        }

        .input-area {
            display: flex;
            width: 100%;
            gap: 12px;
            z-index: 2;
        }

        input {
            flex: 1;
            background: #02050a;
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 14px;
            color: white;
            font-size: 1rem;
            outline: none;
            transition: all 0.3s ease;
        }

        input:focus {
            border-color: var(--neon-blue);
            box-shadow: 0 0 15px rgba(0, 240, 255, 0.3);
        }

        button {
            background: linear-gradient(135deg, var(--deep-blue), var(--mid-blue));
            color: white;
            border: none;
            border-radius: 10px;
            padding: 0 24px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(0, 170, 255, 0.4);
            transition: all 0.2s ease;
        }

        button:hover {
            transform: translateY(-1px);
            box-shadow: 0 0 25px var(--neon-blue);
        }

        button:disabled {
            background: #101a26;
            box-shadow: none;
            cursor: not-allowed;
        }
    </style>
</head>
<body>

    <div class="container" id="aiContainer">
        <!-- Logo OpenAI Neón de fondo -->
        <div class="openai-logo"></div>

        <!-- Ojos Neón -->
        <div class="face">
            <div class="eye"><div class="iris"><div class="pupil"></div></div></div>
            <div class="eye"><div class="iris"><div class="pupil"></div></div></div>
        </div>

        <!-- Caja de Texto -->
        <div class="output-box" id="output">
            Núcleo GPT-5 listo. Escribe tu comando...
        </div>

        <!-- Entrada de comandos -->
        <div class="input-area">
            <input type="text" id="userInput" placeholder="Pregúntale a la IA..." onkeypress="handleKeyPress(event)">
            <button id="sendBtn" onclick="askAI()">ENVIAR</button>
        </div>
    </div>

    <script>
        // Recuerda colocar tu API Key de OpenAI aquí para que responda en vivo
        const OPENAI_API_KEY = "TU_API_KEY_DE_OPENAI_AQUÍ"; 

        async function askAI() {
            const inputField = document.getElementById('userInput');
            const outputBox = document.getElementById('output');
            const container = document.getElementById('aiContainer');
            const sendBtn = document.getElementById('sendBtn');
            const prompt = inputField.value.trim();

            if (!prompt) return;

            outputBox.innerText = "Procesando datos en la red...";
            inputField.value = "";
            container.classList.add('thinking');
            inputField.disabled = true;
            sendBtn.disabled = true;

            try {
                const response = await fetch('https://api.openai.com/v1/chat/completions', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${OPENAI_API_KEY}`
                    },
                    body: JSON.stringify({
                        model: "gpt-4o", 
                        messages: [{ role: "user", content: prompt }]
                    })
                });

                const data = await response.json();
                
                if (data.choices && data.choices[0]) {
                    outputBox.innerText = data.choices[0].message.content;
                } else {
                    outputBox.innerText = "Error: Clave de API no válida o falta de fondos.";
                }

            } catch (error) {
                outputBox.innerText = "Error crítico de conexión con el servidor.";
                console.error(error);
            } finally {
                container.classList.remove('thinking');
                inputField.disabled = false;
                sendBtn.disabled = false;
                inputField.focus();
            }
        }

        function handleKeyPress(event) {
            if (event.key === 'Enter') {
                askAI();
            }
        }
    </script>
</body>
</html>
