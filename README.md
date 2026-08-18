[index.html](https://github.com/user-attachments/files/31201551/index.html)
taddMessage('📎 Файл: ' + file.name, 'user', { fileName: file.name });
            showTyping();
            await new Promise(r => setTimeout(r, 700));
            removeTyping();
            const reply = getAIResponse('', state.mode, textContent);
            addMessage(reply, 'ai', { fileName: file.name });
            saveHistory();
        };
        reader.readAsText(file);
        fileInput.value = '';
    });

    // ====== ГОЛОС ======
    voiceBtn.addEventListener('click', () => {
        if (!('webkitSpeechRecognition' in window) && !('SpeechRecognition' in window)) {
            alert('Голосовой ввод не поддерживается в этом браузере.');
            return;
        }
        const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (state.recognition) {
            state.recognition.stop();
            state.recognition = null;
            voiceBtn.textContent = '🎤';
            return;
        }
        const recognition = new SR();
        recognition.lang = 'ru-RU';
        recognition.continuous = false;
        recognition.interimResults = false;
        recognition.onstart = () => {
            state.recognition = recognition;
            voiceBtn.textContent = '⏺️';
        };
        recognition.onresult = (event) => {
            const transcript = event.results[0][0].transcript;
            input.value = transcript;
            voiceBtn.textContent = '🎤';
            state.recognition = null;
            handleSend();
        };
        recognition.onerror = () => {
            voiceBtn.textContent = '🎤';
            state.recognition = null;
        };
        recognition.start();
    });

    // ====== ОЗВУЧКА ======
    window.speakMsg = function(btn) {
        const msgDiv = btn.closest('.message');
        if (!msgDiv) return;
        const text = msgDiv.textContent.replace(/[📋🔄👍👎🔊]/g, '').trim();
        if (!text) return;
        if ('speechSynthesis' in window) {
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = 'ru-RU';
            speechSynthesis.speak(utter);
        }
    };

    // ====== КОПИРОВАТЬ ======
    window.copyMsg = function(btn) {
        const msgDiv = btn.closest('.message');
        if (!msgDiv) return;
        const text = msgDiv.textContent.replace(/[📋🔄👍👎🔊]/g, '').trim();
        navigator.clipboard.writeText(text).then(() => {
            btn.textContent = '✅';
            setTimeout(() => btn.textContent = '📋', 1500);
        });
    };

    // ====== ПЕРЕГЕНЕРАЦИЯ ======
    window.regenerateMsg = function(btn) {
        const msgDiv = btn.closest('.message');
        if (!msgDiv) return;
        const idx = Array.from(chat.children).indexOf(msgDiv);
        // Найдём предыдущее пользовательское сообщение
        let userMsg = '';
        for (let i = idx - 1; i >= 0; i--) {
            if (chat.children[i].classList.contains('user')) {
                userMsg = chat.children[i].textContent.trim();
                break;
            }
        }
        if (!userMsg) return;
        msgDiv.remove();
        showTyping();
        setTimeout(() => {
            removeTyping();
            const reply = getAIResponse(userMsg, state.mode);
            addMessage(reply, 'ai');
            saveHistory();
        }, 600);
    };

    // ====== ОЦЕНКА ======
    window.rateMsg = function(btn, val) {
        btn.textContent = val === 1 ? '✅' : '❌';
        setTimeout(() => {
            btn.textContent = val === 1 ? '👍' : '👎';
        }, 1500);
    };

    // ====== ИСТОРИЯ ======
    function saveHistory() {
        const chatData = {
            id: state.currentChatId,
            title: state.messages.length > 0 ? state.messages[0].text.slice(0, 40) : 'Новый чат',
            messages: state.messages,
            timestamp: Date.now()
        };
        // Обновляем или добавляем
        const existing = state.history.findIndex(h => h.id === state.currentChatId);
        if (existing >= 0) {state.history[existing] = chatData;
        } else {
            stat
