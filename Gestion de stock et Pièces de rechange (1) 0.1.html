<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gestion de stock et Pièces de rechange</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
:root{--bg:#eceff1;--surf:#fff;--ink:#17262f;--mute:#5b6b75;--line:#c3ccd2;--head:#e4e9ec;--acc:#0e6b8c;--onacc:#fff;--zero:#fbe3e0;--zeroink:#9a2a1c;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10181d;--surf:#18242b;--ink:#e6edf0;--mute:#93a4ad;--line:#33444e;--head:#213039;--acc:#52b7d9;--onacc:#08202a;--zero:#41201c;--zeroink:#f09a8e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#10181d;--surf:#18242b;--ink:#e6edf0;--mute:#93a4ad;--line:#33444e;--head:#213039;--acc:#52b7d9;--onacc:#08202a;--zero:#41201c;--zeroink:#f09a8e;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.4 "IBM Plex Sans",system-ui,sans-serif}
.wrap{max-width:1100px;margin:0 auto;padding:24px 14px 60px}
h1{font-size:clamp(1.5rem,4vw,2.1rem);line-height:1.15;margin:0 0 4px;font-weight:600}
.sub{color:var(--mute);margin:0 0 16px}
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:10px}
input,select,button,textarea{font:inherit;color:inherit}
.bar input[type=search],.bar select{background:var(--surf);border:1px solid var(--line);border-radius:6px;padding:8px 12px;min-width:0}
.bar input[type=search]{flex:1 1 220px}
button{background:var(--surf);border:1px solid var(--line);border-radius:6px;padding:8px 14px;cursor:pointer}
button.main{background:var(--acc);border-color:var(--acc);color:var(--onacc);font-weight:500}
:focus-visible{outline:2px solid var(--acc);outline-offset:-2px}
.sheet{overflow-x:auto;border:1px solid var(--line);border-radius:6px;background:var(--surf)}
table{border-collapse:collapse;width:100%;min-width:1300px}
th,td{border:1px solid var(--line);padding:0;height:44px}
thead th{background:var(--head);font-weight:500;color:var(--mute);height:26px;font-size:.8rem;text-align:center}
thead tr.names th{height:34px;color:var(--ink);font-weight:600;font-size:.9rem;text-align:left;padding:0 8px}
td.rn{background:var(--head);color:var(--mute);text-align:center;width:42px;font-size:.8rem}
td input.c{width:100%;height:100%;border:0;background:transparent;padding:0 8px;min-width:0}
td.ref input{font-family:"IBM Plex Mono",ui-monospace,monospace;font-size:.88rem}
td.ph{width:64px;text-align:center}
td.ph button{border:0;background:transparent;padding:2px;width:100%;height:100%}
td.ph img{width:44px;height:36px;object-fit:cover;border-radius:3px;display:block;margin:0 auto;border:1px solid var(--line)}
td.q{width:150px}
.lb{position:fixed;inset:0;background:rgba(0,0,0,.75);display:flex;align-items:center;justify-content:center;padding:calc(16px + env(safe-area-inset-top,0px)) 16px calc(16px + env(safe-area-inset-bottom,0px));z-index:50}
.lb[hidden]{display:none}
.lbin{background:var(--surf);border-radius:8px;padding:12px;width:min(92vw,720px);max-height:100%;overflow:auto;text-align:center}
.lbin img{max-width:100%;max-height:68vh;border-radius:4px;display:block;margin:0 auto}
.lbc{margin-top:8px;font-weight:600;overflow-wrap:anywhere}
.qw{display:flex;align-items:center;height:100%}
.qw button{border:0;border-radius:0;background:var(--head);width:34px;height:100%;padding:0;font-size:1.1rem}
.qw input{flex:1;min-width:0;width:100%;text-align:center;border:0;background:transparent;font-weight:600;height:100%;-moz-appearance:textfield}
.qw input::-webkit-outer-spin-button,.qw input::-webkit-inner-spin-button{-webkit-appearance:none;margin:0}
td.q.zero{background:var(--zero);color:var(--zeroink)}
td.x{width:104px;text-align:center}
td.x button{border:0;background:transparent;color:var(--mute);font-size:.82rem;padding:4px 6px}
tfoot td{background:var(--head);font-weight:600;padding:0 10px;height:36px}
.empty{padding:28px;text-align:center;color:var(--mute)}
.panel{background:var(--surf);border:1px solid var(--acc);border-radius:6px;padding:14px;margin:10px 0;max-width:640px}
.panel[hidden]{display:none}
.panel textarea{width:100%;min-height:120px;background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:8px;font-family:"IBM Plex Mono",ui-monospace,monospace;font-size:.82rem}
.panel p{margin:0 0 8px;color:var(--mute)}
.wrap[hidden],.login[hidden],.home[hidden]{display:none}
.home{min-height:85vh;display:flex;align-items:center;justify-content:center;padding:16px}
.hcard{max-width:560px;background:var(--surf);border:1px solid var(--line);border-left:6px solid var(--acc);border-radius:10px;padding:32px}
.hcard h1{font-size:clamp(1.6rem,5vw,2.2rem);line-height:1.15;margin:0 0 10px;font-weight:600}
.hcard p{color:var(--mute);margin:0 0 14px}
.hl{margin:0 0 22px;padding-left:20px}.hl li{margin:4px 0}
.wrap h1{border-left:4px solid var(--acc);padding-left:12px}
.top{display:flex;justify-content:flex-end;align-items:center;gap:10px;margin-bottom:10px;color:var(--mute);font-size:.88rem}
.top button{padding:4px 10px;font-size:.85rem}
.login{min-height:85vh;display:flex;align-items:center;justify-content:center;padding:16px}
.lcard{background:var(--surf);border:1px solid var(--line);border-top:4px solid var(--acc);border-radius:10px;padding:28px;width:min(100%,380px)}
.lcard h2{margin:0 0 4px;font-size:1.4rem}
.lcard p{margin:0 0 12px;color:var(--mute)}
.lcard label{display:block;font-size:.88rem;color:var(--mute);margin:12px 0 3px}
.lcard input{width:100%;background:var(--surf);border:1px solid var(--line);border-radius:6px;padding:9px 12px}
.lcard button{width:100%;margin-top:18px}
.lerr{color:var(--zeroink);font-size:.88rem;min-height:1.3em;margin-top:8px}
.hint{font-size:.85rem;color:var(--mute);margin-top:18px;max-width:70ch}
</style>
</head>
<body>
<div class="home" id="home"><div class="hcard"><h1>Gestion de stock et Pièces de rechange</h1><p>Accès réservé à l’équipe. Retrouvez chaque pièce avec sa référence, sa photo, son emplacement et sa quantité.</p><ul class="hl"><li>Photo de la pièce et photo de son emplacement</li><li>Quantités modifiables en un clic</li><li>Recherche par nom, référence ou emplacement</li></ul><button class="main" id="enter">Entrer</button></div></div>
<div class="login" id="login" hidden><form class="lcard" id="lform"><h2>Gestion de stock et Pièces de rechange</h2><p>Connectez-vous pour accéder à la liste.</p><label for="lu">Nom d’utilisateur</label><input id="lu" type="text" autocomplete="username"><label for="lp">Mot de passe</label><input id="lp" type="password" autocomplete="current-password"><div class="lerr" id="lerr" role="alert"></div><button class="main" type="submit">Se connecter</button><button type="button" id="back" style="margin-top:8px">Retour à l’accueil</button></form></div>
<div class="wrap" id="app" hidden>
  <div class="top"><span id="who"></span><button id="out">Se déconnecter</button></div>
  <h1>Pièces de rechange</h1>
  <p class="sub">Cliquez sur une case pour la modifier. Tout est enregistré automatiquement.</p>

  <div class="bar">
    <input type="search" id="q" placeholder="Rechercher un nom, une référence ou un emplacement" aria-label="Rechercher">
    <select id="locF" aria-label="Filtrer par emplacement"><option value="">Tous les emplacements</option></select>
    <button class="main" id="addBtn">Ajouter une ligne</button>
  </div>

  <div class="sheet">
    <table>
      <thead>
        <tr><th></th><th>A</th><th>B</th><th>C</th><th>D</th><th>E</th><th>F</th><th>G</th><th>H</th><th>I</th><th></th></tr>
        <tr class="names"><th></th><th>Photo</th><th id="hName">Désignation</th><th>Code article</th><th>Référence</th><th>Constructeur</th><th>Machine</th><th>Emplacement</th><th>Photo emplacement</th><th>Quantité</th><th></th></tr>
      </thead>
      <tbody id="body"></tbody>
      <tfoot><tr><td colspan="9" style="text-align:right">Total des quantités affichées</td><td id="tot" style="text-align:center"></td><td></td></tr></tfoot>
    </table>
  </div>
  <input type="file" id="file" accept="image/*" hidden>
  <div class="lb" id="lb" hidden role="dialog" aria-modal="true" aria-label="Photo agrandie"><div class="lbin"><img id="lbImg" alt=""><div class="lbc" id="lbCap"></div><div class="bar" style="margin:10px 0 0;justify-content:center"><button id="lbChg">Changer la photo</button><button id="lbDel">Supprimer la photo</button><button class="main" id="lbX">Fermer</button></div></div></div>

  <div class="bar" style="margin-top:14px">
    <button id="copyB">Copier pour Excel</button>
    <button id="pasteB">Coller depuis Excel</button>
    <button id="xlsB">Importer un fichier Excel</button><input type="file" id="xlsF" accept=".xlsx,.xls,.csv" hidden>
    <button id="bkB">Sauvegarde complète</button>
  </div>
  <div class="panel" id="panel" hidden></div>
  <p class="hint">Les données sont enregistrées dans ce navigateur uniquement. « Importer un fichier Excel » lit directement un fichier .xlsx, .xls ou .csv (colonnes : désignation, code article, référence, constructeur, machine, emplacement, quantité). « Copier pour Excel » et « Coller depuis Excel » passent par le copier-coller. La sauvegarde complète garde aussi les photos.</p>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script>
