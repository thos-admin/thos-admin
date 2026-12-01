<!DOCTYPE html>
<html lang="en-ZA">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<title>THOS Admin</title>
<meta name="theme-color" content="#0b1320">
<link rel="icon" type="image/png" href="https://cdn.shopify.com/s/files/1/0613/0515/9770/files/Untitled_design_13.png?v=1723892185">
<link rel="alternate icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='12' fill='%230b1320'/%3E%3Cpath d='M12 30 32 13l20 17v21H12z' fill='none' stroke='%23FFC629' stroke-width='5' stroke-linejoin='round'/%3E%3Crect x='27' y='35' width='10' height='10' fill='%23FFC629'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800&family=Hanken+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --night:#0b1320; --night-2:#131e33; --lamp:#FFC629;
  --bg:#f3f5f8; --card:#ffffff; --ink:#0b1320; --ink-2:#47526a; --muted:#6b7690; --line:#e3e7ee; --line-2:#d3d9e3;
  --income:#4170c0; --expense:#b97f00; /* chart: money in vs out */
  --good:#18794e; --good-bg:#e6f4ec; --warn:#94600a; --warn-bg:#fdf3dc; --bad:#b4232c; --bad-bg:#fde8e8; --info:#2c5aa0; --info-bg:#e7eefa; --mute-bg:#eef0f4;
  --display:"Big Shoulders Display","Arial Narrow",sans-serif; --body:"Hanken Grotesk",system-ui,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--body);background:var(--bg);color:var(--ink);font-size:15px;line-height:1.5;-webkit-font-smoothing:antialiased}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0}
a{color:var(--info)}
:focus-visible{outline:3px solid var(--lamp);outline-offset:2px}
.num,td.money,th.money{font-variant-numeric:tabular-nums;text-align:right;white-space:nowrap}
[hidden]{display:none !important}

