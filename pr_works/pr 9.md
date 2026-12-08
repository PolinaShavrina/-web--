Цель работы
Научиться реализовывать WebSocket, подтверждать результат измерениями и объяснять технические решения.


index.html

<table>
  <tr>
    <td>
      
           <!doctype html>
          <html lang="ru">
          <meta charset="utf-8">
          <title>WebSocket-чат</title>
          <h1>WebSocket-чат</h1>
          <p id="status">Соединение...</p>
          <input id="msg" placeholder="Сообщение" maxlength="2048">
          <button id="send">Отправить</button>
          <ul id="log"></ul>
          
          <script>
            const ws = new WebSocket('ws://127.0.0.1:8080');
            const statusEl = document.querySelector('#status');
            const logEl    = document.querySelector('#log');
          
            function addItem(text, cls) {
              const li = document.createElement('li');
              li.textContent = text;
              if (cls) li.className = cls;
              logEl.append(li);
            }
          
            ws.onopen = () => {
              statusEl.textContent = 'Подключено';
              statusEl.className = 'ok';
            };
          
            ws.onclose = (e) => {
              statusEl.textContent = `Соединение закрыто (code ${e.code})`;
              statusEl.className = 'closed';
            };
          
            ws.onerror = () => {
              statusEl.textContent = 'Ошибка соединения';
              statusEl.className = 'error';
            };
          
            ws.onmessage = (e) => {
              try {
                const data = JSON.parse(e.data);
                const time = new Date(data.ts).toLocaleTimeString();
          
                if (data.type === 'system') {
                  addItem(`[${time}] ${data.text}`, 'system');
                } else if (data.type === 'error') {
                  addItem(`[${time}] ${data.text}`, 'error');
                } else {
                  addItem(`[${time}] Клиент #${data.clientId}: ${data.text}`, 'chat');
                }
              } catch {
                // если пришло не JSON — выводим как есть, но только как текст
                addItem(e.data, 'chat');
              }
            };
          
            document.querySelector('#send').onclick = () => {
              const input = document.querySelector('#msg');
              if (ws.readyState === WebSocket.OPEN && input.value.trim() !== '') {
                ws.send(input.value);
                input.value = '';
              }
            };
          
            // Отправка по Enter
            document.querySelector('#msg').addEventListener('keydown', (e) => {
              if (e.key === 'Enter') document.querySelector('#send').click();
            });
          
            // Корректно закрываем соединение при уходе со страницы
            window.addEventListener('beforeunload', () => ws.close(1000, 'page unload'));
          </script>   
      
    </td>
  </tr>
</table>

 Ответы на контрольные вопросы
Чем WebSocket отличается от HTTP-опроса?
HTTP-опрос (Short/Long Polling) — это отдельные HTTP-запросы; при Short Polling клиент постоянно шлёт запросы, при Long Polling — держит запрос до события. WebSocket после одного HTTP-handshake переходит на постоянное двустороннее соединение: и клиент, и сервер могут отправлять сообщения в любой момент без новых запросов. Это меньше накладных расходов на заголовки и ниже задержка, но сложнее в реализации (свой сервер, безопасность, переподключение).

Когда требуется wss://?
wss:// — WebSocket поверх TLS (аналог https://). Требуется:

когда страница открыта по https:// (браузер блокирует ws:// из защищённого контекста — mixed content);

когда передаются конфиденциальные данные (аутентификация, чат, персональные данные) — нужен шифрованный канал;

в продакшене — всегда, чтобы защититься от перехвата и подмены.

Почему нельзя без проверки вставлять входящие сообщения через innerHTML?
Потому что это XSS-уязвимость: если злоумышленник отправит <img src=x onerror=...> или <script>, браузер исполнит код в контексте вашей страницы, что может привести к краже cookie/токенов, действиям от имени пользователя. Безопасно использовать textContent (как в улучшенном клиенте) или экранировать/санитизировать HTML перед вставкой.

2.9. Выводы
Реализован WebSocket-чат: Node.js-сервер на ws, клиент на стандартном WebSocket. Сообщение из одной вкладки мгновенно появляется в обеих — подтверждено в DevTools → Network → WS → Messages. В отличие от SSE, WebSocket обеспечивает двусторонний обмен, но требует ручной обработки переподключения и внимания к безопасности. Внесены улучшения: проверка Origin, ограничение размера сообщения, heartbeat, структурированные сообщения, close() при уходе со страницы, защита от XSS через textContent.

