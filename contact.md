---
layout: default
title: Contact
---

<div class="contact-card">
  <div class="contact-row">
    <i class="contact-icon fas fa-envelope" aria-hidden="true"></i>
    <a href="mailto:marcovmaselli@gmail.com">marcovmaselli@gmail.com</a>
  </div>
  <div class="contact-row">
    <i class="contact-icon fas fa-building-columns" aria-hidden="true"></i>
    <a href="mailto:marcovincenzo.maselli@unifi.it">marcovincenzo.maselli@unifi.it</a>
    <span style="font-size:0.82rem; color:var(--gray);">(institutional)</span>
  </div>
</div>

## Profiles

{% include icon-links.html %}

## Send a message

<form action="https://formspree.io/f/xeebgale" method="POST" class="contact-form">
  <div class="form-group">
    <label for="name">Name</label>
    <input type="text" id="name" name="name" required placeholder="Your name">
  </div>
  <div class="form-group">
    <label for="email">Email</label>
    <input type="email" id="email" name="email" required placeholder="your@email.com">
  </div>
  <div class="form-group">
    <label for="message">Message</label>
    <textarea id="message" name="message" rows="5" required placeholder="Write your message here..."></textarea>
  </div>
  <button type="submit" class="cv-download-btn" style="border:none; cursor:pointer;">Send message →</button>
</form>

<style>
.contact-form { max-width: 560px; margin-top: 1rem; }
.form-group { margin-bottom: 1.2rem; }
.form-group label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--navy);
  margin-bottom: 0.4rem;
}
.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.65rem 0.9rem;
  font-family: 'Inter', sans-serif;
  font-size: 0.92rem;
  color: var(--text);
  background: var(--sand);
  border: 1px solid var(--border);
  border-radius: 8px;
  transition: border-color 0.2s, box-shadow 0.2s;
  outline: none;
}
.form-group input:focus,
.form-group textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(133,206,209,0.45);
  background: #fff;
}
.form-group textarea { resize: vertical; }
</style>
