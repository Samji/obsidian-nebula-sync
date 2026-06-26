<style>
  .me-wrap { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; padding: 1.25rem 0; }
  .me-wrap h2 { font-size: 16px; font-weight: 500; margin-bottom: 4px; color: inherit; border: none; padding: 0; }
  .me-subtitle { font-size: 13px; color: #888780; margin-bottom: 1.5rem; }
  .me-hint { font-size: 12px; color: #888780; font-style: italic; margin-bottom: 1rem; }
  .me-pills { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 1rem; }
  .me-pill {
    display: inline-block; padding: 3px 12px; border-radius: 999px;
    font-size: 13px; font-weight: 500; cursor: pointer;
    border: 1.5px solid rgba(0,0,0,0.22); background: rgba(0,0,0,0.04);
    color: inherit; transition: all 0.15s ease; user-select: none;
  }
  .me-pill:hover, .me-pill.me-active { background: #CECBF6; color: #26215C; border-color: #AFA9EC; }
  .me-def {
    font-size: 13px; line-height: 1.6;
    border-left: 3px solid #AFA9EC; padding: 8px 12px;
    border-radius: 0 8px 8px 0; background: rgba(0,0,0,0.04);
    margin-bottom: 1.5rem; min-height: 38px; transition: opacity 0.2s;
    color: #5f5e5a;
  }
  .me-label {
    font-size: 11px; font-weight: 500; letter-spacing: 0.06em;
    text-transform: uppercase; color: #888780; margin-bottom: 8px;
  }
  .me-code {
    font-family: 'Fira Code', 'Cascadia Code', 'Consolas', monospace;
    font-size: 13px; line-height: 1.9;
    background: rgba(0,0,0,0.04); border: 0.5px solid rgba(0,0,0,0.1);
    border-radius: 12px; padding: 1rem 1.25rem; margin-bottom: 1.25rem;
  }
  .me-tok { transition: opacity 0.2s ease, background 0.2s ease; border-radius: 3px; padding: 0 2px; }
  .me-dim { opacity: 0.15; }
  .me-hi { background: #CECBF6; color: #26215C; opacity: 1; border-radius: 3px; padding: 1px 4px; }
  .me-muted { color: #888780; }
</style>

<div class="me-wrap">
  <h2>Methods</h2>
  <p class="me-subtitle">boot.dev — Object Oriented Programming</p>
  <p class="me-hint">Hover a concept to see it highlighted in the code</p>

  <div class="me-pills">
    <span class="me-pill" data-mc="tied-to-class">tied to a class</span>
    <span class="me-pill" data-mc="access-props">access to properties</span>
    <span class="me-pill" data-mc="defined-within">defined within class</span>
    <span class="me-pill" data-mc="dot-notation">dot notation</span>
    <span class="me-pill" data-mc="mutate">mutate properties</span>
    <span class="me-pill" data-mc="getter">getter — returns value</span>
  </div>

  <div id="me-def" class="me-def" style="opacity:0.4;">← hover a concept above</div>

  <p class="me-label">Basic method example</p>
  <div class="me-code">
    <div><span class="me-tok" data-mg="tied-to-class defined-within">class Soldier:</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props">health: int = 5</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="tied-to-class defined-within">def take_damage(self, damage: int) -&gt; None:</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props mutate">self.health -= damage</span></div>
  </div>

  <div class="me-code">
    <div><span class="me-tok" data-mg="tied-to-class">soldier_one = Soldier()</span></div>
    <div><span class="me-tok" data-mg="dot-notation mutate">soldier_one.take_damage(2)</span></div>
  </div>

  <p class="me-label">Getter method example</p>
  <div class="me-code">
    <div><span class="me-tok" data-mg="tied-to-class defined-within">class Soldier:</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props">armor: int = 2</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props">num_weapons: int = 2</span></div>
    <div>&nbsp;</div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="tied-to-class defined-within getter">def get_speed(self) -&gt; int:</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="getter">speed = 10</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props getter">speed -= self.armor</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="access-props getter">speed -= self.num_weapons</span></div>
    <div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="me-tok" data-mg="getter">return speed</span></div>
  </div>

  <div class="me-code">
    <div><span class="me-tok" data-mg="tied-to-class">soldier_one = Soldier()</span></div>
    <div><span class="me-tok" data-mg="dot-notation getter">print(soldier_one.get_speed())</span></div>
    <div class="me-muted"># prints "6"</div>
  </div>
</div>

<script>
(function() {
  const defs = {
    "tied-to-class": "A method belongs to a class — it only exists as part of one. You can't call <code>take_damage()</code> in isolation; it lives on <code>Soldier</code>.",
    "access-props": "<code>self.health</code>, <code>self.armor</code> — via <code>self</code>, a method can read and write any property the object holds.",
    "defined-within": "The <code>def</code> sits inside the class block, indented under it. That indentation is what makes it a method, not a standalone function.",
    "dot-notation": "<code>soldier_one.take_damage(2)</code> — you call a method by writing the object, a dot, then the method name. The object before the dot is passed in as <code>self</code>.",
    "mutate": "Instead of returning a new value, this method updates <code>self.health</code> directly. The object changes in place — no return needed.",
    "getter": "<code>get_speed()</code> calculates a value from the object's properties and returns it. It doesn't change anything — it just reads and computes."
  };

  let active = null;
  const pills = document.querySelectorAll('.me-pill');
  const tokens = document.querySelectorAll('.me-tok');
  const defBox = document.getElementById('me-def');

  function activate(concept) {
    active = concept;
    pills.forEach(p => p.classList.toggle('me-active', p.dataset.mc === concept));
    tokens.forEach(t => {
      const groups = (t.dataset.mg || '').split(' ');
      if (groups.includes(concept)) {
        t.classList.add('me-hi'); t.classList.remove('me-dim');
      } else {
        t.classList.add('me-dim'); t.classList.remove('me-hi');
      }
    });
    defBox.innerHTML = defs[concept] || '';
    defBox.style.opacity = '1';
  }

  function deactivate() {
    active = null;
    pills.forEach(p => p.classList.remove('me-active'));
    tokens.forEach(t => { t.classList.remove('me-hi', 'me-dim'); });
    defBox.innerHTML = '← hover a concept above';
    defBox.style.opacity = '0.4';
  }

  pills.forEach(pill => {
    pill.addEventListener('mouseenter', () => activate(pill.dataset.mc));
    pill.addEventListener('mouseleave', deactivate);
    pill.addEventListener('click', () => {
      active === pill.dataset.mc ? deactivate() : activate(pill.dataset.mc);
    });
  });
})();
</script>