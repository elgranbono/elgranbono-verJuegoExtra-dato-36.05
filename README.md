<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gran Sorteo Extra</title>
<style>
:root{color-scheme:dark;--bg:#0b0b17;--panel:#1a1a28;--line:#3a3520;--gold:#ffd21a;--gold-soft:#ffe680;--text:#f4f1e6;--muted:#b9b39a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*,*::before,*::after{box-sizing:inherit}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 0%,#1b1b33 0%,var(--bg) 60%);color:var(--text);font-family:"Roboto","Segoe UI",system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;padding:20px 16px 32px}
.sim{background:linear-gradient(90deg,#ffd21a,#ffab00);color:#1a1500;font-weight:700;font-size:13px;letter-spacing:.06em;padding:8px 18px;border-radius:999px}
h1{margin:18px 0 22px;font-size:clamp(30px,7vw,48px);color:var(--gold-soft);text-align:center;text-shadow:0 0 28px rgba(255,210,26,.35)}
.datos{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;width:100%;max-width:680px}
.dato{flex:1 1 150px;max-width:220px;background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:14px 12px;text-align:center}
.dato.premio{background:#2b2316;flex-basis:100%;max-width:220px}
.dato small{display:block;color:var(--gold);font-weight:700;font-size:12px;letter-spacing:.12em;margin-bottom:6px}
.dato b{font-size:22px}
.bombo{position:relative;margin-top:28px;width:min(86vw,420px);aspect-ratio:1}
canvas{width:100%;height:100%;display:block}
.nota{margin-top:18px;color:var(--muted);font-size:13px;text-align:center;max-width:380px}
</style>
</head>
<body>
<div class="sim">SIMULACIÓN · SORTEO EXTRA</div>
<h1>Gran Sorteo Extra</h1>
<div class="datos">
  <div class="dato"><small>FECHA SORTEO</small><b id="vFecha">04/12/2026</b></div>
  <div class="dato"><small>HORA SORTEO</small><b id="vHora">16:00</b></div>
  <div class="dato premio"><small>PREMIO</small><b id="vPremio">1000</b></div>
</div>
<div class="bombo"><canvas id="c" aria-label="Bolitas girando dentro del bombo"></canvas></div>
<p class="nota"></p>
<script>
// >>> CONFIGURA AQUÍ los datos del sorteo (o cámbialos desde el link: ?fecha=10/12/2026&hora=18:30&premio=5000)
var CONFIG={fecha:'04/12/2026',hora:'16:00',premio:'1000'};
(function(){
  var q=new URLSearchParams(location.search);
  ['fecha','hora','premio'].forEach(function(k){
    var v=q.get(k);if(v){CONFIG[k]=v.slice(0,30);}
  });
  document.getElementById('vFecha').textContent=CONFIG.fecha;
  document.getElementById('vHora').textContent=CONFIG.hora;
  document.getElementById('vPremio').textContent=CONFIG.premio;
})();
</script>
<script>
(function(){
  var cv=document.getElementById('c'),ctx=cv.getContext('2d');
  var S=0,R=0,balls=[],N=46,dpr=Math.min(window.devicePixelRatio||1,2);
  var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function size(){
    var r=cv.getBoundingClientRect();S=r.width;
    cv.width=S*dpr;cv.height=S*dpr;ctx.setTransform(dpr,0,0,dpr,0,0);
    R=S/2-6;
  }
  size();
  var br=function(){return S*0.036};
  for(var i=0;i<N;i++){
    var a=Math.random()*Math.PI*2,d=Math.random()*(R-br()*2);
    var v=S*(0.004+Math.random()*0.004),t=Math.random()*Math.PI*2;
    balls.push({x:S/2+Math.cos(a)*d,y:S/2+Math.sin(a)*d,vx:Math.cos(t)*v,vy:Math.sin(t)*v,n:Math.floor(Math.random()*10)});
  }
  window.addEventListener('resize',function(){var o=S;size();var k=S/o;balls.forEach(function(b){b.x*=k;b.y*=k;b.vx*=k;b.vy*=k;});});
  function step(){
    var r=br(),cx=S/2,cy=S/2;
    balls.forEach(function(b){
      var sx=b.x-cx,sy=b.y-cy,sd=Math.hypot(sx,sy)||1;
         // empuje en círculo: hace que den vueltas
      
      
      var sp=Math.hypot(b.vx,b.vy),max=S*0.006;
      if(sp>0){b.vx*=max/sp;b.vy*=max/sp;}   // velocidad constante, como protector de pantalla
      b.x+=b.vx;b.y+=b.vy;
      var dx=b.x-cx,dy=b.y-cy,dist=Math.hypot(dx,dy);
      if(dist>R-r){
        var nx=dx/dist,ny=dy/dist,dot=b.vx*nx+b.vy*ny;
        b.vx-=2*dot*nx;b.vy-=2*dot*ny;
        b.x=cx+nx*(R-r);b.y=cy+ny*(R-r);
        
      }
    });
    for(var i=0;i<N;i++)for(var j=i+1;j<N;j++){
      var a=balls[i],c=balls[j],dx=c.x-a.x,dy=c.y-a.y,d=Math.hypot(dx,dy),m=r*2;
      if(d>0&&d<m){
        var nx=dx/d,ny=dy/d,p=(m-d)/2;
        a.x-=nx*p;a.y-=ny*p;c.x+=nx*p;c.y+=ny*p;
        var rv=(c.vx-a.vx)*nx+(c.vy-a.vy)*ny;
        if(rv<0){a.vx+=rv*nx;a.vy+=rv*ny;c.vx-=rv*nx;c.vy-=rv*ny;}
      }
    }
  }
  function draw(){
    var r=br(),cx=S/2,cy=S/2;
    ctx.clearRect(0,0,S,S);
    var g=ctx.createRadialGradient(cx,cy,R*0.2,cx,cy,R);
    g.addColorStop(0,'#1a1a2a');g.addColorStop(1,'#10101c');
    ctx.beginPath();ctx.arc(cx,cy,R,0,7);ctx.fillStyle=g;ctx.fill();
    ctx.lineWidth=4;ctx.strokeStyle='rgba(255,210,26,.55)';ctx.stroke();
    balls.forEach(function(b){
      var bg=ctx.createRadialGradient(b.x-r*.35,b.y-r*.4,r*.1,b.x,b.y,r);
      bg.addColorStop(0,'#ffcf6b');bg.addColorStop(.5,'#f28a14');bg.addColorStop(1,'#9a4a05');
      ctx.beginPath();ctx.arc(b.x,b.y,r,0,7);ctx.fillStyle=bg;ctx.fill();
      ctx.fillStyle='#2a1500';ctx.font='700 '+Math.round(r*1.1)+'px Roboto,Segoe UI,sans-serif';
      ctx.save();ctx.translate(b.x,b.y+r*.05);ctx.rotate(b.rot||0);ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(b.n,0,0);ctx.restore();
    });
    var hl=ctx.createRadialGradient(cx-R*.3,cy-R*.4,R*.05,cx-R*.3,cy-R*.4,R*.55);
    hl.addColorStop(0,'rgba(255,255,255,.22)');hl.addColorStop(1,'rgba(255,255,255,0)');
    ctx.beginPath();ctx.arc(cx,cy,R-2,0,7);ctx.fillStyle=hl;ctx.fill();
  }
  function loop(){step();draw();requestAnimationFrame(loop);}
  loop();   // siempre animado, aunque el celular tenga activado "reducir animaciones"
})();
</script>
</body>
</html>