(function(){
var KEY="pieces-xl-v1",OLD="pieces-simple-v1";
var $=function(i){return document.getElementById(i)};
var PH="data:image/svg+xml;utf8,"+encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" width="88" height="72"><rect width="88" height="72" fill="#d9e0e4"/><path d="M20 54l16-18 12 13 9-10 14 15z" fill="#8fa1ab"/><circle cx="30" cy="22" r="7" fill="#8fa1ab"/></svg>');
var SAMPLE=[
 {id:"s1",name:"Exemple : contacteur",ref:"REF-EXEMPLE-01",loc:"Allée A, étagère 1",qty:4,img:"",sample:true},
 {id:"s2",name:"Exemple : module automate",ref:"REF-EXEMPLE-02",loc:"Allée A, étagère 2",qty:0,img:"",sample:true},
 {id:"s3",name:"Exemple : capteur",ref:"REF-EXEMPLE-03",loc:"Allée B, étagère 1",qty:12,img:"",sample:true}
];
var data=null;
try{var r=localStorage.getItem(KEY);data=r?JSON.parse(r):null;
 if(!data){var o=localStorage.getItem(OLD);if(o){data=JSON.parse(o).map(function(d){d.qty=d.qty||0;return d})}}}catch(e){data=null}
if(!Array.isArray(data))data=SAMPLE.slice();
function persist(){try{localStorage.setItem(KEY,JSON.stringify(data))}catch(e){msg("Enregistrement impossible : l’espace du navigateur est plein. Faites une sauvegarde complète.")}}
function esc(s){return String(s==null?"":s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function find(id){return data.filter(function(d){return d.id===id})[0]}
var delArm=null,photoFor=null,photoKey="img",cur="pieces";
function locs(){var s={};data.forEach(function(d){if(d.loc)s[d.loc]=1});return Object.keys(s).sort()}
function fillLocs(){var cur=$("locF").value,b=locs();
 $("locF").innerHTML='<option value="">Tous les emplacements</option>'+b.map(function(x){return'<option>'+esc(x)+'</option>'}).join("");
 $("locF").value=b.indexOf(cur)>-1?cur:""}
function rows(){var q=$("q").value.trim().toLowerCase(),lf=$("locF").value;
 return data.filter(function(d){if(lf&&d.loc!==lf)return false;return !q||[d.name,d.ref,d.reference,d.constructeur,d.machine,d.loc].join(" ").toLowerCase().indexOf(q)>-1})}
function total(){var t=0;rows().forEach(function(d){t+=Number(d.qty)||0});$("tot").textContent=t}
function render(){
 var rs=rows();
 if(!rs.length){$("body").innerHTML='<tr><td colspan="11" class="empty">Aucune ligne. Modifiez la recherche ou ajoutez une ligne.</td></tr>';total();return}
 $("body").innerHTML=rs.map(function(d,i){
  var q=Number(d.qty)||0;
  return '<tr data-id="'+d.id+'"><td class="rn">'+(i+1)+'</td>'+
  '<td class="ph"><button data-a="ph" aria-label="Changer la photo"><img src="'+esc(d.img||PH)+'" alt=""></button></td>'+
  '<td><input class="c" data-f="name" value="'+esc(d.name)+'" aria-label="Désignation"></td>'+
  '<td class="ref"><input class="c" data-f="ref" value="'+esc(d.ref)+'" aria-label="Code article"></td>'+
  '<td class="ref"><input class="c" data-f="reference" value="'+esc(d.reference)+'" aria-label="Référence"></td>'+
  '<td><input class="c" data-f="constructeur" value="'+esc(d.constructeur)+'" aria-label="Constructeur"></td>'+
  '<td><input class="c" data-f="machine" value="'+esc(d.machine)+'" aria-label="Machine"></td>'+
  '<td><input class="c" data-f="loc" value="'+esc(d.loc)+'" aria-label="Emplacement"></td>'+
  '<td class="ph"><button data-a="lph" aria-label="Photo de l’emplacement"><img src="'+esc(d.locImg||PH)+'" alt=""></button></td>'+
  '<td class="q'+(q<=0?' zero':'')+'"><div class="qw"><button data-a="m" aria-label="Retirer une pièce">−</button><input data-f="qty" type="number" min="0" value="'+q+'" aria-label="Quantité"><button data-a="p" aria-label="Ajouter une pièce">+</button></div></td>'+
  '<td class="x"><button data-a="d">'+(delArm===d.id?'Confirmer ?':'Supprimer')+'</button></td></tr>'}).join("");
 total()}
$("body").addEventListener("input",function(e){var t=e.target,f=t.dataset.f;if(!f)return;
 var d=find(t.closest("tr").dataset.id);if(!d)return;
 if(f==="qty"){d.qty=Math.max(0,parseInt(t.value,10)||0);t.closest("td").classList.toggle("zero",d.qty<=0);total()}else{d[f]=t.value}
 d.sample=false;persist()});
$("body").addEventListener("change",function(e){if(e.target.dataset.f==="loc")fillLocs()});
$("body").addEventListener("click",function(e){var b=e.target.closest("button");if(!b)return;
 var tr=b.closest("tr"),d=find(tr.dataset.id),a=b.dataset.a;if(!d)return;
 if(a==="m"||a==="p"){d.qty=Math.max(0,(Number(d.qty)||0)+(a==="p"?1:-1));d.sample=false;persist();var inp=tr.querySelector('[data-f="qty"]');inp.value=d.qty;tr.querySelector("td.q").classList.toggle("zero",d.qty<=0);total()}
 else if(a==="ph"){photoFor=d.id;photoKey="img";if(d.img){openLB(d,"img")}else{$("file").click()}}
 else if(a==="lph"){photoFor=d.id;photoKey="locImg";if(d.locImg){openLB(d,"locImg")}else{$("file").click()}}
 else if(a==="d"){if(delArm===d.id){data=data.filter(function(x){return x.id!==d.id});delArm=null;persist();fillLocs()}else{delArm=d.id}render()}});
function resize(file,cb){var fr=new FileReader();fr.onload=function(){var im=new Image();im.onload=function(){
 var m=800,s=Math.min(1,m/Math.max(im.width,im.height)),c=document.createElement("canvas");
 c.width=Math.round(im.width*s);c.height=Math.round(im.height*s);c.getContext("2d").drawImage(im,0,0,c.width,c.height);cb(c.toDataURL("image/jpeg",.8))};
 im.src=fr.result};fr.readAsDataURL(file)}
$("file").addEventListener("change",function(e){var f=e.target.files[0];e.target.value="";if(!f||!photoFor)return;
 resize(f,function(u){var d=find(photoFor);if(d){d[photoKey]=u;d.sample=false;persist();render()}})});
$("addBtn").onclick=function(){data=data.filter(function(d){return !d.sample});
 data.push({id:"p"+Date.now(),name:"",ref:"",loc:"",qty:0,img:"",sheet:cur});persist();$("q").value="";$("locF").value="";render();
 var ins=$("body").querySelectorAll('[data-f="name"]');if(ins.length)ins[ins.length-1].focus()};
$("q").addEventListener("input",render);$("locF").addEventListener("change",render);
function msg(t){$("count")&&0;var p=$("panel");p.hidden=false;p.innerHTML='<p>'+esc(t)+'</p>'}
function panel(t,html){var p=$("panel");p.hidden=false;p.innerHTML='<p>'+t+'</p>'+html}
$("copyB").onclick=function(){
 var tsv=["Désignation\tCode article\tRéférence\tConstructeur\tMachine\tEmplacement\tQuantité"].concat(rows().map(function(d){return [d.name,d.ref,d.reference,d.constructeur,d.machine,d.loc,d.qty||0].map(function(x){return String(x).replace(/[\t\r\n]+/g," ")}).join("\t")})).join("\n");
 panel("Sélectionnez le texte, copiez-le (Ctrl+C), puis collez-le dans Excel.",'<textarea id="ta" readonly></textarea>');
 $("ta").value=tsv;$("ta").focus();$("ta").select();try{document.execCommand("copy")}catch(e){}};
$("pasteB").onclick=function(){
 panel("Collez ici des lignes copiées depuis Excel, avec les colonnes dans cet ordre : désignation, code article, référence, constructeur, machine, emplacement, quantité.",'<textarea id="ta"></textarea><div class="bar" style="margin:8px 0 0"><button class="main" id="go">Ajouter les lignes</button><button id="no">Fermer</button></div>');
 $("ta").focus();$("no").onclick=function(){$("panel").hidden=true};
 $("go").onclick=function(){var n=0,base=data.filter(function(d){return !d.sample}),t=Date.now();
  $("ta").value.split(/\r?\n/).forEach(function(l,i){if(!l.trim())return;var c=l.split("\t");
   if(i===0&&/^(nom|d[eé]signation)/i.test(c[0].trim()))return;
   base.push({id:"p"+t+"_"+i,name:(c[0]||"").trim(),ref:(c[1]||"").trim(),reference:(c[2]||"").trim(),constructeur:(c[3]||"").trim(),machine:(c[4]||"").trim(),loc:(c[5]||"").trim(),qty:Math.max(0,parseInt(c[6],10)||0),img:"",sheet:cur});n++});
  data=base;persist();fillLocs();render();msg(n+" ligne"+(n>1?"s":"")+" ajoutée"+(n>1?"s":"")+".")}};
$("bkB").onclick=function(){
 panel("Pour sauvegarder, copiez ce texte et gardez-le dans un fichier. Pour restaurer, collez une sauvegarde ici puis appuyez sur « Restaurer ».",'<textarea id="ta"></textarea><div class="bar" style="margin:8px 0 0"><button class="main" id="go">Restaurer</button><button id="no">Fermer</button></div>');
 $("ta").value=JSON.stringify(data.filter(function(d){return !d.sample}));$("ta").select();
 $("no").onclick=function(){$("panel").hidden=true};
 $("go").onclick=function(){try{var a=JSON.parse($("ta").value);if(!Array.isArray(a))throw 0;data=a;persist();fillLocs();render();msg("Sauvegarde restaurée.")}catch(e){msg("Texte non valide : collez une sauvegarde complète.")}}};
function openLB(d,k){k=k||"img";lbId=d.id;lbKey=k;$("lbDel").dataset.arm="0";$("lbDel").textContent="Supprimer la photo";$("lbImg").src=d[k];$("lbImg").alt=k==="locImg"?"Photo de l’emplacement : "+(d.loc||""):"Photo : "+(d.name||"pièce");$("lbCap").textContent=k==="locImg"?[d.loc,d.name].filter(Boolean).join(" – "):[d.name,d.ref].filter(Boolean).join(" – ");$("lb").hidden=false;$("lbX").focus()}
function closeLB(){$("lb").hidden=true;$("lbImg").removeAttribute("src")}
var lbId=null,lbKey="img";
$("lbDel").onclick=function(){var b=$("lbDel");if(b.dataset.arm!=="1"){b.dataset.arm="1";b.textContent="Confirmer la suppression";return}var d=find(lbId);if(d){d[lbKey]="";d.sample=false;persist();render()}closeLB()};
$("lbX").onclick=closeLB;
$("lbChg").onclick=function(){closeLB();$("file").click()};
$("lb").addEventListener("click",function(e){if(e.target===$("lb"))closeLB()});
document.addEventListener("keydown",function(e){if(e.key==="Escape"&&!$("lb").hidden)closeLB()});
var USERS=[{u:"admin",h:"387fd1ec98318fd38ad946b96fca3965786e789f2c1b4c716c98825c37c313c8"}];
function sha(s){try{if(window.crypto&&window.crypto.subtle){return window.crypto.subtle.digest("SHA-256",new TextEncoder().encode(s)).then(function(b){return Array.from(new Uint8Array(b)).map(function(x){return x.toString(16).padStart(2,"0")}).join("")})}}catch(e){}return Promise.resolve(sha256js(s))}
function sha256js(s){
 function rr(v,a){return(v>>>a)|(v<<(32-a))}
 var m=unescape(encodeURIComponent(s)),mp=Math.pow,mw=mp(2,32),i,j,r="",w=[],bl=m.length*8,H=[],K=[],pc=0,ip={};
 for(var c=2;pc<64;c++){if(!ip[c]){for(i=0;i<313;i+=c)ip[i]=c;H[pc]=(mp(c,.5)*mw)|0;K[pc++]=(mp(c,1/3)*mw)|0}}
 H=H.slice(0,8);
 m+="\x80";while(m.length%64-56)m+="\x00";
 for(i=0;i<m.length;i++){j=m.charCodeAt(i);w[i>>2]|=j<<((3-i)%4)*8}
 w[w.length]=((bl/mw)|0);w[w.length]=bl;
 for(j=0;j<w.length;){var W=w.slice(j,j+=16),old=H;H=H.slice(0,8);
  for(i=0;i<64;i++){var W15=W[i-15],W2=W[i-2],a=H[0],e=H[4],
   t1=H[7]+(rr(e,6)^rr(e,11)^rr(e,25))+((e&H[5])^(~e&H[6]))+K[i]+(W[i]=(i<16)?W[i]:(W[i-16]+(rr(W15,7)^rr(W15,18)^(W15>>>3))+W[i-7]+(rr(W2,17)^rr(W2,19)^(W2>>>10)))|0),
   t2=(rr(a,2)^rr(a,13)^rr(a,22))+((a&H[1])^(a&H[2])^(H[1]&H[2]));
   H=[(t1+t2)|0].concat(H);H[4]=(H[4]+t1)|0;H.pop()}
  for(i=0;i<8;i++)H[i]=(H[i]+old[i])|0}
 for(i=0;i<8;i++)for(j=3;j+1;j--){var b=(H[i]>>(j*8))&255;r+=(b<16?"0":"")+b.toString(16)}
 return r}
function showApp(u){$("home").hidden=true;$("login").hidden=true;$("app").hidden=false;$("who").textContent="Connecté : "+u}
function lock(){$("app").hidden=true;$("login").hidden=true;$("home").hidden=false;$("lp").value="";$("lerr").textContent="";try{sessionStorage.removeItem("pr-user")}catch(e){}}
$("out").onclick=lock;$("back").onclick=lock;
$("enter").onclick=function(){$("home").hidden=true;$("login").hidden=false;$("lu").focus()};
$("lform").addEventListener("submit",function(e){e.preventDefault();
 var u=$("lu").value.trim().toLowerCase(),acc=USERS.filter(function(x){return x.u===u})[0];
 sha("pr26"+$("lp").value).then(function(h){
  if(acc&&acc.h===h){try{sessionStorage.setItem("pr-user",acc.u)}catch(x){}$("lp").value="";$("lerr").textContent="";showApp(acc.u)}
  else{$("lerr").textContent="Nom d’utilisateur ou mot de passe incorrect."}
 }).catch(function(){$("lerr").textContent="Connexion impossible sur ce navigateur."})});
try{var su=sessionStorage.getItem("pr-user");if(su&&USERS.some(function(x){return x.u===su}))showApp(su)}catch(e){}
function norm(s){return String(s==null?"":s).toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g,"").trim()}
$("xlsB").onclick=function(){$("xlsF").click()};
$("xlsF").addEventListener("change",function(e){var f=e.target.files[0];e.target.value="";if(!f)return;
 if(!window.XLSX){msg("Lecture Excel indisponible : la bibliothèque n’a pas pu se charger. Utilisez « Coller depuis Excel ».");return}
 var fr=new FileReader();fr.onload=function(){try{
  var wb=XLSX.read(fr.result,{type:"array"}),ws=wb.Sheets[wb.SheetNames[0]],a=XLSX.utils.sheet_to_json(ws,{header:1,defval:"",raw:false});
  a=a.filter(function(r){return r.some(function(x){return String(x).trim()!==""})});
  if(!a.length){msg("Le fichier est vide.");return}
  var idx={name:0,ref:1,reference:2,constructeur:3,machine:4,loc:5,qty:6},found=0;
  a[0].map(norm).forEach(function(t,i){var k=/^(designation|nom|piece)/.test(t)?"name":/^code/.test(t)?"ref":/^ref/.test(t)?"reference":/^(constructeur|fabricant|marque)/.test(t)?"constructeur":/^machine/.test(t)?"machine":/^emplacement/.test(t)?"loc":/^(quantite|qte|stock)/.test(t)?"qty":null;if(k){idx[k]=i;found++}});
  var start=found>=2?1:0,list=[],t0=Date.now();
  for(var i=start;i<a.length;i++){var r=a[i];list.push({id:"x"+t0+"_"+i,name:String(r[idx.name]||"").trim(),ref:String(r[idx.ref]||"").trim(),reference:String(r[idx.reference]||"").trim(),constructeur:String(r[idx.constructeur]||"").trim(),machine:String(r[idx.machine]||"").trim(),loc:String(r[idx.loc]||"").trim(),qty:Math.max(0,parseInt(r[idx.qty],10)||0),img:"",locImg:""})}
  data=data.filter(function(d){return !d.sample}).concat(list);persist();fillLocs();render();
  msg(list.length+" ligne"+(list.length>1?"s":"")+" importée"+(list.length>1?"s":"")+" depuis « "+f.name+" ». Les photos sont à ajouter ligne par ligne.");
 }catch(x){msg("Ce fichier n’a pas pu être lu. Utilisez un fichier .xlsx, .xls ou .csv.")}};
 fr.readAsArrayBuffer(f)});
fillLocs();render();
})();
</script>
</body>
</html>
