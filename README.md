<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Elimine Vírus do Seu Dispositivo</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: Arial, sans-serif; background: #f7f7f7; color: #222; }
        .container { max-width: 800px; margin: 40px auto; background: #fff; padding: 30px; border-radius: 8px; box-shadow: 0 0 12px #ddd; }
        h1 { color: #007bff; }
        h2 { color: #0056b3; }
        pre { background: #eee; padding: 10px; border-radius: 5px; }
        a.button { display: inline-block; margin: 10px 0; padding: 10px 18px; background: #007bff; color: #fff; border-radius: 5px; text-decoration: none; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Elimine Vírus do Seu Dispositivo</h1>
        <p>Veja dicas e scripts para limpar vírus do seu computador ou celular.</p>
        
        <h2>Para Windows</h2>
        <ul>
            <li>Baixe e rode um antivírus confiável.</li>
            <li>Use o <strong>Windows Defender</strong> para escanear o sistema.</li>
            <li>Use este script para terminar processos suspeitos (salve como <code>remover-virus.bat</code>):</li>
        </ul>
        <pre>
taskkill /F /IM nome_do_virus.exe
del /F /Q "C:\Users\%USERNAME%\AppData\Local\nome_do_virus.exe"
        </pre>
        
        <h2>Para Android</h2>
        <ul>
            <li>Instale apps antivírus como Avast, Kaspersky, etc.</li>
            <li>Desinstale apps desconhecidos nas configurações.</li>
            <li>Limpe cache e dados de aplicativos suspeitos.</li>
        </ul>
        
        <h2>Para iPhone</h2>
        <ul>
            <li>Atualize o sistema do iPhone.</li>
            <li>Remova apps estranhos.</li>
            <li>Restaure o iPhone se necessário.</li>
        </ul>
        
        <h2>Links Úteis</h2>
        <a class="button" href="https://www.microsoft.com/pt-br/windows/comprehensive-security" target="_blank">Windows Defender</a>
        <a class="button" href="https://play.google.com/store/search?q=antivirus&c=apps" target="_blank">Antivírus para Android</a>
        <a class="button" href="https://support.apple.com/pt-br/HT201222" target="_blank">Como restaurar o iPhone</a>
    </div>
</body>
</html>
