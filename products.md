---
layout: default
title: Products — DigitalWorker & Open-Source .NET Tools
description: Products built and operated by Agile Design llc — DigitalWorker Agent, read-only DigitalWorker Reviewer, Encapsulate CLI, Trello MCP Server, and SSAS Entity Framework Provider.
permalink: /products/
---

<section class="hero-band">
  <div class="container">
    <div class="hero-card">
      <div class="eyebrow-pill">Agile Design llc · Product Suite</div>
      <h1 class="hero-title">AI Engineering &amp; <span>.NET Tools</span> Built for Real Production Systems</h1>
      <p class="hero-callout" style="max-width:760px;">Standalone GitHub Apps, local static-analysis CLIs, Model Context Protocol (MCP) servers, and patented data-access frameworks — built, dogfooded, and operated by Agile Design llc in New York, NY.</p>
      <div class="hero-actions">
        <a href="https://agiledigitalworker.com/" target="_blank" rel="noopener noreferrer" class="btn btn-pri">Try DigitalWorker Free (No Card)</a>
        <a href="https://cal.com/digitalworker/scoping-call" target="_blank" rel="noopener noreferrer" class="btn btn-sec">Book a Free 15-min Scoping Call</a>
      </div>
    </div>
  </div>
</section>

<section class="band">
  <div class="container">
    <div class="band-box">
      <div class="eyebrow">Products &amp; Tools</div>
      <h2>Two Standalone DigitalWorker Apps + Three Developer Tools</h2>
      <p class="sec-sub">DigitalWorker Agent and DigitalWorker Reviewer are separate, standalone GitHub Apps — choose one or use both.</p>

      <div class="product-grid">
        <article class="product-card product-card--featured">
          <span class="product-badge product-badge--red">GitHub App · Free Trial, No Card</span>
          <h3>DigitalWorker Agent</h3>
          <p>Delegate a full task and get back <strong>clean, modular code you can actually read and explain — at a delivery pace that holds past 50K+ lines</strong> where regular AI agents collapse into slop. Plans and <strong>self-reviews the design before coding</strong> (with an optional quick human sign-off), then runs an enforced ~100-item code review and refactor pass before opening the PR. ~2-minute GitHub App setup.</p>
          <div class="pf-card-meta">Ticket → 2-Min Plan → Tested PR · Separate from DW Reviewer</div>
          <div class="pf-card-actions">
            <a href="https://github.com/apps/digitalworker-agent" target="_blank" rel="noopener noreferrer" class="btn btn-pri" style="min-height:38px; padding:7px 13px; font-size:13.5px;" data-cta="install_agent" data-location="products">Install DW Agent</a>
            <a href="/portfolio/digitalworker-agent/" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">Case Study →</a>
          </div>
          <p style="margin:8px 0 0; font-size:13px;"><a href="https://agiledigitalworker.com/Sell-Sheet-L1/#get-digitalworker-agent" target="_blank" rel="noopener noreferrer" data-cta="jump_to_agent_setup" data-location="products">Full specs &amp; proofs →</a></p>
        </article>

        <article class="product-card product-card--featured">
          <span class="product-badge">Read-Only GitHub App · Free Trial, No Card</span>
          <h3>DigitalWorker Reviewer</h3>
          <p>Runs that <strong>same ~100-item AI code review and architectural audit on your existing pull requests</strong> (Copilot, Devin, Codex, or your team), <strong>catching architecture violations, duplication, and test gaps</strong> before they merge into spaghetti — <strong>read-only, zero write access to your code.</strong> ~1-minute install; comment <code>@digitalworker review</code> on any PR.</p>
          <div class="pf-card-meta">Zero Write Access · Comments-Only · Standalone Product</div>
          <div class="pf-card-actions">
            <a href="https://github.com/apps/digitalworker-reviewer/installations/new" target="_blank" rel="noopener noreferrer" class="btn btn-navy" style="min-height:38px; padding:7px 13px; font-size:13.5px;" data-cta="install_reviewer" data-location="products">Install DW Reviewer</a>
            <a href="/portfolio/digitalworker-reviewer/" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">Case Study →</a>
          </div>
          <p style="margin:8px 0 0; font-size:13px;"><a href="https://agiledigitalworker.com/user-guide/#free-public-review--no-install-mirror-review" target="_blank" rel="noopener noreferrer" data-cta="jump_to_mirror_review" data-location="products">Try free on a public PR (no install) →</a></p>
        </article>

        <article class="product-card">
          <span class="product-badge">Free Local .NET 10 CLI · NuGet</span>
          <h3>Encapsulate CLI</h3>
          <p>Free local <code>.NET 10</code> Roslyn scanner exposing broken encapsulation (Feature Envy &amp; Primitive Obsession) in seconds — zero accounts, zero uploads, zero GitHub permissions. Built 100% end-to-end by DigitalWorker Agent from a single GitHub issue (<code>Issue #27 → PR #29</code>, 132 unit tests) and dogfooded on DigitalWorker's own C# output. Install: <code>dotnet tool install -g DigitalWorker.EncapsulateCLI</code></p>
          <div class="pf-card-meta">PolyForm Internal Use 1.0.0 · Free for your own code &amp; CI</div>
          <div class="pf-card-actions">
            <a href="https://www.nuget.org/packages/DigitalWorker.EncapsulateCLI" target="_blank" rel="noopener noreferrer" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">View on NuGet</a>
            <a href="/portfolio/encapsulate-cli/" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">Case Study →</a>
          </div>
        </article>

        <article class="product-card">
          <span class="product-badge">Model Context Protocol (MCP) · .NET</span>
          <h3>Trello MCP Server</h3>
          <p>Production <code>.NET</code> Model Context Protocol (MCP) server giving any MCP-compatible AI coding agent 12 typed, schema-validated Trello board, list, and card tools over standard JSON-RPC stdio — cleanly layered between <code>TrelloMCP.Server</code> and <code>TrelloMcp.DataAccess</code> and powering DigitalWorker's optional Trello board integration in production.</p>
          <div class="pf-card-meta">12 Typed Tools · JSON-RPC stdio · Acceptance Tested</div>
          <div class="pf-card-actions">
            <a href="/portfolio/trello-mcp-server/" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">Case Study →</a>
          </div>
        </article>

        <article class="product-card" style="grid-column: 1 / -1;">
          <span class="product-badge">US Patent #9,355,143 · Open Source</span>
          <h3>SSAS Entity Framework Provider (LINQ for SSAS)</h3>
          <p>Open-source ADO.NET Entity Framework provider enabling <code>.NET</code> teams to query tabular and multidimensional SQL Server Analysis Services (SSAS) OLAP cubes with strongly typed <code>LINQ</code> instead of hand-written MDX or DAX. Earned granted <strong>US Patent #9,355,143</strong> and open-sourced by Agile Design llc on GitHub.</p>
          <div style="margin: 8px 0;">
            <a href="https://media.contra.com/image/upload/fl_progressive/c_limit,q_auto:best,w_1200/hrcngm0uhtvtfhuqwsu7.webp" target="_blank" rel="noopener noreferrer">
              <img src="https://media.contra.com/image/upload/fl_progressive/c_limit,q_auto:best,w_1200/hrcngm0uhtvtfhuqwsu7.webp" alt="SSAS Entity Framework Provider architecture translating LINQ into MDX against OLAP cubes" style="border-radius:8px; border:1px solid #e2e8f0; max-height:360px; object-fit:contain; background:#f8fafc; width:100%;">
            </a>
          </div>
          <div class="pf-card-meta">LINQ → MDX · Sub-second OLAP queries · Open Source on GitHub</div>
          <div class="pf-card-actions">
            <a href="https://github.com/grandua/SsasEntityFrameworkProvider" target="_blank" rel="noopener noreferrer" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">View Source on GitHub →</a>
            <a href="/portfolio/ssas-entity-framework-provider/" class="btn btn-sec" style="min-height:38px; padding:7px 13px; font-size:13.5px;">Case Study →</a>
          </div>
        </article>
      </div>
    </div>
  </div>
</section>

<section class="bottom-band">
  <div class="container">
    <div class="band-box band-box--navy">
      <h2>Need Turnkey Onboarding or Custom Tooling?</h2>
      <p style="color:#cbd5e1; max-width:720px; margin-bottom:18px;">Start self-serve on GitHub with a free trial (no card), or book a free 15-minute scoping call for onboarding, custom MCP servers, or done-for-you delivery.</p>
      <div class="hero-actions" style="margin-bottom:0;">
        <a href="https://cal.com/digitalworker/scoping-call" target="_blank" rel="noopener noreferrer" class="btn btn-pri">Book a Free 15-min Scoping Call</a>
        <a href="https://agiledigitalworker.com/" target="_blank" rel="noopener noreferrer" class="btn btn-sec">Try DigitalWorker Free</a>
      </div>
    </div>
  </div>
</section>
