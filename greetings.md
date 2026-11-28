Welcome to the PCCoding wiki!
to install execute 
this 

```Python
import os, zipfile
base="/mnt/data/PCCoding-1.0.1"
os.makedirs(base,exist_ok=True)
files={
"PCCoding.bat":r'''@echo off
setlocal
title PCCoding 1.0.1
cd /d "%~dp0"
powershell.exe -NoLogo -NoProfile -ExecutionPolicy Bypass -File "%~dp0PCCoding.ps1"
if errorlevel 1 (
 echo.
 echo PCCoding stopped with an error.
 pause
)
''',
"PCCoding.ps1":r'''$ErrorActionPreference = "Stop"
$Root = Split-Path -Parent $MyInvocation.MyCommand.Path
$Settings = Join-Path $Root "settings.ps1"
if (!(Test-Path $Settings)) {
  @('$Model = "qwen3.5:4b"','$Ollama = "http://localhost:11434"','$SD = "http://127.0.0.1:7860"') | Set-Content $Settings -Encoding UTF8
}
. $Settings
$ProgressPreference = "SilentlyContinue"
function Pause-Menu { Write-Host ""; [void](Read-Host "Press ENTER to return to menu") }
function Header {
 Clear-Host
 Write-Host "========================================" -ForegroundColor DarkCyan
 Write-Host "             PCCODING 1.0.1             " -ForegroundColor Cyan
 Write-Host "========================================" -ForegroundColor DarkCyan
 Write-Host "Model: $Model"
}
function Check-Ollama {
 try {
  $null = Invoke-RestMethod -Uri "$Ollama/api/tags" -Method Get -TimeoutSec 5
  return $true
 } catch { return $false }
}
function Ask-AI([string]$Prompt) {
 $payload = @{model=$Model; prompt=$Prompt; stream=$false}
 $json = $payload | ConvertTo-Json -Depth 6
 Write-Host "`nPCCoding is thinking... (large requests can take a while)" -ForegroundColor Yellow
 try {
  $response = Invoke-RestMethod -Uri "$Ollama/api/generate" -Method Post -Body ([Text.Encoding]::UTF8.GetBytes($json)) -ContentType "application/json; charset=utf-8" -TimeoutSec 900
  if ([string]::IsNullOrWhiteSpace([string]$response.response)) { throw "Ollama returned an empty response." }
  return [string]$response.response
 } catch {
  Write-Host "`nOllama request failed: $($_.Exception.Message)" -ForegroundColor Red
  return $null
 }
}
function Chat {
 Write-Host "`nChat mode. Type /back to return."
 while ($true) {
  $q = Read-Host "`nYou"
  if ($q -eq "/back" -or $q -eq "/bye") { break }
  if ([string]::IsNullOrWhiteSpace($q)) { continue }
  $answer = Ask-AI $q
  if ($null -ne $answer) { Write-Host "`nPCCoding:`n$answer" -ForegroundColor Cyan }
 }
}
function Create-Code {
 $task = Read-Host "What should the code do?"
 if ([string]::IsNullOrWhiteSpace($task)) { return }
 $name = Read-Host "File name (without extension)"
 if ([string]::IsNullOrWhiteSpace($name)) { return }
 $ext = Read-Host "Extension (py, js, bat, html, txt...)"
 if ([string]::IsNullOrWhiteSpace($ext)) { return }
 if ($name -match '[\\/:*?"<>|]' -or $ext -match '[\\/:*?"<>|.]') {
  Write-Host "Invalid file name or extension." -ForegroundColor Red; return
 }
 $answer = Ask-AI "Return only complete source code. Do not use Markdown fences. Task: $task"
 if ($null -eq $answer) { return }
 $folder = Join-Path $Root "workspace"
 New-Item -ItemType Directory -Force -Path $folder | Out-Null
 $path = Join-Path $folder "$name.$ext"
 [IO.File]::WriteAllText($path, $answer, [Text.UTF8Encoding]::new($false))
 Write-Host "`nSaved successfully: $path" -ForegroundColor Green
}
function Command-Assistant {
 $task = Read-Host "Describe the Windows task"
 if ([string]::IsNullOrWhiteSpace($task)) { return }
 $answer = Ask-AI "Suggest one safe Windows CMD command for this task. Return only the command, no Markdown. Do not suggest deletion, formatting, registry changes, downloads or privilege escalation. Task: $task"
 if ($null -eq $answer) { return }
 $command = ($answer -split "`r?`n" | Where-Object { $_.Trim() } | Select-Object -First 1).Trim().Trim('`')
 Write-Host "`nSuggested command:`n$command" -ForegroundColor Cyan
 Write-Host "WARNING: Commands can change your PC. Inspect it before approving." -ForegroundColor Yellow
 if ((Read-Host "Type YES to execute, anything else to cancel") -ceq "YES") {
  Write-Host "`nExecuting..." -ForegroundColor Yellow
  cmd.exe /d /c $command
 } else { Write-Host "Cancelled." -ForegroundColor Yellow }
}
function Image-Mode {
 Write-Host "Image generation requires a separate local Stable Diffusion WebUI with --api." -ForegroundColor Yellow
 Write-Host "Expected API: $SD"
 try { $null = Invoke-RestMethod "$SD/sdapi/v1/options" -TimeoutSec 3 } catch {
  Write-Host "Stable Diffusion API is not responding. No image was generated." -ForegroundColor Red
  return
 }
 $prompt = Read-Host "Image prompt"
 if ([string]::IsNullOrWhiteSpace($prompt)) { return }
 $body = @{prompt=$prompt; steps=20; width=512; height=512} | ConvertTo-Json
 Write-Host "Generating image... this may take several minutes." -ForegroundColor Yellow
 try {
  $result = Invoke-RestMethod -Uri "$SD/sdapi/v1/txt2img" -Method Post -Body ([Text.Encoding]::UTF8.GetBytes($body)) -ContentType "application/json" -TimeoutSec 900
  $folder = Join-Path $Root "generated"; New-Item -ItemType Directory -Force $folder | Out-Null
  $file = Join-Path $folder ("image_{0}.png" -f (Get-Date -Format "yyyyMMdd_HHmmss"))
  [IO.File]::WriteAllBytes($file, [Convert]::FromBase64String($result.images[0]))
  Write-Host "Saved: $file" -ForegroundColor Green
 } catch { Write-Host "Image generation failed: $($_.Exception.Message)" -ForegroundColor Red }
}
while ($true) {
 Header
 if (Check-Ollama) { Write-Host "Ollama: ONLINE" -ForegroundColor Green } else { Write-Host "Ollama: OFFLINE" -ForegroundColor Red }
 Write-Host ""
 Write-Host "[1] Chat"
 Write-Host "[2] Code Creator"
 Write-Host "[3] Command Assistant (asks before execution)"
 Write-Host "[4] Local Image Generator"
 Write-Host "[5] Settings"
 Write-Host "[0] Exit"
 $choice = Read-Host "`nSelect an option"
 switch ($choice) {
  "1" { if (Check-Ollama) { Chat } else { Write-Host "Start Ollama and try again." -ForegroundColor Red; Pause-Menu } }
  "2" { if (Check-Ollama) { Create-Code; Pause-Menu } else { Write-Host "Start Ollama and try again." -ForegroundColor Red; Pause-Menu } }
  "3" { if (Check-Ollama) { Command-Assistant; Pause-Menu } else { Write-Host "Start Ollama and try again." -ForegroundColor Red; Pause-Menu } }
  "4" { Image-Mode; Pause-Menu }
  "5" {
   Write-Host "Current model: $Model"
   $newModel = Read-Host "New model name (ENTER to keep current)"
   if (![string]::IsNullOrWhiteSpace($newModel)) {
    $Model = $newModel
    @('$Model = "'+$Model+'"','$Ollama = "'+$Ollama+'"','$SD = "'+$SD+'"') | Set-Content $Settings -Encoding UTF8
   }
   Pause-Menu
  }
  "0" { break }
  default { Write-Host "Invalid option." -ForegroundColor Red; Pause-Menu }
 }
 if ($choice -eq "0") { break }
}
''',
"settings.ps1":r'''$Model = "qwen3.5:4b"
$Ollama = "http://localhost:11434"
$SD = "http://127.0.0.1:7860"
''',
"README.txt":r'''PCCoding 1.0.1 - Bug-fix release
=================================
1. Extract the entire ZIP into a folder.
2. Run PCCoding.bat.
3. Ensure Ollama is running and the model is installed:
   ollama pull qwen3.5:4b

