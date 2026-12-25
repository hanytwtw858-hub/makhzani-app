<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>مخزني | إدارة المخازن</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap">
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Cairo,sans-serif;background:#f0f3fa;color:#14213d;display:flex;min-height:100vh}
#root{display:flex;flex:1;min-width:0}
nav{width:180px;background:#0f1e46;padding:20px 12px;display:flex;flex-direction:column;gap:6px}
nav strong{color:#fff;font-size:22px;margin-bottom:12px}
button{font:700 14px Cairo,sans-serif;border:0;border-radius:10px;padding:9px 16px;background:#2f5bea;color:#fff;cursor:pointer}
nav button{background:transparent;text-align:right}
nav button.on{background:#2f5bea}
main{flex:1;padding:22px;min-width:0}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px}
.box{background:#fff;border-radius:14px;padding:16px;margin-bottom:14px;overflow-x:auto}
.cards b{display:block;font-size:26px}
form{display:flex;flex-wrap:wrap;gap:8px}
input,select{font:15px Cairo,sans-serif;padding:8px 10px;border:1px solid #8b93a7;border-radius:10px;flex:1;min-width:130px}
table{width:100%;border-collapse:collapse}
td,th{text-align:right;padding:8px;border-top:1px solid #e3e7f0;white-space:nowrap}
.low{color:#854d0e;font-weight:700}.out{color:#b91c1c;font-weight:700}
.chart{display:flex;gap:10px;align-items:flex-end;height:170px}
.chart div{flex:1;text-align:center;font-size:12px}
.chart i{display:block;background:#2f5bea;border-radius:6px 6px 0 0}
@media(max-width:700px){body,#root{flex-direction:column}nav{width:auto;flex-direction:row;overflow-x:auto}nav strong{margin:0 8px}}

body{background:#f4f6fb}
nav{position:sticky;top:0;height:100vh;width:220px;background:linear-gradient(180deg,#101c3f,#1b2f6b)}
nav button{padding:11px 14px}
h1{margin:0 0 18px;font-size:28px}
h2{margin:0 0 12px;font-size:18px}
.box{border:1px solid #e4e8f2;box-shadow:0 6px 18px rgba(20,33,61,.06)}
.cards .box{border-top:4px solid #2f5bea}
.cards .box:nth-child(2){border-top-color:#15803d}
.cards .box:nth-child(3){border-top-color:#7c3aed}
.cards .box:nth-child(4){border-top-color:#b91c1c}
.low,.out{background:#fef3c7;border-radius:99px;padding:2px 12px}
.out{background:#fee2e2}
tbody tr:hover{background:#f5f8ff}
button:hover{filter:brightness(1.12)}
.ghost{background:#e8edfb;color:#1b2f6b;margin-left:6px}
.danger{background:#b91c1c}
.search{width:100%;margin-bottom:10px}
@media(max-width:700px){nav{height:auto;width:auto;z-index:2}}
</style>
</head>
<body>
<div id="root"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htm@3.1.1/dist/htm.js"></script>
<script>
const html = htm.bind(React.createElement);
const {useState, useEffect} = React;

const start = {
  products: [
    {id:1, name:'ماوس لاسلكي', qty:35, price:250},
    {id:2, name:'كيبورد', qty:4, price:400},
    {id:3, name:'سماعة', qty:0, price:600}
  ],
  moves: [],
  customers: []
};
function load(){
  try { return JSON.parse(localStorage.getItem('makhzani')) || start; }
  catch { return start; }
}
const money = n => n.toLocaleString('ar-EG') + ' ج';

function Table({heads, rows, empty}){
  if(!rows.length) return html`<p>${empty}</p>`;
  return html`<table><thead><tr>${heads.map((h,i)=>html`<th key=${i}>${h}</th>`)}</tr></thead>
    <tbody>${rows.map(r=>html`<tr key=${r.key}>${r.cells.map((c,i)=>html`<td key=${i}>${c}</td>`)}</tr>`)}</tbody></table>`;
}
const status = q => q===0 ? html`<span class="out">خلص</span>` : q<5 ? html`<span class="low">قليل</span>` : 'متوفر';

// يقرأ قيم الفورم ويفضّيه لو الحفظ نجح
const submit = fn => e => {
  e.preventDefault();
  const values = Object.fromEntries(new FormData(e.target));
  if(fn(values) !== false) e.target.reset();
};

function App(){
  const [data,setData] = useState(load);
  const [page,setPage] = useState('الرئيسية');
  const [error,setError] = useState('');
  const [query,setQuery] = useState('');
  const [editing,setEditing] = useState(null);
  const [confirmId,setConfirmId] = useState(null);
  useEffect(()=>{ try{ localStorage.setItem('makhzani', JSON.stringify(data)); }catch{} },[data]);
  const {products,moves,customers} = data;

  const saveProduct = v => {
    const item = {id: editing ? editing.id : Date.now(), name:v.name.trim(), qty:+v.qty, price:+v.price};
    setData({...data, products: editing ? products.map(p=>p.id===item.id ? item : p) : [...products,item]});
    setEditing(null);
  };
  const removeProduct = id => setData({...data, products:products.filter(p=>p.id!==id)});
  const addCustomer = v => setData({...data, customers:[...customers,{id:Date.now(), ...v}]});

  const addMove = type => v => {
    const p = products.find(x=>x.id === +v.product);
    const qty = +v.qty;
    if(type==='بيع' && qty > p.qty){ setError('الكمية المتاحة ' + p.qty + ' بس'); return false; }
    setError('');
    const change = type==='بيع' ? -qty : qty;
    setData({...data,
      products: products.map(x=>x.id===p.id ? {...x, qty:x.qty+change} : x),
      moves: [{id:Date.now(), type, name:p.name, customer:v.customer||'', qty, total:qty*(+v.price || p.price)}, ...moves]});
  };

  const total = (type, list=moves) => list.filter(m=>m.type===type).reduce((s,m)=>s+m.total,0);
  const week = [...Array(7)].map((_,i)=>{
    const d = new Date(); d.setDate(d.getDate()-6+i);
    return {day:d.toLocaleDateString('ar-EG',{weekday:'short'}),
      sum: total('بيع', moves.filter(m=>new Date(m.id).toDateString()===d.toDateString()))};
  });
  const max = Math.max(1, ...week.map(w=>w.sum));

  const productRows = products.filter(p=>p.name.includes(query.trim())).map(p=>({key:p.id, cells:[p.name, p.qty, money(p.price), status(p.qty),
    html`<button class="ghost" onClick=${()=>setEditing(p)}>تعديل</button>
      <button class="danger" onClick=${()=>confirmId===p.id ? removeProduct(p.id) : setConfirmId(p.id)}>${confirmId===p.id?'متأكد؟':'حذف'}</button>`]}));

  const movePage = type => html`
    <form class="box" key=${type} onSubmit=${submit(addMove(type))}>
      <select name="product" required aria-label="المنتج">
        <option value="">اختار المنتج</option>
        ${products.map(p=>html`<option key=${p.id} value=${p.id}>${p.name} (${p.qty})</option>`)}
      </select>
      ${type==='بيع' && html`<select name="customer" aria-label="العميل"><option value="">عميل نقدي</option>
        ${customers.map(c=>html`<option key=${c.id}>${c.name}</option>`)}</select>`}
      <input name="qty" type="number" min="1" required placeholder="الكمية" aria-label="الكمية"/>
      <input name="price" type="number" min="0" placeholder="سعر الوحدة (اختياري)" aria-label="سعر الوحدة"/>
      <button>تسجيل ${type}</button>
    </form>
    ${error && html`<p class="out" role="alert">${error}</p>`}
    <div class="box"><${Table} heads=${['المنتج',type==='بيع'?'العميل':'النوع','الكمية','الإجمالي','التاريخ']} empty="مفيش عمليات لسه"
      rows=${moves.filter(m=>m.type===type).map(m=>({key:m.id, cells:[m.name, type==='بيع' ? (m.customer||'نقدي') : m.type, m.qty,money(m.total),new Date(m.id).toLocaleDateString('ar-EG')]}))}/></div>`;

  const backup = () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([JSON.stringify(data,null,2)],{type:'application/json'}));
    a.download = 'makhzani-backup.json';
    a.click();
  };

  const pages = {
    'الرئيسية': () => html`
      <div class="cards">
        ${[['المنتجات',products.length],['إجمالي المبيعات',money(total('بيع'))],['إجمالي المشتريات',money(total('شراء'))],['قربت تخلص',products.filter(p=>p.qty<5).length]]
          .map(([t,v])=>html`<div class="box" key=${t}>${t}<b>${v}</b></div>`)}
      </div>
      <div class="box"><h2>مبيعات آخر 7 أيام</h2><div class="chart">
        ${week.map(w=>html`<div key=${w.day} title=${money(w.sum)}><i style=${{height:w.sum/max*130}}></i>${w.day}</div>`)}
      </div></div>
      <div class="box"><h2>منتجات محتاجة طلب</h2><${Table} heads=${['المنتج','الكمية','الحالة']} empty="المخزون كله تمام"
        rows=${products.filter(p=>p.qty<5).map(p=>({key:p.id,cells:[p.name,p.qty,status(p.qty)]}))}/></div>
      <button onClick=${backup}>تحميل نسخة احتياطية</button>`,
    'المنتجات': () => html`
      <form class="box" key=${editing?editing.id:'new'} onSubmit=${submit(saveProduct)}>
        <input name="name" defaultValue=${editing?.name} required placeholder="اسم المنتج" aria-label="اسم المنتج"/>
        <input name="qty" type="number" min="0" required defaultValue=${editing?.qty} placeholder="الكمية" aria-label="الكمية"/>
        <input name="price" type="number" min="0" required defaultValue=${editing?.price} placeholder="السعر" aria-label="السعر"/>
        <button>${editing?'حفظ التعديل':'إضافة منتج'}</button>
      </form>
      <div class="box"><input class="search" placeholder="ابحث عن منتج" aria-label="بحث" value=${query} onInput=${e=>setQuery(e.target.value)}/>
      <${Table} heads=${['المنتج','الكمية','السعر','الحالة','']} rows=${productRows} empty="مفيش منتجات مطابقة"/></div>`,
    'المبيعات': () => movePage('بيع'),
    'المشتريات': () => movePage('شراء'),
    'العملاء': () => html`
      <form class="box" onSubmit=${submit(addCustomer)}>
        <input name="name" required placeholder="اسم العميل" aria-label="اسم العميل"/>
        <input name="phone" type="tel" required placeholder="الموبايل" aria-label="الموبايل"/>
        <button>إضافة عميل</button>
      </form>
      <div class="box"><${Table} heads=${['الاسم','الموبايل']} empty="مفيش عملاء لسه"
        rows=${customers.map(c=>({key:c.id, cells:[c.name,c.phone]}))}/></div>`
  };

  return html`
    <nav><strong>مخزني</strong>
      ${Object.keys(pages).map(n=>html`<button key=${n} class=${n===page?'on':''} onClick=${()=>{setPage(n);setError('')}}>${n}</button>`)}
    </nav>
    <main><h1>${page}</h1>${pages[page]()}</main>`;
}
ReactDOM.createRoot(document.getElementById('root')).render(html`<${App}/>`);
</script>
</body>
</html>
