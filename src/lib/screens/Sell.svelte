<script>
  /* العراق 18 محافظة — the delivery map of every sale */
  const PROVINCES = ['بغداد', 'البصرة', 'نينوى', 'أربيل', 'السليمانية', 'دهوك', 'كركوك', 'الأنبار', 'بابل', 'كربلاء', 'النجف', 'القادسية', 'ذي قار', 'ميسان', 'مثنى', 'واسط', 'ديالى', 'صلاح الدين'];

  import Icon from '../components/Icon.svelte';
  import Sheet from '../components/Sheet.svelte';
  import Scanner from '../components/Scanner.svelte';
  import Dropdown from '../components/Dropdown.svelte';
  import SpeedDial from '../components/SpeedDial.svelte';
  import EmptyState from '../components/EmptyState.svelte';
  import Glass from '../components/Glass.svelte';
  import CustomerPicker from '../components/CustomerPicker.svelte';
  import { fly } from 'svelte/transition';
  import { cubicOut } from 'svelte/easing';
  import { tick } from 'svelte';
  import { longpress, flyToCart, popBadge } from '../motion.js';
  import VariantBits from '../components/VariantBits.svelte';
  import Pick from '../components/Pick.svelte';
  import { db, recordSale, getSetting, piecesSoldToday, modelOptions, modelGroupKey, subsOfType, subsOfType2, subsOfType3, hexForColor, countUnderType, createReservation, seasonsOf, loadProducts, openLotIndex, priceOptionsFrom, loadCustomerBook, upsertCustomer } from '../db.js';
  import { fmtIQD, fmtNum, buzz, iqd, countAr } from '../utils.js';
  import { get } from 'svelte/store';
  import { toastOk, toastErr, toast, celebrateAt, milestoneFor, sellPrefill, catalogFilters, filtersOpen } from '../store.js';

  let { goto } = $props();

  let products = $state([]);
  let sales = $state([]);
  let opts = $state({ types: [], seasons: [], colors: [] });
  /* sku → [{ price, qty, suppliers }] — سعر كل دفعة مفتوحة على الرف */
  let lotPrices = $state({});

  /* shared filters — the exact same فلاتر state as المخزون, in both directions */
  let f = $state(JSON.parse(JSON.stringify(get(catalogFilters))));
  $effect(() => { catalogFilters.set(f); });

  /* the filter CARD collapses by default — expanding it never touches the filter values */
  let fOpen = $state(get(filtersOpen));
  $effect(() => { filtersOpen.set(fOpen); });

  /* «اعرضيها بخصم» and friends can prefill the search from the dashboard */
  const prefill = get(sellPrefill);
  if (prefill) { f.q = prefill; sellPrefill.set(null); }

  $effect(() => {
    let alive = true;
    let lastSig = '';
    const grab = async () => {
      const [p, s, o, lots] = await Promise.all([loadProducts(), db.sales.toArray(), modelOptions(), openLotIndex()]);
      if (!alive) return;
      /* بصمة رخيصة: لا نعيد رسم مئات البطاقات إلا عند تغيّر حقيقي */
      let m = 0;
      for (let i = 0; i < p.length; i++) { const t = Date.parse(p[i].updatedAt || 0); if (t > m) m = t; }
      const sig = p.length + ':' + m + ':' + s.length;
      if (sig === lastSig) return;
      lastSig = sig;
      /* خيارات السعر لكل بطاقة: سعر كل دفعة مفتوحة ومورّدها وكميتها.
         البطاقة الواحدة قد تحمل سعرين — والسعر يُختار عند البيع لا هنا. */
      const prices = {};
      for (const x of p) {
        const list = priceOptionsFrom(lots.get(x.sku) || []);
        if (list.length) prices[x.sku] = list;
      }
      products = p; sales = s; opts = o; lotPrices = prices;
    };
    grab();
    const t = setInterval(grab, 4000);
    return () => { alive = false; clearInterval(t); };
  });

  const cats = $derived.by(() => {
    const set = [...new Set(products.map((p) => p.category))];
    return [
      { value: 'الكل', label: 'الكل', icon: 'dots', count: products.filter((p) => p.qty > 0).length, clear: true },
      ...set.map((c) => ({ value: c, label: c, icon: 'tag', count: products.filter((p) => p.category === c && p.qty > 0).length }))
    ];
  });
  /* نوع ذو شجرة — نفس صفوف المخزون بالضبط (المستويان الفرعيان بمسافة بادئة) */
  const TYPE_SEP = '\u200b', TYPE_SEP2 = '\u200b\u200b', TYPE_SEP3 = '\u200b\u200b\u200b';
  /* كل مستوى يُحسب داخل أبويه (نفس منطق المخزون) */
  const typeRows = $derived.by(() => {
    const rows = [];
    for (const t of opts.types) {
      rows.push({ value: t, label: t, icon: 'list', count: countUnderType(products, { type: t }, { inStockOnly: true }) });
      for (const st of subsOfType(opts.typeSubs, t)) {
        rows.push({ value: TYPE_SEP + st, label: '↳ ' + st, icon: 'list', count: countUnderType(products, { type: t, typeSub: st }, { inStockOnly: true }) });
        for (const st2 of subsOfType2(opts.typeSubs2, t, st)) {
          rows.push({ value: TYPE_SEP2 + st2, label: '↳ ' + st2, icon: 'list', count: countUnderType(products, { type: t, typeSub: st, typeSub2: st2 }, { inStockOnly: true }) });
          for (const st3 of subsOfType3(opts.typeSubs3, t, st, st2))
            rows.push({ value: TYPE_SEP3 + st3, label: '↳ ' + st3, icon: 'list', count: countUnderType(products, { type: t, typeSub: st, typeSub2: st2, typeSub3: st3 }, { inStockOnly: true }) });
        }
      }
    }
    return rows;
  });
  const matchType = (p, tv) => {
    if (String(tv).startsWith(TYPE_SEP3)) return p.typeSub3 === tv.slice(3) && !!p.typeSub2;
    if (String(tv).startsWith(TYPE_SEP2)) return p.typeSub2 === tv.slice(2) && !!p.typeSub;
    if (String(tv).startsWith(TYPE_SEP)) return p.typeSub === tv.slice(1) && !!p.type;
    return p.type === tv;
  };
  const types = $derived.by(() => [
    { value: 'الكل', label: 'الكل', icon: 'dots', count: products.filter((p) => p.type).length, clear: true },
    ...typeRows
  ]);
  const seasons = $derived.by(() => [
    { value: 'الكل', label: 'الكل', icon: 'dots', count: products.filter((p) => seasonsOf(p).length).length, clear: true },
    ...opts.seasons.map((s) => ({ value: s, label: s, icon: 'calendar', count: products.filter((p) => seasonsOf(p).includes(s)).length }))
  ]);

  /* same three states as المخزون — one shared vocabulary (no منخفضة) */
  const AVAIL = [
    { value: 'in', label: 'متوفر', icon: 'check', clear: true },
    { value: 'all', label: 'الكل (حتى النافد)', icon: 'dots' },
    { value: 'out', label: 'نفد', icon: 'x' }
  ];

  const SORTS = [
    { value: 'new', label: 'الأحدث', icon: 'sparkle', clear: true },
    { value: 'price', label: 'الأعلى سعراً', icon: 'tag' },
    { value: 'qty', label: 'الأقل كمية', icon: 'chart' }
  ];

  /* One card per MODEL: same internal number (كل ألوانه ومقاساته معاً) —
     القيمة المخزنة هي الأقل كمية، والمعروض هو العدد الفعلي للقطع على الرف.
     كل بطاقة تحمل سطر معلومات يجمع كل مقاسات الموديل المتوفرة (مثل الـpicker). */
  const filtered = $derived.by(() => {
    let list = products;
    if (f.availSell === 'in') list = list.filter((p) => p.qty > 0);
    else if (f.availSell === 'out') list = list.filter((p) => p.qty === 0);
    if (f.cat !== 'الكل') list = list.filter((p) => p.category === f.cat);
    if (f.typ !== 'الكل') list = list.filter((p) => matchType(p, f.typ));
    if (f.season !== 'الكل') list = list.filter((p) => seasonsOf(p).includes(f.season));
    if (f.q.trim()) {
      const s = f.q.trim().toLowerCase();
      list = list.filter((p) =>
        [p.name, p.brand, p.color, p.sku, p.size, p.barcode, p.type, seasonsOf(p).join(' '), p.material].filter(Boolean).join(' ').toLowerCase().includes(s)
      );
    }
    const map = new Map();
    for (const p of list) {
      const k = modelGroupKey(p);
      if (!map.has(k)) map.set(k, { rep: p, subs: new Set(), subs2: new Set(), subs3: new Set() });
      else {
        const cur = map.get(k);
        if (new Date(p.createdAt) > new Date(cur.rep.createdAt)) cur.rep = p; // أحدث بطاقة تمثل الموديل
      }
      const g = map.get(k);
      if (p.typeSub) g.subs.add(p.typeSub);
      if (p.typeSub2) g.subs2.add(p.typeSub2);
      if (p.typeSub3) g.subs3.add(p.typeSub3);
    }
    /* سلسلة النوع من كل شجرة الموديل — **مستوى بمستوى**. إن اختلفت بطاقات
       الموديل في مستوى واحد عُرضت قيمه مفصولة بـ«/» («بوت - كعب - 3/5»)،
       لأن لصقها بشرطات يجعلها تُقرأ كتفصيلين متتاليين بينما هي اختلاف بين
       بطاقتين — إشارة إلى موديل مدموج خطأً (M-0053: كعب ٣ وكعب ٥). */
    for (const g of map.values()) {
      g.typeChain = [g.rep.type, [...g.subs].join('/'), [...g.subs2].join('/'), [...g.subs3].join('/')]
        .filter(Boolean).join(' - ');
    }
    const sorted = [...map.values()].map((g) => ({ ...g.rep, modelChain: g.typeChain }));
    if (f.sort === 'new') sorted.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
    if (f.sort === 'price') sorted.sort((a, b) => (b.price || 0) - (a.price || 0));
    if (f.sort === 'qty') sorted.sort((a, b) => a.qty - b.qty);
    return sorted;
  });

  /* ---- windowing: فقط شريحة من الكاتالوج (قد يكون ١٠٠٠+ موديل) داخل الـDOM.
     التمرير لأسفل يكبّر الشريحة عبر مراقب تقاطع — كان فتح ١٠٠٠ بطاقة دفعة واحدة
     يجمّد الخيط الرئيسي. ---- */
  const SELL_CAP = 48;
  const SELL_STEP = 48;
  let sellVisible = $state(SELL_CAP);
  let sellSentinel = $state(null);
  const sellShown = $derived(filtered.slice(0, sellVisible));
  $effect(() => { filtered; sellVisible = SELL_CAP; });
  $effect(() => {
    const el = sellSentinel;
    if (!el) return;
    const io = new IntersectionObserver(() => { sellVisible += SELL_STEP; }, { rootMargin: '800px 0px' });
    io.observe(el);
    return () => io.disconnect();
  });

  /* المقاسات صارت تُعرض لكل لون على حدة في البطاقة — لا حاجة لتجميع عام */
  /* عدد القطع الكلي للموديل على الرف */
  const modelQty = $derived.by(() => {
    const m = new Map();
    for (const p of products) m.set(modelGroupKey(p), (m.get(modelGroupKey(p)) || 0) + (p.qty || 0));
    return m;
  });

  /* ---- Premium filter bar state ---- */
  const activeCount = $derived((f.cat !== 'الكل' ? 1 : 0) + (f.typ !== 'الكل' ? 1 : 0) + (f.season !== 'الكل' ? 1 : 0) + (f.availSell !== 'in' ? 1 : 0) + (f.sort !== 'new' ? 1 : 0) + (f.q.trim() ? 1 : 0));
  const isDefault = $derived(f.cat === 'الكل' && f.typ === 'الكل' && f.season === 'الكل' && f.availSell === 'in' && f.sort === 'new' && !f.q.trim());

  function clearAllFilters() {
    f = { q: '', cat: 'الكل', typ: 'الكل', season: 'الكل', availInv: 'all', availSell: 'in', sort: 'new' };
    buzz(10);
  }

  const activeTags = $derived.by(() => {
    const tags = [];
    if (f.q.trim()) tags.push({ key: 'q', label: `بحث: ${f.q.trim()}` });
    if (f.cat !== 'الكل') tags.push({ key: 'cat', label: f.cat });
    if (f.typ !== 'الكل') tags.push({ key: 'typ', label: f.typ });
    if (f.season !== 'الكل') tags.push({ key: 'season', label: f.season });
    if (f.availSell !== 'in') tags.push({ key: 'avail', label: AVAIL.find((a) => a.value === f.availSell)?.label || '' });
    if (f.sort !== 'new') tags.push({ key: 'sort', label: `ترتيب: ${SORTS.find((s) => s.value === f.sort)?.label || ''}` });
    return tags;
  });

  function removeTag(key) {
    if (key === 'q') f.q = '';
    if (key === 'cat') f.cat = 'الكل';
    if (key === 'typ') f.typ = 'الكل';
    if (key === 'season') f.season = 'الكل';
    if (key === 'avail') f.availSell = 'in';
    if (key === 'sort') f.sort = 'new';
    buzz(6);
  }

  /* ---- Cart (survives tab switches and reloads) ---- */
  const CART_KEY = 'ghazala.sell.cart';
  const LAST_KEY = 'ghazala.sell.lastCart';
  const LAST_TTL = 30 * 60 * 1000;

  function loadCart() {
    try {
      const raw = JSON.parse(localStorage.getItem(CART_KEY));
      return Array.isArray(raw)
        ? raw
            .filter((c) => c && c.sku && c.qty > 0)
            .map((c) => ({ ...c, vsKey: `${c.sku}|${c.color || ''}|${c.size || ''}|${c.price}` }))
        : [];
    } catch { return []; }
  }
  function loadLast() {
    try {
      const l = JSON.parse(localStorage.getItem(LAST_KEY));
      if (!l || !Array.isArray(l.items) || !l.items.length) return null;
      if (Date.now() - (l.at || 0) > LAST_TTL) { localStorage.removeItem(LAST_KEY); return null; }
      return l;
    } catch { return null; }
  }

  let cart = $state(loadCart()); // { sku, vsKey, name, price, cost, qty, max, color, size } — one line per variant
  let lastCart = $state(loadLast()); // { items, at } — emptied cart, one-tap reopen
  const cartCount = $derived(cart.reduce((a, c) => a + c.qty, 0));
  const subtotal = $derived(cart.reduce((a, c) => a + c.price * c.qty, 0));
  const lastCount = $derived(lastCart ? lastCart.items.reduce((a, c) => a + c.qty, 0) : 0);
  const lastSum = $derived(lastCart ? lastCart.items.reduce((a, c) => a + c.price * c.qty, 0) : 0);

  /* بطاقة واحدة لكل موديل في الإتمام — كل ألوانه ومقاساته صفوفاً داخلها.
     التجميع على modelId (هوية مصكوكة) لا على الاسم، وإلا اندمج موديلان
     مختلفان يحملان نفس الاسم المشتق (خطأ v0.21.3). */
  const cartGroups = $derived.by(() => {
    const map = new Map();
    for (const c of cart) {
      const key = modelGroupKey(c);
      let g = map.get(key);
      if (!g) {
        g = {
          key,
          chain: c.chain || c.type || c.name,
          photo: products.find((x) => x.sku === c.sku)?.photo || null,
          lines: [],
          pieces: 0,
          total: 0
        };
        map.set(key, g);
      }
      g.lines.push(c);
      g.pieces += c.qty;
      g.total += c.price * c.qty;
    }
    return [...map.values()];
  });

  $effect(() => {
    try { localStorage.setItem(CART_KEY, JSON.stringify(cart)); } catch {}
  });

  /* when stock moves under an open cart (another sale, stocktake, expiry) — clamp or drop per variant */
  $effect(() => {
    if (!products.length || !cart.length) return;
    let changed = false;
    const gone = [];
    const next = [];
    for (const c of cart) {
      const p = products.find((x) => x.sku === c.sku);
      const max = p?.qty || 0;
      if (!p || max === 0) { changed = true; gone.push(c.name); continue; }
      /* المفتاح يحمل السعر: نفس المقاس من دفعتين مختلفتين سطران لا سطر.
         كان هنا مفتاح بلا سعر بينما pushLine يبنيه بالسعر — فلا يتطابقان
         أبداً، فيُضاف السطر مرتين (سطر مكرر حقيقي في السلة). */
      const key = `${c.sku}|${c.color || ''}|${c.size || ''}|${c.price}`;
      if (c.qty > max || c.max !== max || c.vsKey !== key) {
        changed = true;
        next.push({ ...c, qty: Math.min(c.qty, max), max, vsKey: key });
      }
      else next.push(c);
    }
    if (changed) {
      cart = next;
      if (gone.length) toastErr(gone.length === 1 ? `«${gone[0]}» نفد — أُزيل من السلة` : 'بعض موديلات السلة نفدت وأُزيلت');
    }
  });

  /* نبض السلة: سلة فيها فلوس تنتظر — بعد 20 دقيقة سكون تُناده مرة واحدة بلطف،
     ولا يتكرر الإلحاح حتى تُفرَّغ وتبدأ سلة جديدة. */
  let cartReminded = $state(false);
  $effect(() => {
    const fingerprint = cart.map((c) => `${c.sku}:${c.qty}`).join('|');
    if (!cart.length) { cartReminded = false; return; }
    if (cartReminded) return;
    const t = setTimeout(() => {
      cartReminded = true;
      buzz([15, 40, 15]);
      toast('سلتك ما زالت بانتظارك 🛍');
      const bar = document.querySelector('.cartbar');
      if (bar) {
        bar.classList.remove('nudge');
        void bar.offsetWidth;
        bar.classList.add('nudge');
        setTimeout(() => bar.classList.remove('nudge'), 900);
      }
    }, 20 * 60 * 1000);
    return () => clearTimeout(t);
  });

  function archiveLast() {
    if (!cart.length) return;
    lastCart = { items: cart.map((c) => ({ ...c })), at: Date.now() };
    try { localStorage.setItem(LAST_KEY, JSON.stringify(lastCart)); } catch {}
  }
  function dismissLast() {
    lastCart = null;
    try { localStorage.removeItem(LAST_KEY); } catch {}
    buzz(6);
  }
  function restoreLast() {
    if (!lastCart) return;
    cart = lastCart.items.map((c) => ({
      ...c,
      vsKey: `${c.sku}|${c.color || ''}|${c.size || ''}|${c.price}`
    }));
    lastCart = null;
    try { localStorage.removeItem(LAST_KEY); } catch {}
    buzz(10);
    toastOk('أُعيدت آخر سلة — تفضل');
  }

  function addToCart(p, el) {
    if (p.qty <= 0) { toastErr('هذا الموديل نفد من المخزون'); return; }
    /* دُرّبة الغزالة: القطعة تغادر الرف — رقاقة صورتها تطير بقوس ذهبي إلى السلة.
       بعد إطار واحد حتى تكون شارة السلة موجودة (السلة تظهر مع أول إضافة). */
    const fly = () =>
      requestAnimationFrame(() => {
        const badge = document.querySelector('.cart-badge');
        if (!el || !flyToCart(el, p.photo)) popBadge(badge);
      });
    /* سرعة هي الجوهر: لمسة واحدة = +1 قطعة فوراً.
       موديل بعدة تفاصيل → تُضاف أول قطعة متوفرة (أول لون بمقاسه)، والتعديل من السلة أو بالضغط المطول. */
    const variants = variantsOf(p);
    if (variants.length > 1) {
      const v = variants[0];
      addLine({ sku: v.sku, name: p.name, modelId: p.modelId || null, chain: p.modelChain || p.type || p.name, price: p.price, cost: p.cost, category: p.category, type: p.type || '', typeSub: p.typeSub || '', typeSub2: p.typeSub2 || '', typeSub3: p.typeSub3 || '', color: v.color === NOCOLOR ? '' : v.color, size: v.size === '—' ? '' : v.size });
      fly();
      toast(`${p.modelChain || p.type || p.name} — ${v.color === NOCOLOR ? '' : v.color + ' '}${v.size !== '—' ? 'مقاس ' + v.size : ''} × 1`);
      return;
    }
    addLine({ sku: p.sku, name: p.name, modelId: p.modelId || null, chain: p.modelChain || p.type || p.name, price: p.price, cost: p.cost, category: p.category, type: p.type || '', typeSub: p.typeSub || '', typeSub2: p.typeSub2 || '', typeSub3: p.typeSub3 || '', color: p.color || '', size: String(p.size || '').trim() });
    fly();
  }

  /* ضغطة مطولة على بطاقة البيع → قاطع التفاصيل الكامل (ألوان × مقاسات) */
  function openPickerFor(p) {
    if (p.qty <= 0) { toastErr('هذا الموديل نفد من المخزون'); return; }
    if (variantsOf(p).length > 1) { openVariants(p); return; }
    addToCart(p);
  }

  /* من بطاقة الإتمام: افتحي القاطع لهذا الموديل تحديداً وأضيفي مقاساً/لوناً آخر */
  function openVariantsForGroup(g) {
    const p = products.find((x) => x.sku === g.lines[0]?.sku);
    if (!p) { toastErr('هذا الموديل لم يعد في المخزون'); return; }
    openVariants(p);
  }

  /* ---- Variant picker: colors × sizes chosen at checkout, only what's available ---- */
  const NOCOLOR = 'بلا لون';
  function variantsOf(p) {
    /* same model = same internal number (fallback to name for legacy cards) */
    return products
      .filter((x) => modelGroupKey(x) === modelGroupKey(p))
      .map((x) => ({ sku: x.sku, color: (x.color || '').trim() || NOCOLOR, size: String(x.size || '').trim() || '—', qty: x.qty || 0 }))
      .filter((v) => v.qty > 0)
      .sort((a, b) => a.color.localeCompare(b.color, 'ar') || (parseFloat(a.size) || 0) - (parseFloat(b.size) || 0));
  }
  let vOpen = $state(false);
  let vpick = $state(null); // { name, price, cost, variants: [...] }
  let pk = $state({});      // vsKey → qty
  /* الحجز السريع من داخل القاطع: قطعة واحدة لزبونة، 48 ساعة */
  let rName = $state('');
  let rPhone = $state('');

  async function reserveFromPicker() {
    const chosen = vpick.variants.filter((v) => pk[vsKey(v)] > 0);
    const v = chosen[0] || vpick.variants.find((x) => freeOf(x) > 0);
    if (!v) { toastErr('ما فيه قطعة متوفرة للحجز'); return; }
    if (!rName.trim() || rPhone.replace(/\D/g, '').length < 10) {
      toastErr('الاسم ورقم موبايل صحيح مطلوبان للحجز');
      buzz([30, 40, 30]);
      return;
    }
    try {
      await createReservation({ sku: v.sku, customerName: rName, customerPhone: rPhone });
      vOpen = false;
      vpick = null;
      pk = {};
      rName = '';
      rPhone = '';
      buzz([15, 40, 15]);
      celebrateAt(window.innerWidth / 2, window.innerHeight / 2.5, '📌');
      toastOk('حُجزت القطعة — محجوزة 48 ساعة، تطلع من المخزون لحين ما تنحجز');
    } catch (e) {
      toastErr(e?.message || 'تعذر الحجز');
    }
  }

  function openVariants(p) {
    vpick = { name: p.name, modelId: p.modelId || null, chain: p.modelChain || p.type || p.name, price: p.price, cost: p.cost, category: p.category, type: p.type || '', typeSub: p.typeSub || '', typeSub2: p.typeSub2 || '', typeSub3: p.typeSub3 || '', variants: variantsOf(p) };
    pk = {};
    vOpen = true;
    buzz(10);
  }
  const vsKey = (v) => `${v.sku}|${v.color}|${v.size}`;

  /* القاطع: كل لون قسماً، ومقاساته شرائح. الشريحة فارغة = مقاس، ومختارة = − عدد + */
  const vpickGroups = $derived.by(() => {
    if (!vpick) return [];
    const map = new Map();
    for (const v of vpick.variants) {
      let g = map.get(v.color);
      if (!g) {
        g = { color: v.color, hex: v.color === NOCOLOR ? '#d8cfc9' : hexForColor(v.color, opts.colors), items: [], free: 0 };
        map.set(v.color, g);
      }
      g.items.push(v);
      g.free += freeOf(v);
    }
    return [...map.values()];
  });
  const vpickPieces = $derived(Object.values(pk).reduce((a, b) => a + (b || 0), 0));
  const vpickAmount = $derived(vpick ? vpickPieces * (Number(vpick.price) || 0) : 0);
  /* available = shelf stock minus what's already in the cart for that variant */
  function freeOf(v) {
    const [sku, color, size] = [v.sku, v.color === NOCOLOR ? '' : v.color, v.size === '—' ? '' : v.size];
    const inCart = cart
      .filter((c) => c.sku === sku && (c.color || '') === color && (c.size || '') === size)
      .reduce((a, c) => a + c.qty, 0);
    return Math.max(0, v.qty - inCart);
  }
  function bump(v, d) {
    const k = vsKey(v);
    const free = freeOf(v);
    const cur = pk[k] || 0;
    if (d > 0 && cur >= free) { toastErr(free === 0 ? 'هذا المقاس انتهى' : 'أقصى الكمية المتوفرة'); return; }
    const next = cur + d;
    if (next <= 0) { const m = { ...pk }; delete m[k]; pk = m; }
    else pk = { ...pk, [k]: next };
    buzz(6);
  }
  function confirmVariants() {
    const chosen = vpick.variants.filter((v) => pk[vsKey(v)] > 0);
    if (!chosen.length) { toastErr('اختاري لوناً أو مقاساً أولاً'); return; }
    for (const v of chosen) {
      addLine({ sku: v.sku, name: vpick.name, modelId: vpick.modelId || null, chain: vpick.chain || vpick.name, price: vpick.price, cost: vpick.cost, category: vpick.category, type: vpick.type, typeSub: vpick.typeSub, typeSub2: vpick.typeSub2, typeSub3: vpick.typeSub3, color: v.color === NOCOLOR ? '' : v.color, size: v.size === '—' ? '' : v.size }, pk[vsKey(v)]);
    }
    vOpen = false;
    vpick = null;
    pk = {};
    buzz([12, 30, 12]);
  }

  /* ---- الدفعات في السلة ----
     البطاقة قد تحمل أكثر من سعر (دفعة قديمة ودفعة جديدة). الافتراضي هو سعر
     أقدم دفعة، والكمية تُوزَّع على الدفعات بالأقدم أولاً فيصير لكل سعر سطره،
     ثم تختار الزبونة السعر عند الإتمام. */
  function priceGroups(sku) {
    return lotPrices[sku] || [];
  }
  function inCartAt(sku, price, except = null) {
    return cart
      .filter((x) => x !== except && x.sku === sku && Number(x.price) === Number(price))
      .reduce((a, x) => a + x.qty, 0);
  }
  function lineCap(c) {
    const g = priceGroups(c.sku).find((x) => Number(x.price) === Number(c.price));
    if (!g) return Number(c.max) || 0;
    return Math.max(0, g.qty - inCartAt(c.sku, c.price, c));
  }
  function pushLine(v, price, qty) {
    const key = `${v.sku}|${v.color || ''}|${v.size || ''}|${price}`;
    const found = cart.find((c) => c.vsKey === key);
    if (found) { found.qty += qty; cart = cart; return; }
    const g = priceGroups(v.sku).find((x) => Number(x.price) === Number(price));
    const cap = g ? g.qty : (products.find((x) => x.sku === v.sku)?.qty || qty);
    cart = [...cart, { ...v, price, qty, max: cap, vsKey: key }];
  }
  /* one cart line per (sku, color, size, price) — same-kind pieces merge */
  function addLine(v, qty = 1) {
    const step = 6 + Math.min(4, cartCount);
    const groups = priceGroups(v.sku);
    if (!groups.length) {
      /* بطاقة بلا دفعات مفتوحة (حالة نادرة) — السعر كما هو */
      const max = products.find((x) => x.sku === v.sku)?.qty || 0;
      if (inCartAt(v.sku, v.price) + qty > max) { toastErr('وصلت لأقصى الكمية المتوفرة'); return; }
      pushLine(v, v.price, qty);
    } else {
      let left = qty;
      for (const g of groups) {
        if (left <= 0) break;
        const free = g.qty - inCartAt(v.sku, g.price);
        if (free <= 0) continue;
        const take = Math.min(left, free);
        pushLine(v, g.price, take);
        left -= take;
      }
      if (left > 0) { toastErr('وصلت لأقصى الكمية المتوفرة'); buzz([20, 40, 20]); return; }
    }
    buzz(step);
    toast(`${v.name} أُضيف للسلة`);
  }

  function setQty(c, d) {
    if (d > 0 && c.qty >= lineCap(c)) { toastErr('أقصى كمية متوفرة بهذا السعر'); return; }
    c.qty += d;
    if (c.qty <= 0) cart = cart.filter((x) => x !== c);
    else cart = cart;
    buzz(6);
  }

  /* تغيير سعر السطر = تغيير الدفعة التي تُصرف منها القطعة */
  function setLinePrice(c, price) {
    const g = priceGroups(c.sku).find((x) => Number(x.price) === Number(price));
    if (!g) return;
    const free = g.qty - inCartAt(c.sku, price, c);
    if (free < c.qty) {
      toastErr(`الدفعة بسعر ${fmtIQD(price)} فيها ${fmtNum(Math.max(0, free))} قطعة فقط`);
      buzz([20, 40, 20]);
      return;
    }
    c.price = Number(price);
    c.max = g.qty;
    c.vsKey = `${c.sku}|${c.color || ''}|${c.size || ''}|${c.price}`;
    const twin = cart.find((x) => x !== c && x.vsKey === c.vsKey);
    if (twin) {
      twin.qty = Math.min(twin.qty + c.qty, twin.max);
      cart = cart.filter((x) => x !== c);
    } else cart = cart;
    buzz(6);
  }

  /* ---- swap color/size of a cart line — only variants that actually exist in stock ---- */
  /* الأخوات = الموديل كله بالرقم الداخلي — الاسم قد يتغير بتعديل النوع فلا يكفي للمطابقة */
  const modelMates = (c) => {
    const self = products.find((x) => x.sku === c.sku);
    if (!self) return [];
    return products.filter((x) => modelGroupKey(x) === modelGroupKey(self));
  };
  function colorOptsFor(c) {
    const set = new Set(modelMates(c).filter((x) => x.qty > 0).map((x) => (x.color || '').trim() || NOCOLOR));
    set.add((c.color || '').trim() || NOCOLOR); // keep the line's own choice listed
    return [...set].sort((a, b) => a.localeCompare(b, 'ar'));
  }
  function sizeOptsFor(c) {
    /* المقاسات من اللون المختار حصراً — لا خلط مع ألوان أخرى */
    const col = (c.color || '').trim() || NOCOLOR;
    const set = new Set(
      modelMates(c)
        .filter((x) => x.qty > 0 && ((x.color || '').trim() || NOCOLOR) === col)
        .map((x) => String(x.size || '').trim() || '—')
    );
    return [...set].sort((a, b) => (parseFloat(a) || 0) - (parseFloat(b) || 0));
  }
  /* ألوان الموديل كلها مع كمياتها — تظهر في بطاقة البيع */
  function modelColorsOf(p) {
    const map = new Map();
    for (const x of modelMates(p)) {
      const label = (x.color || '').trim() || NOCOLOR;
      const cur = map.get(label) || { label, qty: 0, sizes: [] };
      cur.qty += x.qty || 0;
      const sz = String(x.size || '').trim();
      /* المقاسات المتوفرة فعلياً لهذا اللون — لا المقاسات الفارغة */
      if (sz && sz !== '—' && (x.qty || 0) > 0 && !cur.sizes.includes(sz)) cur.sizes.push(sz);
      map.set(label, cur);
    }
    return [...map.values()].map((v) => ({
      ...v,
      sizes: v.sizes.sort((a, b) => (parseFloat(a) || 0) - (parseFloat(b) || 0)),
      hex: v.label === NOCOLOR ? '#d8cfc9' : hexForColor(v.label, opts.colors)
    }));
  }
  /* the line's sku must follow the chosen color/size — it IS the shelf card */
  function rekeyLine(c) {
    /* بعد تغيير اللون: يبقى السطر داخل اللون المختار فقط */
    const col = (c.color || '').trim() || NOCOLOR;
    const sz = String(c.size || '').trim();
    const inColor = modelMates(c).filter((x) => x.qty > 0 && ((x.color || '').trim() || NOCOLOR) === col);
    const match = inColor.find((x) => String(x.size || '').trim() === sz) || inColor[0];
    if (!match) {
      /* اللون المختار نفد كلياً — يُحذف السطر بدل القفز لسطر لون آخر */
      cart = cart.filter((x) => x !== c);
      toastErr('نفد هذا اللون — حُذف السطر');
      buzz([20, 40, 20]);
      return;
    }
    c.sku = match.sku;
    c.cost = match.cost ?? c.cost;
    c.color = (match.color || '').trim();
    c.size = String(match.size || '').trim();
    /* السعر يتبع دفعات البطاقة الجديدة — إن لم يكن سعر السطر موجوداً فيها
       (لون/مقاس آخر بدفعات أخرى) يعود إلى سعر أقدم دفعة مفتوحة */
    const groups = priceGroups(match.sku);
    if (groups.length && !groups.some((g) => Number(g.price) === Number(c.price))) c.price = groups[0].price;
    c.max = groups.length ? groups.reduce((a, g) => a + g.qty, 0) : (match.qty || 0);
    c.vsKey = `${c.sku}|${c.color || ''}|${c.size || ''}|${c.price}`;
    if (c.qty > c.max) { c.qty = c.max; if (!c.qty) cart = cart.filter((x) => x !== c); }
    /* another line already sells this exact variant → merge into it */
    const twin = cart.find((x) => x !== c && x.vsKey === c.vsKey);
    if (twin) {
      twin.qty = Math.min(twin.qty + c.qty, twin.max);
      cart = cart.filter((x) => x !== c);
      toast('اندمجت مع سطر نفس المقاس');
    }
    buzz(6);
  }

  /* ---- Checkout — خطوتان: القطع ثم التوصيل والمراجعة ---- */
  let checkout = $state(false);
  let step = $state(1);
  let cname = $state('');
  let cphone = $state('');
  let cprovince = $state('');
  let caddress = $state('');
  let fee = $state(5000);
  let company = $state('');
  let companies = $state([]);
  let itemScanOpen = $state(false);
  let saving = $state(false);
  let tried = $state(false);

  /* زبونات محفوظات: دفتر واحد يقرأه الإتمام وشاشة الزبونات معاً (loadCustomerBook).
     النسخة القديمة كانت تبنيه من المبيعات فقط، بسقف 6 زبونات، بلا هاتف —
     فالسابعة غير موجودة، واسمان متشابهان لا يُميَّزان. */
  let customerBook = $state([]);
  let pickerOpen = $state(false);

  async function refreshCustomers() {
    try { customerBook = await loadCustomerBook(); }
    catch (e) { console.error(e); }
  }

  /* الاقتراحات السريعة: أعلى 4 من الترتيب الذكي (VIP ثم الأحدث) */
  const quickCustomers = $derived(customerBook.slice(0, 4));
  /* مفتوحة افتراضياً: الشرائح اختصار يومي، لا شيء يُخفى على أول فتح */
  let custOpen = $state(true);

  const phoneDigits = $derived(cphone.replace(/\D/g, ''));

  /* «زبونة معروفة» أثناء الكتابة: الرقم هو الهوية، والاسم بديل عند غيابه.
     الشرائح القديمة لم تُخبرك بشيء إن لم تكن الزبونة من الستة المعروضة. */
  const knownCustomer = $derived.by(() => {
    if (phoneDigits.length >= 7) {
      const hit = customerBook.find((c) => c.phone.replace(/\D/g, '') === phoneDigits);
      if (hit) return hit;
    }
    const n = cname.trim().toLowerCase();
    if (n.length >= 2) return customerBook.find((c) => c.name.trim().toLowerCase() === n) || null;
    return null;
  });

  function openPicker() {
    refreshCustomers();
    pickerOpen = true;
    buzz(6);
  }

  async function saveNewCustomer({ name, phone }) {
    await upsertCustomer({ name, phone });
    await refreshCustomers();
    toastOk(`حُفظت ${name || phone} في الزبونات`);
  }

  function pickCustomer(c) {
    cname = c.name;
    cphone = c.phone;
    cprovince = PROVINCES.includes(c.province) ? c.province : '';
    caddress = c.address || '';
    tried = false;
    buzz(8);
    toast(`بيانات ${c.name || c.phone} جاهزة`);
  }

  /* ── الانتقال بين الخطوتين: شاحنة واحدة، رحلة واحدة ──
     لا شاحنة تموت في الزر وأخرى تولد على الخيط — بل جسم واحد يخرج من الزر،
     يحلّق إلى الخيط، ثم يسير عليه إلى «التوصيل» ويترك الذهب خلفه.
     المواضع تُقاس فعلياً (getBoundingClientRect) لأن المسافة تتغيّر مع الشاشة. */
  let stepDir = $state(1);
  let advancing = $state(false);
  let flying = $state(null);
  let flyEl = $state(null);
  const FLY_MS = 780;

  async function gotoStep2(e) {
    if (!cart.length || advancing || flying) return;
    const truckIcon = e?.currentTarget?.querySelector('.go-move');
    const thread = document.querySelector('.st-thread');
    const sheetEl = document.querySelector('.sheet');
    if (!truckIcon || !thread || !sheetEl) { step = 2; return; }

    const sr = sheetEl.getBoundingClientRect();
    const a = truckIcon.getBoundingClientRect();
    const t = thread.getBoundingClientRect();
    const x0 = a.left + a.width / 2 - sr.left;
    const y0 = a.top + a.height / 2 - sr.top;
    const x1 = t.right - sr.left - 9;
    const y1 = t.top + t.height / 2 - sr.top;
    const x2 = t.left - sr.left + 7;

    advancing = true; /* يخفي شاحنة الزر ويبدأ ملء الخيط بعد وصول الشاحنة */
    flying = { x0, y0, dx1: x1 - x0, dy1: y1 - y0, dx2: x2 - x0 };
    buzz([12, 30, 12]);
    await tick();
    if (!flyEl) { flying = null; advancing = false; step = 2; return; }

    const anim = flyEl.animate([
      { transform: 'translate(0px, 0px) scale(1)', offset: 0 },
      { transform: `translate(${(x1 - x0) * 0.5}px, ${(y1 - y0) * 0.66}px) scale(1.08)`, offset: 0.28 },
      { transform: `translate(${x1 - x0}px, ${y1 - y0}px) scale(1)`, offset: 0.48 },
      { transform: `translate(${x2 - x0}px, ${y1 - y0}px) scale(0.9)`, offset: 1 }
    ], { duration: FLY_MS, easing: 'cubic-bezier(0.4, 0, 0.25, 1)', fill: 'forwards' });
    anim.onfinish = () => {
      flying = null;
      advancing = false;
      step = 2;
    };
  }

  /* الخروج لا يحجز ارتفاعاً: العنصر المغادر يصير مطلقاً، فارتفاع الورقة يأتي
     من اللوحة الجديدة وحدها. بدونه تتضاعف الورقة وتظهر مساحة فارغة كبيرة. */
  function flyOutAbs(node) {
    node.style.position = 'absolute';
    node.style.top = '0';
    node.style.insetInline = '0';
    return fly(node, { x: -34 * stepDir, duration: 200 });
  }

  function gotoStep1() {
    if (stepDir !== 1 || step !== 2) stepDir = -1;
    step = 1;
    buzz(6);
  }

  /* الحقول الثلاثة الإجبارية: الاسم، موبايل صحيح (10 أرقام على الأقل)، المحافظة */
  const nameValid = $derived(cname.trim().length > 0);
  const phoneValid = $derived(phoneDigits.length >= 10 && phoneDigits.length <= 15);
  const provinceValid = $derived(cprovince !== '');
  const clientValid = $derived(nameValid && phoneValid && provinceValid);
  const missingClient = $derived([
    ...(!nameValid ? ['اسم الزبون'] : []),
    ...(!phoneValid ? ['رقم موبايل صحيح'] : []),
    ...(!provinceValid ? ['المحافظة'] : [])
  ]);

  async function openCheckout() {
    if (!cart.length) return;
    fee = await getSetting('deliveryFee', 5000);
    companies = await getSetting('deliveryCompanies', []);
    /* الدفتر يُقرأ عند الفتح — لا نسخة قديمة من آخر تحميل للشاشة */
    refreshCustomers();
    /* أول شركة جاهزة مُختارة سلفاً — لا «بدون» في الإتمام */
    if (!company && companies.length) company = companies[0];
    step = 1;
    tried = false;
    checkout = true;
    buzz(10);
  }

  function closeCheckout() {
    checkout = false;
    step = 1;
    tried = false;
  }

  /* تأكيد البيع: تحقق حقيقي قبل الحفظ — وأول حقل ناقص يُمرَّر إليه بعينها */
  function confirmCheckout() {
    if (!clientValid) {
      tried = true;
      buzz([30, 40, 30]);
      toastErr(`مطلوب قبل التأكيد: ${missingClient.join(' - ')}`);
      setTimeout(() => document.querySelector('.co-bad')?.scrollIntoView({ behavior: 'smooth', block: 'center' }), 80);
      return;
    }
    finishSale();
  }

  /* cart bar portal — pinned to the viewport, immune to the screen transform */
  let barHost = $state(null);
  $effect(() => {
    if (!barHost) return;
    document.body.appendChild(barHost);
    /* same leak-proofing as the FAB portal: without this the bar haunts other tabs */
    return () => barHost.remove();
  });

  /* لو أُفرغت السلة خلف الورقة المفتوحة (نفدت الكميات) — تُغلق بهدوء */
  $effect(() => {
    if (checkout && !cart.length) { checkout = false; step = 1; }
  });

  async function finishSale() {
    if (saving) return;
    saving = true;
    try {
      const buyerName = cname;
      const salePhoneDigits = cphone.replace(/\D/g, '');
      const sale = await recordSale({
        items: cart.map((c) => ({ sku: c.sku, name: c.name, type: c.type || '', typeSub: c.typeSub || '', typeSub2: c.typeSub2 || '', typeSub3: c.typeSub3 || '', price: c.price, cost: c.cost, qty: c.qty, color: c.color || '', size: c.size || '' })),
        customerName: cname,
        customerPhone: cphone,
        province: cprovince,
        address: caddress,
        deliveryFee: iqd(fee),
        deliveryCompany: company,
        status: 'pending'
      });
      checkout = false;
      step = 1;
      cart = [];
      /* الزبونة تُسجَّل في الدفتر فوراً — تبقى معروفة حتى لو حُذف هذا البيع */
      upsertCustomer({ name: buyerName, phone: cphone, province: cprovince, address: caddress }).catch(() => {});
      cname = ''; cphone = ''; cprovince = ''; caddress = ''; company = ''; tried = false;
      buzz([30, 60, 30, 60, 30]);
      celebrateAt(window.innerWidth / 2, window.innerHeight / 2.8, '🛍️');
      toastOk(`تم البيع #${sale.id} — ${fmtIQD(sale.total)}`);
      /* milestone: today's piece count crossed a threshold (خمس قطع وأعلى) */
      const sold = await piecesSoldToday();
      const ms = milestoneFor(sold);
      if (ms) {
        setTimeout(() => {
          celebrateAt(window.innerWidth / 2, window.innerHeight / 2.4, '🏆');
          buzz([40, 80, 40, 80, 40]);
          toastOk(ms.text, 'success', 4200);
        }, 700);
      }
      /* ختم الغزالة: كل 5 طلبات مكتملة لزبونة واحدة — ولاء يستاهل احتفال */
      if (salePhoneDigits) {
        const all = await db.sales.toArray();
        const orders = all.filter((s) => s.status !== 'returned' && String(s.customerPhone || '').replace(/\D/g, '') === salePhoneDigits).length;
        if (orders > 0 && orders % 5 === 0) {
          setTimeout(() => {
            celebrateAt(window.innerWidth / 2, window.innerHeight / 2, '🦌');
            buzz([30, 60, 30, 60, 30]);
            toastOk(`الختمة ${fmtNum(orders)} لـ${buyerName} — استاهل هدية صغيرة 🎁`, 'success', 5000);
          }, 1400);
        }
      }
    } catch (e) {
      console.error(e);
      toastErr('تعذر إتمام البيع');
    } finally {
      saving = false;
    }
  }
  /* ---- Floating action menu ---- */
  const dialActions = [
    { id: 'scan', label: 'مسح باركود موديل', icon: 'scan' },
    { id: 'paste', label: 'بيع من رسالة واتساب', icon: 'chat' }
  ];
  function onDial(a) {
    if (a.id === 'scan') { f.q = ''; itemScanOpen = true; }
    if (a.id === 'paste') goto('pastesell');
  }
