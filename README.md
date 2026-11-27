<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#05070d"><meta name="description" content="Kurosaky Training — disciplina, foco e evolução.">
<link rel="manifest" href="manifest.webmanifest"><link rel="icon" href="icon.svg">
<title>Kurosaky Training</title>
<style>
:root{--bg:#05070d;--panel:#0b1220;--panel2:#101a2d;--blue:#087cff;--cyan:#24b8ff;--muted:#91a1b8;--white:#f4f8ff;--line:#19365c;--glow:0 0 22px #087cff35}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 80% -10%,#063b86 0,transparent 36%),radial-gradient(ellipse at 0 45%,#071b38 0,transparent 34%),var(--bg);color:var(--white);font-family:Inter,system-ui,Arial,sans-serif;min-height:100vh}
button{font:inherit;color:inherit;cursor:pointer} .app{max-width:560px;margin:auto;min-height:100vh;padding-bottom:88px}
header{display:flex;justify-content:space-between;align-items:center;padding:18px 18px 10px;position:sticky;top:0;background:#05070de8;backdrop-filter:blur(14px);z-index:5;border-bottom:1px solid #122747}
.brand{font-weight:900;letter-spacing:.7px;font-size:18px}.brand span{color:var(--cyan)}.iconbtn{background:#0d1b30;border:1px solid var(--line);border-radius:12px;padding:9px}
main{padding:16px}.hero{position:relative;overflow:hidden;border:1px solid #15539a;border-radius:22px;min-height:245px;background:linear-gradient(110deg,#050a14 8%,#071b38 62%,#031027);box-shadow:var(--glow);padding:22px}
.hero:before{content:"";position:absolute;width:230px;height:230px;border-radius:50%;right:-52px;top:6px;background:radial-gradient(circle,#087cff7a 0,#0756b755 40%,transparent 70%);filter:blur(5px)}
.hero:after{content:"影";position:absolute;right:22px;top:0;font-size:170px;font-weight:900;color:#1c8fff18;line-height:1}
.kicker{font-size:11px;color:#5fc5ff;letter-spacing:2px;font-weight:800}.hero h1{font-size:29px;line-height:1.05;margin:12px 0 8px;max-width:260px;position:relative;z-index:1}.hero p{color:#b5c6dc;max-width:245px;font-size:13px;line-height:1.5;position:relative;z-index:1}.hero .mini-character{position:absolute;right:-5px;bottom:-8px;width:190px;height:245px;object-fit:contain;object-position:bottom right;filter:drop-shadow(0 0 18px #087cff);opacity:.98;z-index:1;pointer-events:none}.hero h1,.hero p,.hero .kicker{max-width:255px}.hero .primary{position:relative;z-index:2;max-width:245px}
.primary{background:linear-gradient(100deg,#087cff,#0753d7);border:1px solid #35baff;border-radius:14px;padding:14px 16px;font-weight:850;box-shadow:0 5px 22px #087cff40;width:100%;margin-top:12px}
.sectionhead{display:flex;align-items:center;justify-content:space-between;margin:22px 2px 12px}.sectionhead h2{font-size:16px;margin:0}.muted{color:var(--muted);font-size:12px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin-top:14px}.stat,.tile,.card{background:linear-gradient(145deg,#0d192b,#080e19);border:1px solid var(--line);border-radius:16px;padding:13px}.stat b{display:block;font-size:21px;margin-top:5px}.stat small{font-size:11px;color:var(--muted)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}.tile{min-height:92px;text-align:left}.tile .emoji{font-size:23px}.tile b{display:block;margin-top:7px;font-size:13px}.tile small{color:var(--muted)}
.daylist{display:grid;gap:9px}.day{display:flex;align-items:center;gap:12px;text-align:left;width:100%;background:#0b1422;border:1px solid var(--line);border-radius:14px;padding:12px}.day .dayicon{width:42px;height:42px;display:grid;place-items:center;border-radius:12px;background:#082d5b;font-size:21px}.day b{display:block;font-size:13px}.day small{color:var(--muted);font-size:11px}
nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:min(560px,100%);display:grid;grid-template-columns:repeat(4,1fr);background:#060b14f2;backdrop-filter:blur(16px);border-top:1px solid #18365c;padding:8px 8px calc(8px + env(safe-area-inset-bottom));z-index:8}
nav button{background:none;border:0;color:#8393aa;font-size:10px;padding:5px}nav button span{display:block;font-size:20px;margin-bottom:3px}nav button.active{color:#35baff}
.view{display:none}.view.active{display:block}.exercise{display:flex;gap:12px;align-items:center;margin-bottom:9px}.exercise .art{width:76px;height:70px;flex:none;border-radius:12px;background:radial-gradient(circle at 50% 30%,#1264b8,#07162b 68%);display:grid;place-items:center;font-size:33px;border:1px solid #1b5791}.exercise h3{font-size:13px;margin:0 0 4px}.exercise p{font-size:11px;color:var(--muted);margin:0}.tag{display:inline-block;border:1px solid #1c5793;color:#70caff;border-radius:20px;padding:4px 8px;font-size:10px;margin:3px 3px 0 0}
.progressbar{height:8px;border-radius:9px;background:#17263b;overflow:hidden}.progressbar i{display:block;height:100%;background:linear-gradient(90deg,#087cff,#34c5ff);width:0}
.checkrow{display:flex;align-items:center;gap:10px;padding:12px;border-bottom:1px solid #172b46;font-size:13px}.checkrow input{accent-color:#0785ff;width:18px;height:18px}
.timer{font-size:54px;font-weight:900;text-align:center;color:#eaf6ff;text-shadow:0 0 20px #087cff;margin:18px 0}.timerbuttons{display:flex;gap:9px}.timerbuttons button{flex:1;border:1px solid #1c5793;border-radius:12px;background:#0b1b31;padding:12px}
.note{border-left:3px solid #168cff;padding:10px 12px;background:#0b1728;color:#b9cbe0;font-size:12px;line-height:1.5;border-radius:0 10px 10px 0}
input[type=text]{width:100%;background:#081321;border:1px solid var(--line);color:white;border-radius:10px;padding:12px}
footer{text-align:center;color:#63758e;font-size:10px;padding:18px}
</style></head>
<body><div class="app">
<header><div class="brand">KUROSAKY <span>TRAINING</span></div><button class="iconbtn" onclick="show('perfil')" aria-label="Perfil">⚙</button></header>
<main>
<section id="inicio" class="view active">
<div class="hero"><div class="kicker">DISCIPLINA • FOCO • EVOLUÇÃO</div><h1>Não pare.<br><span style="color:#2daeff">Evolua.</span></h1><p>Um passo de cada vez. Treine com técnica, respeite sua recuperação e mantenha a consistência.</p><img class="mini-character" src="mini-ziel.png" alt="Mini Ziel em estilo anime, com dreadlocks pretos e pontas douradas"><button class="primary" onclick="show('treinos')">▶ VER TREINO DE HOJE</button></div>
<div class="stats"><div class="stat"><small>SESSÕES MARCADAS</small><b id="sessions">0</b><small>nesta semana</small></div><div class="stat"><small>EXERCÍCIOS</small><b id="done">0</b><small>concluídos</small></div><div class="stat"><small>SEQUÊNCIA</small><b id="streak">0</b><small>dias ativos</small></div></div>
<div class="sectionhead"><h2>Atalhos</h2><span class="muted">KUROSAKY SYSTEM</span></div><div class="grid2">
<button class="tile" onclick="show('treinos')"><span class="emoji">⚔️</span><b>Minha rotina</b><small>Plano semanal</small></button>
<button class="tile" onclick="show('exercicios')"><span class="emoji">🏋️</span><b>Exercícios</b><small>Movimentos e técnica</small></button>
<button class="tile" onclick="show('progresso')"><span class="emoji">📈</span><b>Meu progresso</b><small>Histórico pessoal</small></button>
<button class="tile" onclick="show('timer')"><span class="emoji">⏱️</span><b>Descanso</b><small>Cronômetro</small></button></div>
<div class="sectionhead"><h2>Semana de treino</h2><span class="muted">Equilíbrio e recuperação</span></div><div class="daylist" id="weekPreview"></div>
<div class="note" style="margin-top:14px">Treino bom não é treino até a exaustão. Faça movimentos controlados, pare se sentir dor e priorize sono, alimentação e recuperação.</div>
</section>
<section id="treinos" class="view"><div class="sectionhead"><h2>Plano semanal</h2><span class="muted">Corpo inteiro</span></div><p class="muted">Três sessões de força, dias leves de recuperação e um dia de descanso completo.</p><div class="daylist" id="weekFull"></div><div id="dayDetail" class="card" style="margin-top:14px;display:none"></div></section>
<section id="exercicios" class="view"><div class="sectionhead"><h2>Biblioteca de movimentos</h2><span class="muted">Técnica primeiro</span></div><div id="exerciseList"></div><div class="note">As ilustrações são referências visuais. Use uma superfície firme e estável; confira a fixação da barra antes de cada uso.</div></section>
<section id="progresso" class="view"><div class="sectionhead"><h2>Meu progresso</h2><span class="muted">Dados salvos neste aparelho</span></div><div class="card"><div class="muted">Exercícios concluídos</div><div style="font-size:34px;font-weight:900;margin:8px 0" id="progressCount">0</div><div class="progressbar"><i id="progressFill"></i></div><p class="muted">Marque os exercícios na sua sessão para acompanhar a consistência.</p></div><div class="sectionhead"><h2>Últimos registros</h2></div><div id="history" class="card muted">Ainda não há sessões concluídas.</div><button class="primary" onclick="resetProgress()">REINICIAR REGISTROS</button></section>
<section id="timer" class="view"><div class="sectionhead"><h2>Cronômetro de descanso</h2><span class="muted">Use entre séries</span></div><div class="card"><div class="muted" style="text-align:center">TEMPO RESTANTE</div><div class="timer" id="clock">01:30</div><div class="timerbuttons"><button onclick="setTimer(60)">60 s</button><button onclick="setTimer(90)">90 s</button><button onclick="setTimer(120)">120 s</button></div><div class="timerbuttons" style="margin-top:10px"><button onclick="startTimer()">▶ Iniciar</button><button onclick="pauseTimer()">Ⅱ Pausar</button><button onclick="resetTimer()">↺ Zerar</button></div></div></section>
<section id="perfil" class="view"><div class="sectionhead"><h2>Perfil Kurosaky</h2></div><div class="card"><div style="font-size:28px">👑</div><h2 style="margin:8px 0">Kurosaky●san</h2><p class="muted">Disciplina sempre.</p><label class="muted">Nome no aplicativo</label><input id="username" type="text" value="Kurosaky●san" onchange="saveName()"><p class="muted" style="margin-top:16px">Equipamentos cadastrados</p><div class="tag">Barra fixa de porta</div><div class="tag">Apoios para flexão</div><div class="tag">Roda abdominal</div><div class="tag">Mochilas (carga ajustável)</div></div><div class="note" style="margin-top:12px">Não use automaticamente toda a carga da mochila. Comece sem peso e só adicione resistência leve quando a técnica estiver sólida e um profissional puder avaliar a execução. Não faça exercícios com barra se a fixação estiver instável.</div></section>
</main><footer>KUROSAKY TRAINING • VERSÃO 2.1 • FEITO PARA EVOLUIR COM SEGURANÇA</footer>
<nav><button class="active" data-view="inicio" onclick="show('inicio')"><span>⌂</span>Início</button><button data-view="treinos" onclick="show('treinos')"><span>⚔</span>Treinos</button><button data-view="progresso" onclick="show('progresso')"><span>↗</span>Progresso</button><button data-view="perfil" onclick="show('perfil')"><span>♙</span>Perfil</button></nav>
</div>
<script>
const plan=[
{day:"SEG",name:"Força A — corpo inteiro",kind:"Força moderada",icon:"💪",items:[["Flexão de braço",2,8,12],["Agachamento livre",2,10,15],["Barra fixa assistida ou livre",2,4,8],["Ponte de glúteos",2,10,15],["Dead bug",2,8,10]]},
{day:"TER",name:"Mobilidade e técnica",kind:"Leve",icon:"🧘",items:[["Mobilidade de ombros",1,8,10],["Mobilidade de quadril",1,8,10],["Bird dog",2,8,10],["Caminhada leve",1,10,20]]},
{day:"QUA",name:"Força B — corpo inteiro",kind:"Força moderada",icon:"⚡",items:[["Flexão inclinada ou normal",2,8,12],["Afundo curto alternado",2,8,10],["Remada com mochila leve",2,10,12],["Elevação de panturrilha",2,12,15],["Prancha",2,15,30]]},
{day:"QUI",name:"Recuperação ativa",kind:"Leve",icon:"🌙",items:[["Caminhada confortável",1,10,20],["Alongamento suave",1,5,8],["Respiração tranquila",1,2,3]]},
{day:"SEX",name:"Força C — corpo inteiro",kind:"Força moderada",icon:"🔥",items:[["Flexão de braço",2,8,12],["Agachamento com pausa",2,10,12],["Barra fixa ou remada",2,4,8],["Stiff sem carga ou mochila leve",2,8,12],["Prancha lateral",2,15,25]]},
{day:"SÁB",name:"Movimento livre",kind:"Opcional leve",icon:"🚶",items:[["Caminhada, bicicleta ou esporte",1,15,30],["Mobilidade geral",1,5,10]]},
{day:"DOM",name:"Descanso completo",kind:"Descanso",icon:"🌌",items:[]}
];
const exercises=[
["Flexão de braço","Peito, ombros e tríceps","🤸","Mãos um pouco além dos ombros, corpo alinhado e descida controlada. Use apoio elevado se precisar."],
["Barra fixa","Costas e braços","🧗","Comece com pegada confortável. Suba sem balançar e desça controlando. Só use se a barra estiver muito bem fixada."],
["Agachamento livre","Pernas e glúteos","🦵","Pés firmes, joelhos acompanhando a direção dos pés e amplitude confortável."],
["Remada com mochila leve","Costas","🎒","Incline o tronco com coluna neutra e puxe a mochila em direção ao quadril. Comece com pouca carga."],
["Ponte de glúteos","Glúteos","🌉","Deitado, pés no chão; eleve o quadril sem arquear excessivamente a lombar."],
["Dead bug","Core","🛡️","Deitado, mova braço e perna opostos mantendo a lombar estável."],
["Prancha","Core","🧱","Apoie antebraços e pés ou joelhos; mantenha o corpo alinhado e respire."],
["Roda abdominal","Core","⭕","Opcional e apenas se já tiver controle do tronco. Faça amplitude curta, sem forçar a lombar; pode pular este exercício."]
];
let state=JSON.parse(localStorage.getItem("kt2")||'{"done":[],"history":[],"name":"Kurosaky●san"}');
function save(){localStorage.setItem("kt2",JSON.stringify(state));renderStats()}
function show(id){document.querySelectorAll(".view").forEach(x=>x.classList.toggle("active",x.id===id));document.querySelectorAll("nav button").forEach(x=>x.classList.toggle("active",x.dataset.view===id));window.scrollTo(0,0);if(id==="treinos")renderWeek();if(id==="exercicios")renderExercises();if(id==="progresso")renderHistory()}
function renderStats(){document.getElementById("done").textContent=state.done.length;document.getElementById("progressCount").textContent=state.done.length;document.getElementById("progressFill").style.width=Math.min(100,state.done.length/30*100)+"%";document.getElementById("sessions").textContent=state.history.length;document.getElementById("streak").textContent=state.history.length}
function renderWeek(){let html=plan.map((p,i)=>`<button class="day" onclick="openDay(${i})"><span class="dayicon">${p.icon}</span><span style="flex:1"><b>${p.day} • ${p.name}</b><small>${p.kind} · ${p.items.length} movimentos</small></span><span>›</span></button>`).join("");document.getElementById("weekFull").innerHTML=html;document.getElementById("weekPreview").innerHTML=plan.slice(0,3).map((p,i)=>`<button class="day" onclick="show('treinos');openDay(${i})"><span class="dayicon">${p.icon}</span><span><b>${p.day} • ${p.name}</b><small>${p.kind}</small></span></button>`).join("")}
function openDay(i){let p=plan[i],el=document.getElementById("dayDetail");el.style.display="block";el.innerHTML=`<div class="kicker">${p.day} / KUROSAKY PROGRAM</div><h2>${p.name}</h2><p class="muted">${p.kind}</p>${p.items.length?p.items.map((x,j)=>`<label class="checkrow"><input type="checkbox" ${state.done.includes(p.day+j)?'checked':''} onchange="toggleDone('${p.day+j}',this.checked)"><span style="flex:1">${x[0]}<br><small class="muted">${x[1]} séries · ${x[2]}–${x[3]} repetições/segundos</small></span></label>`).join(""):'<p class="muted">Hoje é dia de descanso. Recuperar também faz parte do treino.</p>'}<button class="primary" onclick="finishDay('${p.day}')">MARCAR SESSÃO COMO CONCLUÍDA</button>`;el.scrollIntoView({behavior:"smooth",block:"start"})}
function toggleDone(id,on){if(on&&!state.done.includes(id))state.done.push(id);if(!on)state.done=state.done.filter(x=>x!==id);save()}
function finishDay(day){state.history.unshift({day,date:new Date().toLocaleDateString("pt-BR")});state.history=state.history.slice(0,20);save();alert("Sessão registrada! Continue respeitando sua recuperação.");}
function renderExercises(){document.getElementById("exerciseList").innerHTML=exercises.map(e=>`<div class="card exercise"><div class="art">${e[2]}</div><div><h3>${e[0]}</h3><p>${e[1]}</p><details style="margin-top:6px"><summary class="tag">Ver orientação</summary><p style="margin-top:8px">${e[3]}</p></details></div></div>`).join("")}
function renderHistory(){document.getElementById("history").innerHTML=state.history.length?state.history.map(x=>`<p>✓ ${x.day} — ${x.date}</p>`).join(""):"Ainda não há sessões concluídas."}
function resetProgress(){if(confirm("Apagar seus registros deste aparelho?")){state.done=[];state.history=[];save();renderHistory()}}
function saveName(){state.name=document.getElementById("username").value;save()}
let remain=90,interval=null;function paint(){document.getElementById("clock").textContent=String(Math.floor(remain/60)).padStart(2,"0")+":"+String(remain%60).padStart(2,"0")}
function setTimer(s){pauseTimer();remain=s;paint()}function startTimer(){if(interval)return;interval=setInterval(()=>{if(remain>0){remain--;paint()}else{pauseTimer();if(navigator.vibrate)navigator.vibrate([200,100,200]);alert("Descanso concluído!")}},1000)}function pauseTimer(){clearInterval(interval);interval=null}function resetTimer(){pauseTimer();remain=90;paint()}
document.getElementById("username").value=state.name;renderWeek();renderExercises();renderStats();renderHistory();paint();
if("serviceWorker" in navigator)window.addEventListener("load",()=>navigator.serviceWorker.register("sw.js"));
</script></body></html>
