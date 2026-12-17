---
layout: default
title: Profiles
---

<div style="text-align:center; margin-bottom:2rem;">
  <p style="color:var(--gray); font-size:0.95rem;">Scan the QR code or follow the links below to find me on academic and professional networks.</p>
  <div style="display:inline-block; padding:1rem; background:#fff; border:1px solid var(--border); border-radius:12px; box-shadow:0 2px 12px rgba(0,0,0,0.06); margin-top:0.5rem;">
    <img
      src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&margin=10&data=https%3A%2F%2Fmarcovmaselli.github.io%2Fprofiles"
      alt="QR code – marcovmaselli.github.io/profiles"
      width="200" height="200"
      style="display:block; border-radius:6px;"
    />
    <p style="font-size:0.75rem; color:var(--gray); margin-top:0.6rem; margin-bottom:0;">marcovmaselli.github.io/profiles</p>
  </div>
</div>

## Academic Profiles

<div class="profile-grid">

  <a class="profile-card" href="https://orcid.org/0009-0004-0893-6513" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#a6ce39;"><i class="ai ai-orcid" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">ORCID</div>
      <div class="profile-id">0009-0004-0893-6513</div>
    </div>
  </a>

  <a class="profile-card" href="https://scholar.google.com/citations?user=GdpGVaUAAAAJ" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#4285f4;"><i class="ai ai-google-scholar" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">Google Scholar</div>
      <div class="profile-id">Marco V. Maselli</div>
    </div>
  </a>

  <a class="profile-card" href="https://www.scopus.com/authid/detail.uri?authorId=59852384000" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#e9711c;"><i class="ai ai-scopus" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">Scopus</div>
      <div class="profile-id">Author ID 59852384000</div>
    </div>
  </a>

  <a class="profile-card" href="https://www.researchgate.net/profile/Marco-Vincenzo-Maselli" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#00d0af;"><i class="ai ai-researchgate" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">ResearchGate</div>
      <div class="profile-id">Marco Vincenzo Maselli</div>
    </div>
  </a>

</div>

## Professional &amp; Social

<div class="profile-grid">

  <a class="profile-card" href="https://www.linkedin.com/in/mv-maselli/" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#0a66c2;"><i class="fab fa-linkedin" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">LinkedIn</div>
      <div class="profile-id">mv-maselli</div>
    </div>
  </a>

  <a class="profile-card" href="https://github.com/marcovmaselli" target="_blank" rel="noopener">
    <div class="profile-icon" style="color:#24292e;"><i class="fab fa-github" aria-hidden="true"></i></div>
    <div>
      <div class="profile-name">GitHub</div>
      <div class="profile-id">marcovmaselli</div>
    </div>
  </a>

</div>

<style>
.profile-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1rem;
  margin: 1rem 0 2rem;
}
.profile-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.2rem;
  background: var(--sand);
  border: 1px solid var(--border);
  border-radius: 10px;
  text-decoration: none;
  transition: box-shadow 0.2s, transform 0.2s, border-color 0.2s;
  color: inherit;
}
.profile-card:hover {
  box-shadow: 0 4px 16px rgba(0,0,0,0.09);
  transform: translateY(-2px);
  border-color: var(--accent);
  text-decoration: none;
}
.profile-icon {
  width: 44px; height: 44px;
  display: flex; align-items: center; justify-content: center;
  font-size: 2.1rem; line-height: 1;
  flex-shrink: 0;
}
.profile-name { font-weight: 600; font-size: 0.95rem; color: var(--navy); }
.profile-id   { font-size: 0.8rem; color: var(--gray); margin-top: 0.1rem; }
</style>
