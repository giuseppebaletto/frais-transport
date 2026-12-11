<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>Mon site</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f5f4f0;--panel:#fff;--ink:#1f1f1c;--muted:#6b6a64;--line:#dcdad2;--accent:#c4552d;--accent-ink:#fff;--code-bg:#fbfaf7}
@media (prefers-color-scheme:dark){:root{--bg:#17171a;--panel:#212125;--ink:#ecebe6;--muted:#9a9990;--line:#34343a;--accent:#e8714a;--accent-ink:#17171a;--code-bg:#1b1b1f}}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif}
#app{height:100%;display:flex;flex-direction:column}
button{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:7px 12px;border-radius:7px}
button:hover{border-color:var(--accent)}
button.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent);font-weight:600}
iframe{flex:1;width:100%;border:0;background:#fff;min-height:0}
.adminlink{position:fixed;right:10px;bottom:10px;font-size:12px;color:var(--muted);background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:3px 10px;text-decoration:none;opacity:.6}
.adminlink:hover{opacity:1;color:var(--accent)}
.empty{margin:auto;text-align:center;padding:2rem;max-width:420px}
.empty h1{font-size:24px;margin:0 0 8px}.empty p{color:var(--muted);margin:0}
.login{margin:auto;width:min(360px,92vw);background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:24px}
.login h1{font-size:20px;margin:0 0 4px}.login p{color:var(--muted);margin:0 0 14px;font-size:14px}
.login input{width:100%;font:inherit;padding:9px 11px;border-radius:7px;border:1px solid var(--line);background:var(--bg);color:var(--ink);margin-bottom:10px}
.login .row{display:flex;gap:8px}
.err{color:#d33;font-size:13px;min-height:18px;margin-top:8px}
header{display:flex;align-items:center;gap:8px;padding:10px 14px;border-bottom:1px solid var(--line);background:var(--panel);flex-wrap:wrap}
header h1{font-size:17px;margin:0;margin-right:auto}header h1 span{color:var(--accent)}
.badge{font-size:12px;padding:3px 9px;border-radius:20px;border:1px solid var(--line);color:var(--muted)}
.badge.ok{color:#2a8a4a;border-color:#2a8a4a}.badge.dirty{color:var(--accent);border-color:var(--accent)}
.admin main{flex:1;min-height:0;display:grid;grid-template-columns:1fr 1fr}
.pane{display:flex;flex-direction:column;min-width:0;min-height:0}
.pane+.pane{border-left:1px solid var(--line)}
.bar{display:flex;align-items:center;gap:6px;padding:7px 10px;border-bottom:1px solid var(--line);background:var(--panel)}
.tab{border:0;border-bottom:2px solid transparent;border-radius:0;background:none;padding:4px 10px;font-weight:600;color:var(--muted)}
.tab.active{color:var(--accent);border-bottom-color:var(--accent)}
textarea{flex:1;width:100%;resize:none;border:0;outline:0;padding:12px;background:var(--code-bg);color:var(--ink);font:13.5px/1.55 ui-monospace,"SF Mono",Menlo,Consolas,monospace;tab-size:2;white-space:pre;overflow:auto}
.msg{font-size:13px;color:var(--muted);padding:7px 14px;border-top:1px solid var(--line);background:var(--panel);min-height:32px}
.mt{display:none}
@media (max-width:820px){
 .admin main{grid-template-columns:1fr}.pane+.pane{display:none;border-left:0}
 .admin.prev .pane:first-child{display:none}.admin.prev .pane+.pane{display:flex}.mt{display:inline-block}
}
</style>
</head>
<body>
<div id="app"></div>
<!-- Site actuellement publié : ce bloc est réécrit automatiquement quand tu cliques sur « Publier mon site » -->
<script type="application/json" id="pub">null</script>
<script>
(function(){
 var HASH='d403739344ea5b6ef310ce83205a40003a914b9edfda510b988940415ddf0fe4'; // SHA-256 du code admin
 var FALLBACK=4000685483207374; // empreinte de secours si SHA-256 indisponible
 var DKEY='wf:draft',PKEY='wf:published',SKEY='wf:auth';
 var app=document.getElementById('app');
 var published=null,draft=null,tab='html',timer=null;
 var starter={
  html:'<main>\n  <h1>Bienvenue !</h1>\n  <p>Ceci est mon site. Modifie-le depuis la page administrateur.</p>\n  <button id="btn">Clique-moi</button>\n  <p id="out"></p>\n</main>',
  css:'body{font-family:system-ui,sans-serif;background:#f0ece4;color:#222;display:grid;place-items:center;min-height:100vh;margin:0}\nmain{text-align:center;padding:2rem}\nbutton{padding:.6rem 1.2rem;border:0;border-radius:8px;background:#c4552d;color:#fff;font-size:1rem;cursor:pointer}',
  js:'var n=0;\ndocument.getElementById("btn").onclick=function(){\n  n++;\n  document.getElementById("out").textContent="Clics : "+n;\n};'
 };
 function clone(o){return JSON.parse(JSON.stringify(o))}
 function store(k,v,s){try{(s?sessionStorage:localStorage).setItem(k,v)}catch(e){}}
 function read(k,s){try{return (s?sessionStorage:localStorage).getItem(k)}catch(e){return null}}
 function valid(d){return d&&typeof d.html==='string'}
 function same(a,b){return !!a&&!!b&&a.html===b.html&&a.css===b.css&&a.js===b.js}
 function build(s){
  return '<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>'+
   s.css.replace(/<\/style/gi,'<\\/style')+'</style></head><body>'+s.html+'<script>'+s.js.replace(/<\/script/gi,'<\\/script')+'<\/script></body></html>';
 }
 function frame(s){var f=document.createElement('iframe');f.title='Site';f.setAttribute('sandbox','allow-scripts allow-modals allow-forms allow-popups');f.srcdoc=build(s);return f}

 // Version publiée : la plus récente entre celle intégrée au fichier et celle de ce navigateur
 (function(){
  var emb=null,loc=null;
  try{emb=JSON.parse(document.getElementById('pub').textContent)}catch(e){}
  try{loc=JSON.parse(read(PKEY)||'null')}catch(e){}
  var best=valid(emb)?emb:null;
  if(valid(loc)&&(!best||(loc.t||0)>(best.t||0)))best=loc;
  if(best)published={html:best.html,css:best.css||'',js:best.js||'',t:best.t||0};
 })();

 function route(){
  clearTimeout(timer);
  if(location.hash==='#admin')return read(SKEY,true)==='1'?adminView():loginView();
  visitorView();
 }

 function visitorView(){
  app.className='';app.innerHTML='';
  if(published)app.appendChild(frame(published));
  else app.innerHTML='<div class="empty"><h1>Site bientôt disponible</h1><p>Aucun contenu n’a encore été publié.</p></div>';
  var a=document.createElement('a');a.className='adminlink';a.href='#admin';a.textContent='Admin';app.appendChild(a);
 }

 function fallbackHash(s){
  var h1=0xdeadbeef,h2=0x41c6ce57;
  for(var i=0,ch;i<s.length;i++){ch=s.charCodeAt(i);h1=Math.imul(h1^ch,2654435761);h2=Math.imul(h2^ch,1597334677)}
  h1=Math.imul(h1^(h1>>>16),2246822507)^Math.imul(h2^(h2>>>13),3266489909);
  h2=Math.imul(h2^(h2>>>16),2246822507)^Math.imul(h1^(h1>>>13),3266489909);
  return 4294967296*(2097151&h2)+(h1>>>0);
 }
 async function checkCode(v){
  if(window.crypto&&crypto.subtle){
   var buf=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(v));
   return Array.prototype.map.call(new Uint8Array(buf),function(b){return ('0'+b.toString(16)).slice(-2)}).join('')===HASH;
  }
  return fallbackHash(v)===FALLBACK;
 }

 function loginView(){
  app.className='';
  app.innerHTML='<div class="login"><h1>Espace administrateur</h1><p>Entre le code d’accès.</p>'+
   '<input id="pw" type="password" placeholder="Code d’accès" autocomplete="off" aria-label="Code d’accès">'+
   '<div class="row"><button class="primary" id="go">Entrer</button><button id="back">Retour au site</button></div><div class="err" id="err"></div></div>';
  var pw=document.getElementById('pw');pw.focus();
  async function tryLogin(){
   var err=document.getElementById('err');err.textContent='';
   try{if(await checkCode(pw.value)){store(SKEY,'1',true);adminView()}else{err.textContent='Code incorrect.';pw.select()}}
   catch(e){err.textContent='Vérification impossible.'}
  }
  document.getElementById('go').onclick=tryLogin;
  pw.onkeydown=function(e){if(e.key==='Enter')tryLogin()};
  document.getElementById('back').onclick=function(){location.hash=''};
 }

 function adminView(){
  if(!draft){var d=null;try{d=JSON.parse(read(DKEY)||'null')}catch(e){}draft=valid(d)?d:(published?clone(published):clone(starter))}
  app.className='admin';
  app.innerHTML='<header><h1>Web<span>Forge</span> · administration</h1><span class="badge" id="badge"></span>'+
   '<button class="mt" id="mt">Aperçu</button><button id="view">Voir le site visiteur</button><button id="out">Déconnexion</button>'+
   '<button class="primary" id="pubbtn">Publier mon site</button></header>'+
   '<main><section class="pane"><div class="bar"><button class="tab" data-t="html">HTML</button><button class="tab" data-t="css">CSS</button><button class="tab" data-t="js">JS</button></div>'+
   '<textarea id="code" spellcheck="false" autocapitalize="off" autocomplete="off" aria-label="Éditeur de code"></textarea></section>'+
   '<section class="pane"><div class="bar"><strong>Aperçu en direct</strong></div><div id="pv" style="flex:1;display:flex;min-height:0"></div></section></main>'+
   '<div class="msg" id="msg">Le brouillon est enregistré dans ce navigateur. « Publier » met à jour la page d’accueil et télécharge le fichier à héberger.</div>';
  var code=document.getElementById('code'),pv=document.getElementById('pv'),$=function(i){return document.getElementById(i)};
  function badge(){var b=$('badge'),ok=same(draft,published);b.textContent=!published?'Rien de publié':ok?'À jour ✓':'Modifications non publiées';b.className='badge '+(ok?'ok':'dirty')}
  function preview(){pv.innerHTML='';pv.appendChild(frame(draft))}
  function tabs(){document.querySelectorAll('.tab').forEach(function(t){t.classList.toggle('active',t.dataset.t===tab)});code.value=draft[tab]}
  tabs();preview();badge();
  document.querySelectorAll('.tab').forEach(function(t){t.onclick=function(){tab=t.dataset.t;tabs()}});
  code.oninput=function(){
   draft[tab]=code.value;badge();clearTimeout(timer);
   timer=setTimeout(function(){store(DKEY,JSON.stringify(draft));preview()},400);
  };
  code.onkeydown=function(e){if(e.key==='Tab'){e.preventDefault();var s=code.selectionStart;
   code.value=code.value.slice(0,s)+'  '+code.value.slice(code.selectionEnd);code.selectionStart=code.selectionEnd=s+2;code.oninput()}};
  $('mt').onclick=function(){var p=app.classList.toggle('prev');this.textContent=p?'Code':'Aperçu'};
  $('view').onclick=function(){location.hash=''};
  $('out').onclick=function(){try{sessionStorage.removeItem(SKEY)}catch(e){}location.hash=''};
  $('pubbtn').onclick=function(){publish(badge)};
 }

 function publish(badge){
  var msg=document.getElementById('msg');
  var snap={html:draft.html,css:draft.css,js:draft.js,t:Date.now()};
  store(DKEY,JSON.stringify(draft));
  store(PKEY,JSON.stringify(snap));
  published=snap;badge();
  try{
   var cl=document.documentElement.cloneNode(true);
   cl.querySelector('#app').innerHTML='';
   cl.querySelector('#pub').textContent=JSON.stringify(snap).replace(/</g,'\\u003c');
   var blob=new Blob(['<!DOCTYPE html>\n'+cl.outerHTML],{type:'text/html'});
   var a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='index.html';
   document.body.appendChild(a);a.click();a.remove();
   setTimeout(function(){URL.revokeObjectURL(a.href)},2000);
   msg.textContent='Publié ✓ La page d’accueil est à jour sur cet appareil. Le fichier index.html téléchargé contient ton site : envoie-le sur ton hébergement pour que tout le monde le voie.';
  }catch(e){msg.textContent='Publié sur cet appareil, mais le téléchargement du fichier a échoué.'}
 }

 window.addEventListener('hashchange',route);
 route();
})();
</script>
</body>
</html>
