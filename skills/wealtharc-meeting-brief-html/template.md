# WealthArc meeting brief template

The HTML document for the meeting brief file. Fill it as `SKILL.md` in this
folder describes and save it as an `.html` file. Copy only the content of the
code block below: not this heading, not this text and not the fences.

```html
<!DOCTYPE html>
<!--
  WealthArc client meeting brief. Fill every {{PLACEHOLDER}}, repeat the rows
  marked "repeat", delete blocks marked "optional" when they have no data, and
  remove all HTML comments. HTML-escape every value (& < > "). Do not add
  scripts, external fonts, images or links: the file must open offline.
-->
<html lang="{{LANG}}">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{PORTFOLIO_NAME}} · {{TITLE}}</title>
<style>
  :root {
    --brand: #0075C8;
    --brand-dark: #3164B0;
    --brand-light: #0097C8;
    --ink: #1B2330;
    --muted: #5E6B7D;
    --line: #E3E8EF;
    --panel: #F5F8FC;
    --up: #1E7F4F;
    --down: #B3261E;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    background: #FFFFFF;
    color: var(--ink);
    font: 14px/1.5 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
  }
  .page { max-width: 960px; margin: 0 auto; padding: 40px 48px 32px; }
  header {
    display: flex; align-items: center; justify-content: space-between; gap: 24px;
    padding-bottom: 20px; border-bottom: 3px solid transparent;
    border-image: linear-gradient(90deg, var(--brand-dark), var(--brand-light)) 1;
  }
  .logo { height: 40px; width: auto; flex: none; }
  .doc-type { text-align: right; color: var(--muted); font-size: 12px; letter-spacing: .08em; text-transform: uppercase; }
  .doc-type strong { display: block; color: var(--brand); font-size: 13px; }
  h1 { margin: 28px 0 4px; font-size: 26px; font-weight: 650; letter-spacing: -.01em; }
  .subtitle { margin: 0 0 20px; color: var(--muted); }
  .meta { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 32px; padding: 0; list-style: none; }
  .meta li { padding: 6px 12px; border: 1px solid var(--line); border-radius: 999px; background: var(--panel); font-size: 12px; }
  .meta b { color: var(--muted); font-weight: 500; margin-right: 4px; }
  section { margin: 0 0 32px; break-inside: avoid; }
  h2 {
    display: flex; align-items: center; gap: 10px;
    margin: 0 0 14px; font-size: 13px; font-weight: 650; letter-spacing: .08em; text-transform: uppercase; color: var(--brand);
  }
  h2::after { content: ""; flex: 1; height: 1px; background: var(--line); }
  .cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; }
  .card { padding: 16px; border: 1px solid var(--line); border-radius: 10px; background: var(--panel); }
  .card .label { color: var(--muted); font-size: 12px; }
  .card .value { margin-top: 4px; font-size: 19px; white-space: nowrap; font-weight: 650; font-variant-numeric: tabular-nums; }
  .card .delta { margin-top: 2px; font-size: 12px; font-variant-numeric: tabular-nums; }
  .card .field { margin-top: 8px; color: var(--muted); font: 11px/1.3 ui-monospace, SFMono-Regular, Menlo, monospace; }
  .up { color: var(--up); }
  .down { color: var(--down); }
  table { width: 100%; border-collapse: collapse; font-variant-numeric: tabular-nums; }
  th, td { padding: 9px 10px; text-align: left; border-bottom: 1px solid var(--line); vertical-align: top; }
  th { color: var(--muted); font-size: 11px; font-weight: 600; letter-spacing: .06em; text-transform: uppercase; background: var(--panel); }
  td.num, th.num { text-align: right; white-space: nowrap; }
  tbody tr:last-child td { border-bottom: 0; }
  .share { display: flex; align-items: center; justify-content: flex-end; gap: 8px; }
  .bar { width: 72px; height: 6px; border-radius: 3px; background: var(--line); overflow: hidden; }
  .bar span { display: block; height: 100%; background: linear-gradient(90deg, var(--brand-dark), var(--brand-light)); }
  .table-note { margin: 8px 0 0; color: var(--muted); font-size: 12px; }
  .chips { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 16px; padding: 0; list-style: none; }
  .chips li { padding: 4px 10px; border-radius: 6px; background: var(--panel); border: 1px solid var(--line); font-size: 12px; }
  .chips b { font-variant-numeric: tabular-nums; }
  ol.points { margin: 0; padding-left: 20px; }
  ol.points li { margin: 0 0 8px; padding-left: 4px; }
  .reading { margin: 0 0 10px; color: var(--muted); font-size: 12px; font-style: italic; }
  .callout { padding: 14px 16px; border-left: 4px solid #E0A100; border-radius: 6px; background: #FFF8E6; }
  .callout ul { margin: 0; padding-left: 18px; }
  .callout li { margin: 0 0 4px; }
  footer { margin-top: 40px; padding-top: 16px; border-top: 1px solid var(--line); color: var(--muted); font-size: 11px; }
  footer p { margin: 0 0 4px; }
  @media print {
    @page { size: A4; margin: 14mm; }
    .page { max-width: none; padding: 0; }
    th, .card, .meta li, .chips li, .callout { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  }
  @media (max-width: 640px) {
    .page { padding: 24px 16px; }
    header { flex-direction: column; align-items: flex-start; }
    .doc-type { text-align: left; }
    .bar { display: none; }
  }
</style>
</head>
<body>
<main class="page">

<header>
  <svg class="logo" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 48" role="img" aria-label="WealthArc">
    <path d="M75.5699 29.279L71.2328 23.5688L66.8531 29.2918L64.1665 14.4H62.4009L65.4288 31.2621L65.8552 33.599L71.2328 26.4602L76.572 33.5905L80.0647 14.4H78.2736L75.5699 29.279Z" fill="#0075C8"/>
    <path fill-rule="evenodd" clip-rule="evenodd" d="M182.054 26.1069C182.821 25.1845 183.239 24.0224 183.236 22.8232C183.236 20.0981 181.189 17.8806 178.677 17.8806H173.589V33.5997H175.316V27.7402H177.734L181.214 33.5997H183.231L179.645 27.5739C180.59 27.3699 181.439 26.853 182.054 26.1069ZM175.321 25.996V19.6461H178.672C180.212 19.6461 181.466 21.0875 181.466 22.8232C181.466 24.5589 180.216 25.9576 178.677 25.9747L175.321 25.996Z" fill="#0075C8"/>
    <path d="M196.105 31.3472C196.766 31.0386 197.355 30.5943 197.833 30.0431L198.353 29.4759L199.509 30.7808L199.134 31.2585C198.489 31.9897 197.698 32.5763 196.81 32.9798C195.923 33.3834 194.961 33.5946 193.986 33.5997C190.012 33.5997 186.779 30.0729 186.779 25.7401C186.779 21.4074 190.012 17.8806 193.986 17.8806C194.952 17.8821 195.907 18.0868 196.789 18.4813C197.67 18.8759 198.459 19.4514 199.104 20.1706L199.53 20.6397L198.357 21.8807L197.833 21.3775C197.351 20.8357 196.759 20.4016 196.098 20.1033C195.437 19.805 194.72 19.6492 193.995 19.6461C190.976 19.6461 188.519 22.3797 188.519 25.7401C188.519 29.1006 190.976 31.8342 193.995 31.8342C194.724 31.8217 195.443 31.6558 196.105 31.3472Z" fill="#0075C8"/>
    <path d="M83.6584 33.5979H93.1598V31.8153H85.3898V26.4633H92.6182V24.7021H85.3898V19.6528H93.1598V17.8873H83.6584V33.5979Z" fill="#0075C8"/>
    <path d="M113.664 17.8873H115.395V31.8324H123.182V33.5979H113.664V17.8873Z" fill="#0075C8"/>
    <path d="M123.185 19.6528H128.144V33.5979H129.876V19.6528H134.853V17.8873H123.185V19.6528Z" fill="#0075C8"/>
    <path d="M140.182 24.6978H148.387L148.383 17.8873H150.118V33.5979H148.387V26.4633H140.182V33.5979H138.446V17.8873H140.182V24.6978Z" fill="#0075C8"/>
    <path fill-rule="evenodd" clip-rule="evenodd" d="M100.497 29.3316H106.339L108.13 33.5961H110.062L103.418 17.894L96.7522 33.5918H98.6798L100.497 29.3316ZM103.422 22.4401L105.588 27.5575H101.243L103.422 22.4401Z" fill="#0075C8"/>
    <path fill-rule="evenodd" clip-rule="evenodd" d="M158.072 27.7406L158.03 27.86L155.629 33.6001H153.731L161.885 14.4096L170.013 33.6001H168.094L165.689 27.86L165.642 27.7406H158.072ZM164.878 25.9666L161.868 18.8533L158.84 25.9666H164.878Z" fill="#0075C8"/>
    <path d="M30.0017 24.5062C30.4112 21.9777 31.6142 19.6449 33.4368 17.8451C35.677 15.6432 38.6904 14.4063 41.8315 14.3993C41.9747 14.3988 42.1166 14.4266 42.2491 14.4811C42.3815 14.5356 42.5019 14.6157 42.6034 14.7168C42.7048 14.8179 42.7853 14.938 42.8402 15.0703C42.8951 15.2026 42.9234 15.3444 42.9234 15.4876V15.5089C42.9234 15.7985 42.8084 16.0762 42.6036 16.281C42.3988 16.4857 42.1211 16.6008 41.8315 16.6008C39.5891 16.6021 37.4151 17.3732 35.6729 18.785C33.9307 20.1968 32.7259 22.1639 32.2599 24.3573C32.2599 24.4601 29.711 38.3603 29.711 38.3603L23.0428 29.4551L16.3072 38.3709L11.9999 14.3993H14.2014L17.5586 32.9966L23.0428 25.8498L28.4596 32.9895V33.0143L30.0017 24.5062Z" fill="#0075C8"/>
    <path fill-rule="evenodd" clip-rule="evenodd" d="M23.9397 0H24C30.3635 0.00750739 36.4641 2.53897 40.9635 7.03898C45.4628 11.539 47.9934 17.64 48 24.0035C47.9924 30.3661 45.4614 36.4659 40.962 40.9646C36.4627 45.4632 30.3625 47.9934 24 48H23.9397C17.5873 47.9766 11.5026 45.4386 7.01638 40.941C2.53015 36.4435 0.00745456 30.3525 0 24C0.00745456 17.6475 2.53015 11.5565 7.01638 7.05895C11.5026 2.56143 17.5873 0.0234261 23.9397 0ZM11.2749 43.0445C15.0415 45.5612 19.4699 46.9046 24 46.9046C30.0726 46.898 35.8947 44.4827 40.1887 40.1887C44.4827 35.8947 46.898 30.0727 46.9045 24C46.9045 19.4699 45.5612 15.0415 43.0444 11.2749C40.5276 7.50826 36.9504 4.57252 32.7652 2.83893C28.5799 1.10533 23.9746 0.651748 19.5315 1.53553C15.0885 2.4193 11.0073 4.60075 7.80401 7.80402C4.60075 11.0073 2.4193 15.0885 1.53552 19.5315C0.651747 23.9746 1.10533 28.5799 2.83893 32.7652C4.57252 36.9505 7.50825 40.5277 11.2749 43.0445Z" fill="#0075C8"/>
  </svg>
  <div class="doc-type"><strong>{{TITLE}}</strong>{{GENERATED_ON_LABEL}} {{GENERATED_ON}}</div>
</header>

<h1>{{PORTFOLIO_NAME}}</h1>
<p class="subtitle">{{SUBTITLE}}</p>
<!-- SUBTITLE: one sentence, for example the meeting date or purpose. -->

<ul class="meta">
  <li><b>{{LABEL_PORTFOLIO_ID}}</b>{{PORTFOLIO_ID}}</li>
  <li><b>{{LABEL_CURRENCY}}</b>{{CURRENCY}}</li>
  <li><b>{{LABEL_AS_OF}}</b>{{AS_OF_DATE}}</li>
  <li><b>{{LABEL_PERIOD}}</b>{{PERIOD_START}} – {{PERIOD_END}}</li>
</ul>

<section>
  <h2>{{HEADING_KEY_FIGURES}}</h2>
  <div class="cards">
    <!-- repeat: one card per metric field. DELTA_CLASS is "up", "down" or empty.
         DELTA is the change since the period start, marked with * as a calculation. -->
    <div class="card">
      <div class="label">{{METRIC_LABEL}}</div>
      <div class="value">{{METRIC_VALUE}}</div>
      <div class="delta {{DELTA_CLASS}}">{{DELTA}}</div>
      <div class="field">{{METRIC_FIELD_NAME}}</div>
    </div>
  </div>
</section>

<section>
  <h2>{{HEADING_HOLDINGS}}</h2>
  <table>
    <thead>
      <tr>
        <th>{{COL_ASSET}}</th>
        <th class="num">{{COL_QUANTITY}}</th>
        <th class="num">{{COL_VALUE}}</th>
        <th>{{COL_CURRENCY}}</th>
        <th class="num">{{COL_SHARE}}</th>
      </tr>
    </thead>
    <tbody>
      <!-- repeat: the 10 largest positions by value. SHARE_PCT is a number 0-100 for the bar width. -->
      <tr>
        <td>{{ASSET_NAME}}</td>
        <td class="num">{{QUANTITY}}</td>
        <td class="num">{{VALUE}}</td>
        <td>{{POSITION_CURRENCY}}</td>
        <td class="num"><div class="share">{{SHARE}}<div class="bar"><span style="width: {{SHARE_PCT}}%"></span></div></div></td>
      </tr>
    </tbody>
  </table>
  <p class="table-note">{{HOLDINGS_NOTE}}</p>
  <!-- HOLDINGS_NOTE: total number of positions, sort order, and that shares are calculations (*). -->
</section>

<section>
  <h2>{{HEADING_ACTIVITY}}</h2>
  <ul class="chips">
    <!-- repeat: one chip per transaction type with its count. -->
    <li>{{TRANSACTION_TYPE}} <b>{{TYPE_COUNT}}</b></li>
  </ul>
  <!-- optional: delete the table when the period has no transactions and say so in a table-note. -->
  <table>
    <thead>
      <tr>
        <th>{{COL_DATE}}</th>
        <th>{{COL_TYPE}}</th>
        <th>{{COL_DESCRIPTION}}</th>
        <th class="num">{{COL_AMOUNT}}</th>
      </tr>
    </thead>
    <tbody>
      <!-- repeat: the largest flows by amount, up to 10. -->
      <tr>
        <td>{{TRANSACTION_DATE}}</td>
        <td>{{TRANSACTION_TYPE}}</td>
        <td>{{TRANSACTION_DESCRIPTION}}</td>
        <td class="num">{{AMOUNT}}</td>
      </tr>
    </tbody>
  </table>
</section>

<section>
  <h2>{{HEADING_TALKING_POINTS}}</h2>
  <p class="reading">{{READING_NOTE}}</p>
  <!-- READING_NOTE: one sentence saying these points are a reading of the data, not advice. -->
  <ol class="points">
    <!-- repeat: up to five talking points. -->
    <li>{{TALKING_POINT}}</li>
  </ol>
</section>

<!-- optional: delete this section only when there are no open points. -->
<section>
  <h2>{{HEADING_OPEN_POINTS}}</h2>
  <div class="callout">
    <ul>
      <!-- repeat: one item per unconfirmed definition, truncated list, missing field or failed call. -->
      <li>{{OPEN_POINT}}</li>
    </ul>
  </div>
</section>

<footer>
  <p>{{FOOTER_SOURCE}}</p>
  <p>{{FOOTER_CALCULATIONS}}</p>
  <p>{{FOOTER_DISCLAIMER}}</p>
  <!-- FOOTER_SOURCE: "Source: WealthArc (tools used), data as of AS_OF_DATE, read with the permissions of the signed-in user."
       FOOTER_CALCULATIONS: "Figures marked * are calculated by Claude from WealthArc data."
       FOOTER_DISCLAIMER: "Prepared with Claude for internal meeting preparation. Not investment advice." -->
</footer>

</main>
</body>
</html>
```
