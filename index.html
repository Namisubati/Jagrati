<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For You</title>
<style>
html,body{margin:0;height:100%;background:#000;overflow:hidden}
canvas{display:block;width:100%;height:100%}
</style>
</head>
<body>
<canvas id="c"></canvas>
<script>
// ===== CHANGE THESE =====
const NAME = "My Special One";
const LAST = "Happy New Year 2027";
// ========================
const WORDS = ["I love you","मैं तुमसे प्यार करता हूँ","Je t'aime","Te amo","愛してる","사랑해","Ti amo","Ich liebe dich","أحبك","ਮੈਂ ਤੈਨੂੰ ਪਿਆਰ ਕਰਦਾ ਹਾਂ","நான் உன்னை காதலிக்கிறேன்","Я тебя люблю"];
const c = document.getElementById("c"), g = c.getContext("2d");
let W, H, start = performance.now();
function size(){ W = c.width = innerWidth; H = c.height = innerHeight; }
onresize = size; size();
onclick = () => start = performance.now();   // tap to replay

// a point on the 3D heart surface, in the direction (a, b, d)
function heart(){
  let a = Math.random()*2-1, b = Math.random()*2-1, d = Math.random()*2-1;
  const n = Math.hypot(a,b,d) || 1; a/=n; b/=n; d/=n;
  let lo = 0, hi = 2;
  for (let i=0;i<20;i++){
    const r=(lo+hi)/2, x=a*r, y=b*r, z=d*r;
    const q=x*x+2.25*y*y+z*z-1;
    if (q*q*q - x*x*z*z*z - 0.1125*y*y*z*z*z < 0) lo=r; else hi=r;
  }
  return [a*lo, -d*lo, b*lo];
}
const P = Array.from({length:2500}, (_,i) => ({h:heart(), s:Math.random(), i}));
const T = Array.from({length:60}, (_,i) => ({h:heart(), w:WORDS[i%WORDS.length]}));
const ease = v => { v = Math.max(0, Math.min(1, v)); return v*v*(3-2*v); };

function view(x,y,z,angle){
  const X = x*Math.cos(angle) - z*Math.sin(angle);
  const Z = x*Math.sin(angle) + z*Math.cos(angle);
  const k = 3/(3+Z), s = Math.min(W,H*0.7)*0.36;
  return [W/2 + X*s*k, H*0.45 + y*s*k, Z, k];
}

function draw(now){
  const t = (now-start)/1000, angle = t*0.6;
  const form = ease((t-4)/4), gone = ease((t-16)/4);
  g.globalAlpha = 1;
  g.fillStyle = "rgba(0,0,0,0.35)"; g.fillRect(0,0,W,H);   // leaves trails
  g.fillStyle = "#fff";
  for (const p of P){
    const u = p.s*6.28 + t*0.9;
    const fx = Math.sin(u + p.i*0.001)*1.6;                 // the flock
    const fy = Math.sin(fx*2 + t*2)*0.4 + (p.i%50)/120 - 0.2;
    const fz = Math.cos(u*1.3)*0.8;
    let x = fx + (p.h[0]-fx)*form;
    let y = fy + (p.h[1]-fy)*form;
    let z = fz + (p.h[2]-fz)*form;
    x += gone*gone*(1+p.s*3);                               // wind
    y += gone*Math.sin(p.i)*0.8;
    const [sx,sy,,k] = view(x,y,z,angle*form);
    g.globalAlpha = (1-gone) * Math.min(1, 0.5*k);
    g.fillRect(sx, sy, 1.6*k, 1.6*k);
  }
  const show = ease((t-8)/2) * (1-gone);
  if (show > 0){
    g.textAlign = "center";
    T.forEach((w,i) => {
      const [sx,sy,Z,k] = view(...w.h, angle);
      if (Z > 0) return;                                    // front side only
      g.globalAlpha = show * Math.min(1, -Z*2);
      g.fillStyle = i%4 ? "#fff" : "#ff5c8a";
      g.font = 11*k + "px sans-serif";
      g.fillText(w.w, sx, sy);
    });
  }
  g.globalAlpha = ease((t-19)/2);
  g.fillStyle = "#fff"; g.textAlign = "center";
  g.font = "bold " + Math.min(34, W/13) + "px sans-serif";
  g.fillText(NAME, W/2, H*0.43, W*0.9);
  g.fillText(LAST, W/2, H*0.52, W*0.9);
  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);
</script>
</body>
</html>