This release shows a thinking message during model generation, handles API errors,
uses a longer timeout, and returns to the menu after operations.

Menus:
1 Chat
2 Code Creator: writes generated source to workspace
3 Command Assistant: requires typing YES before running the suggested CMD command
4 Image Generator: requires AUTOMATIC1111 Stable Diffusion WebUI started with --api
5 Settings

If a request still takes a long time, test Ollama separately:
ollama run qwen3.5:4b
Then enter: Say hello in one sentence.
'''}
for n,c in files.items():
    with open(os.path.join(base,n),"w",encoding="utf-8",newline="\r\n") as f:f.write(c)
zip_path="/mnt/data/PCCoding-1.0.1-FIX.zip"
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for n in files:z.write(os.path.join(base,n),n)
print(zip_path)
```

or if wanna an economic version
 
```Python And HTML
import os, zipfile, textwrap
base="/mnt/data/PCCoding-Web"
os.makedirs(base,exist_ok=True)
html=r'''<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PCCoding — Local AI</title><link rel="stylesheet" href="style.css">
</head>
<body>
<aside class="sidebar" id="sidebar">
  <div class="brand"><div class="logo">PC</div><span>PCCoding</span><button class="icon-btn close" id="closeSidebar" aria-label="Fechar menu">×</button></div>
  <button class="new-chat" id="newChat"><span>＋</span> Novo chat</button>
  <div class="side-label">Workspace</div>
  <button class="side-link active" data-mode="chat">◉ <span>Conversar</span></button>
  <button class="side-link" data-mode="code">⌘ <span>Programar</span></button>
  <button class="side-link" data-mode="commands">▣ <span>Comandos</span></button>
  <button class="side-link" data-mode="images">▧ <span>Imagens</span></button>
  <div class="side-bottom"><div class="status"><i id="statusDot"></i><span id="statusText">Verificando Ollama…</span></div><div class="profile"><div class="avatar">N</div><div><b>PCCoding Local</b><small>Qwen · Ollama</small></div><button class="icon-btn" id="settingsBtn" title="Configurações">⚙</button></div></div>