</script>

<div class="stack" style="gap:12px">
  <Glass class="search" radius="var(--r-md)">
    <Icon name="search" size={18} color="var(--taupe)" />
    <input placeholder="ابحث عن موديل…" bind:value={f.q} />
    {#if f.q}<button class="clr" onclick={() => (f.q = '')}><Icon name="x" size={14} /></button>{/if}
  </Glass>

  <!-- Premium filter card — collapsed until needed; values stay untouched -->
  <Glass class="filter-card" data-dd-host>
    <div class="f-head">
      <button class="f-title f-toggle" aria-expanded={fOpen} onclick={() => { fOpen = !fOpen; buzz(6); }}>
        <Icon name="sliders" size={16} color="var(--burgundy)" /> فلاتر
        <span class="f-chev" class:open={fOpen}><Icon name="back" size={13} color="var(--taupe)" /></span>
      </button>
      {#if activeCount > 0}<span class="f-count">{activeCount}</span>{/if}
      <span class="f-spacer"></span>
      {#if fOpen && !isDefault}
        <button class="f-clear" onclick={clearAllFilters}>مسح الكل</button>
      {/if}
    </div>

    {#if fOpen}
      <div class="f-row">
        <Dropdown bind:value={f.cat} options={cats} icon="tag" placeholder="التصنيف: الكل" />
        <Dropdown bind:value={f.typ} options={types} icon="list" placeholder="النوع: الكل" />
      </div>
      <div class="f-row">
        <Dropdown bind:value={f.season} options={seasons} icon="calendar" placeholder="الموسم: الكل" />
        <Dropdown bind:value={f.availSell} options={AVAIL} icon="box" placeholder="الحالة: متوفر" />
        <Dropdown bind:value={f.sort} options={SORTS} icon="sparkle" placeholder="ترتيب: الأحدث" />
      </div>
    {:else if activeTags.length}
      <!-- collapsed but filtered: the active tags stay visible and removable -->
      <div class="f-active">
        {#each activeTags as t (t.key)}
          <span class="f-tag">
            {t.label}
            <button aria-label="إزالة {t.label}" onclick={() => removeTag(t.key)}><Icon name="x" size={11} /></button>
          </span>
        {/each}
      </div>
    {/if}
  </Glass>

  <div class="muted small sort-note">
    {fmtNum(filtered.length)} موديل{f.cat !== 'الكل' ? ` في ${f.cat}` : ''}{f.availSell === 'out' ? ' (نفد)' : ''}
  </div>

  {#if filtered.length === 0}
    <EmptyState
      title={isDefault ? (products.length ? 'لا شيء متوفر حالياً' : 'لا موديلات للبيع') : 'لا نتائج مطابقة'}
      subtitle={isDefault ? (products.length ? 'كل الموديلات نفدت — استكملي الكميات من المخزون أولاً' : 'أضيفي موديلات أولاً من تبويب المخزون') : 'الموديلات موجودة لكن الفلاتر الحالية تخفيها'}
      actionLabel={isDefault ? 'إلى المخزون' : 'عرض الكل'}
      onaction={isDefault ? () => goto('inventory') : clearAllFilters}
      icon={isDefault ? 'box' : 'search'}
    />
  {:else}
    <div class="grid">
      {#each sellShown as p, i (p.sku)}
        {@const gqty = modelQty.get(modelGroupKey(p)) || 0}
        <Glass
          as="button"
          class="sell-card rise {gqty === 0 ? 'oos' : ''}"
          style="animation-delay:{Math.min(i * 0.04, 0.4)}s"
          onlongpress={(e) => openPickerFor(p)}
          onclick={(e) => addToCart(p, e?.currentTarget)}
        >
          <div class="pthumb">
            {#if p.photo}<img src={p.photo} alt={p.name} />{:else}<Icon name="box" size={24} color="var(--taupe)" />{/if}
          </div>
          <div class="pinfo">
            <!-- سلسلة النوع بعرض كامل وتلتف أسطراً — كل التفاصيل تُقرأ -->
            <div class="pname">{p.modelChain || p.type || p.name}</div>
            <!-- لون في كل سطر، ومقاساته بجانبه أفقياً — المقاسات أكثر من الألوان -->
            <div class="pvar">
              {#each modelColorsOf(p) as cc (cc.label)}
                <div class="pv-row" title="{cc.label} — {fmtNum(cc.qty)} قطعة">
                  <i class="pdot" style="background:{cc.hex}"></i>
                  <span class="pv-sizes">
                    {#each cc.sizes.slice(0, 4) as s (s)}<b class="pv-sz">{s}</b>{/each}
                    {#if cc.sizes.length > 4}<b class="pv-sz more">+{cc.sizes.length - 4}</b>{/if}
                    {#if !cc.sizes.length}<b class="pv-sz none">—</b>{/if}
                  </span>
                </div>
              {/each}
            </div>
          </div>
          <!-- السعر بجوار خاتم الإضافة -->
          <div class="psum">
            <span class="pprice">{fmtIQD(p.price)}</span>
          </div>
          <span class="add-ic"><Icon name="plus" size={16} color="#fff" /></span>
        </Glass>
      {/each}
    </div>
    {#if sellVisible < filtered.length}
      <div class="more-row">
        <button type="button" class="chip" onclick={() => (sellVisible += SELL_STEP)}>
          عرض المزيد ({fmtNum(filtered.length - sellVisible)} موديل)
        </button>
        <div bind:this={sellSentinel} class="more-sentinel" aria-hidden="true"></div>
      </div>
    {/if}
  {/if}
  <!-- مساحة سفلية بقدر شريط السلة: بدونه آخر صف يبقى تحته ولا يمكن قراءته -->
  {#if cart.length || lastCart}
    <div class="bar-spacer" aria-hidden="true"></div>
  {/if}
</div>

<!-- Floating cart bar — portaled to <body> so the screen slide-in never drags it -->
<div class="bar-portal" bind:this={barHost}>
  {#if cart.length}
    <div class="cartbar glass-strong">
      <button class="cart-info" onclick={() => { buzz(8); openCheckout(); }}>
        <span class="cart-badge pop alive">{fmtNum(cartCount)}</span>
        <div class="cart-txt">
          <div class="bold">متابعة البيع</div>
          <div class="muted small">{countAr(cart.length, 'سطر', 'سطران', 'أسطر', 'سطر واحد')} — {fmtIQD(subtotal)}</div>
        </div>
      </button>
      <button class="cart-x" onclick={() => { archiveLast(); cart = []; buzz(10); }} aria-label="إفراغ السلة">
        <Icon name="trash" size={17} />
      </button>
    </div>
  {:else if lastCart}
    <!-- Last-cart quick reopen -->
    <div class="cartbar glass-strong">
      <button class="cart-info" onclick={restoreLast}>
        <span class="cart-badge pop undo"><Icon name="undo" size={18} color="#fff" /></span>
        <div class="cart-txt">
          <div class="bold">استرجاع آخر سلة</div>
          <div class="muted small">{fmtNum(lastCount)} عناصر - {fmtIQD(lastSum)}</div>
        </div>
      </button>
      <button class="cart-x" onclick={dismissLast} aria-label="تجاهل">
        <Icon name="x" size={17} />
      </button>
    </div>
  {/if}
</div>

<SpeedDial actions={dialActions} onselect={onDial} label="إجراءات البيع" lift={cart.length > 0 || !!lastCart} />

<!-- Item scanner (finds a product by its barcode/SKU) -->
<Scanner open={itemScanOpen} title="مسح باركود الموديل" onclose={() => (itemScanOpen = false)}
  onscan={(code) => {
    itemScanOpen = false;
    const p = products.find((x) => x.barcode === code || x.sku === code);
    if (p) addToCart(p);
    else toastErr('لا يوجد موديل بهذا الكود — أضيفي الباركود من تفاصيل الموديل');
  }}
/>



<!-- Checkout — خطوتان: القطع ثم التوصيل والمراجعة -->
<Sheet open={checkout} title={step === 1 ? 'إتمام البيع — القطع' : 'إتمام البيع — التوصيل'} onclose={closeCheckout}>
  {#if flying}
    <span class="fly-truck" bind:this={flyEl} style="left:{flying.x0 - 8}px; top:{flying.y0 - 8}px">
      <Icon name="truck" size={15} color="var(--burgundy)" />
    </span>
  {/if}
  {#key step}
  <div class="step-panel">
    <div
      class="step-inner"
      in:fly={{ x: 34 * stepDir, duration: 400, easing: cubicOut, opacity: 0.55 }}
      out:flyOutAbs
    >
  {#if step === 1}
  <div class="stack" style="gap:12px">
    <div class="step-track">
      <span class="st-item on"><i class="st-dot"></i>القطع</span>
      <span class="st-thread" class:filling={advancing}></span>
      <span class="st-item"><i class="st-dot"></i>التوصيل</span>
    </div>
    {#each cartGroups as g (g.key)}
      <Glass class="cmodel" radius="var(--r-md)">
        <div class="cg-head">
          <span class="ci-thumb">{#if g.photo}<img src={g.photo} alt="" />{:else}<Icon name="image" size={14} color="var(--taupe)" />{/if}</span>
          <span class="cg-name">{g.chain}</span>
          <span class="cg-sum">{fmtNum(g.pieces)} · {fmtIQD(g.total)}</span>
        </div>

        <div class="cg-rows">
          {#each g.lines as c (c.vsKey)}
            <div class="cg-row">
              <span class="cg-var">
                <i class="pdot" style="background:{c.color ? hexForColor(c.color, opts.colors) : '#d8cfc9'}"></i>
                <b>{c.color || 'بلا لون'}</b>
                {#if c.size}<span class="cg-sz">{c.size}</span>{:else}<span class="cg-sz one">مقاس واحد</span>{/if}
              </span>
              <div class="stepper sm">
                <button class="stp" onclick={() => setQty(c, -1)}>−</button>
                <span class="qn">{c.qty}</span>
                <button class="stp" onclick={() => setQty(c, +1)}>+</button>
              </div>
              <span class="cg-line">{fmtIQD(c.price * c.qty)}</span>
            </div>
            {#if priceGroups(c.sku).length > 1}
              <div class="price-opts">
                <span class="po-lbl">السعر — أي دفعة؟</span>
                <div class="po-row">
                  {#each priceGroups(c.sku) as pg (pg.price)}
                    <button
                      type="button"
                      class="pchip"
                      class:on={Number(c.price) === Number(pg.price)}
                      onclick={() => setLinePrice(c, pg.price)}
                    >
                      <b>{fmtIQD(pg.price)}</b>
                      <span class="po-sub">{pg.suppliers.join(' · ') || 'بدون مورد'} · {fmtNum(pg.qty)} قطعة</span>
                    </button>
                  {/each}
                </div>
              </div>
            {/if}
          {/each}
        </div>

        <button type="button" class="cg-add" onclick={() => openVariantsForGroup(g)}>
          <Icon name="plus" size={14} /> أضيفي مقاساً أو لوناً
        </button>
      </Glass>
    {/each}

    <div class="sumline">
      <span class="muted small">{countAr(cart.length, 'سطر', 'سطران', 'أسطر', 'سطر واحد')} — {countAr(cartCount, 'قطعة', 'قطعتان', 'قطع')}</span>
      <span class="money">{fmtIQD(subtotal)}</span>
    </div>
    <button class="btn primary lg block go-btn" class:advancing onclick={gotoStep2}>      <span class="go-txt">متابعة للتوصيل</span>
      <span class="go-move">
        {#if advancing}
          <Icon name="truck" size={17} color="#fff" />
        {:else}
          <span class="go-chev"><Icon name="back" size={15} color="#fff" /></span>
        {/if}
      </span>
    </button>
  </div>
  {:else}
  <div class="stack" style="gap:12px">
    <div class="step-track">
      <span class="st-item done"><Icon name="check" size={11} color="var(--gold)" />القطع</span>
      <span class="st-thread filled"></span>
      <span class="st-item on"><i class="st-dot"></i>التوصيل</span>
    </div>
    <button class="step-back" onclick={gotoStep1}>
      <Icon name="undo" size={13} /> رجوع للقطع
    </button>

    <!-- زبونات محفوظات: الرأس يفتح القائمة الكاملة، والسهم على اليسار يطوي الشرائح.
         مطوية/مفتوحة: مفتوحة افتراضياً — الشرائح اختصار لا محتوى مخفي. -->
    <div class="cp-trigger">
      <div class="cpt-head">
        <button type="button" class="cpt-main" onclick={openPicker}>
          <span class="cpt-ic"><Icon name="user" size={15} color="var(--burgundy)" /></span>
          <span class="cpt-txt">
            <b>زبونات محفوظات</b>
            <i>
              {#if customerBook.length}
                {countAr(customerBook.length, 'زبونة', 'زبونتان', 'زبونات')} — لمسة وتتعبى كل الحقول
              {:else}
                ابحثي بالاسم أو الرقم، أو أضيفي زبونة جديدة
              {/if}
            </i>
          </span>
          <span class="cpt-all">الكل <Icon name="back" size={12} /></span>
        </button>
        <button
          type="button"
          class="cpt-toggle"
          aria-label={custOpen ? 'اطوِ الزبونات' : 'اعرضي الزبونات'}
          aria-expanded={custOpen}
          onclick={() => { custOpen = !custOpen; buzz(6); }}
        >
          <span class="cpt-chev" class:open={custOpen}><Icon name="back" size={13} color="var(--taupe)" /></span>
        </button>
      </div>
      {#if custOpen && quickCustomers.length}
        <div class="cpt-quick">
          {#each quickCustomers as c (c.key)}
            <button
              type="button"
              class="cpt-c"
              class:on={phoneDigits.length > 0 && c.phone.replace(/\D/g, '') === phoneDigits}
              onclick={() => pickCustomer(c)}
            >
              <span class="cpt-av">{c.name.trim().charAt(0)}</span>
              <span class="cpt-nm">{c.name}</span>
              <span class="cpt-od">{c.orders ? fmtNum(c.orders) : '—'}</span>
            </button>
          {/each}
        </div>
      {/if}
    </div>

    <div class="row" style="gap:10px">
      <div class="field" style="flex:1" class:co-bad={tried && !nameValid}>
        <label>اسم الزبون <span class="req">*</span></label>
        <input class="input" bind:value={cname} class:invalid={tried && !nameValid} placeholder="الاسم الكامل" />
        {#if tried && !nameValid}<span class="err">الاسم مطلوب</span>{/if}
      </div>
      <div class="field" style="flex:1" class:co-bad={tried && !phoneValid}>
        <label>هاتف الزبون <span class="req">*</span></label>
        <input class="input" bind:value={cphone} inputmode="tel" class:invalid={tried && !phoneValid} placeholder="07xx…" />
        {#if tried && !phoneValid}<span class="err">رقم موبايل صحيح مطلوب (10 أرقام على الأقل)</span>{/if}
      </div>
    </div>

    {#if knownCustomer}
      <div class="cp-known">
        <Icon name="check" size={12} color="var(--good)" />
        <span>
          زبونة معروفة — <b>{knownCustomer.name}</b>
          {#if knownCustomer.orders}· {countAr(knownCustomer.orders, 'عملية', 'عمليتان', 'عمليات')}{/if}
          {#if knownCustomer.province}· {knownCustomer.province}{/if}
        </span>
      </div>
    {/if}

    <div class="row" style="gap:10px">
      <div class="field" style="flex:1" class:co-bad={tried && !provinceValid}>
        <label>المحافظة <span class="req">*</span></label>
        <Pick
          bind:value={cprovince}
          invalid={tried && !provinceValid}
          placeholder="اختاري المحافظة…"
          options={PROVINCES}
        />
        {#if tried && !provinceValid}<span class="err">المحافظة مطلوبة</span>{/if}
      </div>
    </div>
    <div class="row" style="gap:10px">
      <div class="field" style="flex:1">
        <label>العنوان الكامل <span class="muted tiny">(اذا متوفر)</span></label>
        <input class="input" bind:value={caddress} placeholder="أقرب نقطة دالة…" />
      </div>
    </div>

    <div class="row" style="gap:10px">
      <div class="field" style="flex:1">
        <label>أجور التوصيل (د.ع)</label>
        <input class="input" bind:value={fee} inputmode="decimal" dir="ltr" style="text-align:center" />
      </div>
      <div class="field" style="flex:1">
        <label>شركة التوصيل</label>
        {#if companies.length}
          <Pick bind:value={company} placeholder="اختاري الشركة…" options={companies} />
        {:else}
          <Pick placeholder="لا شركات بعد" disabled options={[]} />
          <button class="btn block" style="margin-top:6px" onclick={() => { buzz(8); goto('ledger'); }}>
            <Icon name="plus" size={15} /> ضيفي شركاتك من حساب شركات التوصيل
          </button>
        {/if}
      </div>
    </div>
    <!-- مراجعة الطلب قبل التأكيد: القطع، ثم الحساب -->
    <Glass class="review" radius="var(--r-md)">
      <div class="rv-head">
        <span class="bold small">مراجعة الطلب</span>
        <span class="rv-count">{fmtNum(cartCount)} قطعة — {fmtNum(cart.length)} سطر</span>
      </div>
      <div class="rv-lines">
        {#each cart as c (c.vsKey)}
          <div class="rv-line">
            <VariantBits variants={[c]} />
            <span class="rv-title">{[c.type, c.typeSub, c.typeSub2, c.typeSub3].filter(Boolean).join(' - ') || c.name}</span>
            <span class="rv-qty">× {fmtNum(c.qty)}</span>
            <span class="rv-sum">{fmtIQD(c.price * c.qty)}</span>
          </div>
        {/each}
      </div>
      <div class="rv-totals">
        <div class="row" style="justify-content:space-between"><span class="muted">المجموع</span><span class="money">{fmtIQD(subtotal)}</span></div>
        <div class="row" style="justify-content:space-between"><span class="muted">التوصيل</span><span class="money">{fmtIQD(iqd(fee))}</span></div>
        <div class="row" style="justify-content:space-between">
          <span class="bold">الإجمالي</span>
          <span class="bold" style="font-size:18px; color:var(--burgundy)">{fmtIQD(subtotal + iqd(fee))}</span>
        </div>
      </div>
    </Glass>

    {#if tried && missingClient.length}
      <div class="comiss pop">مطلوب قبل التأكيد: {missingClient.join(' - ')}</div>
    {/if}

    <button class="btn primary lg block" onclick={confirmCheckout} disabled={saving || !cart.length}>
      <Icon name="check" size={20} /> تأكيد البيع
    </button>
  </div>
  {/if}
    </div>
  </div>
  {/key}
</Sheet>

<!-- Variant picker: اختاري الألوان والمقاسات المتوفرة قبل إتمام البيع -->
<Sheet open={vOpen} title={vpick ? vpick.name : ''} onclose={() => { vOpen = false; vpick = null; pk = {}; }}>
  {#if vpick}
    <div class="stack" style="gap:12px">
      <p class="muted small" style="margin:0">اختاري الكمية لكل لون ومقاس متوفر — تُضاف للسلة كما حددتِها.</p>
      {#each vpickGroups as cg (cg.color)}
        <div class="vp-group">
          <div class="vp-gh">
            <i class="pdot" style="background:{cg.hex}"></i>
            <b>{cg.color}</b>
            <span class="muted tiny">{fmtNum(cg.free)} متوفر</span>
          </div>
          <div class="vp-chips">
            {#each cg.items as v (vsKey(v))}
              {@const k = vsKey(v)}
              {@const q = pk[k] || 0}
              {#if q > 0}
                <div class="vp-chip on">
                  <span class="vp-sz">{v.size === '—' ? 'واحد' : v.size}</span>
                  <button class="vp-mini" aria-label="أنقصي" onclick={() => bump(v, -1)}>−</button>
                  <b class="vp-q">{q}</b>
                  <button class="vp-mini" aria-label="زيدي" onclick={() => bump(v, +1)} disabled={freeOf(v) === 0}>+</button>
                </div>
              {:else}
                <button
                  class="vp-chip"
                  disabled={freeOf(v) === 0}
                  onclick={() => bump(v, +1)}
                  title={freeOf(v) === 0 ? 'نفد' : `متوفر ${freeOf(v)}`}
                >
                  <span class="vp-sz">{v.size === '—' ? 'واحد' : v.size}</span>
                  <span class="vp-st">{freeOf(v) || '—'}</span>
                </button>
              {/if}
            {/each}
          </div>
        </div>
      {/each}

      <div class="vp-foot">
        <span class="vp-tot">
          {fmtNum(vpickPieces)} قطعة
          {#if vpickPieces > 0}<b>· {fmtIQD(vpickAmount)}</b>{/if}
        </span>
      </div>
      <button class="btn primary lg block" onclick={confirmVariants} disabled={!Object.keys(pk).length}>
        <Icon name="check" size={20} />
        أضيفي للسلة ({Object.values(pk).reduce((a, b) => a + b, 0)} قطعة)
      </button>

      <hr class="divider-gold" style="margin:2px 0" />

      <!-- الحجز السريع: قطعة واحدة لزبونة بدون ما تطلعين من البيع -->
      <p class="muted tiny" style="margin:0">أو احجزيها لزبونة — قطعة واحدة، 48 ساعة:</p>
      <div class="row" style="gap:8px">
        <input class="input" bind:value={rName} placeholder="اسم الزبونة…" style="flex:1; min-width:0" />
        <input class="input" bind:value={rPhone} inputmode="tel" placeholder="07xx…" style="flex:1; min-width:0" />
      </div>
      <button class="btn block" onclick={reserveFromPicker}>
        <Icon name="pin" size={16} /> احجزيها
      </button>
    </div>
  {/if}
</Sheet>

<!-- خارج الورقة عمداً: ورقة الإتمام عليها transform، فأي عنصر fixed بداخلها
     يتموضع نسبةً إليها لا للشاشة — والمنتقي يجب أن يطفو فوقها. -->
<CustomerPicker
  open={pickerOpen}
  customers={customerBook}
  selectedPhone={cphone}
  onpick={pickCustomer}
  onclose={() => (pickerOpen = false)}
  onsave={saveNewCustomer}
/>

<style>
  :global(.search) {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 14px;
    height: 50px;
    border-radius: var(--r-md);
  }
  :global(.search) input {
    flex: 1;
    border: none;
    outline: none;
    background: transparent;
    font-family: inherit;
    font-size: 14.5px;
    font-weight: 600;
    color: var(--ink);
  }
  .clr { background: none; border: none; color: var(--taupe); cursor: pointer; padding: 4px; }

  .f-row { display: flex; gap: 8px; }
  .f-row > :global(.dd) { flex: 1; min-width: 0; }
  .sort-note { margin-top: -4px; }
  .more-row { display: flex; justify-content: center; padding: 18px 0 28px; }
  .more-sentinel { height: 1px; width: 100%; }

  .grid { display: flex; flex-direction: column; gap: 10px; padding-bottom: 150px; }
  .pdot {
    display: inline-block; width: 10px; height: 10px;
    border-radius: 50%; border: 1px solid var(--line-2);
    margin-inline-end: 4px; vertical-align: -1px;
  }

  /* ── بطاقات البيع: صف هادئ بلا خطوط — الصورة والنوع والسعر والخاتم ──
     ⚠️ الصنف `.sell-card` — لا `.pcard` المشترك. كان ثلاثة مكوّنات (بيع،
     البيع من رسالة، إصلاح الموديلات) تُعرّف `:global(.pcard)`، و`:global()`
     في Svelte **ليست محصورة بالمكوّن** بل تُطبَّق على التطبيق كله. فما إن
     تُفتح شاشة أخرى حتى يسري صنفها على بطاقة البيع ويقلب صفّها. لكل شاشة
     صنفها الخاص — والتصميم هنا هو تصميم v0.25.0 الأصلي بلا أي تغيير:
     صفّ واحد — الصورة يميناً، ثم النوع والألوان والمقاسات في الوسط،
     ثم السعر، ثم خاتم الإضافة في أقصى اليسار. */
  :global(.sell-card) {
    position: relative;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 12px;
    cursor: pointer;
    text-align: start;
    transition: transform 0.16s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  :global(.sell-card:active) { transform: scale(0.985); }
  :global(.sell-card.oos) { opacity: 0.6; }
  .pthumb {
    width: 68px; height: 68px;
    border-radius: 14px;
    flex: none;
    display: flex; align-items: center; justify-content: center;
    background: linear-gradient(150deg, rgba(255, 255, 255, 0.65), rgba(181, 73, 91, 0.07));
    border: 1.5px solid rgba(201, 161, 90, 0.45); /* خيط الصورة الذهبي */
    box-shadow: 0 0 0 3px rgba(201, 161, 90, 0.07), 0 3px 10px rgba(58, 26, 32, 0.08);
    overflow: hidden;
  }
  .pthumb img { width: 100%; height: 100%; object-fit: cover; }
  :global(.sell-card.oos) .pthumb img { filter: grayscale(0.55); }
  .pvar { display: flex; flex-direction: column; gap: 3px; }
  .pv-row { display: flex; align-items: center; gap: 5px; }
  .pv-sizes { display: flex; align-items: center; gap: 3px; flex-wrap: wrap; }
  .pv-sz {
    font-size: 11px;
    font-weight: 800;
    line-height: 1;
    color: var(--burgundy-deep);
    background: rgba(181, 73, 91, 0.09);
    border-radius: 5px;
    padding: 2px 4px;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }
  .pv-sz.more { color: var(--taupe); background: rgba(156, 123, 107, 0.14); }
  .pv-sz.none { color: var(--taupe); background: rgba(156, 123, 107, 0.1); }
  .pinfo { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 3px; }
  .pname { font-weight: 800; font-size: 14px; color: var(--ink); line-height: 1.55; word-break: break-word; }
  /* السعر بجوار خاتم الإضافة */
  .psum { flex: none; display: flex; flex-direction: column; align-items: flex-end; }
  .pprice { font-weight: 900; font-size: 15px; color: var(--burgundy); font-variant-numeric: tabular-nums; letter-spacing: 0.2px; }
  /* دائرة عنابية بلا إطار ذهبي — النقر على البطاقة كلها يضيف */
  .add-ic {
    flex: none;
    width: 38px; height: 38px;
    border-radius: 50%;
    background: linear-gradient(150deg, var(--burgundy), var(--burgundy-deep));
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 4px 12px rgba(181, 73, 91, 0.38), inset 0 1px 0 rgba(255, 255, 255, 0.28);
    transition: transform 0.15s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  :global(.sell-card:active) .add-ic { transform: scale(0.86) rotate(-6deg); }

  .bar-portal { display: contents; }
  /* فراغ أسفل القائمة بقدر الشريط العائم — بدونه آخر موديل يُغطّى */
  .bar-spacer { height: 108px; }
  .cartbar {
    position: fixed;
    bottom: calc(var(--nav-h) + 22px + var(--sab));
    left: 12px;
    right: 12px;
    max-width: 536px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 11px 8px 8px; /* أعلى أوسع قليلاً — خياطة الإيصال تسكن فيها */
    border-radius: 20px;
    z-index: 45;
  }
  /* خياطة الإيصال أُزيلت بطلب صاحبة البوتيك — الشريط أنظف بلاها */
  .cart-info {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 12px;
    background: none;
    border: none;
    cursor: pointer;
    text-align: start;
    padding: 4px 6px;
  }
  .cart-badge {
    width: 40px; height: 40px;
    border-radius: 50%;
    background: linear-gradient(150deg, var(--burgundy), var(--burgundy-deep));
    color: #fff;
    display: flex; align-items: center; justify-content: center;
    font-weight: 800;
    font-size: 16px;
    box-shadow: 0 6px 16px rgba(181, 73, 91, 0.4);
  }
  /* نبض السلة: الشارة تتنفس بهدوء ما دامت فيها قطع — تبدأ بعد سكون الأربعين الثانية */
  :global(.cart-badge.alive) {
    animation:
      pop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) both,
      cart-breathe 2.6s ease-in-out 0.8s infinite;
  }
  @keyframes cart-breathe {
    0%, 100% { transform: scale(1); box-shadow: 0 6px 16px rgba(181, 73, 91, 0.4); }
    50% { transform: scale(1.05); box-shadow: 0 8px 22px rgba(181, 73, 91, 0.62); }
  }
  /* المناداة اللطيفة للسلة الناسية — مرة واحدة، لا إلحاح */
  :global(.cartbar.nudge) { animation: cart-nudge 0.7s cubic-bezier(0.34, 1.56, 0.64, 1); }
  @keyframes cart-nudge {
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-8px) rotate(-0.5deg); }
    45% { transform: translateX(7px) rotate(0.4deg); }
    70% { transform: translateX(-3px); }
  }
  @media (prefers-reduced-motion: reduce) {
    :global(.cart-badge.alive), :global(.cartbar.nudge) { animation: none; }
  }
  .cart-txt { flex: 1; display: flex; flex-direction: column; align-items: flex-start; }
  .cart-badge.undo {
    background: linear-gradient(150deg, var(--gold), var(--gold-deep));
    box-shadow: 0 6px 16px rgba(164, 128, 62, 0.35);
    display: flex; align-items: center; justify-content: center;
  }
  .cart-x {
    width: 40px; height: 40px;
    border-radius: 12px;
    border: 1px solid var(--line-2);
    background: rgba(255, 255, 255, 0.5);
    color: var(--burgundy);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
  }

  /* بطاقة واحدة لكل موديل: الرأس هوية، والصفوف ألوان×مقاسات */
  :global(.cmodel) {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding: 10px 12px;
    border-radius: var(--r-md);
  }
  .cg-head { display: flex; align-items: center; gap: 9px; }
  .cg-name { flex: 1; min-width: 0; font-weight: 800; font-size: 13.5px; color: var(--ink); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .cg-sum { flex: none; font-size: 11.5px; font-weight: 800; color: var(--taupe); font-variant-numeric: tabular-nums; }
  .cg-rows { display: flex; flex-direction: column; gap: 2px; border-top: 1px dashed rgba(201, 161, 90, 0.32); padding-top: 6px; }
  .cg-row { display: flex; align-items: center; gap: 8px; padding: 3px 0; }
  .cg-var { flex: 1; min-width: 0; display: flex; align-items: center; gap: 5px; }
  .cg-var b { font-size: 12px; font-weight: 800; color: var(--ink-2); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .cg-sz {
    flex: none; font-size: 11px; font-weight: 800; line-height: 1;
    color: var(--burgundy-deep); background: rgba(181, 73, 91, 0.09);
    border-radius: 5px; padding: 2px 5px; font-variant-numeric: tabular-nums;
  }
  .cg-sz.one { color: var(--taupe); background: rgba(156, 123, 107, 0.12); }
  .cg-line { flex: none; font-size: 12px; font-weight: 800; color: var(--ink); font-variant-numeric: tabular-nums; min-width: 62px; text-align: end; }
  .stepper.sm { gap: 4px; }
  .stepper.sm .stp { width: 28px; height: 28px; border-radius: 9px; font-size: 16px; }
  .stepper.sm .qn { min-width: 16px; font-size: 13px; }
  .cg-add {
    display: inline-flex; align-items: center; justify-content: center; gap: 5px;
    font-family: inherit; font-size: 11.5px; font-weight: 800;
    color: var(--burgundy); background: none;
    border: 1px dashed rgba(181, 73, 91, 0.35); border-radius: 10px;
    padding: 6px 8px; cursor: pointer;
  }
  .cg-add:active { background: rgba(181, 73, 91, 0.06); }
  .ci-thumb {
    flex: none;
    width: 40px; height: 40px;
    border-radius: 10px;
    overflow: hidden;
    display: flex; align-items: center; justify-content: center;
    background: rgba(255, 255, 255, 0.5);
    border: 1px solid var(--line);
  }
  .ci-thumb img { width: 100%; height: 100%; object-fit: cover; }
  /* اختيار سعر الدفعة عند الإتمام — يظهر فقط حين تختلف الأسعار فعلاً */
  .price-opts { display: flex; flex-direction: column; gap: 5px; margin-top: 2px; }
  .po-lbl { font-size: 11px; font-weight: 700; color: var(--taupe); }
  .po-row { display: flex; gap: 6px; flex-wrap: wrap; }
  .pchip {
    flex: 1 1 0;
    min-width: 0;
    display: flex; flex-direction: column; align-items: flex-start; gap: 1px;
    padding: 7px 9px;
    border-radius: 11px;
    border: 1.5px solid var(--line);
    background: rgba(255, 255, 255, 0.55);
    color: var(--ink);
    cursor: pointer;
    transition: border-color 0.18s, background 0.18s, transform 0.15s;
  }
  .pchip b { font-size: 12.5px; font-weight: 800; }
  .pchip .po-sub { font-size: 11px; color: var(--taupe); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 100%; }
  .pchip.on {
    border-color: var(--burgundy);
    background: linear-gradient(150deg, rgba(181, 73, 91, 0.12), rgba(201, 161, 90, 0.14));
    box-shadow: 0 3px 10px rgba(181, 73, 91, 0.14);
  }
  .pchip:active { transform: scale(0.97); }
  /* القاطع: ألوان أقساماً، ومقاساتها شرائح مضغوطة */
  .vp-group { display: flex; flex-direction: column; gap: 6px; }
  .vp-gh { display: flex; align-items: center; gap: 6px; }
  .vp-gh b { font-size: 12.5px; font-weight: 900; color: var(--ink); }
  .vp-gh .muted { margin-inline-start: auto; }
  .vp-chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .vp-chip {
    /* grid عمودي صريح: flex كان يرصّ المحتوى تحت بعضه رغم row */
    display: inline-grid;
    grid-auto-flow: column;
    grid-auto-columns: max-content;
    align-items: center;
    gap: 5px;
    white-space: nowrap;
    font-family: inherit; cursor: pointer;
    padding: 6px 9px; border-radius: 10px;
    border: 1px solid var(--line-2);
    background: rgba(255, 255, 255, 0.65);
    color: var(--ink);
    transition: border-color 0.15s, background 0.15s, transform 0.12s;
  }
  .vp-chip:active { transform: scale(0.95); }
  .vp-chip:disabled { opacity: 0.4; cursor: not-allowed; }
  .vp-chip.on {
    border-color: rgba(181, 73, 91, 0.55);
    background: rgba(181, 73, 91, 0.08);
  }
  .vp-sz { font-size: 13px; font-weight: 900; font-variant-numeric: tabular-nums; }
  .vp-st { font-size: 10.5px; font-weight: 800; color: var(--taupe); font-variant-numeric: tabular-nums; }
  .vp-mini {
    width: 22px; height: 22px; border-radius: 7px;
    border: none; background: rgba(255, 255, 255, 0.9);
    color: var(--burgundy); font-size: 14px; font-weight: 900; line-height: 1;
    cursor: pointer; font-family: inherit;
    display: inline-flex; align-items: center; justify-content: center;
  }
  .vp-mini:disabled { opacity: 0.35; }
  .vp-q { font-size: 13px; font-weight: 900; color: var(--burgundy-deep); min-width: 12px; text-align: center; font-variant-numeric: tabular-nums; }
  .vp-foot { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
  .vp-tot { font-size: 12.5px; font-weight: 800; color: var(--taupe); font-variant-numeric: tabular-nums; }
  .vp-tot b { color: var(--burgundy); font-weight: 900; }
  .stepper { display: flex; align-items: center; gap: 8px; flex: none; }
  .stp {
    width: 34px; height: 34px;
    border-radius: 11px;
    border: 1px solid var(--line-2);
    background: rgba(255, 255, 255, 0.6);
    font-size: 19px;
    font-weight: 800;
    color: var(--burgundy);
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    line-height: 1;
    transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  .stp:active { transform: scale(0.85); }
  .qn { min-width: 22px; text-align: center; font-weight: 800; font-variant-numeric: tabular-nums; }

  :global(.totals) { padding: 12px 16px; border-radius: var(--r-md); display: flex; flex-direction: column; gap: 6px; }

  .req { color: var(--burgundy); font-weight: 800; }
  .err { display: block; font-size: 11px; color: var(--burgundy); font-weight: 700; margin-top: 3px; }
  :global(.invalid) { border-color: rgba(181, 73, 91, 0.55) !important; background: rgba(181, 73, 91, 0.05); }

  /* ── خطوتا الإتمام: خيط الدفتر يربط القطع بالتوصيل ── */
  .step-track { display: flex; align-items: center; gap: 8px; padding: 0 2px; }
  .st-item { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; font-weight: 800; color: var(--taupe); }
  .st-item.on { color: var(--burgundy); }
  .st-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--line-2); flex: none; transition: background 0.2s, box-shadow 0.2s; }
  .st-item.on .st-dot { background: var(--burgundy); box-shadow: 0 0 0 3px rgba(181, 73, 91, 0.15); }
  .st-thread { flex: 1; height: 1.5px; position: relative; background: linear-gradient(to left, rgba(201, 161, 90, 0.15), rgba(201, 161, 90, 0.55)); }
  .st-thread.filled { background: linear-gradient(to left, rgba(201, 161, 90, 0.55), rgba(201, 161, 90, 0.9)); }
  .st-item.done { color: var(--gold-ink); }
  /* الشاحنة تصل الخيط عند ٤٨٪ من الرحلة، فيبدأ الذهب بالامتلاء عندها */
  .st-thread.filling::before {
    content: '';
    position: absolute;
    inset-block: 0;
    right: 0;
    width: 0;
    background: linear-gradient(to left, rgba(201, 161, 90, 0.95), rgba(201, 161, 90, 0.6));
    animation: thread-fill 406ms linear 374ms forwards;
  }
  @keyframes thread-fill {
    from { width: 0; }
    to { width: 100%; }
  }
  /* الشاحنة الطائرة: جسم واحد من الزر إلى الخيط، خارج تدفّق الورقة.
     الأيقونة نفسها تقود يميناً، والسير في RTL يساراً — فتُقلب أفقياً */
  .fly-truck {
    position: fixed;
    z-index: 6;
    width: 16px; height: 16px;
    display: inline-flex; align-items: center; justify-content: center;
    filter: drop-shadow(0 2px 4px rgba(181, 73, 91, 0.35));
    pointer-events: none;
    will-change: transform;
  }
  .fly-truck :global(svg) { transform: scaleX(-1); }
  /* لوحة الخطوة: الارتفاع ينزلق، والمحتوى يدخل من جهة التقدّم */
  /* لوحة الخطوة: موضع نسبي كي يخرج المغادر مطلقاً بلا أن يحجز ارتفاعاً */
  .step-panel { position: relative; overflow: hidden; }
  .step-inner { will-change: transform, opacity; }

  /* زر المتابعة: بلا ذهب على العنابي — أبيض عالي التباين يتحرك عند الضغط */
  .go-btn { display: flex; align-items: center; justify-content: center; gap: 8px; }
  .go-move { display: inline-flex; align-items: center; justify-content: center; width: 20px; height: 20px; }
  .go-chev { display: inline-flex; transform: rotate(180deg); animation: go-nudge 2.6s ease-in-out infinite; }
  @keyframes go-nudge {
    0%, 74%, 100% { transform: rotate(180deg) translateX(0); }
    84% { transform: rotate(180deg) translateX(-2px); }
    92% { transform: rotate(180deg) translateX(0); }
  }
  /* الشاحنة غادرت الزر فعلاً — لا نترك نسخة ثانية تحتها */
  .go-btn.advancing .go-move { opacity: 0; }

  @media (prefers-reduced-motion: reduce) {
    .go-chev { animation: none; }
    .fly-truck { display: none; }
    .st-thread.filling::before { animation-duration: 1ms; animation-delay: 0ms; }
  }
  .step-back {
    align-self: flex-start;
    display: inline-flex; align-items: center; gap: 5px;
    background: none; border: none; cursor: pointer;
    font-family: inherit; font-size: 12px; font-weight: 800;
    color: var(--burgundy); padding: 2px 4px;
  }
  /* ---------- زبونات محفوظات (زر + اقتراحات سريعة) ---------- */
  .cp-trigger {
    border-radius: var(--r-md);
    border: 1px solid rgba(201, 161, 90, 0.34);
    background: linear-gradient(158deg, rgba(255, 255, 255, 0.8), rgba(201, 161, 90, 0.09));
    overflow: hidden;
  }
  /* الرأس صفّان: الزر الرئيسي (يفتح القائمة) والسهم (يطوي) — السهم في الطرف */
  .cpt-head {
    width: 100%;
    display: flex;
    align-items: stretch;
  }
  .cpt-main {
    flex: 1;
    min-width: 0;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 12px;
    border: none;
    background: none;
    text-align: start;
    cursor: pointer;
    font-family: inherit;
    color: var(--ink);
  }
  .cpt-main:active { background: rgba(181, 73, 91, 0.05); }
  .cpt-toggle {
    flex: none;
    width: 40px;
    border: none;
    background: none;
    cursor: pointer;
    display: inline-flex; align-items: center; justify-content: center;
    border-inline-start: 1px solid rgba(201, 161, 90, 0.3);
  }
  .cpt-toggle:active { background: rgba(181, 73, 91, 0.05); }
  .cpt-chev { display: inline-flex; transform: rotate(90deg); transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1); }
  .cpt-chev.open { transform: rotate(-90deg); }
  .cpt-ic {
    flex: none;
    width: 32px; height: 32px;
    border-radius: 11px;
    display: inline-flex; align-items: center; justify-content: center;
    background: rgba(181, 73, 91, 0.1);
    border: 1px solid rgba(181, 73, 91, 0.15);
  }
  .cpt-txt { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 1px; }
  .cpt-txt b { font-size: 13px; font-weight: 900; color: var(--burgundy-deep); }
  .cpt-txt i {
    font-size: 11px; font-weight: 600; font-style: normal; color: var(--taupe);
    overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  }
  .cpt-all {
    flex: none;
    display: inline-flex; align-items: center; gap: 3px;
    font-size: 11px; font-weight: 800; color: var(--burgundy);
  }
  /* السهم يشير لليسار في RTL = «تقدّم» */
  .cpt-all :global(svg) { transform: rotate(90deg); }
  /* تلتف بدل أن تنزلق أفقياً — الانزلاق كان يقطع أول اسم عند الحافة */
  .cpt-quick {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 0 10px 10px;
  }
  /* عرض الشريحة على قدر اسمها — لا انكماش ولا اقتطاع؛ الزائد ينزل سطراً */
  .cpt-c {
    flex: 0 0 auto;
    min-width: 0;
    max-width: 100%;
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 6px 9px;
    border-radius: 999px;
    border: 1px solid var(--line);
    background: rgba(255, 255, 255, 0.72);
    cursor: pointer;
    font-family: inherit;
  }
  .cpt-c.on {
    border-color: rgba(181, 73, 91, 0.45);
    background: rgba(181, 73, 91, 0.09);
  }
  .cpt-av {
    flex: none;
    width: 22px; height: 22px;
    border-radius: 50%;
    display: inline-flex; align-items: center; justify-content: center;
    background: linear-gradient(150deg, var(--burgundy), var(--burgundy-deep));
    color: #fff; font-size: 11px; font-weight: 900;
  }
  .cpt-nm {
    /* basis auto لا 0 — وإلا لم يحسب عرض الشريحة اسمَها فتُقتطع كلها */
    flex: 0 1 auto; min-width: 0;
    font-size: 11.5px; font-weight: 800; color: var(--ink);
    overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  }
  .cpt-od {
    flex: none;
    font-size: 11px; font-weight: 800; color: var(--taupe);
    background: rgba(156, 123, 107, 0.14);
    border-radius: 999px;
    padding: 1px 5px;
    font-variant-numeric: tabular-nums;
  }
  /* «زبونة معروفة» أثناء الكتابة — تأكيد فوري أن هذا الرقم مسجّل */
  .cp-known {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 7px 11px;
    border-radius: 11px;
    background: rgba(78, 138, 95, 0.09);
    border: 1px solid rgba(78, 138, 95, 0.24);
    font-size: 11.5px;
    font-weight: 600;
    color: var(--ink-2);
  }
  .cp-known b { color: var(--burgundy-deep); font-weight: 900; }
  /* إطار الحقل الناقص — العين تُمرَّر إليه عند التأكيد الفاشل */
  .co-bad { outline: 2px solid rgba(181, 73, 91, 0.45); outline-offset: 4px; border-radius: 12px; }
  .comiss {
    font-size: 12px; font-weight: 800; color: var(--burgundy-deep);
    background: var(--accent-soft);
    border: 1px solid rgba(181, 73, 91, 0.25);
    border-radius: 12px; padding: 9px 12px;
  }
  .sumline { display: flex; align-items: center; justify-content: space-between; padding: 2px 4px; }

  /* ── مراجعة الطلب: القطع ملخصة ثم الحساب — قبل التأكيد بآخر نظرة ── */
  :global(.review) { padding: 12px 14px; display: flex; flex-direction: column; gap: 9px; }
  .rv-head { display: flex; align-items: center; justify-content: space-between; }
  .rv-count { font-size: 11px; font-weight: 800; color: var(--taupe); font-variant-numeric: tabular-nums; }
  .rv-lines { display: flex; flex-direction: column; gap: 6px; max-height: 148px; overflow-y: auto; }
  .rv-line { display: flex; align-items: center; gap: 7px; font-size: 11.5px; }
  .rv-title { flex: 1; min-width: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: var(--ink-2); font-weight: 700; }
  .rv-qty { font-weight: 800; color: var(--taupe); font-variant-numeric: tabular-nums; flex: none; }
  .rv-sum { font-weight: 800; color: var(--ink); font-variant-numeric: tabular-nums; flex: none; }
  .rv-totals { display: flex; flex-direction: column; gap: 6px; border-top: 1.5px dashed rgba(201, 161, 90, 0.45); padding-top: 9px; }
</style>
