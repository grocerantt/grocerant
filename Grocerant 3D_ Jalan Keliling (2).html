<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Grocerant 3D: Jalan Keliling</title>
<style>
:root{--card:rgba(255,255,255,.9);--ink:#15331a;--ac:#e8642f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:rgba(16,38,26,.9);--ink:#f1f6e4;--ac:#ff8a57}}
:root[data-theme="dark"]{--card:rgba(16,38,26,.9);--ink:#f1f6e4;--ac:#ff8a57}
html,body{height:100%;margin:0;overflow:hidden;background:#8fd3ff}
*{box-sizing:border-box}
body{position:relative;font:500 14px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink);-webkit-user-select:none;user-select:none}
#v{position:absolute;inset:0}#v canvas{display:block;width:100%;height:100%;touch-action:none}
#hud,#info{position:absolute;left:10px;background:var(--card);border-radius:12px;padding:8px 12px;box-shadow:0 2px 0 rgba(0,0,0,.25)}
#hud{top:10px;width:210px}#hud b{display:block}
#pb{height:8px;background:rgba(0,0,0,.15);border-radius:6px;margin-top:5px;overflow:hidden}#pi{display:block;height:100%;width:0;background:var(--ac);transition:width .3s}
#info{top:84px;right:10px;max-width:460px}#info b{display:block;font-size:1rem}
#js{position:absolute;left:16px;bottom:16px;width:120px;height:120px;border-radius:50%;background:rgba(255,255,255,.3);border:3px solid rgba(255,255,255,.7);touch-action:none}
#kn{position:absolute;left:36px;top:36px;width:42px;height:42px;border-radius:50%;background:rgba(255,255,255,.9)}
#bt{position:absolute;right:16px;bottom:16px;display:flex;flex-direction:column;gap:10px}
button{font:700 .95rem system-ui,sans-serif;border:0;border-radius:14px;padding:14px 20px;background:var(--ac);color:#fff;box-shadow:0 3px 0 rgba(0,0,0,.3);touch-action:none}
button:focus-visible{outline:3px solid #fff}
#bl,#bd{background:#1d6fd6}#bn,#bp,#bv,#bc{padding:9px 14px;font-size:.8rem}#bn{background:#2f7d4f}[hidden]{display:none}#md{position:absolute;inset:0;background:rgba(0,0,0,.45);display:flex;align-items:center;justify-content:center;z-index:5}#md[hidden]{display:none}#mc{background:var(--card);color:var(--ink);border-radius:16px;padding:16px 18px;width:min(92vw,360px);box-shadow:0 4px 0 rgba(0,0,0,.3);-webkit-user-select:text;user-select:text}#mc h3{margin:0 0 8px}#mc label{font-size:.85rem}#mc input,#mc select{width:100%;font:inherit;padding:8px;border-radius:8px;border:2px solid #c8d4b0;margin:4px 0 8px;background:#fff;color:#111}#mc .r{display:flex;gap:8px;justify-content:flex-end}#mc p{margin:4px 0}#ba{background:#e8642f}
</style></head><body>
<div id="v"></div>
<div id="hud"><b>Grocerant 3D</b><span id="pr">Area dijelajahi 0/12</span><div id="pb"><i id="pi"></i></div></div>
<div id="info"><b id="it">Selamat datang di Grocerant</b><span id="ix">Jalan dengan WASD atau panah, spasi untuk lompat, E untuk lift. Di ponsel pakai joystick, geser layar untuk memutar kamera.</span></div>
<div id="js"><i id="kn"></i></div>
<div id="md" hidden><div id="mc"></div></div>
<div id="bt"><button id="ba" hidden></button><button id="bp">Paspor</button><button id="bv">POV</button><button id="bc">Jongkok</button><button id="bn">Malam</button><button id="bl" hidden>Lift naik</button><button id="bd" hidden>Lift turun</button><button id="bj">Lompat</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,$=s=>document.querySelector(s),wrap=$("#v");
const R=new T.WebGLRenderer({antialias:true});R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;R.setPixelRatio(Math.min(devicePixelRatio,2));wrap.appendChild(R.domElement);
const sc=new T.Scene();const LOW=matchMedia("(pointer:coarse)").matches;
function skyTex(a,b){const c=document.createElement("canvas");c.width=2;c.height=256;const g=c.getContext("2d"),r=g.createLinearGradient(0,0,0,256);r.addColorStop(0,a);r.addColorStop(.7,b);r.addColorStop(1,b);g.fillStyle=r;g.fillRect(0,0,2,256);return new T.CanvasTexture(c)}
const SKD=skyTex("#4f9be8","#cfeaff"),SKN=skyTex("#050b1c","#1c2a4a");sc.background=SKD;sc.fog=new T.Fog(0xcfeaff,60,170);
const cam=new T.PerspectiveCamera(60,1,.1,300);
const hemi=new T.HemisphereLight(0xdfefff,0x7aa860,.75);sc.add(hemi);const sun=new T.DirectionalLight(0xfff3dc,.95);sun.position.set(40,70,30);sun.castShadow=true;sun.shadow.mapSize.set(LOW?1024:2048,LOW?1024:2048);Object.assign(sun.shadow.camera,{left:-75,right:75,top:75,bottom:-75,near:1,far:220});sun.shadow.bias=-.0006;sc.add(sun);
const PL=[[-4,3,0,0xfff0d0],[-2,8.5,2,0xfff0d0],[0,5,12,0xfff0d0],[25,6,0,0xff66cc],[0,-2,0,0xfff0d0],[0,6,34,0xffe2a8],[-32,6,33,0xffe2a8],[-20,6,-30,0xffe2a8],[20,6,-30,0xffe2a8]].slice(0,LOW?5:9).map(([x,y,z,c])=>{const l=new T.PointLight(c,0,24);l.position.set(x,y,z);sc.add(l);return l});
function size(){const w=wrap.clientWidth,h=wrap.clientHeight;R.setSize(w,h);cam.aspect=w/h;cam.updateProjectionMatrix()}addEventListener("resize",size);size();
const mm={},M=c=>mm[c]||(mm[c]=new T.MeshStandardMaterial({color:c,roughness:.82,metalness:.02}));
const lampM=new T.MeshStandardMaterial({color:0xffffee,emissive:0xfff2c0,emissiveIntensity:.35});
const gl=new T.MeshStandardMaterial({color:0x8fd0e8,transparent:true,opacity:.42,roughness:.05,metalness:.5,depthWrite:false});
const C=[[],[],[],[],[]],LY=[0,4,-4,3.8,7.6];
function bx(x,y,z,w,h,d,m,lv){const o=new T.Mesh(new T.BoxGeometry(w,h,d),typeof m=="number"?M(m):m);o.position.set(x,y+h/2,z);o.castShadow=m!==gl;o.receiveShadow=true;sc.add(o);if(lv!==undefined)C[lv].push([x-w/2,x+w/2,z-d/2,z+d/2]);return o}
const wl=(x,z,w,d,lv,h)=>{h=h||3.6;const g=bx(x,lv*4,z,w,h,d,gl,lv),fr=0x3d4a52,L=w>d;bx(x,lv*4,z,w+.06,.12,d+.06,fr);bx(x,lv*4+h-.12,z,w+.06,.12,d+.06,fr);const n=Math.max(1,Math.round((L?w:d)/3));for(let i=0;i<=n;i++){const k=-.5+i/n;bx(x+(L?k*w:0),lv*4,z+(L?0:k*d),L?.1:w+.06,h,L?d+.06:.1,fr)}return g};
function lab(t,x,y,z,w,h,bg,fg){const c=document.createElement("canvas");c.width=512;c.height=Math.round(512*h/w);const g=c.getContext("2d");g.fillStyle=bg;g.fillRect(0,0,c.width,c.height);g.fillStyle=fg;g.font="bold "+Math.min(c.height*.55,c.width*.9/(t.length*.58))+"px system-ui,sans-serif";g.textAlign="center";g.textBaseline="middle";g.fillText(t,c.width/2,c.height/2);const m=new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(x,y,z);sc.add(m);return m}
const sg=(t,x,z)=>{bx(x,0,z,.25,3,.25,0x6b4a2b);lab(t,x,3.5,z+.15,6,1.1,"#2f7d4f","#fff")};
const QM=[1,2,3,4].map(k=>{const c=document.createElement("canvas");c.width=c.height=64;const g=c.getContext("2d");g.fillStyle="#fff";g.fillRect(0,0,64,64);g.fillStyle="#111";for(let i=0;i<8;i++)for(let j=0;j<8;j++)if((i*7+j*13+i*j+k)%3==0||(i<2&&j<2)||(i>5&&j<2)||(i<2&&j>5))g.fillRect(i*8,j*8,8,8);return new T.MeshBasicMaterial({map:new T.CanvasTexture(c),side:T.DoubleSide})});
const QG=new T.PlaneGeometry(1,1);
function qr(x,y,z,s,k){const m=new T.Mesh(QG,QM[(k||0)%4]);m.scale.setScalar(s||1);m.position.set(x,y,z);sc.add(m)}
function qrOld(x,y,z){const c=document.createElement("canvas");c.width=c.height=64;const g=c.getContext("2d");g.fillStyle="#fff";g.fillRect(0,0,64,64);g.fillStyle="#111";for(let i=0;i<8;i++)for(let j=0;j<8;j++)if((i*7+j*13+i*j)%3==0||(i<2&&j<2)||(i>5&&j<2)||(i<2&&j>5))g.fillRect(i*8,j*8,8,8);const m=new T.Mesh(new T.PlaneGeometry(1,1),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(x,y,z);sc.add(m)}
/* tanah */
function nz(base,rep,sz,amt){const c=document.createElement("canvas");c.width=c.height=256;const g=c.getContext("2d");g.fillStyle=base;g.fillRect(0,0,256,256);for(let i=0;i<2600;i++){g.fillStyle=i%2?`rgba(0,0,0,${amt})`:`rgba(255,255,255,${amt})`;g.fillRect(Math.random()*256,Math.random()*256,sz,sz)}const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(rep,rep);t.anisotropy=4;return t}
const gr=new T.Mesh(new T.PlaneGeometry(400,400),new T.MeshStandardMaterial({map:nz("#68b84a",90,3,.08),roughness:1,side:T.DoubleSide}));gr.rotation.x=-Math.PI/2;gr.position.y=-.02;gr.receiveShadow=true;sc.add(gr);
bx(0,-.3,0,32,.3,20,0xc9c9c9);bx(0,-.29,11.5,32,.3,3,0xd6d6d6);bx(0,-.3,31.5,40,.3,38,new T.MeshStandardMaterial({map:nz("#40464d",14,2,.1),roughness:.95}));bx(25,-.3,0,14,.3,16,0xd8cfae);
/* bangunan */
bx(0,0,0,27.6,.04,17.6,0xefe9d8);bx(0,3.5,0,28,.5,18,0xbfa27a);bx(0,3.97,0,27.6,.05,17.6,0xd8b88a);for(let i=0;i<28;i++)bx(-13.5+i,4.025,0,.04,.01,17.4,0xb08a5a);for(let i=0;i<10;i++){const x=-12.5+i*2.8;bx(x,RY(x)-.8,0,.3,.5,18,0x7a4a2a)}
/* lantai 2 lebih penuh */
const POT=(x,z)=>{bx(x,4,z,.55,.5,.55,0x8a5a2b,1);for(let i=0;i<3;i++)bx(x-.12+i*.12,4.5,z+(i%2-.5)*.2,.28,.5+i*.2,.28,[0x43a047,0x2e7d32,0x66bb6a][i])};
[[-13.2,-1.8],[-13.2,8.4],[3.9,8.4],[12.6,8.4],[-13.2,-6.2]].forEach(([x,z])=>POT(x,z));
for(const z of[-.5,3.2,6.9]){bx(-13.25,4,z,.7,.5,2.6,0x3f6e8c,1);bx(-13.6,4.5,z,.12,.6,2.6,0x3f6e8c)}
bx(-8.1,4.03,4,10.2,.03,8.4,0x7a8b99);
[-11.5,-8.1,-4.7].forEach(x=>[1,4,7].forEach(z=>{bx(x,7.2,z,.04,RY(x)-7.35,.04,0x333333);bx(x,7.0,z,.55,.22,.55,lampM)}));
[0xe8642f,0x2f7d4f,0xfdd835].forEach((c,i)=>bx(-13.85,5.3,-2+i*4.5,.06,.9,1.2,c));
bx(13.1,4,.6,.9,1.1,6.2,0x8a5a2b,1);bx(13.1,5.1,.6,1.1,.08,6.4,0xdeb887);bx(13.6,6.0,.6,.2,.08,6,0x8a5a2b);for(let i=0;i<10;i++)bx(13.55,6.08,-2+i*.6,.15,.4,.15,[0xe53935,0x43a047,0xfdd835,0x1d6fd6,0x8e24aa][i%5]);
for(let i=0;i<4;i++)bx(11.9,4,-1.5+i*1.5,.45,.7,.45,[0xe53935,0x1d6fd6,0xfdd835,0x43a047][i],1);
bx(11.5,4.03,5.8,3,.03,3.6,0xf06292);bx(10.8,4.1,5.2,.5,.5,.5,0xfdd835,1);bx(12,4.1,6.3,.5,.5,.5,0x1d6fd6,1);bx(11.2,4.1,7,.5,.5,.5,0x43a047,1);bx(12.4,4.1,5.1,.5,.5,.5,0xe53935,1);
[[-11,11.4],[-7.5,11.4],[7.5,11.4],[11,11.4]].forEach(([x,z],i)=>{bx(x,4,z,1.1,.75,1.1,0xe8d9b5,1);bx(x-.95,4,z,.5,.55,.5,[0xe53935,0x1d6fd6,0xfdd835,0x43a047][i],1);bx(x+.95,4,z,.5,.55,.5,[0x43a047,0xfdd835,0x1d6fd6,0xe53935][i],1);if(i%2==0){bx(x,4,z,.08,2.5,.08,0x888888);bx(x,6.4,z,2.4,.12,2.4,[0xe53935,0x1d6fd6][i/2])}});
for(let i=0;i<8;i++){const x=-12+i*3.4;if(Math.abs(x)>3)POT(x,13.5)}
for(let i=0;i<14;i++)bx(-13+i*2,7.3,13.8,.15,.15,.15,lampM);
for(const x of[-9,-4,1,6])for(const z of[-5,2,6])bx(x,7.3,z,1.6,.08,.5,lampM);bx(0,3.5,11.5,28,.5,5,0xbfa27a);bx(0,3.97,11.5,27.6,.05,4.6,0xd8b88a);
for(const lv of[0,1]){wl(0,-9,28,.3,lv);if(lv)wl(-14,0,.3,18,lv);else{wl(-14,4,.3,10,0);bx(-14,0,-7.6,.3,3.6,2.8,0xf0efe9,0);bx(-14,0,-2.6,.3,3.6,3.2,0xf0efe9,0);bx(-14,2.6,-5.2,.3,1,2,0xf0efe9)}wl(14,0,.3,18,lv);wl(-8.5,9,11,.3,lv);wl(8.5,9,11,.3,lv)}
wl(0,14,28,.3,1,1.1);wl(-14,11.5,.3,5,1,1.1);wl(14,11.5,.3,5,1,1.1);for(const x of[-13.8,-6.9,0,6.9,13.8])bx(x,4,13.8,.3,3.6,.3,0x7a4a2a);bx(0,7.5,13.8,28,.25,.3,0x7a4a2a);bx(0,7.5,9.4,28,.25,.3,0x7a4a2a);for(let i=0;i<36;i++)bx(-13.6+i*.78,7.62,11.6,.12,.14,4.6,0x9b6b3f);bx(0,5.1,14,28,.08,.16,0x7a4a2a);for(let i=0;i<15;i++)bx(-14+i*2,4,14,.1,1.1,.1,0x7a4a2a);
for(const[x,z]of[[-14,9],[-3,9],[3,9],[14,9],[-14,-9],[14,-9],[-14,0],[14,0]]){bx(x,0,z,.5,3.6,.5,0x9b6b3f);bx(x,4,z,.5,3.6,.5,0x9b6b3f)}
bx(0,2.8,9,6.2,.7,.3,0x9b6b3f);lab("FRESH MARKET",0,3.15,9.17,5.6,.6,"#9b6b3f","#fff");for(let i=0;i<12;i++)bx(-13.75+i*.5,4,9.28,.3,5.8,.16,i%2?0xb07a45:0x9b6b3f);bx(-11,4,9.2,6,.12,.3,0x7a4a2a);bx(-11,9.68,9.2,6,.12,.3,0x7a4a2a);
lab("GROCERANT",-11,6.1,9.42,5.4,1.2,"#b07a45","#fff");
function RY(x){const P=[[-14.6,9.7],[-2,10.9],[6,11.9],[14.6,11.0]];for(let i=0;i<3;i++)if(x<=P[i+1][0])return P[i][1]+(P[i+1][1]-P[i][1])*(x-P[i][0])/(P[i+1][0]-P[i][0]);return P[3][1]}
function slab(xa,ya,xb,yb,c,d,t,dy){const L=Math.hypot(xb-xa,yb-ya),m=bx((xa+xb)/2,(ya+yb)/2+(dy||0)-t/2,0,L,t,d,c);m.rotation.z=Math.atan2(yb-ya,xb-xa);return m}
const PS=[[-14.6,9.7],[-2,10.9],[6,11.9],[14.6,11.0]];
for(let i=0;i<3;i++){const a=PS[i],b=PS[i+1];slab(a[0],a[1],b[0],b[1],0x7a4a2a,20.6,.35,-.05);slab(a[0],a[1],b[0],b[1],i==2?0x5aa84a:0x555c63,20.2,.12,.18)}
bx(6,12.0,0,.5,.15,20.6,0x333840);
for(const z of[-9,9])for(let x=-14;x<14;x+=1.4){const h=RY(x+.7)-.25-7.6;bx(x+.7,7.6,z,1.4,h,.3,gl);bx(x,7.6,z,.1,h,.34,0x3d4a52)}
bx(-14,7.6,0,.3,RY(-14)-.25-7.6,18,gl);bx(14,7.6,0,.3,RY(14)-.25-7.6,18,gl);
for(let i=0;i<6;i++)for(const z of[-6,0,6]){const x=-12.5+i*1.9;bx(x,RY(x)+.26,z,1.6,.05,1.1,0x1f3a5f).rotation.z=.095}
for(let k=0;k<7;k++)for(const z of[-6,-2,2,6])bx(8+k,RY(8+k)+.25,z,.6,.35+((k+z+8)%3)*.1,.6,[0x3fa34d,0x43a047,0x2e8b3d][k%3]);
bx(11,RY(11)+.25,-8,2,.8,1.4,0xcfd3d6);bx(13,RY(13)+.25,-8,1.2,.6,1.2,0xcfd3d6);
/* supermarket */
const pc=[0xe53935,0x43a047,0xfdd835,0xfb8c00,0x8e24aa,0x66bb6a];
const CAT=[
{n:["Tomat","Selada","Jagung manis","Wortel","Terong","Bayam"],c:[0xe53935,0x43a047,0xfdd835,0xfb8c00,0x8e24aa,0x66bb6a],d:"Sayur organik dari kebun Grocerant, dipupuk kompos house brand. Scan QR untuk tanggal panen dan jarak kebun ke rak (0 km). Data contoh."},
{n:["Apel","Kiwi","Pisang","Jeruk","Anggur","Pir"],c:[0xe53935,0x7cb342,0xfdd835,0xfb8c00,0x8e24aa,0xaed581],d:"Buah segar sesuai musim tanpa pengawet. QR memuat asal kebun dan tanggal petik. Data contoh."},
{n:["Daging sapi","Telur ayam","Dada ayam","Sosis","Udang","Ikan"],c:[0xd7576b,0xf5deb3,0xf4a7a1,0xc0392b,0xff8f6b,0x7fa6b8],d:"Telur dan daging dari peternakan mandiri, disimpan dingin. QR memuat tanggal produksi dan pakan hewan. Data contoh."},
{n:["Susu segar","Yoghurt","Keju","Jus jeruk","Jus anggur","Teh dingin"],c:[0xffffff,0xf48fb1,0xfdd835,0xfb8c00,0x8e24aa,0x8d6e63],d:"Susu, olahan susu, dan minuman dingin. Simpan tetap dingin; tanggal kedaluwarsa ada di QR."},
{n:["Beras","Minyak goreng","Gula","Mie instan","Biskuit","Keripik"],c:[0xf5f0e1,0xfdd835,0xffffff,0xfb8c00,0xc9a46c,0xe53935],d:"Sembako dan snack kemasan. Beras berasal dari sawah mandiri; QR memuat asal dan tanggal kedaluwarsa. Data contoh."},
{n:["Nugget","Sosis beku","Ikan beku","Dimsum","Kentang goreng","Es krim"],c:[0xe0a96d,0xc0392b,0x7fa6b8,0xf5deb3,0xfdd835,0xf48fb1],d:"Makanan beku di chest freezer. Jaga rantai dingin; tanggal kedaluwarsa ada di QR."},
{n:["Sabun","Deterjen","Tisu","Sampo","Pasta gigi","Spons"],c:[0x4aa3d6,0x1d6fd6,0xffffff,0x43a047,0xe53935,0xfdd835],d:"Perlengkapan rumah tangga sehari-hari (daily goods)."}],PR=[];
function pd(x,y,z,i,c){const ct=CAT[c],k=((i%6)+6)%6;bx(x,y,z,.7,.45,.8,ct.c[k]);qr(x,y+.22,z+.42,.38,i);qr(x,y+.22,z-.42,.38,i);PR.push([x,z,ct.n[k],ct.d])}
for(const z of[-4,0,4]){bx(-7,0,z,10,1.6,1.2,0xc9a46c,0);for(let i=0;i<10;i++)pd(-11.5+i,1.6,z,i+z+8,z<0?0:z==0?1:2)}
bx(-5,0,-8.2,18,1.8,1.2,0xcfe9f5,0);bx(-5,1.8,-8.2,18,.1,1.3,0x4aa3d6);
for(let i=0;i<14;i++)pd(-13.3+i*1.3,1.8,-8.2,i,3);

bx(7,0,-2,3,.9,1.2,0xb07a45,0);bx(7,0,-4,3,.9,1.2,0xb07a45,0);for(let i=0;i<3;i++){pd(6+i*.9,.9,-2,i,1);pd(6+i*.9,.9,-4,i+3,1)}
bx(6,0,5,4,1.1,1,0x8a5a2b,0);bx(7,1.1,5,.6,.5,.5,0x333333);
[["SAYUR ORGANIK",-4],["BUAH SEGAR",0],["TELUR & DAGING",4]].forEach(([t,z])=>lab(t,-7,2.75,z+.7,5,.5,"#2f7d4f","#fff"));
for(const x of[-10,-2,6])for(const z of[-6,-2,2,6])bx(x,3.38,z,2.4,.08,.8,lampM);
bx(-7,5.7,-7.9,9,.7,1.4,0x8a9099);bx(-7,6.4,-8,1.4,5.8,1.4,0x9aa0a6);bx(-7,12.2,-8,2,.2,2,0x6e747a);bx(-3,6.4,-8,.8,5.6,.8,0x9aa0a6);bx(-3,12,-8,1.2,.15,1.2,0x6e747a);
const STM=[0,1,2].map(()=>{const m=new T.Mesh(new T.SphereGeometry(.5,10,8),new T.MeshBasicMaterial({color:0xffffff,transparent:true,opacity:.4,depthWrite:false}));sc.add(m);return m});/* dapur lantai 2 */
bx(-12.6,4,-7,1.2,2.2,1.2,0xcfd4d9,1);bx(-7,5.3,-5.1,10,.08,.5,0xcfd4d9);
for(let i=0;i<4;i++){bx(-10+i*2,5.25,-5,.6,.4,.6,0x4a4f55);bx(-10+i*2,5.65,-5,.66,.06,.66,0x8a9099)}
bx(-2.6,4,-3.2,1.6,1.1,2.2,0xd0d0d0,1);bx(-2.6,5.1,-3.2,1.2,.1,1.8,0x4aa3d6);
/* prasmanan bahan lantai 2 */
bx(8.5,4,2,1.6,.95,10.8,0xd8d8d8,1);bx(8.5,4.95,2,1.45,.06,10.6,0x4aa3d6);bx(8.5,5.4,2,.06,.45,10.6,gl);bx(8.5,6.15,2,.3,.06,10.6,lampM);
for(const z of[-3.2,7.2])bx(8.5,5,z,.06,1.2,.06,0xcccccc);
const BK=[[0xe53935,0x43a047,0xfdd835],[0xd7576b,0xf4a7a1,0xb23a48],[0xff8f00,0x7fa6b8,0xef9a9a],[0xc9a46c,0xfdd835,0xffffff]];
["SAYUR","DAGING","SEAFOOD","BUMBU"].forEach((t,k)=>{const zc=-2.05+k*2.7;for(let i=0;i<5;i++){bx(8.5,5,zc-1.05+i*.52,1.25,.12,.45,0x9aa0a6);bx(8.5,5.12,zc-1.05+i*.52,1.05,.1,.35,BK[k][i%3])}lab(t,7.68,4.5,zc,2.3,.4,"#2f7d4f","#fff").rotation.y=-Math.PI/2});
/* lantai 1: freezer, kulkas, daily goods, sembako */
for(let i=0;i<2;i++){const x=6.5+i*2.7;bx(x,0,1.5,2.4,.75,1.2,0xf1f4f6,0);bx(x,.95,1.5,2.4,.06,1.2,gl);for(let k=0;k<3;k++){const n=(i*3+k)%6;bx(x-.75+k*.75,.75,1.5,.55,.2,.9,CAT[5].c[n]);PR.push([x-.75+k*.75,1.5,CAT[5].n[n],CAT[5].d])}}
for(let i=0;i<3;i++){const z=3.75+i*1.5;bx(13.25,0,z,1.2,2.2,1.4,0xe8edf0,0);bx(12.38,.1,z,.04,2,1.35,gl);for(let j=0;j<4;j++){const n=(i+j)%6;bx(12.5,.25+j*.5,z,.2,.35,1.1,CAT[3].c[n]);PR.push([12.5,z+(j-1.5)*.3,CAT[3].n[n],CAT[3].d])}}
bx(13.25,0,-.5,1.2,1.8,6,0xc9a46c,0);for(let j=0;j<3;j++)for(let k=0;k<6;k++){const n=(j*2+k)%6;bx(12.55,.25+j*.55,-3+k*.95,.15,.35,.8,CAT[6].c[n]);if(!j)PR.push([12.55,-3+k*.95,CAT[6].n[k],CAT[6].d])}
bx(-8,0,7.6,8,1.6,1.2,0xc9a46c,0);for(let i=0;i<8;i++)pd(-11.5+i,1.6,7.6,i,4);
[["KULKAS & FREEZER",5.25],["PERLENGKAPAN RUMAH",-.5]].forEach(([t,z])=>lab(t,12.3,2.55,z,4.6,.4,"#2f7d4f","#fff").rotation.y=-Math.PI/2);
lab("SEMBAKO & SNACK",-8,2.75,6.78,5,.5,"#2f7d4f","#fff").rotation.y=Math.PI;
/* lift */
for(const lv of[0,1]){bx(11.5,lv*4+.02,-6.5,3,.06,3,0x1d6fd6)}
bx(13.7,0,-6.5,.2,8,3.2,gl);
/* restoran */
for(let r=0;r<3;r++)for(let c=0;c<3;c++){const x=-11.5+c*3.4,z=1+r*3;bx(x,4.75,z,1.8,.1,1.8,0xdeb887,1);bx(x,4,z,.3,.75,.3,0x8a5a2b);bx(x,4,z-1.3,.8,.7,.6,pc[(r+c)%6]);bx(x,4,z+1.3,.8,.7,.6,pc[(r+c+2)%6])}
bx(-7,4,-5,10,1.1,1,0xd0d0d0,1);bx(-7,4,-8.2,10,1.8,1.2,0x777f87,1);for(let i=0;i<4;i++)bx(-10+i*2,5.1,-5,.7,.15,.7,0xff5722);
/* luar: green house */
for(const[x,z,w,d]of[[25,-6,10,.2],[21.75,6,3.5,.2],[28.25,6,3.5,.2],[30,0,.2,12],[20,0,.2,12]])bx(x,0,z,w,12,d,gl,0);
bx(22.4,12.9,0,5.2,.15,12.4,gl).rotation.z=.25;bx(27.6,12.9,0,5.2,.15,12.4,gl).rotation.z=-.25;bx(25,13.85,0,.2,.2,12.4,0xffffff);bx(17,0,-1.5,5.7,9.4,15,0xc4c0b8,0);for(const[x,z]of[[20,-6],[20,6],[30,-6],[30,6]])bx(x,0,z,.35,12.2,.35,0xffffff);
for(const y of[0,3.8,7.6])for(const z of[-3.5,0,3.5]){bx(24.6,y,z,6.2,.4,1.4,0x7a4f2b,y?(y<5?3:4):0);for(let i=0;i<6;i++)bx(21.9+i,y+.4,z,.7,.9+i%2*.4,.7,0x43a047)}
for(const z of[-3.5,3.5])for(const x of[21.2,27.9])bx(x,0,z,.2,10.4,.2,0xdddddd);
/* kolam */
bx(25,0,15,12,.05,8,0x3aa6e8);bx(25,.02,15,2.4,.1,8.4,0xb07a45);for(const[x,z,w,d]of[[21.25,10.8,5.1,.5],[28.75,10.8,5.1,.5],[21.25,19.2,5.1,.5],[28.75,19.2,5.1,.5],[18.7,15,.5,8],[31.3,15,.5,8]])bx(x,0,z,w,.5,d,0x9a9a9a,0);
const fish=[0,1,2].map(i=>bx(22+i*3,.06,14+i,.6,.25,.3,0xff8f00));
/* kandang */
/* kompos dan maggot */
/* parkir */

const cc=[0xe74c3c,0x3498db,0xf1c40f,0xecf0f1,0x2ecc71,0x9b59b6,0xe67e22];
let nc=0;const FS=[];for(let r=0;r<6;r++){const z=[18.9,23.3,30.9,35.3,42.9,47.3][r];for(let i=0;i<14;i++)bx(-16.9+i*2.6,.02,z,.1,.02,4.4,0xffffff);for(let i=0;i<13;i++)if((i*7+r*3)%5<2){const x=-15.6+i*2.6;bx(x,.25,z,1.7,.7,3.6,cc[nc++%7],0);bx(x,.95,z-.2,1.5,.55,1.9,0x9fd8ff)}else if(r==1||r==2)FS.push({x:-15.6+i*2.6,z,u:0})}
/* tanda, pohon, awan */
bx(21.75,3.0,6.12,3.4,.9,.05,0x3d4a52);lab("VERTICAL FARMING",21.75,3.45,6.2,3.2,.75,"#2f7d4f","#fff");sg("AQUAPONICS",29.2,21.5);
for(let i=0;i<30;i++){const a=i*2.399,r=95+(i%5)*5;tree(Math.cos(a)*r,Math.sin(a)*r)}
function tree(x,z){const s=.8+((Math.abs(x*7+z*3)|0)%5)/10;const t=new T.Mesh(new T.CylinderGeometry(.25*s,.4*s,3*s,7),M(0x6b4a2b));t.position.set(x,1.5*s,z);t.castShadow=true;sc.add(t);[[0,4,0,2],[.9,3.4,.3,1.5],[-.8,3.5,-.4,1.6]].forEach(([a,b,c,r],i)=>{const l=new T.Mesh(new T.IcosahedronGeometry(r*s,1),M([0x3f9e4a,0x358f42,0x4aa855][i]));l.position.set(x+a*s,b*s+.3,z+c*s);l.castShadow=true;sc.add(l)})}
const POOL=new T.MeshBasicMaterial({color:0xffe9b0,transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false});
function lamp(x,z){bx(x,0,z,.15,4.6,.15,0x333840);bx(x,4.5,z,.9,.15,.4,lampM);const q=new T.Mesh(new T.CircleGeometry(5.5,20),POOL);q.rotation.x=-Math.PI/2;q.position.set(x,.06,z);sc.add(q)}
[[-12,12.4],[12,12.4],[-22,-10.5],[-14,-10.5],[-6,-10.5],[6,-10.5],[14,-10.5],[22,-10.5]].forEach(([x,z])=>lamp(x,z));
function bush(x,z){const b=new T.Mesh(new T.IcosahedronGeometry(.8,1),M(0x2f8a3c));b.scale.y=.75;b.position.set(x,.6,z);b.castShadow=true;sc.add(b)}
for(let i=0;i<9;i++){const x=-15+i*3.75;if(Math.abs(x)>5.5){bush(x,10.2);bx(x,1.05,10.2,.18,.18,.18,i%4==1?0xff5a5f:0xffd84a)}}
bx(-6,0,12,2,.5,.6,0x8a5a2b,0);bx(6,0,12,2,.5,.6,0x8a5a2b,0);
for(let i=0;i<8;i++)bx(-3.5+i,.03,14.3,.5,.02,2.2,0xffffff);
/* gerbang parkir: masuk dan keluar */
const BM=[];
function gate(z,cv,col,txt,px,ex){bx(30.05,-.3,z,20,.3,3.8,new T.MeshStandardMaterial({map:nz("#40464d",4,2,.1),roughness:.95}));
const bz=z-2.8;bx(34,0,bz,1.4,2.2,1.2,col,0);bx(34,2.2,bz,1.8,.15,1.6,0x333840);lab(txt,34,1.7,bz+.62,1.2,.35,"#fff","#15331a");bx(34,1,bz+.7,.4,.5,.25,cv);
const g=new T.Group();g.position.set(px,1.1,z-1.7);g.gz=z;g.q=-1;g.ex=ex;const m=new T.Mesh(new T.BoxGeometry(.12,.12,3.4),M(0xe53935));m.position.z=1.7;g.add(m);sc.add(g);bx(px,0,z-1.7,.25,1.1,.25,0x555a60);BM.push(g)}
gate(27.1,0xffd84a,0x2f7d4f,"MASUK",32.6,0);gate(39.1,0x4aa3d6,0xc0392b,"KELUAR",35.4,1);
/* sawah dan kebun */
bx(0,-.29,-28.5,3,.3,32,0xb08d5b);bx(-21,-.3,-28.5,30.4,.3,28,0x6b4f2d);
for(const z of[-19.5,-28.5,-37.5])bx(-21,0,z,29,.06,8,0x86b5a8);
for(const z of[-15,-24,-33,-42])bx(-21,0,z,30.4,.35,1,0x8a6a42);
for(const x of[-36.2,-5.8])bx(x,0,-28.5,1,.35,28,0x8a6a42);
function rice(z0,z1,c){const P=[];for(let x=-35;x<-7;x+=.8)for(let z=z0;z<z1;z+=.8)P.push([x+Math.random()*.2,z+Math.random()*.2]);const im=new T.InstancedMesh(new T.BoxGeometry(.1,.7,.1),M(c),P.length),d=new T.Object3D();P.forEach((q,i)=>{d.position.set(q[0],.4,q[1]);d.rotation.y=Math.random()*3;d.scale.y=.8+Math.random()*.5;d.updateMatrix();im.setMatrixAt(i,d.matrix)});sc.add(im)}
rice(-23,-16,0x8fd14f);rice(-32,-25,0x6bbf3a);rice(-41,-34,0xd8c04a);
bx(-21,0,-28.5,.1,2.2,.1,0x6b4a2b);bx(-21,1.7,-28.5,1.6,.1,.1,0x6b4a2b);bx(-21,1,-28.5,.7,.9,.3,0xe74c3c);bx(-21,1.95,-28.5,.4,.4,.4,0xf5cd30);bx(-21,2.35,-28.5,.8,.1,.8,0xc9a46c);
const KC=[0x2e8b3d,0xe53935,0xff8f00,0x7b3fa0,0xd9c24a,0x6bbf59];
for(let i=0;i<6;i++){const z=-18-i*4.2;bx(20,0,z,29,.3,1.8,0x7a4f2b);const im=new T.InstancedMesh(new T.BoxGeometry(.5,.5,.5),M(KC[i]),35),d=new T.Object3D();for(let k=0;k<35;k++){d.position.set(6.4+k*.8,.55,z);d.scale.y=.7+Math.random()*(i==4?1.8:.6);d.updateMatrix();im.setMatrixAt(k,d.matrix)}im.castShadow=true;sc.add(im)}
for(const[x,z]of[[-4.2,-30.8],[-1.8,-30.8],[-4.2,-29.2],[-1.8,-29.2]])bx(x,0,z,.15,2.2,.15,0x8a5a2b);bx(-3,0,-30,2.8,.5,2,0xa5693a,0);bx(-3,2.2,-30,3.8,.2,2.8,0xc9a46c);
sg("SAWAH",-21,-13.2);sg("KEBUN",20,-13.2);
/* basement */
bx(0,-4.1,0,28,.1,18,0x8d8d8d);
for(const[x,z,w,d]of[[0,-9,28.6,.5],[0,9,28.6,.5],[-14,-8.15,.5,2.3],[-14,3.15,.5,12.3],[14,0,.5,18.6]])bx(x,-4,z,w,3.9,d,0xa9a9a9,2);
for(const x of[-9,-3,3,9])for(const z of[-3,3])bx(x,-4,z,.6,3.9,.6,0xbdbdbd,2);
for(const x of[-8,-2.5,3,8.5])for(const z of[-5,0,5])bx(x,-.55,z,2.2,.08,.8,lampM);
bx(-8,-4,-8.2,10,2.6,1,0x2d6ea8,2);for(let j=0;j<3;j++)for(let i=0;i<8;i++)bx(-12.1+i*1.2,-3.6+j*.8,-7.6,1,.6,.5,0xc9a46c);
for(const x of[-10,-7.5,-5]){bx(x,-4,-3,1.6,.15,1.6,0xa0764d,2);bx(x,-3.85,-3,1.4,1,1.4,0xc9a46c);bx(x,-2.85,-3,1.2,.8,1.2,0xd9b77d)}
for(const[x,z,w,d]of[[4,-8.5,6,.2],[1,-6,.2,5],[7,-6,.2,5],[2,-3.5,2,.2],[6,-3.5,2,.2]])bx(x,-4,z,w,3,d,0xe8f1f5,2);
bx(4,-1.3,-3.5,2.24,.3,.2,0xe8f1f5);bx(2.94,-4,-3.5,.1,2.7,.3,0x3d4a52);bx(5.06,-4,-3.5,.1,2.7,.3,0x3d4a52);

bx(4,-3.98,-6,5.6,.02,4.6,0xcfe8f5);bx(4,-1.15,-6,3,.06,.4,lampM);lab("COLD STORAGE 2°C",4,-1.5,-3.38,2.2,.35,"#1d6fd6","#fff");
for(const x of[1.6,6.4]){bx(x,-4,-6,.5,2.2,3.6,0x9aa0a6,2);for(let j=0;j<4;j++)for(let k=0;k<3;k++)bx(x+(x<4?.45:-.45),-3.7+j*.55,-7.3+k*1.2,.4,.4,.8,[0xd7576b,0x7fa6b8,0x66bb6a,0xffffff,0xff8f6b][(j+k)%5])}
bx(4,-4,-8,1.4,.9,.9,0xc9a46c,2);bx(4,-3.1,-8,1.2,.7,.8,0xd9b77d);
bx(10,-4,-1,2.4,1.6,1.2,0xe0a21b,2);bx(13.5,-4,-2.5,.5,2,1.4,0x555a60,2);
[0x43a047,0xfdd835,0x1d6fd6,0x757575].forEach((c,i)=>bx(-2+i*.95,-4,-7.5,.8,1,.8,c,2));
for(let i=0;i<8;i++)bx(13.4,-4,1.2+i*.9,.7,2,.8,[0x2f7d4f,0x1d6fd6][i%2],2);
bx(10.5,-4,5.5,2,.75,1.2,0xdeb887,2);bx(10.5,-4,4.5,2,.45,.4,0x8a5a2b,2);bx(10.5,-4,6.5,2,.45,.4,0x8a5a2b,2);
/* parkir khusus karyawan (di luar, dekat ruang karyawan) */
bx(-21.4,-.29,10.6,10.8,.3,5.6,new T.MeshStandardMaterial({map:nz("#40464d",3,2,.1),roughness:.95}));
for(let i=0;i<7;i++)bx(-25.85+i*1.5,.02,9.2,.08,.01,1.9,0xffffff),bx(-25.85+i*1.5,.02,11.9,.08,.01,1.9,0xffffff);
for(const[x,z]of[[-26.4,7.9],[-16.4,7.9],[-26.4,13.3],[-16.4,13.3]])bx(x,0,z,.18,2.7,.18,0x555a60,0);
bx(-21.4,2.7,10.6,10.6,.15,5.8,0x3d5a45);bx(-21.4,2.55,7.95,10.6,.15,.12,0xd9d4c3);bx(-21.4,2.55,13.25,10.6,.15,.12,0xd9d4c3);
lab("PARKIR KARYAWAN",-21.4,2.2,7.8,5,.45,"#2f7d4f","#fff").rotation.y=Math.PI;
function motor(x,z,col,f){bx(x,.45,z,.34,.34,1.0,col,0);bx(x,.8,z-.2*f,.3,.1,.55,0x222222);bx(x,1.0,z+.5*f,.62,.06,.06,0x333333);bx(x,.3,z+.55*f,.06,.7,.06,0x555555);bx(x,.55,z+.62*f,.2,.16,.1,0xfff2c0);for(const o of[-.62,.62])bx(x,0,z+o*f,.14,.6,.6,0x222222)}
for(let i=0;i<6;i++){motor(-25.1+i*1.5,9.2,cc[i%7],1);motor(-25.1+i*1.5,11.9,cc[(i+3)%7],-1)}
/* basement: stok tambahan */
for(const x of[-12,-10.2,-8.4])for(const z of[6,8]){bx(x,-4,z,1.5,.15,1.5,0xa0764d,2);bx(x,-3.85,z,1.3,.9,1.3,0xc9a46c)}
/* ruang karyawan (akses basement) */
bx(-20.65,-.28,-5,12.7,.3,8,0xd9d4c3);
for(const[x,z,w,d]of[[-27,-5,.3,8],[-24,-9,6,.3],[-16.65,-9,4.7,.3],[-24,-1,6,.3],[-16.65,-1,4.7,.3]])bx(x,0,z,w,3.5,d,0xf0efe9,0);
bx(-20.65,3.5,-5,13.2,.3,8.6,0x555c63);bx(-20,2.7,-1,2.2,.8,.3,0xf0efe9);bx(-20,2.7,-9,2.2,.8,.3,0xf0efe9);bx(-20,-.29,-11.2,2.4,.3,4.4,0xb08d5b);bx(-10,-.29,-13.2,20,.3,1.8,0xb08d5b);lab("KHUSUS KARYAWAN",-20,3.0,-.82,3,.4,"#c0392b","#fff");
for(let i=0;i<8;i++)bx(-26.4,0,-8.2+i*.85,.7,2,.8,[0x2f7d4f,0x1d6fd6][i%2],0);
bx(-22.5,0,-3.2,2.4,.75,1.2,0xdeb887,0);bx(-22.5,0,-4.4,2.2,.45,.4,0x8a5a2b);bx(-22.5,0,-2,2.2,.45,.4,0x8a5a2b);bx(-17,0,-8,3,.5,1,0x3f6e8c,0);bx(-16.2,0,-1.9,3,.9,.8,0xb07a45,0);
for(const x of[-24,-19,-15])bx(x,3.3,-5,2.4,.08,.8,lampM);
bx(-24,.02,-7.4,2,.06,2,0x1d6fd6);
const DR=[];function door(x,z,ax,r,lv){lv=lv||0;const m=bx(x,lv*4,z,ax=="z"?.08:1.98,2.66,ax=="z"?1.98:.08,0x7a8b99),c=ax=="z"?[x-.1,x+.1,z-1,z+1]:[x-1,x+1,z-.1,z+.1];C[lv].push(c);DR.push({m,ax,r,x,z,lv,p:ax=="z"?z:x,k:0,c})}
function sdoor(x,z,lv){const f=cx=>bx(cx,lv*4,z,3,2.8,.1,gl),m=f(x-1.5),m2=f(x+1.5),c=[x-3,x+3,z-.15,z+.15];C[lv].push(c);bx(x,lv*4+2.8,z,6.2,.1,.3,0x3d4a52);DR.push({m,m2,r:3.4,x,z,lv,k:0,c})}
function dframe(x,z,ax){const c=0x3d4a52;if(ax=="x"){bx(x-1.06,0,z,.12,2.7,.46,c);bx(x+1.06,0,z,.12,2.7,.46,c);bx(x,2.7,z,2.24,.12,.46,c)}else{bx(x,0,z-1.06,.46,2.7,.12,c);bx(x,0,z+1.06,.46,2.7,.12,c);bx(x,2.7,z,.46,.12,2.24,c)}}
door(-14,-5.2,"z",2.6);door(-20,-1,"x",2.6);door(-20,-9,"x",2.6);dframe(-14,-5.2,"z");dframe(-20,-1,"x");dframe(-20,-9,"x");sdoor(0,9,0);sdoor(0,9,1);
{const m=bx(4,-4,-3.5,1.98,2.66,.08,0x9fd0e8),c=[3,5,-3.6,-3.4];C[2].push(c);DR.push({m,ax:"x",r:2.6,x:4,z:-3.5,lv:2,p:4,k:0,c})}
const GS=new T.Group();GS.position.set(-24,0,-7.4);[[1.2,.1,1.2,0x1d6fd6,.05],[1.2,.08,1.2,0x9aa0a6,2.4]].forEach(([w,h,d,c,y])=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.y=y;GS.add(m)});sc.add(GS);
bx(-20.65,-4.1,-5,12.7,.1,8,0x8d8d8d);
for(const[x,z,w,d]of[[-27,-5,.5,8.5],[-20.65,-9,12.7,.5],[-20.65,-1,12.7,.5]])bx(x,-4,z,w,3.9,d,0xa9a9a9,2);
for(const x of[-23,-18])bx(x,-.55,-5,2.2,.08,.8,lampM);bx(-24,-3.98,-7.4,2,.06,2,0x1d6fd6);
/* keranjang, stroller, kursi roda */
const BKS=[];for(let k=0;k<2;k++)for(let i=0;i<5;i++){const b=bx(9.2+k*.75,i*.18,8.1,.6,.16,.45,[0xe53935,0x1d6fd6][k]);b.userData.c=[0xe53935,0x1d6fd6][k];BKS.push(b)}
for(let i=0;i<3;i++){const x=10.9+i*.55;bx(x,.35,7.9,.5,.4,.9,0xcfd3d6);bx(x,.2,7.9,.45,.04,.8,0x777777);bx(x,.8,7.38,.5,.05,.05,0xd32f2f);for(const[a,b]of[[-.2,-.35],[.2,-.35],[-.2,.35],[.2,.35]])bx(x+a,0,7.9+b,.06,.2,.06,0x222222)}
for(let i=0;i<2;i++){const x=9.4+i*1.3;bx(x,.45,6.4,.6,.08,.6,0x37474f);bx(x,.55,6.08,.6,.7,.08,0x37474f);bx(x-.36,.05,6.4,.06,.7,.7,0x222222);bx(x+.36,.05,6.4,.06,.7,.7,0x222222);bx(x,.15,6.8,.45,.05,.25,0x555555)}
lab("KERANJANG & KURSI RODA",10.7,2.4,8.5,4,.45,"#2f7d4f","#fff");
/* taman keluarga */
[[-47,17],[-27,16],[-47,28],[-51,36],[-51,46],[-51,54]].forEach(([x,z])=>tree(x,z));
lamp(-36,24);lamp(-36,46);lamp(-28,35);lamp(-44,35);
const ANIM=[],SWG=[];let MG=null;
bx(-36,-.28,42.5,27,.3,25.5,0x2e8b57);bx(-36,-.28,22.3,27,.3,14.6,0xd9d4c3);bx(-22.25,-.27,35,3,.3,40,0xcfc9b8);
function disc(x,z,r,c){const m=new T.Mesh(new T.CylinderGeometry(r,r,.03,24),M(c));m.position.set(x,.04,z);sc.add(m)}
disc(-44,48,3.8,0xd9a441);disc(-41,43,2.8,0xd9a441);disc(-46,38,2.4,0xd9a441);disc(-36,37,2.2,0xd9a441);disc(-25.5,42,2.2,0xd9a441);disc(-27,50,1.7,0xffffff);disc(-27,50,.8,0xd32f2f);disc(-40,33,1.7,0xffffff);disc(-40,33,.8,0xd32f2f);
bx(-49,0,35,.06,1.1,40,0x222222,0);bx(-36,0,55,27,1.1,.06,0x222222,0);
function tower(x,z,y,rh,g){g=g||{};for(const[a,b]of[[-1.3,-1.3],[1.3,-1.3],[-1.3,1.3],[1.3,1.3]])bx(x+a,0,z+b,.18,y+rh,.18,0xd32f2f,0);bx(x,y,z,3,.2,3,0xc9a46c);
const rl=(px,pz,len,aX,gw)=>{const mk=(cx,cz,l)=>bx(cx,y+.2,cz,aX?l:.08,.6,aX?.08:l,0xd32f2f);if(!gw)mk(px,pz,len);else{const l=(len-gw)/2;if(aX){mk(px-len/2+l/2,pz,l);mk(px+len/2-l/2,pz,l)}else{mk(px,pz-len/2+l/2,l);mk(px,pz+len/2-l/2,l)}}};
rl(x,z-1.45,3,true,g.n||0);rl(x,z+1.45,3,true,g.s||0);rl(x-1.5,z,3,false,g.w||0);rl(x+1.5,z,3,false,g.e||0);
const r=new T.Mesh(new T.ConeGeometry(2.6,1.2,4),M(0x1f9e8f));r.position.set(x,y+rh+.6,z);r.rotation.y=Math.PI/4;r.castShadow=true;sc.add(r)}
function slide(x,y,z,L,col,aZ,ang){const g=new T.Group(),mk=(w,h,d,px,py,c)=>{const o=new T.Mesh(new T.BoxGeometry(aZ?w:d,h,aZ?d:w),M(c));o.position.set(aZ?px:0,py,aZ?0:px);o.castShadow=true;g.add(o)};mk(.9,.1,L,0,0,col);mk(.08,.32,L,-.5,.16,0xd32f2f);mk(.08,.32,L,.5,.16,0xd32f2f);g.position.set(x,y,z);if(aZ)g.rotation.x=ang;else g.rotation.z=ang;sc.add(g)}
tower(-36,42,2.4,1.6,{n:1,s:1,e:1.4});tower(-31,42,1.6,1.6,{e:1.2,w:1.4,s:1.4});tower(-31,47,1.2,1.6,{n:1.4,s:1.4});
bx(-33.5,2.15,42,2.16,.1,1.2,0xc9a46c).rotation.z=-.38;for(const q of[41.45,42.55])bx(-33.5,2.65,q,2.16,.06,.06,0xd32f2f).rotation.z=-.38;
bx(-31,1.55,44.5,1.2,.1,2.04,0xc9a46c).rotation.x=.197;for(const q of[-31.55,-30.45])bx(q,2.05,44.5,.06,.06,2.04,0xd32f2f).rotation.x=.197;
for(let k=0;k<3;k++)bx(-31,0,48.7+k*.4,1.4,1.05-.35*k,.4,0xc9a46c);
slide(-36,1.325,38.7,4.41,0x1e88e5,true,-.6155);slide(-27.75,.925,42,3.91,0x2e7d32,false,-.4636);for(const o of[-.35,.35])bx(-36+o,-.105,43.8,.06,3.61,.06,0xdddddd).rotation.x=-.34;for(let k=0;k<8;k++){const y=.4+k*.4;bx(-36,y-.025,44.4-y*.353,.7,.05,.05,0xdddddd)}
for(const x of[-47,-41])for(const q of[-1,1])bx(x,-.155,48+q*.7,.14,3.31,.14,0xd32f2f).rotation.x=-q*.437;bx(-44,2.93,48,6.4,.16,.16,0xd32f2f);for(const x of[-47,-41])bx(x,2.75,48,.2,.3,.2,0x8a8f94);
[-46,-44,-42].forEach((x,i)=>{const g=new T.Group();g.position.set(x,2.95,48);[-.25,.25].forEach(o=>{const m=new T.Mesh(new T.BoxGeometry(.04,2.4,.04),M(0x555555));m.position.set(o,-1.2,0);g.add(m)});const q=new T.Mesh(new T.BoxGeometry(.6,.08,.3),M([0xfdd835,0x1e88e5,0xe53935][i]));q.position.y=-2.4;g.add(q);sc.add(g);g.ph=i*1.5;SWG.push(g);ANIM.push(t=>{g.rotation.x=Math.sin(t*1.5+g.ph)*.5})});
{const g=new T.Group();g.position.set(-41,.35,43);g.add(new T.Mesh(new T.CylinderGeometry(1.5,1.5,.15,18),M(0x2e9e4f)));for(let i=0;i<4;i++){const b=new T.Mesh(new T.BoxGeometry(.06,.8,.06),M(0xdddddd));b.position.set(Math.cos(i*1.57)*1.1,.45,Math.sin(i*1.57)*1.1);g.add(b)}sc.add(g);MG=g;ANIM.push(t=>{g.rotation.y=t*.6})}
bx(-46,0,38,.3,.5,.3,0x555555);{const g=new T.Group();g.position.set(-46,.55,38);g.add(new T.Mesh(new T.BoxGeometry(3.4,.1,.4),M(0xd32f2f)));sc.add(g);ANIM.push(t=>{g.rotation.z=Math.sin(t*1.2)*.25})}
bx(-45,0,52.5,4,.12,3,0xf0d9a0);for(const[x,z,w,d]of[[-45,50.9,4.4,.2],[-45,54.1,4.4,.2],[-47.1,52.5,.2,3.4],[-42.9,52.5,.2,3.4]])bx(x,0,z,w,.35,d,0x8a5a2b);
/* wahana tambahan */
{const g=new T.Group();g.position.set(-30,0,33);const m=new T.Mesh(new T.CylinderGeometry(1.6,1.6,.5,16),M(0x1d6fd6)),t2=new T.Mesh(new T.CylinderGeometry(1.35,1.35,.06,16),M(0x222222));m.position.y=.25;t2.position.y=.53;g.add(m,t2);sc.add(g)}
const SPR=[];[-43,-41,-39].forEach((x,i)=>{const g=new T.Group(),c=[0xe53935,0xfdd835,0x43a047][i];g.position.set(x,0,32);const sp=new T.Mesh(new T.CylinderGeometry(.08,.08,.5,6),M(0x888888)),b=new T.Mesh(new T.BoxGeometry(.4,.4,.8),M(c)),h=new T.Mesh(new T.BoxGeometry(.3,.3,.3),M(c));sp.position.y=.25;b.position.y=.7;h.position.set(0,1,.45);g.add(sp,b,h);sc.add(g);SPR.push(g);ANIM.push(t=>{g.rotation.z=Math.sin(t*1.7+i)*.25})});
{const p=new T.Mesh(new T.ConeGeometry(1.7,2.6,4),new T.MeshBasicMaterial({color:0xd32f2f,wireframe:true}));p.position.set(-46.5,1.3,34);p.rotation.y=Math.PI/4;sc.add(p);bx(-46.5,0,34,.12,2.9,.12,0x888888)}
[[-36,31.2],[-36,32.2],[-36.5,33.2],[-35.5,33.2],[-36,34.2],[-36.5,35.2],[-35.5,35.2]].forEach(([x,z])=>{const m=new T.Mesh(new T.BoxGeometry(.8,.02,.8),M(0xffffff));m.position.set(x,.04,z);sc.add(m)});
bx(-24.4,0,36,.12,2.8,.12,0x555a60);bx(-24.8,2.3,36,.06,.7,1.0,0xffffff);{const r=new T.Mesh(new T.TorusGeometry(.26,.03,6,12),M(0xff7043));r.rotation.x=Math.PI/2;r.position.set(-25.1,2.15,36);sc.add(r)}
{const t2=new T.Mesh(new T.CylinderGeometry(.75,.75,3.2,14,1,true),new T.MeshStandardMaterial({color:0xff8f00,side:T.DoubleSide}));t2.rotation.z=Math.PI/2;t2.position.set(-47,.75,36.5);sc.add(t2)}
for(let i=0;i<4;i++)bx(-34+i*1.3,0,53.5+(i%2)*.4,1.1,.25+i*.08,.25,0x8a5a2b);
for(const z of[33,40,47,52]){bx(-23.6,0,z,.6,.5,2,0x2e7d32,0);bx(-23.2,.5,z,.1,.5,2,0x2e7d32)}
function picnic(x,z,u){bx(x,0,z,2,.75,.9,0xe8d9b5,0);bx(x,0,z-1,2,.45,.35,0xcfd8dc);bx(x,0,z+1,2,.45,.35,0xcfd8dc);if(u){bx(x,0,z,.08,2.4,.08,0x888888);bx(x,2.3,z,2.4,.12,2.4,[0xe53935,0x1d6fd6,0xfdd835][u%3])}}
[[-44,20,1],[-40,25,2],[-34,22,3],[-30,26,1],[-46,27,3]].forEach(([x,z,u])=>picnic(x,z,u));
/* kios es krim */
for(const[x,z]of[[-28.7,17.6],[-25.3,17.6],[-28.7,20.4],[-25.3,20.4]])bx(x,0,z,.16,2.4,.16,0xc0392b);
bx(-27,0,17.7,3.4,2.3,.15,0xfff1c9);bx(-29,0,19,.15,2.3,1.6,0xffe0f0);bx(-25,0,19,.15,2.3,1.6,0xffe0f0);
bx(-27,2.4,19,4,.16,3.2,0xf5f0e1);for(let i=0;i<8;i++){bx(-28.75+i*.5,2.56,19,.25,.06,3.2,i%2?0xffffff:0xe53935);bx(-28.75+i*.5,2.2,20.6,.25,.25,.06,i%2?0xffffff:0xe53935)}
for(let i=0;i<7;i++)bx(-28.5+i*.5,2.05,20.62,.12,.12,.12,lampM);
{const k2=new T.Mesh(new T.ConeGeometry(.3,.6,8),M(0xd9a441));k2.rotation.x=Math.PI;k2.position.set(-27,3.05,19);sc.add(k2);[[3.5,0xf8bbd0],[3.85,0xfff59d]].forEach(([y,c])=>{const b=new T.Mesh(new T.IcosahedronGeometry(.28,0),M(c));b.position.set(-27,y,19);sc.add(b)})}
bx(-27,0,20.3,3.4,1,.6,0xff80ab,0);bx(-27,1,20.3,3.6,.08,.7,0xfff1c9);
bx(-27.7,1.08,20.3,1.5,.4,.5,gl);[0xf8bbd0,0x6d4c41,0xc5e1a5,0xfff59d].forEach((c,i)=>bx(-28.3+i*.4,1.08,20.3,.3,.22,.35,c));bx(-26.3,1.08,20.3,.35,.5,.35,0xd9a441);
bx(-28,0,18.6,1.5,.95,.8,0xffffff,0);[0xf8bbd0,0x6d4c41,0xc5e1a5,0xfff59d,0xe91e63,0xb2dfdb].forEach((c,i)=>bx(-28.55+i*.22,.95,18.6,.2,.15,.5,c));
{const c=document.createElement("canvas");c.width=512;c.height=320;const g=c.getContext("2d");g.fillStyle="#fff7d6";g.fillRect(0,0,512,320);g.strokeStyle="#e53935";g.lineWidth=10;g.strokeRect(5,5,502,310);g.fillStyle="#e53935";g.font="bold 44px system-ui";g.textAlign="center";g.fillText("KIOS ES KRIM",256,60);g.fillStyle="#15331a";g.font="30px system-ui";g.fillText("Cone Rp 8.000   Cup Rp 10.000",256,110);g.font="24px system-ui";g.fillText("Tambah scoop Rp 3.000",256,146);
[["Vanila","#fff59d"],["Coklat","#6d4c41"],["Strawberry","#f48fb1"],["Matcha","#aed581"]].forEach(([n,col],i)=>{const x=70+i*125;g.fillStyle=col;g.beginPath();g.arc(x,215,32,0,6.3);g.fill();g.strokeStyle="#15331a";g.lineWidth=3;g.stroke();g.fillStyle="#15331a";g.font="22px system-ui";g.fillText(n,x,278)});
const m=new T.Mesh(new T.PlaneGeometry(2.6,1.6),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(-27,1.35,17.82);sc.add(m)}
lab("KIOS ES KRIM",-27,2.0,20.72,2.8,.4,"#e53935","#fff");
for(const x of[-28,-27,-26])bx(x,0,23.4,.45,.7,.45,[0xf8bbd0,0xfff59d,0xc5e1a5][Math.round(x+28)],0);
/* pusat pengolahan maggot BSF */
const n0=sc.children.length,c0=C[0].length;
const MW=0xc7cdc0;
bx(-39,0,-13,18,5,.3,MW,0);bx(-39,0,13,18,5,.3,MW,0);bx(-48,0,0,.3,5,26,MW,0);bx(-30,0,-4.5,.3,5,17,MW,0);bx(-30,0,11,.3,5,4,MW,0);bx(-30,3.9,6.5,.3,1.1,5,MW);
bx(-39,5,0,18.6,.3,26.6,0x4f7a4a);for(const x of[-44,-39,-34])bx(x,5.3,0,1.6,1,1.6,0x9aa0a6);
for(const x of[-45,-39,-33])for(const z of[-9,-3,3,9])bx(x,4.7,z,2.4,.08,.8,lampM);
for(const z of[-5,-2,1]){bx(-40,0,z,11,2.4,1,0x2d6ea8,0);for(let j=0;j<4;j++)bx(-40,.35+j*.55,z+.52,10.6,.3,.08,0xe8d9a8)}
bx(-37,0,-10.5,12,.9,1,0x555a60,0);bx(-37,.9,-10.5,12,.08,.9,0x222222);[0x43a047,0xfdd835,0x1d6fd6,0x757575].forEach((c,i)=>bx(-33+i*1.1,0,-12.2,.9,1,.8,c,0));
bx(-45,0,-10.5,3,2,2,0x2d6ea8,0);bx(-45,2,-10.5,1.6,.6,1.6,0x555a60);
bx(-45,0,7,4,3,4,gl,0);for(let i=0;i<3;i++)bx(-46+i*1,0,7,.6,.7,.6,0x43a047);
bx(-37,0,11.2,8,1,1.4,0x4e342e,0);bx(-37,0,9,8,.8,1.2,0x5d4037,0);
bx(-32.8,0,-6,2.4,.9,3.4,0xb0b5ba,0);for(let i=0;i<3;i++)bx(-32.8,.9,-7+i*1,.7,.4,.5,i%2?0xc9a46c:0x6d4c2a);
bx(-31.2,0,11.2,2,1,1.2,0xdeb887,0);[0xe53935,0x43a047,0xfdd835,0x8e24aa].forEach((c,i)=>bx(-31.8+i*.4,1,11.2,.3,.4,.3,c));
bx(-46.4,0,-11.5,2.4,.8,1,0x8a5a2b,0);
lab("PENGOLAHAN MAGGOT BSF",-29.8,4.4,0,9,1,"#2f7d4f","#fff").rotation.y=Math.PI/2;
bx(-23,-.29,6.5,14,.3,2.4,0xcfcfcf);/* proses maggot, kompos, daur ulang (satu papan alur) */
bx(-33,0,2.8,2.4,.15,1.8,0x9aa0a6,0);bx(-31.8,0,2.8,.3,1.1,.3,0x555a60);
bx(-44,0,3.4,2.4,.9,1.2,0xb0b5ba,0);for(let i=0;i<3;i++)bx(-44.8+i*.8,.9,3.4,.6,.1,.9,0x8d6e63);
bx(-39,0,3.4,3,1.3,.8,0x7a5a3a,0);for(let j=0;j<3;j++)bx(-39,.3+j*.4,3.4,2.8,.08,.7,0xe8d9a8);
[0x1d6fd6,0xfdd835,0x43a047,0x9e9e9e].forEach((c,i)=>bx(-47.1,0,-8+i*1.2,.8,1,.8,c,0));
{const c=document.createElement("canvas");c.width=640;c.height=440;const g=c.getContext("2d");g.fillStyle="#1f4d36";g.fillRect(0,0,640,440);g.strokeStyle="#ffd27a";g.lineWidth=8;g.strokeRect(6,6,628,428);g.fillStyle="#ffd27a";g.font="bold 34px system-ui";g.textAlign="center";g.fillText("ALUR PENGOLAHAN SISA MAKANAN",320,56);g.textAlign="left";
["Timbang dan catat sisa makanan","Pilah: organik dan anorganik","Cacah sampah organik","Beri makan larva maggot BSF","Panen, ayak, lalu keringkan","Kompos dan pematangan kasgot","Kemas jadi house brand dan jual","Anorganik dikirim ke daur ulang"].forEach((t,i)=>{const y=105+i*41;g.fillStyle="#e8642f";g.beginPath();g.arc(48,y-9,16,0,6.3);g.fill();g.fillStyle="#fff";g.font="bold 20px system-ui";g.textAlign="center";g.fillText(i+1,48,y-2);g.textAlign="left";g.font="26px system-ui";g.fillText(t,80,y)});
g.fillStyle="#ffd27a";g.font="italic 22px system-ui";g.textAlign="center";g.fillText("Hasilnya kembali menjadi pakan ternak dan pupuk kebun",320,425);
const m=new T.Mesh(new T.PlaneGeometry(6.5,4.47),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(-30.3,2.5,-3.5);m.rotation.y=-Math.PI/2;sc.add(m)}
lamp(-28,3);lamp(-28,10);lamp(-28,-10);sc.children.slice(n0).forEach(o=>{o.position.x-=5});C[0].slice(c0).forEach(c=>{c[0]-=5;c[1]-=5});bx(-18.5,-.29,6.5,5,.3,2.4,0xcfcfcf);
(function(){const x=-35,z=6.5,f=zz=>bx(x,0,zz,.08,3.85,2.5,0x6f7f8c),m=f(z-1.25),m2=f(z+1.25),c=[x-.15,x+.15,z-2.5,z+2.5];C[0].push(c);DR.push({m,m2,ax:"z",p:z,w:2.5,r:4.5,x,z,lv:0,k:0,c})})();
{const it=[0xe53935,0x8d6e63,0x43a047,0xfdd835,0x8d6e63].map(c=>{const m=new T.Mesh(new T.BoxGeometry(.4,.25,.4),M(c));sc.add(m);return m});ANIM.push(t=>{it.forEach((m,i)=>{m.position.set(-47.5+(t*.5+i*2.2)%11,1.05,-10.5)})})}[-33,-28,-23].forEach(x=>tree(x,3.4));[-33,-28].forEach(x=>tree(x,9.6));[-12,-8,-4,0].forEach(z=>tree(-30.5,z));
/* jalan lingkar, ternak, sawah dan kebun tambahan, lampu */
const AS=()=>new T.MeshStandardMaterial({map:nz("#3c4147",10,2,.1),roughness:.95});
bx(-8,-.295,57.5,116,.3,5,AS());bx(-60,-.3,-9,6,.3,142,AS());bx(-8,-.295,-79,116,.3,3,AS());
for(let i=0;i<28;i++)bx(-60,.02,-77.5+i*5,.2,.02,2.5,0xf1c40f);
for(let i=0;i<20;i++){bx(-48+i*5,.02,57.5,2.5,.02,.2,0xf1c40f);bx(-48+i*5,.02,-79,2.5,.02,.2,0xf1c40f)}
bx(-5.5,-.29,-43.2,87,.3,2,0xb08d5b);bx(0,-.29,-11,3,.3,4,0xb08d5b);
for(let z=-76;z<=56;z+=9)tree(52.5,z);for(let z=-76;z<=56;z+=10)if((z<22||z>44)&&Math.abs(z)>9&&z>-44)tree(37.5,z);for(let z=-76;z<=56;z+=10)if(Math.abs(z)>14)tree(-55,z);for(let x=-10;x<=36;x+=10)tree(x,52.5);
function riceX(x0,x1,z0,z1,c){const P=[];for(let x=x0;x<x1;x+=.8)for(let z=z0;z<z1;z+=.8)P.push([x+Math.random()*.2,z+Math.random()*.2]);const im=new T.InstancedMesh(new T.BoxGeometry(.1,.7,.1),M(c),P.length),d=new T.Object3D();P.forEach((q,i)=>{d.position.set(q[0],.4,q[1]);d.rotation.y=Math.random()*3;d.scale.y=.8+Math.random()*.5;d.updateMatrix();im.setMatrixAt(i,d.matrix)});sc.add(im)}
function padi(x0,x1,z0,z1,c){const cx=(x0+x1)/2,cz=(z0+z1)/2;bx(cx,-.3,cz,x1-x0+1.4,.3,z1-z0+1.4,0x6b4f2d);bx(cx,0,cz,x1-x0,.06,z1-z0,0x86b5a8);for(const x of[x0-.7,x1+.7])bx(x,0,cz,1,.35,z1-z0+1.4,0x8a6a42);for(const z of[z0-.7,z1+.7])bx(cx,0,z,x1-x0+1.4,.35,1,0x8a6a42);riceX(x0+.3,x1-.3,z0+.3,z1-.3,c)}
padi(-48.3,-38.2,-23,-16,0xd8c04a);padi(-48.3,-38.2,-32,-25,0x8fd14f);padi(-48.3,-38.2,-41,-34,0x6bbf3a);
function bedRow(z,ci){bx(20,0,z,29,.3,1.8,0x7a4f2b);const im=new T.InstancedMesh(new T.BoxGeometry(.5,.5,.5),M(KC[ci%6]),35),d=new T.Object3D();for(let k=0;k<35;k++){d.position.set(6.4+k*.8,.55,z);d.scale.y=.7+Math.random()*.6;d.updateMatrix();im.setMatrixAt(k,d.matrix)}im.castShadow=true;sc.add(im)}

/* peternakan */
function fence(x0,x1,z0,z1,gz){const h=1.1,t=.15,cx=(x0+x1)/2,cz=(z0+z1)/2,c=0xa5693a;bx(cx,0,z0,x1-x0,h,t,c,0);bx(cx,0,z1,x1-x0,h,t,c,0);bx(x0,0,cz,t,h,z1-z0,c,0);if(gz===undefined)bx(x1,0,cz,t,h,z1-z0,c,0);else{bx(x1,0,(z0+gz-1)/2,t,h,gz-1-z0,c,0);bx(x1,0,(gz+1+z1)/2,t,h,z1-gz-1,c,0)}}
const ANI=[],AP={sapi:[1.9,1.3,1.1,0xf2f2f2,.7,0x222222],kambing:[1.1,.8,.5,0xa0764d,.5,0x5d4632],domba:[1.2,.9,.8,0xfafafa,.4,0x444444],ayam:[.5,.4,.3,0xf5f5f5,.25,0xe53935],bebek:[.5,.35,.3,0xf7dc6f,.2,0xff8f00],kelinci:[.55,.4,.35,0xe8e8e8,.2,0xf4a7a1],kuda:[2,1.4,.8,0x8b5a2b,1.1,0x3b2a20]};
function animal(t,b){const[L,h,w,c,lh,ac]=AP[t],g=new T.Group(),m=(W,H,D,cl,x,y,z)=>{const o=new T.Mesh(new T.BoxGeometry(W,H,D),M(cl));o.position.set(x,y,z);o.castShadow=L>1;g.add(o)};
m(w,h,L,c,0,lh+h/2,0);m(w*.8,h*.8,w*.9,c,0,lh+h*.95,L/2+w*.3);m(w*.8,lh,.14,0x6b5b4b,0,lh/2,L*.3);m(w*.8,lh,.14,0x6b5b4b,0,lh/2,-L*.3);m(w*.7,h*.3,L*.35,ac,0,lh+h+.05,-L*.1);
g.position.set(b[0]+Math.random()*(b[1]-b[0]),0,b[2]+Math.random()*(b[3]-b[2]));g.b=b;g.wt=Math.random()*3;g.t=t;g.dm={L,h,w,lh};sc.add(g);ANI.push(g)}
const pop=(t,n,b)=>{for(let i=0;i<n;i++)animal(t,b)};
/* lift vertical farming */
bx(25,3.55,0,9.8,.25,11.8,0xdddddd);bx(25,7.35,0,9.8,.25,11.8,0xdddddd);
for(const[x,z]of[[28.4,-.8],[29.6,-.8],[28.4,.8],[29.6,.8]])bx(x,0,z,.1,12,.1,0x9aa0a6);
const GC=new T.Group();GC.position.set(29,0,0);[[1.2,.1,1.2,0x1d6fd6,.05],[1.2,.08,1.2,0x9aa0a6,2.4]].forEach(([w,h,d,c,y])=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.y=y;GC.add(m)});
[-.6,.6].forEach(x=>{const m=new T.Mesh(new T.BoxGeometry(.04,2.3,1.2),gl);m.position.set(x,1.2,0);GC.add(m)});sc.add(GC);
/* lampu */
const LP=[];for(let k=-4;k<=4;k++)LP.push([39.2,-9+14*k],[48.8,-9+14*k],[-56.3,-9+14*k],[-63.7,-9+14*k]);[-35,-21,-7,7,21,35].forEach(x=>LP.push([x,54.2],[x,60.8],[x,-77.2],[x,-80.8]));
[-12,0,12].forEach(x=>[21.1,33.1,45.1].forEach(z=>LP.push([x,z])));[-20.5,20.5].forEach(x=>[21.1,33.1,45.1].forEach(z=>LP.push([x,z])));[-12,0,12].forEach(x=>LP.push([x,51.5]));
LP.push([28,24.5],[28,29.7],[28,36.5],[28,41.7],[38,24.5],[38,29.7],[38,36.5],[38,41.7],[34,-12],[34,12]);
[-14,-26,-38].forEach(z=>LP.push([-2.6,z],[2.6,z]));[-32.3,-17.3,-2.3,12.7,27.7].forEach(x=>LP.push([x,-44.9]));
LP.forEach(([x,z])=>lamp(x,z));
/* peternakan di belakang */
function fenceZ(x0,x1,z0,z1,gx){const h=1.1,t=.15,cx=(x0+x1)/2,cz=(z0+z1)/2,c=0xa5693a;bx(cx,0,z0,x1-x0,h,t,c,0);bx(x0,0,cz,t,h,z1-z0,c,0);bx(x1,0,cz,t,h,z1-z0,c,0);bx((x0+gx-1)/2,0,z1,gx-1-x0,h,t,c,0);bx((gx+1+x1)/2,0,z1,x1-gx-1,h,t,c,0)}
function fgate(x,z){const m=bx(x,0,z,1.98,1.1,.08,0xc9854a),c=[x-1,x+1,z-.1,z+.1];C[0].push(c);DR.push({m,ax:"x",r:3,x,z,lv:0,p:x,k:0,c})}
const pen=(x0,x1,gx,L,r)=>{const z0=r?-76:-58,z1=r?-62:-47;fenceZ(x0,x1,z0,z1,gx);fgate(gx,z1);L.forEach(([t,n])=>pop(t,n,[x0+1,x1-1,z0+1,z1-1]))};
pen(-48,-38,-43,[["sapi",4]]);pen(-33,-23,-28,[["kambing",5]]);pen(-18,-8,-13,[["domba",5]]);pen(-3,7,2,[["ayam",8]]);pen(12,22,17,[["bebek",5]]);pen(27,37,32,[["kelinci",6]]);
pen(-48,-35,-41.5,[["sapi",5]],1);pen(-30,-17,-23.5,[["kuda",3]],1);pen(-12,1,-5.5,[["domba",4],["kambing",4]],1);pen(6,19,12.5,[["ayam",10]],1);pen(24,37,30.5,[["bebek",6]],1);
bx(2,0,-56,3,1.6,1.8,0xa5693a,0);bx(17,0,-52.5,6,.05,4,0x3aa6e8);bx(32,0,-56,3,.8,1.2,0xc39a6b,0);bx(12.5,0,-74,4,1.8,2.2,0xa5693a,0);bx(30.5,0,-69,10,.05,8,0x3aa6e8);bx(-23.5,0,-74,5,2,2.5,0xa5693a,0);bx(-41.5,0,-74,6,2.2,2.5,0xa5693a,0);bx(-5.5,0,-74,5,2,2.5,0xa5693a,0);[[2,-55.1],[12.5,-72.8],[-23.5,-72.7],[-41.5,-72.7],[-5.5,-72.7]].forEach(([x,z])=>bx(x,1.45,z,.4,.1,.2,lampM));
[-35.5,-20.5,-5.5,9.5,24.5].forEach(x=>lamp(x,-52.5));[-32.5,-14.5,3.5,21.5].forEach(x=>lamp(x,-69));[["KANDANG SAPI",-43],["KANDANG KAMBING",-28],["KANDANG DOMBA",-13],["KANDANG AYAM",2],["KANDANG BEBEK",17],["KANDANG KELINCI",32]].forEach(([t,x])=>sg(t,x+3.2,-45.8));[["PADANG SAPI",-41.5],["PADANG KUDA",-23.5],["PADANG DOMBA & KAMBING",-5.5],["PADANG AYAM",12.5],["KOLAM BEBEK",30.5]].forEach(([t,x])=>sg(t,x+4.5,-60.5));bx(-5.5,-.29,-60,87,.3,3.4,0xb08d5b);
bx(44,-.3,-9,8,.3,142,new T.MeshStandardMaterial({map:nz("#3c4147",12,2,.1),roughness:.95}));for(let i=0;i<28;i++)bx(44,.02,-77.5+i*5,.2,.02,2.5,0xf1c40f);
const RC=[0,1].map(i=>{const g=new T.Group();[[1.8,.7,3.8,.35,[0xe74c3c,0x3498db][i]],[1.5,.55,2,.95,0x9fd8ff]].forEach(([w,h,d,y,c])=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.y=y;m.castShadow=true;g.add(m)});g.position.set(42.2+i*3.6,0,i?30:-30);g.rotation.y=i?Math.PI:0;sc.add(g);return g});
const cl=[0,1,2,3,4].map(i=>{const g=new T.Group();for(let j=0;j<3;j++){const m=new T.Mesh(new T.BoxGeometry(6+j*2,2,4),new T.MeshBasicMaterial({color:0xffffff}));m.position.set(j*3-3,j%2,0);g.add(m)}g.position.set(-70+i*35,30+i%2*6,-30+i*12);sc.add(g);return g});
/* avatar */
const FC=document.createElement("canvas");FC.width=FC.height=64;{const g=FC.getContext("2d");g.fillStyle="#f5cd30";g.fillRect(0,0,64,64);g.fillStyle="#222";g.fillRect(18,22,6,10);g.fillRect(40,22,6,10);g.lineWidth=4;g.strokeStyle="#222";g.beginPath();g.arc(32,34,12,.2,Math.PI-.2);g.stroke()}
const FT=new T.CanvasTexture(FC);
function av(shirt,pants,hat,hr){const g=new T.Group(),a=new T.Group();g.add(a);
const P=(w,h,d,c,x,y)=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.set(x,y,0);a.add(m)};
const lb=(w,h,c,x,y)=>{const p=new T.Group();p.position.set(x,y,0);const m=new T.Mesh(new T.BoxGeometry(w,h,.5),M(c));m.position.y=-h/2;p.add(m);a.add(p);return p};
P(1.1,1.1,.5,shirt,0,1.95);const hm=[0,1,2,3,4,5].map(i=>i==4?new T.MeshBasicMaterial({map:FT}):M(0xf5cd30));
const hd=new T.Mesh(new T.BoxGeometry(.75,.75,.75),hm);hd.position.y=2.9;a.add(hd);if(hat)P(.8,.5,.8,0xffffff,0,3.45);else P(.8,.22,.8,hr||0x3b2a20,0,3.3);
g.l1=lb(.5,1.4,pants,-.28,1.4);g.l2=lb(.5,1.4,pants,.28,1.4);g.a1=lb(.45,1.1,shirt,-.8,2.5);g.a2=lb(.45,1.1,shirt,.8,2.5);
g.scale.setScalar(.45);g.traverse(o=>{o.castShadow=true});sc.add(g);return g}
const me=av(0x1d6fd6,0x2e8b3d,false);
const chefs=[[-9.5,-6.4],[-5,-6.4]].map(([x,z])=>{const c=av(0xffffff,0x333333,true);c.position.set(x,4,z);return c});
const cash=av(0xe8642f,0x333333,false);cash.position.set(7,0,6.4);cash.rotation.y=Math.PI;
const SC=[0xe74c3c,0x9b59b6,0x16a085,0xf39c12,0x2c3e50,0xd35400,0x8e44ad,0x27ae60];
/* kendaraan, pengunjung, penghuni */
function mkCar(c){const g=new T.Group();[[1.8,.7,3.8,.35,c],[1.5,.55,2,.95,0x9fd8ff]].forEach(([w,h,d,y,cl])=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(cl));m.position.y=y;m.castShadow=true;g.add(m)});sc.add(g);return g}
const CARS=[],VIS=[],IDL=[];let vid=0;
function drive(c,dt){const q=c.q[0];if(!q)return;const dx=q[0]-c.position.x,dz=q[1]-c.position.z,e=Math.hypot(dx,dz);if(e<.4){if(q[3]&&((c.w=(c.w||0)+dt)<q[3]))return;c.w=0;c.q.shift();return}c.position.x+=dx/e*6*dt;c.position.z+=dz/e*6*dt;if(!q[2]){let d=Math.atan2(dx,dz)-c.rotation.y;d=Math.atan2(Math.sin(d),Math.cos(d));c.rotation.y+=d*Math.min(1,dt*5)}}
function walk(a,dt,t){const s=a.q[0];if(!s)return;const sw=(k,v)=>{a.l1.rotation.x=k;a.l2.rotation.x=-k;a.a1.rotation.x=v===undefined?-k:v;a.a2.rotation.x=k};
if(s[0]=="go"){const dx=s[1]-a.position.x,dz=s[2]-a.position.z,e=Math.hypot(dx,dz);if(e<.2){a.q.shift();return}a.position.x+=dx/e*2.2*dt;a.position.z+=dz/e*2.2*dt;let d=Math.atan2(dx,dz)-a.rotation.y;d=Math.atan2(Math.sin(d),Math.cos(d));a.rotation.y+=d*Math.min(1,dt*10);sw(Math.sin(t*9+a.id)*.7)}
else if(s[0]=="w"){s[1]-=dt;const m=s[2];if(m>=2){const th=m==2?.8:m==3?.55:.2;a.children[0].rotation.x=th;a.l1.rotation.x=a.l2.rotation.x=-th;if(m==4){a.a1.rotation.x=-1.4;a.a2.rotation.x=-.2;if(a.can)a.can.rotation.x=.4+Math.sin(t*2)*.1}else{a.a1.rotation.x=-th+Math.sin(t*3+a.id)*.4;a.a2.rotation.x=-th+Math.cos(t*3+a.id)*.4}}else sw(0,m?-1.3+Math.sin(t*3)*.15:0);if(s[1]<=0){a.children[0].rotation.x=0;a.q.shift()}}else if(s[0]=="t"){s[1]-=dt;s[2](a,t,s);if(s[1]<=0){if(s[4])s[4](a);a.q.shift()}}
else if(s[0]=="y"){s.t=(s.t||0)+dt/1.2;if(s.f===undefined)s.f=a.position.y;a.position.y=s.f+(s[1]-s.f)*Math.min(1,s.t);sw(0);if(s.t>=1)a.q.shift()}
else if(s[0]=="sit"){if(!s.i){s.i=1;a.position.set(s[1],4.07,s[2]);a.rotation.y=s[3];a.l1.rotation.x=a.l2.rotation.x=-1.5;a.a1.rotation.x=a.a2.rotation.x=-.6}s[4]-=dt;if(s[4]<=0){a.position.y=4;a.l1.rotation.x=a.l2.rotation.x=a.a1.rotation.x=a.a2.rotation.x=0;s[5].u=0;a.q.shift()}}
else if(s[0]=="f"){s[1]();a.q.shift()}}
const SEATS=[],STT=["-8.1,1,0","-8.1,1,1","-4.7,4,0","-11.5,7,1","-8.1,7,0"];
for(let r=0;r<3;r++)for(let c=0;c<3;c++)for(const q of[0,1]){const tx=+(-11.5+c*3.4).toFixed(1),tz=+(1+r*3).toFixed(1);if(!STT.includes(tx+","+tz+","+q))SEATS.push({x:tx,z:tz+(q?1.3:-1.3),r:q?Math.PI:0,gx:tx+1.7,u:0})}
function spawn(){const fr=FS.filter(f=>!f.u);if(!fr.length)return;const sl=fr[Math.random()*fr.length|0];sl.u=1;
const car=mkCar(cc[Math.random()*7|0]);car.position.set(42.2,0,-76);car.q=[[42.2,24],[41,27.1],[34,27.1,0,1.5],[sl.x,27.1],[sl.x,sl.z]];CARS.push(car);
const a=av(SC[Math.random()*8|0],[0x2b3a55,0x37474f,0x4e342e][Math.random()*3|0],false);a.visible=false;a.id=vid++;a.q=[];VIS.push({car,a,sl,st:0})}
function plan(v){const{a,sl}=v,sx=sl.x+1.1,q=a.q,go=(x,z)=>q.push(["go",x,z]);a.visible=true;a.position.set(sx,0,sl.z);
[[sx,27.1],[18.8,27.1],[18.8,14.5],[0,14.5],[0,10.6],[0,7.5]].forEach(p=>go(...p));go(10,6.9);q.push(["f",()=>take(a)]);go(0,7.5);
const near=PR.filter(p=>p[0]<4),shop=()=>{const p=near[Math.random()*near.length|0],zs=p[1]>6?5.9:p[1]+1.9;go(0,zs);go(p[0],zs);q.push(["w",2,1]);go(0,zs)};
shop();shop();go(0,3.6);go(6,3.6);q.push(["w",2.5,1]);go(9,3.6);go(10,6.9);q.push(["f",()=>ret(a)]);go(9,3.6);
const fs=SEATS.filter(x=>!x.u),s=fs[Math.random()*fs.length|0];
if(s&&Math.random()<.6){s.u=1;const zb=[-2.05,.65,3.35,6.05][Math.random()*4|0];
[[3.5,3.6],[3.5,-6.5],[11.5,-6.5]].forEach(p=>go(...p));q.push(["y",4]);
[[5,-6.5],[5,zb],[6.6,zb]].forEach(p=>go(...p));q.push(["w",3,1]);
[[5,zb],[5,-1.2],[s.gx,-1.2],[s.gx,s.z],[s.x,s.z]].forEach(p=>go(...p));q.push(["sit",s.x,s.z,s.r,20+Math.random()*15,s]);
[[s.gx,s.z],[s.gx,-1.2],[5,-1.2],[5,-6.5],[11.5,-6.5]].forEach(p=>go(...p));q.push(["y",0]);
[[3.5,-6.5],[3.5,7],[0,8.5]].forEach(p=>go(...p))}else{go(0,3.6);go(0,8.5)}
[[0,10.6],[0,14.5],[18.8,14.5],[18.8,27.1],[sx,27.1],[sx,sl.z]].forEach(p=>go(...p));
q.push(["f",()=>{a.visible=false;v.st=2;v.car.q=[[sl.x,27.1,1],[18.8,27.1],[18.8,39.1],[34,39.1,0,1.5],[45.8,39.1],[45.8,-78]]}])}
function mk(sh,x,z,poi,hub){const a=av(sh,0x2b3a55,false);a.position.set(x,0,z);a.q=[];a.id=IDL.length+50;a.poi=poi;a.hub=hub;IDL.push(a)}
const rp=(f)=>[...Array(8)].map(()=>f());
mk(0xe74c3c,-6,1.9,[[-11,-2.1],[-7,-2.1],[-4,-2.1],[-11,1.9],[-7,1.9],[-4,1.9],[-9,5.9],[-4,5.9]].map(p=>[...p,3,1]),1);
mk(0x16a085,-4,-2.1,[[-11,-2.1],[-7,-2.1],[-4,-2.1],[-11,1.9],[-7,1.9],[-4,1.9],[-9,5.9],[-4,5.9]].map(p=>[...p,3,1]),1);
mk(0xf39c12,11.3,2,[[11.3,5.2,3,1],[11.3,-.5,3,1],[11.3,2.2,3,1]]);
mk(0x8e44ad,-12,10.9,[[-12,10.9,3,0],[12,12.9,3,0],[0,14.5,2,0],[-6,10.9,4,0],[8,10.9,3,0]]);
mk(0x2c3e50,25,8,[[25,8,2,0],[25,15,6,1],[25,20.5,2,0]]);
mk(0xd35400,-24,-2.5,[[-24,-2.5,3,1],[-20,2.5,3,1],[-24,2.5,3,1],[-20,-2.5,3,1]]);
const TRIP=[["go",3.5,3.6],["go",3.5,-6.5],["go",11.5,-6.5],["y",4],["go",5,-6.5],["go",5,3.35],["go",6.6,3.35],["w",3,1],["go",5,3.35],["go",5,-6.5],["go",11.5,-6.5],["y",0],["go",3.5,-6.5],["go",3.5,6]];
(function(){const c=av(0x26a69a,0x2b3a55,false);c.position.set(4,0,7.6);c.q=[];c.id=77;c.poi=[[-8,1.9,3,1],[-4,1.9,3,1],[-9,5.9,3,1],[-4,5.9,3,1],[-8,-2.1,3,1],[-4,-2.1,3,1]];c.hub=1;c.trip=1;
const e=av(0xb39ddb,0x6d4c41,false,0xdddddd);e.l1.rotation.x=e.l2.rotation.x=-1.5;e.a1.rotation.x=e.a2.rotation.x=-.6;
const g=new T.Group();[[.7,.08,.7,0x37474f,0,.55,0],[.7,.7,.08,0x37474f,0,.9,-.32],[.06,.7,.7,0x222222,-.4,.4,0],[.06,.7,.7,0x222222,.4,.4,0],[.5,.05,.3,0x555555,0,.2,.55],[.06,.25,.25,0x222222,-.3,.13,.45],[.06,.25,.25,0x222222,.3,.13,.45]].forEach(([w,h,d,col,x,y,z])=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(col));m.position.set(x,y,z);m.castShadow=true;g.add(m)});sc.add(g);c.ch=g;c.el=e;IDL.push(c)})();
(function(){const a=av(0x2f7d4f,0x333333,false);a.position.set(-18,-4,-5);a.q=[];a.id=88;a.cyc=[["go",-24,-7.4],["y",0],["go",-17,-5.2],["go",-13,-5.2],["go",-13,1.9],["go",-8,1.9],["w",3,1],["go",-13,1.9],["go",-13,-5.2],["go",-17,-5.2],["go",-24,-7.4],["y",-4],["go",-18,-5],["w",8,1]];IDL.push(a)})();
function farmer(sh,x,z,f,cc){const a=av(sh,0x4e342e,false);a.position.set(x,0,z);a.q=[];a.id=IDL.length+50;a.farm=f;const g=a.children[0],bm=(w,h,d,col,px,py,pz)=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(col));m.position.set(px,py,pz);g.add(m)};
const c=new T.Mesh(new T.ConeGeometry(.8,.4,12),M(cc));c.position.y=3.5;g.add(c);
if(f.m==3){bm(.8,.5,.6,0xb5833f,.9,1.2,.1);bm(.6,.15,.4,0xe53935,.9,1.5,.1);bm(.4,.15,.3,0x43a047,.9,1.5,.35)}
if(f.m==4){const cn=new T.Group();cn.position.set(-.8,2.2,1.25);const b=new T.Mesh(new T.BoxGeometry(.5,.45,.5),M(0x2e9e4f));cn.add(b);const sp=new T.Mesh(new T.BoxGeometry(.1,.1,.6),M(0x2e9e4f));sp.position.z=.5;cn.add(sp);g.add(cn);a.can=cn;a.drops=[0,1,2,3].map(()=>{const d=new T.Mesh(new T.BoxGeometry(.06,.1,.06),M(0x4aa3d6));d.visible=false;sc.add(d);return d})}
IDL.push(a)}
farmer(0x27ae60,-30,-20,{x0:-34,x1:-8,zs:[-19.5,-28.5,-37.5],j:5,m:2},0xe0c070);farmer(0xf1c40f,-12,-30,{x0:-34,x1:-8,zs:[-19.5,-28.5,-37.5],j:5,m:2},0xe0c070);
farmer(0x1abc9c,10,-20.1,{x0:7,x1:33,zs:[-20.1,-24.3,-28.5],m:3},0x2e7d32);farmer(0xe67e22,20,-32.7,{x0:7,x1:33,zs:[-32.7,-36.9],m:4},0x2e7d32);
function kid(x,z,sh){const a=av(sh,0x2b3a55,false);a.scale.setScalar(.32);a.position.set(x,0,z);a.q=[];a.id=IDL.length+50;a.kid=1;IDL.push(a)}
[0xe53935,0x1d6fd6,0xfdd835,0x43a047,0xf06292,0xff8f00,0x8e24aa].forEach((c,i)=>kid(-44+i*2,50,c));
[[-23.4,33],[-23.4,40],[-23.4,47]].forEach(([x,z],i)=>{const a=av(SC[i+2],0x37474f,false);a.position.set(x,-.1,z);a.rotation.y=-Math.PI/2;a.l1.rotation.x=a.l2.rotation.x=-1.5;a.a1.rotation.x=a.a2.rotation.x=-.6});
function take(a){const b=[...BKS].reverse().find(x=>x.visible);if(!b)return;b.visible=false;a.bk=b;const m=new T.Mesh(new T.BoxGeometry(.8,.45,.6),M(b.userData.c));m.position.set(0,1.5,.95);a.children[0].add(m);a.hold=m}
function ret(a){if(a.hold){a.children[0].remove(a.hold);a.hold=null}if(a.bk){a.bk.visible=true;a.bk=null}}
function FM(a){const f=a.farm,q=a.q,zc=f.zs[Math.random()*f.zs.length|0],d=Math.random()<.5?1:-1;let x=d>0?f.x0:f.x1;if(f.m==2){const z=zc+(Math.random()-.5)*5;q.push(["go",x,z]);for(let k=0;k<9;k++){q.push(["w",2+Math.random()*1.5,2]);x+=d*1.1;q.push(["go",x,z])}}else{const s=Math.random()<.5?-1:1,z=zc+s*.7;q.push(["go",x,z]);for(let k=0;k<7;k++){q.push(["f",()=>{a.rotation.y=s<0?Math.PI:0}],["w",3+Math.random()*2,f.m]);x+=d*1.5;q.push(["go",x,z])}}}
function KP(a){const r=Math.random(),q=a.q,go=(x,z)=>q.push(["go",x,z]);
if(r<.12){go(-27+(Math.random()-.5)*2,21.9);q.push(["w",2.5,1],["f",()=>cone(a)]);go(-34+Math.random()*10,24);q.push(["w",7,0],["f",()=>drop(a)])}else if(r<.3){const i=Math.random()*3|0,g=SWG[i];go(-46+i*2,49.7);q.push(["t",5+Math.random()*5,(a,t)=>{const th=g.rotation.x;a.position.set(g.position.x,g.position.y-2.4*Math.cos(th)-.4,g.position.z-2.4*Math.sin(th));a.rotation.y=0;a.l1.rotation.x=a.l2.rotation.x=-1.3+Math.sin(t*3)*.3;a.a1.rotation.x=a.a2.rotation.x=-.5},0,a=>{a.l1.rotation.x=a.l2.rotation.x=0;a.position.y=0;a.position.z=49.7}])}
else if(r<.55){go(-38.7,43);q.push(["t",7,(a)=>{const th=MG.rotation.y;a.position.set(-41+1.0*Math.cos(th),0,43-1.0*Math.sin(th));a.l1.rotation.x=a.l2.rotation.x=-1.2;a.rotation.y=th+1.57},0,a=>{a.l1.rotation.x=a.l2.rotation.x=0;a.position.set(-38.6,0,43)}])}
else if(r<.8){go(-36,44.5);q.push(["t",1.6,(a,t,s)=>{const u=1-s[1]/1.6;a.position.y=2.6*u;a.position.z=44.4-.9*u;a.rotation.y=Math.PI;a.a1.rotation.x=a.a2.rotation.x=-1.5+Math.sin(t*8)*.3;a.l1.rotation.x=Math.sin(t*8)*.6;a.l2.rotation.x=-a.l1.rotation.x},1.6,a=>{a.a1.rotation.x=a.a2.rotation.x=0;a.l1.rotation.x=a.l2.rotation.x=0}]);go(-36,41.6);q.push(["t",1.3,(a,t,s)=>{const u=1-s[1]/1.3;a.position.z=40.6-3.7*u;a.position.y=2.6*(1-u);a.l1.rotation.x=a.l2.rotation.x=-1.2},1.3,a=>{a.l1.rotation.x=a.l2.rotation.x=0;a.position.y=0}]);go(-36,36.5)}
else if(r<.9){go(-45,52.5);q.push(["w",5,2])}else if(r<.96){go(-30,34.7);q.push(["t",5,(a,t)=>{a.position.set(-30,.55+Math.abs(Math.sin(t*5))*1.1,33);a.a1.rotation.x=a.a2.rotation.x=-2.5+Math.sin(t*10)*.4;a.l1.rotation.x=a.l2.rotation.x=0},0,a=>{a.position.y=0;a.position.z=34.7;a.a1.rotation.x=a.a2.rotation.x=0}])}else{go(-48+Math.random()*24,31+Math.random()*23);q.push(["w",1+Math.random()*2,0])}}

