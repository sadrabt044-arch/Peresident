<!doctype html>
<html lang="fa">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>شبیه‌ساز رئیس‌جمهور — نسخه ۲D</title>
<style>
  :root{
    --bg:#f6f7fb; --card:#ffffff; --muted:#69707a; --accent:#2563eb;
    --good:#10b981; --bad:#ef4444; --glass: rgba(255,255,255,0.6);
  }
  html,body{height:100%;margin:0;font-family:Inter, Tahoma, Arial, sans-serif;background:var(--bg);color:#0f1724}
  .app{max-width:1100px;margin:18px auto;padding:16px;display:grid;grid-template-columns:1fr;gap:12px}
  header{display:flex;justify-content:space-between;align-items:center;gap:12px}
  .brand{font-weight:700;font-size:20px}
  .controls{display:flex;gap:8px;align-items:center}
  select,button{padding:8px 12px;border-radius:10px;border:1px solid #e6e9ef;background:var(--card);font-size:14px}
  nav{display:flex;gap:8px;flex-wrap:wrap}
  .nav-btn{background:transparent;border:1px solid transparent;padding:8px 12px;border-radius:10px;cursor:pointer}
  .nav-btn.active{background:linear-gradient(90deg,#e8f0ff, #d7e8ff);border-color:rgba(37,99,235,.15)}
  .panel{background:var(--card);border-radius:12px;padding:14px;box-shadow:0 6px 18px rgba(12,18,30,0.04)}
  .grid-2{display:grid;grid-template-columns:1fr 420px;gap:12px}
  .metrics{display:flex;gap:10px;flex-wrap:wrap}
  .metric{flex:1;min-width:140px;background:linear-gradient(180deg,#fff,#fbfdff);padding:10px;border-radius:10px;border:1px solid #eef2ff}
  .m-label{font-size:12px;color:var(--muted)} .m-val{font-weight:700;font-size:18px}
  .map{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
  .region{background:linear-gradient(180deg,#fbfcff,#f7f9ff);padding:12px;border-radius:12px;border:1px solid #e6eefc;cursor:pointer;text-align:center}
  .region.bad{border-color:rgba(239,68,68,.12);box-shadow:inset 0 -4px 10px rgba(239,68,68,.03)}
  .region.good{border-color:rgba(16,185,129,.12)}
  .small{font-size:13px;color:var(--muted)}
  .stack{display:flex;flex-direction:column;gap:8px}
  .list{display:flex;flex-direction:column;gap:8px}
  .card-row{display:flex;gap:8px;align-items:center}
  .policy{display:flex;justify-content:space-between;align-items:center;padding:8px;border-radius:10px;border:1px dashed #eef2ff;background:#fff}
  .btn-primary{background:var(--accent);color:#fff;border:0}
  .btn-danger{background:var(--bad);color:#fff;border:0}
  .minister{display:flex;justify-content:space-between;align-items:center;padding:8px;border-radius:10px;background:#fff;border:1px solid #eef2ff}
  canvas{background:transparent;border-radius:8px}
  footer{font-size:12px;color:var(--muted);text-align:center;padding:6px}
  /* responsive */
  @media (max-width:900px){ .grid-2{grid-template-columns:1fr} .app{padding:10px} }
</style>
</head>
<body>
<div class="app" id="app">
  <header>
    <div class="brand">شبیه‌ساز رئیس‌جمهور — نسخهٔ وب</div>
    <div class="controls">
      <label class="small">کشور</label>
      <select id="countrySelect"></select>
      <div style="width:8px"></div>
      <nav id="nav"></nav>
    </div>
  </header>

  <div id="mainArea"></div>

  <footer>نسخهٔ آزمایشی — طراحی‌شده برای اجرا داخل مرورگر تبلت</footer>
</div>

<script>
/* -------------------------
   داده‌ها و وضعیت اولیه
   ------------------------- */
const COUNTRIES = {
  iran: {
    key:'iran', name:'ایران',
    metrics:{popularity:50,stability:55,economy:40,treasury:50},
    regions:[
      {id:'north',name:'شمال',pop:55,econ:45,issue:''},
      {id:'west',name:'غرب',pop:50,econ:38,issue:''},
      {id:'center',name:'مرکز',pop:52,econ:42,issue:''},
      {id:'east',name:'شرق',pop:48,econ:35,issue:''},
      {id:'south',name:'جنوب',pop:51,econ:41,issue:''}
    ],
    parties:['محافظه‌کاران','اصلاح‌طلبان','تکنوکرات‌ها','جریان امنیتی'],
    ministers:[
      {id:'pm',title:'نخست‌وزیر',name:'مهندس پیشوا',comp:78,clean:70,loyal:65},
      {id:'fm',title:'وزیر خارجه',name:'دکتر وصال',comp:80,clean:78,loyal:70},
      {id:'def',title:'وزیر دفاع',name:'سردار راد',comp:76,clean:62,loyal:85},
      {id:'eco',title:'وزیر اقتصاد',name:'مهندس روا',comp:83,clean:75,loyal:66}
    ],
    relations:{usa:'hostile',chn:'partner',rus:'partner',eu:'strained'},
  },
  usa: {
    key:'usa', name:'آمریکا',
    metrics:{popularity:52,stability:60,economy:70,treasury:65},
    regions:[
      {id:'north',name:'North',pop:55,econ:68,issue:''},
      {id:'west',name:'West',pop:53,econ:70,issue:''},
      {id:'center',name:'Midwest',pop:54,econ:66,issue:''},
      {id:'east',name:'East',pop:56,econ:72,issue:''},
      {id:'south',name:'South',pop:50,econ:64,issue:''}
    ],
    parties:['Democrats','Republicans','Libertarians','Progressives'],
    ministers:[
      {id:'pm',title:'VP',name:'H. Martin',comp:80,clean:80,loyal:70},
      {id:'fm',title:'Secretary of State',name:'A. Carter',comp:78,clean:82,loyal:72},
      {id:'def',title:'Defense',name:'G. Hughes',comp:82,clean:75,loyal:68},
      {id:'eco',title:'Treasury',name:'L. Summers',comp:85,clean:78,loyal:60}
    ],
    relations:{iran:'hostile',chn:'rival',rus:'rival',eu:'ally'},
  }
};

const NAV = [
  {id:'map',label:'نقشه'},
  {id:'internal',label:'داخلی'},
  {id:'external',label:'خارجی'},
  {id:'cabinet',label:'کابینه'},
  {id:'public',label:'رضایت مردم'}
];

let state = {
  countryKey:'iran',
  page:'map',
  data: JSON.parse(JSON.stringify(COUNTRIES)), // deep copy
  history: []
};

/* load/save local */
function saveState(){ localStorage.setItem('pres_sim_state', JSON.stringify({countryKey:state.countryKey,data:state.data,history:state.history})); }
function loadState(){ const s = localStorage.getItem('pres_sim_state'); if(s){ const o=JSON.parse(s); state.countryKey=o.countryKey; state.data=o.data; state.history=o.history || []; } }

/* start */
loadState();
const app = document.getElementById('app');
const mainArea = document.getElementById('mainArea');
const countrySelect = document.getElementById('countrySelect');
const nav = document.getElementById('nav');

/* populate country select */
function initUI(){
  countrySelect.innerHTML = Object.values(state.data).map(c=>`<option value="${c.key}">${c.name}</option>`).join('');
  countrySelect.value = state.countryKey;
  countrySelect.onchange = (e)=>{ state.countryKey = e.target.value; saveState(); render(); };
  nav.innerHTML = NAV.map(n=>`<button class="nav-btn" data-id="${n.id}">${n.label}</button>`).join('');
  nav.querySelectorAll('.nav-btn').forEach(b=>{
    b.onclick = ()=>{ state.page = b.dataset.id; render(); };
  });
}

/* util */
function getCountry(){ return state.data[state.countryKey]; }
function clamp(v,lo=0,hi=100){ return Math.max(lo,Math.min(hi,Math.round(v))); }
function addHistory(txt){ state.history.unshift({ts:new Date().toLocaleString(),txt}); if(state.history.length>100) state.history.pop(); saveState(); }

/* ---------- Pages renderers ---------- */
function render(){
  // highlight nav
  nav.querySelectorAll('.nav-btn').forEach(b=>b.classList.toggle('active', b.dataset.id===state.page));
  // main render
  const country = getCountry();
  mainArea.innerHTML = '';
  // header panel: metrics + quick actions
  const headerPanel = document.createElement('div'); headerPanel.className='panel grid-2';
  headerPanel.innerHTML = `
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <div><h3 style="margin:0">${country.name} — داشبورد</h3><div class="small">ایمیتاب مدیریت کشور</div></div>
        <div style="text-align:right">
          <button id="saveBtn">ذخیره</button>
          <button id="resetBtn" style="background:#fff;border:1px solid #f1f5f9">بازنشانی</button>
        </div>
      </div>
      <div style="height:12px"></div>
      <div class="metrics">
        <div class="metric"><div class="m-label">محبوبیت</div><div class="m-val" id="mpop">${country.metrics.popularity}%</div></div>
        <div class="metric"><div class="m-label">ثبات</div><div class="m-val" id="mstab">${country.metrics.stability}%</div></div>
        <div class="metric"><div class="m-label">اقتصاد</div><div class="m-val" id="mecon">${country.metrics.economy}%</div></div>
        <div class="metric"><div class="m-label">خزانه</div><div class="m-val" id="mtreas">${country.metrics.treasury}%</div></div>
      </div>
      <div style="height:12px"></div>
      <div class="stack">
        <div class="small">رویدادها</div>
        <div id="history" style="max-height:120px;overflow:auto;border-radius:8px;padding:6px;background:#fbfdff;border:1px solid #edf2ff"></div>
      </div>
    </div>
    <div>
      <div class="panel" style="padding:12px;margin-bottom:8px">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="small">اهرم‌های اقتصادی (سریع)</div>
            <div style="height:6px"></div>
            <div class="small">مالیات: <span id="txVal">18%</span></div>
            <input id="tx" type="range" min="0" max="60" value="18" style="width:100%">
            <div style="height:8px"></div>
            <div class="small">یارانه سوخت: <span id="fsVal">22</span></div>
            <input id="fs" type="range" min="0" max="40" value="22" style="width:100%">
          </div>
        </div>
      </div>
      <div class="panel" style="padding:12px">
        <div class="small">دیپلماسی سریع</div>
        <div style="height:8px"></div>
        <select id="dipTarget" style="width:100%;margin-bottom:8px"></select>
        <div style="display:flex;gap:6px">
          <button id="dipConcern" class="btn-primary">سخنرانی تهاجمی</button>
          <button id="dipPeace">آشتی‌جویانه</button>
        </div>
      </div>
    </div>
  `;
  mainArea.appendChild(headerPanel);

  document.getElementById('saveBtn').onclick = ()=>{ saveState(); alert('ذخیره شد'); };
  document.getElementById('resetBtn').onclick = ()=>{ if(confirm('بازنشانی به حالت اولیه؟')){ state.data = JSON.parse(JSON.stringify(COUNTRIES)); state.history=[]; saveState(); render(); }};

  // fill dipTarget list
  const dipTarget = document.getElementById('dipTarget');
  dipTarget.innerHTML = Object.values(state.data).filter(c=>c.key!==country.key).map(c=>`<option value="${c.key}">${c.name}</option>`).join('');

  document.getElementById('dipConcern').onclick = ()=>{ makeSpeech('aggressive'); };
  document.getElementById('dipPeace').onclick = ()=>{ makeSpeech('conciliatory'); };

  // page-specific content
  if(state.page==='map'){ renderMap(country); }
  else if(state.page==='internal'){ renderInternal(country); }
  else if(state.page==='external'){ renderExternal(country); }
  else if(state.page==='cabinet'){ renderCabinet(country); }
  else if(state.page==='public'){ renderPublic(country); }

  // update history panel
  const hist = document.getElementById('history');
  hist.innerHTML = (state.history.length? state.history.slice(0,8).map(h=>`<div style="padding:6px;border-bottom:1px dashed #eef6ff"><div class="small">${h.ts}</div><div>${h.txt}</div></div>`).join('') : '<div class="small">هنوز اقدامی ثبت نشده.</div>');
}

/* ---------- Page: Map ---------- */
function renderMap(country){
  const container = document.createElement('div'); container.className='panel';
  container.innerHTML = `<h3 style="margin-top:0">${country.name} — نقشه و مناطق</h3><div class="small">برای مشاهدهٔ جزئیات یک منطقه، روی آن بزنید.</div><div style="height:12px"></div>`;
  const mapDiv = document.createElement('div'); mapDiv.className='map';
  country.regions.forEach(r=>{
    const div = document.createElement('div'); div.className='region'; 
    if(r.pop<45) div.classList.add('bad');
    if(r.pop>60) div.classList.add('good');
    div.innerHTML = `<div style="font-weight:700">${r.name}</div><div class="small">حمایت: ${r.pop}%</div><div class="small">وضعیت اقتصادی: ${r.econ}%</div>`;
    div.onclick = ()=> openRegionPanel(country,r);
    mapDiv.appendChild(div);
  });
  container.appendChild(mapDiv);
  mainArea.appendChild(container);
}
function openRegionPanel(country,region){
  const modal = document.createElement('div'); modal.className='panel';
  modal.innerHTML = `<h3>جزئیات: ${region.name}</h3>
    <div class="small">حمایت مردم: ${region.pop}% — اقتصاد منطقه: ${region.econ}%</div>
    <div style="height:10px"></div>
    <div class="list">
      <div class="policy"><div>شروع پروژه اشتغال‌زایی (هزینه: -6 خزانه)</div><button class="btn-primary">اجرا</button></div>
      <div class="policy"><div>افزایش بودجه سلامت (هزینه: -4 خزانه)</div><button>اجرا</button></div>
      <div class="policy"><div>کمک فوری به زیرساخت (هزینه: -5 خزانه)</div><button>اجرا</button></div>
    </div>
    <div style="height:10px"></div>
    <button id="closeRegion">بستن</button>
  `;
  // actions
  modal.querySelectorAll('.policy button').forEach((btn,i)=>{
    btn.onclick = ()=>{
      if(i===0){ // project
        country.metrics.treasury = clamp(country.metrics.treasury - 6,0,200);
        country.metrics.economy = clamp(country.metrics.economy + 3);
        region.pop = clamp(region.pop + 4);
        addHistory(`اجرای پروژه اشتغال در ${region.name} → اقتصاد +3, خزانه -6, حمایت منطقه +4`);
      } else if(i===1){
        country.metrics.treasury = clamp(country.metrics.treasury - 4);
        country.metrics.stability = clamp(country.metrics.stability + 2);
        region.pop = clamp(region.pop + 3);
        addHistory(`بودجه سلامت در ${region.name} افزایش یافت → ثبات +2, خزانه -4`);
      } else {
        country.metrics.treasury = clamp(country.metrics.treasury - 5);
        region.econ = clamp(region.econ + 4);
        region.pop = clamp(region.pop + 2);
        addHistory(`کمک زیرساختی در ${region.name} انجام شد → اقتصاد منطقه +4, خزانه -5`);
      }
      saveState(); render();
    };
  });
  modal.querySelector('#closeRegion').onclick = ()=> render();
  mainArea.appendChild(modal);
}

/* ---------- Page: Internal ---------- */
function renderInternal(country){
  const container = document.createElement('div'); container.className='panel';
  container.innerHTML = `<h3 style="margin-top:0">${country.name} — مشکلات داخلی</h3>
    <div class="small">مدیریت شاخص‌های داخلی: اقتصاد، آموزش، سلامت و امنیت.</div>
    <div style="height:10px"></div>`;
  // policies list
  const list = document.createElement('div'); list.className='list';
  const policies = [
    {id:'cash',title:'افزایش یارانه نقدی',cost: -5, effects: {pop:+6, economy:-3,treasury:-5}},
    {id:'taxCut',title:'کاهش مالیات',cost:-3, effects:{pop:+4,economy:+2,treasury:-6}},
    {id:'infrastructure',title:'پروژه زیرساختی',cost:-8,effects:{economy:+5,stability:+2,treasury:-8}},
    {id:'education',title:'سرمایه‌گذاری در آموزش',cost:-4,effects:{stability:+2,economy:+1,treasury:-4}}
  ];
  policies.forEach(p=>{
    const el=document.createElement('div'); el.className='policy';
    el.innerHTML = `<div><div style="font-weight:700">${p.title}</div><div class="small">هزینه: ${Math.abs(p.cost)} خزانه</div></div><div><button class="btn-primary">اعمال</button></div>`;
    el.querySelector('button').onclick = ()=>{
      // apply
      if(country.metrics.treasury + p.cost < 0){ alert('خزانه کافی نیست'); return; }
      // mutate metrics
      country.metrics.popularity = clamp(country.metrics.popularity + (p.effects.pop||0));
      country.metrics.economy = clamp(country.metrics.economy + (p.effects.economy||0));
      country.metrics.stability = clamp(country.metrics.stability + (p.effects.stability||0));
      country.metrics.treasury = clamp(country.metrics.treasury + p.cost);
      addHistory(`اعمال سیاست داخلی: ${p.title} → تغییرات: ${JSON.stringify(p.effects)}`);
      saveState(); render();
    };
    list.appendChild(el);
  });
  container.appendChild(list);
  mainArea.appendChild(container);
}

/* ---------- Page: External ---------- */
function renderExternal(country){
  const container = document.createElement('div'); container.className='panel';
  container.innerHTML = `<h3 style="margin-top:0">${country.name} — روابط خارجی</h3><div class="small">لیست کشورها و سطح روابط (دوست/متخاصم/خنثی)</div><div style="height:8px"></div>`;
  const list = document.createElement('div'); list.className='list';
  Object.values(state.data).filter(c=>c.key!==country.key).forEach(c2=>{
    const rel = country.relations && country.relations[c2.key] ? country.relations[c2.key] : 'neutral';
    const el = document.createElement('div'); el.className='policy';
    el.innerHTML = `<div><div style="font-weight:700">${c2.name}</div><div class="small">وضعیت: ${rel}</div></div>
      <div style="display:flex;gap:6px">
        <button>مذاکره</button><button>تحریم</button><button>تهدید نظامی</button>
      </div>`;
    el.querySelectorAll('button')[0].onclick = ()=>{
      // negotiate: reduce tension, boost economy if successful
      country.metrics.economy = clamp(country.metrics.economy + 3);
      country.metrics.popularity = clamp(country.metrics.popularity + 2);
      addHistory(`مذاکره با ${c2.name} انجام شد → اقتصاد +3, محبوبیت +2`);
      saveState(); render();
    };
    el.querySelectorAll('button')[1].onclick = ()=>{
      // sanction: hurts target economy but increases your instability / treasury effect
      country.metrics.popularity = clamp(country.metrics.popularity - 2);
      country.metrics.stability = clamp(country.metrics.stability - 1);
      addHistory(`اعمال تحریم علیه ${c2.name} → محبوبیت -2, ثبات -1`);
      saveState(); render();
    };
    el.querySelectorAll('button')[2].onclick = ()=>{
      // threat: big risk
      if(confirm(`تهدید نظامی علیه ${c2.name} می‌تواند منجر به افزایش تنش و کاهش اقتصاد شود. ادامه می‌دهی؟`)){
        country.metrics.economy = clamp(country.metrics.economy - 8);
        country.metrics.stability = clamp(country.metrics.stability - 6);
        country.metrics.popularity = clamp(country.metrics.popularity - 8);
        addHistory(`تهدید نظامی به ${c2.name} → اقتصاد -8, ثبات -6, محبوبیت -8`);
        saveState(); render();
      }
    };
    list.appendChild(el);
  });
  container.appendChild(list);
  mainArea.appendChild(container);
}

/* ---------- Page: Cabinet ---------- */
function renderCabinet(country){
  const container = document.createElement('div'); container.className='panel';
  container.innerHTML = `<h3 style="margin-top:0">${country.name} — کابینه</h3><div class="small">وزرا را انتخاب کن یا تغییر بده؛ ترکیب کابینه روی شاخص‌ها اثر می‌گذارد.</div><div style="height:8px"></div>`;
  const list = document.createElement('div'); list.className='list';
  country.ministers.forEach(m=>{
    const el = document.createElement('div'); el.className='minister';
    el.innerHTML = `<div><div style="font-weight:700">${m.title} — ${m.name}</div><div class="small">شایستگی: ${m.comp} • پاکدستی: ${m.clean} • وفاداری: ${m.loyal}</div></div>
      <div style="display:flex;flex-direction:column;gap:6px">
        <button class="btn-primary">معرفی</button>
        <button style="background:#fff;border:1px solid #eef2ff">عزل</button>
      </div>`;
    el.querySelector('button').onclick = ()=>{
      // introduce/appoint: small boosts
      country.metrics.stability = clamp(country.metrics.stability + Math.round((m.comp-60)/20));
      country.metrics.economy = clamp(country.metrics.economy + Math.round((m.comp-60)/24));
      country.metrics.popularity = clamp(country.metrics.popularity + Math.round((m.clean-60)/25));
      addHistory(`انتخاب ${m.name} به عنوان ${m.title} → تأثیرات قابل مشاهده`);
      saveState(); render();
    };
    list.appendChild(el);
  });
  container.appendChild(list);
  mainArea.appendChild(container);
}

/* ---------- Page: Public approval ---------- */
function renderPublic(country){
  const container = document.createElement('div'); container.className='panel';
  container.innerHTML = `<h3 style="margin-top:0">${country.name} — رضایت مردم</h3><div class="small">نمودار و نظرسنجی منطقه‌ای</div><div style="height:10px"></div>`;
  // regions bars
  const bars = document.createElement('div'); bars.style.display='grid'; bars.style.gap='8px';
  country.regions.forEach(r=>{
    const bar = document.createElement('div'); bar.style.display='flex'; bar.style.alignItems='center'; bar.style.gap='10px';
    bar.innerHTML = `<div style="width:96px">${r.name}</div><div style="flex:1;background:#f1f5f9;border-radius:10px;padding:6px"><div style="height:12px;background:linear-gradient(90deg,#60a5fa,#3b82f6);width:${r.pop}% ;border-radius:8px"></div></div><div style="width:48px;text-align:right">${r.pop}%</div>`;
    bars.appendChild(bar);
  });
  container.appendChild(bars);
  container.appendChild(document.createElement('div'));
  // overall chart canvas
  const chartWrap = document.createElement('div'); chartWrap.style.marginTop='12px';
  chartWrap.innerHTML = `<canvas id="metricsChart" width="600" height="180"></canvas>`;
  container.appendChild(chartWrap);
  mainArea.appendChild(container);
  // draw chart
  drawMetricsChart(country);
}

/* ---------- Chart ---------- */
function drawMetricsChart(country){
  const c = document.getElementById('metricsChart'); if(!c) return;
  const ctx = c.getContext('2d');
  ctx.clearRect(0,0,c.width,c.height);
  const labels=['محبوبیت','ثبات','اقتصاد','خزانه'];
  const vals=[country.metrics.popularity,country.metrics.stability,country.metrics.economy,country.metrics.treasury];
  const max=100;
  const w = c.width, h=c.height;
  const barW = (w-40)/vals.length;
  for(let i=0;i<vals.length;i++){
    const x=20 + i*barW;
    const barH = (vals[i]/max)*(h-40);
    // background bar
    ctx.fillStyle = '#eef6ff'; ctx.fillRect(x, h-20-barH, barW-20, barH);
    // label
    ctx.fillStyle='#334155'; ctx.font='14px Tahoma'; ctx.fillText(labels[i], x, h-2);
    // value
    ctx.fillStyle = vals[i]>60? 'var(--good)' : vals[i]<40? 'var(--bad)' : '#2563eb';
    ctx.fillRect(x, h-20-barH, barW-20, barH);
    ctx.fillStyle='#0f1724'; ctx.font='12px Tahoma'; ctx.fillText(vals[i]+'%', x, h-24-barH);
  }
}

/* ---------- Diplomacy speech ---------- */
function makeSpeech(tone){
  const country = getCountry();
  const targetKey = document.getElementById('dipTarget').value;
  const target = state.data[targetKey];
  if(!target) return;
  let delta=0; let msg='';
  if(tone==='aggressive'){ delta = -8; country.metrics.popularity = clamp(country.metrics.popularity - 5); country.metrics.economy = clamp(country.metrics.economy - 3); msg='سخنرانی تهاجمی'; }
  else { delta = +6; country.metrics.popularity = clamp(country.metrics.popularity + 4); country.metrics.economy = clamp(country.metrics.economy + 2); msg='سخنرانی آشتی‌جویانه'; }
  addHistory(`${msg} نسبت به ${target.name} انجام شد → تأثیرات بر محبوبیت/اقتصاد`);
  saveState(); render();
}

/* ---------- init ---------- */
initUI();
render();

/* connect sliders to preview (in header) */
document.addEventListener('input', (e)=>{
  if(e.target && e.target.id==='tx'){ document.getElementById('txVal').innerText = e.target.value + '%'; }
  if(e.target && e.target.id==='fs'){ document.getElementById('fsVal').innerText = e.target.value; }
});

/* make navigation persistent on load */
document.addEventListener('visibilitychange', ()=>{ if(!document.hidden) drawMetricsChart(getCountry()); });

</script>
</body>
</html>
