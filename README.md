doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Ultimate Anime Tournament</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#080b16;color:#f4f6ff;font-family:Arial,sans-serif}
header{padding:28px 16px;text-align:center;background:linear-gradient(135deg,#111936,#170d2c)}
h1{margin:0;font-size:clamp(28px,6vw,52px)}p{color:#aeb8d5}.app{max-width:1100px;margin:auto;padding:16px}
nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-bottom:18px}
button,select{padding:11px 14px;border-radius:10px;border:1px solid #394467;background:#171e35;color:white;font-weight:bold}
button{cursor:pointer}button.main{background:#714cff;border-color:#8b70ff}button:hover{filter:brightness(1.2)}
.page{display:none}.page.active{display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.card{background:#11172a;border:1px solid #2d3859;border-radius:15px;padding:15px}
.rank{color:#63dfff;font-size:12px;font-weight:bold}.name{font-size:20px;font-weight:bold;margin:5px 0 8px}
.bar{height:9px;background:#29314a;border-radius:99px;overflow:hidden}.bar i{display:block;height:100%;background:linear-gradient(90deg,#7655ff,#2de1ff)}
.center{text-align:center}.bracket{display:flex;gap:12px;overflow:auto;padding-bottom:10px}.round{min-width:210px;flex:1}.round h3{text-align:center}
.match{background:#11172a;border:1px solid #303b5d;border-radius:12px;padding:12px;margin-bottom:12px}
.match div{padding:5px}.win{color:#65f0ae}.lose{color:#ff6d87}.muted{color:#8d99b8;font-size:13px}
.arena{display:grid;grid-template-columns:1fr 1.2fr 1fr;gap:12px;align-items:center}
.fighter{text-align:center;background:#11172a;border:1px solid #303b5d;border-radius:18px;padding:18px}
.icon{font-size:48px}.hp{height:15px;background:#2a3148;border-radius:99px;overflow:hidden;margin:12px 0}.hp i{display:block;height:100%;background:#38dfa0}
.log{height:260px;overflow:auto;background:#050810;border:1px solid #252e49;border-radius:12px;padding:10px;font-family:monospace;font-size:13px}
.controls{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin:15px 0}
@media(max-width:750px){.arena{grid-template-columns:1fr}.bracket{display:block}.round{min-width:0}}
</style>
</head>
<body>
<header><h1>⚡ ULTIMATE ANIME TOURNAMENT</h1><p>20 combattants • tournoi • duels personnalisés</p></header>
<div class="app">
<nav>
<button class="main" data-page="roster">Personnages</button>
<button data-page="tournament">Tournoi</button>
<button data-page="fight">Combat 1 VS 1</button>
</nav>

<section id="roster" class="page active"><div id="rosterGrid" class="grid"></div></section>

<section id="tournament" class="page">
<div class="controls"><button id="start" class="main">🏆 Lancer le tournoi</button><button id="reset">↻ Réinitialiser</button></div>
<p class="center muted">Le classement que tu as donné sert de base à la puissance. Un personnage moins bien classé peut exceptionnellement créer une surprise.</p>
<div id="bracket" class="bracket"></div>
</section>

<section id="fight" class="page">
<div class="controls">
<select id="p1"></select><b>VS</b><select id="p2"></select>
<button id="prepare" class="main">Préparer le combat</button>
</div>
<div id="arena"></div>
</section>
</div>

<script>
(function(){
'use strict';

const data=[
["Rimuru Tempest",100,"Adaptation / Autorité ultime"],
["Featherine",99,"Altération narrative"],
["Hajun",98,"Puissance transcendante"],
["Kami Tenchi",97,"Existence suprême"],
["Yogiri Takatou",96,"Mort instantanée"],
["Anos Voldigoad",91,"Résurrection / Source"],
["Yhwach",86,"The Almighty"],
["Akuto Sai",83,"Altération de réalité"],
["Madoka Kaname",79,"Loi des cycles"],
["Anti-Spiral",75,"Manipulation cosmique"],
["Zeno",71,"Effacement"],
["Goku",60,"Ultra Instinct"],
["Saitama",57,"Force brute"],
["Giorno (GER)",54,"Retour à zéro"],
["Sinbad",51,"Pouvoir des Djinns"],
["Kaguya",45,"Dimensions / Chakra"],
["Aizen",40,"Hypnose parfaite"],
["Sukuna",34,"Domaine / Techniques maudites"],
["Madara",31,"Rinnegan / Six Paths"],
["Kaido",28,"Endurance / Haki"]
];

const fighters=data.map(function(x,i){
 return {id:i,name:x[0],power:x[1],ability:x[2],rank:i+1};
});

function $(id){return document.getElementById(id);}

function page(id){
 document.querySelectorAll('.page').forEach(function(x){x.classList.remove('active');});
 $(id).classList.add('active');
}

document.querySelectorAll('nav button').forEach(function(btn){
 btn.addEventListener('click',function(){page(btn.dataset.page);});
});

function renderRoster(){
 $('rosterGrid').innerHTML=fighters.map(function(f){
  return '<article class="card">'+
   '<div class="rank">#'+f.rank+' • PUISSANCE '+f.power+'</div>'+
   '<div class="name">'+f.name+'</div>'+
   '<div class="bar"><i style="width:'+f.power+'%"></i></div>'+
   '<p>'+f.ability+'</p>'+
  '</article>';
 }).join('');
}

function fillSelects(){
 ['p1','p2'].forEach(function(id){
  $(id).innerHTML=fighters.map(function(f){
   return '<option value="'+f.id+'">'+f.name+'</option>';
  }).join('');
 });
 $('p2').value='1';
}

function winner(a,b){
 let chance=a.power/(a.power+b.power);
 chance=0.90*chance+0.05;
 return Math.random()<chance?a:b;
}

function fight(a,b){
 return winner(a,b);
}

function runTournament(){
 let current=fighters.slice();
 let rounds=[];
 // 20 -> 16 : quatre barrages
 let barrage=[];
 for(let i=0;i<4;i++){
  let a=current.pop(), b=current.pop();
  barrage.push([a,b,winner(a,b)]);
 }
 rounds.push({title:'Barrages',matches:barrage});
 current=current.concat(barrage.map(function(x){return x[2];}));

 const titles=['Huitièmes','Quarts','Demi-finales','Finale'];
 let r=0;
 while(current.length>1){
  let matches=[],next=[];
  for(let i=0;i<current.length;i+=2){
   let a=current[i],b=current[i+1],w=winner(a,b);
   matches.push([a,b,w]); next.push(w);
  }
  rounds.push({title:titles[r]||'Finale',matches:matches});
  current=next;r++;
 }
 renderBracket(rounds,current[0]);
}

function renderBracket(rounds,champion){
 $('bracket').innerHTML=rounds.map(function(round){
  return '<div class="round"><h3>'+round.title+'</h3>'+
   round.matches.map(function(m){
    return '<div class="match">'+
      '<div class="'+(m[2].id===m[0].id?'win':'lose')+'">'+m[0].name+'</div>'+
      '<div class="muted center">VS</div>'+
      '<div class="'+(m[2].id===m[1].id?'win':'lose')+'">'+m[1].name+'</div>'+
      '<div class="muted">🏆 '+m[2].name+'</div>'+
    '</div>';
   }).join('')+'</div>';
 }).join('')+
 '<div class="card center" style="min-width:210px;height:max-content"><div class="rank">CHAMPION</div><div class="name">🏆 '+champion.name+'</div><p>'+champion.ability+'</p></div>';
}

function reset(){
 $('bracket').innerHTML='<div class="card center">Clique sur « Lancer le tournoi ».</div>';
}

let state=null;

function prepare(){
 let a=fighters[Number($('p1').value)];
 let b=fighters[Number($('p2').value)];
 if(a.id===b.id){alert('Choisis deux personnages différents.');return;}
 state={a:{...a,hp:100},b:{...b,hp:100},turn:0,log:['⚔️ Le duel commence !']};
 renderFight();
}

function turn(){
 if(!state || state.a.hp<=0 || state.b.hp<=0)return;
 let attacker=state.turn%2===0?state.a:state.b;
 let defender=state.turn%2===0?state.b:state.a;
 let damage=(5+attacker.power*0.055)*(0.8+Math.random()*0.4);
 let critical=Math.random()<0.12;
 if(critical)damage*=1.8;
 defender.hp=Math.max(0,defender.hp-damage);
 state.log.push((critical?'✨ COUP CRITIQUE — ':'• ')+attacker.name+' inflige '+Math.round(damage)+' dégâts.');
 if(defender.hp===0)state.log.push('🏆 '+attacker.name+' gagne le duel !');
 state.turn++;
 renderFight();
}

function auto(){
 let timer=setInterval(function(){
  if(!state || state.a.hp<=0 || state.b.hp<=0){clearInterval(timer);return;}
  turn();
 },350);
}

function fighterBox(f){
 return '<div class="fighter"><div class="icon">⚡</div><h2>'+f.name+'</h2><div class="muted">'+f.ability+'</div>'+
 '<div class="hp"><i style="width:'+f.hp+'%"></i></div><b>'+Math.round(f.hp)+' HP</b></div>';
}

function renderFight(){
 $('arena').innerHTML='<div class="arena">'+
 fighterBox(state.a)+
 '<div><div class="log" id="combatLog">'+state.log.map(function(x){return '<div>'+x+'</div>';}).join('')+'</div>'+
 '<div class="controls"><button id="one">Tour suivant</button><button id="auto" class="main">⚡ Automatique</button></div></div>'+
 fighterBox(state.b)+'</div>';
 $('one').addEventListener('click',turn);
 $('auto').addEventListener('click',auto);
 let log=$('combatLog');log.scrollTop=log.scrollHeight;
}

$('start').addEventListener('click',runTournament);
$('reset').addEventListener('click',reset);
$('prepare').addEventListener('click',prepare);
renderRoster();fillSelects();reset();
})();
</script>
</body>
</html>
