<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Signup Form — Real-time Validation</title>
  <style>
    :root{--bg:#f6f8fb; --card:#ffffff; --accent:#2563eb; --danger:#ef4444; --muted:#6b7280;}
    body{font-family:Inter,system-ui,Segoe UI,Arial; background:var(--bg); margin:0; min-height:100vh; display:flex; align-items:center; justify-content:center; padding:24px;}
    .card{width:520px; max-width:96%; background:var(--card); padding:20px; border-radius:12px; box-shadow:0 6px 30px rgba(16,24,40,0.08);}
    h1{margin:0 0 8px 0; font-size:20px;}
    .muted{color:var(--muted); font-size:13px; margin-bottom:12px;}
    form{display:grid; gap:12px;}
    label{font-size:13px; color:#0f1724; display:block; margin-bottom:6px;}
    input{width:100%; padding:10px 12px; border-radius:8px; border:1px solid #e6eef8; font-size:14px; background:#fbfdff;}
    input:focus{outline:2px solid rgba(37,99,235,0.12); border-color:rgba(37,99,235,0.4);}
    .row{display:flex; gap:8px;}
    .small{font-size:12px; color:var(--muted);}
    .error{color:var(--danger); font-size:13px; margin-top:6px;}
    .hint{font-size:12px; color:var(--muted);}
    .valid{border-color:#10b981; box-shadow:0 6px 20px rgba(16,185,129,0.06);}
    .invalid{border-color:var(--danger); box-shadow:0 6px 20px rgba(239,68,68,0.06);}
    button{background:var(--accent); color:white; padding:10px 14px; border:0; border-radius:10px; font-weight:600; cursor:pointer;}
    button[disabled]{opacity:0.55; cursor:not-allowed;}
    .pw-criteria{display:flex; gap:8px; flex-wrap:wrap; font-size:12px; color:var(--muted);}
    .pw-criteria .ok{color:#10b981;}
    .status{font-size:13px; color:var(--muted); margin-top:6px;}
  </style>
</head>
<body>
  <div class="card" role="region" aria-label="Signup form">
    <h1>Create account</h1>
    <div class="muted">Real-time validation with accessible inline messages.</div>

    <!-- live region to announce global errors/successes -->
    <div id="live" aria-live="polite" style="position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden;"></div>

    <form id="form" novalidate>
      <!-- Username -->
      <div>
        <label for="username">Username</label>
        <input id="username" name="username" autocomplete="username" type="text" aria-describedby="username-err username-hint" />
        <div id="username-hint" class="small">Use 3–20 characters: letters, numbers, hyphens or underscores.</div>
        <div id="username-err" class="error" aria-live="polite"></div>
      </div>

      <!-- Email -->
      <div>
        <label for="email">Email</label>
        <input id="email" name="email" type="email" autocomplete="email" aria-describedby="email-err" />
        <div id="email-err" class="error" aria-live="polite"></div>
      </div>

      <!-- Password -->
      <div>
        <label for="password">Password</label>
        <input id="password" name="password" type="password" autocomplete="new-password" aria-describedby="password-err pw-hint" />
        <div id="pw-hint" class="hint">At least 8 chars, a number, a capital letter and a special symbol.</div>
        <div id="password-err" class="error" aria-live="polite"></div>
        <div class="pw-criteria" id="pw-criteria">
          <div id="c-length">● min 8</div>
          <div id="c-upper">● uppercase</div>
          <div id="c-number">● number</div>
          <div id="c-symbol">● symbol</div>
        </div>
      </div>

      <!-- Confirm -->
      <div>
        <label for="confirm">Confirm password</label>
        <input id="confirm" name="confirm" type="password" autocomplete="new-password" aria-describedby="confirm-err" />
        <div id="confirm-err" class="error" aria-live="polite"></div>
      </div>

      <!-- Phone (optional) -->
      <div>
        <label for="phone">Phone (optional)</label>
        <input id="phone" name="phone" type="tel" inputmode="tel" aria-describedby="phone-err" placeholder="+91 98765 43210" />
        <div id="phone-err" class="error" aria-live="polite"></div>
      </div>

      <div class="row" style="align-items:center; justify-content:space-between; margin-top:6px;">
        <div class="small">Already have an account? <a href="#">Sign in</a></div>
        <button id="submit" type="submit" disabled>Create account</button>
      </div>

      <div id="result" class="status" role="status" aria-live="polite"></div>
    </form>
  </div>

  <script>
    // Debounce utility
    function debounce(fn, ms=300){ let t; return (...args)=>{ clearTimeout(t); t = setTimeout(()=>fn(...args), ms); }; }

    // Elements
    const form = document.getElementById('form');
    const live = document.getElementById('live');
    const submit = document.getElementById('submit');
    const result = document.getElementById('result');

    const fields = {
      username: document.getElementById('username'),
      email: document.getElementById('email'),
      password: document.getElementById('password'),
      confirm: document.getElementById('confirm'),
      phone: document.getElementById('phone')
    };

    const errors = {
      username: document.getElementById('username-err'),
      email: document.getElementById('email-err'),
      password: document.getElementById('password-err'),
      confirm: document.getElementById('confirm-err'),
      phone: document.getElementById('phone-err')
    };

    const pwCriteriaEls = {
      length: document.getElementById('c-length'),
      upper: document.getElementById('c-upper'),
      number: document.getElementById('c-number'),
      symbol: document.getElementById('c-symbol'),
    };

    // Simple client-side validators
    function validateUsername(value){
      if(!value) return 'Username is required.';
      if(!/^[A-Za-z0-9_-]{3,20}$/.test(value)) return '3–20 chars: letters, numbers, - or _.';
      return '';
    }
    function validateEmail(value){
      if(!value) return 'Email is required.';
      // simple RFC-ish check
      if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return 'Enter a valid email.';
      return '';
    }
    function validatePassword(value){
      if(!value) return 'Password is required.';
      const errors = [];
      if(value.length < 8) errors.push('min 8 chars');
      if(!/[A-Z]/.test(value)) errors.push('uppercase letter');
      if(!/[0-9]/.test(value)) errors.push('number');
      if(!/[!@#$%^&*(),.?":{}|<>_\-\\[\];'`~]/.test(value)) errors.push('symbol');
      return errors.length ? ('Needs: ' + errors.join(', ')) : '';
    }
    function validateConfirm(password, confirm){
      if(!confirm) return 'Please confirm password.';
      if(password !== confirm) return 'Passwords do not match.';
      return '';
    }
    function validatePhone(value){
      if(!value) return ''; // optional
      // loose international-ish
      if(!/^\+?\d{7,15}$/.test(value.replace(/\s+/g,''))) return 'Enter a valid phone number.';
      return '';
    }

    // Simulate async uniqueness check for username/email (in dev). Replace with real API call.
    function checkUsernameAvailable(name){
      return new Promise((resolve) => {
        // pretend these are taken
        const taken = ['admin','user','test','root'];
        setTimeout(()=> resolve(!taken.includes(name.toLowerCase())), 600);
      });
    }
    function checkEmailAvailable(email){
      return new Promise((resolve) => {
        const taken = ['taken@example.com'];
        setTimeout(()=> resolve(!taken.includes(email.toLowerCase())), 600);
      });
    }

    // Apply visual state helpers
    function setValid(el){
      el.classList.remove('invalid'); el.classList.add('valid'); el.setAttribute('aria-invalid','false');
    }
    function setInvalid(el){
      el.classList.remove('valid'); el.classList.add('invalid'); el.setAttribute('aria-invalid','true');
    }
    function clearState(el){
      el.classList.remove('valid','invalid'); el.removeAttribute('aria-invalid');
    }

    // Field-level handlers (debounced for expensive checks)
    const handleUsername = debounce(async () => {
      const v = fields.username.value.trim();
      const msg = validateUsername(v);
      if(msg){ errors.username.textContent = msg; setInvalid(fields.username); updateSubmit(); return; }
      errors.username.textContent = 'Checking availability…';
      clearState(fields.username);
      const ok = await checkUsernameAvailable(v);
      if(!ok){ errors.username.textContent = 'Username already taken.'; setInvalid(fields.username); updateSubmit(); }
      else { errors.username.textContent = ''; setValid(fields.username); updateSubmit(); }
    }, 400);

    const handleEmail = debounce(async () => {
      const v = fields.email.value.trim();
      const msg = validateEmail(v);
      if(msg){ errors.email.textContent = msg; setInvalid(fields.email); updateSubmit(); return; }
      errors.email.textContent = 'Checking email…';
      clearState(fields.email);
      const ok = await checkEmailAvailable(v);
      if(!ok){ errors.email.textContent = 'Email already registered.'; setInvalid(fields.email); updateSubmit(); }
      else { errors.email.textContent = ''; setValid(fields.email); updateSubmit(); }
    }, 400);

    const handlePassword = () => {
      const v = fields.password.value;
      const msg = validatePassword(v);
      errors.password.textContent = msg;
      // Mark criteria
      pwCriteriaEls.length.classList.toggle('ok', v.length >= 8);
      pwCriteriaEls.upper.classList.toggle('ok', /[A-Z]/.test(v));
      pwCriteriaEls.number.classList.toggle('ok', /[0-9]/.test(v));
      pwCriteriaEls.symbol.classList.toggle('ok', /[!@#$%^&*(),.?":{}|<>_\-\\[\];'`~]/.test(v));
      if(msg) setInvalid(fields.password); else setValid(fields.password);
      // re-validate confirm
      handleConfirm();
      updateSubmit();
    };

    const handleConfirm = () => {
      const msg = validateConfirm(fields.password.value, fields.confirm.value);
      errors.confirm.textContent = msg;
      if(msg) setInvalid(fields.confirm); else if(fields.confirm.value) setValid(fields.confirm); else clearState(fields.confirm);
      updateSubmit();
    };

    const handlePhone = debounce(() => {
      const v = fields.phone.value.trim();
      const msg = validatePhone(v);
      errors.phone.textContent = msg;
      if(msg) setInvalid(fields.phone); else if(v) setValid(fields.phone); else clearState(fields.phone);
      updateSubmit();
    }, 300);

    // Hook inputs
    fields.username.addEventListener('input', handleUsername);
    fields.email.addEventListener('input', handleEmail);
    fields.password.addEventListener('input', handlePassword);
    fields.confirm.addEventListener('input', handleConfirm);
    fields.phone.addEventListener('input', handlePhone);

    // Maintain submit button enabled state
    function formIsValid(){
      // basic synchronous checks first
      if(validateUsername(fields.username.value)) return false;
      if(validateEmail(fields.email.value)) return false;
      if(validatePassword(fields.password.value)) return false;
      if(validateConfirm(fields.password.value, fields.confirm.value)) return false;
      if(validatePhone(fields.phone.value)) return false;
      // ensure no inline error messages remain (including async messages)
      for(const k of Object.keys(errors)) if(errors[k].textContent) return false;
      return true;
    }
    function updateSubmit(){
      const ok = formIsValid();
      submit.disabled = !ok;
    }

    // Submit handler (final validation + send)
    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      result.textContent = '';
      // final synchronous validations
      const syncErrs = [
        {k: 'username', msg: validateUsername(fields.username.value.trim())},
        {k: 'email', msg: validateEmail(fields.email.value.trim())},
        {k: 'password', msg: validatePassword(fields.password.value)},
        {k: 'confirm', msg: validateConfirm(fields.password.value, fields.confirm.value)},
        {k: 'phone', msg: validatePhone(fields.phone.value.trim())},
      ];
      let hasErr = false;
      syncErrs.forEach(({k,msg}) => {
        if(msg){ errors[k].textContent = msg; setInvalid(fields[k]); hasErr = true; }
      });
      if(hasErr){ live.textContent = 'Fix errors before submitting.'; result.textContent = 'Please fix the highlighted fields.'; return; }

      // Simulate final async uniqueness checks (replace with real fetch to server endpoint)
      submit.disabled = true;
      submit.textContent = 'Creating…';
      const usernameOk = await checkUsernameAvailable(fields.username.value.trim());
      const emailOk = await checkEmailAvailable(fields.email.value.trim());
      if(!usernameOk){ errors.username.textContent = 'Username already taken.'; setInvalid(fields.username); submit.disabled = false; submit.textContent = 'Create account'; live.textContent = 'Username taken.'; return; }
      if(!emailOk){ errors.email.textContent = 'Email already registered.'; setInvalid(fields.email); submit.disabled = false; submit.textContent = 'Create account'; live.textContent = 'Email already registered.'; return; }

      // Example: send form to server (commented)
      /*
      const payload = {
        username: fields.username.value.trim(),
        email: fields.email.value.trim(),
        password: fields.password.value, // send securely (HTTPS) and hash on server
        phone: fields.phone.value.trim()
      };
      const res = await fetch('/api/signup', {method:'POST', headers:{'content-type':'application/json'}, body: JSON.stringify(payload)});
      const data = await res.json();
      if(!res.ok){ handle server errors... }
      */

      // Simulate success
      setTimeout(() => {
        result.textContent = 'Account created! Please check your email to verify.';
        live.textContent = 'Account created.';
        submit.textContent = 'Done';
        // optionally clear inputs:
        // form.reset();
        submit.disabled = true;
      }, 700);
    });

    // initial check
    updateSubmit();
  </script>
</body>
</html>

