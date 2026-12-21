# twcheck
Twitch Online - Bot check
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Чистый эфир: проверка накрутки</title>
<style>
:root{color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(900px 500px at 50% -10%,#27306b,transparent),#0d1022;color:#eef0fb;font:16px/1.5 system-ui,sans-serif}
main{max-width:860px;margin:auto;padding:56px 20px;text-align:center}
h1{font-size:clamp(2rem,7vw,3.6rem);line-height:1.1;letter-spacing:-.03em;margin:0 0 12px}
p{color:#9ba2c4;margin:0}
.s{display:flex;gap:8px;margin:32px 0 8px;padding:8px;background:#171b36;border:1px solid #2c3260;border-radius:18px}
.s:focus-within{border-color:#8d91ff;box-shadow:0 0 32px #5b5fe855}
input{flex:1;min-width:0;background:none;border:0;outline:0;color:inherit;font:inherit;padding:0 12px}
button{font:600 16px system-ui;background:#8d91ff;color:#0d1022;border:0;border-radius:12px;padding:14px 24px;cursor:pointer}
#res{text-align:left;margin-top:32px;opacity:0;transform:translateY(12px);transition:.5s;visibility:hidden}
#res.on{opacity:1;transform:none;visibility:visible}
.g{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.c{background:#171b36;border-radius:16px;padding:18px}
.c b{display:block;font-size:2rem;font-variant-numeric:tabular-nums}
.p{margin-top:10px}
.t{height:6px;background:#2a2f55;border-radius:9px;overflow:hidden}
.t i{display:block;height:100%;width:0;background:#8d91ff;transition:width .7s,background .4s}
.r{display:grid;grid-template-columns:1fr 30% 44px;gap:12px;align-items:center;padding:9px 0}
.r span:last-child{text-align:right}
#v{font-size:1.3rem;margin:0 0 12px}
</style>
</head>
<body>
<main>
<h1>Кто реально смотрит стрим?</h1>
<p>Вставь ник или ссылку на Twitch-канал</p>
<form class="s" id="f"><input id="ch" aria-label="Канал" placeholder="ник канала"><button>Проверить</button></form>
<p id="st"></p>
<section id="res">
<div class="g">
<div class="c">Зрители<b id="a">0</b></div>
<div class="c">Писали в чат<b id="b">0</b></div>
<div class="c">Сообщений<b id="m">0</b></div>
<div class="c">Индекс накрутки<b id="k">0</b></div>
</div>
<div class="c p"><h2 id="v"></h2><div class="t"><i id="bar"></i></div><div id="rows"></div>
<p>0 значит подозрений нет, 100 значит максимум. Это оценка по открытым данным, а не доказательство.</p></div>
</section>
</main>
<script>
const $=id=>document.getElementById(id);
const names=['Тихий чат','Однотипные сообщения','Резкие скачки онлайна'];
$('rows').innerHTML=names.map(n=>`<div class="r"><span>${n}</span><div class="t"><i></i></div><span>0%</span></div>`).join('');
let ws,timer,run=0;
const get=async c=>{const t=(await(await fetch('https://decapi.me/twitch/viewercount/'+c)).text()).trim();if(!/^\d+$/.test(t))throw 0;return +t};
const col=x=>x<45?'#5fe0a0':x<70?'#ffd166':'#ff6b81';
function show(v,people,msgs,uniq,hist,done){
  const share=v<100?.25:v<1000?.17:v<10000?.1:.06;
  const quiet=Math.max(0,1-people/(v*share||1));
  const same=msgs>20?Math.max(0,1-uniq/msgs-.2)/.8:0;
  let jump=0;
  for(let i=1;i<hist.length;i++)jump=Math.max(jump,Math.min(1,Math.max(0,Math.abs(hist[i]-hist[i-1])/(hist[i-1]||1)-.15)*3));
  const k=Math.round(Math.min(1,quiet*.75+same*.4+jump*.3)*100);
  $('a').textContent=v.toLocaleString('ru');$('b').textContent=people;$('m').textContent=msgs;
  $('k').textContent=k;$('k').style.color=col(k);
  $('bar').style.width=k+'%';$('bar').style.background=col(k);
  [quiet,same,jump].forEach((x,i)=>{const r=$('rows').children[i],n=Math.round(x*100);r.querySelector('i').style.width=n+'%';r.lastChild.textContent=n+'%'});
  $('v').textContent=!done?'Собираем данные…':k<45?'Похоже на живую аудиторию':k<70?'Есть вопросы':'Сильные признаки накрутки';
  $('res').classList.add('on');
}
$('f').onsubmit=async e=>{
  e.preventDefault();
  const id=++run;
  const c=$('ch').value.trim().toLowerCase().replace(/.*twitch\.tv\//,'').split(/[\/?]/)[0].replace(/\W/g,'');
  clearInterval(timer);if(ws)ws.close();$('res').classList.remove('on');
  if(!c){$('st').textContent='Введи ник канала';return}
  $('st').textContent='Подключаюсь…';
  let v;
  try{v=await get(c)}catch(_){if(id===run)$('st').textContent='Не получилось: стрим не идёт, ник неверный или сервис недоступен';return}
  if(id!==run)return;
  const people=new Set(),texts=new Set(),hist=[v];let msgs=0,sec=0,start;
  ws=new WebSocket('wss://irc-ws.chat.twitch.tv:443');
  ws.onopen=()=>{
    ws.send('NICK justinfan'+Math.floor(Math.random()*80000+1000));ws.send('JOIN #'+c);
    start=Date.now();let next=60;
    timer=setInterval(async()=>{
      sec=Math.floor((Date.now()-start)/1000);
      if(ws.readyState!==1){clearInterval(timer);$('st').textContent='Чат отключился, запусти заново';return}
      if(sec>=next){next+=60;try{v=await get(c);hist.push(v)}catch(_){}}
      if(id!==run)return;
      const done=sec>=600;
      $('st').textContent=done?'Проверка завершена':`Слушаю чат: прошло ${Math.floor(sec/60)} из 10 мин. Не закрывай вкладку`;
      if(sec>=120)show(v,people.size,msgs,texts.size,hist,done);
      if(done){clearInterval(timer);ws.close()}
    },1000);
  };
  ws.onmessage=ev=>{
    if(ev.data.startsWith('PING'))ws.send('PONG :tmi.twitch.tv');
    for(const x of ev.data.matchAll(/^(?:@\S+ )?:(\w+)!\S+ PRIVMSG #\w+ :(.*)$/gm)){
      if(/^(nightbot|streamelements|moobot|streamlabs|fossabot)$/.test(x[1]))continue;
      people.add(x[1]);texts.add(x[2].trim().toLowerCase());msgs++;
    }
  };
};
</script>
</body>
</html>
