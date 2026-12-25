---
layout: default
title: SSAS Entity Framework Provider (LINQ for SSAS) — Case Study
description: Open-source ADO.NET Entity Framework provider translating strongly typed LINQ queries into multidimensional MDX for sub-second OLAP cube queries (US Patent #9,355,143).
permalink: /portfolio/ssas-entity-framework-provider/
---

<section class="hero-band">
  <div class="container">
    <div class="hero-card">
      <p class="hero-links" style="margin:0 0 10px;"><a href="/portfolio/">← Back to Portfolio</a> · Case Study 05</p>
      <div class="eyebrow-pill">US Patent #9,355,143 · Open Source · C# / .NET · SSAS OLAP / MDX</div>
      <h1 class="hero-title">SSAS Entity Framework Provider (<em>LINQ for SSAS</em>)</h1>
      <p class="hero-callout" style="max-width:760px;">Open-source ADO.NET Entity Framework provider enabling <code>.NET</code> teams to query tabular and multidimensional SQL Server Analysis Services (SSAS) OLAP cubes with strongly typed LINQ instead of hand-written MDX or DAX.</p>
      <div class="hero-actions">
        <a href="https://github.com/grandua/SsasEntityFrameworkProvider" target="_blank" rel="noopener noreferrer" class="btn btn-pri">View Source on GitHub →</a>
        <a href="https://contra.com/p/PXY6sXYR-ssas-entity-framework-provider-linq-for-ssas" target="_blank" rel="noopener noreferrer" class="btn btn-sec">Also on Contra →</a>
      </div>
    </div>
  </div>
</section>

<section class="band">
  <div class="container">
    <div class="band-box band-box--steel">
      <div class="pf-kpi-strip">
        <div class="pf-kpi-tile"><div class="pf-kpi-val">#9,355,143</div><div class="pf-kpi-lbl">Granted US Patent</div></div>
        <div class="pf-kpi-tile"><div class="pf-kpi-val">Sub-second</div><div class="pf-kpi-lbl">OLAP cube query response</div></div>
        <div class="pf-kpi-tile"><div class="pf-kpi-val">LINQ → MDX</div><div class="pf-kpi-lbl">2D-to-multidimensional engine</div></div>
        <div class="pf-kpi-tile"><div class="pf-kpi-val">Open Source</div><div class="pf-kpi-lbl">Published on GitHub</div></div>
      </div>
    </div>
  </div>
</section>

<section class="band">
  <div class="container">
    <div class="band-box">
      <div class="fit-grid" style="margin-bottom:24px;">
        <div class="risk-col">
          <div class="risk-kicker">THE BOTTLENECK</div>
          <h4>Brittle Hand-Written MDX or Heavy SQL Denormalization</h4>
          <p>Querying pre-aggregated multidimensional SSAS OLAP cubes normally forced <code>.NET</code> teams to hand-write error-prone MDX/DAX strings or manually denormalize and tune relational SQL schemas to get fast analytical queries.</p>
        </div>
        <div class="risk-col risk-col--green">
          <div class="risk-kicker">THE RESULT</div>
          <h4>Patented Strongly Typed LINQ-to-MDX Provider</h4>
          <p>Built as a custom ADO.NET Entity Framework provider so <code>.NET</code> web and enterprise apps query pre-aggregated OLAP cubes directly with standard LINQ — earning granted <strong>US Patent #9,355,143</strong> and open-sourced by Agile Design llc on GitHub.</p>
        </div>
      </div>

      <div class="pf-single-img">
        <a href="https://media.contra.com/image/upload/fl_progressive/c_limit,q_auto:best,w_1200/hrcngm0uhtvtfhuqwsu7.webp" target="_blank" rel="noopener noreferrer">
          <img src="https://media.contra.com/image/upload/fl_progressive/c_limit,q_auto:best,w_1200/hrcngm0uhtvtfhuqwsu7.webp" alt="SSAS Entity Framework Provider architecture translating LINQ into MDX against OLAP cubes">
        </a>
        <div class="pf-cap"><strong>Architecture Overview:</strong> strongly typed LINQ queries translated via ADO.NET Entity Framework into MDX against pre-aggregated SSAS cubes.</div>
      </div>

      <div class="pf-pager">
        <a href="/portfolio/trello-mcp-server/">← Prev: Trello MCP Server</a>
        <a href="/portfolio/">All Case Studies →</a>
      </div>
    </div>
  </div>
</section>

<section class="bottom-band">
  <div class="container">
    <div class="band-box band-box--navy">
      <h2>Tackling High-Volume Data, BI, or Complex .NET Architecture?</h2>
      <p style="color:#cbd5e1; max-width:720px; margin-bottom:18px;">From database schema refactoring and testable ETL to custom providers and analytics pipelines.</p>
      <div class="hero-actions" style="margin-bottom:0;">
        <a href="https://cal.com/digitalworker/scoping-call" target="_blank" rel="noopener noreferrer" class="btn btn-pri">Book a Free 15-min Scoping Call</a>
        <a href="/#capabilities" class="btn btn-sec">Explore Specialized Capabilities</a>
      </div>
    </div>
  </div>
</section>
