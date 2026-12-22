/* 看影片學英文 — 音檔版外掛（lesson-audio.js）
   給「沒有影片、只有音檔」的一課用（例如 ICRT News Lunchbox）。
   放在 lesson-engine2.js 前面載入；LESSON 裡要有 audio（音檔網址），可加 page（原始網頁）、credit（出處文字）。
   做法：用網頁內建的 <audio> 假裝成 YouTube 播放器，所以 lesson-engine2.js 完全不用改，其他課也不受影響。 */
(function(){
const L=window.LESSON;
if(!L||!L.audio)return;
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const mmss=t=>{t=Math.max(0,Math.floor(t||0));return Math.floor(t/60)+':'+String(t%60).padStart(2,'0')};
let A=null,okReady=false;
const srcAt=t=>L.audio+'#t='+Math.max(0,Math.floor(t||0));

// 1) 不載入 YouTube API，改成直接告訴共用程式「播放器準備好了」
const head=document.head,origAppend=head.appendChild;
head.appendChild=function(n){
  if(n&&n.tagName==='SCRIPT'&&/youtube\.com\/iframe_api/.test(n.src||'')){
    setTimeout(()=>{if(typeof window.onYouTubeIframeAPIReady==='function')window.onYouTubeIframeAPIReady()},0);
    head.appendChild=origAppend;return n;
  }
  return origAppend.call(this,n);
};

// 2) 音檔無法播放時，原本會開 YouTube 的地方改開音檔（從那個秒數開始）
const origOpen=window.open;
window.open=function(u,...r){
  if(typeof u==='string'&&/youtube\.com\/watch/.test(u)){const m=u.match(/[?&]t=(\d+)/);return origOpen.call(window,srcAt(m?+m[1]:0),...r)}
  return origOpen.call(window,u,...r);
};
document.addEventListener('click',e=>{
  const a=e.target.closest&&e.target.closest('a[href*="youtube.com/watch"]');
  if(!a||okReady)return;e.preventDefault();e.stopImmediatePropagation();
  window.open(srcAt(+a.dataset.s||0),'_blank');
},true);

// 3) 假的 YT.Player
const css=`.player .aud{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;gap:clamp(6px,1.4vw,14px);padding:clamp(12px,3vw,34px);
background:radial-gradient(circle at 85% 15%,#f3c86b 0,#f3c86b00 38%),linear-gradient(160deg,#6b3d1c,#2a170a);color:#fbeed6;cursor:pointer;user-select:none}
.player .aud .ah{display:flex;align-items:center;gap:.5em;font:600 clamp(13px,1.3vw,22px)/1.2 Fredoka,"Noto Sans TC",sans-serif;opacity:.9}
.player .aud .at{font:700 clamp(18px,2.5vw,44px)/1.15 Fredoka,"Noto Sans TC",sans-serif;word-break:keep-all;overflow-wrap:break-word}
.player .aud .as{min-height:2.6em;font-size:clamp(14px,1.45vw,26px);line-height:1.3}
.player .aud .as .zh{display:block;opacity:.8;font-size:.85em}
.player .aud .ar{display:flex;align-items:center;gap:clamp(8px,1vw,14px)}
.player .aud .pp{flex:none;width:clamp(44px,4.6vw,76px);height:clamp(44px,4.6vw,76px);border-radius:50%;border:0;background:#fbeed6;color:#5a3418;font-size:clamp(18px,2vw,32px);cursor:pointer}
.player .aud .bar{flex:1;height:clamp(10px,1vw,16px);border-radius:999px;background:#fbeed633;position:relative;cursor:pointer}
.player .aud .bar i{position:absolute;left:0;top:0;bottom:0;border-radius:999px;background:#f3c86b;width:0}
.player .aud .tm{flex:none;font:500 clamp(13px,1.2vw,20px) Fredoka,sans-serif;min-width:5.5em;text-align:right}
.player .aud .cr{font-size:clamp(11px,.95vw,15px);opacity:.75}.player .aud .cr a{color:inherit}
.player .aud .wave{display:flex;gap:4px;align-items:flex-end;height:clamp(18px,2.4vw,40px)}
.player .aud .wave b{width:clamp(4px,.45vw,8px);background:#f3c86b;border-radius:3px;height:20%;transition:height .15s}
.player .aud.on .wave b{animation:audw .9s ease-in-out infinite}.player .aud .wave b:nth-child(2n){animation-delay:.2s}.player .aud .wave b:nth-child(3n){animation-delay:.45s}
@keyframes audw{0%,100%{height:20%}50%{height:100%}}
@media(prefers-reduced-motion:reduce){.player .aud.on .wave b{animation:none;height:60%}}`;
document.head.insertAdjacentHTML('beforeend','<style>'+css+'</style>');

window.YT={Player:function(id,opts){
  const ev=(opts&&opts.events)||{},el=document.getElementById(id);
  const scenes=L.scenes||[];
  el.innerHTML=`<div class="aud" title="點一下播放／暫停">
    <div class="ah">📻 ${esc(L.series||'Listening')}<span class="wave" aria-hidden="true">${'<b></b>'.repeat(9)}</span></div>
    <div class="at en">${esc(L.title||'')}</div>
    <div class="as" aria-live="polite"></div>
    <div class="ar"><button class="pp" type="button" aria-label="播放">▶</button><div class="bar" role="slider" aria-label="播放進度"><i></i></div><span class="tm">0:00</span></div>
    ${L.credit?`<div class="cr">${L.page?`<a href="${esc(L.page)}" target="_blank" rel="noopener">${esc(L.credit)}</a>`:esc(L.credit)}</div>`:''}
  </div>`;
  A=new Audio();A.preload='auto';A.src=L.audio;
  const box=el.querySelector('.aud'),pp=el.querySelector('.pp'),bar=el.querySelector('.bar'),fill=bar.querySelector('i'),tm=el.querySelector('.tm'),as=el.querySelector('.as');
  let lastScene=-1;
  const paint=()=>{const t=A.currentTime||0,d=A.duration||L.duration||0;
    fill.style.width=d?(Math.min(1,t/d)*100).toFixed(2)+'%':'0';tm.textContent=mmss(t)+' / '+mmss(d);
    const on=!A.paused&&!A.ended;box.classList.toggle('on',on);pp.textContent=on?'⏸':'▶';pp.setAttribute('aria-label',on?'暫停':'播放');
    let k=-1;scenes.forEach((s,i)=>{if(t>=s[0]&&t<s[1])k=i});
    if(k!==lastScene){lastScene=k;as.innerHTML=k<0?'':`<span class="en">${esc(scenes[k][2])}</span><span class="zh">${esc(scenes[k][3])}</span>`}};
  ['timeupdate','play','pause','ended','loadedmetadata','seeked','ratechange'].forEach(n=>A.addEventListener(n,paint));
  setInterval(paint,250);
  pp.addEventListener('click',e=>{e.stopPropagation();A.paused?A.play().catch(()=>{}):A.pause()});
  box.addEventListener('click',e=>{if(e.target.closest('a,.bar'))return;A.paused?A.play().catch(()=>{}):A.pause()});
  bar.addEventListener('click',e=>{e.stopPropagation();const r=bar.getBoundingClientRect(),d=A.duration||L.duration||0;if(d)A.currentTime=Math.max(0,Math.min(1,(e.clientX-r.left)/r.width))*d});
  A.addEventListener('error',()=>{okReady=false;
    const fb=document.querySelector('.fallback');
    if(fb)fb.innerHTML='<b>這裡無法直接播放音檔</b><p>每個 ▶ 按鈕會在新分頁開啟音檔，從對應的秒數開始播放。</p><p class="long">如果新分頁也打不開，可能是音檔網站暫時連不上，或檔案已經移除。</p>';
    if(ev.onError)ev.onError({data:'audio'})});
  const P=this;
  P.getCurrentTime=()=>A.currentTime||0;
  P.getDuration=()=>A.duration||L.duration||0;
  P.getPlayerState=()=>A.ended?0:A.paused?2:1;
  P.playVideo=()=>{const r=A.play();if(r&&r.catch)r.catch(()=>{})};
  P.pauseVideo=()=>A.pause();
  P.seekTo=t=>{try{A.currentTime=Math.max(0,+t||0)}catch(x){}};
  P.setPlaybackRate=r=>{A.playbackRate=+r||1};
  P.mute=()=>{A.muted=true};P.unMute=()=>{A.muted=false};
  P.setVolume=v=>{A.volume=Math.max(0,Math.min(1,(+v||0)/100))};
  P.getIframe=()=>el;
  okReady=true;
  setTimeout(()=>{if(ev.onReady)ev.onReady({target:P})},0);
}};
})();
