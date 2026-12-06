<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>References &amp; Bibliography</title>
  <style>
    :root {
      color-scheme: light;
      --bg: #f4f6f8;
      --surface: #ffffff;
      --border: #dce2e8;
      --text: #111827;
      --muted: #4b5563;
      --link: #0969da;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      line-height: 1.6;
    }

    /* Standard phone (~375px): clean full-width layout with 16px side breathing room */
    .page-shell {
      width: 100%;
      max-width: 375px;
      margin: 0 auto;
      padding: 1.5rem 1rem 2.5rem;
      background: var(--surface);
      min-height: 100vh;
    }

    /* Larger phones (400px+): visible outer edges framing the standard-phone reading column */
    @media (min-width: 400px) {
      body {
        padding: 1rem 0.875rem;
      }
      .page-shell {
        max-width: 380px;
        min-height: auto;
        border: 1px solid var(--border);
        border-radius: 12px;
        padding: 1.75rem 1.25rem 2.25rem;
        box-shadow: 0 2px 10px rgba(17, 24, 39, 0.04);
      }
    }

    /* Tablets & laptops: comfortable editorial reading column with clear outer edges */
    @media (min-width: 768px) {
      body {
        padding: 2.5rem 1.5rem;
      }
      .page-shell {
        max-width: 720px;
        padding: 2.5rem 2.75rem;
      }
    }

    h1 {
      font-size: 1.5rem;
      font-weight: 700;
      margin: 0 0 1.25rem;
      padding-bottom: 0.45rem;
      border-bottom: 1px solid var(--border);
    }

    h1.section-two {
      margin-top: 2.25rem;
    }

    /* True APA hanging indent that scales smoothly on every screen width */
    .reference-item {
      margin: 0 0 1.15rem;
      padding-left: 1.5rem;
      text-indent: -1.5rem;
      font-size: 0.9375rem;
      font-weight: 400;
      overflow-wrap: break-word;
      word-break: normal;
    }

    .reference-item a,
    .bibliography-list a {
      color: var(--link);
      text-decoration: none;
    }

    .reference-item a:hover,
    .bibliography-list a:hover {
      text-decoration: underline;
    }

    .bibliography-list {
      margin: 0;
      padding-left: 1.25rem;
      font-size: 0.9375rem;
    }

    .bibliography-list li {
      margin-bottom: 0.85rem;
      overflow-wrap: anywhere;
    }

    .bibliography-list .link-title {
      display: block;
      font-weight: 600;
      color: var(--text);
    }
  </style>
</head>
<body>
  <main class="page-shell">
    <h1><sup>1</sup> References</h1>

    <p class="reference-item">
      ASTM International. (2024).
      <em>Standard test method for kinematic viscosity of transparent and opaque liquids (and calculation of dynamic viscosity)</em>
      (ASTM Standard No. D445-24).
      <a href="https://www.astm.org/d0445-24.html">https://www.astm.org/d0445-24.html</a>
    </p>

    <p class="reference-item">
      Miandad, R., Barakat, M. A., Aburiazaiza, A. S., Rehan, M., &amp; Nizami, A. S. (2016).
      Catalytic pyrolysis of plastic waste: A review.
      <em>Process Safety and Environmental Protection</em>, <em>102</em>, 822–838.
      <a href="https://doi.org/10.1016/j.psep.2016.06.022">https://doi.org/10.1016/j.psep.2016.06.022</a>
    </p>

    <p class="reference-item">
      Pumpuang, A., Klinkaew, N., Wathakit, K., Sukhom, A., &amp; Sukjit, E. (2024).
      The influence of plastic pyrolysis oil on fuel lubricity and diesel engine performance.
      <em>RSC Advances</em>, <em>14</em>(14), 10070–10087.
      <a href="https://doi.org/10.1039/d3ra08150h">https://doi.org/10.1039/d3ra08150h</a>
    </p>

    <p class="reference-item">
      Quispe, I., Navia, R., &amp; Kahhat, R. (2017).
      Energy potential from rice husk through direct combustion and fast pyrolysis: A review.
      <em>Waste Management</em>, <em>59</em>, 200–210.
      <a href="https://doi.org/10.1016/j.wasman.2016.10.001">https://doi.org/10.1016/j.wasman.2016.10.001</a>
    </p>

    <p class="reference-item">
      United Nations. (2015).
      <em>Transforming our world: The 2030 Agenda for Sustainable Development</em> (A/RES/70/1).
      United Nations General Assembly.
      <a href="https://sdgs.un.org/2030agenda">https://sdgs.un.org/2030agenda</a>
    </p>

    <p class="reference-item">
      Wijianto, &amp; Hayatullah, W. (2024).
      Utilization of PP plastic waste for fuel oil production through pyrolysis process with rice husk briquette burning gasification.
      <em>Engineering Proceedings</em>, <em>63</em>(1), Article 22.
      <a href="https://doi.org/10.3390/engproc2024063022">https://doi.org/10.3390/engproc2024063022</a>
    </p>

    <h1 class="section-two"><sub>2</sub> Bibliography</h1>

    <ul class="bibliography-list">
      <li>
        <span class="link-title">United Nations — Affordable and Clean Energy (SDG 7)</span>
        <a href="https://www.un.org/sustainabledevelopment/energy/">https://www.un.org/sustainabledevelopment/energy/</a>
      </li>
      <li>
        <span class="link-title">Wikipedia — Sustainable Development Goal 9</span>
        <a href="https://en.wikipedia.org/wiki/Sustainable_Development_Goal_9">https://en.wikipedia.org/wiki/Sustainable_Development_Goal_9</a>
      </li>
      <li>
        <span class="link-title">United Nations — Responsible Consumption and Production (SDG 12)</span>
        <a href="https://www.un.org/sustainabledevelopment/sustainable-consumption-production/">https://www.un.org/sustainabledevelopment/sustainable-consumption-production/</a>
      </li>
      <li>
        <span class="link-title">Wikipedia — Sustainable Development Goal 13</span>
        <a href="https://en.wikipedia.org/wiki/Sustainable_Development_Goal_13">https://en.wikipedia.org/wiki/Sustainable_Development_Goal_13</a>
      </li>
    </ul>
  </main>
</body>
</html>
