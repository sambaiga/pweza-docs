:html_theme.sidebar_secondary.remove:
:html_theme.sidebar_primary.remove:
:html_theme.show_prev_next: false

pweza
=====

.. raw:: html

   <section class="pw-landing">
   <div class="pw-hero">
     <div>
       <img src="_static/logo.svg" alt="pweza" class="pw-hero-logo only-light" />
       <img src="_static/logo-dark.svg" alt="pweza" class="pw-hero-logo only-dark" />
       <p class="pw-hero-tagline">
         pweza draws figures, tables and diagrams in one brand. Write a chart once, choose lets-plot,
         plotnine or matplotlib to draw it, and every figure of a report, an article or a post keeps the same
         colours, sizes and rules.
       </p>
       <div class="pw-badges">
         <span class="pw-badge" id="pw-version"></span>
         <span class="pw-badge">Apache 2.0</span>
         <span class="pw-badge">Python 3.12+</span>
       </div>
       <script>
         document.addEventListener('DOMContentLoaded', function () {
           var el = document.getElementById('pw-version');
           if (el && typeof DOCUMENTATION_OPTIONS !== 'undefined') { el.textContent = 'v' + DOCUMENTATION_OPTIONS.VERSION; }
         });
       </script>
       <div class="pw-actions">
         <a class="pw-primary" href="getting-started/quickstart.html">Get started</a>
         <a class="pw-secondary" href="gallery.html">Gallery</a>
       </div>
     </div>
     <div>
       <div class="pw-install"><span class="pw-install-label">Install</span><code>pip install "pweza[all]"</code></div>
       <div class="pw-code"><pre><span class="k">import</span> pweza <span class="k">as</span> pw

   <span class="c"># one style, one engine, set once</span>
   pw.use(<span class="s">"ocean"</span>, backend=<span class="s">"plotnine"</span>)

   <span class="c"># a chart takes a frame and column names</span>
   figure = pw.line(frame, <span class="s">"hour"</span>, <span class="s">"load"</span>,
                    by=<span class="s">"series"</span>, lower=<span class="s">"lower"</span>, upper=<span class="s">"upper"</span>)
   pw.save(figure, <span class="s">"forecast.svg"</span>)</pre></div>
     </div>
   </div>
   </section>

.. grid:: 1 1 3 3
   :gutter: 3
   :class-container: pw-section

   .. grid-item-card:: Three engines, one grammar
      :link: guide/engines
      :link-type: doc

      A chart returns the engine's own figure: a lets-plot plot, a plotnine ``ggplot`` or a matplotlib
      ``Figure``. Switch engine with one argument, an environment variable or ``pw.use``.

   .. grid-item-card:: Colour by role
      :link: guide/style
      :link-type: doc

      Subject, highlight, support, band and the greys name what a colour means. At most four categories, kept
      apart under every kind of colour-vision deficiency.

   .. grid-item-card:: Figures that match
      :link: charts/index
      :link-type: doc

      Line, fan, bar, forest, ridgeline, reliability and more share one contract: a frame, column names, a
      title and a named size such as ``"column"`` or ``"phone"``. Find the chart by the question it answers.

.. toctree::
   :hidden:
   :maxdepth: 2

   getting-started/index
   guide/index
   charts/index
   examples/index
   gallery
   api/index
   changelog
   contributing
