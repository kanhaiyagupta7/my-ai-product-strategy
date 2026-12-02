# The Prototype Bet

## What I Built
web app prototype for an AI copilot product called ClaimPilot.

## Tool Used
Claude 

## Prototype Link
<!-- Paste the shareable URL -->[ClaimPilot – AI claims copilot (prototype).html](https://github.com/user-attachments/files/35719326/ClaimPilot.AI.claims.copilot.prototype.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ClaimPilot – AI claims copilot</title>
<style>
:root{--bg:#f4f6f9;--card:#fff;--ink:#14202e;--mute:#667385;--line:#dfe5ec;--acc:#0b6bcb;--accink:#fff;--g:#16a34a;--y:#d97706;--r:#dc2626;--gs:#e3f6ea;--ys:#fdf0d9;--rs:#fde4e4;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e141b;--card:#17202a;--ink:#e8eef5;--mute:#8d9bad;--line:#263341;--acc:#4da3ff;--accink:#06182b;--g:#4ade80;--y:#fbbf24;--r:#f87171;--gs:#12301f;--ys:#33270f;--rs:#381717}}
:root[data-theme="dark"]{--bg:#0e141b;--card:#17202a;--ink:#e8eef5;--mute:#8d9bad;--line:#263341;--acc:#4da3ff;--accink:#06182b;--g:#4ade80;--y:#fbbf24;--r:#f87171;--gs:#12301f;--ys:#33270f;--rs:#381717}
*{box-sizing:border-box}html,body{margin:0}
body{background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;line-height:1.45}
.wrap{max-width:820px;margin:0 auto;padding:16px 16px 40px}
header{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:16px;flex-wrap:wrap}
.logo{font-weight:800;font-size:20px}.logo span{color:var(--acc)}
.date{color:var(--mute);font-size:14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin-bottom:14px}
h2{font-size:16px;margin:0 0 10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
@media(max-width:560px){.grid{grid-template-columns:1fr}}
label{display:block;font-size:12px;color:var(--mute);margin-bottom:4px}
input,select{width:100%;font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:9px}
.docs{display:flex;flex-wrap:wrap;gap:8px;margin-top:4px}
.dchip{display:flex;align-items:center;gap:6px;border:1px solid var(--line);border-radius:999px;padding:7px 12px;font-size:14px;cursor:pointer;background:var(--bg)}
.dchip input{width:auto}
.btn{font:inherit;border:0;background:var(--acc);color:var(--accink);padding:12px 18px;border-radius:10px;font-weight:700;cursor:pointer}
.btn.ghost{background:transparent;color:var(--ink);border:1px solid var(--line);font-weight:500}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.samples{margin-bottom:12px;font-size:13px;color:var(--mute)}
.samples button{margin-left:6px;font:inherit;font-size:13px;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:999px;padding:5px 10px;cursor:pointer}
.hide{display:none}
.banner{border-radius:14px;padding:16px;margin-bottom:14px;display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap}
.banner.g{background:var(--gs);border:1px solid var(--g)}.banner.y{background:var(--ys);border:1px solid var(--y)}.banner.r{background:var(--rs);border:1px solid var(--r)}
.banner b{font-size:22px;display:block}
.conf{font-size:13px;color:var(--mute)}
.bar{height:14px;border-radius:7px;background:var(--line);overflow:hidden;display:flex}
.bar i{display:block;height:100%}
.legend{display:flex;gap:14px;flex-wrap:wrap;font-size:13px;color:var(--mute);margin-top:8px}
.legend s{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px;text-decoration:none}
.fl{border-left:4px solid var(--y);background:var(--bg);border-radius:8px;padding:10px 12px;margin-bottom:8px;font-size:14px}
.fl.r{border-color:var(--r)}.fl.g{border-color:var(--g)}.fl b{display:block}
.cat{font-size:12px;text-transform:uppercase;letter-spacing:.7px;color:var(--mute);margin:12px 0 6px}
.ent{display:flex;justify-content:space-between;border:1px solid var(--line);border-radius:10px;padding:9px 12px;margin-bottom:6px;font-size:14px;background:var(--bg)}
.draft{white-space:pre-wrap;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:12px;font-size:14px}
.money{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
@media(max-width:560px){.money{grid-template-columns:1fr 1fr}}
.money div{background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px}
.money small{color:var(--mute);display:block;font-size:12px}.money b{font-size:18px}
.toast{margin-top:10px;font-size:14px;color:var(--g)}
</style>
</head>
<body>
<div class="wrap">
<header><div class="logo">Claim<span>Pilot</span> <small style="font-weight:400;color:var(--mute);font-size:13px">AI copilot for claims examiners</small></div><div class="date" id="date"></div></header>

<section id="in">
  <div class="samples">Try a sample:
    <button data-s="clean">Clean claim</button><button data-s="docs">Missing documents</button><button data-s="dup">Possible duplicate</button></div>
  <div class="card">
    <h2>1 · Claim intake</h2>
    <div class="grid">
      <div><label>Member name</label><input id="name" value=""></div>
      <div><label>Plan</label><select id="plan"><option>Bronze</option><option>Silver</option><option>Gold</option></select></div>
      <div><label>Service type</label><select id="svc"><option>Primary care visit</option><option>Specialist visit</option><option>Imaging (MRI/CT)</option><option>Surgery</option><option>Emergency room</option></select></div>
      <div><label>Provider network</label><select id="net"><option>In-network</option><option>Out-of-network</option></select></div>
      <div><label>Billed amount ($)</label><input id="bill" type="number" min="0" value=""></div>
      <div><label>Deductible remaining ($)</label><input id="ded" type="number" min="0" value=""></div>
      <div><label>Benefits used this year ($, of $50,000 max)</label><input id="used" type="number" min="0" value=""></div>
      <div><label>Same service claimed in last 30 days?</label><select id="dup"><option>No</option><option>Yes</option></select></div>
    </div>
    <label style="margin-top:12px">Documents received</label>
    <div class="docs" id="docs"></div>
    <div class="row" style="margin-top:16px"><button class="btn" id="an">Analyze with AI</button></div>
  </div>
</section>

<section id="out" class="hide">
  <div class="banner" id="ban"></div>
  <div class="card"><h2>2 · Where the money goes</h2><div class="money" id="money"></div>
    <div class="bar" id="split"></div>
    <div class="legend"><span><s style="background:var(--g)"></s>Plan pays</span><span><s style="background:var(--y)"></s>Member pays</span><span><s style="background:var(--line)"></s>Not allowed by plan</span></div></div>
  <div class="card"><h2>Annual benefit used</h2><div class="bar" id="lim"></div><div class="legend" id="limtxt"></div></div>
  <div class="card"><h2>3 · AI findings</h2><div id="flags"></div></div>
  <div class="card"><h2>Documents by category</h2><div id="doclist"></div></div>
  <div class="card"><h2>Recommended next step</h2><p id="next" style="margin-top:0"></p><div class="cat">Draft message to member</div><div class="draft" id="draft"></div>
    <div class="row" style="margin-top:12px"><button class="btn" id="acc">Accept AI recommendation</button><button class="btn ghost" id="ovr">Override</button><button class="btn ghost" id="back">← New claim</button></div><div class="toast" id="toast"></div></div>
</section>
</div>

<script>
var $=function(i){return document.getElementById(i)};
$("date").textContent=new Date().toLocaleDateString("en-US",{weekday:"long",year:"numeric",month:"long",day:"numeric"});
var DOCS=["Itemized bill","Medical report","Referral / prior approval"];
var DCAT={"Itemized bill":"Billing","Medical report":"Clinical","Referral / prior approval":"Authorization"};
var PLAN={Bronze:.6,Silver:.8,Gold:.9};
var NEED={"Primary care visit":["Itemized bill"],"Specialist visit":["Itemized bill","Referral / prior approval"],"Imaging (MRI/CT)":["Itemized bill","Medical report","Referral / prior approval"],"Surgery":["Itemized bill","Medical report","Referral / prior approval"],"Emergency room":["Itemized bill","Medical report"]};
DOCS.forEach(function(d){var l=document.createElement("label");l.className="dchip";l.innerHTML='<input type="checkbox" value="'+d+'"> '+d;$("docs").appendChild(l)});
var SAMPLES={clean:{name:"Alicia Romero",plan:"Gold",svc:"Specialist visit",net:"In-network",bill:420,ded:0,used:3200,dup:"No",docs:DOCS},
docs:{name:"Daniel Okafor",plan:"Silver",svc:"Surgery",net:"In-network",bill:18500,ded:800,used:12000,dup:"No",docs:["Itemized bill"]},
dup:{name:"Priya Nair",plan:"Bronze",svc:"Imaging (MRI/CT)",net:"Out-of-network",bill:2400,ded:1500,used:41000,dup:"Yes",docs:DOCS}};
function load(k){var s=SAMPLES[k];["name","plan","svc","net","bill","ded","used","dup"].forEach(function(f){$(f).value=s[f]});[].forEach.call(document.querySelectorAll("#docs input"),function(c){c.checked=s.docs.indexOf(c.value)>-1})}
[].forEach.call(document.querySelectorAll(".samples button"),function(b){b.onclick=function(){load(b.dataset.s)}});
load("clean");
function $$(n){return "$"+Math.round(n).toLocaleString("en-US")}
$("an").onclick=function(){
 var name=$("name").value||"Member",plan=$("plan").value,svc=$("svc").value,out=$("net").value==="Out-of-network",
 bill=+$("bill").value||0,ded=+$("ded").value||0,used=+$("used").value||0,dup=$("dup").value==="Yes";
 var have=[].filter.call(document.querySelectorAll("#docs input"),function(c){return c.checked}).map(function(c){return c.value});
 var need=NEED[svc],miss=need.filter(function(d){return have.indexOf(d)<0});
 var allowed=bill*(out?.65:.85),dd=Math.min(ded,allowed),coins=Math.max(.4,PLAN[plan]-(out?.2:0));
 var plan$=(allowed-dd)*coins,mem$=bill-plan$,notAllowed=bill-allowed;
 var after=used+plan$,pct=Math.min(100,after/50000*100);
 var fl=[],dec="g",title="Approve",conf=94;
 if(dup){fl.push(["r","Possible duplicate","A similar service was already claimed in the last 30 days. Paying twice is the most costly error here."]);dec="r";title="Hold: suspected duplicate";conf=71}
 if(miss.length){fl.push(["y","Missing documents","Required for "+svc.toLowerCase()+": "+miss.join(", ")+"."]);if(dec!=="r"){dec="y";title="Pend: request documents";conf=88}}
 if(bill>15000){fl.push(["y","High-value claim","Billed amount is above $15,000, so a senior reviewer should sign off."]);if(dec==="g"){dec="y";title="Escalate: senior review";conf=82}}
 if(out)fl.push(["y","Out-of-network provider","Allowed amount reduced to 65% of billed and plan share lowered by 20 points."]);
 if(pct>85)fl.push(["r","Annual benefit nearly exhausted","This claim would take the member to "+Math.round(pct)+"% of the $50,000 annual maximum."]);
 else if(pct>60)fl.push(["y","Benefit use rising","Member would be at "+Math.round(pct)+"% of the annual maximum after this claim."]);
 if(!fl.length)fl.push(["g","No issues found","Documents complete, in-network, no duplicates, benefit well within limits."]);
 else if(dec==="g")fl.push(["g","Core checks passed","Documents complete and no duplicate found."]);
 if(dec==="r")conf=Math.min(conf,71);
 $("ban").className="banner "+dec;
 $("ban").innerHTML='<div><span class="conf">AI recommendation for '+name+'</span><b>'+title+'</b></div><div class="conf">Confidence '+conf+'%<br>'+plan+' plan · '+svc+'</div>';
 $("money").innerHTML=[["Billed",bill],["Allowed",allowed],["Plan pays",plan$],["Member pays",mem$]].map(function(x){return"<div><small>"+x[0]+"</small><b>"+$$(x[1])+"</b></div>"}).join("");
 var t=bill||1;$("split").innerHTML='<i style="width:'+plan$/t*100+'%;background:var(--g)"></i><i style="width:'+(allowed-plan$)/t*100+'%;background:var(--y)"></i><i style="width:'+notAllowed/t*100+'%;background:var(--line)"></i>';
 var lc=pct>85?"var(--r)":pct>60?"var(--y)":"var(--g)";
 $("lim").innerHTML='<i style="width:'+pct+'%;background:'+lc+'"></i>';
 $("limtxt").innerHTML="<span>"+$$(after)+" of $50,000 used after this claim ("+Math.round(pct)+"%)</span>";
 $("flags").innerHTML=fl.map(function(f){return'<div class="fl '+f[0]+'"><b>'+f[1]+"</b>"+f[2]+"</div>"}).join("");
 var cats={};DOCS.forEach(function(d){(cats[DCAT[d]]=cats[DCAT[d]]||[]).push(d)});
 $("doclist").innerHTML=Object.keys(cats).map(function(c){return'<div class="cat">'+c+"</div>"+cats[c].map(function(d){var r=need.indexOf(d)>-1,h=have.indexOf(d)>-1;return'<div class="ent"><span>'+d+(r?"":" (not required)")+'</span><span style="color:var(--'+(h?"g":r?"r":"mute")+')">'+(h?"✓ received":r?"✗ missing":"–")+"</span></div>"}).join("")}).join("");
 var nx,dr;
 if(dec==="g"){nx="Approve and release payment of "+$$(plan$)+" to the provider. Member responsibility is "+$$(mem$)+".";dr="Hi "+name+",\n\nYour claim for "+svc.toLowerCase()+" has been approved. We’re paying "+$$(plan$)+" to your provider. Your share is "+$$(mem$)+".\n\nThank you,\nClaims team"}
 else if(dup){nx="Hold payment, compare with the earlier claim, and contact the provider to confirm whether this is a repeat visit.";dr="Hi "+name+",\n\nWe’re reviewing your recent claim because it looks similar to one we already received. No action is needed from you right now. We’ll update you within 3 business days.\n\nThank you,\nClaims team"}
 else if(miss.length){nx="Pend the claim and send a document request. Set a 14-day reminder.";dr="Hi "+name+",\n\nTo finish processing your claim for "+svc.toLowerCase()+", we still need: "+miss.join(", ")+".\n\nYou can reply with the files and we’ll pick it up right away.\n\nThank you,\nClaims team"}
 else{nx="Route to a senior examiner with this summary attached.";dr="Hi "+name+",\n\nYour claim is with a senior reviewer because of the amount billed. We expect a decision within 5 business days.\n\nThank you,\nClaims team"}
 $("next").textContent=nx;$("draft").textContent=dr;$("toast").textContent="";
 $("in").classList.add("hide");$("out").classList.remove("hide");window.scrollTo(0,0)};
$("acc").onclick=function(){$("toast").textContent="Recorded: AI recommendation accepted. Draft message queued for sending."};
$("ovr").onclick=function(){$("toast").style.color="var(--y)";$("toast").textContent="Override recorded. In the real product the examiner picks a reason, which is logged as feedback for model review."};
$("back").onclick=function(){$("out").classList.add("hide");$("in").classList.remove("hide");window.scrollTo(0,0)};
</script>
</body>
</html>


## AI Value Archetype
ClaimPilot recommends and the examiner decides. The prototype shows this with the confidence score, the findings with reasons, and the Accept and Override buttons. It's not an Automator, because a person always signs off. It's not an Oracle either, because it shows its reasoning instead of handing over an answer to trust blindly.

## The Bet in One Sentence
We believe examiners should spend their time on judgment, not paperwork, so we're building a copilot that does the checking and drafting and leaves the decision to them, because rising claim volumes make the old way unsustainable.

## Kill Criteria
Speed improves but audit errors rise. That means we're trading accuracy for speed.
Examiners override heavily and say they redo the checks anyway, so the copilot adds a step.
The gains come only from clean, simple claims, and complex claims (the costly ones) see no benefit.