</aside>
<div class="scrim" id="scrim"></div>
<main class="main">
<header class="topbar"><button class="icon-btn menu" id="openSidebar">☰</button><div class="model-wrap"><span class="model-name">PCCoding</span><span class="model-tag">LOCAL</span></div><button class="icon-btn" id="topSettings" title="Configurações">⚙</button></header>
<section class="conversation" id="conversation">
  <div class="welcome" id="welcome"><div class="welcome-mark">PC</div><h1>O que vamos criar hoje?</h1><p>Seu assistente de programação, executado localmente.</p>
    <div class="suggestions"><button data-prompt="Crie um programa Python que mostre uma janela simples."><b>⌘</b><span><strong>Criar um programa</strong><small>Comece um projeto em Python</small></span></button><button data-prompt="Explique como funciona uma API REST com um exemplo."><b>◇</b><span><strong>Aprender programação</strong><small>Entenda um conceito com exemplos</small></span></button><button data-prompt="Me ajude a resolver um erro no Windows."><b>▣</b><span><strong>Resolver um problema</strong><small>Investigue um erro comigo</small></span></button><button data-prompt="Crie uma página HTML moderna e responsiva."><b>▧</b><span><strong>Construir um site</strong><small>Gere HTML, CSS e JavaScript</small></span></button></div>
  </div><div class="messages" id="messages"></div>
