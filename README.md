# karaoke
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="referrer" content="strict-origin-when-cross-origin">
<meta name="theme-color" content="#1626b8">
<title>Karaokê</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@75..125,400..900&display=swap" rel="stylesheet">
<style>
:root{--azul:#1626b8;--fundo:#0c1572;--trilho:#3c4be0;--amarelo:#ffe34d;--branco:#fff;--suave:#c9d0ff;--rosa:#ff5fa8}
*{box-sizing:border-box;margin:0}
body{background:var(--azul);color:var(--branco);font:500 16px/1.4 Archivo,system-ui,sans-serif;padding-bottom:calc(24px + env(safe-area-inset-bottom))}
button,input,select{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none}
:focus-visible{outline:3px solid var(--amarelo);outline-offset:2px}
[hidden]{display:none!important}
main{max-width:560px;margin:auto}
#tela{position:sticky;top:0;z-index:2;background:#000;aspect-ratio:16/9;min-height:200px;width:100%}
#tela iframe{position:absolute;inset:0;width:100%;height:100%;border:0}
#vazio{position:absolute;inset:0;display:grid;place-content:center;text-align:center;padding:16px;background:var(--fundo);color:var(--suave)}
.bloco{padding:16px}
#letra{position:relative;font-size:clamp(30px,10.5vw,54px);font-weight:900;font-stretch:112%;line-height:1.05;letter-spacing:-.02em;white-space:nowrap;text-align:center;user-select:none}
#cheia{position:absolute;inset:0;color:var(--amarelo);clip-path:inset(0 calc(100% - var(--n,0%)) 0 0)}
#aviso{min-height:2.8em;margin:8px 0 12px;text-align:center;color:var(--suave);font-size:15px}
#mic{width:100%;padding:17px;border-radius:999px;background:var(--amarelo);color:#10186e;font-weight:800;font-size:19px}
#mic.on{background:var(--rosa);color:#30001a}
.linha{display:grid;grid-template-columns:104px 1fr 62px;gap:10px;align-items:center;min-height:46px}
.linha output{text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
input[type=range]{width:100%;height:34px;accent-color:var(--amarelo)}
nav{display:grid;grid-template-columns:repeat(4,1fr);border-bottom:2px solid var(--trilho)}
nav button{padding:13px 2px;font-weight:700;font-size:15px;color:var(--suave);border-bottom:4px solid transparent;margin-bottom:-2px}
nav button[aria-selected=true]{color:#fff;border-color:var(--amarelo)}
.campo{display:flex;gap:8px}
.campo input{flex:1;min-width:0}
input[type=url],select{background:var(--fundo);border:2px solid var(--trilho);border-radius:10px;padding:11px 12px;width:100%}
::placeholder{color:#a4aef5}
.btn{padding:11px 15px;border-radius:10px;background:var(--trilho);font-weight:700;color:#fff;text-decoration:none;display:inline-block}
.btns{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
#fila{list-style:none;padding:0;margin-top:8px}
#fila li{display:flex;align-items:center;gap:6px;border-top:1px solid var(--trilho)}
#fila .m{flex:1;min-width:0;display:flex;gap:10px;align-items:center;text-align:left;padding:9px 0}
#fila img{width:64px;height:36px;object-fit:cover;background:var(--fundo)}
#fila span{overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;font-size:15px}
#fila .atual span{color:var(--amarelo);font-weight:700}
#fila .x{padding:12px;color:var(--suave)}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chips button{padding:9px 13px;border-radius:999px;border:2px solid var(--trilho);font-weight:600;font-size:15px}
.chips button[aria-pressed=true]{background:#fff;color:#10186e;border-color:#fff}
#eq{display:grid;grid-template-columns:repeat(10,1fr);margin:18px -6px 10px;text-align:center;font-size:12px;font-variant-numeric:tabular-nums}
.fad{height:190px;margin:4px 0;position:relative;touch-action:none;cursor:ns-resize}
.fad::before{content:"";position:absolute;left:calc(50% - 3px);width:6px;top:0;bottom:0;border-radius:3px;background:linear-gradient(var(--fundo) 49.5%,var(--suave) 49.5% 50.5%,var(--fundo) 50.5%)}
.fad i{position:absolute;left:calc(50% - 14px);width:28px;height:20px;margin-top:-10px;border-radius:5px;background:var(--amarelo);border-bottom:4px solid #c9a900}
h2{font-size:17px;font-weight:800;margin:22px 0 8px}
h2:first-child{margin-top:0}
.nota{color:var(--suave);font-size:14px;margin-top:8px}
.nota a{color:#fff}
.chave{display:flex;align-items:center;gap:10px;min-height:44px}
.chave input{width:22px;height:22px;accent-color:var(--amarelo)}
</style>
</head>
<body>
<main>
<div id="tela"><div id="yt"></div><div id="vazio">Cole o link de um karaokê do YouTube para começar.</div></div>

<section class="bloco">
  <div id="letra" aria-hidden="true">Solta a voz<div id="cheia">Solta a voz</div></div>
  <p id="aviso" role="status">Conecte a caixa no Bluetooth do celular e ligue o microfone.</p>
  <button id="mic">Ligar microfone</button>
  <div class="linha" style="margin-top:12px"><label for="voz">Voz</label><input type="range" id="voz" min="0" max="400" step="5"><output></output></div>
  <div class="linha" id="lm"><label for="musica">Música</label><input type="range" id="musica" min="0" max="100"><output></output></div>
  <p class="nota" id="nios" hidden>No iPhone, a música segue os botões de volume do aparelho. Equilibre pelo volume da voz.</p>
</section>

<nav role="tablist">
  <button role="tab" data-t="musicas" aria-selected="true">Músicas</button>
  <button role="tab" data-t="equal" aria-selected="false">Equalizar</button>
  <button role="tab" data-t="efeitos" aria-selected="false">Efeitos</button>
  <button role="tab" data-t="ruido" aria-selected="false">Ruído</button>
</nav>

<section class="bloco" id="musicas">
  <form class="campo" id="form"><input type="url" id="link" inputmode="url" placeholder="Link do YouTube" aria-label="Link do YouTube"><button class="btn">Adicionar</button></form>
  <div class="btns"><button class="btn" id="colar">Colar link copiado</button><a class="btn" target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=karaok%C3%AA">Procurar no YouTube</a></div>
  <ul id="fila"></ul>
  <p class="nota" id="semfila">No YouTube, abra a música, toque em Compartilhar, depois em Copiar link, e volte aqui.</p>
</section>

<section class="bloco" id="equal" hidden>
  <div class="chips" id="presets"></div>
  <div id="eq"></div>
  <p class="nota">Arraste para ajustar. Toque duas vezes para zerar a faixa. O que você mexer fica salvo em Livre. O equalizador age na voz.</p>
</section>

<section class="bloco" id="efeitos" hidden>
  <div class="linha"><label for="eco">Eco</label><input type="range" id="eco" min="0" max="100"><output></output></div>
  <div class="linha"><label for="tempo">Repetição</label><input type="range" id="tempo" min="80" max="600" step="10"><output></output></div>
  <div class="linha"><label for="sala">Ambiente</label><input type="range" id="sala" min="0" max="100"><output></output></div>
  <div class="linha"><label for="nivel">Nivelar voz</label><input type="range" id="nivel" min="0" max="100"><output></output></div>
  <p class="nota">Nivelar aproxima o volume das partes baixas e altas do seu canto.</p>
</section>

<section class="bloco" id="ruido" hidden>
  <h2>Redução de ruído</h2>
  <div class="chips" id="red"><button data-v="0">Desligada</button><button data-v="1">Leve</button><button data-v="2">Forte</button></div>
  <div class="btns"><button class="btn" id="medir">Medir o ruído do ambiente</button></div>
  <p class="nota">Ligue o microfone, deixe a música tocando e fique 3 segundos sem cantar.</p>
  <h2>Silêncio entre as frases</h2>
  <div class="linha"><label for="corte">Corte</label><input type="range" id="corte" min="-80" max="-20"><output></output></div>
  <label class="chave"><input type="checkbox" id="anti"> Cortar microfonia automaticamente</label>
  <h2>Microfone em uso</h2>
  <select id="disp" aria-label="Microfone em uso"><option value="">Ligue o microfone para escolher</option></select>
  <h2>Atraso da voz</h2>
  <button class="btn" id="atraso">Medir atraso</button>
  <p class="nota" id="ratraso">Toca um apito curto na caixa e mede quanto tempo ele leva para voltar.</p>
</section>
</main>

<!-- Processamento da voz: roda fora da tela, em blocos de 128 amostras -->
<script type="text/plain" id="dsp">
const N=512,H=128;
class Voz extends AudioWorkletProcessor{
  constructor(){
    super();
    this.e=new Float32Array(N);this.o=new Float32Array(N);this.re=new Float32Array(N);this.im=new Float32Array(N);
    this.w=Float32Array.from({length:N},(_,i)=>Math.sqrt(.5-.5*Math.cos(2*Math.PI*i/N)));
    this.c=Float32Array.from({length:N/2},(_,i)=>Math.cos(2*Math.PI*i/N));
    this.s=Float32Array.from({length:N/2},(_,i)=>Math.sin(2*Math.PI*i/N));
    this.p=new Float32Array(N/2+1);this.m=new Float32Array(N/2+1);this.r=new Float32Array(N/2+1);this.g=new Float32Array(N/2+1).fill(1);
    this.red=1;this.corte=-60;this.fixo=false;this.cal=0;this.ap=null;
    this.porta=0;this.seg=0;this.t=0;this.pico=0;this.sobe=Math.pow(10,.15*H/sampleRate);
    this.port.onmessage=({data:d})=>{
      if('red' in d)this.red=d.red;
      if('corte' in d)this.corte=d.corte;
      if(d.medir){this.cal=Math.round(3*sampleRate/H);this.tot=this.cal;this.soma=new Float32Array(N/2+1);this.nv=[];}
      if(d.apito)this.ap={i:0,s:Float32Array.from(d.apito),g:new Float32Array(Math.round(sampleRate*1.2))};
    };
  }
  fft(re,im,inv){
    for(let i=1,j=0;i<N;i++){let b=N>>1;for(;j&b;b>>=1)j^=b;j^=b;if(i<j){let t=re[i];re[i]=re[j];re[j]=t;t=im[i];im[i]=im[j];im[j]=t;}}
    for(let L=2;L<=N;L<<=1){const h=L>>1,q=N/L;for(let i=0;i<N;i+=L)for(let k=0;k<h;k++){
      const c=this.c[k*q],s=inv?this.s[k*q]:-this.s[k*q],a=i+k,b=a+h,x=re[b]*c-im[b]*s,y=re[b]*s+im[b]*c;
      re[b]=re[a]-x;im[b]=im[a]-y;re[a]+=x;im[a]+=y;}}
  }
  process([ent],[sai]){
    const x=ent[0],y=sai[0];if(!x)return true;
    if(this.ap){ // teste de atraso: toca o apito e grava o retorno
      const a=this.ap;for(let i=0;i<H;i++,a.i++){y[i]=a.s[a.i]||0;if(a.i<a.g.length)a.g[a.i]=x[i];}
      if(a.i>=a.g.length){this.port.postMessage({volta:a.g});this.ap=null;}
      return true;
    }
    const {e,o,re,im,w,p,m,r,g}=this;
    e.copyWithin(0,H);e.set(x,N-H);
    for(let i=0;i<N;i++){re[i]=e[i]*w[i];im[i]=0;}
    this.fft(re,im,false);
    const M=N/2,acima=[0,2,4][this.red],piso=[1,.3,.08][this.red],apr=this.cal>this.tot/3;
    for(let k=0;k<=M;k++){
      const q=re[k]*re[k]+im[k]*im[k];
      p[k]=.75*p[k]+.25*q;m[k]=.97*m[k]+.03*q;
      if(this.cal&&apr)this.soma[k]+=q;
      if(!this.fixo)r[k]=this.t<150?m[k]:Math.min(r[k]*this.sobe,m[k]+1e-12);
      let a=1;
      if(this.red){const rr=this.fixo?r[k]:r[k]*1.8;a=Math.max(piso,Math.sqrt(Math.max(0,1-acima*rr/(p[k]+1e-12))));}
      g[k]+=(a-g[k])*(a>g[k]?.6:.15);
    }
    for(let k=0;k<=M;k++){
      const a=k&&k<M?(g[k-1]+2*g[k]+g[k+1])/4:g[k];
      re[k]*=a;im[k]*=a;if(k&&k<M){re[N-k]=re[k];im[N-k]=-im[k];}
    }
    this.fft(re,im,true);
    for(let i=0;i<N;i++)o[i]+=re[i]*w[i]/(2*N);
    let en=0;for(let i=0;i<H;i++)en+=o[i]*o[i];
    const db=10*Math.log10(en/H+1e-10);
    if(this.cal){
      if(!apr)this.nv.push(db);
      this.cal--;
      if(this.cal===Math.floor(this.tot/3)){const n=this.tot-this.cal;for(let k=0;k<=M;k++)r[k]=this.soma[k]/n;this.fixo=true;}
      if(!this.cal){this.nv.sort((a,b)=>a-b);this.port.postMessage({corte:Math.round(this.nv[Math.floor(this.nv.length*.95)]+5)});}
    }
    if(db>this.corte)this.seg=.2*sampleRate;else if(db<this.corte-4)this.seg-=H;
    const alvo=this.seg>0?1:.03,v=alvo>this.porta?1/(.004*sampleRate):1/(.12*sampleRate);
    for(let i=0;i<H;i++){this.porta+=(alvo-this.porta)*v;y[i]=o[i]*this.porta;}
    o.copyWithin(0,H);o.fill(0,N-H);
    this.pico=Math.max(this.pico,db+20*Math.log10(this.porta+1e-5));
    if(++this.t%12===0){this.port.postMessage({n:this.pico});this.pico=-120;}
    return true;
  }
}
registerProcessor('voz',Voz);
</script>

<script>
const $=id=>document.getElementById(id);
const IOS=/iP(hone|ad|od)/.test(navigator.userAgent)||(/Mac/.test(navigator.userAgent)&&navigator.maxTouchPoints>1);
const FX=[31,62,125,250,500,1000,2000,4000,8000,16000];
const PRE={
  'Natural':[0,0,0,0,0,0,0,0,0,0],
  'Karaokê':[-6,-4,-1,-1,0,1,2,3,2,1],
  'Voz clara':[-8,-6,-3,-2,-1,1,3,4,3,2],
  'Encorpar':[-4,0,3,3,1,0,1,2,1,0],
  'Sertanejo':[-6,-3,1,1,-1,1,3,3,2,1],
  'Pagode':[-6,-3,0,1,0,1,2,2,3,2],
  'Forró':[-6,-4,0,-1,-1,2,4,3,1,0],
  'Rock':[-6,-4,-1,-2,-1,2,4,4,2,0],
  'Gospel':[-6,-2,2,1,-1,0,2,3,3,3],
  'Locutor':[-8,0,4,2,-2,0,2,3,1,-2],
  'Menos microfonia':[-12,-8,-4,-2,-1,0,-2,-3,-4,-6]
};
let S={voz:120,musica:70,eco:22,tempo:260,sala:18,nivel:50,red:1,corte:-60,anti:true,pre:'Karaokê',livre:Array(10).fill(0),fila:[]};
try{S={...S,...JSON.parse(localStorage.getItem('karaoke')||'{}')};}catch(e){}
const salvar=()=>{try{localStorage.setItem('karaoke',JSON.stringify(S));}catch(e){}};
const aviso=t=>{$('aviso').textContent=t;};
const banda=()=>S.pre==='Livre'?S.livre:PRE[S.pre]||PRE.Natural;

/* ---------- Áudio da voz ---------- */
let ctx,A=null,fluxo=null,ligando=false,vigia=0,trava=null,atual=-1;
const suave=(p,v)=>p.setTargetAtTime(v,ctx.currentTime,.03);

function impulso(seg){ // ambiente artificial, sem arquivo externo
  const n=Math.round(ctx.sampleRate*seg),b=ctx.createBuffer(2,n,ctx.sampleRate);
  for(let c=0;c<2;c++){const d=b.getChannelData(c);let z=0;for(let i=0;i<n;i++){const t=i/n;z+=((Math.random()*2-1)-z)*(.75-.55*t);d[i]=z*Math.pow(1-t,3);}}
  return b;
}
function filtro(tipo,f,q=.7,g=0){const b=ctx.createBiquadFilter();b.type=tipo;b.frequency.value=f;b.Q.value=q;b.gain.value=g;return b;}
function ligarEm(...nos){nos.reduce((a,b)=>(a.connect(b),b));}
const ganho=v=>{const g=ctx.createGain();g.gain.value=v;return g;};

async function montar(){
  const url=URL.createObjectURL(new Blob([$('dsp').textContent],{type:'text/javascript'}));
  await ctx.audioWorklet.addModule(url);URL.revokeObjectURL(url);
  const a={};
  a.fonte=ctx.createMediaStreamSource(fluxo);
  a.dsp=new AudioWorkletNode(ctx,'voz',{numberOfInputs:1,numberOfOutputs:1,outputChannelCount:[1]});
  a.dsp.port.onmessage=daVoz;
  a.olho=ctx.createAnalyser();a.olho.fftSize=4096;a.olho.smoothingTimeConstant=0;
  a.not=[0,1,2,3].map(()=>filtro('peaking',1000,14,0));
  a.eq=FX.map(f=>filtro('peaking',Math.min(f,ctx.sampleRate*.45),1.3,0));
  a.comp=ctx.createDynamicsCompressor();a.comp.attack.value=.005;a.comp.release.value=.16;a.comp.knee.value=14;
  a.bus=ganho(1);a.vol=ganho(0);
  a.lim=ctx.createDynamicsCompressor();a.lim.threshold.value=-6;a.lim.ratio.value=20;a.lim.knee.value=2;a.lim.attack.value=.002;a.lim.release.value=.08;
  ligarEm(a.fonte,filtro('highpass',90),a.dsp,...a.not,...a.eq,a.comp,a.bus,a.vol,a.lim,ganho(.78),ctx.destination);
  a.dsp.connect(a.olho);
  a.conv=ctx.createConvolver();a.conv.buffer=impulso(1.8);a.sala=ganho(0);
  ligarEm(a.comp,a.conv,filtro('highpass',220),a.sala,a.bus);
  a.del=ctx.createDelay(1);a.volta=ganho(.35);a.eco=ganho(0);const lp=filtro('lowpass',3800);
  ligarEm(a.comp,a.del,lp,a.eco,a.bus);ligarEm(lp,a.volta,a.del);
  return a;
}
function aplicar(){
  if(!A)return;
  suave(A.vol.gain,S.voz/100);suave(A.eco.gain,S.eco/100*.8);suave(A.del.delayTime,S.tempo/1000);suave(A.volta.gain,.2+S.eco/100*.35);
  suave(A.sala.gain,S.sala/100*1.4);suave(A.comp.threshold,-6-S.nivel*.3);suave(A.comp.ratio,1.5+S.nivel*.035);
  banda().forEach((g,i)=>suave(A.eq[i].gain,g));
  A.dsp.port.postMessage({red:S.red,corte:S.corte});
}
const BT=/bluetooth|hands.?free|headset|airpod|buds|jbl|ag audio/i;
async function abrirMic(id){
  return navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false,channelCount:1,...(id?{deviceId:{exact:id}}:{})}});
}
const parar=f=>f&&f.getTracks().forEach(t=>{t.onended=null;t.stop();});

async function ligar(id){
  if(ligando)return;ligando=true;aviso('Abrindo o microfone...');
  try{
    if(!navigator.mediaDevices||!window.AudioWorkletNode)throw {name:'Antigo'};
    const as=navigator.audioSession;
    if(as)as.type='auto';
    fluxo=await abrirMic(id);
    let ds=(await navigator.mediaDevices.enumerateDevices()).filter(d=>d.kind==='audioinput'&&d.deviceId);
    // O microfone da caixa derrubaria o som para qualidade de ligação: prefere o do celular
    if(!id){
      const usado=fluxo.getAudioTracks()[0].getSettings().deviceId,u=ds.find(d=>d.deviceId===usado);
      const cel=ds.find(d=>/speakerphone|viva.?voz|iphone|ipad|built|intern|embutid/i.test(d.label))||ds.find(d=>d.deviceId!=='default'&&!BT.test(d.label));
      if(cel&&cel.deviceId!==usado&&(!u||BT.test(u.label)||u.deviceId==='default')){parar(fluxo);fluxo=await abrirMic(cel.deviceId);}
    }
    if(as)as.type='play-and-record'; // no iPhone, ajuda a mandar o som de volta para a caixa
    ctx=new (window.AudioContext||window.webkitAudioContext)({latencyHint:'interactive'});
    await ctx.resume();
    A=await montar();aplicar();
    const faixa=fluxo.getAudioTracks()[0];
    faixa.onended=()=>desligar('O celular fechou o microfone. Ligue de novo para continuar.');
    const em=faixa.getSettings().deviceId;
    $('disp').innerHTML='';ds.forEach((d,i)=>$('disp').add(new Option(d.label||'Microfone '+(i+1),d.deviceId,false,d.deviceId===em)));
    ctx.onstatechange=()=>{if(ctx&&ctx.state!=='running'&&ctx.state!=='closed')aviso('O som foi pausado pelo celular. Toque na tela para voltar.');};
    $('mic').textContent='Desligar microfone';$('mic').className='on';
    aviso(BT.test(faixa.label)?'O microfone em uso é o da caixa. Troque na aba Ruído para melhorar o som.':'Microfone ligado. Cante perto do celular e longe da caixa.');
    vigia=setInterval(cacarMicrofonia,80);atual=0;
    try{trava=await navigator.wakeLock.request('screen');}catch(e){}
  }catch(e){
    desligar({NotAllowedError:'Microfone bloqueado. Libere o acesso nas configurações do navegador para este site.',
      NotFoundError:'Nenhum microfone encontrado neste aparelho.',NotReadableError:'Outro app está usando o microfone. Feche-o e tente de novo.',
      Antigo:'Abra pelo endereço https do GitHub Pages, no Chrome ou Safari atualizado.'}[e.name]||'Não foi possível abrir o microfone ('+(e.name||'erro')+'). Tente de novo.');
  }
  ligando=false;
}
function desligar(msg){
  clearInterval(vigia);parar(fluxo);fluxo=null;A=null;
  if(ctx){ctx.onstatechange=null;ctx.close().catch(()=>{});ctx=null;}
  if(trava){trava.release().catch(()=>{});trava=null;}
  if(navigator.audioSession){navigator.audioSession.type='playback';navigator.audioSession.type='auto';}
  $('mic').textContent='Ligar microfone';$('mic').className='';$('cheia').style.setProperty('--n','0%');
  $('medir').disabled=$('atraso').disabled=false;
  aviso(msg||'Microfone desligado.');
}
function daVoz({data:d}){
  if('n' in d){const v=Math.max(0,Math.min(100,(d.n+55)*2.2));$('cheia').style.setProperty('--n',v+'%');}
  if('corte' in d){S.corte=Math.max(-80,Math.min(-20,d.corte));$('corte').value=S.corte;mostrar('corte');salvar();aplicar();$('medir').disabled=false;aviso('Ruído medido. Pode cantar.');}
  if(d.volta)calcularAtraso(d.volta);
}

/* Microfonia: um tom puro, parado e sem harmônicos. A voz cantada tem harmônicos. */
let susp={b:0,n:0,db:0},prox=0;
function cacarMicrofonia(){
  if(!A||!S.anti)return;
  const d=new Float32Array(A.olho.frequencyBinCount);A.olho.getFloatFrequencyData(d);
  const hz=ctx.sampleRate/4096,ini=Math.ceil(180/hz),fim=Math.min(d.length-30,Math.floor(9000/hz));
  let b=ini;for(let i=ini;i<fim;i++)if(d[i]>d[b])b=i;
  const perto=i=>{let m=-200;for(let k=-3;k<=3;k++)m=Math.max(m,d[Math.round(i)+k]??-200);return m;};
  let viz=0;for(let k=9;k<25;k++)viz+=(d[b-k]??-120)+d[b+k];viz/=32;
  const puro=d[b]>-50&&d[b]-viz>24&&[b*2,b*3,b/2].every(h=>perto(h)<d[b]-26);
  if(!puro||Math.abs(b-susp.b)>1||d[b]<susp.db-2){susp={b,n:puro?1:0,db:d[b]};return;}
  susp.db=Math.max(susp.db,d[b]);
  if(++susp.n<6)return;
  susp.n=0;const f=b*hz;
  let q=A.not.find(n=>n.gain.value<-1&&Math.abs(n.frequency.value/f-1)<.04);
  if(!q){q=A.not[prox++%4];q.gain.value=0;q.frequency.value=f;}
  q.gain.value=Math.max(-36,q.gain.value-12);
  aviso('Microfonia cortada em '+Math.round(f)+' Hz. Afaste o celular da caixa.');
}

/* Atraso: compara o apito enviado com o som que voltou ao microfone */
let apito;
function medirAtraso(){
  if(!A){aviso('Ligue o microfone primeiro.');return;}
  if(player&&player.pauseVideo)player.pauseVideo();
  const sr=ctx.sampleRate,n=Math.round(sr*.06);
  apito=Array.from({length:n},(_,i)=>{const t=i/sr;return .6*Math.sin(Math.PI*i/n)**2*Math.sin(2*Math.PI*(900*t+2100/(2*.06)*t*t));});
  $('atraso').disabled=true;$('ratraso').textContent='Medindo. Fique em silêncio.';
  A.dsp.port.postMessage({apito});
}
function calcularAtraso(g){
  let melhor=0,em=0,e=0;for(const v of g)e+=v*v;
  for(let i=0;i<g.length-apito.length;i++){let s=0;for(let k=0;k<apito.length;k+=2)s+=g[i+k]*apito[k];if(Math.abs(s)>melhor){melhor=Math.abs(s);em=i;}}
  let ea=0;for(const v of apito)ea+=v*v;
  const nota=melhor*2/Math.sqrt(ea*e+1e-12),ms=Math.round((em+384)/ctx.sampleRate*1000);
  $('atraso').disabled=false;
  $('ratraso').textContent=nota<.15?'O apito não voltou. Aumente o volume da caixa e aproxime o celular.':'Sua voz sai na caixa '+ms+' ms depois de você cantar.'+(ms>120?' Para cantar no tempo, siga a música e não a sua voz na caixa.':'');
}

/* ---------- YouTube ---------- */
let player=null,pronto=false,tocando=-1,espera=0;
function idDe(t){
  t=(t||'').trim();if(/^[\w-]{11}$/.test(t))return t;
  const u=t.match(/https?:\/\/\S+/);if(!u)return null;
  try{const x=new URL(u[0]);if(!/(^|\.)(youtube\.com|youtu\.be|youtube-nocookie\.com)$/.test(x.hostname))return null;
    const c=x.searchParams.get('v')||x.pathname.split('/').filter(Boolean).pop();return /^[\w-]{11}$/.test(c||'')?c:null;}catch(e){return null;}
}
function carregarApi(){const s=document.createElement('script');s.src='https://www.youtube.com/iframe_api';s.onerror=()=>{$('vazio').textContent='Sem conexão com o YouTube. Verifique a internet e recarregue a página.';};document.head.append(s);}
window.onYouTubeIframeAPIReady=()=>{pronto=true;if(tocando>=0)tocar(tocando);};
function tocar(i){
  tocando=i;desenharFila();const m=S.fila[i];if(!m||!pronto)return;
  $('vazio').hidden=true;clearTimeout(espera);
  espera=setTimeout(()=>{if(player&&player.getPlayerState&&![1,3].includes(player.getPlayerState()))aviso('Toque no vídeo para começar a música.');},3500);
  if(player&&player.loadVideoById){player.loadVideoById(m.id);return;}
  if(player)return;
  player=new YT.Player('yt',{videoId:m.id,playerVars:{autoplay:1,playsinline:1,rel:0,origin:location.origin},events:{
    onReady:e=>{e.target.setVolume(S.musica);const q=S.fila[tocando];if(q&&q.id!==m.id)e.target.loadVideoById(q.id);else e.target.playVideo();},
    onStateChange:e=>{
      if(e.data===1){player.setVolume(S.musica);const q=S.fila[tocando],v=player.getVideoData&&player.getVideoData();if(q&&v&&v.title&&v.video_id===q.id&&q.t!==v.title){q.t=v.title;salvar();desenharFila();}}
      if(e.data===0&&tocando+1<S.fila.length)tocar(tocando+1);
    },
    onError:e=>aviso([101,150].includes(e.data)?'O dono deste vídeo não permite tocar fora do YouTube. Escolha outra versão da música.':e.data===100?'Este vídeo foi removido ou é privado.':e.data===153?'O YouTube só toca pelo endereço do GitHub Pages, não pelo arquivo aberto direto.':'O YouTube não conseguiu tocar este vídeo (erro '+e.data+').')
  }});
}
function adicionar(t){
  const id=idDe(t);if(!id){aviso('Esse link não é de um vídeo do YouTube.');return;}
  S.fila.push({id,t:''});$('link').value='';salvar();desenharFila();
  const parado=!player||!player.getPlayerState||[-1,0,5].includes(player.getPlayerState());
  if(tocando<0||parado)tocar(S.fila.length-1);else aviso('Música na fila.');
}
function desenharFila(){
  $('semfila').hidden=S.fila.length>0;$('fila').innerHTML='';
  S.fila.forEach((m,i)=>{
    const li=document.createElement('li'),b=document.createElement('button'),im=new Image(),s=document.createElement('span'),x=document.createElement('button');
    li.className=i===tocando?'atual':'';b.className='m';im.src='https://i.ytimg.com/vi/'+m.id+'/default.jpg';im.alt='';s.textContent=m.t||'Música '+(i+1);
    b.append(im,s);b.onclick=()=>tocar(i);
    x.className='x';x.textContent='Tirar';x.setAttribute('aria-label','Tirar '+s.textContent);
    x.onclick=()=>{S.fila.splice(i,1);if(i<tocando)tocando--;else if(i===tocando)tocando=S.fila.length?i-1:-1;salvar();desenharFila();};
    li.append(b,x);$('fila').append(li);
  });
}

/* ---------- Tela ---------- */
const UN={voz:'%',musica:'%',eco:'%',tempo:' ms',sala:'%',nivel:'%',corte:' dB'};
const mostrar=k=>{$(k).parentNode.querySelector('output').textContent=S[k]+UN[k];};
Object.keys(UN).forEach(k=>{$(k).value=S[k];mostrar(k);$(k).oninput=e=>{S[k]=+e.target.value;mostrar(k);salvar();if(k==='musica'){if(player&&player.setVolume)player.setVolume(S.musica);}else aplicar();};});

function desenharEq(){
  document.querySelectorAll('#presets button').forEach(b=>b.setAttribute('aria-pressed',b.textContent===S.pre));
  banda().forEach((g,i)=>{const c=$('eq').children[i],f=c.children[1];c.children[0].textContent=(g>0?'+':'')+g;f.firstChild.style.top=(12-g)/24*100+'%';f.setAttribute('aria-valuenow',g);});
}
function mexer(i,g){
  if(S.pre!=='Livre'){S.livre=[...banda()];S.pre='Livre';}
  S.livre[i]=Math.max(-12,Math.min(12,Math.round(g*2)/2));desenharEq();aplicar();salvar();
}
[...Object.keys(PRE),'Livre'].forEach(n=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>{S.pre=n;desenharEq();aplicar();salvar();};$('presets').append(b);});
FX.forEach((f,i)=>{
  const c=document.createElement('div'),v=document.createElement('div'),d=document.createElement('div'),r=document.createElement('div');
  d.className='fad';d.tabIndex=0;d.append(document.createElement('i'));r.textContent=f<1000?f:f/1000+'k';
  Object.entries({role:'slider','aria-label':f+' Hz','aria-valuemin':-12,'aria-valuemax':12,'aria-orientation':'vertical'}).forEach(([k,x])=>d.setAttribute(k,x));
  let y0=null,g0=0,ult=0;
  d.onpointerdown=e=>{const t=Date.now();if(t-ult<300){mexer(i,0);ult=0;return;}ult=t;y0=e.clientY;g0=banda()[i];d.setPointerCapture(e.pointerId);};
  d.onpointermove=e=>{if(y0!==null&&Math.abs(e.clientY-y0)>2)mexer(i,g0-(e.clientY-y0)/d.clientHeight*24);};
  d.onpointerup=d.onpointercancel=()=>{y0=null;};
  d.onkeydown=e=>{const p={ArrowUp:1,ArrowRight:1,ArrowDown:-1,ArrowLeft:-1}[e.key];if(p){e.preventDefault();mexer(i,banda()[i]+p);}};
  c.append(v,d,r);$('eq').append(c);
});
document.querySelectorAll('nav button').forEach(b=>b.onclick=()=>document.querySelectorAll('nav button').forEach(o=>{o.setAttribute('aria-selected',o===b);$(o.dataset.t).hidden=o!==b;}));
const desenharRed=()=>document.querySelectorAll('#red button').forEach(b=>b.setAttribute('aria-pressed',+b.dataset.v===S.red));
document.querySelectorAll('#red button').forEach(b=>b.onclick=()=>{S.red=+b.dataset.v;desenharRed();aplicar();salvar();});
$('anti').checked=S.anti;$('anti').onchange=e=>{S.anti=e.target.checked;if(!S.anti&&A)A.not.forEach(n=>n.gain.value=0);salvar();};
$('mic').onclick=()=>fluxo?desligar():ligar();
$('disp').onchange=e=>{if(e.target.value){const id=e.target.value;desligar();ligar(id);}};
$('medir').onclick=()=>{if(!A){aviso('Ligue o microfone primeiro.');return;}$('medir').disabled=true;aviso('Medindo o ruído. Não cante por 3 segundos.');A.dsp.port.postMessage({medir:1});};
$('atraso').onclick=medirAtraso;
$('form').onsubmit=e=>{e.preventDefault();adicionar($('link').value);};
$('colar').onclick=async()=>{try{adicionar(await navigator.clipboard.readText());}catch(e){aviso('O navegador não deixou ler o link. Cole no campo acima.');$('link').focus();}};
document.addEventListener('click',()=>{if(ctx&&ctx.state!=='running')ctx.resume();});
document.addEventListener('visibilitychange',async()=>{if(document.hidden||!ctx)return;ctx.resume().catch(()=>{});try{trava=await navigator.wakeLock.request('screen');}catch(e){}});
if(IOS){$('lm').hidden=true;$('nios').hidden=false;}
desenharEq();desenharRed();desenharFila();carregarApi();
</script>
</body>
</html>