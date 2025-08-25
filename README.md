<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>The Alexicono Experience</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Coral+Pixels&display=swap" rel="stylesheet">
  <style>

    .audio-player {
      width: 200px;
      background: linear-gradient(180deg, #dcdcdc, #b0b0b0);
      border: 3px outset #666;
      padding: 10px;
      text-align: center;
      box-shadow: 4px 4px 0px #222;
      border-radius: 8px;
      position: absolute;
      bottom: 65px;
      left: 5px;
    }

        .player-header {
      background: navy;
      color: white;
      font-size: 14px;
      padding: 5px;
      margin-bottom: 8px;
      border: 2px inset #333;
      white-space: nowrap;
      overflow: hidden;
      box-sizing: border-box;
    }

    .player-header span {
      display: inline-block;
      padding-left: 100%; /* start off-screen */
      animation: scroll-text 12s linear infinite;
    }

    @keyframes scroll-text {
      0%   { transform: translateX(0%); }
      100% { transform: translateX(-100%); }
    }



    .controls button {
      background: silver;
      border: 2px outset #666;
      padding: 3px 8px;
      margin: 2px;
      font-size: 12px;
      cursor: pointer;
    }

    .controls button:active {
      border: 2px inset #333;
    }

    #seek {
      width: 80%;
      margin: 5px auto;
      display: block;
    }

    .coral-pixels-regular {
      font-family: "Coral Pixels", serif;
      font-weight: 400;
      font-style: normal;
    }


    .container {
      display: grid;
      grid-template-areas:
        "header header header"
        "left main right"
        "footer footer footer";
      grid-template-columns: 1fr 3fr 1fr;
      grid-template-rows: auto 1fr auto;
      min-height: 100vh;
      gap: 2px; /* spacing between grid cells */
      max-width: 1200px;
      margin: 0 auto;
      padding: 10px;
    }

    header { 
      font-family: "Coral Pixels";
      grid-area: header; 
      background-image: url("https://64.media.tumblr.com/11572328aece2e09870b05a302bb85a6/42cb08fb0519d2ed-4d/s400x600/73063d17e5aecf088827b1c7a80a9627b213347a.gif");
      opacity: 86%; 
      border-radius: 10px;
      text-align: center; 
      width: 100%;
      max-width: 1100px;
      max-height: 400px;
      padding: 1rem;
      margin: auto;
      font-size: large;
    }

    .left { 
      grid-area: left; 
      background-image: url("https://64.media.tumblr.com/11572328aece2e09870b05a302bb85a6/42cb08fb0519d2ed-4d/s400x600/73063d17e5aecf088827b1c7a80a9627b213347a.gif"); 
      position: relative;
      width: 100%;
      max-width: 250px;
      min-height: 400px;
      overflow: hidden;
      font-family: "Coral Pixels";
    }

    .movable {
        position: absolute;
        z-index: 10;
    }

    .draggable {
      cursor: grab;
    }

    .draggable:active {
      cursor: grabbing;
    }

    main { 
      grid-area: main; 
      background: white; 
      border: 5px solid black;
      border-style: inset;
      border-radius: 25px;
      max-width: 600px;
      width: 100%;
      max-height: auto;
      min-width: 600px;
      min-height: 700px;
      padding: 3rem;
      margin: auto;
      text-align: left;
      font-family: "Coral Pixels";
    }
      @media (max-width: 768px) {
    main {
      max-width: 100%;   /* take full width on phone */
      border-radius: 10px;
      padding: 1rem;
    }
  }


    .right { 
      grid-area: right; 
      background-image: url("https://64.media.tumblr.com/11572328aece2e09870b05a302bb85a6/42cb08fb0519d2ed-4d/s400x600/73063d17e5aecf088827b1c7a80a9627b213347a.gif");
      position: relative;
      width: 100%;
      max-width: 250px;
      min-height: 400px;
      overflow: hidden;
    }

    footer { 
      grid-area: footer; 
      background-image: url("https://64.media.tumblr.com/11572328aece2e09870b05a302bb85a6/42cb08fb0519d2ed-4d/s400x600/73063d17e5aecf088827b1c7a80a9627b213347a.gif"); 
      text-align: center;
      font-family: "Coral Pixels";
    }

    h1 {
      position: absolute;
      text-align: center;
    }

    p1 {
      position: absolute;
      left: 93px;
      top: 126px;
      font-size: 103%;
    }

    p2 {
      position: absolute;
      left: 412px;
      top: 520px;
      text-decoration: underline;
    }

    boxworld {
      position: relative;
      left: 340px;
      top: 90px;
      border-image: url("https://media.tenor.com/UZswyok8T-oAAAAM/pride-rainbow.gif") 30 / 3px;
      padding: 9px;
      font-size: 20px;
    }

    boxworld2 {
      position: absolute;
      border: 1px solid white;
      left: 656px;
      top: 300px;
      font-size: 16px;
      text-align: center;
    }

    talkbox {
      position: absolute;
      border-image: url("https://media.tenor.com/UZswyok8T-oAAAAM/pride-rainbow.gif") 30 / 3px;
      left: 367px;
      top: 550px;
      width: 16%;
      text-align: center;
      padding: 5px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>The Alexicono Experience</header>
    <aside class="left">
        <img src="https://blob.gifcities.org/gifcities/FOKNGYYBKA46B6A5R7DNBBEUIB3IS332.gif" class="movable" alt="Booty Click" style="top:3px; left: 76px; width: 160px; height: 120px;" bottom="20px">
        <img src="https://64.media.tumblr.com/61ae316dcb6828c41b6dd641d32f4ed5/c6c0d41d8a286cfd-1c/s250x400/7033ae0cc46b6fad135949646e44effe366425a0.gif" class="movable" alt="Computer Geek" style="top:312px; left: 85px; width: 150px; height: 20px">
        <img src="https://64.media.tumblr.com/b21e990cfbcc3b66489f88d7af558e24/3c7512c789785a26-e7/s250x400/2bf12630a5c195533d580f862c53f3427e2cb22b.gif" class="movable" alt="FourOhFour" style="top: 159px; left: 134px; width: 101px; height: 57px;">
        <img src="https://64.media.tumblr.com/5fb132f46943de6a82d9f41be030fdab/6672f487bca8affa-63/s100x200/401a4983706a9bcbbafcee9c560ec28251e901c1.pnj" class="movable" alt="Spidey Now" style="top: 219px; left: 146px; width: 88px; height: 31px;">
        <img src="https://64.media.tumblr.com/603280bb25174fe4ab92aa165ef7d0a8/321aa268678c99b9-ff/s100x200/d28fa8f73c9bd03444110b6b310f5a53cc2bd5eb.gif" class="movable" alt="DVDNow" style="top: 252px; left: 136px; width: 99px; height: 56px;">
        <img src="https://64.media.tumblr.com/1e0753aca743e2996f650680e7ca3ab6/c6c0d41d8a286cfd-da/s250x400/8d6b4e30a7a230c75953e4a79d1d17e88269962e.jpg" class="movable" alt="Stophating" style="bottom: 109px; left: 115px; width: 104px; height: 65px;">
        <img src="https://blob.gifcities.org/gifcities/3BBDKDXI23QDG7Z4AKKPLFG7ZUXPGVUR.gif" class="movable" class="movable" alt="SeekingRomance" style="bottom: 123px; left: 30px; width: 80px; height: 160px;">
        <img src="https://blob.gifcities.org/gifcities/4XYQPLNYXUFRRS2T7S3PT7SCFTDVALT7.gif" alt="Boogie" class="movable" style="top: 178px; left: 60px; width: 74px; height: 124px;">
        <img src="https://64.media.tumblr.com/836b728e08cad43cfc2db834fda9095f/edd74ecccac35666-b2/s100x200/98606fa78393e04101c34c1ad8ae3d8aee86ff3e.gif" alt="YouWon" class="movable" style="bottom: 292px; left: 69px; width: 150px; height: 150px">
        <img src="https://64.media.tumblr.com/474b148a30b8bcb0c86cb5f671649630/4fc7571dcd617d8d-3b/s400x600/d00a0df3b616292a27cb04733cb871a59290dd52.gif" alt="ScrollBar" class="movable" style="bottom: 275px; left: 70px; width: 320px; height: 10px; transform: rotate(90deg);">
       <img src="https://64.media.tumblr.com/ca6db5c13a88d33783bd65194f5f2178/659d822466175fd3-50/s100x200/b2a98db8e8ea392548bdf650321f42a4b91b3bad.gif" alt="Flippy" class="movable" style="bottom: 235px; left: 122px; width: 99px; height: 55px">
       <img src="https://64.media.tumblr.com/dbab00a8997732c1aebcea16fc9ccdc3/7335f8922591cbec-87/s250x400/4c3f47ff1f01e199f5692f780a67e10e1970eb4a.pnj" alt="Nightcore" class="movable" style="bottom: 176px; left: 120px; width: 101px; height: 57px;">
       <img src="https://64.media.tumblr.com/45de14e4f6e305493231beefbd484017/f9c2deddc4f66c19-70/s100x200/68e5de6fedf08232d04b9725c25b3b86762ccc7b.gif" class="movable" alt="Wolverine Cat Lick" style="right: 22px; bottom: 48px; width: 43%; height: auto;">
       <p1>Exclusives here...</p1>
    </aside>
    <main>
      <img src="https://blob.gifcities.org/gifcities/5FYQNE4CK6AY2DVDN7KHGLZ6LEVTVSS6.gif" class="movable" alt="Most Useless" style="top: 85px; left: 412px; width: 35%; height: auto">
      <img src="https://files.catbox.moe/uaq5cx.webp" class="movable" alt="Vandalized" style="top: 250px; left: 350px; width: 19%; height: auto">
      <!-- <img src="https://files.catbox.moe/vuaucs.webp" class="movable" alt="NonVandalized" style="top: 250px; left: 350px; width: 19%; height: auto; border: 2px solid black;"> -->
      <img id="draggableImage" src="https://files.catbox.moe/vuaucs.webp" class="movable draggable" alt="NonVandalized" style="top: 250px; left: 350px; width: 19%; height: auto; border: 2px solid black;">
      <p2>This is Alexicono</p2>
      <boxworld>Important Places To Go:</boxworld>
      <boxworld2>
        instagram
        <br>
        twitter (or x, if you're lame)
        <br>
        portfolio
        <br>
        itch.io
        <br>
        sign my WebBook! (coming soon)
        <br>
        <br>
        Can you find all my website easter eggs?
      </boxworld2>
      <talkbox>
        Who is Alexicono?
        <br>
        ────── ⋆⋅☆⋅⋆ ──────
        <br>
        Virginia Tech Super Senior
        <br>
        Computational Modeling and Data Analytics
        <br>
        Comic book enthusiast
        <br>
        Enjoys Video Games
        <br>
        Hugh Jackman Fan Site
        <br>
        Your new best friend. 
        <br>
        <br>
        Let's talk business tomorrow, fun today!
      </talkbox>
    </main>
    <aside class="right">
      <img src="https://blob.gifcities.org/gifcities/WUP3BEX6T3USJRAHHWSUBQVSNITXYZPF.gif" class="movable" alt="Logan Fan" style="top: 3px; left: 3px; width: 89px; height: 31px;">
      <img src="https://tom-mcgee.com/wp-content/uploads/2007/12/imgad.jpg" class="movable" alt="Christian Singles" style="top: 35px; left: 3px; width: 48%; height: auto;">
      <img src="https://64.media.tumblr.com/47b232505867ec4eed69960fe2c5e8da/edd74ecccac35666-c6/s250x400/684a2db068343731a47fe4f2183d398c9d793d07.gif" class="movable" alt="Amazon" style="top: 35px; left: 119px; width: 49%; height: auto;">
      <img src="https://blob.gifcities.org/gifcities/D43BMQWPYPMTSNMPA73FAT4HWF3XSPKR.gif" class="movable" alt="Sex yeah" style="top: 153px; left: 119px; width: 20%; height: auto">
      <img src="https://blob.gifcities.org/gifcities/BLS3T2G34GRYDB2TRKDENS24MQL6ERSL.gif" class="movable" alt="Xmenscroll" style="top: 153px; left: 167px; width: 20%; height: auto">
      <img src="https://64.media.tumblr.com/57bfac9f6bd431df9006398ef2b5fe69/23661ba2bdc60e0f-af/s100x200/c068610df14d84903c226c06aed0a33e3624116a.jpg" class="movable" alt="NotMyFriend" style="top: 202px; left: 119px; width: 40%; height: auto">
      <img src="https://64.media.tumblr.com/39e566ca98a81c947d7df58b8100f3cd/aafc9de618d36345-a7/s100x200/5c736b11391ac54dcedd8b0fb4de91aeb7cd89a9.pnj" class="movable" alt="SuckyStamp" style="top: 299px; left: 119px; width: 40%; height: auto">
      <img src="https://64.media.tumblr.com/4cf2b7a016173e990ec15e800930c819/048517b550743f13-a2/s250x400/ad25d1180c25b64a0009842adc2e422f037fa78d.gif" class="movable" alt="FakeDownload" style="left: 3px; top: 451px; width: 61%; height: auto">
      <img src="https://64.media.tumblr.com/077b0aafd21a61044a0ff5fbf4b73428/b821fdffdc0d9a53-0b/s400x600/da41a466a2bff522993aa1f8238b248d1232c66d.gif" class="movable" alt="DPandWV" style="right: 3px; top: 3px; width: 59%; height: 3.7%">
      <img src="https://64.media.tumblr.com/c94b6802589a524b67321ac85754a0ca/048517b550743f13-a3/s250x400/a5cdd7f044fef65f23cf2dfea2977a894d722c2b.gif" class="movable" alt="Rotating Star" style="left: 131px; top: 238px; width: 79.9%; height: 2.74%; transform: rotate(90deg)">
      <img src="https://blob.gifcities.org/gifcities/2SWAKUHBYODDQRSXEICIFTKQ3SDSATTX.gif" class="movable" alt="Link Sword" style="left: 85px; top: 333px; width: 70%; height: auto">
      <img src="https://64.media.tumblr.com/5c1cc04d9d6531961f1dd475f62962e2/e37db360a888447f-e4/s100x200/35a7d972d570808fa99f17059435c392af24aa6f.gif" class="movable" alt="BoyFromOz" style="left: 3px; bottom: 233px; width: 40%; height: auto">
      <img src="https://files.catbox.moe/wdann9.gif" class="movable" alt="Clover" style="left: 103px; bottom: 233px; width: 27.5%; height: auto">
      <div class="audio-player">
        <div class="player-header">
          <span>I Still Call Australia Home - The Boy From Oz/Original Cast</span>
        </div>
        <audio id="music" src="homesweetaustralia.mp3"></audio>
        <div class="controls">
          <button id="play">▶</button>
          <button id="pause">⏸</button>
          <input type="range" id="seek" value="0" min="0" max="100">
          <button id="mute">🔇</button>
        </div>
      </div>
    </aside>
    <footer>© alexicono 2025 | CC graphics</footer>
  </div>
  <script>
    const draggable = document.getElementById("draggableImage");
    let offsetX, offsetY, isDown = false;
    
    
    draggable.addEventListener("mousedown", (e) => {
    isDown = true;
    offsetX = e.clientX - draggable.offsetLeft;
    offsetY = e.clientY - draggable.offsetTop;
    });
    
    
    document.addEventListener("mouseup", () => {
    isDown = false;
    });
    
    
    document.addEventListener("mousemove", (e) => {
    if (!isDown) return;
    draggable.style.left = e.clientX - offsetX + "px";
    draggable.style.top = e.clientY - offsetY + "px";
    });
    document.addEventListener("DOMContentLoaded", () => {
      const audio = document.getElementById("music");
      const playBtn = document.getElementById("play");
      const pauseBtn = document.getElementById("pause");
      const muteBtn = document.getElementById("mute");
      const seekBar = document.getElementById("seek");

      playBtn.addEventListener("click", () => { audio.play(); });
      pauseBtn.addEventListener("click", () => { audio.pause(); });
      muteBtn.addEventListener("click", () => { audio.muted = !audio.muted; });

      seekBar.addEventListener("input", () => {
        audio.currentTime = (seekBar.value / 100) * audio.duration;
      });

      audio.addEventListener("timeupdate", () => {
        seekBar.value = (audio.currentTime / audio.duration) * 100;
      });
    });


    </script>
</body>
</html>
