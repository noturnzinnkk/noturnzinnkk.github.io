# noturnzinnkk.github.io
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090b12">
<title>Constantes — π & e</title>
<style>
:root{color-scheme:dark;--bg:#090b12;--panel:#121725;--panel2:#0d1320;--line:#263149;--text:#f3f5fb;--muted:#9ba8bd;--gold:#e7bd68;--blue:#82b7ff;--green:#8ed6ad}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 15% 0%,#1b2940 0,transparent 42%),var(--bg);color:var(--text);font:16px/1.55 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{max-width:1100px;margin:auto;padding:48px 22px 24px;text-align:center}
.kicker{color:var(--gold);font-size:.78rem;letter-spacing:.22em;text-transform:uppercase;font-weight:700}
h1{font-size:clamp(2.2rem,7vw,4.4rem);line-height:1.05;margin:12px 0;background:linear-gradient(100deg,#fff 20%,#e7bd68 75%);-webkit-background-clip:text;background-clip:text;color:transparent}
header p{color:var(--muted);max-width:620px;margin:14px auto 0}
main{max-width:1100px;margin:auto;padding:18px 22px 60px}
.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
.card{background:linear-gradient(145deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:0 18px 55px #0004;min-width:0}
.symbol{font-size:2.5rem;font-weight:750;line-height:1;color:var(--gold)}
.card:nth-child(2) .symbol{color:var(--blue)}
h2{margin:12px 0 4px;font-size:1.35rem}.sub{color:var(--muted);font-size:.92rem;margin:0 0 22px}
label{display:block;font-size:.9rem;font-weight:650;margin:0 0 8px}
input{width:100%;padding:13px 14px;background:#080d17;border:1px solid #35415a;border-radius:11px;color:var(--text);font:inherit;outline:none}
input:focus{border-color:var(--gold);box-shadow:0 0 0 3px #e7bd6820}
button{border:0;border-radius:11px;padding:12px 17px;background:var(--gold);color:#17130b;font-weight:800;font-size:.95rem;cursor:pointer;margin-top:12px}
.card:nth-child(2) button{background:var(--blue)}
button:disabled{opacity:.55;cursor:wait}
.hint{color:var(--muted);font-size:.8rem;margin:10px 0 0}
.status{min-height:24px;margin-top:16px;color:var(--green);font-size:.88rem}
.result{display:none;margin-top:14px}
.result-top{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:8px}
.result-top strong{font-size:.85rem;color:var(--muted)}
.copy{margin:0;padding:8px 12px;background:#253149;color:var(--text);font-size:.8rem}
.output{background:#080d17;border:1px solid var(--line);border-radius:12px;padding:14px;max-height:240px;overflow:auto;overflow-wrap:anywhere;white-space:pre-wrap;font: .9rem/1.7 ui-monospace,SFMono-Regular,Consolas,monospace;color:#e9edf6}
.note{margin:22px 0 0;padding:16px 18px;border:1px solid var(--line);border-radius:14px;color:var(--muted);font-size:.88rem}
footer{text-align:center;color:#758198;padding:0 20px 32px;font-size:.82rem}
@media(max-width:760px){.cards{grid-template-columns:1fr}.card{padding:20px}header{padding-top:36px}}
</style>
</head>
<body>
<header>
  <div class="kicker">Laboratório de matemática</div>
  <h1>Constantes</h1>
  <p>Explore os algarismos de π (pi) e e (número de Euler). Escolha quantas casas decimais deseja calcular.</p>
</header>
<main>
  <section class="cards">
    <article class="card">
      <div class="symbol">π</div>
      <h2>Número Pi</h2>
      <p class="sub">A razão entre o perímetro e o diâmetro de um círculo.</p>
      <label for="pi-count">Casas decimais desejadas</label>
      <input id="pi-count" type="number" min="1" max="20000" value="100" inputmode="numeric">
      <button id="pi-go">Calcular π</button>
      <p class="hint">Máximo nesta versão: 20.000 casas decimais.</p>
      <div class="status" id="pi-status" aria-live="polite"></div>
      <div class="result" id="pi-result">
        <div class="result-top"><strong id="pi-meta"></strong><button class="copy" id="pi-copy">Copiar resultado</button></div>
        <div class="output" id="pi-output"></div>
      </div>
    </article>
    <article class="card">
      <div class="symbol">e</div>
      <h2>Número de Euler</h2>
      <p class="sub">A base dos logaritmos naturais, presente em muitos fenômenos de crescimento.</p>
      <label for="e-count">Casas decimais desejadas</label>
      <input id="e-count" type="number" min="1" max="20000" value="100" inputmode="numeric">
      <button id="e-go">Calcular e</button>
      <p class="hint">Máximo nesta versão: 20.000 casas decimais.</p>
      <div class="status" id="e-status" aria-live="polite"></div>
      <div class="result" id="e-result">
        <div class="result-top"><strong id="e-meta"></strong><button class="copy" id="e-copy">Copiar resultado</button></div>
        <div class="output" id="e-output"></div>
      </div>
    </article>
  </section>
  <div class="note"><strong>Como funciona?</strong> Os cálculos são feitos no próprio navegador, usando inteiros de precisão arbitrária (BigInt). π é calculado pelo algoritmo de Gauss–Legendre e e pela série infinita de seu desenvolvimento. A quantidade máxima ajuda a evitar que aparelhos mais simples fiquem lentos.</div>
</main>
<footer>Constantes · Um pequeno laboratório para grandes números</footer>
<script>
const MAX_DIGITS = 20000;
function isqrt(n) {
  if (n < 0n) throw new Error("Raiz de número negativo.");
  if (n < 2n) return n;
  let x = 1n << (BigInt(n.toString(2).length) + 1n >> 1n);
  while (true) {
    const y = (x + n / x) >> 1n;
    if (y >= x) return x;
    x = y;
  }
}
function formatScaled(value, digits) {
  const s = value.toString().padStart(digits + 1, "0");
  return s.slice(0, s.length - digits) + "." + s.slice(s.length - digits);
}
function calculatePi(digits) {
  const guard = 12;
  const scale = 10n ** BigInt(digits + guard);
  let a = scale;
  let b = isqrt((scale * scale) / 2n);
  let t = scale / 4n;
  let p = 1n;
  const iterations = Math.ceil(Math.log2(digits + guard)) + 2;
  for (let i = 0; i < iterations; i++) {
    const nextA = (a + b) / 2n;
    const nextB = isqrt(a * b);
    const delta = a - nextA;
    t -= (p * delta * delta) / scale;
    a = nextA;
    b = nextB;
    p *= 2n;
  }
  const piScaled = ((a + b) * (a + b)) / (4n * t);
  return formatScaled(piScaled / (10n ** BigInt(guard)), digits);
}
function calculateE(digits) {
  const guard = 12;
  const scale = 10n ** BigInt(digits + guard);
  let sum = scale;
  let term = scale;
  for (let n = 1n; term > 0n; n++) {
    term /= n;
    if (term === 0n) break;
    sum += term;
  }
  return formatScaled(sum / (10n ** BigInt(guard)), digits);
}
function setup(prefix, calculate, symbol) {
  const input = document.getElementById(prefix + "-count");
  const button = document.getElementById(prefix + "-go");
  const status = document.getElementById(prefix + "-status");
  const result = document.getElementById(prefix + "-result");
  const output = document.getElementById(prefix + "-output");
  const meta = document.getElementById(prefix + "-meta");
  const copy = document.getElementById(prefix + "-copy");
  button.addEventListener("click", () => {
    const digits = Number(input.value);
    if (!Number.isInteger(digits) || digits < 1 || digits > MAX_DIGITS) {
      status.textContent = `Digite um número inteiro entre 1 e ${MAX_DIGITS}.`;
      result.style.display = "none";
      return;
    }
    button.disabled = true;
    result.style.display = "none";
    status.textContent = "Calculando… isso pode levar alguns segundos.";
    setTimeout(() => {
      try {
        const start = performance.now();
        const value = calculate(digits);
        const elapsed = ((performance.now() - start) / 1000).toFixed(2);
        output.textContent = value;
        meta.textContent = `${digits.toLocaleString("pt-BR")} casas decimais · ${elapsed}s`;
        result.style.display = "block";
        status.textContent = `Cálculo de ${symbol} concluído!`;
      } catch (err) {
        status.textContent = "Não foi possível concluir o cálculo neste aparelho. Tente uma quantidade menor.";
        console.error(err);
      } finally {
        button.disabled = false;
      }
    }, 30);
  });
  copy.addEventListener("click", async () => {
    try {
      await navigator.clipboard.writeText(output.textContent);
      copy.textContent = "Copiado!";
      setTimeout(() => copy.textContent = "Copiar resultado", 1400);
    } catch {
      copy.textContent = "Selecione e copie";
    }
  });
}
setup("pi", calculatePi, "π");
setup("e", calculateE, "e");
</script>
</body>
</html>
