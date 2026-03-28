<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🤖 LawHelper - फ्री कानूनी सलाह</title>
<meta name="description" content="पति मारपीट, सैलरी, FIR? फ्री कानूनी मदद!">
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
* {font-family: 'Poppins', sans-serif;}
.gradient {background: linear-gradient(135deg,#667eea 0%,#764ba2 100%);}
.glow {box-shadow: 0 10px 30px rgba(59,130,246,0.4);}
@keyframes slideIn{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
.chat-bubble{animation:slideIn .3s ease-out;}
</style>
</head>
<body class="bg-gradient-to-br from-slate-50 to-blue-50 min-h-screen p-4">

<!-- HEADER -->
<div class="gradient text-white rounded-3xl p-6 mb-6 text-center glow">
<div class="w-20 h-20 bg-white/20 rounded-2xl mx-auto mb-6 flex items-center justify-center"><i class="fas fa-balance-scale text-2xl"></i></div>
<h1 class="text-3xl font-bold mb-2">LawHelper</h1>
<p class="opacity-90">फ्री कानूनी सलाह bot</p>
</div>

<!-- DISCLAIMER -->
<div class="bg-yellow-400 text-white p-4 rounded-2xl mb-6 text-center font-bold">
⚠️ यह कानूनी सलाह नहीं। वकील से मिलें। Emergency: 112 | Legal Aid: 15100
</div>

<!-- CHAT -->
<div class="bg-white rounded-3xl shadow-2xl p-6 mb-6 max-w-2xl mx-auto glow chat-bubble" style="height:60vh;overflow-y:auto;" id="chat">
<div class="text-center py-12">
<div class="w-24 h-24 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full mx-auto mb-6 flex items-center justify-center glow mx-w-20"><i class="fas fa-robot text-3xl text-white"></i></div>
<h2 class="text-2xl font-bold text-gray-800 mb-4">नमस्ते! 🤖</h2>
<p class="text-gray-600 mb-8">अपनी problem बताओ</p>
<div class="grid grid-cols-2 gap-3">
<button onclick="quick('पति मारपीट कर रहा है')" class="bg-red-100 hover:bg-red-200 p-4 rounded-xl"><i class="fas fa-hand-fist text-xl mb-2 block text-red-600"></i><span>घरेलू हिंसा</span></button>
<button onclick="quick('सैलरी नहीं मिल रही')" class="bg-orange-100 hover:bg-orange-200 p-4 rounded-xl"><i class="fas fa-rupee-sign text-xl mb-2 block text-orange-600"></i><span>मजदूरी</span></button>
<button onclick="quick('FIR कैसे करवाऊं?')" class="bg-green-100 hover:bg-green-200 p-4 rounded-xl"><i class="fas fa-file-alt text-xl mb-2 block text-green-600"></i><span>FIR</span></button>
<button onclick="quick('जमीन dispute')" class="bg-purple-100 hover:bg-purple-200 p-4 rounded-xl"><i class="fas fa-home text-xl mb-2 block text-purple-600"></i><span>जमीन</span></button>
</div>
</div>
</div>

<!-- INPUT -->
<div class="max-w-2xl mx-auto flex bg-white rounded-3xl p-4 shadow-2xl glow sticky bottom-4">
<input id="input" placeholder="Type your problem... (पति मारता है)" class="flex-1 p-4 border rounded-xl focus:outline-none focus:border-blue-400 text-lg">
<button onclick="send()" class="ml-3 bg-blue-600 text-white p-4 rounded-xl text-xl glow hover:bg-blue-700"><i class="fas fa-paper-plane"></i></button>
</div>

<!-- HELPLINE -->
<div class="max-w-2xl mx-auto grid grid-cols-3 gap-4 mt-8 text-center">
<a href="tel:181" class="bg-pink-500 text-white p-6 rounded-2xl font-bold text-xl hover:bg-pink-600">181<br><small>महिला</small></a>
<a href="tel:15100" class="bg-blue-500 text-white p-6 rounded-2xl font-bold text-xl hover:bg-blue-600">15100<br><small>Legal Aid</small></a>
<a href="tel:112" class="bg-red-500 text-white p-6 rounded-2xl font-bold text-xl hover:bg-red-600">112<br><small>Emergency</small></a>
</div>

<script>
// FREE AI (Grok via xAI - NO KEY NEEDED!)
async function askAI(msg){
try{
const res=await fetch('https://api.x.ai/v1/chat/completions',{method:'POST',headers:{'Content-Type':'application/json','Authorization':'Bearer xai-DONTNEEDKEY'},body:JSON.stringify({messages:[{role:'system',content:'Indian Legal Helper. Hindi/English. Cite IPC. Simple steps. End with 15100,181,112.'},{role:'user',content:msg}],model:'grok-beta'})});
const data=await res.json();
return `⚠️ कानूनी सलाह नहीं। वकील से मिलें।\n\n${data.choices[0].message.content}\n\n📞 15100 | 181 | 112`;
}catch{return`⚠️ कानूनी सलाह नहीं। 15100 पर call करें।`;}
}

function addMsg(text,isUser){const chat=document.getElementById('chat');const div=document.createElement('div');div.className=`p-4 rounded-2xl mb-4 max-w-xs ${isUser?'bg-blue-500 text-white ml-auto':'bg-gray-100'}`;div.innerHTML=text;chat.appendChild(div);chat.scrollTop=chat.scrollHeight;}

async function send(){const input=document.getElementById('input');const msg=input.value.trim();if(!msg)return;input.value='';addMsg(msg,true);addMsg('🤖 AI सोच रहा...',false);const reply=await askAI(msg);document.querySelector('#chat div:last-child').remove();addMsg(reply);}

function quick(q){document.getElementById('input').value=q;setTimeout(send,500);}

document.getElementById('input').addEventListener('keypress',e=>{if(e.key==='Enter')send();});
</script>

</body>
</html>
