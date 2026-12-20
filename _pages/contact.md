---
layout: single
title: "Contact"
permalink: /contact/
author_profile: true
---

<p><strong>Email:</strong>
<span id="email-slot"><button type="button" id="email-reveal" class="btn btn--primary">Click to show email address</button></span></p>

<noscript><p>Please enable JavaScript to show the email address, or use the <a href="https://profiles.ucl.ac.uk/3850">UCL profile</a>.</p></noscript>

**Address:** Department of Statistical Science, University College London, London, UK

**Elsewhere:** [UCL profile](https://profiles.ucl.ac.uk/3850) · [ORCID](https://orcid.org/0000-0002-3910-3408) · [GitHub](https://github.com/sguillas)

<script>
  /* The address is assembled only when the button is clicked, so it never appears in the page source. */
  document.getElementById('email-reveal').addEventListener('click', function () {
    var user = ['s', 'guillas'].join('.');
    var host = ['ucl', 'ac', 'uk'].join('.');
    var addr = user + '\u0040' + host;
    var a = document.createElement('a');
    a.href = 'mailto:' + addr;
    a.textContent = addr;
    document.getElementById('email-slot').replaceChildren(a);
  });
</script>