/* login */
.login{min-height:100vh;display:grid;place-items:center;background:var(--night);padding:20px}
.login form{width:min(380px,100%);background:var(--night-2);border:1px solid #25344f;border-radius:10px;padding:36px 30px;color:#eef1f6}
.login svg{width:44px;height:44px;margin-bottom:18px}
.login h1{font-family:var(--display);font-weight:800;font-size:34px;line-height:1;margin-bottom:6px}
.login p{color:#93a0b8;margin-bottom:24px}
.login input{width:100%;padding:13px 14px;border-radius:6px;border:1.5px solid #2c3c5b;background:var(--night);color:#eef1f6;margin-bottom:14px}
.login input:focus{outline:none;border-color:var(--lamp)}
.login .err{color:#ff9b8a;font-size:14px;min-height:20px;margin:-4px 0 10px}

/* shell */
.app{display:grid;grid-template-columns:232px minmax(0,1fr);min-height:100vh}
.side{background:var(--night);color:#c5cddc;position:sticky;top:0;height:100vh;overflow-y:auto;display:flex;flex-direction:column;padding:20px 12px}
.side-brand{display:flex;align-items:center;gap:10px;padding:2px 10px 22px;color:#fff;text-decoration:none}
.side-brand svg{width:30px;height:30px}
.brand-logo{display:block;max-width:100%;height:auto;max-height:64px;object-fit:contain}
.side-brand .brand-logo{max-height:58px}
.login .brand-logo{max-height:84px;margin:0 auto 22px 0}
.topbar .brand-logo{max-height:36px;max-width:160px}
.side-brand .logo-fallback{display:flex;align-items:center;gap:10px}
.has-logo .logo-fallback,.side-brand.has-logo .logo-fallback{display:none}
.side-brand b{font-family:var(--display);font-weight:800;font-size:20px;line-height:1}
.side-group{font-size:12px;font-weight:600;color:#5f6e8b;padding:16px 12px 6px}
.side a.nav{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:9px 12px;border-radius:6px;text-decoration:none;color:#c5cddc;font-weight:500;position:relative}
.side a.nav:hover{background:#131e33;color:#fff}
.side a.nav.active{background:#18253c;color:#fff}
.side a.nav.active::before{content:"";position:absolute;left:0;top:8px;bottom:8px;width:3px;border-radius:3px;background:var(--lamp)}
.badge{background:var(--lamp);color:var(--night);font-size:12px;font-weight:700;border-radius:999px;padding:1px 8px;min-width:22px;text-align:center}
.side-foot{margin-top:auto;padding:16px 12px 4px;display:flex;flex-direction:column;gap:8px}
.side-foot a,.side-foot button{color:#93a0b8;font-size:14px;text-decoration:none;text-align:left}
.side-foot a:hover,.side-foot button:hover{color:#fff}
.topbar{display:none}
main{padding:28px 32px 60px;min-width:0}
.page-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;flex-wrap:wrap;margin-bottom:20px}
.page-head h1{font-family:var(--display);font-weight:800;font-size:38px;line-height:1}
.page-head .sub{color:var(--muted);margin-top:6px}
.actions{display:flex;gap:8px;flex-wrap:wrap}

/* buttons */
.btn{display:inline-flex;align-items:center;gap:8px;padding:9px 15px;border-radius:6px;font-weight:600;font-size:14px;border:1.5px solid var(--line-2);background:var(--card);color:var(--ink);text-decoration:none;white-space:nowrap}
.btn:hover{border-color:var(--ink-2)}
.btn.primary{background:var(--night);border-color:var(--night);color:#fff}
.btn.primary:hover{background:#1c2a44}
.btn.lamp{background:var(--lamp);border-color:var(--lamp);color:var(--night)}
.btn.danger{color:var(--bad);border-color:#f0c4c6}
.btn.danger:hover{border-color:var(--bad)}
.btn.sm{padding:6px 10px;font-size:13px}
.btn[disabled]{opacity:.55;cursor:wait}

/* toolbar */
.toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:14px}
.toolbar input,.toolbar select{padding:9px 12px;border:1.5px solid var(--line-2);border-radius:6px;background:var(--card)}
.toolbar input[type=search]{min-width:240px;flex:1;max-width:340px}
.toolbar .count{margin-left:auto;color:var(--muted);font-size:14px}

/* cards & tables */
.card{background:var(--card);border:1px solid var(--line);border-radius:10px}
.card-h{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;padding:16px 18px 10px}
.card-h h2{font-size:16px;font-weight:700}
.card-h a,.card-h button{font-size:14px;font-weight:600;color:var(--info)}
.table-wrap{overflow-x:auto}
table.t{width:100%;border-collapse:collapse;font-size:14px}
.t th{text-align:left;font-weight:600;color:var(--muted);font-size:13px;padding:11px 14px;border-bottom:1px solid var(--line);white-space:nowrap;background:#fafbfc}
.t th.money,.t th.num{text-align:right}
.t td{padding:11px 14px;border-bottom:1px solid var(--line);vertical-align:middle}
.t tbody tr{cursor:pointer}
.t tbody tr:hover td{background:#f7f9fc}
.t tfoot td{font-weight:700;background:#fafbfc;border-bottom:0}
.t td strong{font-weight:600}
.t .muted{color:var(--muted)}
.t tr.static{cursor:default}
.empty{padding:40px 20px;text-align:center;color:var(--muted)}
.empty .btn{margin-top:12px}

.pill{display:inline-block;padding:2px 9px;border-radius:999px;font-size:12px;font-weight:600;white-space:nowrap}
.pill.good{background:var(--good-bg);color:var(--good)}
.pill.warn{background:var(--warn-bg);color:var(--warn)}
.pill.bad{background:var(--bad-bg);color:var(--bad)}
.pill.info{background:var(--info-bg);color:var(--info)}
.pill.mute{background:var(--mute-bg);color:var(--ink-2)}
.neg{color:var(--bad)}
.pos{color:var(--good)}

/* dashboard */
.kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin-bottom:18px}
.kpi{padding:16px 18px}
.kpi .k-label{color:var(--muted);font-size:13px;font-weight:600}
.kpi .k-val{font-size:26px;font-weight:700;letter-spacing:-.01em;margin-top:4px;font-variant-numeric:tabular-nums;line-height:1.15}
.kpi .k-note{font-size:13px;color:var(--muted);margin-top:4px}
.kpi.alert .k-val{color:var(--bad)}
button.kpi.pick{text-align:left;font:inherit;color:inherit;cursor:pointer;width:100%;transition:border-color .15s,box-shadow .15s}
button.kpi.pick:hover{border-color:var(--line-2);box-shadow:0 6px 18px -10px rgba(11,19,32,.35)}
button.kpi.pick.on{border-color:var(--night);box-shadow:inset 0 0 0 1px var(--night)}
button.kpi.pick .go{color:var(--info);opacity:0;transition:opacity .15s}
button.kpi.pick:hover .go,button.kpi.pick.on .go{opacity:1}
a.kpi{text-decoration:none;color:inherit;display:block}
a.kpi:hover{border-color:var(--line-2)}
.dash-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin-top:14px}
.chart-card{padding-bottom:12px}
.legend{display:flex;gap:16px;font-size:13px;color:var(--ink-2)}
.legend i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:6px;vertical-align:-1px}
.chart{position:relative;padding:4px 18px 0}
.chart svg{width:100%;height:260px;display:block;overflow:visible}
.tip{position:absolute;pointer-events:none;background:var(--night);color:#fff;font-size:13px;padding:8px 10px;border-radius:6px;white-space:nowrap;transform:translate(-50%,-100%);margin-top:-8px;z-index:3;box-shadow:0 6px 18px rgba(11,19,32,.25)}
.tip b{display:block;margin-bottom:2px}
.tip span{display:flex;justify-content:space-between;gap:14px}
.list{list-style:none}
.list li{display:flex;justify-content:space-between;gap:12px;padding:10px 18px;border-top:1px solid var(--line);font-size:14px}
.list li .sub{color:var(--muted);font-size:13px}
.list li > div:last-child{text-align:right;white-space:nowrap}

/* statement */
.stat-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin-bottom:18px}
.section{margin-top:18px}
.info-row{display:flex;gap:22px;flex-wrap:wrap;color:var(--ink-2);margin-top:8px;font-size:14px}
.back{display:inline-flex;align-items:center;gap:6px;color:var(--muted);font-weight:600;font-size:14px;margin-bottom:10px}
.back:hover{color:var(--ink)}

/* modal */
.modal-bg{position:fixed;inset:0;background:rgba(11,19,32,.55);display:flex;align-items:flex-start;justify-content:center;padding:5vh 16px;z-index:60;overflow-y:auto}
.modal{background:var(--card);border-radius:12px;width:min(620px,100%);box-shadow:0 30px 80px rgba(11,19,32,.35)}
.modal.wide{width:min(900px,100%)}
.modal-h{display:flex;justify-content:space-between;align-items:center;padding:18px 22px;border-bottom:1px solid var(--line)}
.modal-h h2{font-size:18px;font-weight:700}
.modal-x{width:34px;height:34px;border-radius:6px;font-size:22px;line-height:1;color:var(--muted)}
.modal-x:hover{background:var(--bg);color:var(--ink)}
.modal-b{padding:20px 22px}
.modal-f{display:flex;justify-content:space-between;gap:10px;padding:14px 22px;border-top:1px solid var(--line);background:#fafbfc;border-radius:0 0 12px 12px;flex-wrap:wrap}
.modal-f .right{display:flex;gap:8px;margin-left:auto}
.fgrid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.f{display:flex;flex-direction:column;gap:6px}
.f.full,.fgrid > .full{grid-column:1/-1}
.fgrid > .actions{align-items:center}
.f label{font-size:13px;font-weight:600;color:var(--ink-2)}
.f input,.f select,.f textarea{padding:10px 12px;border:1.5px solid var(--line-2);border-radius:6px;background:#fff;width:100%}
.f input:focus,.f select:focus,.f textarea:focus{outline:none;border-color:var(--night)}
.f textarea{min-height:84px;resize:vertical}
.f .hint{font-size:12px;color:var(--muted)}
.check{display:flex;align-items:center;gap:8px;font-weight:600;font-size:14px}
.form-err{color:var(--bad);font-size:14px;font-weight:500;margin-top:12px}

/* invoice editor */
.items{width:100%;border-collapse:collapse;margin-top:6px}
.items th{font-size:12px;color:var(--muted);text-align:left;padding:6px 6px;font-weight:600}
.items td{padding:4px 6px;vertical-align:top}
.items input{width:100%;padding:9px 10px;border:1.5px solid var(--line-2);border-radius:6px}
.items input:focus{outline:none;border-color:var(--night)}
.items .rm{width:32px;height:38px;color:var(--muted);font-size:20px}
.items .rm:hover{color:var(--bad)}
.inv-total{display:flex;justify-content:flex-end;gap:24px;font-weight:700;font-size:18px;margin-top:12px;font-variant-numeric:tabular-nums}
.kv{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-bottom:18px}
.kv div{background:var(--bg);border-radius:8px;padding:10px 12px}
.kv span{display:block;font-size:12px;color:var(--muted);font-weight:600}
.kv b{font-size:17px;font-variant-numeric:tabular-nums}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--night);color:#fff;padding:12px 18px;border-radius:8px;font-weight:600;font-size:14px;z-index:80;box-shadow:0 10px 30px rgba(0,0,0,.25)}
.toast.err{background:var(--bad)}

/* retainer grid */
.rgrid{overflow-x:auto}
.app > div{min-width:0}
.rgrid table{border-collapse:separate;border-spacing:0;width:100%;font-size:14px}
.rgrid th{font-size:12px;font-weight:600;color:var(--muted);padding:10px 4px;text-align:center;background:#fafbfc;border-bottom:1px solid var(--line);white-space:nowrap}
.rgrid th:first-child,.rgrid td:first-child{position:sticky;left:0;z-index:1;text-align:left;background:#fff;padding:8px 14px;min-width:190px;border-right:1px solid var(--line)}
.rgrid th:first-child{background:#fafbfc;z-index:2}
.rgrid td{padding:4px 3px;border-bottom:1px solid var(--line);text-align:center}
.rgrid tr.off td:first-child strong{color:var(--muted)}
.rgrid th.now{color:var(--ink);background:#fff6d6}
.rgrid td.now{background:#fffbeb}
.rgrid .fee{font-size:12px;color:var(--muted);font-weight:500}
.rgrid td.owed{white-space:nowrap;text-align:right;padding-right:14px;font-variant-numeric:tabular-nums}
.rc{width:100%;min-width:58px;height:30px;border-radius:7px;font-size:12px;font-weight:700;border:1px solid transparent;transition:transform .1s}
.rc:hover{box-shadow:0 0 0 2px var(--night)}
.rc:active{transform:scale(.96)}
.c-rec{background:#e3f3ea;color:#18794e}
.c-x{background:#fde4e4;color:#b4232c}
.c-na{background:transparent;color:#a3abba;font-weight:500}
.c-up{background:#fff;border:1px dashed #d3d9e3;color:transparent}
.legend-row{display:flex;gap:16px;flex-wrap:wrap;font-size:13px;color:var(--ink-2);margin:0 0 12px}
.legend-row span{display:inline-flex;align-items:center;gap:6px}
.dot{display:inline-block;width:11px;height:11px;border-radius:50%;flex:none}
.s-rec{background:#18794e}.s-not_rec{background:#d23b3b}.s-na{background:#c3c9d4}.s-up{border:1.5px dashed #a3abba}
.smenu{position:absolute;z-index:95;background:#fff;border:1px solid var(--line);border-radius:12px;box-shadow:0 18px 40px -12px rgba(11,19,32,.35);padding:6px;min-width:190px}
.smenu button{display:flex;align-items:center;gap:10px;width:100%;padding:9px 10px;border-radius:8px;font-size:14px;font-weight:500;text-align:left}
.smenu button:hover{background:var(--bg)}
.smenu button.on{font-weight:700;background:var(--bg)}
.smenu .hd{font-size:12px;color:var(--muted);padding:6px 10px 4px;font-weight:600}
.tog{font-size:12px;font-weight:700;padding:4px 11px;border-radius:999px;border:1.5px solid transparent;white-space:nowrap}
.tog.on{background:var(--good-bg);color:var(--good)}
.tog.off{background:var(--mute-bg);color:var(--ink-2)}
.tog:hover{border-color:currentColor}
.ystrip{display:grid;grid-template-columns:70px repeat(12,minmax(0,1fr));gap:4px;align-items:center;padding:6px 18px}
.ystrip .yl{font-weight:700;font-size:14px}
.ystrip .ml{font-size:11px;color:var(--muted);text-align:center}
.tx-in{color:var(--good)} .tx-out{color:var(--bad)}
.m-only{display:none}
body.limited .side .nav:not(.allow), body.limited .side-group, body.limited .side-foot .own{display:none}
.clock{padding:22px;margin-bottom:16px}
.clock .big{font-size:40px;font-weight:700;font-variant-numeric:tabular-nums;line-height:1.1}
.clock .row{display:flex;gap:10px;flex-wrap:wrap;align-items:flex-end;margin-top:14px}
.clock .row > *{flex:1 1 220px}
.clock .row .btn{flex:0 0 auto;padding:12px 22px;font-size:16px}
.clock select,.clock input{width:100%;padding:11px 12px;border:1px solid var(--line-2);border-radius:10px;font:inherit;background:#fff}
.btn.go{background:var(--good);color:#fff;border-color:var(--good)}
.btn.stop{background:var(--bad);color:#fff;border-color:var(--bad)}
.live{display:inline-flex;align-items:center;gap:6px;font-size:13px;font-weight:600;color:var(--good)}
.live:before{content:"";width:8px;height:8px;border-radius:50%;background:var(--good);animation:pulse 1.4s infinite}
@keyframes pulse{50%{opacity:.3}}
.k-sec{margin:6px 0 0;font-size:14px;color:var(--night);border-bottom:1px solid var(--line);padding-bottom:6px}
.svc-list{border:1px solid var(--line);border-radius:12px;padding:6px 10px 10px}
.svc-h,.svc-row,.svc-tot{display:grid;grid-template-columns:1fr 120px 130px;gap:8px;align-items:center}
.svc-h{font-size:12px;color:var(--muted);font-weight:600;padding:6px 4px;border-bottom:1px solid var(--line)}
.svc-h span:not(:first-child),.svc-tot span:not(:first-child){text-align:right}
.svc-row{padding:7px 4px;border-bottom:1px solid var(--line)}
.svc-row .svc-n{display:flex;gap:10px;align-items:flex-start;cursor:pointer;font-size:14px;margin:0}
.svc-row .svc-n b{display:block;font-weight:600} .svc-row .svc-n small{color:var(--muted);font-size:12px}
.svc-row .svc-n input[type=checkbox]{margin-top:3px;width:18px !important;height:18px;flex:0 0 18px;padding:0}
.svc-row .svc-n{text-align:left;font-weight:400;color:var(--ink)} .svc-row .svc-n span{flex:1;min-width:0}
.svc-tot span{white-space:nowrap}
.svc-row .amt{width:100%;text-align:right;padding:7px 8px;border:1px solid var(--line-2);border-radius:8px;font:inherit;background:#fff}
.svc-row:not(.on) .amt{opacity:.45}
.svc-row.on{background:#fffbea}
.svc-row.other .svc-n{align-items:center}
.svc-row .o-desc{flex:1;padding:7px 9px;border:1px solid var(--line-2);border-radius:8px;font:inherit}
.o-x{border:0;background:none;font-size:20px;color:var(--muted);cursor:pointer;padding:0 4px}
.svc-tot{padding:10px 4px 2px;font-weight:700}
@media (max-width:700px){.svc-h,.svc-row,.svc-tot{grid-template-columns:1fr 84px 84px;gap:6px}.svc-row .svc-n{font-size:13px}}
.svc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:8px}
.svc{display:flex;gap:10px;align-items:flex-start;border:1px solid var(--line);border-radius:10px;padding:10px 12px;cursor:pointer;font-size:14px}
.svc:has(input:checked){border-color:var(--night);background:#fffbea}
.svc input{margin-top:3px} .svc b{display:block} .svc small{color:var(--muted);font-size:12px;line-height:1.4}
.now-chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:16px}
.now-chips span{background:var(--good-bg);color:var(--good);border-radius:999px;padding:6px 12px;font-size:13px;font-weight:600}
.side-foot .who{display:block;font-size:12px;color:#8a94a8;margin-bottom:6px}
.lead-head{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px;margin-bottom:16px}
.lead-head .card{padding:14px 16px}
.lead-head .big{font-size:26px;font-weight:700;line-height:1.1;font-variant-numeric:tabular-nums}
.lead-head .sm{font-size:13px;color:var(--muted);margin-top:3px}
.days{width:100%;border-collapse:collapse;font-size:13px}
.days th,.days td{padding:6px 8px;border-bottom:1px solid var(--line);text-align:right;white-space:nowrap}
.days th:first-child,.days td:first-child{text-align:left}
.days th{color:var(--muted);font-weight:600}
.tl{list-style:none;margin:0;padding:0}
.tl li{display:grid;grid-template-columns:1fr auto;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}
.tl li:last-child{border-bottom:0}
.tl .t1{font-weight:600}
.tl .t2{font-size:13px;color:var(--muted);margin-top:2px}
.tl .note{margin-top:6px;white-space:pre-wrap;font-size:14px}
.tl img{width:72px;height:72px;object-fit:cover;border-radius:8px;border:1px solid var(--line);display:block}
.proof-drop{border:1.5px dashed var(--line-2);border-radius:10px;padding:14px;text-align:center;cursor:pointer;color:var(--muted);font-size:14px;display:block}
.proof-drop:hover{border-color:var(--night);color:var(--ink)}
.proof-drop img{max-height:160px;max-width:100%;border-radius:8px;display:block;margin:0 auto 8px}
.proof-drop input{display:none}
.lead-info{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px 18px;font-size:14px;margin-bottom:14px}
.lead-info b{display:block;font-size:12px;color:var(--muted);font-weight:600;margin-bottom:2px}
@media (max-width:700px){ .toolbar input[type=search]{flex-basis:100%} table.t.bank{min-width:0;width:100%} .t.bank td:last-child{white-space:nowrap} .t.bank .d-only{display:none} .t.bank .m-only{display:block} }
@media (max-width:1100px){ .kpis,.stat-grid{grid-template-columns:repeat(2,minmax(0,1fr))} .dash-grid{grid-template-columns:1fr} }
@media (max-width:860px){
  .app{grid-template-columns:1fr}
  .side{position:fixed;inset:0 auto 0 0;width:260px;z-index:70;transform:translateX(-100%);transition:transform .25s}
  .app.menu .side{transform:none;box-shadow:20px 0 60px rgba(0,0,0,.35)}
  .topbar{display:flex;align-items:center;justify-content:space-between;background:var(--night);color:#fff;padding:10px 14px;position:sticky;top:0;z-index:50}
  .topbar b{font-family:var(--display);font-weight:800;font-size:20px}
  .topbar button{color:#fff;width:40px;height:40px;font-size:22px}
  main{padding:20px 14px 60px}
  .page-head h1{font-size:32px}
  .fgrid{grid-template-columns:1fr}
  .kv{grid-template-columns:repeat(2,minmax(0,1fr))}
  .toolbar input[type=search]{min-width:0;max-width:none;width:100%}
  .kpi .k-val{font-size:22px}
}
@media print{ .side,.topbar,.actions,.toolbar{display:none !important} .app{display:block} main{padding:0} }
</style>
</head>
<body>

<div class="login" id="login" hidden>
  <form id="loginForm">
    <img class="brand-logo" src="https://cdn.shopify.com/s/files/1/0613/0515/9770/files/Untitled_design_13.png?v=1723892185" alt="The House of Services" onload="this.parentElement.classList.add('has-logo')" onerror="this.remove()">
    <span class="logo-fallback"><svg viewBox="0 0 64 64" aria-hidden="true"><path d="M8 30 32 9l24 21v25H8z" fill="none" stroke="#FFC629" stroke-width="5" stroke-linejoin="round"/><rect x="26" y="34" width="12" height="12" fill="#FFC629"/></svg></span>
    <h1>Admin</h1>
    <p>Log in to manage clients, leads and payments.</p>
    <label for="pw" style="display:block;font-size:13px;font-weight:600;margin-bottom:6px;color:#c5cddc">Password</label>
    <input id="pw" type="password" autocomplete="current-password" required autofocus>
    <p class="err" id="loginErr" role="alert"></p>
    <button class="btn lamp" style="width:100%;justify-content:center;padding:12px" type="submit">Log in</button>
  </form>
</div>

<div class="app" id="app" hidden>
  <aside class="side" id="side">
    <a class="side-brand" href="#dashboard"><img class="brand-logo" src="https://cdn.shopify.com/s/files/1/0613/0515/9770/files/Untitled_design_13.png?v=1723892185" alt="The House of Services" onload="this.parentElement.classList.add('has-logo')" onerror="this.remove()"><span class="logo-fallback"><svg viewBox="0 0 64 64" aria-hidden="true"><path d="M8 30 32 9l24 21v25H8z" fill="none" stroke="#FFC629" stroke-width="5" stroke-linejoin="round"/><rect x="26" y="34" width="12" height="12" fill="#FFC629"/></svg><b>The House of Services</b></span></a>
    <a class="nav" href="#dashboard" data-v="dashboard">Dashboard</a>
    <div class="side-group">Clients</div>
    <a class="nav" href="#clients" data-v="clients">Clients</a>
    <a class="nav" href="#contracts" data-v="contracts">Contracts</a>
    <a class="nav" href="#leads" data-v="leads">Leads <span class="badge" id="leadBadge" hidden></span></a>
    <a class="nav" href="#time" data-v="time">Time</a>
    <div class="side-group">Money</div>
    <a class="nav" href="#transactions" data-v="transactions">Transactions</a>
    <a class="nav" href="#retainers" data-v="retainers">Retainers</a>
    <a class="nav" href="#debtors" data-v="debtors">Debtors</a>
    <div class="side-group">Account</div>
    <a class="nav" href="#settings" data-v="settings">Settings</a>
    <div class="side-foot">
      <span class="who" id="whoAmI"></span>
      <a href="/" target="_blank" rel="noopener" class="own">View website</a>
      <button id="logout">Log out</button>
    </div>
  </aside>
  <div>
    <div class="topbar"><button id="menuBtn" aria-label="Open menu">☰</button><span style="display:flex;align-items:center"><img class="brand-logo" src="https://cdn.shopify.com/s/files/1/0613/0515/9770/files/Untitled_design_13.png?v=1723892185" alt="The House of Services" onload="this.parentElement.classList.add('has-logo')" onerror="this.remove()"><b class="logo-fallback">THOS Admin</b></span><span style="width:40px"></span></div>
    <main id="main"></main>
  </div>
</div>

<script>
(() => {
/* ================= helpers ================= */
const $ = (s, el = document) => el.querySelector(s);
const esc = (s) => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const num = (v) => Number(v || 0);
const money = (v, dash) => {
  const n = num(v);
  if (dash && !n) return '<span class="muted">–</span>';
  const s = Math.abs(n).toFixed(2).split('.');
  return (n < 0 ? '−' : '') + 'R ' + s[0].replace(/\B(?=(\d{3})+(?!\d))/g, ' ') + '.' + s[1];
};
const moneyShort = (n) => { n = num(n); const a = Math.abs(n); return (n < 0 ? '−' : '') + 'R ' + (a >= 1e6 ? (a/1e6).toFixed(1) + 'm' : a >= 1e3 ? (a/1e3).toFixed(a >= 1e4 ? 0 : 1) + 'k' : a.toFixed(0)); };
const MONTHS = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
const dt = (s) => { if (!s) return '<span class="muted">–</span>'; const [y,m,d] = String(s).slice(0,10).split('-'); return `${+d} ${MONTHS[m-1]} ${y}`; };
const mon = (s) => { if (!s) return '–'; const [y,m] = String(s).slice(0,7).split('-'); return `${MONTHS[m-1]} ${y}`; };
const todayISO = () => { const d = new Date(); d.setMinutes(d.getMinutes() - d.getTimezoneOffset()); return d.toISOString().slice(0,10); };
const addDays = (iso, n) => { const d = new Date(iso + 'T00:00:00Z'); d.setUTCDate(d.getUTCDate() + n); return d.toISOString().slice(0,10); };
const waNum = (p) => { let d = String(p || '').replace(/\D/g, ''); if (d.startsWith('0')) d = '27' + d.slice(1); return d; };
const PILL = {
  active:'good', paid:'good', won:'good', completed:'mute', ended:'mute', cancelled:'mute', void:'mute', lost:'mute', draft:'mute',
  paused:'warn', partial:'warn', follow_up:'warn', quoted:'info', contacted:'info', unpaid:'info', sent:'info', new:'warn', overdue:'bad', retainer:'info', project:'mute',
};
const pill = (s) => s ? `<span class="pill ${PILL[s] || 'mute'}">${esc(s[0].toUpperCase() + s.slice(1).replace(/_/g, ' '))}</span>` : '';

let token = localStorage.getItem('thos_token');
let ME = null;               // { role: 'admin' | 'sales', name }
const isOwner = () => !!ME && ME.role === 'admin';
const homeView = () => !ME ? '' : ME.role === 'admin' ? 'dashboard' : ME.role === 'staff' ? 'time' : 'leads';
// pages each login can open: salespeople get Leads and Time, employees get Time
const allowedViews = () => !ME ? [] : ME.role === 'staff' ? ['time'] : ME.role === 'sales' ? ['leads', 'time'] : null;
const cache = {};

async function api(path, opts = {}) {
  const r = await fetch('/api' + path, {
    method: opts.method || 'GET',
    headers: { 'Content-Type': 'application/json', ...(token ? { Authorization: 'Bearer ' + token } : {}) },
    body: opts.body ? JSON.stringify(opts.body) : undefined,
  });
  const j = await r.json().catch(() => ({}));
  if (r.status === 401 && path !== '/login') { logout(j.error); throw new Error(j.error || 'Log in again.'); }
  if (!r.ok) throw new Error(j.error || 'The server could not complete that request.');
  return j;
}
const A = (p, o) => api('/admin' + p, o);

function toast(msg, err) {
  const t = document.createElement('div');
  t.className = 'toast' + (err ? ' err' : '');
  t.textContent = msg; t.setAttribute('role', 'status');
  document.body.appendChild(t);
  setTimeout(() => t.remove(), err ? 4500 : 2600);
}

/* ================= auth ================= */
function showLogin(msg) {
  $('#app').hidden = true; $('#login').hidden = false;
  $('#loginErr').textContent = msg || '';
  setTimeout(() => $('#pw').focus(), 50);
}
function logout(msg) { token = null; ME = null; localStorage.removeItem('thos_token'); document.body.classList.remove('limited'); clearInterval(window.__tick); showLogin(msg); }
$('#loginForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const btn = e.target.querySelector('button'); btn.disabled = true;
  try {
    const { token: t } = await api('/login', { method: 'POST', body: { password: $('#pw').value } });
    token = t; localStorage.setItem('thos_token', t); $('#pw').value = '';
    start();
  } catch (err) { $('#loginErr').textContent = err.message; }
  btn.disabled = false;
});
$('#logout').addEventListener('click', () => logout());
$('#menuBtn').addEventListener('click', () => $('#app').classList.toggle('menu'));

/* ================= data helpers ================= */
async function clients(force) { if (force || !cache.clients) cache.clients = await A('/clients'); return cache.clients; }
async function contracts(force) { if (force || !cache.contracts) cache.contracts = await A('/contracts'); return cache.contracts; }
const bust = () => { delete cache.clients; delete cache.contracts; };
async function refreshLeadBadge() {
  try { const l = await A('/leads'); const n = l.filter(x => x.status === 'new').length; const b = $('#leadBadge'); b.hidden = !n; b.textContent = n; } catch {}
}

/* ================= modal + form builder ================= */
function modal({ title, body, wide, foot }) {
  const bg = document.createElement('div');
  bg.className = 'modal-bg';
  bg.innerHTML = `<div class="modal ${wide ? 'wide' : ''}" role="dialog" aria-modal="true" aria-label="${esc(title)}">
    <div class="modal-h"><h2>${esc(title)}</h2><button class="modal-x" aria-label="Close">×</button></div>
    <div class="modal-b"></div>${foot ? '<div class="modal-f"></div>' : ''}</div>`;
  const m = bg.firstElementChild;
  if (typeof body === 'string') $('.modal-b', m).innerHTML = body; else $('.modal-b', m).appendChild(body);
  if (foot) { if (typeof foot === 'string') $('.modal-f', m).innerHTML = foot; else $('.modal-f', m).appendChild(foot); }
  const close = () => { bg.remove(); document.removeEventListener('keydown', onKey); };
  const onKey = (e) => { if (e.key === 'Escape') close(); };
  document.addEventListener('keydown', onKey);
  $('.modal-x', m).addEventListener('click', close);
  bg.addEventListener('mousedown', (e) => { if (e.target === bg) close(); });
  document.body.appendChild(bg);
  setTimeout(() => { const f = m.querySelector('input:not([type=hidden]):not([type=checkbox]),select,textarea'); f && f.focus(); }, 30);
  return { el: m, close };
}

async function fieldHTML(f, val) {
  const id = 'f_' + f.k;
  const req = f.req ? ' required' : '';
  const v = val ?? f.def ?? '';
  let input;
  switch (f.t) {
    case 'textarea': input = `<textarea id="${id}" name="${f.k}"${req}>${esc(v)}</textarea>`; break;
    case 'select': input = `<select id="${id}" name="${f.k}"${req}>${f.opts.map(o => { const [ov, ol] = Array.isArray(o) ? o : [o, o[0].toUpperCase() + o.slice(1)]; return `<option value="${esc(ov)}"${String(ov) === String(v) ? ' selected' : ''}>${esc(ol)}</option>`; }).join('')}</select>`; break;
    case 'client': {
      const cs = await clients();
      input = `<select id="${id}" name="${f.k}"${req}><option value="">${f.req ? 'Choose a client' : 'Not linked to a client'}</option>${cs.map(c => `<option value="${c.id}"${String(c.id) === String(v) ? ' selected' : ''}>${esc(c.name)}</option>`).join('')}</select>`;
      break;
    }
    case 'contract': input = `<select id="${id}" name="${f.k}" data-val="${esc(v)}"><option value="">Not linked to a contract</option></select>`; break;
    case 'money': input = `<input id="${id}" name="${f.k}" type="number" step="0.01" min="0" inputmode="decimal" value="${esc(v)}"${req}>`; break;
    case 'number': input = `<input id="${id}" name="${f.k}" type="number" step="1" value="${esc(v)}"${req}>`; break;
    case 'date': input = `<input id="${id}" name="${f.k}" type="date" value="${esc(String(v).slice(0,10))}"${req}>`; break;
    case 'month': input = `<input id="${id}" name="${f.k}" type="month" value="${esc(String(v).slice(0,7))}"${req}>`; break;
    case 'checkbox': return `<div class="f ${f.full ? 'full' : ''}"><label class="check"><input type="checkbox" name="${f.k}"${v === true || v === 'true' || v === '' && f.def ? ' checked' : ''}> ${esc(f.l)}</label></div>`;
    default: input = `<input id="${id}" name="${f.k}" type="${f.t || 'text'}" value="${esc(v)}"${req}>`;
  }
  return `<div class="f ${f.full || f.t === 'textarea' ? 'full' : ''}"><label for="${id}">${esc(f.l)}${f.req || f.t === 'select' ? '' : ' <span style="font-weight:400;color:var(--muted)">(optional)</span>'}</label>${input}${f.hint ? `<span class="hint">${esc(f.hint)}</span>` : ''}</div>`;
}

// Fill the contract select based on the chosen client
async function wireLinkedSelects(form) {
  const cSel = form.querySelector('[name=client_id]');
  const kSel = form.querySelector('select[name=contract_id]');
  if (!cSel || !kSel) return;
  const cons = await contracts();
  const fill = () => {
    const keep = kSel.value || kSel.dataset.val;
    kSel.innerHTML = `<option value="">Not linked to a contract</option>` + cons.filter(k => String(k.client_id) === cSel.value).map(k => `<option value="${k.id}"${String(k.id) === String(keep) ? ' selected' : ''}>${esc(k.title)}</option>`).join('');
  };
  cSel.addEventListener('change', fill); fill();
}

function readForm(form, fields) {
  const out = {};
  for (const f of fields) {
    const el = form.elements[f.k];
    if (!el) continue;
    let v = f.t === 'checkbox' ? el.checked : el.value.trim();
    if (f.t === 'month' && v) v = v + '-01';
    out[f.k] = v;
  }
  return out;
}

async function editRecord(cfg, rec = {}, presets = {}) {
  const isNew = !rec.id;
  const vals = { ...rec, ...presets };
  const form = document.createElement('form');
  form.className = 'fgrid'; form.noValidate = true;
  form.innerHTML = (await Promise.all(cfg.fields.map(f => fieldHTML(f, vals[f.k])))).join('') + '<p class="form-err full" hidden></p>';
  const foot = document.createElement('div');
  foot.style.cssText = 'display:contents';
  foot.innerHTML = `${!isNew && (!cfg.noDelete || !cfg.noDelete()) ? '<button class="btn danger" type="button" data-del>Delete</button>' : ''}<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn primary" type="button" data-save>${isNew ? 'Add ' + cfg.one : 'Save changes'}</button></div>`;
  const m = modal({ title: cfg.title_ ? cfg.title_(isNew, vals) : (isNew ? 'Add ' : 'Edit ') + cfg.one, body: form, foot });
  await wireLinkedSelects(form);
  if (cfg.onForm) cfg.onForm(form, rec, m);
  const errEl = form.querySelector('.form-err');
  const save = async () => {
    const data = readForm(form, cfg.fields);
    const missing = cfg.fields.find(f => f.req && !String(data[f.k] ?? '').trim());
    if (missing) { errEl.hidden = false; errEl.textContent = `Add ${missing.l.toLowerCase()} before saving.`; form.elements[missing.k].focus(); return; }
    const btn = $('[data-save]', m.el); btn.disabled = true;
    try {
      const saved = await A(`/${cfg.ep}${isNew ? '' : '/' + rec.id}`, { method: isNew ? 'POST' : 'PUT', body: cfg.prepSave ? cfg.prepSave(data) : data });
      m.close(); bust(); toast(cfg.savedMsg ? cfg.savedMsg(saved, isNew) : isNew ? `${cap(cfg.one)} added` : 'Changes saved'); route();
      if (cfg.ep === 'leads') refreshLeadBadge();
    } catch (e) { errEl.hidden = false; errEl.textContent = e.message; btn.disabled = false; }
  };
  form.addEventListener('submit', (e) => { e.preventDefault(); save(); });
  $('[data-save]', m.el).addEventListener('click', save);
  $('[data-cancel]', m.el).addEventListener('click', m.close);
  const del = $('[data-del]', m.el);
  if (del) del.addEventListener('click', async () => {
    if (!confirm(`Delete this ${cfg.one}? This can’t be undone.`)) return;
    try { await A(`/${cfg.ep}/${rec.id}`, { method: 'DELETE' }); m.close(); bust(); toast(`${cap(cfg.one)} deleted`); route(); }
    catch (e) { errEl.hidden = false; errEl.textContent = e.message; }
  });
  return m;
}
const cap = (s) => s[0].toUpperCase() + s.slice(1);

/* ================= list configs ================= */
const METHODS = ['EFT','Cash','Card','PayFast','Yoco','Other'];
const EXP_CATS = ['Software & subscriptions','Hosting & domains','Printing & suppliers','Advertising (own)','Equipment','Transport','Salaries & contractors','Rent & office','Bank fees','Other'];
const PERIODS = [['all','All time'],['this','This month'],['last','Last month'],['year','This year'],['ytd12','Last 12 months']];
function inPeriod(iso, p) {
  if (p === 'all' || !iso) return true;
  const d = String(iso).slice(0,10), now = new Date();
  const ym = (y, m) => `${y}-${String(m + 1).padStart(2,'0')}`;
  const thisM = ym(now.getFullYear(), now.getMonth());
  const lastD = new Date(now.getFullYear(), now.getMonth() - 1, 1), lastM = ym(lastD.getFullYear(), lastD.getMonth());
  if (p === 'this') return d.startsWith(thisM);
  if (p === 'last') return d.startsWith(lastM);
  if (p === 'year') return d.startsWith(String(now.getFullYear()));
  if (p === 'ytd12') { const s = new Date(now.getFullYear(), now.getMonth() - 11, 1); return d >= ym(s.getFullYear(), s.getMonth()) + '-01'; }
  return true;
}

const TX_TYPES = [['payment','Money in'],['expense','Money out'],['charge','Amount owed (bill)'],['credit','Credit / write-off']];
const TX_PILL = { payment: ['good','In'], expense: ['mute','Out'], charge: ['warn','Bill'], credit: ['info','Credit'] };
const txPill = (t) => `<span class="pill ${TX_PILL[t][0]}">${TX_PILL[t][1]}</span>`;
const showField = (form, k, on) => { const el = form.elements[k]; if (el) el.closest('.f').hidden = !on; };

const LEAD_STATUSES = ['new','contacted','follow_up','quoted','won','lost'];
const LEAD_LABEL = { new: 'New', contacted: 'Contacted', follow_up: 'Follow up', quoted: 'Quoted', won: 'Won', lost: 'Lost' };
const HOW_OPTS = [['call','Phone call'],['whatsapp','WhatsApp'],['email','Email'],['sms','SMS'],['meeting','Meeting'],['walk_in','Walk-in'],['other','Other']];
const HOW_LABEL = { call: 'Call', whatsapp: 'WhatsApp', email: 'Email', sms: 'SMS', meeting: 'Meeting', walk_in: 'Walk-in', other: 'Other', created: 'Added' };
const CFG = {
  clients: {
    title: 'Clients', one: 'client', ep: 'clients', sub: 'Everyone you work with. Retainers can be switched between active and cancelled right here.',
    search: ['name','contact_person','email','phone','industry','notes'],
    prep: (rows) => rows.forEach(r => { r.state = r.billing === 'retainer' ? (r.retainer_active ? 'active' : 'cancelled') : 'once_off'; }),
    selects: [{ k: 'state', all: 'All clients', opts: [['active','Active retainers'],['cancelled','Cancelled retainers'],['once_off','Once-off clients']] }],
    cols: [
      { l: 'Client', r: c => `<strong>${esc(c.name)}</strong>${c.notes ? `<div class="muted" style="font-size:13px">${esc(c.notes.split('\n')[0]).slice(0, 60)}</div>` : ''}` },
      { l: 'Type', r: c => c.billing === 'retainer' ? 'Retainer' : '<span class="muted">Once-off</span>' },
      { l: 'Retainer', r: c => c.billing === 'retainer' ? `<button class="tog ${c.retainer_active ? 'on' : 'off'}" data-toggle="${c.id}" title="Click to change">${c.retainer_active ? 'Active' : 'Cancelled'}</button>` : '<span class="muted">–</span>' },
      { l: 'Unpaid months', cls: 'num', r: c => c.months_unpaid ? `<span class="neg">${c.months_unpaid}</span>` : '<span class="muted">–</span>' },
      { l: 'Balance owing', cls: 'money', sum: 'balance', r: c => `<span class="${num(c.balance) > 0 ? 'neg' : ''}">${money(c.balance, true)}</span>` },
    ],
    fields: [
      { k: 'name', l: 'Client name', req: true, full: true },
      { k: 'billing', l: 'Type', t: 'select', opts: [['retainer','Retainer (pays monthly)'],['once_off','Once-off']], def: 'once_off' },
      { k: 'retainer_active', l: 'Retainer is active', t: 'checkbox', def: true },
      { k: 'contact_person', l: 'Contact person' }, { k: 'phone', l: 'Phone', t: 'tel' },
      { k: 'email', l: 'Email', t: 'email' }, { k: 'industry', l: 'Industry' },
      { k: 'notes', l: 'Notes', t: 'textarea' },
    ],
    onForm(form) {
      const sync = () => { const r = form.elements.billing.value === 'retainer'; ['retainer_active'].forEach(k => showField(form, k, r)); };
      form.elements.billing.addEventListener('change', sync); sync();
    },
    afterRender(card) {
      card.querySelectorAll('[data-toggle]').forEach(b => b.addEventListener('click', (e) => { e.stopPropagation(); toggleRetainer(b.dataset.toggle); }));
    },
    open: (c) => { location.hash = 'client/' + c.id; },
  },
  transactions: {
    title: 'Transactions', one: 'transaction', ep: 'transactions', sub: 'Your bank book: money in, money out and the running total. Click any row to edit or delete it.',
    search: ['client_name','description','reference','method','months','billed_for'], dateKey: 'tx_date', years: true, defPeriod: 'year', tableCls: 'bank',
    prep: (rows) => rows.forEach(r => { r.book = ['payment', 'expense'].includes(r.type) ? 'bank' : 'bills'; }),
    selects: [{ k: 'view', all: 'Everything', def: 'bank', opts: [['bank','Money in & out'],['payment','Money in only'],['expense','Money out only'],['bills','Bills & adjustments']],
      match: (r, v) => v === 'bank' || v === 'bills' ? r.book === v : r.type === v }],
    addPreset: (v) => ({ type: v === 'expense' ? 'expense' : v === 'bills' ? 'charge' : 'payment' }),
    cols: [
      { l: 'Date', tcls: 'd-only', r: t => `<span style="white-space:nowrap">${dt(t.tx_date)}</span>` },
      { l: 'Details', r: t => {
        const main = t.client_name ? `<strong>${esc(t.client_name)}</strong>${t.description ? ' · ' + esc(t.description) : ''}` : esc(t.description || '–');
        const extra = [t.book === 'bills' ? `${txPill(t.type)} ${money(t.amount)}` : '', t.months ? 'Paid: ' + esc(t.months) : '', t.billed_for ? 'Bill for ' + esc(t.billed_for) : '',
          t.method && t.type === 'payment' ? esc(t.method) + (t.reference ? ' · ' + esc(t.reference) : '') : ''].filter(Boolean);
        const mob = `<div class="m-only muted" style="font-size:13px">${dt(t.tx_date)}${t.type === 'payment' ? ` · <span class="tx-in">+${money(t.amount)}</span>` : t.type === 'expense' ? ` · <span class="tx-out">−${money(t.amount)}</span>` : ''}</div>`;
        return main + mob + (extra.length ? `<div class="muted" style="font-size:13px">${extra.join(' · ')}</div>` : '');
      } },
      { l: 'In', cls: 'money', tcls: 'd-only', r: t => t.type === 'payment' ? `<span class="tx-in">${money(t.amount)}</span>` : '' },
      { l: 'Out', cls: 'money', tcls: 'd-only', r: t => t.type === 'expense' ? `<span class="tx-out">${money(t.amount)}</span>` : '' },
      { l: 'Total', cls: 'money', r: t => t.running == null ? '<span class="muted">–</span>' : `<strong class="${num(t.running) < 0 ? 'neg' : ''}">${money(t.running)}</strong>` },
    ],
    footer(list) {
      const S = (ty) => list.filter(t => t.type === ty).reduce((a, t) => a + num(t.amount), 0);
      const inn = S('payment'), out = S('expense'), bills = S('charge'), cr = S('credit');
      return `<tr class="static"><td class="d-only"></td><td style="font-weight:600">Total for this view${bills || cr ? `<div class="muted" style="font-size:13px;font-weight:400">Bills ${money(bills)} · Credits ${money(cr)}</div>` : ''}</td>
        <td class="money tx-in d-only">${money(inn)}</td><td class="money tx-out d-only">${money(out)}</td>
        <td class="money"><span class="muted" style="font-size:12px;font-weight:400">Net</span> <strong class="${inn - out < 0 ? 'neg' : ''}">${money(inn - out)}</strong></td></tr>`;
    },
    fields: [
      { k: 'type', l: 'What happened', t: 'select', opts: TX_TYPES, def: 'payment', full: true },
      { k: 'client_id', l: 'Client', t: 'client', full: true },
      { k: 'amount', l: 'Amount (R)', t: 'money', req: true }, { k: 'tx_date', l: 'Date', t: 'date', def: todayISO(), req: true },
      { k: 'method', l: 'Paid by', t: 'select', opts: ['EFT','Cash','Card','PayFast','Yoco','Other'].map(m => [m, m]), def: 'EFT' }, { k: 'reference', l: 'Reference' },
      { k: 'description', l: 'Details', full: true, hint: 'For example: Shopify, Meta ads, Kwik Print, Logo design' },
      { k: 'allocate', l: 'Tick off their unpaid retainer months with this payment (oldest first)', t: 'checkbox', def: true, full: true },
    ],
    title_: (isNew, v) => isNew ? ({ payment: 'Money in', expense: 'Money out', charge: 'Add amount owed', credit: 'Add credit or write-off' }[v.type] || 'Add transaction') : 'Edit transaction',
    onForm(form) {
      const lab = form.querySelector('label[for=f_client_id]');
      const sync = () => {
        const t = form.elements.type.value;
        showField(form, 'client_id', t !== 'expense');
        lab.innerHTML = t === 'payment' ? 'Client <span style="font-weight:400;color:var(--muted)">(leave empty if it\'s not a client paying)</span>' : 'Client';
        showField(form, 'method', t === 'payment'); showField(form, 'reference', t === 'payment' || t === 'expense');
        showField(form, 'allocate', t === 'payment' && !!form.elements.client_id.value);
      };
      form.elements.type.addEventListener('change', sync); form.elements.client_id.addEventListener('change', sync); sync();
    },
    prepSave: (d) => ({ ...d, method: d.type === 'payment' ? d.method : null, client_id: d.type === 'expense' ? null : d.client_id }),
    savedMsg: (r, isNew) => r.ticked && r.ticked.length ? `Payment saved. Marked ${r.ticked.join(', ')} as received` : isNew ? 'Transaction saved' : 'Changes saved',
  },
  contracts: {
    title: 'Contracts', one: 'contract', ep: 'contracts', sub: 'Fill in the client details, download the agreement as a PDF and send it. Tick Signed once they sign.',
    search: ['client_name','business_name','rep_name','title','id_number','notes'], statusKey: 'status', statuses: ['draft','active','completed','cancelled'],
    cols: [
      { l: 'Client', r: k => `<strong>${esc(k.business_name || k.client_name)}</strong><div class="muted" style="font-size:13px">${esc(contractNo(k))}${k.rep_name ? ' · ' + esc(k.rep_name) : ''}</div>` },
      { l: 'Term', tcls: 'd-only', r: k => `${dt(k.start_date)} to ${dt(k.end_date)}${k.duration ? `<div class="muted" style="font-size:13px">${esc(k.duration)}</div>` : ''}` },
      { l: 'Ends', tcls: 'd-only', r: k => { const soon = k.signed && k.end_date && k.end_date <= addDays(todayISO(), 45); return `<span class="${soon ? 'neg' : ''}">${dt(k.end_date)}</span>${soon ? '<div class="neg" style="font-size:12px">Renewal due</div>' : ''}`; } },
      { l: 'Amount', cls: 'money', tcls: 'd-only', r: k => { const t = svcTotals(parseServices(k.services)); return `${t.monthly ? money(t.monthly) + '<span class="muted"> /mo</span>' : ''}${t.once ? `<div class="${t.monthly ? 'muted' : ''}" style="font-size:${t.monthly ? 12 : 14}px">${money(t.once)} once-off</div>` : ''}${!t.monthly && !t.once ? '<span class="muted">–</span>' : ''}`; } },
      { l: 'Signed', r: k => `<button class="tog ${k.signed ? 'on' : 'off'}" type="button" data-sign="${k.id}" title="Click to change">${k.signed ? 'Signed' : 'Not signed'}</button>${k.signed && k.signed_at ? `<div class="muted" style="font-size:12px;margin-top:3px">${dt(k.signed_at)}</div>` : ''}` },
      { l: '', r: k => `<button class="btn sm" type="button" data-pdf="${k.id}">PDF</button>` },
    ],
    tableCls: 'bank',
    add: () => contractForm({}),
    open: (k) => contractForm(k),
    afterRender(card, list) {
      card.querySelectorAll('[data-pdf]').forEach(b => b.onclick = (e) => { e.stopPropagation(); openContractDoc(list.find(k => String(k.id) === b.dataset.pdf)); });
      card.querySelectorAll('[data-sign]').forEach(b => b.onclick = async (e) => {
        e.stopPropagation();
        const k = list.find(x => String(x.id) === b.dataset.sign), on = !k.signed;
        if (!on && !confirm('Mark this contract as not signed?')) return;
        try { await A('/contracts/' + k.id, { method: 'PUT', body: { signed: on, signed_at: on ? todayISO() : null, status: on ? 'active' : 'draft' } }); toast(on ? 'Marked as signed' : 'Marked as not signed'); route(); }
        catch (x) { toast(x.message, true); }
      });
    },
  },
  leads: {
    title: 'Leads', one: 'lead', ep: 'leads', sub: 'Every lead, who contacted them and when. Open one to log a call or WhatsApp with proof.',
    search: ['name','business','email','phone','services','message','created_by','last_by'], statusKey: 'status', statuses: LEAD_STATUSES, dateKey: 'created_at', tableCls: 'bank',
    cols: [
      { l: 'Added', tcls: 'd-only', r: l => `${dt(l.created_at)}<div class="muted" style="font-size:12px">${l.created_by ? 'by ' + esc(l.created_by) : 'Website'}</div>` },
      { l: 'Name', r: l => `<strong>${esc(l.name)}</strong>${l.business ? `<div class="muted" style="font-size:13px">${esc(l.business)}</div>` : ''}<div class="m-only muted" style="font-size:12px">${esc(l.phone || l.email || '')}${l.last_at ? ` · last ${dtt(l.last_at)}` : ' · not contacted'}</div>` },
      { l: 'Contact', tcls: 'd-only', r: l => [l.phone, l.email].filter(Boolean).map(esc).join('<br>') },
      { l: 'Interested in', tcls: 'd-only', r: l => esc(l.services || '') + (l.details ? ' <span class="pill info">Quote request</span>' : '') },
      { l: 'Last contact', tcls: 'd-only', r: l => l.last_at ? `${dtt(l.last_at)}<div class="muted" style="font-size:12px">${esc(HOW_LABEL[l.last_how] || 'Added')} · ${esc(l.last_by)}${l.touches > 1 ? ` · ${l.touches}×` : ''}</div>` : '<span class="muted">Not contacted</span>' },
      { l: 'Status', r: l => pill(l.status) },
    ],
    fields: [
      { k: 'name', l: 'Name', req: true }, { k: 'business', l: 'Business' },
      { k: 'phone', l: 'Phone', t: 'tel' }, { k: 'email', l: 'Email', t: 'email' },
      { k: 'services', l: 'Interested in', full: true },
      { k: 'status', l: 'Status', t: 'select', opts: LEAD_STATUSES.map(x => [x, LEAD_LABEL[x]]), def: 'new', full: true },
      { k: 'message', l: 'Notes', t: 'textarea' },
    ],
    title_: (isNew) => isNew ? 'Add lead' : 'Edit lead details',
    noDelete: () => !isOwner(),
    add: () => newLeadModal(),
    head: (el) => leadsHead(el),
    open: (l) => leadView(l.id),
  },
};

/* ================= generic list view ================= */
async function listView(cfg) {
  const main = $('#main');
  main.innerHTML = `<div class="page-head"><div><h1>${cfg.title}</h1><p class="sub">${cfg.sub}</p></div><div class="actions"><button class="btn primary" data-add>Add ${cfg.one}</button></div></div>
    <div class="toolbar">
      <input type="search" placeholder="Search ${cfg.title.toLowerCase()}" aria-label="Search">
      ${cfg.statusKey ? `<select data-status aria-label="Filter by status"><option value="">All statuses</option>${cfg.statuses.map(s => `<option value="${s}">${cap(s).replace(/_/g, ' ')}</option>`).join('')}</select>` : ''}
      ${cfg.filterKey ? `<select data-filter aria-label="Filter"><option value="">All categories</option>${cfg.filters.map(s => `<option>${esc(s)}</option>`).join('')}</select>` : ''}
      ${(cfg.selects || []).map((f, i) => `<select data-sel="${i}" aria-label="Filter"><option value="">${f.all}</option>${f.opts.map(([v, l]) => `<option value="${v}">${esc(l)}</option>`).join('')}</select>`).join('')}
      ${cfg.dateKey ? `<select data-period aria-label="Period"></select>` : ''}
      <span class="count"></span>
    </div>
    <div class="card table-wrap"><p class="empty">Loading…</p></div>`;
  $('[data-add]', main).addEventListener('click', () => cfg.add ? cfg.add() : editRecord(cfg, {}, cfg.addPreset ? cfg.addPreset($('[data-sel="0"]', main)?.value || '') : {}));
  if (cfg.head) { const hd = document.createElement('div'); $('.toolbar', main).before(hd); cfg.head(hd); }
  let rows;
  try { rows = await A('/' + cfg.ep); } catch (e) { $('.card.table-wrap', main).innerHTML = `<p class="empty">${esc(e.message)}</p>`; return; }
  if (cfg.ep === 'clients') cache.clients = rows;
  if (cfg.prep) cfg.prep(rows);
  const tb = $('.toolbar', main);
  const per = $('[data-period]', tb);
  if (per) {
    const yrs = cfg.years ? [...new Set(rows.map(r => String(r[cfg.dateKey] || '').slice(0, 4)).filter(Boolean))].sort().reverse() : [];
    per.innerHTML = PERIODS.map(([v, l]) => `<option value="${v}">${l}</option>`).join('') + yrs.map(y => `<option value="y${y}">${y}</option>`).join('');
    if (cfg.defPeriod) per.value = cfg.defPeriod;
  }
  (cfg.selects || []).forEach((f, i) => { if (f.def) $(`[data-sel="${i}"]`, tb).value = f.def; });
  try { const pre = JSON.parse(sessionStorage.getItem('preset_' + cfg.ep) || 'null'); if (pre) { sessionStorage.removeItem('preset_' + cfg.ep); Object.entries(pre).forEach(([k, v]) => { const i = (cfg.selects || []).findIndex(f => f.k === k || (f.k === 'view' && k === 'type')); if (i >= 0) $(`[data-sel="${i}"]`, tb).value = v; }); } } catch {}
  const draw = () => {
    const qv = $('input[type=search]', tb).value.trim().toLowerCase();
    const st = $('[data-status]', tb)?.value, fl = $('[data-filter]', tb)?.value, pr = $('[data-period]', tb)?.value || 'all';
    const sels = (cfg.selects || []).map((f, i) => [f.k, $(`[data-sel="${i}"]`, tb).value]);
    const list = rows.filter(r => (!qv || cfg.search.some(k => String(r[k] ?? '').toLowerCase().includes(qv)))
      && (!st || r[cfg.statusKey] === st) && (!fl || r[cfg.filterKey] === fl) && sels.every(([k, v], i) => !v || (cfg.selects[i].match ? cfg.selects[i].match(r, v) : r[k] === v))
      && (!cfg.dateKey || (/^y\d{4}$/.test(pr) ? String(r[cfg.dateKey]).startsWith(pr.slice(1)) : inPeriod(r[cfg.dateKey], pr))));
    $('.count', tb).textContent = `${list.length} of ${rows.length}`;
    const card = $('.card.table-wrap', main);
    if (!rows.length) { card.innerHTML = `<div class="empty">No ${cfg.title.toLowerCase()} yet.<br><button class="btn primary" data-add2>Add your first ${cfg.one}</button></div>`; $('[data-add2]', card).onclick = () => cfg.add ? cfg.add() : editRecord(cfg); return; }
    if (!list.length) { card.innerHTML = `<p class="empty">Nothing matches these filters. Clear the search or pick another period.</p>`; return; }
    const sums = cfg.cols.map(c => c.sum ? list.reduce((a, r) => a + num(r[c.sum]), 0) : null);
    const hasSum = sums.some(s => s !== null);
    card.innerHTML = `<table class="t ${cfg.tableCls || ''}"><thead><tr>${cfg.cols.map(c => `<th class="${c.cls || ''} ${c.tcls || ''}">${c.l}</th>`).join('')}</tr></thead>
      <tbody>${list.map(r => `<tr data-id="${r.id}" tabindex="0">${cfg.cols.map(c => `<td class="${c.cls || ''} ${c.tcls || ''}">${c.r(r)}</td>`).join('')}</tr>`).join('')}</tbody>
      ${cfg.footer ? `<tfoot>${cfg.footer(list)}</tfoot>` : hasSum ? `<tfoot><tr class="static">${cfg.cols.map((c, i) => `<td class="${c.cls || ''}">${i === 0 ? 'Total' : sums[i] !== null ? money(sums[i]) : ''}</td>`).join('')}</tr></tfoot>` : ''}</table>`;
    card.querySelectorAll('tbody tr').forEach(tr => {
      const rec = list.find(r => String(r.id) === tr.dataset.id);
      const go = () => cfg.open ? cfg.open(rec) : editRecord(cfg, rec);
      tr.addEventListener('click', go);
      tr.addEventListener('keydown', e => { if (e.key === 'Enter') go(); });
    });
    if (cfg.afterRender) cfg.afterRender(card, list);
  };
  tb.addEventListener('input', draw); tb.addEventListener('change', draw);
  draw();
}

/* ================= leads: contact log with proof ================= */
const TZ = 'Africa/Johannesburg';
const dtt = (iso) => { if (!iso) return '–'; const d = new Date(iso); return d.toLocaleDateString('en-ZA', { day: 'numeric', month: 'short', timeZone: TZ }) + ', ' + d.toLocaleTimeString('en-ZA', { hour: '2-digit', minute: '2-digit', hour12: false, timeZone: TZ }); };
const hm = (iso) => new Date(iso).toLocaleTimeString('en-ZA', { hour: '2-digit', minute: '2-digit', hour12: false, timeZone: TZ });
const todaySA = () => new Date().toLocaleDateString('en-CA', { timeZone: TZ });
const proofUrl = (activityId) => `/api/admin/proofs/${activityId}?t=${encodeURIComponent(token)}`;

// Shrink photos/screenshots before upload so they're quick to send and cheap to store.
function readProof(file) {
  return new Promise((resolve, reject) => {
    if (!file) return resolve(null);
    if (!/^image\//.test(file.type)) return reject(new Error('Upload a photo or screenshot (JPG or PNG).'));
    const url = URL.createObjectURL(file), img = new Image();
    img.onload = () => {
      const max = 1400, k = Math.min(1, max / Math.max(img.width, img.height));
      const c = document.createElement('canvas'); c.width = Math.round(img.width * k); c.height = Math.round(img.height * k);
      c.getContext('2d').drawImage(img, 0, 0, c.width, c.height); URL.revokeObjectURL(url);
      resolve(c.toDataURL('image/jpeg', 0.72));
    };
    img.onerror = () => { URL.revokeObjectURL(url); reject(new Error("That picture couldn't be opened. Try a screenshot.")); };
    img.src = url;
  });
}
function proofField(required) {
  return `<div class="f full"><label>Proof${required ? '' : ' <span style="font-weight:400;color:var(--muted)">(optional for you)</span>'}</label>
    <label class="proof-drop" data-drop><input type="file" accept="image/*" data-proof><span data-ph>📎 Tap to add a screenshot of the call log, WhatsApp chat or email</span></label></div>`;
}
function wireProof(form) {
  const inp = $('[data-proof]', form), drop = $('[data-drop]', form); let data = null;
  inp.addEventListener('change', async () => {
    try { data = await readProof(inp.files[0]); const er = $('.form-err', form); if (er && data) er.hidden = true; drop.querySelector('[data-ph]').innerHTML = data ? `<img src="${data}" alt="Proof preview">Tap to change` : '📎 Tap to add a screenshot'; }
    catch (e) { data = null; toast(e.message, true); }
  });
  return () => data;
}

async function leadsHead(el) {
  let rows;
  try { rows = await A('/lead-stats'); } catch { return; }
  const today = todaySA();
  const people = [...new Set(rows.map(r => r.user_name))];
  const t = rows.filter(r => r.day === today);
  const days = [...new Set(rows.map(r => r.day))].sort().reverse().slice(0, 7);
  const cell = (d, p) => { const r = rows.find(x => x.day === d && x.user_name === p); return r ? `${r.contacts}${r.new_leads ? ` <span class="muted">(${r.new_leads} new)</span>` : ''}` : '<span class="muted">–</span>'; };
  const fmtDay = (d) => d === today ? 'Today' : new Date(d + 'T12:00:00').toLocaleDateString('en-ZA', { weekday: 'short', day: 'numeric', month: 'short' });
  if (!isOwner()) {
    const me = t[0] || { contacts: 0, new_leads: 0 };
    const week = rows.filter(r => days.includes(r.day)).reduce((a, r) => a + r.contacts, 0);
    el.innerHTML = `<div class="lead-head">
      <div class="card"><div class="sm" style="margin:0 0 4px">Your contacts today</div><div class="big">${me.contacts}</div><div class="sm">${me.new_leads} new lead${me.new_leads === 1 ? '' : 's'}${me.first_at ? ` · ${hm(me.first_at)} to ${hm(me.last_at)}` : ''}</div></div>
      <div class="card"><div class="sm" style="margin:0 0 4px">Last 7 days</div><div class="big">${week}</div><div class="sm">contacts logged</div></div></div>`;
    return;
  }
  if (!people.length) { el.innerHTML = ''; return; }
  el.innerHTML = `<div class="lead-head">${people.map(p => { const r = t.find(x => x.user_name === p) || { contacts: 0, new_leads: 0 };
      return `<div class="card"><div class="sm" style="margin:0 0 4px">${esc(p)} · today</div><div class="big">${r.contacts} <span style="font-size:14px;font-weight:500;color:var(--muted)">contacts</span></div>
        <div class="sm">${r.new_leads} new lead${r.new_leads === 1 ? '' : 's'}${r.first_at ? ` · first ${hm(r.first_at)}, last ${hm(r.last_at)}` : ' · nothing yet'}</div></div>`; }).join('')}</div>
    <div class="card" style="padding:12px 16px;margin-bottom:16px;overflow-x:auto"><table class="days"><thead><tr><th>Contacts per day</th>${people.map(p => `<th>${esc(p)}</th>`).join('')}</tr></thead>
      <tbody>${days.map(d => `<tr><td>${fmtDay(d)}</td>${people.map(p => `<td>${cell(d, p)}</td>`).join('')}</tr>`).join('')}</tbody></table></div>`;
}

async function newLeadModal() {
  const need = !isOwner();
  const form = document.createElement('form'); form.className = 'fgrid'; form.noValidate = true;
  form.innerHTML = `
    <div class="f"><label for="nl_name">Name</label><input id="nl_name" name="name" required></div>
    <div class="f"><label for="nl_bus">Business <span style="font-weight:400;color:var(--muted)">(optional)</span></label><input id="nl_bus" name="business"></div>
    <div class="f"><label for="nl_ph">Phone</label><input id="nl_ph" name="phone" type="tel"></div>
    <div class="f"><label for="nl_em">Email <span style="font-weight:400;color:var(--muted)">(optional)</span></label><input id="nl_em" name="email" type="email"></div>
    <div class="f full"><label for="nl_sv">Interested in <span style="font-weight:400;color:var(--muted)">(optional)</span></label><input id="nl_sv" name="services" placeholder="For example: website, signage, social media"></div>
    <div class="f"><label for="nl_how">How did you contact them?</label><select id="nl_how" name="how">${need ? '' : '<option value="">Not contacted yet</option>'}${HOW_OPTS.map(([v, l]) => `<option value="${v}">${l}</option>`).join('')}</select></div>
    <div class="f"><label for="nl_st">Status</label><select id="nl_st" name="status">${LEAD_STATUSES.map(x => `<option value="${x}"${x === 'contacted' ? ' selected' : ''}>${LEAD_LABEL[x]}</option>`).join('')}</select></div>
    <div class="f full"><label for="nl_note">What happened? <span style="font-weight:400;color:var(--muted)">(optional)</span></label><textarea id="nl_note" name="note" placeholder="For example: Interested in a website, call back Friday"></textarea></div>
    ${proofField(need)}<p class="form-err full" hidden></p>`;
  const foot = document.createElement('div'); foot.style.cssText = 'display:contents';
  foot.innerHTML = `<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn primary" type="button" data-save>Add lead</button></div>`;
  const m = modal({ title: 'Add lead', body: form, foot });
  const getProof = wireProof(form), err = $('.form-err', form);
  $('[data-cancel]', m.el).onclick = m.close;
  const save = async () => {
    const f = form.elements, body = { name: f.name.value, business: f.business.value, phone: f.phone.value, email: f.email.value, services: f.services.value, how: f.how.value, status: f.status.value, note: f.note.value, proof: getProof() };
    if (!body.name.trim()) { err.hidden = false; err.textContent = "Add the lead's name."; return; }
    if (!body.phone.trim() && !body.email.trim()) { err.hidden = false; err.textContent = 'Add a phone number or email.'; return; }
    if (need && !body.proof) { err.hidden = false; err.textContent = 'Add proof that you contacted them before saving.'; return; }
    if (!body.how) body.status = body.status === 'contacted' ? 'new' : body.status;
    const btn = $('[data-save]', m.el); btn.disabled = true; btn.textContent = 'Saving…';
    try { await A('/leads', { method: 'POST', body }); m.close(); toast('Lead added'); refreshLeadBadge(); route(); }
    catch (e) { err.hidden = false; err.textContent = e.message; btn.disabled = false; btn.textContent = 'Add lead'; }
  };
  $('[data-save]', m.el).onclick = save;
  form.addEventListener('submit', (e) => { e.preventDefault(); save(); });
}

function logContactModal(lead, after) {
  const need = !isOwner();
  const form = document.createElement('form'); form.className = 'fgrid'; form.noValidate = true;
  form.innerHTML = `
    <div class="f"><label for="lc_how">How did you contact them?</label><select id="lc_how" name="how">${HOW_OPTS.map(([v, l]) => `<option value="${v}">${l}</option>`).join('')}</select></div>
    <div class="f"><label for="lc_st">Status now</label><select id="lc_st" name="status">${LEAD_STATUSES.map(x => `<option value="${x}"${x === (lead.status === 'new' ? 'contacted' : lead.status) ? ' selected' : ''}>${LEAD_LABEL[x]}</option>`).join('')}</select></div>
    <div class="f full"><label for="lc_note">What happened? <span style="font-weight:400;color:var(--muted)">(optional)</span></label><textarea id="lc_note" name="note" placeholder="For example: No answer, sent WhatsApp. Wants a quote for a website."></textarea></div>
    ${proofField(need)}<p class="form-err full" hidden></p>`;
  const foot = document.createElement('div'); foot.style.cssText = 'display:contents';
  foot.innerHTML = `<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn primary" type="button" data-save>Save contact</button></div>`;
  const m = modal({ title: 'Log contact · ' + lead.name, body: form, foot });
  const getProof = wireProof(form), err = $('.form-err', form);
  $('[data-cancel]', m.el).onclick = m.close;
  $('[data-save]', m.el).onclick = async () => {
    const f = form.elements, body = { how: f.how.value, status: f.status.value, note: f.note.value, proof: getProof() };
    if (need && !body.proof) { err.hidden = false; err.textContent = 'Add proof before saving: a screenshot of the call log, WhatsApp chat or email.'; return; }
    const btn = $('[data-save]', m.el); btn.disabled = true; btn.textContent = 'Saving…';
    try { await A(`/leads/${lead.id}/contact`, { method: 'POST', body }); m.close(); toast('Contact logged'); refreshLeadBadge(); after && after(); }
    catch (e) { err.hidden = false; err.textContent = e.message; btn.disabled = false; btn.textContent = 'Save contact'; }
  };
}

async function leadView(id) {
  const [all, acts] = await Promise.all([A('/leads'), A(`/leads/${id}/activity`)]);
  const lead = all.find(l => String(l.id) === String(id));
  if (!lead) return toast('That lead no longer exists.', true);
  const wa = waNum(lead.phone);
  const det = typeof lead.details === 'string' ? JSON.parse(lead.details || 'null') : lead.details;
  const body = document.createElement('div');
  const kindLine = (a) => a.kind === 'created' ? `Added the lead${a.how ? ' · ' + HOW_LABEL[a.how] : ''}` : a.kind === 'contact' ? HOW_LABEL[a.how] || 'Contact' : 'Edited';
  body.innerHTML = `
    <div class="actions" style="margin-bottom:14px;flex-wrap:wrap">
      <button class="btn primary sm" type="button" data-log>Log contact</button>
      ${lead.phone ? `<a class="btn sm" href="tel:${esc(lead.phone)}">Call</a>` : ''}
      ${wa ? `<a class="btn sm" target="_blank" rel="noopener" href="https://wa.me/${wa}?text=${encodeURIComponent(`Hi ${lead.name.split(' ')[0]}, this is ${ME && ME.role !== 'admin' ? ME.name.split(' ')[0] + ' from ' : ''}The House of Services. `)}">WhatsApp</a>` : ''}
      ${lead.email ? `<a class="btn sm" href="mailto:${esc(lead.email)}?subject=${encodeURIComponent('The House of Services')}">Email</a>` : ''}
      <button class="btn sm" type="button" data-edit>Edit details</button>
      ${isOwner() ? '<button class="btn sm lamp" type="button" data-convert>Make client</button>' : ''}
    </div>
    <div class="lead-info">
      <div><b>Status</b>${pill(lead.status)}</div>
      <div><b>Phone</b>${esc(lead.phone || '–')}</div>
      <div><b>Email</b>${esc(lead.email || '–')}</div>
      <div><b>Added</b>${dtt(lead.created_at)} · ${esc(lead.created_by || 'Website')}</div>
      ${lead.services ? `<div style="grid-column:1/-1"><b>Interested in</b>${esc(lead.services)}</div>` : ''}
      ${lead.message ? `<div style="grid-column:1/-1"><b>Notes</b><span style="white-space:pre-wrap">${esc(lead.message)}</span></div>` : ''}
      ${lead.budget || lead.timeline ? `<div style="grid-column:1/-1"><b>Budget / timing</b>${esc([lead.budget, lead.timeline, lead.contact_pref && 'prefers ' + lead.contact_pref].filter(Boolean).join(' · '))}</div>` : ''}
    </div>
    ${det ? `<div style="background:var(--bg);border-radius:10px;padding:12px 14px;font-size:14px;margin-bottom:14px"><b>Quote request Q-${String(lead.id).padStart(4, '0')}</b>${Object.entries(det).map(([svc, ans]) => `<div style="margin-top:8px"><b>${esc(svc)}</b>${Object.keys(ans || {}).length ? `<ul style="margin:4px 0 0 18px">${Object.entries(ans).map(([q, a]) => `<li><span class="muted">${esc(q.replace(/\?$/, ''))}:</span> ${esc(Array.isArray(a) ? a.join(', ') : a)}</li>`).join('')}</ul>` : ''}</div>`).join('')}</div>` : ''}
    <h3 style="font-size:15px;margin:6px 0 4px">History</h3>
    ${acts.length ? `<ul class="tl">${acts.map(a => `<li><div><div class="t1">${esc(kindLine(a))}${a.status_to ? ' → ' + pill(a.status_to) : ''}</div>
        <div class="t2">${dtt(a.created_at)} · ${esc(a.user_name)}</div>${a.note ? `<div class="note">${esc(a.note)}</div>` : ''}</div>
        <div>${a.has_proof ? `<a href="${proofUrl(a.id)}" target="_blank" rel="noopener" title="Open proof"><img src="${proofUrl(a.id)}" alt="Proof" loading="lazy"></a>` : a.kind === 'edited' ? '' : '<span class="muted" style="font-size:12px">No proof</span>'}</div></li>`).join('')}</ul>`
      : '<p class="muted" style="margin:6px 0">No contact logged yet.</p>'}`;
  const m = modal({ title: lead.name + (lead.business ? ' · ' + lead.business : ''), body, wide: true });
  const reopen = () => { m.close(); route(); leadView(id); };
  $('[data-log]', body).onclick = () => logContactModal(lead, reopen);
  $('[data-edit]', body).onclick = () => { m.close(); editRecord(CFG.leads, lead); };
  const cv = $('[data-convert]', body);
  if (cv) cv.onclick = async () => {
    try {
      const c = await A('/clients', { method: 'POST', body: { name: lead.business || lead.name, contact_person: lead.name, email: lead.email, phone: lead.phone, notes: [lead.services, lead.message].filter(Boolean).join('\n\n') } });
      await A('/leads/' + lead.id, { method: 'PUT', body: { status: 'won' } });
      m.close(); bust(); refreshLeadBadge(); toast('Client created from lead'); location.hash = 'client/' + c.id;
    } catch (e) { toast(e.message, true); }
  };
}

/* ================= contracts: agreement form + branded PDF ================= */
// Your price list. once = once-off price, monthly = per-month amount. Both can be changed on each contract.
const CONTRACT_SERVICES = [
  { name: 'Web Dev', desc: 'Service Based, Catalogue, Landing Page Website', turn: '24 hours', once: 5000, monthly: 350 },
  { name: 'Web Dev', desc: 'Ecommerce Website (Shopify, up to 100 products)', turn: '3-5 business days', once: 11500, monthly: 350 },
  { name: 'Web Dev', desc: 'Service Based, Booking Website with Calendar', turn: '3-5 business days', once: 7500, monthly: 500 },
  { name: 'Web Dev', desc: 'Service Based, Booking Website with Calendar & Payments', turn: '3-5 business days', once: 10000, monthly: 700 },
  { name: 'Web Dev', desc: 'Service Based, Full Service Site with Admin Panel', turn: '3-5 business days', once: 15000, monthly: 1000 },
  { name: 'Web Dev', desc: 'Admin Panel Stand Alone', turn: '3-5 business days', once: 5000, monthly: 500 },
  { name: 'Social Media', desc: 'Bronze Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 1500 },
  { name: 'Social Media', desc: 'Silver Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 2500 },
  { name: 'Social Media', desc: 'Business Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 3500 },
  { name: 'Social Media', desc: 'Gold Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 8000 },
  { name: 'Social Media', desc: 'Diamond Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 10000 },
  { name: 'Social Media', desc: 'Platinum Social Media Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 12000 },
  { name: 'AI Bot', desc: 'Website FAQ Bot', turn: '2-3 business days', once: 5000, monthly: 600 },
  { name: 'AI Bot', desc: 'WhatsApp Bot', turn: '3-5 business days', once: 6000, monthly: 2000 },
  { name: 'Software', desc: 'Loyalty Program', turn: '2-3 business days', once: 5000, monthly: 350 },
  { name: 'Video Editing', desc: 'Studio Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 1000 },
  { name: 'Video Editing', desc: 'Creative Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 2000 },
  { name: 'Video Editing', desc: 'Signature Package', turn: 'Starts as soon as payment is received', once: 0, monthly: 3000 },
  { name: 'Video Editing', desc: "Director's Cut Package", turn: 'Starts as soon as payment is received', once: 0, monthly: 4000 },
];
// Saved services: a JSON list of { name, desc, turn, once, monthly }. Older contracts saved plain names, one per line.
const parseServices = (raw) => {
  if (!raw) return [];
  try { const j = JSON.parse(raw); if (Array.isArray(j)) return j; } catch {}
  return String(raw).split('\n').filter(Boolean).map(n => ({ name: 'Other', desc: n, turn: '', once: 0, monthly: 0 }));
};
const svcTotals = (list) => list.reduce((t, x) => ({ once: t.once + num(x.once), monthly: t.monthly + num(x.monthly) }), { once: 0, monthly: 0 });
const DURATIONS = [['1', '1 month'], ['3', '3 months'], ['6', '6 months'], ['12', '1 year'], ['18', '18 months'], ['24', '2 years'], ['36', '3 years'], ['', 'Choose dates myself']];
const contractNo = (k) => k.id ? `THOS-${String(k.start_date || k.created_at || todayISO()).slice(0, 4)}-${String(k.id).padStart(4, '0')}` : 'New contract';
const addMonths = (iso, n) => { const d = new Date(iso + 'T12:00:00Z'); d.setUTCMonth(d.getUTCMonth() + n); d.setUTCDate(d.getUTCDate() - 1); return d.toISOString().slice(0, 10); };
const BRAND_DEFAULTS = { business_name: 'The House Of Services', reg_no: '2024/697462/07', address: '10A 5th Street, Melville, Johannesburg', email: 'info@thehouseofservices.co.za', signatory: 'Qadeer Ahmed', signatory_position: 'Service Provider' };
const brand = (s) => Object.fromEntries(Object.entries(BRAND_DEFAULTS).map(([k, v]) => [k, (s && String(s[k] || '').trim()) || v]));

async function contractForm(k) {
  const isNew = !k.id;
  const cs = await clients();
  const client = cs.find(c => String(c.id) === String(k.client_id));
  const v = { business_name: client ? client.name : '', rep_name: client ? client.contact_person || '' : '', rep_position: 'Owner', email: client ? client.email || '' : '', phone: client ? client.phone || '' : '',
    address: client ? client.address || '' : '', place: 'Johannesburg', start_date: todayISO(), kind: 'retainer', ...k };
  const saved = parseServices(v.services);
  const isCat = (x) => CONTRACT_SERVICES.some(c => c.name === x.name && c.desc === x.desc);
  const savedFor = (c) => saved.find(x => x.name === c.name && x.desc === c.desc);
  const others = saved.filter(x => !isCat(x));
  const durKey = (DURATIONS.find(d => d[1] === v.duration) || [isNew ? '12' : ''])[0];
  const form = document.createElement('form'); form.className = 'fgrid'; form.noValidate = true;
  const fld = (id, label, val, opt, type = 'text', ph = '') => `<div class="f"><label for="${id}">${label}${opt ? ' <span style="font-weight:400;color:var(--muted)">(optional)</span>' : ''}</label><input id="${id}" type="${type}" value="${esc(val || '')}" placeholder="${ph}"></div>`;
  form.innerHTML = `
    <div class="f full"><h3 class="k-sec">1 · Client</h3></div>
    <div class="f full"><label for="k_client">Client</label><select id="k_client"><option value="">Choose a client…</option>${cs.map(c => `<option value="${c.id}"${String(c.id) === String(v.client_id) ? ' selected' : ''}>${esc(c.name)}</option>`).join('')}</select><span class="hint">Not in your list yet? Add them under Clients first.</span></div>
    ${fld('k_bus', 'Business name (as it should appear on the contract)', v.business_name)}
    ${fld('k_idn', 'ID or company registration number', v.id_number, false, 'text', 'For example: 8501015800087 or 2019/123456/07')}
    ${fld('k_rep', 'Name of person signing', v.rep_name)}
    ${fld('k_pos', 'Their position', v.rep_position, false, 'text', 'Owner, Director…')}
    <div class="f full"><label for="k_addr">Business address</label><input id="k_addr" value="${esc(v.address || '')}" placeholder="Street, suburb, city"></div>
    ${fld('k_em', 'Email', v.email, true, 'email')}
    ${fld('k_ph', 'Phone', v.phone, true, 'tel')}
    <div class="f full"><h3 class="k-sec">2 · Term</h3></div>
    <div class="f"><label for="k_dur">Duration</label><select id="k_dur">${DURATIONS.map(([m, l]) => `<option value="${m}"${m === durKey ? ' selected' : ''}>${l}</option>`).join('')}</select></div>
    <div class="f"><label for="k_kind">Type</label><select id="k_kind"><option value="retainer"${v.kind === 'retainer' ? ' selected' : ''}>Retainer (monthly)</option><option value="project"${v.kind === 'project' ? ' selected' : ''}>Once-off project</option></select></div>
    ${fld('k_from', 'From', v.start_date, false, 'date')}
    ${fld('k_to', 'To', v.end_date || (durKey ? addMonths(v.start_date, +durKey) : ''), false, 'date')}
    <div class="f full"><h3 class="k-sec">3 · Services</h3></div>
    <div class="f full"><p class="muted" style="margin:0 0 8px;font-size:13px">Tick every service they're taking. Prices fill in from your price list. Change any amount, for example to give a discount.</p>
      <div class="svc-list">
        <div class="svc-h"><span>Service</span><span>Once-off (R)</span><span>Monthly (R)</span></div>
        ${CONTRACT_SERVICES.map((c, i) => { const sv = savedFor(c); return `<div class="svc-row${sv ? ' on' : ''}" data-cat="${i}">
          <label class="svc-n"><input type="checkbox"${sv ? ' checked' : ''}><span><b>${esc(c.desc)}</b><small>${esc(c.name)} · ${esc(c.turn)}</small></span></label>
          <input class="amt" data-once inputmode="decimal" value="${sv ? num(sv.once) : c.once}" aria-label="Once-off amount">
          <input class="amt" data-mon inputmode="decimal" value="${sv ? num(sv.monthly) : c.monthly}" aria-label="Monthly amount"></div>`; }).join('')}
        <div data-others></div>
        <button type="button" class="btn sm" data-addother style="margin-top:8px">+ Add other service</button>
        <div class="svc-tot"><span>Total</span><span data-tonce>R 0</span><span data-tmon>R 0 /mo</span></div>
      </div></div>
    <div class="f full"><h3 class="k-sec">4 · Signing</h3></div>
    ${fld('k_place', 'Place of signing', v.place)}
    <div class="f"><label class="check" style="margin-top:26px"><input type="checkbox" id="k_signed"${v.signed ? ' checked' : ''}> Client has signed</label></div>
    <div class="f full"><label for="k_notes">Internal notes <span style="font-weight:400;color:var(--muted)">(not on the contract)</span></label><textarea id="k_notes" rows="2">${esc(v.notes || '')}</textarea></div>
    <p class="form-err full" hidden></p>`;
  const foot = document.createElement('div'); foot.style.cssText = 'display:contents';
  foot.innerHTML = `${isNew ? '' : '<button class="btn danger" type="button" data-del>Delete</button>'}<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn" type="button" data-savepdf>Save &amp; download PDF</button><button class="btn primary" type="button" data-save>${isNew ? 'Save contract' : 'Save changes'}</button></div>`;
  const m = modal({ title: isNew ? 'New contract' : 'Contract ' + contractNo(k), body: form, foot, wide: true });
  const $f = (id) => $('#' + id, form), err = $('.form-err', form);
  const otherRow = (x = {}) => {
    const d = document.createElement('div'); d.className = 'svc-row on other';
    d.innerHTML = `<div class="svc-n"><input class="o-desc" placeholder="What are you billing for? e.g. Custom monthly graphic design" value="${esc(x.desc || '')}"><button type="button" class="o-x" title="Remove" aria-label="Remove">×</button></div>
      <input class="amt" data-once inputmode="decimal" value="${num(x.once) || ''}" placeholder="0" aria-label="Once-off amount">
      <input class="amt" data-mon inputmode="decimal" value="${num(x.monthly) || ''}" placeholder="0" aria-label="Monthly amount">`;
    $('.o-x', d).onclick = () => { d.remove(); totals(); };
    $('[data-others]', form).appendChild(d); return d;
  };
  const amt = (el) => Number(String(el.value).replace(/[^0-9.]/g, '')) || 0;
  const readServices = () => [
    ...[...form.querySelectorAll('.svc-row[data-cat]')].filter(r => $('input[type=checkbox]', r).checked).map(r => { const c = CONTRACT_SERVICES[r.dataset.cat]; return { name: c.name, desc: c.desc, turn: c.turn, once: amt($('[data-once]', r)), monthly: amt($('[data-mon]', r)) }; }),
    ...[...form.querySelectorAll('.svc-row.other')].map(r => ({ name: 'Other', desc: $('.o-desc', r).value.trim(), turn: '', once: amt($('[data-once]', r)), monthly: amt($('[data-mon]', r)) })).filter(x => x.desc),
  ];
  const totals = () => { const t = svcTotals(readServices()); $('[data-tonce]', form).textContent = money(t.once); $('[data-tmon]', form).textContent = money(t.monthly) + ' /mo'; };
  form.querySelectorAll('.svc-row[data-cat]').forEach(r => {
    const cb = $('input[type=checkbox]', r);
    cb.onchange = () => { r.classList.toggle('on', cb.checked); totals(); };
    r.querySelectorAll('.amt').forEach(i => i.addEventListener('focus', () => { if (!cb.checked) { cb.checked = true; r.classList.add('on'); totals(); } }));
  });
  others.forEach(otherRow);
  $('[data-addother]', form).onclick = () => { $('.o-desc', otherRow()).focus(); };
  form.addEventListener('input', (e) => { if (e.target.matches('.amt, .o-desc')) totals(); });
  totals();
  $f('k_client').onchange = () => {
    const c = cs.find(x => String(x.id) === $f('k_client').value); if (!c) return;
    $f('k_bus').value = c.name; if (c.contact_person) $f('k_rep').value = c.contact_person;
    if (c.email) $f('k_em').value = c.email; if (c.phone) $f('k_ph').value = c.phone; if (c.address) $f('k_addr').value = c.address;
  };
  const recalc = () => { const mth = $f('k_dur').value; if (mth && $f('k_from').value) $f('k_to').value = addMonths($f('k_from').value, +mth); };
  $f('k_dur').onchange = recalc; $f('k_from').onchange = recalc;
  $('[data-cancel]', m.el).onclick = m.close;
  const collect = () => {
    const services = readServices(), tot = svcTotals(services);
    const dur = $f('k_dur').value;
    const months = dur ? +dur : Math.max(1, Math.round((new Date($f('k_to').value) - new Date($f('k_from').value)) / (30.44 * 864e5)));
    const durLabel = dur ? DURATIONS.find(d => d[0] === dur)[1] : (months % 12 === 0 ? `${months / 12} year${months > 12 ? 's' : ''}` : `${months} months`);
    const signed = $f('k_signed').checked;
    return { client_id: $f('k_client').value, business_name: $f('k_bus').value.trim(), id_number: $f('k_idn').value.trim(), rep_name: $f('k_rep').value.trim(), rep_position: $f('k_pos').value.trim(),
      address: $f('k_addr').value.trim(), email: $f('k_em').value.trim(), phone: $f('k_ph').value.trim(), start_date: $f('k_from').value, end_date: $f('k_to').value, kind: $f('k_kind').value,
      duration: durLabel, services: services.length ? JSON.stringify(services) : '', place: $f('k_place').value.trim(), notes: $f('k_notes').value, signed, signed_at: signed ? (k.signed_at || todayISO()) : null,
      status: signed ? (k.status && k.status !== 'draft' ? k.status : 'active') : 'draft', title: 'Services Trade Agreement', value: tot.monthly || tot.once };
  };
  const save = async (thenPdf) => {
    const d = collect();
    const miss = [[!d.client_id, 'Choose the client.'], [!d.business_name, 'Add the business name.'], [!d.rep_name, 'Add the name of the person signing.'], [!d.start_date || !d.end_date, 'Add the from and to dates.'],
      [d.end_date && d.start_date && d.end_date <= d.start_date, 'The end date must be after the start date.'], [!d.services, 'Tick at least one service, or add an other service.']].find(x => x[0]);
    if (miss) { err.hidden = false; err.textContent = miss[1]; return; }
    const win = thenPdf ? window.open('', '_blank') : null;   // open now so the browser allows it
    try {
      const saved = await A('/contracts' + (isNew ? '' : '/' + k.id), { method: isNew ? 'POST' : 'PUT', body: d });
      m.close(); bust(); toast(isNew ? 'Contract saved' : 'Changes saved'); route();
      if (thenPdf) openContractDoc({ ...saved, client_name: d.business_name }, win);
    } catch (x) { if (win) win.close(); err.hidden = false; err.textContent = x.message; }
  };
  $('[data-save]', m.el).onclick = () => save(false);
  $('[data-savepdf]', m.el).onclick = () => save(true);
  const del = $('[data-del]', m.el);
  if (del) del.onclick = async () => { if (!confirm('Delete this contract? This can’t be undone.')) return; try { await A('/contracts/' + k.id, { method: 'DELETE' }); m.close(); toast('Contract deleted'); route(); } catch (x) { toast(x.message, true); } };
}

async function openContractDoc(k, win) {
  win = win || window.open('', '_blank');
  if (!win) return toast('Allow pop-ups for this site to download the contract.', true);
  let s = {}; try { s = await A('/settings'); } catch {}
  win.document.open(); win.document.write(contractDocHTML(k, brand(s))); win.document.close();
}

function contractDocHTML(k, B) {
  const LOGO = 'https://cdn.shopify.com/s/files/1/0613/0515/9770/files/Untitled_design_13.png?v=1723892185';
  const e = esc, C = e(k.business_name || k.client_name || ''), no = contractNo(k);
  const longDate = (iso) => { if (!iso) return '____________'; const [y, m, d] = iso.slice(0, 10).split('-'); return `${+d} ${['January','February','March','April','May','June','July','August','September','October','November','December'][m - 1]} ${y}`; };
  const svc = parseServices(k.services), T = svcTotals(svc);
  const R$ = (n) => num(n) ? money(n) : '–';
  const line = (v) => v ? e(v) : '<span class="blank"></span>';
  const clause = (n, t, body) => `<section class="cl"><h3><span>${n}</span>${t}</h3>${body}</section>`;
  return `<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>${no} · Services Trade Agreement · ${C}</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800;900&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--n:#0b1320;--n2:#16233a;--y:#FFC629;--ink:#1d2433;--mut:#5e6a80;--line:#dfe4ec}
*{box-sizing:border-box;-webkit-print-color-adjust:exact;print-color-adjust:exact}
html{background:#e9edf3}
body{margin:0;font:10.5pt/1.55 Inter,system-ui,sans-serif;color:var(--ink)}
.bar{position:sticky;top:0;z-index:5;background:var(--n);color:#fff;display:flex;gap:10px;align-items:center;justify-content:space-between;padding:12px 18px;font:600 14px Inter,sans-serif}
.bar button{background:var(--y);color:var(--n);border:0;border-radius:10px;padding:10px 18px;font:700 14px Inter,sans-serif;cursor:pointer}
.bar small{color:#9fb0c8;font-weight:500}
.page{width:210mm;margin:18px auto;background:#fff;box-shadow:0 10px 30px -12px rgba(11,19,32,.35);position:relative;overflow:hidden}
.cover{background:var(--n);color:#fff;min-height:297mm;padding:22mm 20mm;display:flex;flex-direction:column;position:relative}
.cover:before{content:"";position:absolute;right:-70mm;bottom:-50mm;width:180mm;height:180mm;border-radius:50%;background:radial-gradient(circle,rgba(255,198,41,.22),rgba(255,198,41,0) 65%)}
.cover:after{content:"";position:absolute;left:0;bottom:0;height:8mm;width:100%;background:var(--y)}
.logo{display:flex;align-items:center;gap:12px;font:800 13pt Montserrat,sans-serif;letter-spacing:.04em}
.logo img{height:46px}
/* the logo file has a navy box behind it: "lighten" makes that box disappear on the dark cover, white stays white */
.logo-wrap{display:flex;justify-content:center;position:relative;z-index:1;margin-top:4mm}
.logo-img{display:block;width:118mm;max-width:100%;height:auto;mix-blend-mode:lighten}
.hd-l{display:flex;align-items:center;gap:3mm}
.endmark{margin-top:12mm;padding-top:5mm;border-top:1px solid var(--line);display:flex;align-items:center;gap:4mm;color:var(--mut);font-size:8.5pt;break-inside:avoid}
.endmark img{height:10mm;filter:invert(1) grayscale(1) contrast(1.8);mix-blend-mode:multiply;opacity:.8}
/* on white pages: flip the logo to dark and let the (now light) box blend into the paper */
.hd-l img{height:9mm;width:auto;filter:invert(1) grayscale(1) contrast(1.8);mix-blend-mode:multiply}
.logo .mark{width:42px;height:42px}
.kicker{margin-top:38mm;color:var(--y);font:700 10pt Montserrat,sans-serif;letter-spacing:.22em;text-transform:uppercase}
h1{font:900 30pt/1.05 Montserrat,sans-serif;margin:6mm 0 0;letter-spacing:-.01em}
h1 em{font-style:normal;color:var(--y)}
.parties{display:grid;grid-template-columns:1fr auto 1fr;gap:6mm;align-items:stretch;margin-top:16mm;position:relative;z-index:1}
.party{background:var(--n2);border:1px solid rgba(255,255,255,.08);border-radius:14px;padding:6mm}
.party .lbl{color:var(--y);font:700 8pt Montserrat,sans-serif;letter-spacing:.16em;text-transform:uppercase}
.party .nm{font:800 14pt/1.2 Montserrat,sans-serif;margin:2.5mm 0 1.5mm}
.party .sub{color:#b9c4d6;font-size:9.5pt}
.and{align-self:center;font:800 11pt Montserrat,sans-serif;color:var(--y)}
.facts{display:grid;grid-template-columns:repeat(auto-fit,minmax(40mm,1fr));gap:4mm;margin-top:10mm;position:relative;z-index:1}
.fact{border-top:2px solid var(--y);padding-top:3mm}
.fact .lbl{color:#9fb0c8;font-size:8pt;text-transform:uppercase;letter-spacing:.12em;font-weight:600}
.fact .v{font:700 11.5pt Montserrat,sans-serif;margin-top:1mm}
.cover .foot{margin-top:auto;color:#9fb0c8;font-size:8.5pt;padding-bottom:6mm;position:relative;z-index:1}
.inner{padding:18mm 18mm 22mm} .keep{break-inside:avoid}
.hd{display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid var(--n);padding-bottom:3mm;margin-bottom:7mm;font:700 8.5pt Montserrat,sans-serif;letter-spacing:.08em;text-transform:uppercase;color:var(--n)}
.hd span:last-child{color:var(--mut);font-weight:600}
h2{font:800 15pt Montserrat,sans-serif;color:var(--n);margin:0 0 4mm}
h2:after{content:"";display:block;width:16mm;height:3px;background:var(--y);margin-top:2.5mm}
.cl{margin:0 0 5.5mm;break-inside:auto}
.cl h3{font:800 10.5pt Montserrat,sans-serif;color:var(--n);margin:0 0 2mm;display:flex;gap:3mm;align-items:center;text-transform:uppercase;letter-spacing:.03em;break-after:avoid}
.cl h3 span{background:var(--y);color:var(--n);min-width:7mm;height:7mm;border-radius:2mm;display:inline-flex;align-items:center;justify-content:center;font-size:9.5pt}
p{margin:0 0 2.2mm}
.box{background:#f5f7fb;border:1px solid var(--line);border-left:4px solid var(--y);border-radius:3mm;padding:4mm 5mm;margin:3mm 0 4mm}
.kv{display:grid;grid-template-columns:44mm 1fr;gap:1.6mm 4mm;font-size:10pt}
.kv b{color:var(--mut);font-weight:600}
.fees{width:100%;border-collapse:collapse;margin:3mm 0 2mm;font-size:9.5pt}
.fees th{background:var(--n);color:#fff;text-align:left;padding:2.6mm 3mm;font:700 8pt Montserrat,sans-serif;letter-spacing:.06em;text-transform:uppercase}
.fees th:first-child{border-radius:2mm 0 0 0}.fees th:last-child{border-radius:0 2mm 0 0}
.fees td{padding:2.6mm 3mm;border-bottom:1px solid var(--line);vertical-align:top}
.fees td b{display:block;color:var(--n)} .fees td small{color:var(--mut);font-size:8.3pt}
.fees .r{text-align:right;white-space:nowrap}
.fees tr{break-inside:avoid}
.fees tfoot td{background:#fff7da;font:800 10pt Montserrat,sans-serif;color:var(--n);border-bottom:3px solid var(--y)}
.fees tfoot span{font:600 8pt Inter,sans-serif;color:var(--mut)}
.note{font-size:8.8pt;color:var(--mut)}
.svcs{display:grid;grid-template-columns:1fr 1fr;gap:3mm;margin:3mm 0 2mm}
.svcs div{border:1px solid var(--line);border-radius:3mm;padding:3mm 4mm;break-inside:avoid}
.svcs b{display:block;color:var(--n);font:700 9.5pt Montserrat,sans-serif}
.svcs small{color:var(--mut);font-size:8.8pt;line-height:1.45;display:block;margin-top:.8mm}
ol.ob{margin:0;padding-left:5mm} ol.ob li{margin-bottom:2.2mm} ol.ob li b{color:var(--n)}
.blank{display:inline-block;min-width:40mm;border-bottom:1px solid var(--ink);height:1em;vertical-align:baseline}
.sign{display:grid;grid-template-columns:1fr 1fr;gap:8mm;margin-top:6mm;break-inside:avoid}
.sigc{border:1px solid var(--line);border-radius:4mm;overflow:hidden}
.sigc .top{background:var(--n);color:#fff;padding:3mm 5mm;min-height:13mm;display:flex;align-items:center;gap:1.5mm;flex-wrap:wrap;font:700 9pt Montserrat,sans-serif;letter-spacing:.1em;text-transform:uppercase}
.sigc .top span{color:var(--y)}
.sigc .body{padding:5mm}
.sl{margin-bottom:5mm} .sl label{display:block;font-size:8pt;color:var(--mut);text-transform:uppercase;letter-spacing:.1em;font-weight:600}
.sl div{border-bottom:1px solid #9aa6b8;min-height:8mm;padding:1.5mm 0 1mm;font-weight:600}
.sl.sig div{min-height:18mm}
.pfoot{position:absolute;left:18mm;right:18mm;bottom:9mm;display:flex;justify-content:space-between;font-size:8pt;color:var(--mut);border-top:1px solid var(--line);padding-top:2.5mm}
.pfoot .ini span{display:inline-block;width:14mm;border-bottom:1px solid var(--mut);margin-left:2mm}
@page{size:A4;margin:16mm 0 18mm} @page cover{margin:0} .coverp{page:cover}
@media print{html{background:#fff}.bar{display:none}.page{margin:0;box-shadow:none}.coverp{break-after:page;height:297mm}.cover{height:297mm}.flow .inner{padding:0 18mm}}
@media screen and (max-width:820px){.page{zoom:.46}}
</style></head><body>
<div class="bar"><div>${no} · ${C}<br><small>Press the button, then choose “Save as PDF”.</small></div><button onclick="window.print()">Download PDF</button></div>

<div class="page coverp"><div class="cover">
  <div class="logo-wrap"><img class="logo-img" src="${LOGO}" alt="The House of Services" onerror="this.parentNode.style.display='none';this.parentNode.nextElementSibling.style.display='flex'"></div>
  <div class="logo" style="display:none"><svg class="mark" viewBox="0 0 64 64"><path d="M8 30 32 9l24 21v25H8z" fill="none" stroke="#FFC629" stroke-width="5" stroke-linejoin="round"/><rect x="26" y="34" width="12" height="12" fill="#FFC629"/></svg>THE HOUSE OF SERVICES</div>
  <div class="kicker">Agreement ${no}</div>
  <h1>Business to Business<br>Services Trade <em>Agreement</em></h1>
  <div class="parties">
    <div class="party"><div class="lbl">Customer</div><div class="nm">${C}</div><div class="sub">${k.id_number ? 'ID / Reg No: ' + e(k.id_number) : ''}${k.address ? '<br>' + e(k.address) : ''}</div></div>
    <div class="and">&amp;</div>
    <div class="party"><div class="lbl">Service provider</div><div class="nm">${e(B.business_name)}</div><div class="sub">Reg No: ${e(B.reg_no)}<br>${e(B.address)}</div></div>
  </div>
  <div class="facts">
    <div class="fact"><div class="lbl">Commencement</div><div class="v">${longDate(k.start_date)}</div></div>
    <div class="fact"><div class="lbl">Completion</div><div class="v">${longDate(k.end_date)}</div></div>
    <div class="fact"><div class="lbl">Duration</div><div class="v">${e(k.duration || '')}</div></div>
    ${T.monthly ? `<div class="fact"><div class="lbl">Monthly</div><div class="v">${R$(T.monthly)}</div></div>` : ''}
    ${T.once ? `<div class="fact"><div class="lbl">Once-off</div><div class="v">${R$(T.once)}</div></div>` : ''}
  </div>
  <div class="foot">Entered into by and between ${C} (hereinafter referred to as the “Customer”) and ${e(B.business_name)} (hereinafter referred to as the “Service Provider”). Confidential.</div>
</div></div>

<div class="page flow"><div class="inner">
  <div class="hd"><span class="hd-l"><img src="${LOGO}" alt="The House of Services" onerror="this.remove()">Services Trade Agreement</span><span>${no}</span></div>
  <h2>The parties</h2>
  <p>This Service Trade Agreement is made pursuant to the terms of the agreement between:</p>
  <div class="box"><div class="kv">
    <b>Service Provider</b><span>${e(B.business_name)} (Reg No: ${e(B.reg_no)}), in accordance with the laws of South Africa, located at ${e(B.address)}</span>
    <b>Customer</b><span>${C}${k.id_number ? ` (ID / Reg No: ${e(k.id_number)})` : ''}, in accordance with the laws of South Africa, whose principal place of business is ${line(k.address)}</span>
    <b>Represented by</b><span>${line(k.rep_name)}${k.rep_position ? ', ' + e(k.rep_position) : ''}</span>
  </div></div>
  <p>The parties wish to enter into a Business to Business agreement for the services listed below. NOW THEREFORE IT IS HEREBY AGREED as follows:</p>
  ${clause('A', 'General', `<p>This Service Trade Agreement is in accordance with only the terms listed below between both parties.</p><p>${C} hereby appoints the Service Provider to provide the Services set out in this Service Trade Agreement to ${C}.</p><p>In this Service Trade Agreement, unless the context otherwise requires, terms used but not defined in this Service Trade Agreement shall have the meanings given to them in the Agreement.</p>`)}
  ${clause('B', 'Term of agreement', `<p>The Services, in respect of this Service Trade Agreement, will commence on the Services Commencement Date and will terminate on the Services Completion Date as set out below. ${e(B.business_name)} will be given 1st option of renewal at the end of the term.</p>
    <div class="box"><div class="kv"><b>Commencement Date</b><span>${longDate(k.start_date)}, notwithstanding the date of signature hereof</span><b>Completion Date</b><span>${longDate(k.end_date)}, with option of Agreed Extension prior to completion date by both parties</span></div></div>`)}
  ${clause('C', 'Scope of services and fees', `<p>The Service Provider, ${e(B.business_name).toUpperCase()} (PTY) LTD, agrees to deliver the following professional services to support the operational, marketing, and digital needs of the Customer, at the fees set out below:</p>
    <table class="fees"><thead><tr><th>#</th><th>Service</th><th>Turnaround</th><th class="r">Once-off</th><th class="r">Monthly</th></tr></thead>
    <tbody>${svc.map((x, i) => `<tr><td>${i + 1}</td><td><b>${e(x.desc)}</b><small>${e(x.name)}</small></td><td>${e(x.turn || '–')}</td><td class="r">${R$(x.once)}</td><td class="r">${R$(x.monthly)}</td></tr>`).join('')}</tbody>
    <tfoot><tr><td></td><td colspan="2">Total</td><td class="r">${R$(T.once)}</td><td class="r">${T.monthly ? R$(T.monthly) + ' <span>/ month</span>' : '–'}</td></tr></tfoot></table>
    <p class="note">All amounts are in South African Rand. Once-off amounts are payable as invoiced. Monthly amounts are invoiced each month for the duration of this agreement.</p>`)}

  ${clause('D', 'Customer obligations', `<ol class="ob">
    <li><b>Payment Processing.</b> ${C} shall ensure the timely and accurate processing of all payments due to the Service Provider as outlined in the agreed-upon invoicing schedule. Payment delays beyond the agreed terms will incur late charges of R50 per bounced debit order. Continued failure to make payment may result in a suspension of services until all outstanding amounts are settled.</li>
    <li><b>Good Faith Cooperation.</b> ${C} agrees to act in good faith and maintain open, timely, and transparent communication with the Service Provider. Any deliberate withholding of information, unreasonable delays, or other obstructive behaviour shall constitute a material breach of this agreement.</li>
    <li><b>Design Approval and Post-Production Responsibility.</b> ${C} shall be responsible for reviewing and approving all design work, content, layouts, and materials provided by the Service Provider prior to any printing, publishing, or public release. Once written or digital approval is received from ${C}, any errors, omissions, or dissatisfaction discovered post-production shall be the sole responsibility of ${C}. The Service Provider will not be held liable for costs or rework unless due to proven negligence.</li>
    <li><b>Exclusivity of Service.</b> ${C} agrees that the Service Provider shall be the sole and exclusive provider of the agreed-upon services for the duration of this agreement. ${C} shall not engage or contract with any third party to provide similar services that fall within the scope of this agreement without the prior written consent of the Service Provider. Breach of this exclusivity clause shall entitle the Service Provider to terminate this agreement immediately and seek appropriate remedies.</li>
    <li><b>Mutual Benefit and Shared Intent.</b> Both parties agree to act in a spirit of mutual benefit and shared growth. ${C} and the Service Provider acknowledge that the success of this partnership depends on collaborative effort, transparency, and aligned objectives. Each party agrees to support initiatives, provide timely input, and foster conditions that benefit both businesses.</li></ol>`)}
  ${clause('E', 'Commercial terms', `${T.once || T.monthly ? `<div class="box"><div class="kv">${T.once ? `<b>Once-off fees</b><span>${R$(T.once)}</span>` : ''}${T.monthly ? `<b>Monthly fees</b><span>${R$(T.monthly)} per month, from ${longDate(k.start_date)} to ${longDate(k.end_date)}</span>` : ''}</div></div>` : ''}<p><b>Payment Terms.</b> ${C} shall settle all invoices issued by the Service Provider within five (5) to seven (7) business days from the invoice date. Timely payment is essential to the continuation of services. Failure to pay within this period will result in a late charge of R50 per overdue invoice, and services may be suspended until full payment is received.</p>`)}
  ${clause('1', 'Duration and termination', `<p>This Agreement shall commence on the Commencement Date and shall continue for <b>${e(k.duration || '')}</b>, subject to the applicable points above.</p><p>Notwithstanding the foregoing, either Party may terminate this agreement by 60 (sixty) days’ written notice of termination, given by the Party wishing to terminate this agreement to the other.</p>`)}
  ${clause('2', 'General trading terms and conditions', `<p>It is agreed that the trading terms shall be as set out in the respective cost estimates provided by the Service Provider and accepted by ${C}. All amounts are payable upon receipt of invoice, unless otherwise agreed in writing.</p>`)}
  ${clause('3', 'Domicilium', `<p>The Parties choose their domicile citandi et executandi (“domicilium”) for the purposes of the giving of any notice, the serving of any process, the payment of any monies and for any other purpose arising from this Agreement, as follows:</p>
    <div class="box"><div class="kv"><b>${C}</b><span>${line(k.address)}<br>Email: ${line(k.email)}</span><b>${e(B.business_name)}</b><span>${e(B.address)}<br>Email: ${e(B.email)}</span></div></div>
    <p>Each of the Parties shall be entitled from time to time, on at least 5 (five) days’ written notice to the other Parties, to vary its domicilium to any other physical address in the Republic of South Africa, and/or to vary its chosen facsimile number to any other facsimile number in the Republic of South Africa, and/or to vary the name and/or designation of the person for whose attention such notice, process or the like must be marked.</p>
    <p>All notices to be given in terms of this Agreement will be given in writing, in the English language. Any written notice given by any Party to another Party (the “Addressee”) which: is delivered by hand during the normal business hours of the Addressee at the Addressee’s domicilium for the time being shall be presumed, unless and until the contrary is proved by the Addressee, to have been received by the Addressee at the time of delivery; is posted by prepaid registered post to the Addressee at the Addressee’s domicilium for the time being shall be presumed, unless and until the contrary is proved by the Addressee, to have been received by the Addressee on the 5th (fifth) day after the date of posting; and is sent by facsimile during the normal business hours of the Addressee, shall be presumed, unless and until the contrary is proved by the Addressee, to have been received by the Addressee on the date of successful transmission of such facsimile. Any facsimile sent outside of such normal business hours will be presumed to have been received on the following day.</p>`)}

  ${clause('4', 'Settlement of disputes', `<p>If any dispute arises out of or relating to this Agreement, or related thereto, whether directly or indirectly, the Parties may refer the dispute for resolution firstly by way of negotiation and in the event of that failing, by way of mediation and in the event of that failing, by way of arbitration. The reference to negotiation and mediation is a precondition to the Parties having the dispute resolved by arbitration, but not if a party opts to resolve the dispute by way of litigation.</p>
    <p>A dispute within the meaning of this clause exists once one Party notifies the other in writing of the nature of the dispute and requires the resolution of the dispute in terms of this clause.</p>
    <p>Within 10 (ten) business days following such notification, the Parties shall seek an amicable resolution to such dispute by referring such dispute to designated representatives of each of the Parties for their negotiation and resolution of the dispute. The representatives shall be authorised to resolve such dispute.</p>
    <p>In the event of the negotiation between the designated representatives not resulting in an agreement signed by the Parties resolving the dispute within 15 (fifteen) business days thereafter, the Parties must refer the dispute for resolution by way of mediation by a mediator to be appointed by them and failing agreement to be appointed by the Arbitration Foundation of Southern Africa (“AFSA”). In the absence of agreement to the contrary the mediation shall be non-binding on the Parties.</p>
    <p>In the event of the mediation envisaged in the preceding clause failing in terms of the rules of AFSA, the matter must, within 15 (fifteen) business days thereafter, be referred to arbitration as envisaged in the clauses below. The periods for negotiation or mediation may be shortened or lengthened by written agreement between the Parties.</p>
    <p>Each Party agrees that the arbitration will be held as an expedited arbitration in Johannesburg in accordance with the then current rules for expedited arbitration of AFSA by 1 (one) arbitrator appointed by agreement between the Parties, including any appeal against the arbitrator’s decision. If the Parties cannot agree on the arbitrator or appeal arbitrators within a period of 15 (fifteen) business days after the referral of the dispute to arbitration, the arbitrator and appeal arbitrators shall be appointed by the Secretariat of AFSA.</p>
    <p>The provisions of this clause shall not preclude any Party from exercising its common law rights to approach any appropriate and competent court of law for relief at any time. The references to AFSA shall include its successor or body nominated in writing by it in its stead. This clause is a separate, divisible agreement from the rest of this Agreement and shall remain in effect even if the Agreement terminates, is nullified or cancelled for whatsoever reason or cause.</p>`)}
  ${clause('5', 'Breach', `<p>Notwithstanding the Termination Clause, should either Party breach any of the provisions of this Agreement and the breach is material or the defaulting Party fails to remedy that breach within 10 (ten) business days after receipt of a written notice from the non-defaulting Party, requiring it to remedy that breach, the non-defaulting Party will be entitled, without prejudice to any remedies which it may otherwise have in terms of this Agreement or at law, to immediately terminate this Agreement on the occurrence of the material breach or on the expiry of the 10 (ten) business day period as the case may be.</p>
    <p>Either Party will be entitled to terminate this Agreement by written notice to the other if the other Party commits an act of insolvency, or initiates business rescue proceedings, or is placed under a provisional or final winding up, or if the other Party reaches a compromise with the creditors, or fails to satisfy or take steps to have set aside any judgment taken against it within 10 (ten) business days after such judgment has come to its notice.</p>
    <p>The termination of this Agreement, for whatever reason, will not affect the rights of a Party which may have accrued as at the date of termination and will further not affect any rights which specifically or by their nature survive the termination of this Agreement.</p>`)}
  ${clause('6', 'Force majeure', `<p>Neither Party will be liable to the other for any failure to fulfil its obligations under this Agreement if and to the extent such failure is caused by any circumstances beyond its control, including but not limited to failure of electrical or telecommunications lines, flood, fire, earthquake, war, tempest, hurricane, industrial action, government restrictions or acts of God, provided that a Party affected by such circumstances will notify the other Party thereof as soon as is reasonably possible and will endeavour to resolve such circumstance with all reasonable speed and efforts.</p>
    <p>Should a Party be unable to fulfil its obligations under this Agreement for a period of more than 20 (twenty) business days due to circumstances beyond its control, as contemplated in this clause, the other Party will be entitled, within a period of 7 (seven) days thereafter, to cancel this Agreement forthwith by written notice to the other Party, without affecting any of its rights and accordingly without prejudice thereto.</p>`)}

  ${clause('7', 'General', `<p>This document constitutes the sole record of the agreement between the Parties in relation to its subject matter. The contents of this agreement are strictly confidential and not to be disclosed to any other party or parties.</p>
    <p>Neither Party shall be entitled to cede, assign, delegate, or otherwise transfer the benefit or burden of all or any part of this Agreement without the prior written consent of the other Party, which consent shall not be unreasonably withheld or delayed save that the onus of proving that such consent is being unreasonably withheld shall rest on the Party alleging the same.</p>
    <p>No addition to, variation, novation or agreed cancellation of this Agreement shall be of any force or effect unless in writing and signed by or on behalf of the Parties. No suspension of a right to enforce any term of this Agreement and no pactum de non petendo shall be of any force or effect unless in writing and duly signed by or on behalf of the Parties. No indulgence, which a Party may grant to another party, shall constitute a waiver of any of the rights of the grantor unless in writing signed by both Parties.</p>
    <p>All provisions in this Agreement are, notwithstanding the way they have been put together or linked grammatically, severable from each other. Any provision of this Agreement which is or becomes unenforceable in any jurisdiction, whether due to invalidity, illegality, unlawfulness or for any other reason whatsoever, shall, in such jurisdiction only and only to the extent that it is so unenforceable, be treated as pro non scripto and the remaining provisions of this Agreement shall continue to be of full force and effect. The Parties declare that it is their intention that this Agreement would be executed without such unenforceable provisions if they were aware of such unenforceability at the time of its execution.</p>`)}
  <div class="keep"><h2 style="margin-top:8mm">Signatures</h2>
  <p>The above terms and conditions are accepted at <b>${line(k.place)}</b> on the date of the last signature below.</p>
  <div class="sign">
    <div class="sigc"><div class="top"><span>Customer</span> · ${C}</div><div class="body">
      <div class="sl"><label>Name of representative</label><div>${e(k.rep_name || '')}</div></div>
      <div class="sl"><label>Position held</label><div>${e(k.rep_position || '')}</div></div>
      <div class="sl sig"><label>Signature</label><div></div></div>
      <div class="sl"><label>Date</label><div></div></div></div></div>
    <div class="sigc"><div class="top"><span>Service provider</span> · ${e(B.business_name)}</div><div class="body">
      <div class="sl"><label>Name of representative</label><div>${e(B.signatory)}</div></div>
      <div class="sl"><label>Position held</label><div>${e(B.signatory_position)}</div></div>
      <div class="sl sig"><label>Signature</label><div></div></div>
      <div class="sl"><label>Date</label><div></div></div></div></div>
  </div></div>
  <div class="endmark"><img src="${LOGO}" alt="" onerror="this.remove()"><span>${e(B.business_name)} · Reg No ${e(B.reg_no)} · ${e(B.email)}</span></div>
</div></div>
</body></html>`;
}

/* ================= time tracking ================= */
const dateSA = (iso) => new Date(iso).toLocaleDateString('en-CA', { timeZone: TZ });
const fmtH = (h) => { h = num(h); const m = Math.round(h * 60); return `${Math.floor(m / 60)}h ${String(m % 60).padStart(2, '0')}m`; };
const hoursOf = (e) => (new Date(e.ended_at || Date.now()) - new Date(e.started_at)) / 3600e3;
const weekStartSA = () => { const d = new Date(todaySA() + 'T12:00:00'); d.setDate(d.getDate() - ((d.getDay() + 6) % 7)); return d.toLocaleDateString('en-CA'); };
const localInput = (iso) => { if (!iso) return ''; const d = new Date(iso), z = (n) => String(n).padStart(2, '0'); return `${d.getFullYear()}-${z(d.getMonth() + 1)}-${z(d.getDate())}T${z(d.getHours())}:${z(d.getMinutes())}`; };
const TIME_PERIODS = [['week', 'This week'], ['today', 'Today'], ['month', 'This month'], ['last', 'Last month'], ['all', 'Last 12 months']];
function inTimePeriod(e, p) {
  const d = dateSA(e.started_at), t = todaySA();
  if (p === 'today') return d === t;
  if (p === 'week') return d >= weekStartSA();
  if (p === 'month') return d.slice(0, 7) === t.slice(0, 7);
  if (p === 'last') { const x = new Date(t + 'T12:00:00'); x.setDate(1); x.setMonth(x.getMonth() - 1); return d.slice(0, 7) === x.toLocaleDateString('en-CA').slice(0, 7); }
  return true;
}

async function timeView() {
  return isOwner() ? timeOwnerView() : timeStaffView();
}

async function timeStaffView() {
  const main = $('#main');
  main.innerHTML = `<div class="page-head"><div><h1>Time</h1><p class="sub">Clock in when you start working on a client, clock out when you stop.</p></div></div><p class="empty">Loading…</p>`;
  const [cl, mine] = await Promise.all([A('/time/clients'), A('/time')]);
  const run = mine.find(e => !e.ended_at);
  const sum = (f) => mine.filter(f).reduce((a, e) => a + hoursOf(e), 0);
  const opts = (sel) => `<option value="internal"${String(sel) === 'internal' ? ' selected' : ''}>★ The House of Services (internal work)</option>` + cl.map(c => `<option value="${c.id}"${String(c.id) === String(sel) ? ' selected' : ''}>${esc(c.name)}</option>`).join('');
  $('.empty', main).outerHTML = `
    <div class="card clock">
      ${run ? `<div class="live">Clocked in</div>
        <div style="font-size:20px;font-weight:700;margin-top:6px">${esc(run.client_name)}</div>
        <div class="big" data-elapsed>${fmtH(hoursOf(run))}</div>
        <div class="muted" style="font-size:14px">Since ${hm(run.started_at)}${run.note ? ' · ' + esc(run.note) : ''}</div>
        <div class="row"><div><label class="muted" for="t_note" style="font-size:13px">What did you do? <span style="font-weight:400">(optional)</span></label><input id="t_note" placeholder="For example: Homepage design, 3 posts scheduled"></div>
          <button class="btn stop" type="button" data-out>Clock out</button></div>
        <div class="row"><div><label class="muted" for="t_sw" style="font-size:13px">Moving to another client?</label><select id="t_sw"><option value="">Choose client…</option>${opts()}</select></div>
          <button class="btn" type="button" data-switch>Switch</button></div>`
      : `<div class="muted" style="font-size:14px;font-weight:600">Not clocked in</div>
        <div class="row"><div><label class="muted" for="t_c" style="font-size:13px">Which client are you working on? <span style="font-weight:400">(or The House of Services for internal work)</span></label><select id="t_c"><option value="">Choose client…</option>${opts()}</select></div>
          <div><label class="muted" for="t_n" style="font-size:13px">Task <span style="font-weight:400">(optional)</span></label><input id="t_n" placeholder="For example: Logo design"></div>
          <button class="btn go" type="button" data-in>Clock in</button></div>`}
    </div>
    <div class="stat-grid">
      <div class="card kpi"><div class="k-label">Today</div><div class="k-val">${fmtH(sum(e => dateSA(e.started_at) === todaySA()))}</div></div>
      <div class="card kpi"><div class="k-label">This week</div><div class="k-val">${fmtH(sum(e => dateSA(e.started_at) >= weekStartSA()))}</div></div>
    </div>
    <div class="card table-wrap">${mine.length ? `<table class="t"><thead><tr><th>Date</th><th>Client</th><th>Time</th><th class="money">Hours</th></tr></thead><tbody>${mine.slice(0, 80).map(e => `<tr class="static">
      <td>${dt(dateSA(e.started_at))}</td><td><strong>${esc(e.client_name)}</strong>${e.note ? `<div class="muted" style="font-size:13px">${esc(e.note)}</div>` : ''}</td>
      <td style="white-space:nowrap">${hm(e.started_at)} – ${e.ended_at ? hm(e.ended_at) : '<span class="live">now</span>'}</td><td class="money">${fmtH(hoursOf(e))}</td></tr>`).join('')}</tbody></table>`
      : '<p class="empty">Nothing yet. Clock in to start.</p>'}</div>`;
  if (run) {
    const el = $('[data-elapsed]', main);
    window.__tick = setInterval(() => { el.textContent = fmtH(hoursOf(run)); }, 20000);
    $('[data-out]', main).onclick = async (e) => {
      e.target.disabled = true;
      try { const r = await A('/time/clock-out', { method: 'POST', body: { note: $('#t_note').value } }); toast(`Clocked out · ${fmtH(hoursOf(r))} on ${run.client_name}`); timeStaffView(); }
      catch (err) { toast(err.message, true); e.target.disabled = false; }
    };
    $('[data-switch]', main).onclick = async () => {
      const c = $('#t_sw').value; if (!c) return toast('Choose the client you are moving to.', true);
      try { await A('/time/clock-in', { method: 'POST', body: { client_id: c } }); toast('Switched client'); timeStaffView(); } catch (err) { toast(err.message, true); }
    };
  } else {
    $('[data-in]', main).onclick = async (e) => {
      const c = $('#t_c').value; if (!c) return toast('Choose the client first.', true);
      e.target.disabled = true;
      try { await A('/time/clock-in', { method: 'POST', body: { client_id: c, note: $('#t_n').value } }); toast('Clocked in'); timeStaffView(); }
      catch (err) { toast(err.message, true); e.target.disabled = false; }
    };
  }
}

async function timeOwnerView() {
  const main = $('#main');
  const st = JSON.parse(sessionStorage.getItem('time_f') || '{}');
  main.innerHTML = `<div class="page-head"><div><h1>Time</h1><p class="sub">Hours your employees clocked per client.</p></div><div class="actions"><button class="btn primary" data-add>Add time</button></div></div>
    <div data-now></div><div class="stat-grid" data-kpi></div>
    <div class="toolbar"><select data-p aria-label="Period">${TIME_PERIODS.map(([v, l]) => `<option value="${v}">${l}</option>`).join('')}</select>
      <select data-u aria-label="Employee"><option value="">Everyone</option></select><select data-c aria-label="Client"><option value="">All clients</option></select><span class="count"></span></div>
    <div class="dash-grid" style="grid-template-columns:1fr 1fr;margin-bottom:16px" data-sum></div>
    <div class="card table-wrap" data-list><p class="empty">Loading…</p></div>`;
  const [all, users, cl] = await Promise.all([A('/time'), A('/users'), A('/time/clients')]);
  const staff = users;   // everyone who can clock in: employees and salespeople
  $('[data-add]', main).onclick = () => editTime({}, staff, cl);
  const running = all.filter(e => !e.ended_at);
  $('[data-now]', main).innerHTML = running.length ? `<div class="now-chips">${running.map(e => `<span>● ${esc(e.user_name)} · ${esc(e.client_name)} · since ${hm(e.started_at)}</span>`).join('')}</div>` : '';
  const cost = (e) => hoursOf(e) * num(e.rate);
  const H = (f) => all.filter(f).reduce((a, e) => a + hoursOf(e), 0), C = (f) => all.filter(f).reduce((a, e) => a + cost(e), 0);
  $('[data-kpi]', main).innerHTML = [
    ['Hours today', fmtH(H(e => dateSA(e.started_at) === todaySA())), running.length ? `${running.length} clocked in now` : 'Nobody clocked in'],
    ['Hours this week', fmtH(H(e => dateSA(e.started_at) >= weekStartSA())), 'Since Monday'],
    ['Hours this month', fmtH(H(e => inTimePeriod(e, 'month'))), MONTHS[new Date().getMonth()]],
    ['People clocking in', staff.filter(u => u.active).length, '<a href="#settings">Add or change in Settings</a>'],
  ].map(([l, v, n]) => `<div class="card kpi"><div class="k-label">${l}</div><div class="k-val">${v}</div><div class="k-note">${n}</div></div>`).join('');
  const tb = $('.toolbar', main);
  $('[data-u]', tb).innerHTML += [...new Set(all.map(e => e.user_name))].sort().map(n => `<option>${esc(n)}</option>`).join('');
  $('[data-c]', tb).innerHTML += [...new Map(all.map(e => [String(e.client_id), e.client_name])).entries()].sort((a, b) => a[1].localeCompare(b[1])).map(([id, n]) => `<option value="${id}">${esc(n)}</option>`).join('');
  $('[data-p]', tb).value = st.p || 'week'; $('[data-u]', tb).value = st.u || ''; $('[data-c]', tb).value = st.c || '';
  const draw = () => {
    const p = $('[data-p]', tb).value, u = $('[data-u]', tb).value, c = $('[data-c]', tb).value;
    sessionStorage.setItem('time_f', JSON.stringify({ p, u, c }));
    const list = all.filter(e => inTimePeriod(e, p) && (!u || e.user_name === u) && (!c || String(e.client_id) === c));
    const tot = list.reduce((a, e) => a + hoursOf(e), 0), totC = list.reduce((a, e) => a + cost(e), 0);
    $('.count', tb).textContent = `${list.length} entries · ${fmtH(tot)}`;
    const group = (key, label) => {
      const m = new Map();
      list.forEach(e => { const k = e[key]; const g = m.get(k) || { name: e[label], h: 0, c: 0 }; g.h += hoursOf(e); g.c += cost(e); m.set(k, g); });
      return [...m.values()].sort((a, b) => b.h - a.h);
    };
    const box = (title, rows) => `<div class="card"><div class="card-h"><h2>${title}</h2></div>${rows.length ? `<table class="t"><thead><tr><th></th><th class="money">Hours</th></tr></thead><tbody>${rows.map(r => `<tr class="static"><td><strong>${esc(r.name)}</strong></td><td class="money">${fmtH(r.h)}</td></tr>`).join('')}</tbody></table>` : '<p class="empty">No time in this period.</p>'}</div>`;
    $('[data-sum]', main).innerHTML = box('Per client', group('client_id', 'client_name')) + box('Per employee', group('user_name', 'user_name'));
    const card = $('[data-list]', main);
    card.innerHTML = list.length ? `<table class="t"><thead><tr><th>Date</th><th>Employee</th><th>Client</th><th>Time</th><th class="money">Hours</th></tr></thead><tbody>${list.map(e => `<tr data-id="${e.id}" tabindex="0">
        <td style="white-space:nowrap">${dt(dateSA(e.started_at))}</td><td>${esc(e.user_name)}</td>
        <td><strong>${esc(e.client_name)}</strong>${e.note ? `<div class="muted" style="font-size:13px">${esc(e.note)}</div>` : ''}</td>
        <td style="white-space:nowrap">${hm(e.started_at)} – ${e.ended_at ? hm(e.ended_at) : '<span class="live">now</span>'}${e.edited ? ' <span class="pill mute" title="Added or changed by you">edited</span>' : ''}</td>
        <td class="money">${fmtH(hoursOf(e))}</td></tr>`).join('')}</tbody></table>`
      : '<p class="empty">No time logged in this period.</p>';
    card.querySelectorAll('tr[data-id]').forEach(tr => tr.onclick = () => editTime(all.find(e => String(e.id) === tr.dataset.id), staff, cl));
  };
  tb.addEventListener('change', draw); draw();
  if (running.length) window.__tick = setInterval(() => { if (location.hash.startsWith('#time')) draw(); }, 60000);
}

function editTime(e, staff, cl) {
  const isNew = !e.id;
  const form = document.createElement('form'); form.className = 'fgrid'; form.noValidate = true;
  const people = staff.some(u => String(u.id) === String(e.user_id)) || isNew ? staff : [...staff, { id: e.user_id, name: e.user_name }];
  form.innerHTML = `
    <div class="f"><label for="te_u">Employee</label><select id="te_u" name="user_id"><option value="">Choose…</option>${people.map(u => `<option value="${u.id}" ${String(u.id) === String(e.user_id) ? ' selected' : ''}>${esc(u.name)}</option>`).join('')}</select></div>
    <div class="f"><label for="te_c">Client</label><select id="te_c" name="client_id"><option value="">Choose…</option><option value="internal"${!isNew && e.client_id == null ? ' selected' : ''}>★ The House of Services (internal work)</option>${cl.map(c => `<option value="${c.id}"${String(c.id) === String(e.client_id) ? ' selected' : ''}>${esc(c.name)}</option>`).join('')}</select></div>
    <div class="f"><label for="te_s">Started</label><input id="te_s" type="datetime-local" value="${localInput(e.started_at)}"></div>
    <div class="f"><label for="te_e">Finished <span style="font-weight:400;color:var(--muted)">(empty = still clocked in)</span></label><input id="te_e" type="datetime-local" value="${localInput(e.ended_at)}"></div>
    <div class="f full"><label for="te_n">Note <span style="font-weight:400;color:var(--muted)">(optional)</span></label><input id="te_n" value="${esc(e.note || '')}"></div>
    <p class="form-err full" hidden></p>`;
  const foot = document.createElement('div'); foot.style.cssText = 'display:contents';
  foot.innerHTML = `${isNew ? '' : '<button class="btn danger" type="button" data-del>Delete</button>'}<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn primary" type="button" data-save>${isNew ? 'Add time' : 'Save changes'}</button></div>`;
  const m = modal({ title: isNew ? 'Add time' : 'Edit time · ' + e.user_name, body: form, foot });
  $('[data-cancel]', m.el).onclick = m.close;
  const err = $('.form-err', form);
  $('[data-save]', m.el).onclick = async () => {
    const f = form.elements, body = { user_id: $('#te_u').value, client_id: $('#te_c').value, note: $('#te_n').value,
      started_at: $('#te_s').value ? new Date($('#te_s').value).toISOString() : '', ended_at: $('#te_e').value ? new Date($('#te_e').value).toISOString() : null };
    try { await A('/time' + (isNew ? '' : '/' + e.id), { method: isNew ? 'POST' : 'PUT', body }); m.close(); toast(isNew ? 'Time added' : 'Changes saved'); route(); }
    catch (x) { err.hidden = false; err.textContent = x.message; }
  };
  const del = $('[data-del]', m.el);
  if (del) del.onclick = async () => { if (!confirm('Delete this time entry?')) return; try { await A('/time/' + e.id, { method: 'DELETE' }); m.close(); toast('Deleted'); route(); } catch (x) { toast(x.message, true); } };
}

/* ================= team logins (owner) ================= */
async function teamSection(el) {
  let users;
  try { users = await A('/users'); } catch (e) { el.innerHTML = `<p class="muted">${esc(e.message)}</p>`; return; }
  el.innerHTML = `<div class="card" style="padding:22px;max-width:760px;margin-top:18px">
    <div class="card-h" style="padding:0 0 10px"><h2>Team logins</h2><button class="btn sm primary" type="button" data-adduser>Add person</button></div>
    <p class="muted" style="margin:0 0 12px;font-size:14px">Salespeople see Leads and Time. Employees only see Time, where they clock in and out per client. Each person gets their own password, and that's all they type to log in.</p>
    ${users.length ? `<table class="t"><thead><tr><th>Name</th><th>Role</th><th>Last activity</th><th></th></tr></thead><tbody>${users.map(u => `<tr class="static">
      <td><strong>${esc(u.name)}</strong>${u.active ? '' : ' <span class="pill mute">Switched off</span>'}</td><td>${u.role === 'staff' ? 'Employee' : 'Salesperson'}</td><td>${u.last_at ? dtt(u.last_at) : '<span class="muted">–</span>'}</td>
      <td style="white-space:nowrap;text-align:right"><button class="btn sm" type="button" data-pw="${u.id}">New password</button> <button class="btn sm" type="button" data-act="${u.id}" data-on="${u.active}">${u.active ? 'Switch off' : 'Switch on'}</button></td></tr>`).join('')}</tbody></table>`
      : '<p class="muted">No team logins yet.</p>'}</div>`;
  const reload = () => teamSection(el);
  $('[data-adduser]', el).onclick = () => {
    const form = document.createElement('form'); form.className = 'fgrid'; form.noValidate = true;
    form.innerHTML = `<div class="f full"><label for="u_n">Name</label><input id="u_n" name="name" placeholder="For example: Ahmed Khan"></div>
      <div class="f"><label for="u_r">Role</label><select id="u_r" name="role"><option value="sales">Salesperson (Leads + Time)</option><option value="staff">Employee (Time only)</option></select></div>
      <div class="f full"><label for="u_p">Their password</label><input id="u_p" name="password" type="text" placeholder="At least 6 characters"></div><p class="form-err full" hidden></p>`;
    const foot = document.createElement('div'); foot.style.cssText = 'display:contents';
    foot.innerHTML = `<div class="right"><button class="btn" type="button" data-cancel>Cancel</button><button class="btn primary" type="button" data-save>Create login</button></div>`;
    const m = modal({ title: 'Add person', body: form, foot });

    $('[data-cancel]', m.el).onclick = m.close;
    $('[data-save]', m.el).onclick = async () => {
      const f = form.elements;
      try { await A('/users', { method: 'POST', body: { name: f.name.value, password: f.password.value, role: f.role.value } }); m.close(); toast(`Login created. Send ${f.name.value.trim().split(' ')[0]} their password: ${f.password.value}`); reload(); }
      catch (e) { const er = $('.form-err', form); er.hidden = false; er.textContent = e.message; }
    };
  };
  el.querySelectorAll('[data-pw]').forEach(b => b.onclick = async () => {
    const pw = prompt('New password for this person (at least 6 characters):'); if (!pw) return;
    try { await A('/users/' + b.dataset.pw, { method: 'PUT', body: { password: pw } }); toast('Password changed'); } catch (e) { toast(e.message, true); }
  });
  el.querySelectorAll('[data-act]').forEach(b => b.onclick = async () => {
    const on = b.dataset.on === 'true';
    if (on && !confirm('Switch off this login? They will be logged out straight away. Their history stays.')) return;
    try { await A('/users/' + b.dataset.act, { method: 'PUT', body: { active: !on } }); toast(on ? 'Login switched off' : 'Login switched on'); reload(); } catch (e) { toast(e.message, true); }
  });
}

/* ================= retainer month editing ================= */
const RC = { rec: ['c-rec', 'REC'], not_rec: ['c-x', 'Not rec'], na: ['c-na', 'N/A'] };
const nowY = () => new Date().getFullYear(), nowM = () => new Date().getMonth() + 1;
function cellHTML(m, year) {
  const [cls, lbl] = RC[m.status] || ['c-up', '·'];
  const isNow = year === nowY() && m.month === nowM();
  return `<button class="rc ${cls}" data-m="${m.id}" data-s="${m.status || ''}" data-a="${num(m.amount)}" title="${num(m.amount) ? 'Billed ' + money(m.amount) : ''}" aria-label="${MONTHS[m.month - 1]} ${year}: ${m.status ? lbl : 'not due yet'}">${lbl}</button>`;
}
function statusMenu(anchor, current, title, onPick, amount) {
  document.querySelector('.smenu')?.remove();
  const menu = document.createElement('div');
  menu.className = 'smenu';
  menu.innerHTML = `<div class="hd">${esc(title)}${amount !== undefined ? `<div style="font-weight:500;margin-top:2px">${amount ? 'Billed ' + money(amount) : 'Not billed yet'}</div>` : ''}</div>` + [['rec', 'Received'], ['not_rec', 'Not received'], ['na', 'N/A (no fee this month)'], ['', 'Not due yet']]
    .map(([v, l]) => `<button type="button" data-v="${v}" class="${(current || '') === v ? 'on' : ''}"><i class="dot s-${v || 'up'}"></i>${l}</button>`).join('') + (amount !== undefined ? `<button type="button" data-v="__amt" style="border-top:1px solid var(--line)"><i class="dot" style="background:var(--lamp)"></i>${amount ? 'Change amount' : 'Bill this month'}</button>` : '');
  document.body.appendChild(menu);
  const r = anchor.getBoundingClientRect();
  menu.style.left = Math.max(8, Math.min(r.left + scrollX, scrollX + innerWidth - menu.offsetWidth - 8)) + 'px';
  menu.style.top = (r.bottom + scrollY + 6) + 'px';
  menu.querySelector('button.on, button')?.focus();
  menu.addEventListener('click', (e) => { const b = e.target.closest('button'); if (!b) return; menu.remove(); onPick(b.dataset.v); });
  const off = (ev) => { if (!menu.contains(ev.target) && ev.target !== anchor) { menu.remove(); document.removeEventListener('mousedown', off); } };
  setTimeout(() => document.addEventListener('mousedown', off), 0);
  menu.addEventListener('keydown', (e) => { if (e.key === 'Escape') { menu.remove(); anchor.focus(); } });
}
function wireCells(root, labelFor, after) {
  root.querySelectorAll('[data-m]').forEach(b => b.addEventListener('click', (e) => {
    e.stopPropagation();
    statusMenu(b, b.dataset.s, labelFor(b), async (v) => {
      if (v === b.dataset.s) return;
      try {
        if (v === '__amt') {
          const cur = num(b.dataset.a);
          const inp = prompt(`Amount for ${labelFor(b)} (R)\nThis is added to what they owe. Enter 0 to remove the bill.`, cur || '');
          if (inp === null) return;
          const a = Number(String(inp).replace(/[^0-9.]/g, '')) || 0;
          await A('/retainers/' + b.dataset.m, { method: 'PUT', body: { amount: a } });
          toast(a ? `Billed ${money(a)}` : 'Bill removed'); bust(); after(); return;
        }
        await A('/retainers/' + b.dataset.m, { method: 'PUT', body: { status: v } });
        toast(v === 'rec' ? 'Marked received, payment recorded' : v === 'not_rec' ? 'Marked not received' : v === 'na' ? 'Marked N/A' : 'Cleared');
        bust(); after();
      } catch (err) { toast(err.message, true); }
    }, num(b.dataset.a));
  }));
}
async function toggleRetainer(id) {
  const c = (await clients(true)).find(x => String(x.id) === String(id));
  if (!c) return;
  const turnOff = c.retainer_active;
  if (turnOff && !confirm(`Cancel ${c.name}'s retainer?\n\nEvery month after ${MONTHS[nowM() - 1]} will be set to N/A. Anything they still owe stays on their account.`)) return;
  try {
    await A('/clients/' + id, { method: 'PUT', body: { retainer_active: !turnOff } });
    bust(); toast(turnOff ? `${c.name}'s retainer cancelled` : `${c.name}'s retainer is active again`); route();
  } catch (e) { toast(e.message, true); }
}
function payFor(client_id, amount) {
  editRecord(CFG.transactions, {}, { type: 'payment', client_id, amount: amount > 0 ? amount.toFixed(2) : '' });
}

/* ================= retainers ================= */
async function retainersView(arg) {
  const main = $('#main');
  const year = Number(arg) || nowY();
  const show = sessionStorage.getItem('ret_show') || 'active';
  main.innerHTML = `<div class="page-head"><div><h1>Retainers</h1><p class="sub">At month end, press <strong>Bill ${MONTHS[nowM() - 1]}</strong> and type what each retainer owes. Payments then tick the months off, oldest first.</p></div>
    <div class="actions"><button class="btn" data-pay>Record payment</button><button class="btn primary" data-bill>Bill ${MONTHS[nowM() - 1]}</button></div></div>
    <div class="toolbar"><select data-year aria-label="Year"></select>
      <select data-show aria-label="Show"><option value="active">Active retainers</option><option value="all">Everyone this year</option><option value="cancelled">Cancelled</option></select>
      <span class="count"></span></div>
    <div class="legend-row"><span><i class="dot s-rec"></i>Received</span><span><i class="dot s-not_rec"></i>Not received</span><span><i class="dot s-na"></i>N/A</span><span><i class="dot s-up"></i>Not due yet</span></div>
    <div class="card rgrid"><p class="empty">Loading…</p></div>`;
  $('[data-pay]', main).onclick = () => editRecord(CFG.transactions, {}, { type: 'payment' });
  $('[data-bill]', main).onclick = () => billModal(nowY(), nowM(), () => retainersView(year));
  const d = await A('/retainers?year=' + year);
  const ys = $('[data-year]', main);
  ys.innerHTML = d.years.map(y => `<option value="${y}"${y === year ? ' selected' : ''}>${y}</option>`).join('');
  ys.onchange = () => { location.hash = 'retainers/' + ys.value; };
  const sh = $('[data-show]', main); sh.value = show;
  const draw = () => {
    const mode = sh.value; sessionStorage.setItem('ret_show', mode);
    const allNA = (c) => c.months.every(m => m.status === 'na');
    const list = d.clients.filter(c => mode === 'all' ? true : mode === 'active' ? c.retainer_active && c.billing === 'retainer' && !allNA(c) : !(c.retainer_active && c.billing === 'retainer'));
    $('.count', main).textContent = `${list.length} client${list.length === 1 ? '' : 's'}`;
    const card = $('.rgrid', main);
    if (!list.length) { card.innerHTML = `<p class="empty">No retainers to show for ${year}.</p>`; return; }
    const nm = year === nowY() ? nowM() : 0;
    const recCount = (i) => list.filter(c => (c.months[i] || {}).status === 'rec').length;
    const dueCount = (i) => list.filter(c => ['rec', 'not_rec'].includes((c.months[i] || {}).status)).length;
    card.innerHTML = `<table><thead><tr><th>Client</th>${MONTHS.map((m, i) => `<th class="${i + 1 === nm ? 'now' : ''}">${m}</th>`).join('')}</tr></thead>
      <tbody>${list.map(c => `<tr class="${c.retainer_active && c.billing === 'retainer' ? '' : 'off'}"><td><a href="#client/${c.client_id || c.id}" style="color:inherit;text-decoration:none"><strong>${esc(c.name)}</strong></a>${c.billing !== 'retainer' ? '<div class="fee">Once-off now</div>' : !c.retainer_active ? '<div class="fee">Cancelled</div>' : ''}</td>
        ${c.months.map(m => `<td class="${m.month === nm ? 'now' : ''}">${cellHTML(m, year)}</td>`).join('')}</tr>`).join('')}</tbody>
      <tfoot><tr class="static"><td style="font-size:12px;color:var(--muted);font-weight:600">Received</td>${MONTHS.map((m, i) => `<td style="font-size:12px;color:var(--muted)" class="${i + 1 === nm ? 'now' : ''}">${dueCount(i) ? `${recCount(i)}/${dueCount(i)}` : ''}</td>`).join('')}</tr></tfoot></table>`;
    const nowTh = card.querySelector('th.now'); if (nowTh && card.scrollWidth > card.clientWidth) card.scrollLeft = Math.max(0, nowTh.offsetLeft - card.clientWidth / 2);
    wireCells(card, (b) => { const row = b.closest('tr').querySelector('strong').textContent; const i = [...b.closest('tr').children].indexOf(b.parentElement) - 1; return `${row} · ${MONTHS[i]} ${year}`; }, () => retainersView(year));
  };
  sh.onchange = draw; draw();
}

/* ================= month-end billing ================= */
async function billModal(year, month, after) {
  const body = document.createElement('div');
  const yrs = [year - 1, year, year + 1];
  body.innerHTML = `<p class="muted" style="margin:0 0 12px">Type what each retainer owes for the month. It's added to their balance and the month shows <b>Not rec</b> until they pay. Leave a box empty to skip someone.</p>
    <div style="display:flex;gap:8px;margin-bottom:12px;flex-wrap:wrap"><select data-bm aria-label="Month">${MONTHS.map((m, i) => `<option value="${i + 1}"${i + 1 === month ? ' selected' : ''}>${m}</option>`).join('')}</select>
    <select data-by aria-label="Year">${yrs.map(y => `<option${y === year ? ' selected' : ''}>${y}</option>`).join('')}</select>
    <button type="button" class="btn sm" data-same style="margin-left:auto">Fill in last amounts</button></div>
    <div class="bill-list"><p class="empty">Loading…</p></div>`;
  const foot = document.createElement('div');
  foot.style.cssText = 'display:flex;align-items:center;gap:10px;width:100%';
  foot.innerHTML = `<span class="muted" data-tot style="margin-right:auto"></span><button type="button" class="btn" data-cancel>Cancel</button><button type="button" class="btn primary" data-save>Save bills</button>`;
  const M = modal({ title: 'Bill retainers', body, foot, wide: true });
  $('[data-cancel]', foot).onclick = M.close;
  let rows = [];
  const inputs = () => [...body.querySelectorAll('input[data-c]')];
  const total = () => { const t = inputs().reduce((a, i) => a + (Number(i.value) || 0), 0); const n = inputs().filter(i => Number(i.value) > 0).length; $('[data-tot]', foot).textContent = `${n} client${n === 1 ? '' : 's'} · ${money(t)}`; };
  const load = async () => {
    const y = Number($('[data-by]', body).value), m = Number($('[data-bm]', body).value);
    $('.bill-list', body).innerHTML = '<p class="empty">Loading…</p>';
    rows = await A(`/retainers/bill?year=${y}&month=${m}`);
    $('.bill-list', body).innerHTML = rows.length ? `<div class="table-wrap"><table class="t"><thead><tr><th>Client</th><th class="money">Last bill</th><th class="money">${MONTHS[m - 1]} ${y} (R)</th></tr></thead><tbody>${rows.map(r => `<tr class="static">
      <td><strong>${esc(r.name)}</strong>${r.status === 'rec' ? ' <span class="pill good">Paid</span>' : ''}</td>
      <td class="money muted">${num(r.last_amount) ? money(r.last_amount) : '–'}</td>
      <td class="money"><input data-c="${r.client_id}" data-last="${num(r.last_amount)}" inputmode="decimal" placeholder="0" value="${num(r.amount) ? num(r.amount) : ''}" aria-label="${esc(r.name)} amount" style="width:110px;text-align:right"></td></tr>`).join('')}</tbody></table></div>`
      : '<p class="empty">No active retainers for this month.</p>';
    inputs().forEach(i => i.addEventListener('input', total)); total();
    inputs()[0]?.focus();
  };
  $('[data-bm]', body).onchange = load; $('[data-by]', body).onchange = load;
  $('[data-same]', body).onclick = () => { inputs().forEach(i => { if (!i.value && Number(i.dataset.last)) i.value = i.dataset.last; }); total(); };
  $('[data-save]', foot).onclick = async (e) => {
    const y = Number($('[data-by]', body).value), m = Number($('[data-bm]', body).value);
    const items = inputs().map(i => {
      const r = rows.find(x => String(x.client_id) === i.dataset.c);
      const v = i.value.trim().replace(/[^0-9.]/g, '');
      if (v === '' && !num(r.amount)) return null;          // left empty and never billed: skip
      return { client_id: Number(i.dataset.c), amount: v === '' ? 0 : Number(v) };
    }).filter(Boolean);
    e.target.disabled = true;
    try { const r = await A('/retainers/bill', { method: 'POST', body: { year: y, month: m, items } }); M.close(); bust(); toast(`Billed ${r.n} client${r.n === 1 ? '' : 's'} for ${MONTHS[m - 1]} · ${money(r.total)}`); after && after(); }
    catch (err) { toast(err.message, true); e.target.disabled = false; }
  };
  load();
}

/* ================= debtors ================= */
async function debtorsView() {
  const main = $('#main');
  main.innerHTML = `<div class="page-head"><div><h1>Debtors</h1><p class="sub">Who owes you. Recording a payment reduces it straight away.</p></div><div class="actions"><button class="btn primary" data-pay>Record payment</button></div></div><div class="stat-grid"></div>
    <div class="toolbar"><input type="search" placeholder="Search clients" aria-label="Search"><select data-type aria-label="Type"><option value="">All debtors</option><option value="retainer">Retainer clients</option><option value="once_off">Once-off clients</option><option value="credit">In credit</option><option value="paid">Paid up (R0)</option></select><span class="count"></span></div>
    <div class="card table-wrap"><p class="empty">Loading…</p></div>`;
  $('[data-pay]', main).onclick = () => editRecord(CFG.transactions, {}, { type: 'payment' });
  const all = await A('/debtors');
  const owing = all.filter(r => num(r.balance) > 0);
  const activeRet = (r) => r.billing === 'retainer' && r.retainer_active;
  const S = (k, rows = owing) => rows.reduce((a, r) => a + num(r[k]), 0);
  const credit = all.filter(r => num(r.balance) < 0);
  $('.stat-grid', main).innerHTML = [
    ['', 'Total owed to you', money(S('balance')), `${owing.length} clients`, true],
    ['retainer', 'Retainer clients', money(S('balance', owing.filter(r => r.billing === 'retainer'))), `${owing.filter(r => r.billing === 'retainer').length} owe you`],
    ['once_off', 'Once-off clients', money(S('balance', owing.filter(r => r.billing !== 'retainer'))), `${owing.filter(r => r.billing !== 'retainer').length} owe you`],
    ['credit', 'In credit', money(-S('balance', credit)), `${credit.length} paid ahead`],
  ].map(([f, l, v, n, bad]) => `<button type="button" class="card kpi pick ${bad ? 'alert' : ''}" data-f="${f}" aria-label="Show ${l.toLowerCase()}"><div class="k-label">${l}</div><div class="k-val">${v}</div><div class="k-note">${n} <span class="go">· show →</span></div></button>`).join('');
  const tb = $('.toolbar', main);
  main.querySelectorAll('.kpi.pick').forEach(c => c.onclick = () => {
    $('[data-type]', tb).value = c.dataset.f; $('input', tb).value = ''; draw();
    $('.card.table-wrap', main).scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
  const draw = () => {
    const qv = $('input', tb).value.trim().toLowerCase(), ty = $('[data-type]', tb).value;
    main.querySelectorAll('.kpi.pick').forEach(c => c.classList.toggle('on', c.dataset.f === ty));
    const rows = all.filter(r => (!qv || r.name.toLowerCase().includes(qv))
      && (ty === 'paid' ? num(r.balance) === 0 : num(r.balance) !== 0 || activeRet(r))   // active retainers always stay on the list
      && (!ty || ty === 'paid' || (ty === 'credit' ? num(r.balance) < 0 : ty === 'retainer' ? r.billing === 'retainer' && (num(r.balance) > 0 || activeRet(r)) : r.billing !== 'retainer' && num(r.balance) > 0)));
    $('.count', tb).textContent = ty === 'paid' ? `${rows.length} paid up` : `${rows.filter(r => num(r.balance) > 0).length} owing · ${rows.filter(r => !num(r.balance)).length} paid up`;
    const card = $('.card.table-wrap', main);
    if (!rows.length) { card.innerHTML = `<p class="empty">${ty === 'paid' ? 'No paid-up clients yet.' : 'Nobody here owes you anything.'}</p>`; return; }
    card.innerHTML = `<table class="t"><thead><tr><th>Client</th><th>Unpaid months</th><th>Last payment</th><th class="money">Total owed</th><th></th></tr></thead>
      <tbody>${rows.map(r => {
        const wa = waNum(r.phone);
        const msg = `Hi ${r.name}, a friendly reminder from The House of Services that your account has ${money(r.balance)} outstanding${r.unpaid_months ? ` (${r.unpaid_months})` : ''}. Thank you!`;
        return `<tr data-id="${r.id}" tabindex="0"><td><strong>${esc(r.name)}</strong><div class="muted" style="font-size:12px">${r.billing === 'retainer' ? 'Retainer' + (r.retainer_active ? '' : ' (cancelled)') : 'Once-off'}</div></td>
          <td style="max-width:260px;font-size:13px" class="${r.unpaid_months ? 'neg' : 'muted'}">${esc(r.unpaid_months || '–')}</td>
          <td>${dt(r.last_paid)}</td>
          <td class="money">${!num(r.balance) ? '<span class="pill good">Paid up</span>' : `<strong class="${num(r.balance) < 0 ? 'pos' : ''}">${num(r.balance) < 0 ? 'In credit ' + money(-r.balance) : money(r.balance)}</strong>`}</td>
          <td style="white-space:nowrap"><button class="btn sm" data-bal="${r.id}">Edit</button> ${num(r.balance) > 0 ? `<button class="btn sm" data-paid="${r.id}">Paid</button> ` : ''}${wa && num(r.balance) > 0 ? `<a class="btn sm" target="_blank" rel="noopener" onclick="event.stopPropagation()" href="https://wa.me/${wa}?text=${encodeURIComponent(msg)}">Remind</a>` : ''}</td></tr>`; }).join('')}</tbody>
      <tfoot><tr class="static"><td colspan="3">Total</td><td class="money">${money(S('balance', rows))}</td><td></td></tr></tfoot></table>`;
    card.querySelectorAll('tbody tr').forEach(tr => { tr.onclick = () => location.hash = 'client/' + tr.dataset.id; tr.onkeydown = e => { if (e.key === 'Enter') tr.onclick(); }; });
    card.querySelectorAll('[data-bal]').forEach(b => b.onclick = (e) => { e.stopPropagation(); editBalance(all.find(x => String(x.id) === b.dataset.bal), debtorsView); });
    card.querySelectorAll('[data-paid]').forEach(b => b.onclick = (e) => { e.stopPropagation(); const r = all.find(x => String(x.id) === b.dataset.paid); payFor(r.id, num(r.balance)); });
  };
  tb.addEventListener('input', draw); tb.addEventListener('change', draw); draw();
}

// Correct a balance in one step: saves the difference as an adjustment so the history stays intact.
function editBalance(r, after) {
  const cur = num(r.balance);
  const body = document.createElement('form');
  body.innerHTML = `<p style="margin:0 0 14px">Balance now: <strong>${money(cur)}</strong></p>
    <label for="nb" style="display:block;font-weight:600;margin-bottom:6px">Correct balance (R)</label>
    <input id="nb" inputmode="decimal" value="${cur}" style="width:100%">
    <label for="nr" style="display:block;font-weight:600;margin:14px 0 6px">Note <span class="muted" style="font-weight:400">(optional)</span></label>
    <input id="nr" placeholder="For example: matched to my sheet" style="width:100%">
    <p class="muted" data-diff style="margin:12px 0 0;font-size:13px"></p>`;
  const foot = document.createElement('div');
  foot.style.cssText = 'display:flex;gap:10px;justify-content:flex-end;width:100%';
  foot.innerHTML = `<button type="button" class="btn" data-x>Cancel</button><button type="button" class="btn primary" data-ok>Save balance</button>`;
  const M = modal({ title: 'Edit balance · ' + r.name, body, foot });
  const nb = $('#nb', body), diff = () => (Number(String(nb.value).replace(/[^0-9.\-]/g, '')) || 0) - cur;
  const show = () => { const d = diff(); $('[data-diff]', body).textContent = !d ? 'No change.' : d > 0 ? `Adds ${money(d)} as an amount owed.` : `Takes off ${money(-d)} as a credit.`; };
  nb.addEventListener('input', show); show(); setTimeout(() => nb.select(), 40);
  $('[data-x]', foot).onclick = M.close;
  const save = async () => {
    const d = Math.round(diff() * 100) / 100;
    if (!d) return M.close();
    try {
      await A('/transactions', { method: 'POST', body: { type: d > 0 ? 'charge' : 'credit', client_id: r.id, amount: Math.abs(d), tx_date: todayISO(), description: 'Balance adjustment' + ($('#nr', body).value.trim() ? ': ' + $('#nr', body).value.trim() : ''), allocate: false } });
      M.close(); bust(); toast(`${r.name} now owes ${money(cur + d)}`); after && after();
    } catch (err) { toast(err.message, true); }
  };
  $('[data-ok]', foot).onclick = save;
  body.addEventListener('submit', (e) => { e.preventDefault(); save(); });
}

/* ================= client page ================= */
async function clientView(id) {
  const main = $('#main');
  main.innerHTML = '<p class="empty">Loading…</p>';
  const d = await A(`/clients/${id}/statement`);
  const c = d.client;
  const wa = waNum(c.phone);
  const bal = num(c.balance);
  const received = d.transactions.filter(t => t.type === 'payment').reduce((a, t) => a + num(t.amount), 0);
  const unpaid = d.months.filter(m => m.status === 'not_rec').length;
  const years = [...new Set(d.months.map(m => m.year))].sort((a, b) => b - a);
  const mini = (title, rows, head, row, empty, addBtn) => `<div class="card section"><div class="card-h"><h2>${title}</h2>${addBtn || ''}</div>${rows.length ? `<div class="table-wrap"><table class="t"><thead><tr>${head}</tr></thead><tbody>${rows.map(row).join('')}</tbody></table></div>` : `<p class="empty" style="padding:14px 18px 20px;text-align:left">${empty}</p>`}</div>`;
  main.innerHTML = `<a class="back" href="#clients">← All clients</a>
    <div class="page-head"><div><h1>${esc(c.name)}</h1><div class="info-row">${c.billing === 'retainer' ? `<button class="tog ${c.retainer_active ? 'on' : 'off'}" data-toggle>${c.retainer_active ? 'Active retainer' : 'Cancelled retainer'}</button>` : '<span class="pill mute">Once-off</span>'}${c.contact_person ? `<span>${esc(c.contact_person)}</span>` : ''}${c.phone ? `<span>${esc(c.phone)}</span>` : ''}${c.email ? `<a href="mailto:${esc(c.email)}">${esc(c.email)}</a>` : ''}</div></div>
      <div class="actions">${wa ? `<a class="btn" target="_blank" rel="noopener" href="https://wa.me/${wa}">WhatsApp</a>` : ''}<button class="btn" data-edit>Edit client</button><button class="btn" data-bal>Edit balance</button><button class="btn" data-owe>Add amount owed</button><button class="btn primary" data-pay>Record payment</button></div></div>
    <div class="stat-grid">
      <div class="card kpi ${bal > 0 ? 'alert' : ''}"><div class="k-label">${bal < 0 ? 'In credit' : 'Balance owing'}</div><div class="k-val">${money(Math.abs(bal))}</div></div>
      <div class="card kpi"><div class="k-label">Client type</div><div class="k-val" style="font-size:22px">${c.billing === 'retainer' ? 'Retainer' : 'Once-off'}</div><div class="k-note">${c.billing === 'retainer' && !c.retainer_active ? 'Cancelled' : ''}</div></div>
      <div class="card kpi"><div class="k-label">Unpaid months</div><div class="k-val">${unpaid}</div></div>
      <div class="card kpi"><div class="k-label">Total received</div><div class="k-val">${money(received)}</div><div class="k-note">All recorded payments</div></div>
    </div>
    ${c.notes ? `<div class="card" style="padding:14px 18px;white-space:pre-wrap;color:var(--ink-2)">${esc(c.notes)}</div>` : ''}
    ${years.length ? `<div class="card section" id="strip"><div class="card-h"><h2>Retainer months</h2><span class="muted" style="font-size:13px">Click a month to change it</span></div>
      <div class="ystrip"><span></span>${MONTHS.map(m => `<span class="ml">${m}</span>`).join('')}</div>
      ${years.map(y => `<div class="ystrip"><span class="yl">${y}</span>${Array.from({ length: 12 }, (_, i) => { const m = d.months.find(x => x.year === y && x.month === i + 1); return m ? cellHTML(m, y) : '<span></span>'; }).join('')}</div>`).join('')}<div style="height:10px"></div></div>` : ''}
    ${mini('Transactions', d.transactions, '<th>Date</th><th>Type</th><th>Details</th><th class="money">Amount</th>',
      t => `<tr data-t="${t.id}" tabindex="0"><td>${dt(t.tx_date)}</td><td>${txPill(t.type)}</td><td>${esc(t.description || '')}${t.months ? `<div class="muted" style="font-size:13px">Paid: ${esc(t.months)}</div>` : ''}${t.billed_for ? `<div class="muted" style="font-size:13px">Bill for ${esc(t.billed_for)}</div>` : ''}</td><td class="money ${t.type === 'payment' ? 'tx-in' : ''}">${t.type === 'payment' ? '+' : ''}${money(t.amount)}</td></tr>`,
      'Nothing recorded yet.')}
    ${mini('Contracts', d.contracts, '<th>Contract</th><th>Type</th><th>Dates</th><th>Status</th><th class="money">Value</th>',
      k => `<tr data-k="${k.id}" tabindex="0"><td><strong>${esc(k.title)}</strong></td><td>${pill(k.kind)}</td><td>${dt(k.start_date)} to ${dt(k.end_date)}</td><td>${pill(k.status)}</td><td class="money">${money(k.value)}</td></tr>`,
      'No contracts yet.', '<button data-addk>Add contract</button>')}`;
  $('[data-edit]', main).onclick = () => editRecord(CFG.clients, c);
  $('[data-pay]', main).onclick = () => payFor(c.id, 0);
  $('[data-owe]', main).onclick = () => editRecord(CFG.transactions, {}, { type: 'charge', client_id: c.id });
  $('[data-bal]', main).onclick = () => editBalance({ id: c.id, name: c.name, balance: c.balance }, () => clientView(id));
  $('[data-addk]', main).onclick = () => contractForm({ client_id: c.id });
  const tg = $('[data-toggle]', main); if (tg) tg.onclick = () => toggleRetainer(c.id);
  main.querySelectorAll('[data-t]').forEach(tr => tr.onclick = () => editRecord(CFG.transactions, d.transactions.find(t => String(t.id) === tr.dataset.t)));
  main.querySelectorAll('[data-k]').forEach(tr => tr.onclick = () => contractForm(d.contracts.find(k => String(k.id) === tr.dataset.k)));
  const strip = $('#strip', main);
  if (strip) wireCells(strip, (b) => { const row = b.parentElement; const y = row.querySelector('.yl').textContent; const i = [...row.children].indexOf(b) - 1; return `${MONTHS[i]} ${y}`; }, () => clientView(id));
}

/* ================= dashboard ================= */
async function dashboardView() {
  const main = $('#main');
  const now = new Date();
  main.innerHTML = `<div class="page-head"><div><h1>Dashboard</h1><p class="sub">${MONTHS[now.getMonth()]} ${now.getFullYear()} at a glance</p></div><div class="actions"><button class="btn" data-out>Money out</button><button class="btn" data-bill>Bill ${MONTHS[now.getMonth()]}</button><button class="btn primary" data-pay>Money in</button></div></div><p class="empty">Loading…</p>`;
  $('[data-bill]', main).onclick = () => billModal(now.getFullYear(), now.getMonth() + 1, dashboardView);
  $('[data-out]', main).onclick = () => editRecord(CFG.transactions, {}, { type: 'expense' });
  $('[data-pay]', main).onclick = () => editRecord(CFG.transactions, {}, { type: 'payment' });
  const d = await A('/dashboard');
  const K = d.kpis;
  const diff = K.incomeMonth - K.incomeLast;
  const tile = (l, v, n, href, alert) => `<a class="card kpi ${alert ? 'alert' : ''}" href="${href}"><div class="k-label">${l}</div><div class="k-val">${v}</div><div class="k-note">${n}</div></a>`;
  $('.empty', main).outerHTML = `
    <div class="kpis">
      ${tile('Money in this month', money(K.incomeMonth), K.incomeLast ? `${diff >= 0 ? '▲' : '▼'} ${money(Math.abs(diff))} vs last month` : 'Payments received', '#transactions')}
      ${tile('Money out this month', money(K.outMonth), 'Ads, Shopify, printing and so on', '#transactions')}
      ${tile('Bank total', money(K.bank), 'Running total from your bank book', '#transactions', K.bank < 0)}
      ${tile('Billed this month', money(K.billedMonth), 'Amounts owed added this month', '#retainers')}
      ${tile('Owed to you', money(K.outstanding), 'All clients', '#debtors', K.outstanding > 0)}
      ${tile('Billed, not received', money(K.notRecAmt), `${K.notRecCount} retainer month${K.notRecCount === 1 ? '' : 's'} waiting`, '#retainers')}
      ${tile('Active retainers', K.activeRet, K.unbilled ? `${K.unbilled} not billed for ${MONTHS[now.getMonth()]} yet` : 'Retainer clients', '#retainers')}
      ${tile('New leads', K.newLeads, 'From the website, not yet contacted', '#leads')}
    </div>
    <div class="card chart-card">
      <div class="card-h"><h2>Money in and out, last 12 months</h2><div style="display:flex;gap:16px;align-items:center"><div class="legend"><span><i style="background:var(--income)"></i>In</span><span><i style="background:var(--expense)"></i>Out</span></div><button data-tbl>Show table</button></div></div>
      <div class="chart" id="chart"></div>
      <div class="table-wrap" id="chartTable" hidden><table class="t"><thead><tr><th>Month</th><th class="money">In</th><th class="money">Out</th><th class="money">Net</th><th class="money">Billed</th></tr></thead>
        <tbody>${d.series.map(s => `<tr class="static"><td>${s.label}</td><td class="money">${money(s.income)}</td><td class="money">${money(s.out)}</td><td class="money ${num(s.income) - num(s.out) < 0 ? 'neg' : ''}">${money(num(s.income) - num(s.out))}</td><td class="money">${money(s.billed)}</td></tr>`).join('')}</tbody></table></div>
    </div>
    <div class="dash-grid">
      <div class="card"><div class="card-h"><h2>Biggest balances</h2><a href="#debtors">All debtors</a></div>
        ${d.topDebtors.length ? `<ul class="list">${d.topDebtors.map(t => `<li><div><a href="#client/${t.client_id}" style="color:inherit;font-weight:600;text-decoration:none">${esc(t.client_name)}</a><div class="sub">${t.billing === 'retainer' ? 'Retainer' : 'Once-off'}</div></div><div><strong>${money(t.balance)}</strong></div></li>`).join('')}</ul>` : '<p class="empty">Nobody owes you anything right now.</p>'}</div>
      <div class="card"><div class="card-h"><h2>Contracts ending soon</h2><a href="#contracts">All contracts</a></div>
        ${d.ending.length ? `<ul class="list">${d.ending.map(k => `<li><div><strong>${esc(k.client_name)}</strong><div class="sub">${esc(k.title)}</div></div><div><span class="neg">${dt(k.end_date)}</span><div class="sub">${money(k.value)}${k.kind === 'retainer' ? ' /mo' : ''}</div></div></li>`).join('')}</ul>` : '<p class="empty">No contracts end in the next 45 days.</p>'}</div>
      <div class="card"><div class="card-h"><h2>Latest payments</h2><a href="#transactions">All transactions</a></div>
        ${d.recentPayments.length ? `<ul class="list">${d.recentPayments.map(p => `<li><div><strong>${esc(p.client_name)}</strong><div class="sub">${dt(p.paid_on)}${p.description ? ' · ' + esc(p.description) : ''}</div></div><div class="pos"><strong>${money(p.amount)}</strong></div></li>`).join('')}</ul>` : '<p class="empty">No payments recorded yet.</p>'}</div>
    </div>`;
  $('[data-tbl]', main).onclick = (e) => { const t = $('#chartTable'); t.hidden = !t.hidden; $('#chart').hidden = !t.hidden; e.target.textContent = t.hidden ? 'Show table' : 'Show chart'; };
  drawChart($('#chart'), d.series);
}

function drawChart(el, series) {
  const W = Math.max(el.clientWidth - 36, 320), H = 260, padL = 58, padB = 28, padT = 10;
  const max = Math.max(1, ...series.flatMap(s => [num(s.income), num(s.out)]));
  const step = niceStep(max / 4), top = Math.ceil(max / step) * step;
  const y = (v) => padT + (H - padT - padB) * (1 - v / top);
  const band = (W - padL) / series.length, bw = Math.min(18, (band - 10) / 2);
  let g = '';
  for (let v = 0; v <= top + 0.001; v += step) g += `<line x1="${padL}" x2="${W}" y1="${y(v)}" y2="${y(v)}" stroke="${v ? '#eef0f4' : '#c9d0db'}"/><text x="${padL - 8}" y="${y(v) + 4}" text-anchor="end" font-size="11" fill="#6b7690">${moneyShort(v)}</text>`;
  const bar = (x, v, color) => { const h = y(0) - y(v); if (h <= 0) return ''; const r = Math.min(4, h); return `<path d="M${x},${y(0)} V${y(v) + r} Q${x},${y(v)} ${x + r},${y(v)} H${x + bw - r} Q${x + bw},${y(v)} ${x + bw},${y(v) + r} V${y(0)} Z" fill="${color}"/>`; };
  series.forEach((s, i) => {
    const cx = padL + band * i + band / 2;
    g += bar(cx - bw - 1, num(s.income), 'var(--income)') + bar(cx + 1, num(s.out), 'var(--expense)');
    g += `<text x="${cx}" y="${H - 8}" text-anchor="middle" font-size="11" fill="#6b7690">${s.label.split(' ')[0]}</text>`;
    g += `<rect class="hit" data-i="${i}" x="${padL + band * i}" y="${padT}" width="${band}" height="${H - padT - padB}" fill="transparent"/>`;
  });
  el.innerHTML = `<svg viewBox="0 0 ${W} ${H}" role="img" aria-label="Bar chart of money in and out for the last 12 months">${g}</svg><div class="tip" hidden></div>`;
  const tip = $('.tip', el), svg = $('svg', el);
  svg.querySelectorAll('.hit').forEach(r => {
    r.addEventListener('mouseenter', () => {
      const s = series[r.dataset.i];
      const bb = r.getBoundingClientRect(), eb = el.getBoundingClientRect();
      tip.innerHTML = `<b>${s.label}</b><span>In <em style="font-style:normal">${money(s.income)}</em></span><span>Out <em style="font-style:normal">${money(s.out)}</em></span><span>Net <em style="font-style:normal">${money(num(s.income) - num(s.out))}</em></span>`;
      tip.hidden = false;
      tip.style.left = Math.min(Math.max(bb.left - eb.left + bb.width / 2, 90), eb.width - 90) + 'px';
      tip.style.top = (y(Math.max(num(s.income), num(s.out))) * (svg.getBoundingClientRect().height / H) + 4) + 'px';
      r.setAttribute('fill', 'rgba(11,19,32,.04)');
    });
    r.addEventListener('mouseleave', () => { tip.hidden = true; r.setAttribute('fill', 'transparent'); });
  });
}
function niceStep(x) { const p = Math.pow(10, Math.floor(Math.log10(x || 1))); const n = x / p; return (n <= 1 ? 1 : n <= 2 ? 2 : n <= 5 ? 5 : 10) * p; }

/* ================= settings ================= */
async function settingsView() {
  const s = await A('/settings');
  const fields = [
    { k: 'business_name', l: 'Business name', full: true }, { k: 'phone', l: 'Phone' }, { k: 'email', l: 'Email', t: 'email' },
    { k: 'address', l: 'Address', t: 'textarea', hint: 'Shown on contracts' },
    { k: 'reg_no', l: 'Company registration number', hint: 'Shown on contracts' },
    { k: 'signatory', l: 'Who signs contracts for you', hint: 'Name on the signature page' },
    { k: 'signatory_position', l: 'Their position' },
    { k: 'bank_details', l: 'Banking details', t: 'textarea', hint: 'For statements and payment reminders' },
  ];
  $('#main').innerHTML = `<div class="page-head"><div><h1>Settings</h1><p class="sub">Your business details.</p></div></div>
    <form class="card fgrid" style="padding:22px;max-width:760px" id="setForm">${(await Promise.all(fields.map(f => fieldHTML(f, s[f.k])))).join('')}
    <div class="full"><button class="btn primary" type="submit">Save settings</button></div></form>`;
  $('#setForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    try { await A('/settings', { method: 'PUT', body: { ...s, ...readForm(e.target, fields) } }); toast('Settings saved'); } catch (err) { toast(err.message, true); }
  });
  const team = document.createElement('div'); $('#main').appendChild(team); teamSection(team);
}

/* ================= router ================= */
async function route() {
  if (!ME) return;   // not logged in yet
  clearInterval(window.__tick);
  let h = location.hash.slice(1) || homeView();
  if (!isOwner() && !allowedViews().includes(h.split('/')[0])) { h = homeView(); history.replaceState(null, '', '#' + h); }
  const [view, arg] = h.split('/');
  $('#app').classList.remove('menu');
  document.querySelectorAll('.side a.nav').forEach(a => a.classList.toggle('active', a.dataset.v === (view === 'client' ? 'clients' : view)));
  try {
    if (view === 'dashboard') await dashboardView();
    else if (view === 'retainers') await retainersView(arg);
    else if (view === 'debtors') await debtorsView();
    else if (view === 'time') await timeView();
    else if (view === 'client') await clientView(arg);
    else if (view === 'settings') await settingsView();
    else if (CFG[view]) await listView(CFG[view]);
    else location.hash = 'dashboard';
  } catch (e) { if (token) $('#main').innerHTML = `<p class="empty">${esc(e.message)}</p>`; }
}
addEventListener('hashchange', route);
let resizeT; addEventListener('resize', () => { clearTimeout(resizeT); resizeT = setTimeout(() => { if ((location.hash || '#dashboard') === '#dashboard') route(); }, 250); });

async function start() {
  $('#login').hidden = true; $('#app').hidden = false;
  try { ME = await A('/me'); } catch { return; }
  document.body.classList.toggle('limited', !isOwner());
  document.querySelectorAll('.side .nav').forEach(a => a.classList.toggle('allow', !isOwner() && allowedViews().includes(a.dataset.v)));
  $('#whoAmI').textContent = 'Logged in as ' + ME.name;
  refreshLeadBadge(); route();
}
token ? start() : showLogin();
})();
</script>
</body>
</html>
