[![Ramiro Graca · Data analytics and workflow automation](./assets/console.svg)](https://ramirograca.pages.dev/en/)

<p align="center">
<a href="https://ramirograca.pages.dev/en/"><img src="./assets/portfolio.svg" width="103" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/ramirograca/"><img src="./assets/linkedin.svg" width="96" alt="LinkedIn"></a>
<a href="https://ramirograca.pages.dev/en/contacto/"><img src="./assets/contact.svg" width="89" alt="Contact"></a>
</p>

## About me

I’m a second-year **Computer Science** student at the **University of Buenos Aires** and an electronics technician working in Plant Engineering at **Mercado Libre**. I use SAP to coordinate work orders across teams. 


My first reporting project started with a list of **200+ industrial sensors** at **Laboratorios Roemmers**. I digitized the inventory and automated the reports with Python and Excel. These days, I’m interested in what happens between collecting data and deciding what to do with it.

Outside work, I build tools for my own training and explore the math behind signals.

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ramirograca.pages.dev/en/proyectos/conatus/"><img width="100%" src="./assets/conatus.svg" alt="Conatus mobile screens for workout planning, logging sets and tracking progress"></a>
<h3>Conatus</h3>
<p><strong>Offline workout tracker</strong></p>
<p>I wanted to close my phone after set three and come back to set four. Conatus saves each set locally. In an upgrade test, all <strong>112 sample records</strong> survived and I resumed an unfinished workout.</p>
<p><code>React</code> <code>TypeScript</code> <code>IndexedDB</code></p>
<a href="https://ramirograca.pages.dev/en/proyectos/conatus/">Watch the demo ↗</a>
</td>
<td width="50%" valign="top">
<a href="https://ramirograca.pages.dev/en/proyectos/chinook-dashboard/"><img width="100%" src="./assets/chinook.svg" alt="Chinook dashboard showing sales, music and customer views"></a>
<h3>Chinook Analytics</h3>
<p><strong>Sales and revenue analysis</strong></p>
<p>Why did US sales outpace Canadian sales in this sample store? My SQL analysis found a gap of just <strong>$0.32 per order</strong>. Order volume explained most of the difference, with 91 orders versus 56.</p>
<p><code>SQLite</code> <code>Node.js</code> <code>Chart.js</code></p>
<a href="https://ramirograca.pages.dev/en/proyectos/chinook-dashboard/">Dashboard ↗</a> · <a href="https://github.com/rvgraca/chinook-analytics-dashboard/blob/main/routes/analytics.js">SQL queries</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ramirograca.pages.dev/en/proyectos/asternor/"><img width="100%" src="./assets/asternor.svg" alt="Asternor website concept for a distributor reviewing margins after a supplier price change"></a>
<h3>Asternor</h3>
<p><strong>Pricing workflow · Product concept</strong></p>
<p>What if a supplier sells by the box but a distributor quotes by the unit? I designed a review flow that flags mismatched units before a sales team acts on a misleading margin.</p>
<p><code>Process mapping</code> <code>UI design</code></p>
<a href="https://ramirograca.pages.dev/en/proyectos/asternor/">Explore the concept ↗</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/rvgraca/graphing-calculator"><img width="100%" src="./assets/fourier.svg" alt="Proposed redesign of the Fourier analysis, function plotting and calculator views"></a>
<h3>Graphing Calculator</h3>
<p><strong>Fourier analysis · Python desktop app</strong></p>
<p>I built a scientific calculator that plots functions and reconstructs signals from harmonics. The images show my <strong>proposed redesign</strong> of the original app’s three workspaces.</p>
<p><code>Python</code> <code>NumPy</code> <code>Matplotlib</code></p>
<a href="https://github.com/rvgraca/graphing-calculator">Original project ↗</a> · <a href="#the-math-behind-the-wave">See the math</a>
</td>
</tr>
</table>

## My stack

![Data and analytics · Python, pandas, NumPy, SQLite and Chart.js](./assets/stack-0.svg)
![Backend and automation · Node.js, Express, MongoDB, n8n and GitHub Actions](./assets/stack-1.svg)
![Frontend · HTML5, CSS3, JavaScript, TypeScript and React](./assets/stack-2.svg)
![Tools and deployment · Vite, Git, GitHub, Linux and Cloudflare](./assets/stack-3.svg)

## The math behind the wave

![Fourier series animation showing four rotating vectors tracing a square wave approximation](./assets/wave.svg)

Each circle spins at an odd multiple of the first circle’s frequency. Add their vertical components and you get the curve on the right. Adding more harmonics sharpens the corners, but a small overshoot persists near each jump. That’s the **Gibbs phenomenon**.

<details>
<summary><strong>Recreate the curve in Python</strong></summary>

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 1200)
for terms in (1, 2, 3, 4):
    odd = range(1, 2 * terms, 2)
    y = (4 / np.pi) * sum(np.sin(k * x) / k for k in odd)
    plt.plot(x, y, label=f"N = {terms}")

plt.legend()
plt.show()
```

</details>

<details>
<summary><strong>Explore the SQL behind Chinook</strong></summary>

I used invoices as the unit of analysis. Joining line items before averaging would give more weight to orders with more tracks.

```sql
SELECT BillingCountry AS country,
       COUNT(*) AS orders,
       ROUND(SUM(Total), 2) AS revenue,
       ROUND(AVG(Total), 2) AS average_order
FROM invoices
WHERE BillingCountry IN ('USA', 'Canada')
GROUP BY BillingCountry
ORDER BY revenue DESC;
```

| Country | Orders | Revenue | Average order |
| --- | ---: | ---: | ---: |
| USA | 91 | $523.06 | $5.75 |
| Canada | 56 | $303.96 | $5.43 |

[Browse the dashboard repository](https://github.com/rvgraca/chinook-analytics-dashboard)

</details>

<details>
<summary><strong>From electronics to software · X-frame quadcopter</strong></summary>

My electronics background includes building an X-frame quadcopter prototype with a custom circuit board and an ESP32. The photos show how the board, wiring and motor controllers fit together on the frame.

[See the hardware photos](https://github.com/rvgraca/x-frame-quadcopter)

</details>

## Get in touch

I’m interested in **data analytics and workflow automation** roles, remote or hybrid in Buenos Aires. I work in English and Spanish.

[Message me on LinkedIn](https://www.linkedin.com/in/ramirograca/) · [Visit my portfolio](https://ramirograca.pages.dev/en/) · [Contact me](https://ramirograca.pages.dev/en/contacto/)
