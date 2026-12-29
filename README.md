<!doctype html>
<html lang="el">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title></title>
<style>
  * { box-sizing: border-box; }
  html, body { margin: 0; min-height: 100%; background: #000; }
  body {
    min-height: 100vh;
    color: #777;
    font-family: Georgia, "Times New Roman", serif;
    display: grid;
    place-items: center;
  }
  main {
    width: min(760px, calc(100% - 48px));
    padding: 48px 0 80px;
  }
  .quote {
    margin: 0;
    color: #777;
    font-size: clamp(17px, 2.4vw, 22px);
    line-height: 2;
    font-weight: normal;
    letter-spacing: .015em;
    text-align: left;
  }
  .key {
    position: fixed;
    right: 22px;
    bottom: 18px;
    padding: 10px;
    border: 0;
    background: transparent;
    color: #111;
    font: 11px monospace;
    letter-spacing: .12em;
    cursor: pointer;
  }
  .key:hover, .key:focus-visible { color: #333; outline: none; }
  .secret {
    display: none;
    position: fixed;
    inset: 0;
    background: #000;
    place-items: center;
  }
  .secret.show { display: grid; }
  .secret p {
    color: #888;
    font: 18px monospace;
    letter-spacing: .2em;
  }
  .close {
    display: block;
    margin: 28px auto 0;
    padding: 8px;
    color: #222;
    background: none;
    border: 0;
    font: 10px monospace;
    cursor: pointer;
  }
</style>
</head>
<body>
<main>
  <blockquote class="quote">1. «Λατινικά» — η γλώσσα νεκρών αυτοκρατοριών. «33» — ένας αριθμός που επανέρχεται για κάποιον λόγο. «1713» — μια ημερομηνία χωρίς ιστορία. «2jd» — μια κατάληξη που δεν έχει ακόμη αποκρυπτογραφηθεί.</blockquote>
</main>

<button class="key" id="key" type="button">κλειδί</button>
<div class="secret" id="secret" role="dialog" aria-modal="true">
  <div>
    <p>7jiwef831ss</p>
    <button class="close" id="close" type="button">CLOSE</button>
  </div>
</div>
<script>
const secret = document.getElementById('secret');
document.getElementById('key').addEventListener('click', () => secret.classList.add('show'));
document.getElementById('close').addEventListener('click', () => secret.classList.remove('show'));
secret.addEventListener('click', e => { if (e.target === secret) secret.classList.remove('show'); });
document.addEventListener('keydown', e => { if (e.key === 'Escape') secret.classList.remove('show'); });
</script>
</body>
</html>
