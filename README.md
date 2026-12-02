
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Bhavya ♡</title>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;1,500&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;padding:24px 12px;
 display:flex;align-items:center;justify-content:center;
 background:radial-gradient(circle at center,#a21b35,#4d0614 75%);
 font-family:'Caveat',cursive;color:#38271e;
}
.wrapper{width:min(94vw,440px);perspective:1800px}
.book{
 height:640px;position:relative;transform-style:preserve-3d;
 background:#171311;border:10px solid #201918;
 border-radius:5px 15px 15px 5px;
 box-shadow:0 22px 65px #16030a;
}
.book:after{
 content:"";position:absolute;inset:12px;
 border:1px solid #b18c62;pointer-events:none;z-index:30;
}
.page{
 position:absolute;inset:13px;padding:28px 22px;
 background:
 radial-gradient(ellipse at 10% 15%,#b79b7040,transparent 40%),
 radial-gradient(ellipse at 90% 90%,#b08c5940,transparent 40%),
 repeating-linear-gradient(0deg,#f2e6cf,#f2e6cf 3px,#eddfc3 4px);
 border:1px solid #bba17c;
 transform-origin:left center;
 transform-style:preserve-3d;
 transition:transform 1s cubic-bezier(.2,.7,.2,1);
 backface-visibility:hidden;
 overflow:hidden;
}
.page.flipped{transform:rotateY(-180deg)}
.content{
 height:100%;overflow-y:auto;position:relative;z-index:2;
 display:flex;flex-direction:column;align-items:center;
 text-align:center;justify-content:center;
 scrollbar-width:thin;
}
.eyebrow{font-size:15px;letter-spacing:3px;text-transform:uppercase;color:#84654b}
h1,h2{font-family:'Playfair Display',serif;font-weight:500}
h1{font-size:37px;margin:13px 0;line-height:1.2}
h2{font-size:25px;margin:8px 0 14px}
p{font-size:21px;line-height:1.4;margin:8px 0}
.small{font-size:17px;color:#866b50}
.emoji{font-size:30px;margin:10px}
.washi{
 position:absolute;top:8px;left:50%;
 transform:translateX(-50%) rotate(-4deg);
 height:22px;width:78px;background:#c5a77b99;z-index:4;
}
.polaroid{
 width:190px;height:220px;background:#fffaf0;
 padding:10px 10px 29px;margin:12px auto;
 box-shadow:2px 5px 13px #45352c55;transform:rotate(-2deg);
 flex-shrink:0;
}
.polaroid img{width:100%;height:100%;object-fit:cover}
.placeholder{
 width:100%;height:100%;background:#e7d8bd;
 display:flex;align-items:center;justify-content:center;
 color:#856b4e;font-size:18px;
}
.caption{font-size:18px;margin-top:0}
.note{
 background:#e5d4b2;padding:12px;margin:12px 0;
 box-shadow:2px 3px 7px #0002;transform:rotate(1deg);
 font-size:20px;width:90%;
}
.letter{text-align:left;width:100%}
.letter p{font-size:20px;line-height:1.42;margin:10px 0}
.controls{
 display:flex;justify-content:space-between;align-items:center;
 margin-top:20px;color:#f7e9d7;font-family:Arial,sans-serif;
}
button{
 padding:12px 20px;background:#24191a;
 color:#f5e6d2;border:1px solid #c8a77f;border-radius:4px;
 cursor:pointer;font-size:14px;
}
button:disabled{opacity:.3}
#counter{font-size:13px;letter-spacing:2px}
</style>
</head>

<body>
<div class="wrapper">
<div class="book" id="book">

<!-- COVER -->
<section class="page" style="z-index:20">
<div class="content">
<div class="eyebrow">A little book made with love</div>
<div class="emoji">🎀 🌷 ♡ 🌷 🎀</div>
<h1>For Bhavya</h1>
<p>A scrapbook of little memories,<br>big feelings and endless love.</p>
<div class="emoji">🦋 💌 ✨</div>
<p class="small">Open when you're ready...</p>
</div>
</section>

<!-- INTRO -->
<section class="page" style="z-index:19">
<div class="content">
<div class="eyebrow">A special day</div>
<h1>Happiest Birthday!!</h1>
<div class="emoji">🎂🎉💗</div>
<p>Today is all about celebrating someone who deserves the sweetest happiness, the biggest smiles and all the love in this world.</p>
<p>And that someone is YOU, Bhavya!! 🥹💕</p>
</div>
</section>

<!-- PHOTO 1 -->
<section class="page" style="z-index:18"><div class="content">
<div class="eyebrow">Memory no. 01</div>
<h2>Pretty little moment 📸</h2>
<div class="polaroid"><div class="placeholder">Photo 01 🌷</div></div>
<p class="caption">A little moment worth keeping forever ♡</p>
</div></section>

<!-- PHOTO 2 -->
<section class="page" style="z-index:17"><div class="content">
<div class="eyebrow">Memory no. 02</div>
<h2>That lovely smile 🥹</h2>
<div class="polaroid"><div class="placeholder">Photo 02 💗</div></div>
<p class="caption">Some smiles just make everything better.</p>
</div></section>

<!-- LETTER 1 -->
<section class="page" style="z-index:16"><div class="content">
<div class="eyebrow">A letter from the heart</div>
<h2>Dear Bhavya... 💌</h2>
<div class="letter">
<p>Okayyy, first of all, HAPPY BIRTHDAYYYYY!! 😭🎀💗</p>
<p>I honestly don't even know where to begin because there are so many things I want to say. But today I just want you to know how incredibly special you are.</p>
<p>You are genuinely such a beautiful person, and I'm not talking only about how pretty you look. There's something so lovely about your presence, your personality and the little things that make you YOU. 🦋</p>
</div>
</div></section>

<!-- PHOTO 3 -->
<section class="page" style="z-index:15"><div class="content">
<div class="eyebrow">Memory no. 03</div><h2>Little sunshine ☀️</h2>
<div class="polaroid"><div class="placeholder">Photo 03 🌼</div></div>
<p class="caption">Keep being your wonderful self!</p>
</div></section>

<!-- PHOTO 4 -->
<section class="page" style="z-index:14"><div class="content">
<div class="eyebrow">Memory no. 04</div><h2>One for the scrapbook 🎀</h2>
<div class="polaroid"><div class="placeholder">Photo 04 💌</div></div>
<p class="caption">A picture, a feeling, a forever memory.</p>
</div></section>

<!-- LETTER 2 -->
<section class="page" style="z-index:13"><div class="content">
<div class="eyebrow">Things you should know</div>
<h2>You're one of a kind ✨</h2>
<div class="letter">
<p>Bhavya, you have such a pretty kind of energy. The kind that makes ordinary moments feel a little more special. Your smile deserves its own appreciation post, seriously!! 😭💗</p>
<p>You're beautiful in your own way, adorable without even trying, and there's so much to appreciate about your personality. Never let anyone make you feel like you need to become someone else to be enough.</p>
<p>Stay confident, stay happy, and never stop being the person you are. The world needs more genuine and lovely people like you. 🌷</p>
</div>
</div></section>

<!-- PHOTO 5 -->
<section class="page" style="z-index:12"><div class="content">
<div class="eyebrow">Memory no. 05</div><h2>Cutie moment 💗</h2>
<div class="polaroid"><div class="placeholder">Photo 05 🦋</div></div>
<p class="caption">Too cute not to save!</p>
</div></section>

<!-- PHOTO 6 -->
<section class="page" style="z-index:11"><div class="content">
<div class="eyebrow">Memory no. 06</div><h2>Another favourite 🌸</h2>
<div class="polaroid"><div class="placeholder">Photo 06 🎀</div></div>
<p class="caption">A little piece of happiness.</p>
</div></section>

<!-- LETTER 3 -->
<section class="page" style="z-index:10"><div class="content">
<div class="eyebrow">My birthday wishes</div>
<h2>For your new chapter 💫</h2>
<div class="letter">
<p>I wish you a year filled with the kind of happiness that doesn't need a reason. I hope you laugh until your stomach hurts, make memories you'll talk about for years, and experience moments that make you feel truly grateful. 🥹</p>
<p>May your dreams get closer, your worries get lighter, and your days become brighter. May you always find people who appreciate you, respect you and celebrate you exactly as you are.</p>
<p>And whenever life gets a little difficult, I hope you remember how strong and capable you are. You deserve beautiful things, Bhavya. Never forget that. 💗</p>
</div>
</div></section>

<!-- PHOTO 7 -->
<section class="page" style="z-index:9"><div class="content">
<div class="eyebrow">Memory no. 07</div><h2>Beautiful you 🌷</h2>
<div class="polaroid"><div class="placeholder">Photo 07 💕</div></div>
<p class="caption">A moment frozen in time.</p>
</div></section>

<!-- PHOTO 8 -->
<section class="page" style="z-index:8"><div class="content">
<div class="eyebrow">Memory no. 08</div><h2>Picture perfect 📷</h2>
<div class="polaroid"><div class="placeholder">Photo 08 🦋</div></div>
<p class="caption">Some memories deserve a special place.</p>
</div></section>

<!-- LETTER 4 -->
<section class="page" style="z-index:7"><div class="content">
<div class="eyebrow">One last little thing</div>
<h2>Never forget this ♡</h2>
<div class="letter">
<p>I hope you always see yourself with kindness. I hope you realise how much beauty there is in being yourself. Your little quirks, your laughter, your expressions and all those tiny things that make you different are worth celebrating.</p>
<p>Don't ever dim your sparkle to fit into someone else's idea of perfect. You don't have to be perfect to be wonderful. You already have your own magic. ✨</p>
<p>Keep growing, glowing, laughing and making this world a little more beautiful just by being in it. 🥹🌷</p>
</div>
</div></section>

<!-- PHOTO 9 -->
<section class="page" style="z-index:6"><div class="content">
<div class="eyebrow">Memory no. 09</div><h2>Forever favourite 🎀</h2>
<div class="polaroid"><div class="placeholder">Photo 09 🌸</div></div>
<p class="caption">A special little frame for you.</p>
</div></section>

<!-- PHOTO 10 -->
<section class="page" style="z-index:5"><div class="content">
<div class="eyebrow">Memory no. 10</div><h2>Just because 💗</h2>
<div class="polaroid"><div class="placeholder">Photo 10 🌷</div></div>
<p class="caption">Because you're worth celebrating.</p>
</div></section>

<!-- PHOTO 11 -->
<section class="page" style="z-index:4"><div class="content">
<div class="eyebrow">Memory no. 11</div><h2>A little more love 🦋</h2>
<div class="polaroid"><div class="placeholder">Photo 11 💌</div></div>
<p class="caption">One more memory to treasure.</p>
</div></section>

<!-- PHOTO 12 -->
<section class="page" style="z-index:3"><div class="content">
<div class="eyebrow">Memory no. 12</div><h2>The last photo 🌼</h2>
<div class="polaroid"><div class="placeholder">Photo 12 🎀</div></div>
<p class="caption">And a million more memories to come!</p>
</div></section>

<!-- FINAL -->
<section class="page" style="z-index:2">
<div class="content">
<div class="eyebrow">The final page</div>
<div class="emoji">🎀💗🌷</div>
<h1>Happiest Birthday, Bhavya!</h1>
<p>Keep smiling, keep shining, and keep being the beautiful soul that you are.</p>
<p>Sending you the biggest bundle of happiness, love and hugs! 💌🦋</p>
<h2>With lots of love ♡</h2>
<div class="emoji">😭💗✨🎂</div>
<p class="small">End of this little book, never the wishes.</p>
</div>
</section>

</div>

<div class="controls">
<button id="prev" onclick="turn(-1)" disabled>← Back</button>
<span id="counter">01 / 18</span>
<button id="next" onclick="turn(1)">Next →</button>
</div>
</div>

<script>
const pages=[...document.querySelectorAll('.page')];
let current=0;

function update(){
 document.getElementById('prev').disabled=current===0;
 document.getElementById('next').disabled=current===pages.length;
 document.getElementById('counter').textContent=
 String(Math.min(current+1,pages.length)).padStart(2,'0')
 +' / '+String(pages.length).padStart(2,'0');
}

function turn(direction){
 if(direction===1 && current<pages.length){
  pages[current].classList.add('flipped');
  current++;
 }else if(direction===-1 && current>0){
  current--;
  pages[current].classList.remove('flipped');
 }
 update();
}
update();
</script>
</body>
</html>

