<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calculadora Olivargas</title>
<style>
:root{--gold:#b8934a;--gold2:#d9bd7e;--beige:#f5efe4;--beige2:#ebe1cf;--ink:#3a3329;--mute:#8a7f6e;--ok:#4f8a5b;--warn:#c0792b;--bad:#b0483f}
*{box-sizing:border-box}
body{margin:0;background:#fffdf9;color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.45}
header{background:linear-gradient(135deg,var(--beige),#fff);border-bottom:3px solid var(--gold);text-align:center;padding:22px 16px}
header h1{margin:0;font-family:Georgia,"Times New Roman",serif;font-weight:400;font-size:clamp(24px,5vw,36px);letter-spacing:3px;color:var(--gold);text-transform:uppercase}
header p{margin:4px 0 0;color:var(--mute);font-size:14px}
main{max-width:1100px;margin:0 auto;padding:18px;display:grid;gap:18px;grid-template-columns:1fr}
@media(min-width:900px){main{grid-template-columns:360px 1fr;align-items:start}}
.card{background:#fff;border:1px solid var(--beige2);border-radius:14px;padding:18px;box-shadow:0 4px 18px rgba(120,95,40,.07)}
h2{margin:0 0 12px;font-family:Georgia,serif;font-weight:400;font-size:20px;color:var(--ink);border-bottom:1px solid var(--gold2);padding-bottom:8px}
label{display:block;font-size:12px;letter-spacing:.5px;text-transform:uppercase;color:var(--mute);margin:10px 0 4px}
input{width:100%;padding:11px 12px;border:1px solid var(--beige2);border-radius:9px;background:#fffefb;font-size:16px;color:var(--ink);font-family:inherit}
input:focus{outline:2px solid var(--gold2);border-color:var(--gold)}
.row2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
button{cursor:pointer;border:1px solid var(--gold);background:#fff;color:var(--gold);border-radius:9px;padding:10px 14px;font-size:14px;font-weight:600;font-family:inherit}
button:hover{background:var(--beige)}
button.main{background:var(--gold);color:#fff;width:100%;margin-top:16px;padding:13px;font-size:15px}
button.main:hover{background:#a5823d}
button.danger{border-color:var(--bad);color:var(--bad)}
button.sm{padding:6px 10px;font-size:12px}
.preview{margin-top:10px;font-size:13px;color:var(--mute);background:var(--beige);padding:8px 10px;border-radius:8px;min-height:34px}
.list{display:grid;gap:8px;margin-top:12px;max-height:420px;overflow:auto}
.item{border:1px solid var(--beige2);border-radius:10px;padding:10px 12px;cursor:pointer;display:flex;justify-content:space-between;gap:8px;align-items:center}
.item:hover,.item.on{background:var(--beige);border-color:var(--gold)}
.item b{display:block}.item small{color:var(--mute)}
.badge{font-size:11px;font-weight:700;padding:3px 9px;border-radius:20px;white-space:nowrap;display:inline-block}
.b-ok{background:#e4f1e7;color:var(--ok)}.b-pen{background:var(--beige);color:var(--mute)}.b-par{background:#fbecd8;color:var(--warn)}.b-bad{background:#f7e0dd;color:var(--bad)}
.sum{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:14px}
@media(min-width:600px){.sum{grid-template-columns:repeat(4,1fr)}}
.box{background:var(--beige);border-radius:10px;padding:10px;text-align:center}
.box small{display:block;color:var(--mute);font-size:11px;text-transform:uppercase;letter-spacing:.4px}
.box strong{font-size:17px;font-family:Georgia,serif}
.inst{display:grid;grid-template-columns:34px 1fr auto;gap:8px 12px;align-items:center;border:1px solid var(--beige2);border-radius:10px;padding:10px;margin-bottom:8px}
.inst .num{font-weight:700;color:var(--gold);font-family:Georgia,serif;font-size:18px}
.inst .ctl{grid-column:1/-1;display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.inst .ctl input{width:130px;padding:7px 9px;font-size:14px}
.inst .ctl span{font-size:12px;color:var(--mute)}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0}
textarea{width:100%;min-height:260px;padding:12px;border:1px solid var(--beige2);border-radius:10px;background:#fffefb;font-family:ui-monospace,Menlo,Consolas,monospace;font-size:13px;color:var(--ink)}
.prow{display:grid;grid-template-columns:1fr 100px auto;gap:6px;margin-bottom:6px}
.empty{text-align:center;color:var(--mute);padding:30px 10px}
.hide{display:none}
.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:var(--ink);color:#fff;padding:10px 18px;border-radius:30px;font-size:14px;opacity:0;transition:.3s;pointer-events:none}
.toast.on{opacity:1}
</style>
</head>
<body>
<header><h1>Calculadora Olivargas</h1><p>Controle de vendas de perfumes</p></header>
<main>
<div>
  <section class="card">
    <h2>Nova venda</h2>
    <label>Nome da compradora</label><input id="buyer" placeholder="Ex.: Maria Silva" autocomplete="off">
    <label>Perfumes (nome e valor)</label>
    <div id="items"></div>
    <button class="sm" type="button" onclick="addRow()">+ Adicionar outro perfume</button>
    <div class="row2">
      <div><label>Valor total (R$)</label><input id="total" readonly placeholder="0,00" style="background:var(--beige)"></div>
      <div><label>Parcelas</label><input id="n" type="number" min="1" max="60" value="1"></div>
    </div>
    <div class="row2">
      <div><label>Data da compra</label><input id="purchase" type="date"></div>
      <div><label>1º vencimento</label><input id="first" type="date"></div>
    </div>
    <div class="preview" id="prev">Preencha valor, parcelas e 1º vencimento para ver o cálculo.</div>
    <button class="main" onclick="addSale()">Cadastrar venda</button>
  </section>
  <section class="card" style="margin-top:18px">
    <h2>Vendas cadastradas</h2>
    <input id="search" placeholder="Buscar por nome ou perfume..." oninput="renderList()">
    <div class="list" id="list"></div>
  </section>
</div>
<section class="card" id="detail"><div class="empty">Cadastre ou selecione uma venda para ver as parcelas.</div></section>
</main>
<div class="toast" id="toast"></div>

<script>
const KEY='olivargas_vendas_v1';
let sales=load(),sel=null,rep=null,firstTouched=false;
const $=id=>document.getElementById(id);
function load(){try{return JSON.parse(localStorage.getItem(KEY))||[]}catch(e){return[]}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(sales))}catch(e){toast('Não foi possível salvar no navegador')}}
const pad=n=>String(n).padStart(2,'0');
const brl=c=>(c/100).toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const num=c=>(c/100).toFixed(2).replace('.',',');
const fd=i=>i.split('-').reverse().join('/');
const esc=t=>String(t).replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
function todayISO(){const d=new Date();return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`}
function addMonths(iso,k){const[y,m,d]=iso.split('-').map(Number);const t=m-1+k;const yy=y+Math.floor(t/12),mm=((t%12)+12)%12;const last=new Date(yy,mm+1,0).getDate();return `${yy}-${pad(mm+1)}-${pad(Math.min(d,last))}`}
function toCents(s){let v=String(s).trim().replace(/[R$\s]/g,'');if(v.includes(','))v=v.replace(/\./g,'').replace(',','.');const x=parseFloat(v);return isNaN(x)?0:Math.round(x*100)}
function toast(t){const e=$('toast');e.textContent=t;e.classList.add('on');setTimeout(()=>e.classList.remove('on'),2200)}

function buildInst(total,n,first){const base=Math.floor(total/n);let r=[];for(let i=0;i<n;i++){r.push({due:addMonths(first,i),amount:i===n-1?total-base*(n-1):base,paid:0})}return r}
function stats(s){const paid=s.inst.reduce((a,i)=>a+Math.min(i.paid,i.amount),0);const nPaid=s.inst.filter(i=>i.paid>=i.amount).length;const t=todayISO();
  return{paid,rest:s.total-paid,nPaid,nPend:s.inst.length-nPaid,late:s.inst.filter(i=>i.paid<i.amount&&i.due<t).length}}
function status(i){if(i.paid>=i.amount)return['Paga','b-ok'];if(i.paid>0)return['Parcial','b-par'];if(i.due<todayISO())return['Atrasada','b-bad'];return['Pendente','b-pen']}

function preview(){const t=toCents($('total').value),n=parseInt($('n').value),f=$('first').value;const p=$('prev');
  if(!t||!n||n<1||!f){p.textContent='Preencha valor, parcelas e 1º vencimento para ver o cálculo.';return}
  const a=buildInst(t,n,f);const same=a[0].amount===a[n-1].amount;
  p.textContent=`${n}x de ${brl(a[0].amount)}${same?'':' (última de '+brl(a[n-1].amount)+')'} · de ${fd(a[0].due)} até ${fd(a[n-1].due)}`}
['total','n','first'].forEach(i=>$(i).addEventListener('input',preview));
$('first').addEventListener('input',()=>firstTouched=true);
let rows=[{name:'',value:''}];
function renderRows(){$('items').innerHTML=rows.map((r,k)=>`<div class="prow"><input placeholder="Nome do perfume" value="${esc(r.name)}" oninput="rows[${k}].name=this.value" autocomplete="off"><input inputmode="decimal" placeholder="Valor" value="${esc(r.value)}" oninput="rows[${k}].value=this.value;updTotal()">${rows.length>1?`<button class="sm danger" type="button" onclick="rmRow(${k})">✕</button>`:'<span></span>'}</div>`).join('');updTotal()}
function addRow(){rows.push({name:'',value:''});renderRows();const i=$('items').querySelectorAll('input');i[i.length-2].focus()}
function rmRow(k){rows.splice(k,1);renderRows()}
function updTotal(){const t=rows.reduce((a,r)=>a+toCents(r.value),0);$('total').value=t?num(t):'';preview()}
const itemsOf=s=>s.items&&s.items.length?s.items:[{name:s.perfume,value:s.total}];
function prodTxt(s){const a=itemsOf(s);return a.length>1?'🧴 *Produtos:*\n'+a.map(i=>`• ${i.name} · ${brl(i.value)}\n`).join(''):`🧴 *Produto:* ${a[0].name}\n`}
function adminProd(s){const a=itemsOf(s);return a.length>1?'Perfumes:\n'+a.map(i=>`  - ${i.name}: ${brl(i.value)}\n`).join(''):`Perfume: ${a[0].name}\n`}
$('purchase').addEventListener('change',()=>{if(!firstTouched&&$('purchase').value){$('first').value=addMonths($('purchase').value,1);preview()}});

function addSale(){
  const buyer=$('buyer').value.trim(),n=parseInt($('n').value),purchase=$('purchase').value,first=$('first').value;
  const items=rows.filter(r=>r.name.trim()||r.value.trim()).map(r=>({name:r.name.trim(),value:toCents(r.value)}));
  if(!buyer)return toast('Informe o nome da compradora');
  if(!items.length)return toast('Informe ao menos um perfume');
  if(items.some(i=>!i.name||i.value<=0))return toast('Preencha nome e valor de cada perfume');
  const total=items.reduce((a,i)=>a+i.value,0),perfume=items.map(i=>i.name).join(', ');
  if(!n||n<1||n>60)return toast('Parcelas: de 1 a 60');
  if(!purchase||!first)return toast('Informe as datas');
  const s={id:Date.now().toString(36),buyer,perfume,items,total,purchase,first,inst:buildInst(total,n,first)};
  sales.unshift(s);save();sel=s.id;rep=null;
  $('buyer').value='';rows=[{name:'',value:''}];renderRows();$('n').value=1;initDates();preview();
  renderList();renderDetail();toast('Venda cadastrada!');
  if(innerWidth<900)$('detail').scrollIntoView({behavior:'smooth'})}
function initDates(){const t=todayISO();$('purchase').value=t;$('first').value=addMonths(t,1);firstTouched=false}

function renderList(){
  const q=$('search').value.toLowerCase().trim();
  const l=sales.filter(s=>!q||s.buyer.toLowerCase().includes(q)||s.perfume.toLowerCase().includes(q));
  $('list').innerHTML=l.length?l.map(s=>{const st=stats(s);const done=st.rest<=0;
    return `<div class="item ${s.id===sel?'on':''}" onclick="pick('${s.id}')"><div><b>${esc(s.buyer)}</b><small>${esc(s.perfume)} · ${brl(s.total)}</small></div><span class="badge ${done?'b-ok':st.late?'b-bad':'b-pen'}">${done?'Quitada':'Resta '+brl(st.rest)}</span></div>`}).join(''):'<div class="empty">Nenhuma venda encontrada.</div>'}
function pick(id){sel=id;rep=null;renderList();renderDetail();if(innerWidth<900)$('detail').scrollIntoView({behavior:'smooth'})}
const cur=()=>sales.find(s=>s.id===sel);

function renderDetail(){
  const s=cur();if(!s){$('detail').innerHTML='<div class="empty">Cadastre ou selecione uma venda para ver as parcelas.</div>';return}
  const st=stats(s);
  let h=`<h2>${esc(s.buyer)} — ${esc(s.perfume)}</h2>
  <div class="sum"><div class="box"><small>Valor total</small><strong>${brl(s.total)}</strong></div><div class="box"><small>Total pago</small><strong style="color:var(--ok)">${brl(st.paid)}</strong></div><div class="box"><small>Restante</small><strong style="color:${st.rest>0?'var(--warn)':'var(--ok)'}">${brl(st.rest)}</strong></div><div class="box"><small>Parcelas</small><strong>${st.nPaid} pagas · ${st.nPend} pend.</strong></div></div>
  <div style="font-size:13px;color:var(--mute);margin-bottom:10px">Compra em ${fd(s.purchase)} · ${s.inst.length} parcela(s)${st.late?` · <b style="color:var(--bad)">${st.late} em atraso</b>`:''}</div>`;
  s.inst.forEach((i,k)=>{const[t,c]=status(i);const full=i.paid>=i.amount;
    h+=`<div class="inst"><div class="num">${k+1}</div><div><b>${brl(i.amount)}</b><br><small style="color:var(--mute)">Vence em ${fd(i.due)}</small></div><span class="badge ${c}">${t}</span>
    <div class="ctl"><button class="sm" onclick="toggle(${k})">${full?'Desfazer pagamento':'Marcar como paga'}</button><span>Valor pago:</span><input inputmode="decimal" value="${num(i.paid)}" onchange="setPaid(${k},this.value)"><span>${i.paid<i.amount?'Falta '+brl(i.amount-i.paid):''}</span></div></div>`});
  h+=`<div class="actions"><button onclick="showRep('cli')">Relatório da cliente</button><button onclick="showRep('adm')">Relatório administrativo</button><button onclick="makePDF()">Gerar PDF</button><button class="danger" onclick="delSale()">Excluir venda</button></div><div id="rep"></div>`;
  $('detail').innerHTML=h;if(rep)showRep(rep,true)}
function toggle(k){const i=cur().inst[k];i.paid=i.paid>=i.amount?0:i.amount;save();refresh()}
function setPaid(k,v){const i=cur().inst[k];i.paid=Math.max(0,Math.min(toCents(v),i.amount));save();refresh()}
function refresh(){renderList();renderDetail()}
function delSale(){if(!confirm('Excluir esta venda? Essa ação não pode ser desfeita.'))return;sales=sales.filter(s=>s.id!==sel);sel=null;rep=null;save();refresh();toast('Venda excluída')}

function clientText(s){const st=stats(s),n=s.inst.length;
  let t=`✨ *Olivargas Perfumes* ✨\n\nOlá, ${s.buyer}! 💛\nSegue o resumo da sua compra:\n\n${prodTxt(s)}💰 *Valor total:* ${brl(s.total)}\n📅 *Data da compra:* ${fd(s.purchase)}\n📦 *Parcelamento:* ${n}x\n\n*Suas parcelas:*\n`;
  s.inst.forEach((i,k)=>{const ic=i.paid>=i.amount?'✅':i.paid>0?'🔸':'⏳';
    t+=`${ic} ${k+1}/${n} · ${fd(i.due)} · ${brl(i.amount)}${i.paid>=i.amount?' (paga)':i.paid>0?` (pago ${brl(i.paid)}, falta ${brl(i.amount-i.paid)})`:' (pendente)'}\n`});
  t+=`\n💵 *Total pago:* ${brl(st.paid)}\n📌 *Saldo restante:* ${brl(st.rest)}\n`;
  t+=st.rest<=0?'\n🎉 Sua compra está quitada! Muito obrigada pela confiança! 💛':'\nQualquer dúvida, é só chamar. Obrigada pela confiança! 💛';return t}
function adminText(s){const st=stats(s),n=s.inst.length,L='─'.repeat(40);
  let t=`CALCULADORA OLIVARGAS · RELATÓRIO ADMINISTRATIVO\n${L}\nCompradora: ${s.buyer}\n${adminProd(s)}Data da compra: ${fd(s.purchase)}\nPrimeiro vencimento: ${fd(s.first)}\nParcelas: ${n}\nRelatório gerado em: ${fd(todayISO())}\n${L}\nPARCELAS\n`;
  s.inst.forEach((i,k)=>{t+=`${String(k+1).padStart(2,'0')}/${n} | venc. ${fd(i.due)} | valor ${brl(i.amount)} | pago ${brl(Math.min(i.paid,i.amount))} | saldo ${brl(i.amount-Math.min(i.paid,i.amount))} | ${status(i)[0]}\n`});
  t+=`${L}\nRESUMO FINANCEIRO\nValor total da venda: ${brl(s.total)}\nTotal recebido: ${brl(st.paid)} (${(st.paid/s.total*100).toFixed(1).replace('.',',')}%)\nSaldo a receber: ${brl(st.rest)}\nParcelas quitadas: ${st.nPaid}\nParcelas em aberto: ${st.nPend}\nParcelas em atraso: ${st.late}\nSituação: ${st.rest<=0?'QUITADA':st.late?'COM ATRASO':'EM DIA'}`;return t}
function showRep(type,keep){rep=type;const s=cur();if(!s)return;
  $('rep').innerHTML=`<h2>${type==='cli'?'Relatório para a cliente (WhatsApp)':'Relatório administrativo'}</h2><textarea id="reptxt" readonly>${esc(type==='cli'?clientText(s):adminText(s))}</textarea><div class="actions"><button onclick="copyRep()">Copiar texto</button>${type==='cli'?'<button onclick="wpp()">Abrir no WhatsApp</button>':''}</div>`;
  if(!keep)$('rep').scrollIntoView({behavior:'smooth'})}
function copyRep(){const ta=$('reptxt'),v=ta.value;
  const fb=()=>{ta.removeAttribute('readonly');ta.select();ta.setSelectionRange(0,99999);try{document.execCommand('copy');toast('Texto copiado!')}catch(e){toast('Selecione e copie manualmente')}ta.setAttribute('readonly','')};
  if(navigator.clipboard&&window.isSecureContext)navigator.clipboard.writeText(v).then(()=>toast('Texto copiado!'),fb);else fb()}
function wpp(){window.open('https://wa.me/?text='+encodeURIComponent($('reptxt').value),'_blank')}

/* ---------- PDF (gerador próprio, sem bibliotecas) ---------- */
function makePDF(){
  const s=cur();if(!s)return;const st=stats(s),n=s.inst.length;
  const GOLD=[.72,.58,.27],BEI=[.96,.94,.89],INK=[.23,.2,.16],MUT=[.54,.5,.43],OK=[.31,.54,.36],BAD=[.69,.28,.25];
  const pages=[];let c,y;
  const pe=t=>String(t).replace(/[^\x20-\xFF]/g,'?').replace(/[\\()]/g,'\\$&');
  const T=(x,yy,t,sz=10,b=0,col=INK)=>c.push(`BT /F${b?2:1} ${sz} Tf ${col.join(' ')} rg ${x} ${yy} Td (${pe(t)}) Tj ET`);
  const R=(x,yy,w,h,col)=>c.push(`${col.join(' ')} rg ${x} ${yy} ${w} ${h} re f`);
  const head=()=>{R(50,y-6,495,22,BEI);[['Parcela',58],['Vencimento',115],['Valor',205],['Pago',290],['Saldo',375],['Situação',455]].forEach(([t,x])=>T(x,y,t,9,1,GOLD));y-=26};
  const np=()=>{c=[];pages.push(c);y=800};
  np();R(0,762,595,80,BEI);R(0,758,595,4,GOLD);
  T(50,805,'CALCULADORA OLIVARGAS',22,1,GOLD);T(50,782,'Extrato de venda de perfumes',11,0,MUT);
  y=730;T(50,y,'DADOS DA COMPRA',11,1,GOLD);c.push(`${GOLD.join(' ')} RG 0.8 w 50 ${y-6} m 545 ${y-6} l S`);y-=26;
  [['Compradora',s.buyer],...itemsOf(s).map((it,i,a)=>[a.length>1?(i?'':'Produtos'):'Produto',a.length>1?it.name+' - '+brl(it.value):it.name]),['Data da compra',fd(s.purchase)],['Parcelas',n+'x'],['Primeiro vencimento',fd(s.first)]].forEach(([a,b])=>{T(50,y,a+':',10,1,MUT);T(170,y,b,10,0);y-=17});
  y-=14;T(50,y,'RESUMO FINANCEIRO',11,1,GOLD);c.push(`${GOLD.join(' ')} RG 0.8 w 50 ${y-6} m 545 ${y-6} l S`);y-=62;
  [['Valor total',brl(s.total),INK],['Total pago',brl(st.paid),OK],['Saldo restante',brl(st.rest),st.rest>0?BAD:OK],['Pagas / pendentes',st.nPaid+' / '+st.nPend,INK]].forEach(([a,b,col],k)=>{const x=50+k*125;R(x,y,117,48,BEI);T(x+8,y+32,a.toUpperCase(),7,1,MUT);T(x+8,y+13,b,13,1,col)});
  y-=36;T(50,y,'PARCELAS',11,1,GOLD);c.push(`${GOLD.join(' ')} RG 0.8 w 50 ${y-6} m 545 ${y-6} l S`);y-=28;head();
  s.inst.forEach((i,k)=>{if(y<70){np();head()}const p=Math.min(i.paid,i.amount),sit=status(i)[0];
    T(58,y,`${k+1}/${n}`);T(115,y,fd(i.due));T(205,y,brl(i.amount));T(290,y,brl(p),10,0,p>0?OK:INK);T(375,y,brl(i.amount-p));T(455,y,sit,10,1,sit==='Paga'?OK:sit==='Atrasada'?BAD:INK);
    c.push(`0.9 0.87 0.8 RG 0.5 w 50 ${y-7} m 545 ${y-7} l S`);y-=21});
  y-=14;if(y<60){np()}T(50,y,st.rest<=0?'Compra quitada. Obrigada pela confiança!':'Saldo a pagar: '+brl(st.rest),12,1,st.rest<=0?OK:GOLD);
  pages.forEach((p,i)=>{c=p;c.push(`${GOLD.join(' ')} RG 0.8 w 50 42 m 545 42 l S`);T(50,28,'Calculadora Olivargas · gerado em '+fd(todayISO()),8,0,MUT);T(500,28,`Página ${i+1}/${pages.length}`,8,0,MUT)});
  const objs=[];objs[1]='<< /Type /Catalog /Pages 2 0 R >>';
  objs[2]=`<< /Type /Pages /Kids [${pages.map((_,i)=>`${5+2*i} 0 R`).join(' ')}] /Count ${pages.length} >>`;
  objs[3]='<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica /Encoding /WinAnsiEncoding >>';
  objs[4]='<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica-Bold /Encoding /WinAnsiEncoding >>';
  pages.forEach((p,i)=>{const body=p.join('\n');objs[5+2*i]=`<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Resources << /Font << /F1 3 0 R /F2 4 0 R >> >> /Contents ${6+2*i} 0 R >>`;objs[6+2*i]=`<< /Length ${body.length} >>\nstream\n${body}\nendstream`});
  let out='%PDF-1.4\n',off=[];for(let k=1;k<objs.length;k++){off[k]=out.length;out+=`${k} 0 obj\n${objs[k]}\nendobj\n`}
  const xs=out.length;out+=`xref\n0 ${objs.length}\n0000000000 65535 f \n`;for(let k=1;k<objs.length;k++)out+=String(off[k]).padStart(10,'0')+' 00000 n \n';
  out+=`trailer\n<< /Size ${objs.length} /Root 1 0 R >>\nstartxref\n${xs}\n%%EOF`;
  const u=new Uint8Array(out.length);for(let k=0;k<out.length;k++)u[k]=out.charCodeAt(k)&255;
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([u],{type:'application/pdf'}));
  a.download='Olivargas - '+s.buyer.replace(/[^\w\u00C0-\u00FF ]/g,'').trim()+'.pdf';document.body.appendChild(a);a.click();a.remove();toast('PDF gerado!')}

initDates();renderRows();renderList();
</script>
</body>
</html>