</section>
<footer class="composer-area"><div class="composer"><textarea id="prompt" rows="1" placeholder="Pergunte alguma coisa ao PCCoding…"></textarea><button id="send" class="send" title="Enviar">↑</button></div><div class="footnote">PCCoding pode cometer erros. Confira comandos e códigos antes de executá-los.</div></footer>
</main>
<dialog id="settings"><form method="dialog"><div class="dialog-head"><h2>Configurações</h2><button class="icon-btn">×</button></div><label>Modelo Ollama<input id="modelInput" value="qwen3.5:4b"></label><label>Endereço da API<input id="urlInput" value="http://localhost:11434"></label><p class="hint">O Ollama precisa estar instalado e em execução. A página deve ser aberta pelo mesmo computador.</p><button class="save" id="saveSettings">Salvar configurações</button></form></dialog>
<script src="app.js"></script>
</body></html>'''
css=r'''*{box-sizing:border-box} :root{color-scheme:dark;--bg:#212121;--panel:#171717;--panel2:#2f2f2f;--text:#ececec;--muted:#a1a1aa;--line:#383838;--accent:#10a37f}body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;display:flex;height:100vh;overflow:hidden}button,textarea,input{font:inherit}button{color:inherit;cursor:pointer}.sidebar{width:260px;background:var(--panel);padding:18px 12px;display:flex;flex-direction:column;flex-shrink:0;z-index:5}.brand{display:flex;align-items:center;gap:10px;padding:3px 8px 22px;font-weight:700;font-size:17px}.logo,.welcome-mark{display:grid;place-items:center;background:#e8e8e8;color:#171717;font-weight:800;border-radius:10px;width:30px;height:30px;font-size:12px}.new-chat,.side-link{width:100%;border:1px solid transparent;background:transparent;text-align:left;border-radius:9px;padding:11px 12px;display:flex;gap:11px;align-items:center}.new-chat{border-color:#444;margin-bottom:26px}.new-chat:hover,.side-link:hover,.side-link.active{background:#292929}.side-label{font-size:12px;color:#858585;padding:0 12px 8px}.side-link{color:#c9c9c9}.side-bottom{margin-top:auto}.status{display:flex;align-items:center;gap:9px;padding:12px;font-size:12px;color:var(--muted)}.status i{width:8px;height:8px;border-radius:50%;background:#d6a34b}.status i.online{background:#20b981}.profile{border-top:1px solid var(--line);padding:14px 5px 2px;display:flex;align-items:center;gap:10px}.avatar{width:34px;height:34px;border-radius:50%;background:#49645d;display:grid;place-items:center}.profile b,.profile small{display:block}.profile b{font-size:13px}.profile small{font-size:11px;color:var(--muted)}.profile .icon-btn{margin-left:auto}.main{min-width:0;flex:1;display:flex;flex-direction:column;position:relative}.topbar{height:60px;display:flex;align-items:center;padding:0 22px;border-bottom:1px solid #ffffff0c;gap:12px}.model-wrap{display:flex;align-items:center;gap:9px;font-weight:600}.model-tag{font-size:9px;letter-spacing:.08em;color:#71d9b7;border:1px solid #286451;padding:2px 6px;border-radius:5px}.topbar #topSettings{margin-left:auto}.icon-btn{background:transparent;border:0;color:#aaa;font-size:20px;border-radius:8px;width:36px;height:36px}.icon-btn:hover{background:#333;color:white}.menu,.close{display:none}.conversation{flex:1;overflow:auto;display:flex;flex-direction:column;align-items:center;padding:40px 22px 20px}.welcome{width:min(760px,100%);margin:auto 0;text-align:center;padding-bottom:50px}.welcome-mark{width:48px;height:48px;border-radius:15px;margin:0 auto 20px;font-size:17px}.welcome h1{font-size:30px;letter-spacing:-.04em;margin:0 0 7px}.welcome p{color:var(--muted);margin:0 0 30px}.suggestions{display:grid;grid-template-columns:1fr 1fr;gap:10px;text-align:left}.suggestions button{background:#262626;border:1px solid #3b3b3b;border-radius:13px;padding:14px;display:flex;gap:12px;align-items:flex-start}.suggestions button:hover{background:#303030;border-color:#555}.suggestions button>b{font-size:19px;color:#b8b8b8}.suggestions strong,.suggestions small{display:block}.suggestions strong{font-size:13px}.suggestions small{font-size:12px;color:#999;margin-top:3px}.messages{width:min(790px,100%);display:flex;flex-direction:column;gap:25px}.message{display:flex;gap:13px;align-items:flex-start}.msg-avatar{width:29px;height:29px;flex-shrink:0;border-radius:9px;background:#e6e6e6;color:#171717;display:grid;place-items:center;font-size:10px;font-weight:800}.message.user .msg-avatar{background:#49645d;color:white}.msg-content{min-width:0;white-space:pre-wrap;overflow-wrap:anywhere;padding-top:2px}.message.assistant .msg-content{line-height:1.7}.message pre{white-space:pre;overflow:auto;background:#111;border:1px solid #383838;border-radius:10px;padding:14px;font-size:13px}.composer-area{width:min(820px,calc(100% - 36px));margin:0 auto;padding:12px 0 18px}.composer{display:flex;align-items:flex-end;gap:10px;background:#2f2f2f;border:1px solid #484848;border-radius:18px;padding:10px 11px 10px 17px;box-shadow:0 8px 30px #0002}.composer:focus-within{border-color:#666}.composer textarea{background:transparent;border:0;outline:0;color:white;resize:none;max-height:180px;flex:1;padding:7px 0;line-height:1.5}.composer textarea::placeholder{color:#929292}.send{width:34px;height:34px;border:0;border-radius:11px;background:#eee;color:#171717;font-size:23px;font-weight:700}.send:disabled{opacity:.35;cursor:not-allowed}.footnote{text-align:center;color:#858585;font-size:11px;padding-top:9px}.scrim{display:none}dialog{background:#242424;color:var(--text);border:1px solid #444;border-radius:16px;padding:22px;width:min(440px,calc(100% - 30px));box-shadow:0 20px 80px #0009}dialog::backdrop{background:#0009}.dialog-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}.dialog-head h2{margin:0;font-size:18px}dialog label{display:block;font-size:13px;color:#bbb;margin:14px 0}dialog input{display:block;width:100%;padding:11px;margin-top:7px;background:#171717;border:1px solid #484848;border-radius:8px;color:white;outline:0}.hint{font-size:12px;color:#999}.save{background:#eee;color:#111;border:0;border-radius:9px;padding:10px 15px;font-weight:600}.typing{color:#aaa;font-size:13px}.error{color:#fca5a5}@media(max-width:700px){.sidebar{position:fixed;inset:0 auto 0 0;transform:translateX(-105%);transition:.2s;width:280px}.sidebar.open{transform:translateX(0)}.scrim.show{display:block;position:fixed;inset:0;background:#0009;z-index:4}.menu,.close{display:block}.conversation{padding:25px 16px}.welcome h1{font-size:25px}.suggestions{grid-template-columns:1fr}.topbar{padding:0 12px}.composer-area{width:calc(100% - 24px)}}
'''
js=r'''const $=id=>document.getElementById(id);
let model=localStorage.getItem('pc_model')||'qwen3.5:4b';
let api=localStorage.getItem('pc_api')||'http://localhost:11434';
let busy=false;
const messages=$('messages'), welcome=$('welcome'), promptBox=$('prompt');
$('modelInput').value=model;$('urlInput').value=api;
function addMessage(role,text){const el=document.createElement('div');el.className='message '+role;const av=document.createElement('div');av.className='msg-avatar';av.textContent=role==='user'?'N':'PC';const content=document.createElement('div');content.className='msg-content';content.textContent=text;el.append(av,content);messages.append(el);$('conversation').scrollTop=$('conversation').scrollHeight;return content}
async function check(){try{const r=await fetch(api+'/api/tags');if(!r.ok)throw Error();$('statusDot').classList.add('online');$('statusText').textContent='Ollama conectado'}catch{$('statusDot').classList.remove('online');$('statusText').textContent='Ollama desconectado — verifique a API'}}
async function send(text){text=(text??promptBox.value).trim();if(!text||busy)return;welcome.style.display='none';promptBox.value='';promptBox.style.height='auto';addMessage('user',text);busy=true;$('send').disabled=true;const output=addMessage('assistant','');output.classList.add('typing');output.textContent='PCCoding está pensando…';
try{const response=await fetch(api+'/api/chat',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model,messages:[{role:'user',content:text}],stream:false})});if(!response.ok)throw Error('Ollama respondeu HTTP '+response.status);const data=await response.json();output.classList.remove('typing');output.textContent=data.message?.content||'A IA retornou uma resposta vazia.'}
catch(e){output.classList.remove('typing');output.classList.add('error');output.textContent='Não consegui conectar ao Ollama. Confirme se ele está aberto, se o modelo '+model+' está instalado e se o endereço da API está correto. Detalhe: '+e.message}
finally{busy=false;$('send').disabled=false;promptBox.focus();$('conversation').scrollTop=$('conversation').scrollHeight}}
$('send').addEventListener('click',()=>send());promptBox.addEventListener('keydown',e=>{if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();send()}});
promptBox.addEventListener('input',()=>{promptBox.style.height='auto';promptBox.style.height=Math.min(promptBox.scrollHeight,180)+'px'});
document.querySelectorAll('[data-prompt]').forEach(b=>b.addEventListener('click',()=>send(b.dataset.prompt)));
$('newChat').onclick=()=>{messages.replaceChildren();welcome.style.display='block';promptBox.focus();closeSide()};
function openSide(){$('sidebar').classList.add('open');$('scrim').classList.add('show')}function closeSide(){$('sidebar').classList.remove('open');$('scrim').classList.remove('show')}
$('openSidebar').onclick=openSide;$('closeSidebar').onclick=closeSide;$('scrim').onclick=closeSide;
function openSettings(){$('settings').showModal()}$('settingsBtn').onclick=openSettings;$('topSettings').onclick=openSettings;
$('saveSettings').onclick=e=>{e.preventDefault();model=$('modelInput').value.trim()||'qwen3.5:4b';api=$('urlInput').value.trim().replace(/\/$/,'')||'http://localhost:11434';localStorage.setItem('pc_model',model);localStorage.setItem('pc_api',api);$('settings').close();check()};
document.querySelectorAll('.side-link').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('.side-link').forEach(x=>x.classList.remove('active'));b.classList.add('active');const mode=b.dataset.mode;closeSide();if(mode==='chat'){promptBox.placeholder='Pergunte alguma coisa ao PCCoding…'}else if(mode==='code'){promptBox.placeholder='Descreva o programa que deseja criar…';promptBox.value='Crie um arquivo de código para: '}else if(mode==='commands'){promptBox.placeholder='Descreva a tarefa no Windows; vou sugerir um comando…'}else{promptBox.placeholder='Descreva uma imagem (requer gerador local configurado)…';}}));
check();setInterval(check,15000);
'''
readme=r'''PCCoding Web — interface local para Ollama
1. Instale e abra Ollama.
2. Baixe o modelo: ollama pull qwen3.5:4b
3. Abra terminal nesta pasta e execute:
   python -m http.server 8000
4. Acesse http://localhost:8000
5. Se o navegador bloquear a conexão com Ollama por CORS, configure a variável OLLAMA_ORIGINS para permitir http://localhost:8000 e reinicie o Ollama. No Windows, nas variáveis de ambiente do usuário, defina OLLAMA_ORIGINS=http://localhost:8000 (ou * apenas para teste local).
Nota: esta é uma interface de chat conectada à API /api/chat. Os atalhos de modo ajustam o prompt; execução de comandos e geração de imagens ainda não estão implementadas nesta versão web.
'''
for n,c in [('index.html',html),('style.css',css),('app.js',js),('README.txt',readme)]:
    with open(os.path.join(base,n),'w',encoding='utf-8',newline='\n') as f:f.write(c)
zip_path="/mnt/data/PCCoding-Web.zip"
with zipfile.ZipFile(zip_path,'w',zipfile.ZIP_DEFLATED) as z:
    for n in ['index.html','style.css','app.js','README.txt']:z.write(os.path.join(base,n),n)
print(zip_path)
```
