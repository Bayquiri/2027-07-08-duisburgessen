---
layout: page
title: "Prepare for Data Cleaning with OpenRefine"
permalink: /prepare/
---

{% assign workshop = site.pages | where: "path", "index.md" | first %}

<p class="lead">
  <strong>{{ workshop.startdate | date: "%A, %B %-d, %Y" }}</strong>, {{ workshop.humantime }}<br>
  {{ workshop.address }}
</p>

<p>No previous programming experience is required. Please complete these steps <strong>before</strong> the workshop:</p>

<ol>
  <li><a href="#openrefine">Install OpenRefine</a> and check that it starts.</li>
  <li><a href="#data">Download the lesson data</a>.</li>
  <li>Fill out the <a href="{{ site.pre_survey }}{{ site.github.project_title }}" target="_blank" rel="noopener noreferrer">pre-workshop survey</a>.</li>
  <li>Read the <a href="https://docs.carpentries.org/policies/coc/" target="_blank" rel="noopener noreferrer">Code of Conduct</a>.</li>
</ol>

<p>On the day, bring your laptop and its charging cable.</p>

<div class="card mb-2" id="openrefine">
  <div class="card-header">
    <h5>OpenRefine</h5>
  </div>
  <div class="card-body">
    <p>OpenRefine is free and runs on your own computer. It opens in your web browser, but your data stays on your machine. Please use a current version of Chrome, Edge, Firefox or Safari.</p>

    <h6>Windows</h6>
    <ol>
      <li>Go to the <a href="https://openrefine.org/download" target="_blank" rel="noopener noreferrer">OpenRefine download page</a> and download the latest <strong>Windows ZIP file</strong> (with embedded Java).</li>
      <li>Right-click the file, select <strong>Extract All</strong> and extract it to a folder with a short path on your local drive, not on a network drive.</li>
      <li>Open the extracted folder and double-click <code>openrefine.exe</code>. A black command window opens. Leave it open while you work.</li>
    </ol>

    <h6>macOS</h6>
    <ol>
      <li>Go to the <a href="https://openrefine.org/download" target="_blank" rel="noopener noreferrer">OpenRefine download page</a> and download the latest <strong>DMG file</strong>.</li>
      <li>Open the file and drag the OpenRefine icon into your <strong>Applications</strong> folder.</li>
      <li>Open OpenRefine from the Applications folder. If macOS blocks it, go to <strong>System Settings → Privacy &amp; Security</strong> and select <strong>Open Anyway</strong>.</li>
    </ol>

    <h6>Linux</h6>
    <ol>
      <li>Install Java if you do not have it yet, for example on Debian or Ubuntu with <code>sudo apt install default-jre</code>.</li>
      <li>Go to the <a href="https://openrefine.org/download" target="_blank" rel="noopener noreferrer">OpenRefine download page</a>, download the latest <strong>TAR.GZ file</strong> and extract it.</li>
      <li>Open a terminal in the extracted folder and run <code>./refine</code>.</li>
    </ol>

    <h6>Check that it works</h6>
    <p>OpenRefine should open in your browser and show <strong>Create Project</strong> on the left. The first start can take a few minutes. If no browser window opens, go to <a href="http://127.0.0.1:3333/">http://127.0.0.1:3333/</a> while OpenRefine is running.</p>
  </div>
</div>

<div class="card mb-2" id="data">
  <div class="card-header">
    <h5>Lesson data</h5>
  </div>
  <div class="card-body">
    <ol>
      <li>Create a new folder called <code>openrefine-workshop</code> on your Desktop.</li>
      <li>Download <a href="https://ndownloader.figshare.com/files/11502815">SAFI_openrefine.csv</a> and move it into that folder.</li>
      <li>Please do not open and save the file in Excel, as this can change the data.</li>
    </ol>
    <p class="mb-0">The file is a teaching version of the <a href="https://figshare.com/articles/dataset/SAFI_Survey_Results/6262019" target="_blank" rel="noopener noreferrer">SAFI survey results</a>, based on interviews with farmers in Mozambique and Tanzania.</p>
  </div>
</div>

<div class="alert alert-secondary">
  <strong>Need help?</strong> If something does not work, email
  {% for email in workshop.email %}<a href="mailto:{{ email }}">{{ email }}</a>{% unless forloop.last %} or {% endunless %}{% endfor %}
  before the workshop, or bring your laptop and arrive about 15 minutes early.
</div>
