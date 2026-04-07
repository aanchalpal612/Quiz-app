<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Quiz — Anchal Pal</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
    body {
      font-family: 'Poppins', sans-serif;
      min-height: 100vh;
      background: linear-gradient(160deg, #0f2035 0%, #1a3a5c 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
    }
    .card {
      background: #fff;
      border-radius: 24px;
      width: 100%;
      max-width: 520px;
      padding: 34px 32px;
      box-shadow: 0 24px 70px rgba(0,0,0,0.35);
    }

    /* START */
    .start { text-align: center; }
    .start .icon { font-size: 3.2rem; margin-bottom: 14px; }
    .start h1 { font-size: 1.7rem; font-weight: 700; color: #1B3A5C; margin-bottom: 8px; }
    .start p { color: #888; font-size: 0.88rem; line-height: 1.65; margin-bottom: 10px; }
    .start .pool-note { font-size: 0.78rem; color: #2E6DA4; background: #EAF2FB; border-radius: 10px; padding: 8px 14px; margin-bottom: 24px; display: inline-block; }
    .start-btn { background: linear-gradient(135deg, #1B3A5C, #2E6DA4); color: #fff; border: none; border-radius: 14px; padding: 14px 40px; font-family: 'Poppins', sans-serif; font-size: 1rem; font-weight: 600; cursor: pointer; transition: opacity 0.2s; }
    .start-btn:hover { opacity: 0.9; }

    /* QUIZ */
    .quiz { display: none; }
    .top-bar { display: flex; justify-content: space-between; font-size: 0.78rem; color: #aaa; margin-bottom: 8px; }
    .prog-wrap { background: #f0f7ff; border-radius: 10px; height: 7px; margin-bottom: 26px; overflow: hidden; }
    .prog-fill { background: linear-gradient(90deg, #1B3A5C, #2E6DA4); height: 100%; border-radius: 10px; transition: width 0.4s ease; }
    .q-tag { font-size: 0.75rem; font-weight: 600; color: #2E6DA4; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 8px; }
    .q-cat { font-size: 0.72rem; color: #bbb; margin-bottom: 10px; }
    .q-text { font-size: 1.1rem; font-weight: 600; color: #1B3A5C; line-height: 1.5; margin-bottom: 24px; }

    .opts { display: flex; flex-direction: column; gap: 11px; margin-bottom: 22px; }
    .opt {
      border: 2px solid #eef4fb;
      background: #fff;
      border-radius: 14px;
      padding: 14px 18px;
      font-family: 'Poppins', sans-serif;
      font-size: 0.92rem;
      color: #444;
      cursor: pointer;
      text-align: left;
      display: flex; align-items: center; gap: 12px;
      transition: all 0.18s;
    }
    .opt:hover:not([disabled]) { border-color: #2E6DA4; background: #f0f7ff; }
    .opt .ltr { width: 28px; height: 28px; border-radius: 50%; background: #f0f7ff; color: #2E6DA4; font-weight: 700; font-size: 0.82rem; display: flex; align-items: center; justify-content: center; flex-shrink: 0; transition: all 0.18s; }
    .opt.correct { border-color: #27ae60; background: #eafaf1; color: #1e8449; }
    .opt.correct .ltr { background: #27ae60; color: #fff; }
    .opt.wrong { border-color: #e74c3c; background: #fdf0f0; color: #c0392b; }
    .opt.wrong .ltr { background: #e74c3c; color: #fff; }

    .feedback { font-size: 0.88rem; font-weight: 600; text-align: center; padding: 11px; border-radius: 12px; margin-bottom: 18px; display: none; }
    .feedback.ok  { background: #eafaf1; color: #1e8449; display: block; }
    .feedback.bad { background: #fdf0f0; color: #c0392b; display: block; }

    .next-btn { width: 100%; background: linear-gradient(135deg, #1B3A5C, #2E6DA4); color: #fff; border: none; border-radius: 14px; padding: 15px; font-family: 'Poppins', sans-serif; font-size: 0.95rem; font-weight: 600; cursor: pointer; display: none; transition: opacity 0.2s; }
    .next-btn:hover { opacity: 0.9; }

    /* RESULT */
    .result { display: none; text-align: center; }
    .score-ring { width: 130px; height: 130px; border-radius: 50%; background: linear-gradient(135deg, #1B3A5C, #2E6DA4); margin: 0 auto 22px; display: flex; flex-direction: column; align-items: center; justify-content: center; color: #fff; }
    .score-ring .big { font-size: 2.2rem; font-weight: 700; }
    .score-ring .sm  { font-size: 0.72rem; opacity: 0.8; }
    .result h2 { font-size: 1.45rem; color: #1B3A5C; margin-bottom: 8px; }
    .result p  { color: #888; font-size: 0.88rem; line-height: 1.6; margin-bottom: 10px; }
    .rounds-note { font-size: 0.78rem; color: #2E6DA4; background: #EAF2FB; border-radius: 10px; padding: 8px 14px; margin-bottom: 24px; display: inline-block; }
    .retry-btn { background: linear-gradient(135deg, #1B3A5C, #2E6DA4); color: #fff; border: none; border-radius: 14px; padding: 14px 36px; font-family: 'Poppins', sans-serif; font-size: 0.95rem; font-weight: 600; cursor: pointer; }

    .made-by { color: #1e3a55; font-size: 0.72rem; margin-top: 18px; opacity: 0.6; }
  </style>
</head>
<body>

<div class="card">

  <!-- START -->
  <div class="start" id="S">
    <div class="icon">🧠</div>
    <h1>digital marketing quiz</h1>
    <p>covers SEO, social media, content, ads and general marketing. 10 questions per round picked randomly — no repeats until you've seen them all.</p>
    <div class="pool-note" id="poolNote">40 questions in the pool</div>
    <button class="start-btn" onclick="startQuiz()">let's go →</button>
  </div>

  <!-- QUIZ -->
  <div class="quiz" id="Q">
    <div class="top-bar">
      <span id="qLabel">1 / 10</span>
      <span id="scoreLabel">score: 0</span>
    </div>
    <div class="prog-wrap"><div class="prog-fill" id="prog" style="width:10%"></div></div>
    <div class="q-tag" id="qTag"></div>
    <div class="q-cat" id="qCat"></div>
    <div class="q-text" id="qText"></div>
    <div class="opts" id="opts"></div>
    <div class="feedback" id="fb"></div>
    <button class="next-btn" id="nxt" onclick="next()">next →</button>
  </div>

  <!-- RESULT -->
  <div class="result" id="R">
    <div class="score-ring">
      <div class="big" id="finalN"></div>
      <div class="sm">out of 10</div>
    </div>
    <h2 id="rTitle"></h2>
    <p id="rMsg"></p>
    <div class="rounds-note" id="roundsNote"></div>
    <button class="retry-btn" onclick="startQuiz()">play again 🔄</button>
  </div>

</div>

<p class="made-by">made by anchal pal</p>

<script>
// 40 questions across 4 categories
const ALL = [
  // SEO
  {cat:"SEO", q:"What does SEO stand for?", o:["Search Engine Optimization","Social Engine Output","Search Engine Operation","System Engine Optimization"], a:0},
  {cat:"SEO", q:"Which tag is most important for on-page SEO?", o:["<footer>","<title>","<span>","<div>"], a:1},
  {cat:"SEO", q:"What is a backlink?", o:["A broken link on your site","A link from another website to yours","An internal link","A paid advertisement link"], a:1},
  {cat:"SEO", q:"What does a sitemap help search engines do?", o:["Speed up your website","Understand your site's structure","Show your site in ads","Block spam visitors"], a:1},
  {cat:"SEO", q:"What is 'organic traffic'?", o:["Traffic from paid ads","Free traffic from search results","Traffic from email campaigns","Social media traffic only"], a:1},
  {cat:"SEO", q:"Which of these is a Google ranking factor?", o:["Number of emoji used","Page load speed","Color scheme of the site","Font size"], a:1},
  {cat:"SEO", q:"What does 'keyword density' mean?", o:["How expensive a keyword is","How often a keyword appears in your content","How many keywords you buy","The length of a keyword"], a:1},
  {cat:"SEO", q:"What is a meta description?", o:["The title of a page","A short summary shown in search results","A type of backlink","A paid ad description"], a:1},
  {cat:"SEO", q:"What does 'bounce rate' mean?", o:["How fast a page loads","Percentage of visitors who leave without clicking anything","Number of broken links","How many times a page is shared"], a:1},
  {cat:"SEO", q:"Local SEO is most useful for which type of business?", o:["A global e-commerce brand","A small shop or service in a specific city","A software company with no office","A news website"], a:1},

  // Social Media
  {cat:"Social Media", q:"Which platform is best known for professional networking?", o:["TikTok","Snapchat","LinkedIn","Pinterest"], a:2},
  {cat:"Social Media", q:"What is a 'story' on Instagram or Facebook?", o:["A long blog post","A post that disappears after 24 hours","A paid advertisement","A permanent photo album"], a:1},
  {cat:"Social Media", q:"What does 'engagement rate' measure?", o:["How many followers you have","How people interact with your content","How much you spent on ads","How fast your page loads"], a:1},
  {cat:"Social Media", q:"Which platform is best for short video content?", o:["LinkedIn","Twitter/X","TikTok","Pinterest"], a:2},
  {cat:"Social Media", q:"What is social media 'reach'?", o:["Total number of likes","Number of unique people who saw your content","Total number of shares","Your follower count"], a:1},
  {cat:"Social Media", q:"What does SMM stand for?", o:["Sales and Marketing Management","Social Media Marketing","System Media Management","Search Media Method"], a:1},
  {cat:"Social Media", q:"Which content type generally gets the most engagement on social media?", o:["Plain text posts","Very long articles","Video content","Only hashtags"], a:2},
  {cat:"Social Media", q:"What is a 'hashtag' used for?", o:["To mention a person","To categorize and discover content by topic","To add a link","To hide a post from followers"], a:1},
  {cat:"Social Media", q:"What is the best time to post on social media?", o:["3 AM every day","When your audience is most active online","Only on weekdays","Only on weekends"], a:1},
  {cat:"Social Media", q:"What is an 'influencer' in social media marketing?", o:["A paid news reporter","A person with a large, engaged following who promotes products","A type of Facebook ad","A social media algorithm"], a:1},

  // Content & Email
  {cat:"Content & Email", q:"What does CTA stand for?", o:["Call To Action","Content To Audience","Click To Advertise","Create Target Audience"], a:0},
  {cat:"Content & Email", q:"What is content marketing?", o:["Paying for TV commercials","Creating useful content to attract and keep an audience","Spamming users with emails","Running Google Ads"], a:1},
  {cat:"Content & Email", q:"What is email marketing mainly used for?", o:["Hacking into competitor accounts","Reaching customers directly with messages and offers","Improving SEO rankings","Creating social media posts"], a:1},
  {cat:"Content & Email", q:"What is a 'newsletter' in email marketing?", o:["A printed newspaper","Regular emails sent to subscribers with updates or content","A type of pop-up ad","A social media post"], a:1},
  {cat:"Content & Email", q:"What does 'open rate' mean in email marketing?", o:["How many people unsubscribed","Percentage of people who opened your email","How many emails bounced","Email delivery speed"], a:1},
  {cat:"Content & Email", q:"What is copywriting?", o:["Legally protecting your content","Writing persuasive content to encourage action","Copying content from other sites","Writing long research articles"], a:1},
  {cat:"Content & Email", q:"What is a 'landing page'?", o:["Your website homepage","A page designed to convert visitors into leads or buyers","A page that lists your blog posts","An error page"], a:1},
  {cat:"Content & Email", q:"Why is a clear subject line important in emails?", o:["It improves SEO","It determines if people open your email or not","It affects image quality","It changes the email font"], a:1},
  {cat:"Content & Email", q:"What does A/B testing mean in marketing?", o:["Testing two versions to see which performs better","A type of paid advertisement","Testing your website speed","A social media strategy"], a:0},
  {cat:"Content & Email", q:"What is a 'buyer persona'?", o:["A fake social media account","A fictional profile of your ideal customer","A type of landing page","A Google Analytics report"], a:1},

  // Ads & General
  {cat:"Ads & General", q:"What does PPC stand for?", o:["Pay Per Click","Page Per Customer","Profit Per Campaign","Post Per Channel"], a:0},
  {cat:"Ads & General", q:"What is Google Ads mainly used for?", o:["Building websites","Showing paid advertisements in search results","Managing social media accounts","Sending email campaigns"], a:1},
  {cat:"Ads & General", q:"What is 'conversion rate'?", o:["How many people visit your site","Percentage of visitors who complete a desired action","How fast your page loads","Number of ad impressions"], a:1},
  {cat:"Ads & General", q:"What is remarketing in digital ads?", o:["Redesigning your logo","Showing ads to people who already visited your site","Cold emailing new customers","Posting on social media again"], a:1},
  {cat:"Ads & General", q:"What does ROI stand for?", o:["Rate of Interest","Return On Investment","Range Of Impact","Revenue On Internet"], a:1},
  {cat:"Ads & General", q:"What is an 'impression' in digital advertising?", o:["A click on your ad","One view of your ad, whether clicked or not","A purchase from your ad","A comment on your ad"], a:1},
  {cat:"Ads & General", q:"Which tool helps you track website visitors and behaviour?", o:["Microsoft Word","Google Analytics","Adobe Photoshop","Canva"], a:1},
  {cat:"Ads & General", q:"What is 'target audience' in marketing?", o:["Everyone on the internet","The specific group of people most likely to buy your product","Only people above 60","Your existing employees"], a:1},
  {cat:"Ads & General", q:"What does 'brand awareness' mean?", o:["How much money a brand makes","How well people recognise and remember your brand","The number of products a brand sells","How many employees a brand has"], a:1},
  {cat:"Ads & General", q:"Which of these is a free digital marketing tool?", o:["Television advertisement","Google My Business","Billboard advertisement","Radio advertisement"], a:1},
];

let pool = [];       // questions not yet seen this full cycle
let seen = [];       // already shown this full cycle
let round = [];      // current 10-question round
let roundsDone = 0;
let cur = 0;
let score = 0;
let answered = false;

function shuffle(arr) {
  for (let i = arr.length-1; i>0; i--) {
    const j = Math.floor(Math.random()*(i+1));
    [arr[i],arr[j]] = [arr[j],arr[i]];
  }
  return arr;
}

function startQuiz() {
  // Build round of 10 from pool
  if (pool.length < 10) {
    // Refill pool with unseen questions, excluding current pool
    const used = new Set(pool.map(q=>q.q));
    const fresh = ALL.filter(q => !used.has(q.q) && !seen.map(s=>s.q).includes(q.q));
    if (fresh.length + pool.length < 10) {
      // All questions seen — reset cycle
      seen = [];
      pool = shuffle([...ALL]);
    } else {
      pool = shuffle([...pool, ...fresh]);
    }
  }

  round = pool.splice(0, 10);
  seen = [...seen, ...round];
  cur = 0; score = 0; answered = false; roundsDone++;

  document.getElementById('S').style.display = 'none';
  document.getElementById('R').style.display = 'none';
  document.getElementById('Q').style.display = 'block';

  const remaining = ALL.length - seen.length + round.length;
  document.getElementById('poolNote').textContent = `${Math.max(0, ALL.length - seen.length)} questions remaining in pool`;

  loadQ();
}

function loadQ() {
  answered = false;
  const q = round[cur];
  document.getElementById('qLabel').textContent = (cur+1) + ' / 10';
  document.getElementById('scoreLabel').textContent = 'score: ' + score;
  document.getElementById('prog').style.width = ((cur+1)/10*100) + '%';
  document.getElementById('qTag').textContent = 'question ' + (cur+1);
  document.getElementById('qCat').textContent = '📂 ' + q.cat;
  document.getElementById('qText').textContent = q.q;
  document.getElementById('fb').className = 'feedback';
  document.getElementById('nxt').style.display = 'none';

  const L = ['A','B','C','D'];
  document.getElementById('opts').innerHTML = q.o.map((o,i) =>
    `<button class="opt" onclick="pick(${i})"><span class="ltr">${L[i]}</span>${o}</button>`
  ).join('');
}

function pick(idx) {
  if (answered) return;
  answered = true;
  const q = round[cur];
  const opts = document.querySelectorAll('.opt');
  opts.forEach(o => o.disabled = true);

  const fb = document.getElementById('fb');
  if (idx === q.a) {
    opts[idx].classList.add('correct');
    score++;
    fb.textContent = '✅ nice one! that\'s correct.';
    fb.className = 'feedback ok';
  } else {
    opts[idx].classList.add('wrong');
    opts[q.a].classList.add('correct');
    fb.textContent = '❌ not quite — correct answer: ' + q.o[q.a];
    fb.className = 'feedback bad';
  }

  document.getElementById('scoreLabel').textContent = 'score: ' + score;
  const nxt = document.getElementById('nxt');
  nxt.style.display = 'block';
  nxt.textContent = cur === 9 ? 'see results 🎉' : 'next →';
}

function next() {
  cur++;
  if (cur >= 10) showResult();
  else loadQ();
}

function showResult() {
  document.getElementById('Q').style.display = 'none';
  document.getElementById('R').style.display = 'block';
  document.getElementById('finalN').textContent = score;

  let title, msg;
  if (score === 10)     { title = "perfect! 🏆";    msg = "you got everything right — that's seriously impressive. you clearly know your digital marketing!"; }
  else if (score >= 8)  { title = "great job! 🎉";  msg = "you've got strong knowledge here. just a couple of things to brush up on and you'll be perfect."; }
  else if (score >= 6)  { title = "good effort! 👍"; msg = "solid foundation! keep revising the topics you missed and you'll get there easily."; }
  else if (score >= 4)  { title = "keep going 💪";  msg = "you're on the right track. go through the areas you missed and try again — improvement is guaranteed!"; }
  else                  { title = "don't give up 🌱"; msg = "everyone starts somewhere. review SEO, social media and content marketing basics then come back — you've got this!"; }

  document.getElementById('rTitle').textContent = title;
  document.getElementById('rMsg').textContent = msg;

  const left = ALL.length - seen.length;
  document.getElementById('roundsNote').textContent =
    left > 0
      ? `${left} fresh questions still waiting for you in the next round!`
      : `you've now seen all 40 questions! next round will start a fresh cycle.`;
}
</script>
</body>
</html>