function life(dt,t){if(VIS.length<4&&((life.cd=(life.cd||0)-dt)<0)){spawn();life.cd=8+Math.random()*8}
for(const v of VIS.slice()){drive(v.car,dt);if(v.st==0&&!v.car.q.length){v.st=1;plan(v)}else if(v.st==1)walk(v.a,dt,t);else if(v.st==2&&!v.car.q.length){sc.remove(v.car);sc.remove(v.a);CARS.splice(CARS.indexOf(v.car),1);v.sl.u=0;VIS.splice(VIS.indexOf(v),1)}}
if(near(29,0,2))GC.position.y=pl.y;if(near(-24,-7.4,2))GS.position.y=pl.y;ANIM.forEach(f=>f(t));act2(dt,t);
for(const o of DR){const hit=[{x:pl.x,z:pl.z,y:pl.y}].concat(IDL.map(a=>({x:a.position.x,z:a.position.z,y:a.position.y})),VIS.map(v=>({x:v.a.position.x,z:v.a.position.z,y:v.a.position.y}))).some(q=>Math.hypot(q.x-o.x,q.z-o.z)<o.r&&Math.abs(q.y-LY[o.lv])<1.5);o.k+=((hit?1:0)-o.k)*Math.min(1,dt*5);if(o.m2){const w=o.w||3,a=o.ax||"x",q=o.p===undefined?o.x:o.p;o.m.position[a]=q-w/2-w*o.k;o.m2.position[a]=q+w/2+w*o.k}else o.m.position[o.ax]=o.p+2*o.k;const L=C[o.lv],i=L.indexOf(o.c);if(o.k>.5){if(i>=0)L.splice(i,1)}else if(i<0)L.push(o.c)}
for(const g of ANI){if(g.hop>0){g.hop-=dt;g.position.y=Math.abs(Math.sin(g.hop*8))*.4}else if(g.position.y)g.position.y=0;if(g.wt>0){g.wt-=dt;continue}if(!g.tg)g.tg=[g.b[0]+Math.random()*(g.b[1]-g.b[0]),g.b[2]+Math.random()*(g.b[3]-g.b[2])];const dx=g.tg[0]-g.position.x,dz=g.tg[1]-g.position.z,e=Math.hypot(dx,dz);if(e<.3){g.tg=null;g.wt=2+Math.random()*6}else{g.position.x+=dx/e*.8*dt;g.position.z+=dz/e*.8*dt;let d=Math.atan2(dx,dz)-g.rotation.y;d=Math.atan2(Math.sin(d),Math.cos(d));g.rotation.y+=d*Math.min(1,dt*4)}}
for(const a of IDL){if(!a.q.length){if(a.kid)KP(a);else if(a.farm)FM(a);else if(a.cyc)a.cyc.forEach(s=>a.q.push(s.slice()));else if(a.trip&&Math.random()<.3)TRIP.forEach(s=>a.q.push(s.slice()));else{const p=a.poi[Math.random()*a.poi.length|0];if(a.hub){a.q.push(["go",0,a.position.z],["go",0,p[1]])}a.q.push(["go",p[0],p[1]],["w",p[2]*(.5+Math.random()),p[3]])}}walk(a,dt,t);if(a.drops){const on=a.q[0]&&a.q[0][0]=="w"&&a.q[0][2]==4;a.drops.forEach((d,i)=>{d.visible=!!on;if(on){const u=(t*1.6+i/4)%1,fx=Math.sin(a.rotation.y),fz=Math.cos(a.rotation.y);d.position.set(a.position.x+fx*(.75+.3*u),1.15-u*1.1,a.position.z+fz*(.75+.3*u))}})}if(a.ch){a.ch.position.set(a.position.x+Math.sin(a.rotation.y)*1.05,a.position.y,a.position.z+Math.cos(a.rotation.y)*1.05);a.ch.rotation.y=a.rotation.y;a.el.position.set(a.ch.position.x,a.ch.position.y-.05,a.ch.position.z);a.el.rotation.y=a.rotation.y}}}
[[-8.1,1,0],[-8.1,1,1],[-4.7,4,0],[-11.5,7,1],[-8.1,7,0]].forEach(([x,z,q],i)=>{const d=av(SC[(i+3)%8],0x37474f,false);d.position.set(x,4.07,z+(q?1.3:-1.3));d.rotation.y=q?Math.PI:0;d.l1.rotation.x=d.l2.rotation.x=-1.5;d.a1.rotation.x=d.a2.rotation.x=-.6});
/* kontrol */
const pl={x:0,y:0,z:16,vy:0,lv:0,rot:Math.PI},IN={x:0,y:0},K={};let yaw=0,tw=null,jr=false,mv=0;
const js=$("#js"),kn=$("#kn");let ja=false;
function jm(e){const r=js.getBoundingClientRect();let dx=e.clientX-(r.left+60),dy=e.clientY-(r.top+60);const l=Math.hypot(dx,dy),m=Math.min(l,40);if(l>0){dx*=m/l;dy*=m/l}kn.style.transform=`translate(${dx}px,${dy}px)`;IN.x=dx/40;IN.y=-dy/40}
js.onpointerdown=e=>{ja=true;js.setPointerCapture(e.pointerId);jm(e)};js.onpointermove=e=>{if(ja)jm(e)};js.onpointerup=js.onpointercancel=()=>{ja=false;kn.style.transform="";IN.x=IN.y=0};
let dr=false,lx=0,ly=0;const cv=R.domElement;
cv.onpointerdown=e=>{dr=true;lx=e.clientX;ly=e.clientY;cv.setPointerCapture(e.pointerId)};cv.onpointermove=e=>{if(dr){yaw-=(e.clientX-lx)*.006;lx=e.clientX;if(FP)pitch=Math.max(-1.2,Math.min(1.2,pitch-(e.clientY-ly)*.005));ly=e.clientY}};cv.onpointerup=cv.onpointercancel=()=>dr=false;
const OR=[0,1],OG=[0,3,4],OS=[2,0],near=(x,z,r)=>Math.hypot(pl.x-x,pl.z-z)<r;function ride(d){if(tw)return;const O=near(11.5,-6.5,3)?OR:near(29,0,2)?OG:near(-24,-7.4,2.2)?OS:null;if(!O)return;const i=O.indexOf(pl.lv)+d;if(i<0||i>=O.length)return;tw={f:pl.y,to:LY[O[i]],l:O[i],t:0}}
addEventListener("keydown",e=>{if(!MD.hidden)return;const k=e.key.length==1?e.key.toLowerCase():e.key;K[k]=true;if(k==" "){jr=true;e.preventDefault()}if(k=="e")ride(1);if(k=="q")ride(-1);if(k=="f"&&ACT&&ACT.fn)ACT.fn();if(k=="v")togPOV();if(k=="c")togCR()});
addEventListener("keyup",e=>{K[e.key.length==1?e.key.toLowerCase():e.key]=false});
$("#bj").onpointerdown=()=>jr=true;$("#bl").onclick=()=>ride(1);$("#bd").onclick=()=>ride(-1);
let night=false;
function setT(n){night=n;sc.background=n?SKN:SKD;sc.fog.color.set(n?0x1c2a4a:0xcfeaff);hemi.intensity=n?.5:.75;sun.intensity=n?.12:.95;sun.color.set(n?0x8fa8ff:0xfff3dc);PL.forEach((l,i)=>l.intensity=n?1.1:([.5,.9,.4,0,.9][i]||0));lampM.emissiveIntensity=n?3:.35;POOL.opacity=n?.35:0;$("#bn").textContent=n?"Siang":"Malam"}
$("#bn").onclick=()=>setT(!night);
setT(false);
/* zona */
const Zn=[
["titip",0,35,0,9,"Kebun titip tanam","Titipkan tanamanmu: beri nama dan pilih sayur atau buah. Tanaman tumbuh selagi kamu pergi. Kembali lagi untuk melihat progres dan memanennya."],["pancing",0,25,15,4,"Pemancingan","Tekan Mancing di deck. Tarik tepat saat ikan menyambar, lalu beli ikan hasil pancinganmu."],["adopsi",0,-5.5,-60,45,"Adopsi hewan","Dekati kandang lalu tekan Adopsi untuk memberi nama dan kalung. Kunjungi lagi untuk melihat ia tumbuh."],
["m1",0,-38,2.8,3.2,"1. Timbang sisa makanan","Sisa makanan dari restoran dan supermarket ditimbang dan dicatat sebelum diolah."],["m2",0,-42,-10.5,4.5,"2. Pilah","Sisa dipilah: organik masuk jalur maggot, anorganik ke daur ulang."],["m3",0,-50,-10.5,3,"3. Cacah","Sisa organik dicacah supaya mudah dimakan larva BSF."],["m5",0,-49,3.4,3,"5. Panen dan ayak","Larva dewasa diayak dari sisa pakan. Larva menjadi pakan ternak, sisa kotorannya (kasgot) menjadi pupuk."],["m5b",0,-44,3.4,3,"5b. Pengeringan","Larva dan kompos dikeringkan sebelum dikemas."],["m6",0,-42,10,4.5,"6. Kompos dan pematangan","Sisa dan kasgot dikomposkan beberapa minggu sampai matang menjadi pupuk."],["m7",0,-37.8,-6,3.2,"7. Kemas dan jual","Pakan maggot dan pupuk dikemas menjadi house brand, dijual di toko dan ke petani."],["daur",0,-52.2,-6,3.5,"Daur ulang","Kertas, plastik, kaca, dan logam dipilah dan dikirim ke mitra daur ulang."],
["k_sapi",0,-43,-52.5,7,"Kandang sapi","Sapi dipelihara untuk susu dan daging. Pakannya rumput dan campuran maggot BSF dari pusat pengolahan."],["k_kambing",0,-28,-52.5,7,"Kandang kambing","Kambing untuk susu dan daging, dipisah dari domba supaya mudah dirawat."],["k_domba",0,-13,-52.5,7,"Kandang domba","Domba dipelihara untuk daging dan wol, kandangnya terpisah dari kambing."],["k_ayam",0,2,-52.5,7,"Kandang ayam","Ayam sumber telur dan daging ayam untuk rak lantai 1."],["k_bebek",0,17,-52.5,7,"Kandang bebek","Bebek untuk telur dan daging, dengan kolam kecil di dalam kandang."],["k_kelinci",0,32,-52.5,7,"Kandang kelinci","Kelinci untuk edukasi dan daging; kotorannya dijadikan pupuk."],["p_sapi",0,-41.5,-69,9,"Padang sapi","Padang rumput luas tempat sapi merumput bebas."],["p_kuda",0,-23.5,-69,9,"Padang kuda","Padang untuk kuda, juga untuk edukasi keluarga."],["p_domba",0,-5.5,-69,9,"Padang domba dan kambing","Domba dan kambing digembalakan bersama di padang terbuka."],["p_ayam",0,12.5,-69,9,"Padang ayam","Ayam umbaran berkeliaran bebas sehingga telurnya lebih alami."],["p_bebek",0,30.5,-69,9,"Kolam bebek","Bebek berenang di kolam dan merumput di tepinya."],["main",0,-36,43,13,"Area bermain anak","Perosotan dengan jembatan berpagar, ayunan, jungkat-jungkit, komidi putar, bak pasir, trampolin, mainan pegas, jaring panjat, terowongan, engklek, ring basket, dan titian keseimbangan. Lantai karet supaya aman untuk anak."],["kios",0,-35,22,10,"Tempat nongkrong keluarga","Kursi piknik, payung, dan kios es krim. Jalan landai nyaman untuk lansia dan kursi roda."],
["lift2",9,29,0,2.5,"Lift vertical farming","Tekan E atau tombol Lift untuk naik ke lantai tanam, dan Q untuk turun."],["vf3",3,25,0,6,"Vertical farming, lantai 2","Sayur ditanam bertingkat supaya hemat lahan dan dipanen tepat sebelum naik ke rak."],["vf4",4,25,0,6,"Vertical farming, lantai 3","Tingkat teratas untuk selada dan herba yang butuh cahaya penuh."],
["gudang",2,-8,-5,6,"Gudang stok","Stok dari kebun dan pemasok disimpan di sini sebelum naik ke rak lantai 1."],["cold",2,4,-5,5,"Cold storage","Daging, ikan, dan sayur sensitif disimpan dingin. Genset dan panel listrik ada di dekatnya."],["pilah",2,-.5,-6.2,3,"Pilah sisa makanan","Sisa dapur dan supermarket dipilah di sini, lalu diolah menjadi kompos dan pakan maggot."],["motorkry",0,-21.4,10.6,6.5,"Parkir khusus karyawan","Parkiran motor khusus karyawan di dekat pintu depan ruang karyawan. Pengunjung memakai parkiran utama di depan."],["loker",2,10.5,5,4,"Loker dan ruang istirahat","Loker karyawan dan tempat istirahat."],
["sawah",0,-21,-28.5,13,"Sawah padi","Padi organik ditanam di belakang gedung, dipanen untuk rak dan dapur."],["kebun",0,20,-28.5,13,"Kebun sayur","Sayur dipupuk kompos dan pakan maggot dari sisa dapur, lalu naik ke rak lantai 1."],
["frz",0,10,3.5,5,"Kulkas, freezer, dan perlengkapan","Makanan beku, minuman dingin, dan kebutuhan harian ada di sisi kanan lantai 1."],["buffet",1,8.5,2,5.5,"Prasmanan bahan","Pilih sayur, daging, seafood, dan bumbu sendiri, lalu serahkan ke koki untuk dimasak."],
["gate",0,0,11,3.5,"Pintu masuk","Belanja dan makan dalam satu kunjungan. Buka sampai malam, parkir memadai."],
["park",0,0,31,20,"Parkir pelanggan","78 slot."],
["mart",0,-4,0,7,"Lantai 1: Supermarket, 350 m²","Rak display, kasir, chiller, dan fresh produce. Bahan organik dari kebun dan peternakan sendiri. Setiap produk punya QR sendiri: dekati produknya untuk melihat asal-usulnya."],
["qr",0,999,999,1,"Scan QR asal-usul","Tiap bahan punya QR code berisi tanggal panen dan pakan atau pupuknya. Contoh: bayam dipanen hari ini pukul 06.30 dari Green House, 0 km ke rak."],
["lift",9,11.5,-6.5,3,"Lift","Lift penumpang dan barang, 1.000 kg (10–13 orang). Tekan E atau tombol Lift untuk naik atau turun. Lift ini hanya menuju lantai 2. Basement khusus karyawan, aksesnya lewat ruang karyawan."],
["resto",1,-3,3,7.5,"Lantai 2: Restoran Choose & Cook, 350 m²","Pilih bahan di lantai 1, nikmati di sini. Menu mengikuti anjuran ahli gizi, termasuk untuk pasien kanker."],
["dapur",1,-7,-4,4.5,"Dapur terbuka","Lihat bahan pilihanmu dimasak langsung oleh koki. Ada exhaust supaya asap tidak mengganggu anak dan lansia."],
["teras",1,0,11.5,5,"Teras makan","Makan sambil melihat green house dan kolam dari atas."],
["gh",0,25,0,7,"Green House (pertanian)","Pasokan sayur organik mandiri dan wisata edukasi urban farming. Hasil panen langsung naik ke rak lantai 1."],
["kolam",0,25,15,7,"Kolam perikanan","Perikanan mandiri. Kamu bisa memancing di deck dan membeli ikan hasil pancinganmu."],

["staff",0,-20,-5,6,"Ruang karyawan","Ruang istirahat dan loker karyawan. Lift di sini satu-satunya akses ke basement; lift pengunjung hanya sampai lantai 2."],["lift3",9,-24,-7.4,2.2,"Lift karyawan","Menuju basement (gudang, cold storage, loker). Khusus karyawan. E untuk naik, Q untuk turun."],["stroller",0,10.5,7.4,3.2,"Keranjang, keranjang dorong, dan kursi roda","Ambil keranjang tangan atau keranjang dorong di sini. Kursi roda juga tersedia untuk pengunjung lansia."],["taman",0,-36,35,14,"Taman keluarga","Area bermain anak dan tempat duduk untuk keluarga dan lansia, terpisah dari area parkir."],["maggot",0,-44,0,24,"Pusat pengolahan maggot BSF","Sisa makanan dari restoran dan supermarket masuk lewat pintu timur, dipilah, dicacah, lalu diolah menjadi maggot dan kompos."],["racks",0,-45,-2,7,"Rak pembesaran maggot","Larva BSF dibesarkan di nampan bertingkat. Larva dewasa menjadi pakan ternak, sisanya menjadi kasgot (pupuk)."],["brand",0,-36.2,10.8,3.5,"Toko house brand","Pupuk kompos, pakan maggot, dan bibit dijual kembali ke petani, peternak, dan toko tanaman."]];
const vis=new Set();let cz=null,ck="";
function zone(z){cz=z;if(z){$("#it").textContent=z[5];$("#ix").textContent=z[6];if(!vis.has(z[0])){vis.add(z[0]);$("#pr").textContent=`Area dijelajahi ${vis.size}/${Zn.length}`;$("#pi").style.width=vis.size/Zn.length*100+"%";if(vis.size==Zn.length){$("#it").textContent="Tur selesai!";$("#ix").textContent="Kamu sudah melihat seluruh siklus: kebun, rak, dapur, sisa makanan, lalu kembali jadi pupuk dan pakan."}}}else{$("#it").textContent="Jalan-jalan dulu";$("#ix").textContent="Dekati bangunan, kebun, kandang, kolam, atau unit kompos untuk melihat penjelasannya."}}
/* loop */
function step(dt,t){
let ix=IN.x+((K.d||K.ArrowRight)?1:0)-((K.a||K.ArrowLeft)?1:0),iy=IN.y+((K.w||K.ArrowUp)?1:0)-((K.s||K.ArrowDown)?1:0);const l=Math.hypot(ix,iy);if(l>1){ix/=l;iy/=l}
mv=0;
if(PQ.t){if(Math.hypot(ix,iy)>.3||jr){stand();jr=false}}else if(!tw){const mx=-Math.sin(yaw)*iy+Math.cos(yaw)*ix,mz=-Math.cos(yaw)*iy-Math.sin(yaw)*ix;mv=Math.hypot(mx,mz);
if(mv>.05){const sp=CR.on?3.5:8;pl.x+=mx*sp*dt;pl.z+=mz*sp*dt;let d=Math.atan2(mx,mz)-pl.rot;d=Math.atan2(Math.sin(d),Math.cos(d));pl.rot+=d*Math.min(1,dt*12)}
for(const b of C[pl.lv]){const cx=Math.max(b[0],Math.min(pl.x,b[1])),cz2=Math.max(b[2],Math.min(pl.z,b[3])),dx=pl.x-cx,dz=pl.z-cz2,dd=Math.hypot(dx,dz);
if(dd<.55){if(dd>1e-4){pl.x=cx+dx/dd*.55;pl.z=cz2+dz/dd*.55}else{const o=[pl.x-b[0],b[1]-pl.x,pl.z-b[2],b[3]-pl.z],i=o.indexOf(Math.min(...o));if(i==0)pl.x=b[0]-.55;else if(i==1)pl.x=b[1]+.55;else if(i==2)pl.z=b[2]-.55;else pl.z=b[3]+.55}}}
pl.x=Math.max(-64,Math.min(58,pl.x));pl.z=Math.max(-80,Math.min(62,pl.z));if(pl.lv>2){pl.x=Math.max(20.5,Math.min(29.5,pl.x));pl.z=Math.max(-5.5,Math.min(5.5,pl.z))}
const gy=LY[pl.lv];if(jr&&pl.y<=gy+.01)pl.vy=7.5;jr=false;pl.vy-=28*dt;pl.y+=pl.vy*dt;if(pl.y<=gy){pl.y=gy;pl.vy=0}
}else{tw.t+=dt/1.1;const e=tw.t<1?tw.t*tw.t*(3-2*tw.t):1;pl.y=tw.f+(tw.to-tw.f)*e;if(tw.t>=1){pl.lv=tw.l;tw=null}}
let bz=null,bs=9;for(const z of Zn){if(z[1]!=9&&z[1]!=pl.lv)continue;const s=Math.hypot(pl.x-z[2],pl.z-z[3])/z[4];if(s<1&&s<bs){bs=s;bz=z}}
let np=-1,nd=2.2;if(pl.lv==0)PR.forEach((p,i)=>{const e=Math.hypot(pl.x-p[0],pl.z-p[1]);if(e<nd){nd=e;np=i}});
const key=np>=0?"p"+np:bz?bz[0]:"";
if(key!=ck){ck=key;if(np>=0)zone(["qr",0,0,0,0,PR[np][2],PR[np][3]]);else zone(bz)}
$("#bl").hidden=$("#bd").hidden=!(near(11.5,-6.5,3)||near(29,0,2)||near(-24,-7.4,2.2));
me.position.set(pl.x,pl.y,pl.z);me.rotation.y=pl.rot;
const s=mv>.05?Math.sin(t*12)*.8:0;me.l1.rotation.x=s;me.l2.rotation.x=-s;me.a1.rotation.x=-s;me.a2.rotation.x=s;posePl(dt,t);
chefs.forEach((c,i)=>{c.a1.rotation.x=-.8+Math.sin(t*5+i*2)*.5;c.a2.rotation.x=-.8-Math.sin(t*5+i*2)*.5;c.rotation.y=0});
cash.a1.rotation.x=Math.sin(t*3)*.3;
fish.forEach((f,i)=>{f.position.x=22+i*3+Math.sin(t*.8+i*2)*2.5;f.position.z=14+i+Math.cos(t*.6+i)*1.5});
cl.forEach(c=>{c.position.x+=dt*1.2;if(c.position.x>90)c.position.x=-90});
STM.forEach((m,i)=>{const u=(t*.35+i/3)%1;m.position.set(-7+Math.sin(t+i)*.3,12.6+u*2.5,-8);m.scale.setScalar(.5+u*1.2);m.material.opacity=.45*(1-u)});
life(dt,t);BM.forEach(g=>{const nr=CARS.some(c=>Math.abs(c.position.z-g.gz)<2&&(g.ex?c.position.x>33&&c.position.x<46:c.position.x<35&&c.position.x>24))||Math.hypot(pl.x-g.position.x,pl.z-g.gz)<5;g.rotation.x+=((nr?1.3:0)*g.q-g.rotation.x)*Math.min(1,dt*4)});
RC.forEach((c,i)=>{c.position.z+=(i?-1:1)*7*dt;if(c.position.z>78)c.position.z=-78;if(c.position.z<-78)c.position.z=78});
if(FP){const ey=pl.y+(CR.on?.85:1.35),fx=-Math.sin(yaw),fz=-Math.cos(yaw);cam.position.set(pl.x+fx*.15,ey,pl.z+fz*.15);cam.lookAt(cam.position.x+fx*Math.cos(pitch),ey+Math.sin(pitch),cam.position.z+fz*Math.cos(pitch))}else{const d=5,p=.3;cam.position.set(pl.x+Math.sin(yaw)*Math.cos(p)*d,pl.y+1.2+Math.sin(p)*d,pl.z+Math.cos(yaw)*Math.cos(p)*d);cam.lookAt(pl.x,pl.y+1.2,pl.z)}}
/* retensi pelanggan: titip tanam, mancing, adopsi, paspor */
const SK="grocerant_v1";let SV={name:"",plots:[],adopt:[],stamps:{},fish:[],visits:0,season:1,badges:0,pts:0,pets:[]};
try{const r=localStorage.getItem(SK);if(r)SV=Object.assign(SV,JSON.parse(r))}catch(e){}SV.pets=SV.pets||[];
const save=()=>{try{localStorage.setItem(SK,JSON.stringify(SV))}catch(e){}};
const MD=$("#md"),MC=$("#mc");
function ask(h,body,ok,lb){MC.innerHTML=`<h3>${h}</h3>${body}<div class="r"><button id="mx">Tutup</button>${ok?`<button id="mo">${lb||"OK"}</button>`:""}</div>`;MD.hidden=false;$("#mx").onclick=()=>{MD.hidden=true};if(ok)$("#mo").onclick=()=>{if(ok()!==false)MD.hidden=true}}
function say(t,x){$("#it").textContent=t;$("#ix").textContent=x}
function stamp(k){if(!SV.stamps[k]){SV.stamps[k]=1;save();say("Stempel baru!","Kamu mendapat stempel "+k+" di Paspor Grocerant.")}}
function tag(txt,sub,bg){const c=document.createElement("canvas");c.width=256;c.height=96;const g=c.getContext("2d");g.fillStyle=bg||"#fff7d6";g.fillRect(0,0,256,96);g.strokeStyle="#e8642f";g.lineWidth=6;g.strokeRect(3,3,250,90);g.fillStyle="#15331a";g.font="bold 32px system-ui";g.textAlign="center";g.fillText(txt,128,42);g.font="22px system-ui";g.fillStyle="#58694f";g.fillText(sub,128,76);const s=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c)}));s.scale.set(1.9,.71,1);return s}
const CROPS={Selada:[0x66bb6a,0x66bb6a],Tomat:[0x43a047,0xe53935],Bayam:[0x2e7d32,0x2e7d32],Cabai:[0x43a047,0xd32f2f],Strawberry:[0x66bb6a,0xe91e63],Melon:[0x7cb342,0xc5e1a5]},GDUR=240000,PLT=[];
bx(35.2,0,-7.6,8.2,.8,.1,0xe8d9b5,0);bx(31.1,0,0,.1,.8,15.2,0xe8d9b5,0);bx(39.3,0,0,.1,.8,15.2,0xe8d9b5,0);bx(32.6,0,7.6,3,.8,.1,0xe8d9b5,0);bx(37.9,0,7.6,3,.8,.1,0xe8d9b5,0);sg("KEBUN TITIP TANAM",35.2,9.6);
[0,1,2].forEach(c=>[0,1,2,3].forEach(r=>{const x=32.6+c*2.6,z=-4.5+r*3;bx(x,0,z,2,.3,2,0x6b4a2b);PLT.push({i:PLT.length,x,z,d:null,g:null,s:null,lv:-1,pr:0})}));
function updPlot(p){const d=p.d;if(!d)return;const pr=Math.min(1,(Date.now()-d.t0)/GDUR);p.g.scale.setScalar(.35+.65*pr);p.g.f.visible=pr>.7;const st=Math.floor(pr*10);if(st!=p.lv){p.lv=st;if(p.s)sc.remove(p.s);p.s=tag(d.name,d.crop+" "+Math.round(pr*100)+"%"+(pr>=1?" siap panen":""));p.s.position.set(p.x,1.9,p.z);sc.add(p.s)}p.pr=pr}
function plant(p,d){p.d=d;const[lc,fc]=CROPS[d.crop],g=new T.Group();g.position.set(p.x,.3,p.z);const l=new T.Mesh(new T.BoxGeometry(.9,.5,.9),M(lc)),f=new T.Mesh(new T.BoxGeometry(.35,.35,.35),M(fc));l.position.y=.25;f.position.set(.2,.55,.1);g.add(l,f);g.f=f;sc.add(g);p.g=g;p.lv=-1;updPlot(p)}
[[1,"Budi","Tomat",150],[6,"Sari","Strawberry",60],[10,"Kevin","Selada",230]].forEach(([i,n,c,q])=>plant(PLT[i],{name:n,crop:c,t0:Date.now()-q*1000,demo:1}));
SV.plots.forEach(d=>{if(PLT[d.i]&&!PLT[d.i].d)plant(PLT[d.i],d)});
function plantUI(){const fr=PLT.findIndex(p=>!p.d);if(fr<0){say("Penuh","Semua petak titip tanam sedang terisi.");return}
ask("Titip tanam",`<label>Nama pelanggan</label><input id="pn" maxlength="14" value="${SV.name}"><label>Pilih tanaman</label><select id="pc">${Object.keys(CROPS).map(c=>`<option>${c}</option>`).join("")}</select><p style="font-size:.8rem">Tanamanmu diberi stiker nama dan terus tumbuh selama kamu pergi. Kembali lagi untuk melihat progres dan memanennya.</p>`,()=>{const n=$("#pn").value.trim();if(!n)return false;SV.name=n;const d={i:fr,name:n,crop:$("#pc").value,t0:Date.now()};SV.plots.push(d);plant(PLT[fr],d);save();stamp("Titip Tanam");mis("plant");say("Tanaman dititipkan!",d.crop+" atas nama "+n+" ada di petak "+(fr+1)+". Kembali lagi untuk melihat progresnya.")},"Titip")}
function harvest(p){const d=p.d;sc.remove(p.g);if(p.s)sc.remove(p.s);SV.plots=SV.plots.filter(x=>x.i!=p.i);p.d=null;p.g=null;p.s=null;p.lv=-1;save();stamp("Panen");mis("harvest");say("Panen!",d.crop+" milik "+d.name+" sudah dipanen dan masuk keranjangmu.")}
const FSH=[["Ikan nila",35000],["Ikan lele",28000],["Ikan mas",40000],["Gurame",60000]],FF={st:0,t:0};
const bob=new T.Mesh(new T.SphereGeometry(.15,8,6),M(0xe53935)),rodM=new T.Mesh(new T.BoxGeometry(.05,.05,2.4),M(0x8d6e63)),lnM=new T.Mesh(new T.BoxGeometry(.015,.015,1),M(0xffffff));[bob,rodM,lnM].forEach(m=>{m.visible=false;sc.add(m)});
function startFish(){FF.st=1;FF.t=2+Math.random()*3;say("Memancing...","Tunggu ikan menyambar umpan.")}
function reel(){if(FF.st!=2)return;FF.st=0;const f=FSH[Math.random()*4|0],w=+(.3+Math.random()*1.1).toFixed(1),tot=Math.round(f[1]*w/1000)*1000;ask("Dapat ikan!",`<p><b>${f[0]}</b> seberat ${w} kg.<br>Harga Rp ${tot.toLocaleString("id-ID")}</p><p style="font-size:.8rem">Beli ikan hasil pancinganmu, adopsi sebagai peliharaan kolam, atau tutup untuk melepasnya.</p><p><button id="fa">Adopsi ikan ini</button></p>`,()=>{SV.fish.push({n:f[0],w,tot,ts:Date.now()});save();stamp("Memancing");mis("fish");say("Ikan dibeli","Kamu membeli "+f[0]+" "+w+" kg seharga Rp "+tot.toLocaleString("id-ID")+". Total ikan hasil pancingan: "+SV.fish.length+" ekor.")},"Beli ikan");const fb=$("#fa");if(fb)fb.onclick=()=>{MD.hidden=true;ask("Adopsi ikan",`<label>Nama ikan</label><input id="fn" maxlength="12"><p style="font-size:.8rem">Ikan hidup di kolam Grocerant dengan papan nama.</p>`,()=>{const n=$("#fn").value.trim();if(!n)return false;const o={n:f[0],name:n,ts:Date.now(),fed:0};SV.pets.push(o);addFish(o);save();stamp("Adopsi Hewan");say("Ikan diadopsi",n+" si "+f[0]+" berenang di kolam dengan papan nama.")},"Adopsi")}}
function nearAnimal(){let b=null,bd=4.5;if(pl.z<-44)ANI.forEach(g=>{const d=Math.hypot(pl.x-g.position.x,pl.z-g.position.z);if(d<bd){bd=d;b=g}});return b}
function adoptTag(g,a){if(g.tg2)g.remove(g.tg2);const s=tag(a.name,g.t+", hari ke-"+(Math.floor((Date.now()-a.ts)/60000)+1),"#ffe9f0");s.position.set(0,g.dm.lh+g.dm.h+1.1,0);g.add(s);g.tg2=s;if(!g.col){const c=new T.Mesh(new T.BoxGeometry(g.dm.w*.95,.14,.28),M(0xd32f2f));c.position.set(0,g.dm.lh+g.dm.h*.65,g.dm.L/2);g.add(c);g.col=c}}
function adoptUI(g){if(g.ad){adoptMenu(g);return}if(SV.adopt.length>=5){say("Batas adopsi","Satu pelanggan dapat mengadopsi sampai 5 hewan.");return}
ask("Adopsi "+g.t,`<label>Nama hewan</label><input id="an" maxlength="12"><label>Nama pemilik</label><input id="ao" maxlength="14" value="${SV.name}"><p style="font-size:.8rem">Hewan diberi kalung nama. Kunjungi lagi untuk melihat ia tumbuh.</p>`,()=>{const n=$("#an").value.trim(),o=$("#ao").value.trim();if(!n||!o)return false;SV.name=o;const a={t:g.t,i:ANI.filter(x=>x.t==g.t).indexOf(g),name:n,ts:Date.now()};SV.adopt.push(a);g.ad=a;adoptTag(g,a);save();stamp("Adopsi Hewan");mis("adopt");say("Adopsi berhasil!",n+" si "+g.t+" kini memakai kalung nama.")},"Adopsi")}
SV.adopt.forEach(a=>{const g=ANI.filter(x=>x.t==a.t)[a.i];if(g){g.ad=a;adoptTag(g,a)}});
function cone(a,ty,col){drop(a);ty=ty||(Math.random()<.5?"cone":"cup");col=col||[0xf8bbd0,0x6d4c41,0xc5e1a5,0xfff59d][Math.random()*4|0];const g=new T.Group(),cp=ty=="cup",c=cp?new T.Mesh(new T.CylinderGeometry(.22,.15,.32,10),M(0xffffff)):new T.Mesh(new T.BoxGeometry(.2,.5,.2),M(0xd9a441)),q=new T.Mesh(new T.IcosahedronGeometry(.2,0),M(col));c.position.y=cp?.16:.25;q.position.y=cp?.4:.62;g.add(c,q);g.position.set(-.8,2.0,1.0);a.children[0].add(g);a.ic=g}
function drop(a){if(a.ic){a.children[0].remove(a.ic);a.ic=null}}
function iceUI(){ask("Kios es krim",`<label>Pilih wadah</label><select id="iw"><option value="cone">Cone (Rp 8.000)</option><option value="cup">Cup (Rp 10.000)</option></select><label>Pilih rasa</label><select id="ir"><option value="0xfff59d">Vanila</option><option value="0x6d4c41">Coklat</option><option value="0xf48fb1">Strawberry</option><option value="0xaed581">Matcha</option></select><label>Jumlah scoop</label><select id="is"><option value="1">1 scoop</option><option value="2">2 scoop (+Rp 3.000)</option></select><p style="font-size:.8rem">Dibayar tunai di kios.</p>`,()=>{const w=$("#iw").value,sel=$("#ir"),n=+$("#is").value,tot=(w=="cup"?10000:8000)+(n-1)*3000;mis("ice");cone(me,w,+sel.value);setTimeout(()=>drop(me),45000);say("Es krim dibeli","Penjual menyajikan "+(w=="cup"?"cup":"cone")+" es krim "+sel.options[sel.selectedIndex].text+", "+n+" scoop, Rp "+tot.toLocaleString("id-ID")+". Selamat menikmati!")},"Beli")}
const vend=av(0xe53935,0x37474f,true);vend.position.set(-27,0,19.4);ANIM.push(t=>{vend.a1.rotation.x=-1.1+Math.sin(t*3)*.3;vend.a2.rotation.x=-.5+Math.cos(t*3)*.2});
let ACT=null,acl="",lastP=null;
function act2(dt,t){if(FF.st&&!near(25,13.5,4))FF.st=0;if(vis.has("maggot")&&!SV.stamps["Belajar Maggot"]){SV.stamps["Belajar Maggot"]=1;save()}if(vis.size!=lastV){if(vis.size>lastV)mis("area",vis.size-lastV);lastV=vis.size}
if(FF.st==1&&(FF.t-=dt)<=0){FF.st=2;FF.t=1.6;say("Ikan menyambar!","Tekan TARIK sekarang!")}else if(FF.st==2&&(FF.t-=dt)<=0){FF.st=0;say("Ikan lepas","Kamu terlambat menarik. Coba lagi!")}
const on=FF.st==1||FF.st==2;bob.visible=rodM.visible=lnM.visible=on;
if(on){const bx0=27.4,bz=15;bob.position.set(bx0,.08+(FF.st==2?Math.sin(t*20)*.12:Math.sin(t*2)*.03),bz);pl.rot=Math.atan2(bx0-pl.x,bz-pl.z);const fx=Math.sin(pl.rot),fz=Math.cos(pl.rot),tx=pl.x+fx*1.2,ty=pl.y+1.6,tz=pl.z+fz*1.2;rodM.position.set(pl.x+fx*.6,pl.y+1.3,pl.z+fz*.6);rodM.lookAt(tx,ty+.3,tz);const dx=bx0-tx,dy=.08-ty,dz=bz-tz;lnM.position.set(tx+dx/2,ty+dy/2,tz+dz/2);lnM.scale.z=Math.hypot(dx,dy,dz);lnM.lookAt(bx0,.08,bz)}
let a=null,a2=null;const op=PLT.find(p=>p.d&&!p.d.demo&&Math.hypot(pl.x-p.x,pl.z-p.z)<2.2);
if(PQ.t)a={t:"Berdiri",fn:stand};else if(FF.st==1)a={t:"Menunggu ikan..."};else if(FF.st==2)a={t:"TARIK!",fn:reel};else if(near(25,13.5,3.4))a=SV.pets.length?{t:"Kolam",fn:pondMenu}:{t:"Mancing",fn:startFish};else if(op)a=op.pr>=1?{t:"Panen "+op.d.crop,fn:()=>harvest(op)}:{t:"Rawat "+op.d.crop,fn:()=>plotMenu(op)};else if((a2=nearInt()))a=a2;else if(near(-27,21.9,2.8))a={t:"Beli es krim",fn:iceUI};else if(pl.x>29.8&&pl.x<41&&Math.abs(pl.z)<9.5)a={t:"Titip tanam",fn:plantUI};else{const g=nearAnimal();if(g)a={t:g.ad?g.ad.name:"Adopsi "+g.t,fn:()=>adoptUI(g)}}
ACT=a;const k=a?a.t:"";if(k!=acl){acl=k;const b=$("#ba");b.hidden=!a;if(a)b.textContent=a.t}
PLT.forEach(updPlot);const q=PLT.find(p=>p.d&&Math.hypot(pl.x-p.x,pl.z-p.z)<1.5);if(q&&q!==lastP)say(q.d.name+" menanam "+q.d.crop,"Pertumbuhan "+Math.round(q.pr*100)+"%. "+(q.pr>=1?"Siap dipanen!":"Kembali lagi nanti untuk melihat progresnya."));lastP=q||null}
$("#ba").onclick=()=>{if(ACT&&ACT.fn)ACT.fn()};
const K5=["Titip Tanam","Memancing","Adopsi Hewan","Panen","Belajar Maggot"];let lastV=0;
const MPOOL=[["Pancing 2 ikan","fish",2],["Titip tanam 1 tanaman","plant",1],["Panen 1 tanaman","harvest",1],["Adopsi 1 hewan","adopt",1],["Beli 1 es krim","ice",1],["Jelajahi 8 area","area",8]];
const MS=[...MPOOL].sort(()=>Math.random()-.5).slice(0,3).map(m=>({t:m[0],k:m[1],n:m[2],h:0,done:0}));
function mis(k,d){d=d||1;MS.forEach(m=>{if(m.k==k&&!m.done){m.h+=d;if(m.h>=m.n){m.done=1;SV.pts=(SV.pts||0)+10;save();say("Misi selesai!",m.t+". +10 poin.")}}})}
function newSeason(){SV.season=(SV.season||1)+1;SV.badges=(SV.badges||0)+1;SV.pts=(SV.pts||0)+25;SV.stamps={};vis.clear();lastV=0;$("#pr").textContent="Area dijelajahi 0/"+Zn.length;$("#pi").style.width="0%";save();say("Musim baru dimulai!","Paspor penuh sudah di-reset (+25 poin, lencana ke-"+SV.badges+"). Kumpulkan lagi 5 stempel!")}
$("#bp").onclick=()=>{const S=SV.stamps,n=K5.filter(k=>S[k]).length,G=["Pelanggan Baru","Pelanggan Setia","Sahabat Kebun","Juragan Grocerant"][Math.min(3,SV.badges||0)];
ask("Paspor Grocerant",`<p>${SV.name?"Halo, "+SV.name+"!":"Halo!"} Kunjungan ke-${SV.visits}, musim ke-${SV.season||1}</p><p><b>${G}</b>, ${SV.pts||0} poin, ${SV.badges||0} lencana</p>`+K5.map(k=>`<p>${S[k]?"✅":"⬜"} ${k}</p>`).join("")+`<p><b>${n}/5 stempel</b>${n>=3?"<br>Voucher diskon 10% kunjungan berikutnya: GROCER-"+(1000+n*137):""}</p><p><b>Misi kali ini</b></p>`+MS.map(m=>`<p>${m.done?"✅":"⬜"} ${m.t} (${Math.min(m.h,m.n)}/${m.n})</p>`).join("")+`<p style="font-size:.8rem">Ikan: ${SV.fish.length}. Hewan: ${SV.adopt.length}. Tanaman: ${SV.plots.length}.</p>`+(n>=5?`<p><button id="nw">Mulai musim baru</button></p>`:"")+`<p><button id="rs2" style="font-size:.75rem">Reset semua data</button></p>`);
const b=$("#nw");if(b)b.onclick=()=>{MD.hidden=true;newSeason()};$("#rs2").onclick=()=>{SV={name:"",plots:[],adopt:[],stamps:{},fish:[],visits:1,season:1,badges:0,pts:0,pets:[]};save();MD.hidden=true;say("Data direset","Muat ulang halaman untuk memulai dari awal.")}};
SV.visits++;save();if(SV.visits>1)say("Selamat datang kembali"+(SV.name?", "+SV.name:"")+"!","Cek tanamanmu di Kebun Titip Tanam dan hewan adopsimu di peternakan belakang, lalu kumpulkan stempel di Paspor.");if(K5.every(k=>SV.stamps[k]))newSeason();
/* interaksi: pov, jongkok, duduk, wahana, hewan, tanaman, ikan peliharaan */
const PQ={t:null,tm:0},CR={on:0},SITS=[],FG=new Map();let FP=false,pitch=0;
[33,40,47,52].forEach(z=>[-.5,.5].forEach(o=>SITS.push({x:-23.7,z:z+o,y:-.13,rot:-Math.PI/2,lv:0})));
[[-44,20],[-40,25],[-34,22],[-30,26],[-46,27]].forEach(([x,z])=>[-.5,.5].forEach(o=>{SITS.push({x:x+o,z:z-1,y:-.18,rot:0,lv:0});SITS.push({x:x+o,z:z+1,y:-.18,rot:Math.PI,lv:0})}));
[-6,6].forEach(x=>[-.5,.5].forEach(o=>SITS.push({x:x+o,z:12,y:-.13,rot:0,lv:0})));
[-28,-27,-26].forEach(x=>SITS.push({x,z:23.4,y:.07,rot:Math.PI,lv:0}));
SEATS.forEach(q=>SITS.push({x:q.x,z:q.z,y:4.07,rot:q.r,lv:1}));
[[-11,11.4],[-7.5,11.4],[7.5,11.4],[11,11.4]].forEach(([x,z])=>{SITS.push({x:x-.95,z,y:3.92,rot:Math.PI/2,lv:1});SITS.push({x:x+.95,z,y:3.92,rot:-Math.PI/2,lv:1})});
for(let i=0;i<4;i++)SITS.push({x:11.9,z:-1.5+i*1.5,y:4.07,rot:Math.PI/2,lv:1});
function PSset(t,o){if(tw)return;FF.st=0;PQ.t=t;PQ.tm=0;Object.assign(PQ,o||{});CR.on=0;$("#bc").textContent="Jongkok"}
function sit(q){PSset("sit",{x:q.x,y:q.y,z:q.z,rot:q.rot})}
function stand(){if(!PQ.t)return;const t0=PQ.t;PQ.t=null;me.rotation.z=0;if(t0=="sit"){pl.x+=Math.sin(pl.rot)*.7;pl.z+=Math.cos(pl.rot)*.7}pl.y=LY[pl.lv];pl.vy=0;me.l1.rotation.x=me.l2.rotation.x=0}
function togPOV(){FP=!FP;pitch=0;me.visible=!FP;$("#bv").textContent=FP?"Orbit":"POV"}
function togCR(){if(PQ.t)return;CR.on=CR.on?0:1;$("#bc").textContent=CR.on?"Berdiri":"Jongkok"}
$("#bv").onclick=togPOV;$("#bc").onclick=togCR;
function nearInt(){let b=null,bd=9;const add=(d,o)=>{if(d<bd){bd=d;b=o}};
SITS.forEach(q=>{if(q.lv==pl.lv){const d=Math.hypot(pl.x-q.x,pl.z-q.z);if(d<1.2)add(d,{t:"Duduk",fn:()=>sit(q)})}});
if(pl.lv==0){SWG.forEach((g,i)=>{const d=Math.hypot(pl.x-g.position.x,pl.z-49.7);if(d<1.1)add(d,{t:"Ayunan",fn:()=>PSset("swing",{i})})});
let d=Math.hypot(pl.x+41,pl.z-43);if(d<2.8)add(d,{t:"Komidi putar",fn:()=>PSset("merry")});
d=Math.hypot(pl.x+36,pl.z-44.9);if(d<1.5)add(d,{t:"Perosotan",fn:()=>PSset("slide")});
d=Math.hypot(pl.x+30,pl.z-33);if(d<2.4)add(d,{t:"Trampolin",fn:()=>PSset("tramp")});
SPR.forEach((g,i)=>{const e=Math.hypot(pl.x-g.position.x,pl.z-g.position.z);if(e<1.2)add(e,{t:"Mainan pegas",fn:()=>PSset("spring",{i})})})}
return b}
function posePl(dt,t){const s=PQ;me.visible=!FP;
if(!s.t){me.scale.y=CR.on?.3:.45;me.children[0].rotation.x=CR.on?.3:0;if(CR.on&&mv<.05)me.a1.rotation.x=me.a2.rotation.x=-.8;return}
me.scale.y=.45;me.children[0].rotation.x=0;s.tm+=dt;const L=(a,b)=>{me.l1.rotation.x=me.l2.rotation.x=a;me.a1.rotation.x=me.a2.rotation.x=b};
if(s.t=="sit"){pl.x=s.x;pl.z=s.z;pl.y=s.y;pl.rot=s.rot;L(-1.5,-.6)}
else if(s.t=="swing"){const g=SWG[s.i],th=g.rotation.x;pl.x=g.position.x;pl.y=g.position.y-2.4*Math.cos(th)-.6;pl.z=g.position.z-2.4*Math.sin(th);pl.rot=0;L(-1.3+Math.sin(t*3)*.3,-.5)}
else if(s.t=="merry"){const th=MG.rotation.y;pl.x=-41+Math.cos(th);pl.z=43-Math.sin(th);pl.y=-.2;pl.rot=th+1.57;L(-1.2,-.6)}
else if(s.t=="tramp"){pl.x=-30;pl.z=33;pl.y=.55+Math.abs(Math.sin(t*5))*1.4;L(0,-2.6+Math.sin(t*10)*.4)}
else if(s.t=="spring"){const g=SPR[s.i];pl.x=g.position.x;pl.z=g.position.z;pl.y=.85;pl.rot=0;me.rotation.z=g.rotation.z;L(-1,-.8)}
else if(s.t=="slide"){const u=s.tm;pl.x=-36;pl.rot=Math.PI;if(u<1.8){pl.z=44.4-.9*u/1.8;pl.y=2.6*u/1.8;L(Math.sin(t*8)*.6,-1.5)}else if(u<2.6){pl.z=43.5-1.9*(u-1.8)/.8;pl.y=2.6;L(Math.sin(t*8)*.6,0)}else if(u<4){const w=(u-2.6)/1.4;pl.z=40.6-3.7*w;pl.y=2.6*(1-w)+.05*w;L(-1.3,-.6)}else{stand();pl.z=36.4;pl.y=0}}
me.position.set(pl.x,pl.y,pl.z);me.rotation.y=pl.rot}
function heart(g){const c=document.createElement("canvas");c.width=c.height=64;const x=c.getContext("2d");x.font="48px system-ui";x.textAlign="center";x.fillText("❤",32,48);const q=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c)}));q.scale.set(.8,.8,1);q.position.set(0,g.dm?g.dm.lh+g.dm.h+2:1.4,0);g.add(q);setTimeout(()=>g.remove(q),1600)}
const BR='<div class="r" style="flex-wrap:wrap;justify-content:flex-start">';
function adoptMenu(g){const a=g.ad;ask(a.name+" si "+g.t,`<p>Hari ke-${Math.floor((Date.now()-a.ts)/60000)+1}. Diberi makan ${a.fed||0}x, dielus ${a.pet||0}x.</p>${BR}<button id="af">Beri makan</button><button id="ap">Elus</button><button id="ar">Ganti nama</button><button id="au">Lepas adopsi</button></div>`);
$("#af").onclick=()=>{a.fed=(a.fed||0)+1;g.hop=1.4;heart(g);save();MD.hidden=true;say(a.name+" makan lahap","Sudah diberi makan "+a.fed+" kali.")};
$("#ap").onclick=()=>{a.pet=(a.pet||0)+1;g.hop=.9;heart(g);save();MD.hidden=true;say(a.name+" senang","Dielus "+a.pet+" kali.")};
$("#ar").onclick=()=>{MD.hidden=true;ask("Ganti nama",`<input id="an2" maxlength="12" value="${a.name}">`,()=>{const n=$("#an2").value.trim();if(!n)return false;a.name=n;adoptTag(g,a);save()},"Simpan")};
$("#au").onclick=()=>{MD.hidden=true;ask("Lepas adopsi?",`<p>${a.name} dilepas dan kembali menjadi hewan peternakan. Kalung dan papan nama dihapus.</p>`,()=>{g.remove(g.tg2);g.remove(g.col);g.tg2=null;g.col=null;SV.adopt=SV.adopt.filter(x=>x!==a);g.ad=null;save();say("Adopsi dilepas",a.name+" kini kembali ke kawanan.")},"Lepas")}}
function plotMenu(p){const d=p.d;ask(d.crop+" milik "+d.name,`<p>Pertumbuhan ${Math.round(p.pr*100)}%. Disiram ${d.wat||0}x.</p>${BR}<button id="pw">Siram</button><button id="pc2">Cabut tanaman</button></div>`);
$("#pw").onclick=()=>{MD.hidden=true;if((d.wat||0)>=3){say("Cukup","Tanaman sudah cukup air.");return}d.wat=(d.wat||0)+1;d.t0-=GDUR*.15;save();say("Disiram","Tanaman tumbuh lebih cepat.")};
$("#pc2").onclick=()=>{MD.hidden=true;ask("Cabut tanaman?",`<p>${d.crop} atas nama ${d.name} dicabut dari petak.</p>`,()=>{sc.remove(p.g);if(p.s)sc.remove(p.s);SV.plots=SV.plots.filter(x=>x.i!=p.i);p.d=null;p.g=null;p.s=null;p.lv=-1;save();say("Tanaman dicabut","Petak "+(p.i+1)+" kosong lagi.")},"Cabut")}}
function addFish(o){const g=new T.Group(),c=0xff8f00,b=new T.Mesh(new T.BoxGeometry(.3,.2,.6),M(c)),tl=new T.Mesh(new T.BoxGeometry(.05,.25,.2),M(c));tl.position.z=-.4;g.add(b,tl);const q=tag(o.name,o.n,"#e3f6ff");q.position.set(0,.9,0);q.scale.set(1.2,.45,1);g.add(q);g.position.y=.04;sc.add(g);FG.set(o,g);const ph=Math.random()*6;
ANIM.push(t=>{if(!g.parent)return;const a=t*.4+ph,b2=t*.55+ph;g.position.x=25+Math.cos(a)*4.5;g.position.z=15+Math.sin(b2)*3;g.rotation.y=Math.atan2(-Math.sin(a)*1.8,Math.cos(b2)*1.65)})}
SV.pets.forEach(addFish);
function pondMenu(){ask("Kolam ikan",`<p>${SV.pets.length} ikan peliharaanmu berenang di sini.</p>${BR}<button id="pm">Mancing</button><button id="pf">Beri makan</button><button id="pu">Lepas ikan</button></div>`);
$("#pm").onclick=()=>{MD.hidden=true;startFish()};
$("#pf").onclick=()=>{SV.pets.forEach(o=>{o.fed=(o.fed||0)+1;heart(FG.get(o))});save();MD.hidden=true;say("Ikan makan","Ikan peliharaanmu berebut pelet.")};
$("#pu").onclick=()=>{MD.hidden=true;ask("Lepas ikan",`<select id="pl2">${SV.pets.map((o,i)=>`<option value="${i}">${o.name} (${o.n})</option>`).join("")}</select>`,()=>{const o=SV.pets.splice(+$("#pl2").value,1)[0];if(o&&FG.get(o))sc.remove(FG.get(o));save();say("Ikan dilepas",o.name+" dilepas ke kolam.")},"Lepas")}}
let last=0;function loop(ts){requestAnimationFrame(loop);const t=ts/1000,dt=Math.min(.05,t-last||.016);last=t;step(dt,t);R.render(sc,cam)}
requestAnimationFrame(loop);
</script></body></html>
