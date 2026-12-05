Network topology and troubleshooting runbook
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>InfraMap — Network Topology & Troubleshooting Runbook</title>
<style>
:root{--bg:#f4f6f9;--pn:#fff;--ink:#15202c;--mut:#5d6c7c;--ln:#d6dde6;--acc:#0b7a75;--bad:#c0362c;--warn:#b86e00;--ok:#1f8a4c;--code:#0e1923;--ci:#c9e4e1;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d151d;--pn:#142029;--ink:#e5edf3;--mut:#8fa1b2;--ln:#243543;--acc:#3dc7bf;--bad:#ff7b6e;--warn:#f0b04f;--ok:#4cc98a;--code:#08111a}}
:root[data-theme="dark"]{--bg:#0d151d;--pn:#142029;--ink:#e5edf3;--mut:#8fa1b2;--ln:#243543;--acc:#3dc7bf;--bad:#ff7b6e;--warn:#f0b04f;--ok:#4cc98a;--code:#08111a}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:calc(60px + env(safe-area-inset-top,0px))}
body{margin:0;background:var(--bg);color:var(--ink);font:400 15.5px/1.55 system-ui,"Segoe UI",Roboto,Arial,sans-serif}
code,.mono{font-family:ui-monospace,"SF Mono",Consolas,monospace}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:10;background:var(--pn);border-bottom:1px solid var(--ln)}
.w{max-width:1100px;margin:0 auto;padding:0 18px}
header .w{display:flex;align-items:center;gap:16px;height:52px}
.logo{font-weight:800;font-size:19px;letter-spacing:-.02em;text-decoration:none;color:var(--ink)}.logo i{color:var(--acc);font-style:normal}
nav{display:flex;gap:2px;flex:1;overflow-x:auto}nav a{padding:6px 11px;border-radius:6px;color:var(--mut);text-decoration:none;font-size:14px;white-space:nowrap}nav a:hover{background:var(--bg);color:var(--ink)}
.tb{border:1px solid var(--ln);background:var(--pn);color:var(--ink);border-radius:6px;padding:4px 10px;font:inherit;font-size:13px;cursor:pointer}
.intro{padding:40px 0 18px}.intro h1{font-size:clamp(30px,5vw,46px);line-height:1.08;margin:0 0 10px;letter-spacing:-.025em}.intro p{margin:0;color:var(--mut);max-width:66ch}
section{padding:30px 0}h2{margin:0 0 4px;font-size:24px;letter-spacing:-.01em}.sub{margin:0 0 16px;color:var(--mut)}
.grid{display:grid;grid-template-columns:minmax(0,1.6fr) minmax(0,1fr);gap:16px}
.card{background:var(--pn);border:1px solid var(--ln);border-radius:10px;padding:16px}
svg{width:100%;height:auto;display:block}
.e{stroke:var(--ln);stroke-width:2.2}.e.v{stroke-dasharray:5 4;stroke:var(--acc)}.e.x{stroke:var(--bad);stroke-dasharray:3 5}
.n{cursor:pointer}.n rect{fill:var(--pn);stroke:var(--mut);stroke-width:1.6}.n text{fill:var(--ink);font:600 12px system-ui,sans-serif;text-anchor:middle;pointer-events:none}.n text.s{font-weight:400;font-size:10px;fill:var(--mut)}
.n.sel rect{stroke:var(--acc);stroke-width:3}.n.dn rect{stroke:var(--bad);fill:color-mix(in srgb,var(--bad) 14%,var(--pn))}.n.un rect{stroke:var(--warn);stroke-dasharray:4 3}
.n:focus-visible rect{stroke:var(--acc);stroke-width:3}
.leg{display:flex;flex-wrap:wrap;gap:6px 16px;font-size:12.5px;color:var(--mut);margin-top:8px}
.leg b{display:inline-block;width:11px;height:11px;border-radius:3px;border:2px solid;vertical-align:-1px;margin-right:5px}
h3{margin:0 0 6px;font-size:17px}.role{color:var(--mut);margin:0 0 10px;font-size:14px}
.btn{border:1px solid var(--ln);background:var(--pn);color:var(--ink);border-radius:8px;padding:7px 12px;font:inherit;font-size:14px;cursor:pointer}
.btn.p{background:var(--acc);border-color:var(--acc);color:#fff}.btn.d{border-color:var(--bad);color:var(--bad)}
.st{margin:10px 0;padding:9px 12px;border-radius:8px;font-size:14px;background:var(--bg);border:1px solid var(--ln)}
.cmd{display:flex;gap:8px;align-items:flex-start;background:var(--code);color:var(--ci);border-radius:8px;padding:8px 10px;margin:6px 0;font-size:12.5px}
.cmd code{flex:1;word-break:break-word;white-space:pre-wrap}.cmd button{background:none;border:1px solid rgba(255,255,255,.25);color:#cfe;border-radius:5px;font-size:11.5px;padding:2px 8px;cursor:pointer}
.row{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:14px;align-items:center}
.row input{flex:1;min-width:180px;padding:8px 12px;border:1px solid var(--ln);border-radius:8px;background:var(--pn);color:var(--ink);font:inherit}
.tabs button{border:1px solid var(--ln);background:var(--pn);color:var(--ink);padding:6px 12px;border-radius:999px;font:inherit;font-size:13.5px;cursor:pointer}.tabs button[aria-pressed=true]{background:var(--acc);border-color:var(--acc);color:#fff}
.bar{height:8px;background:var(--ln);border-radius:99px;overflow:hidden;flex:1;min-width:140px}.bar i{display:block;height:100%;width:0;background:var(--acc);transition:width .25s}
details{background:var(--pn);border:1px solid var(--ln);border-radius:10px;margin-bottom:10px}
summary{cursor:pointer;padding:12px 16px;font-weight:600;display:flex;justify-content:space-between;gap:10px}summary small{color:var(--mut);font-weight:400}
.steps{padding:0 16px 14px;margin:0;list-style:none}.steps li{padding:7px 0;border-top:1px solid var(--ln)}
.steps label{display:flex;gap:10px;cursor:pointer}.steps input{margin-top:5px;accent-color:var(--acc)}.steps input:checked+span{color:var(--mut);text-decoration:line-through}
.steps code{font-size:12.5px;background:var(--bg);padding:1px 6px;border-radius:4px}
.cg{display:grid;grid-template-columns:repeat(auto-fill,minmax(310px,1fr));gap:12px}.cg .card{padding:12px 14px}.cg h4{margin:0 0 2px;font-size:14.5px}.cg .t{font-size:11.5px;color:var(--acc);font-weight:700;text-transform:uppercase;letter-spacing:.05em}.cg p{margin:0 0 4px;color:var(--mut);font-size:13.5px}
footer{padding:26px 0;color:var(--mut);font-size:13.5px;border-top:1px solid var(--ln)}
@media (max-width:780px){.grid{grid-template-columns:1fr}}@media print{header,.row,.tb{display:none}}
</style>
</head>
<body>
<header><div class="w"><a class="logo" href="#top">Infra<i>Map</i></a>
<nav aria-label="Sections"><a href="#map">Topology</a><a href="#runbook">Runbook</a><a href="#cheats">Commands</a></nav>
<button class="tb" id="tog" type="button">Theme</button></div></header>
<main id="top"><div class="w">
<div class="intro"><h1>Network topology and troubleshooting runbook</h1>
<p>Click a device to see its role and the commands to check it. Fail a device to see what loses connectivity. Work through the layered runbook, and copy commands for Cisco, Palo Alto, FortiGate, Azure and Linux.</p></div>

<section id="map"><h2>Interactive topology</h2><p class="sub">A sample enterprise edge with HA firewalls, a core, a branch of access devices, and two VPN peers.</p>
<div class="grid"><div class="card">
<svg viewBox="0 0 700 420" role="group" aria-label="Network topology diagram. Devices are buttons." id="svg"></svg>
<div class="leg"><span><b style="border-color:var(--acc)"></b>Selected</span><span><b style="border-color:var(--bad)"></b>Failed</span><span><b style="border-color:var(--warn)"></b>Unreachable</span><span>Dashed teal line = VPN tunnel</span></div></div>
<div class="card" aria-live="polite"><h3 id="dn">Select a device</h3><p class="role" id="dr">Tap any node in the diagram.</p>
<div id="dact" hidden><button class="btn d" id="fail" type="button">Fail this device</button> <button class="btn" id="reset" type="button">Restore all</button></div>
<div class="st" id="stat">All devices healthy.</div><div id="dc"></div></div></div></section>

<section id="runbook"><h2>Troubleshooting runbook</h2><p class="sub">Bottom-up, one layer at a time. Progress is saved in this browser.</p>
<div class="row"><span class="mono" id="pt">0 / 0</span><div class="bar"><i id="pb"></i></div><button class="btn" id="rr" type="button">Reset checklist</button></div>
<div id="rb"></div></section>

<section id="cheats"><h2>Command cheat sheet</h2><p class="sub">Verify syntax against your software version before running on production devices.</p>
<div class="row"><input id="q" type="search" placeholder="Search commands, e.g. bgp, ike, session" aria-label="Search commands"><div class="tabs" id="tabs" role="group" aria-label="Vendor"></div></div>
<div class="cg" id="cg"></div></section>
</div>
<footer><div class="w">InfraMap · sample topology and commands for reference. Addresses use documentation ranges.</div></footer>
</main>
<script>
(function(){
var R=document.documentElement;
document.getElementById('tog').onclick=function(){var a=R.getAttribute('data-theme');var d=a?a==='dark':matchMedia('(prefers-color-scheme: dark)').matches;R.setAttribute('data-theme',d?'light':'dark')};
function el(t,c,x){var e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e}
function copy(t,b){var ok=function(){var o=b.textContent;b.textContent='Copied';setTimeout(function(){b.textContent=o},1200)};
var bad=function(){b.textContent='Select + copy';setTimeout(function(){b.textContent='Copy'},1800)};
try{navigator.clipboard.writeText(t).then(ok,bad)}catch(e){bad()}}
function cmdBox(t){var d=el('div','cmd');d.appendChild(el('code',0,t));var b=el('button',0,'Copy');b.type='button';b.onclick=function(){copy(t,b)};d.appendChild(b);return d}

/* ---------- topology ---------- */
var N={
INT:{x:350,y:34,l:'Internet',s:'Public network',r:'External network. Source of user, partner and attacker traffic.',c:['ping 203.0.113.1','traceroute 203.0.113.1','curl -vI https://app.example.com']},
ISP:{x:350,y:100,l:'ISP edge',s:'Router · BGP',r:'Provider handoff. Check link state, BGP session and advertised prefixes.',c:['show ip interface brief','show ip bgp summary','show ip route 0.0.0.0']},
FW1:{x:220,y:180,l:'Firewall A',s:'Active · HA',r:'Primary firewall. Policy, NAT, VPN termination and HA state.',c:['show high-availability state','show session all filter source 10.10.1.25','test security-policy-match source 10.10.1.25 destination 198.51.100.20 destination-port 443 protocol 6']},
FW2:{x:480,y:180,l:'Firewall B',s:'Passive · HA',r:'Standby firewall. Takes over when A fails if HA sync is healthy.',c:['show high-availability state','show high-availability link-monitoring','show system info']},
CORE:{x:350,y:268,l:'Core switch',s:'L3 · VLANs',r:'Inter-VLAN routing and uplinks to both firewalls.',c:['show vlan brief','show spanning-tree summary','show ip route','show interfaces status']},
ACC:{x:170,y:360,l:'Access switch',s:'Branch · PoE',r:'User ports, VLAN membership and PoE for wireless APs and phones.',c:['show interfaces status','show mac address-table','show power inline']},
SRV:{x:350,y:360,l:'Servers',s:'DC VLAN',r:'Application servers. Verify listener, local firewall and default gateway.',c:['ip a','ss -tulpn','curl -v http://localhost:8080/health']},
AP:{x:40,y:360,l:'Wi-Fi AP',s:'Guest + staff',r:'Wireless edge. Check uplink, SSID VLAN mapping and DHCP.',c:['show cdp neighbors','show interfaces trunk']},
AZ:{x:610,y:100,l:'Azure hub',s:'Site-to-site VPN',r:'Cloud hub VNet reached through an IPsec tunnel to the firewalls.',c:['az network vpn-connection show -g RG -n CONN --query connectionStatus','az network watcher test-ip-flow -g RG --vm VM --direction Inbound --protocol TCP --local 10.20.1.4:443 --remote 10.10.1.25:50000','az network nic show-effective-route-table -g RG -n NIC -o table']},
RU:{x:610,y:268,l:'Remote users',s:'Client VPN',r:'Roaming staff on SSL or IPsec client VPN terminating on the firewalls.',c:['show global-protect-gateway current-user','diagnose vpn ssl list','show vpn-sessiondb remote']}
};
var E=[['INT','ISP'],['ISP','FW1'],['ISP','FW2'],['FW1','FW2','h'],['FW1','CORE'],['FW2','CORE'],['CORE','ACC'],['CORE','SRV'],['ACC','AP'],['FW1','AZ','v'],['FW2','AZ','v'],['FW1','RU','v'],['FW2','RU','v']];
var svg=document.getElementById('svg'),NS='http://www.w3.org/2000/svg',failed={},sel=null,els={},eEls=[];
function s(t,a){var e=document.createElementNS(NS,t);for(var k in a)e.setAttribute(k,a[k]);return e}
E.forEach(function(e){var a=N[e[0]],b=N[e[1]];var l=s('line',{x1:a.x,y1:a.y,x2:b.x,y2:b.y,class:'e'+(e[2]==='v'?' v':'')});svg.appendChild(l);eEls.push(l)});
Object.keys(N).forEach(function(k){var n=N[k];var g=s('g',{class:'n',tabindex:0,role:'button','aria-label':n.l+', '+n.s});
g.appendChild(s('rect',{x:n.x-62,y:n.y-24,width:124,height:48,rx:9}));
var t1=s('text',{x:n.x,y:n.y-3});t1.textContent=n.l;var t2=s('text',{x:n.x,y:n.y+13,class:'s'});t2.textContent=n.s;g.appendChild(t1);g.appendChild(t2);
g.onclick=function(){pick(k)};g.onkeydown=function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();pick(k)}};svg.appendChild(g);els[k]=g});
function reach(){var seen={INT:1},q=['INT'];if(failed.INT){return{}}
while(q.length){var c=q.shift();E.forEach(function(e){var o=e[0]===c?e[1]:e[1]===c?e[0]:null;if(o&&!seen[o]&&!failed[o]&&!failed[c]){seen[o]=1;q.push(o)}})}return seen}
function paint(){var r=reach(),down=[],un=[];
Object.keys(N).forEach(function(k){var g=els[k];g.classList.toggle('sel',k===sel);g.classList.toggle('dn',!!failed[k]);var u=!failed[k]&&!r[k];g.classList.toggle('un',u);if(failed[k])down.push(N[k].l);else if(u)un.push(N[k].l)});
E.forEach(function(e,i){eEls[i].classList.toggle('x',!!(failed[e[0]]||failed[e[1]]))});
var st=document.getElementById('stat');
if(!down.length)st.textContent='All devices healthy.';
else if(!un.length)st.textContent='Failed: '+down.join(', ')+'. Redundancy absorbs it; no device lost reachability.';
else st.textContent='Failed: '+down.join(', ')+'. Unreachable: '+un.join(', ')+'.';
var f=document.getElementById('fail');if(sel){f.textContent=failed[sel]?'Restore '+N[sel].l:'Fail '+N[sel].l}}
function pick(k){sel=k;var n=N[k];document.getElementById('dn').textContent=n.l+' · '+n.s;document.getElementById('dr').textContent=n.r;
document.getElementById('dact').hidden=false;var c=document.getElementById('dc');c.textContent='';n.c.forEach(function(x){c.appendChild(cmdBox(x))});paint()}
document.getElementById('fail').onclick=function(){if(!sel)return;if(failed[sel])delete failed[sel];else failed[sel]=1;paint()};
document.getElementById('reset').onclick=function(){failed={};paint()};paint();

/* ---------- runbook ---------- */
var RB=[
['Layer 1 · Physical','Links, optics, cabling',['Interface is up/up and not err-disabled: <code>show interfaces status</code>','Check CRC, input errors and flaps in the counters','Verify optic light levels and cable; swap a known-good patch lead','Confirm power and PoE on the affected port']],
['Layer 2 · Data link','VLANs, STP, MAC learning',['Port is in the right access VLAN or trunk allows it: <code>show vlan brief</code>','Spanning tree has no unexpected root change or blocked port','Device MAC is learned on the expected port','Check for duplex mismatch and native VLAN mismatch']],
['Layer 3 · Network','Addressing, routing',['Host IP, mask and default gateway are correct','Gateway answers ping from the host','Route to the destination exists on every hop: <code>show ip route</code>','BGP/OSPF neighbours are established; no asymmetric path','Run traceroute and find the last responding hop']],
['Security · Firewall','Policy, NAT, sessions',['Find the matching security policy for source, destination, port','NAT rule applies and translated address is expected','Look for the live session and its drop reason','Verify zone, interface and routing on the firewall','Check HA state and that both peers have the same config']],
['VPN · Tunnels','IKE and IPsec',['Phase 1 / IKE SA is up on both peers','Phase 2 / IPsec SA is up; proxy IDs or selectors match','Pre-shared key, IKE version and proposals match','Routes and policy exist for both directions of the tunnel','Check NAT-T and that UDP 500/4500 are not blocked']],
['Cloud · Azure','VNet, NSG, UDR',['Peering is Connected both ways and gateway transit is set','Effective NSG rules allow the flow (IP flow verify)','Effective routes next hop points at the firewall/gateway','VPN Gateway connection status is Connected','Load Balancer / App Gateway health probes are healthy']],
['Application · Services','DNS, TLS, listeners',['Name resolves to the expected address: <code>dig name</code>','Port is listening on the server: <code>ss -tulpn</code>','TLS certificate is valid and the chain is complete','Check application logs and recent change records']]];
var KEY='inframap-checks',st={};
try{st=JSON.parse(localStorage.getItem(KEY)||'{}')}catch(e){st={}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(st))}catch(e){}}
var rb=document.getElementById('rb'),total=0;
RB.forEach(function(g,gi){var d=el('details');if(gi===0)d.open=true;var sm=el('summary');var a=el('span',0,g[0]);a.appendChild(document.createTextNode(' '));a.appendChild(el('small',0,g[1]));var cnt=el('small','mono');sm.appendChild(a);sm.appendChild(cnt);d.appendChild(sm);
var ul=el('ul','steps');g[2].forEach(function(t,i){total++;var id=gi+'-'+i,li=el('li'),lb=el('label'),cb=el('input');cb.type='checkbox';cb.checked=!!st[id];cb.dataset.g=gi;cb.id='c'+id;
cb.onchange=function(){if(cb.checked)st[id]=1;else delete st[id];save();upd()};var sp=el('span');sp.innerHTML=t;lb.appendChild(cb);lb.appendChild(sp);li.appendChild(lb);ul.appendChild(li)});
d.appendChild(ul);d._c=cnt;d._g=gi;rb.appendChild(d)});
function upd(){var done=0;[].forEach.call(rb.children,function(d){var cs=d.querySelectorAll('input'),n=0;cs.forEach(function(c){if(c.checked)n++});done+=n;d._c.textContent=n+'/'+cs.length});
document.getElementById('pt').textContent=done+' / '+total;document.getElementById('pb').style.width=(total?done/total*100:0)+'%'}
document.getElementById('rr').onclick=function(){st={};save();rb.querySelectorAll('input').forEach(function(c){c.checked=false});upd()};upd();

/* ---------- cheat sheet ---------- */
var C=[
['Cisco','Interface summary','show ip interface brief','Status and IP of every interface'],
['Cisco','Routing table','show ip route','Find the best path and next hop'],
['Cisco','BGP neighbours','show ip bgp summary','Session state and prefixes received'],
['Cisco','OSPF neighbours','show ip ospf neighbor','Adjacency state per interface'],
['Cisco','VLANs and trunks','show vlan brief\nshow interfaces trunk','VLAN membership and allowed VLANs'],
['Cisco','IKE and IPsec SAs','show crypto isakmp sa\nshow crypto ipsec sa','Phase 1 and phase 2 state (IOS and ASA)'],
['Cisco','ASA packet tracer','packet-tracer input inside tcp 10.10.1.25 50000 198.51.100.20 443','Walk a packet through ASA policy and NAT'],
['Cisco','ASA VPN sessions','show vpn-sessiondb remote','Active remote access sessions'],
['Palo Alto','Policy match test','test security-policy-match source 10.10.1.25 destination 198.51.100.20 destination-port 443 protocol 6','Which rule would match the flow'],
['Palo Alto','Find a session','show session all filter source 10.10.1.25 destination 198.51.100.20','Live sessions, NAT and state'],
['Palo Alto','IKE gateways','show vpn ike-sa','Phase 1 status'],
['Palo Alto','IPsec tunnels','show vpn ipsec-sa','Phase 2 status'],
['Palo Alto','Routing table','show routing route','Virtual router routes'],
['Palo Alto','HA state','show high-availability state','Active/passive status and sync'],
['FortiGate','Sniffer','diagnose sniffer packet any "host 10.10.1.25 and port 443" 4 0 l','Capture packets with interface names'],
['FortiGate','Debug flow','diagnose debug flow filter addr 10.10.1.25\ndiagnose debug flow trace start 20\ndiagnose debug enable','Why a packet is dropped. Disable after: diagnose debug disable'],
['FortiGate','IPsec tunnels','diagnose vpn tunnel list\ndiagnose vpn ike gateway list','Tunnel and gateway state'],
['FortiGate','Routing table','get router info routing-table all','All active routes'],
['FortiGate','HA status','get system ha status','Cluster members and sync'],
['FortiGate','Performance','get system performance status','CPU, memory and sessions'],
['Azure','VPN connection status','az network vpn-connection show -g RG -n CONN --query connectionStatus','Connected or not'],
['Azure','Effective routes','az network nic show-effective-route-table -g RG -n NIC -o table','Next hops applied to a NIC'],
['Azure','IP flow verify','az network watcher test-ip-flow -g RG --vm VM --direction Inbound --protocol TCP --local 10.20.1.4:443 --remote 10.10.1.25:50000','Which NSG rule allows or denies'],
['Azure','Effective NSG','az network nic list-effective-nsg -g RG -n NIC','Combined NSG rules on a NIC'],
['Linux','Addresses and routes','ip a\nip route','Local IP config and gateway'],
['Linux','Listening ports','ss -tulpn','What is listening and which process'],
['Linux','DNS lookup','dig +short app.example.com','Resolution from this host'],
['Linux','HTTP check','curl -vI https://app.example.com','TLS handshake and response headers'],
['Linux','Capture','sudo tcpdump -ni any host 10.10.1.25 and port 443','Confirm traffic arrives']];
var V=['All','Cisco','Palo Alto','FortiGate','Azure','Linux'],cur='All',cg=document.getElementById('cg'),q=document.getElementById('q'),tabs=document.getElementById('tabs');
V.forEach(function(v){var b=el('button',0,v);b.type='button';b.setAttribute('aria-pressed',v==='All');b.onclick=function(){cur=v;[].forEach.call(tabs.children,function(x){x.setAttribute('aria-pressed',x===b)});draw()};tabs.appendChild(b)});
function draw(){cg.textContent='';var t=q.value.trim().toLowerCase(),n=0;C.forEach(function(c){if(cur!=='All'&&c[0]!==cur)return;if(t&&(c.join(' ').toLowerCase().indexOf(t)<0))return;n++;
var d=el('div','card');d.appendChild(el('div','t',c[0]));d.appendChild(el('h4',0,c[1]));d.appendChild(el('p',0,c[3]));d.appendChild(cmdBox(c[2]));cg.appendChild(d)});
if(!n)cg.appendChild(el('p','sub','No commands match.'))}
q.oninput=draw;draw();
})();
</script>
</body>
</html>

