---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing - 增加区块间距让页面更舒展
  spacing: '8rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/Shuai_Zhang_CV.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    id: papers
    content:
      title: ''
      text: |-
        <style>
        .pub-section { margin-bottom: 3rem; }
        .pub-section-title {
          font-size: 1.35rem;
          font-weight: 700;
          letter-spacing: -0.01em;
          margin-bottom: 0.4rem;
          display: flex;
          align-items: center;
          gap: 0.5rem;
        }
        .pub-section-subtitle {
          font-size: 0.875rem;
          color: var(--color-gray-500, #6b7280);
          margin-bottom: 1rem;
          padding-left: 0.1rem;
        }
        .pub-scroll {
          display: flex;
          gap: 1rem;
          overflow-x: auto;
          padding-bottom: 0.75rem;
          scroll-snap-type: x mandatory;
          -webkit-overflow-scrolling: touch;
          scrollbar-width: thin;
          scrollbar-color: var(--color-primary-300, #93c5fd) transparent;
        }
        .pub-scroll::-webkit-scrollbar { height: 4px; }
        .pub-scroll::-webkit-scrollbar-track { background: transparent; }
        .pub-scroll::-webkit-scrollbar-thumb { background: var(--color-primary-300, #93c5fd); border-radius: 2px; }
        .pub-card {
          flex: 0 0 260px;
          scroll-snap-align: start;
          background: var(--color-gray-50, #f9fafb);
          border: 1px solid var(--color-gray-200, #e5e7eb);
          border-radius: 0.75rem;
          overflow: hidden;
          display: flex;
          flex-direction: column;
          transition: box-shadow 0.18s ease, transform 0.18s ease;
        }
        .dark .pub-card {
          background: var(--color-gray-800, #1f2937);
          border-color: var(--color-gray-700, #374151);
        }
        .pub-card:hover { box-shadow: 0 8px 24px rgba(0,0,0,0.10); transform: translateY(-2px); }
        .pub-card-img { width: 100%; height: 140px; object-fit: cover; display: block; background: var(--color-gray-200, #e5e7eb); }
        .pub-card-img-placeholder { width: 100%; height: 140px; background: linear-gradient(135deg, var(--color-primary-100,#dbeafe) 0%, var(--color-primary-200,#bfdbfe) 100%); display: flex; align-items: center; justify-content: center; }
        .dark .pub-card-img-placeholder { background: linear-gradient(135deg, #1e3a5f 0%, #1e3a8a 100%); }
        .pub-card-body { padding: 0.85rem 1rem 1rem; display: flex; flex-direction: column; flex: 1; }
        .pub-card-venue {
          font-size: 0.7rem;
          font-weight: 600;
          text-transform: uppercase;
          letter-spacing: 0.06em;
          color: var(--color-primary-600, #2563eb);
          margin-bottom: 0.35rem;
        }
        .dark .pub-card-venue { color: var(--color-primary-400, #60a5fa); }
        .pub-card-title {
          font-size: 0.82rem;
          font-weight: 600;
          line-height: 1.4;
          color: var(--color-gray-900, #111827);
          margin-bottom: 0.5rem;
          display: -webkit-box;
          -webkit-line-clamp: 3;
          -webkit-box-orient: vertical;
          overflow: hidden;
        }
        .dark .pub-card-title { color: var(--color-gray-100, #f3f4f6); }
        .pub-card-authors {
          font-size: 0.72rem;
          color: var(--color-gray-500, #6b7280);
          line-height: 1.4;
          display: -webkit-box;
          -webkit-line-clamp: 2;
          -webkit-box-orient: vertical;
          overflow: hidden;
          margin-bottom: auto;
          padding-bottom: 0.6rem;
        }
        .dark .pub-card-authors { color: var(--color-gray-400, #9ca3af); }
        .pub-card-link {
          font-size: 0.72rem;
          font-weight: 600;
          color: var(--color-primary-600, #2563eb);
          text-decoration: none;
          display: inline-flex;
          align-items: center;
          gap: 0.2rem;
          margin-top: 0.4rem;
        }
        .dark .pub-card-link { color: var(--color-primary-400, #60a5fa); }
        .pub-card-link:hover { text-decoration: underline; }
        .pub-section-header {
          display: flex;
          align-items: baseline;
          justify-content: space-between;
          margin-bottom: 0.9rem;
          border-bottom: 2px solid var(--color-primary-200, #bfdbfe);
          padding-bottom: 0.5rem;
        }
        .dark .pub-section-header { border-color: var(--color-primary-800, #1e3a8a); }
        .pub-all-link {
          font-size: 0.78rem;
          color: var(--color-primary-600, #2563eb);
          text-decoration: none;
          font-weight: 500;
        }
        .dark .pub-all-link { color: var(--color-primary-400, #60a5fa); }
        .pub-all-link:hover { text-decoration: underline; }
        </style>

        ## Publications

        <div class="pub-section" id="3d-point-cloud-representation--semantic-understanding">
        <div class="pub-section-header">
          <div>
            <div class="pub-section-title">🧊 3D Point Cloud Representation &amp; Semantic Understanding</div>
            <div class="pub-section-subtitle">Open-vocabulary segmentation · point cloud learning · training-free paradigms</div>
          </div>
          <a class="pub-all-link" href="/publications/">All →</a>
        </div>
        <div class="pub-scroll">

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/flexpt-aaai-2027/featured.png" alt="FlexPT" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">AAAI 2027</div>
            <div class="pub-card-title">FlexPT: Learning Flexible Point Transformers with FlexBuckets</div>
            <a class="pub-card-link" href="/publications/conference-paper/flexpt-aaai-2027/" rel="noopener">More ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/preprint/unid-shift/featured.png" alt="UniD-Shift" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">CVPR Findings 2026</div>
            <div class="pub-card-title">UniD-Shift: Unified Semantic Segmentation via Interpretable Shared–Private Multimodal Decomposition</div>
            <a class="pub-card-link" href="https://arxiv.org/pdf/2605.07356" target="_blank" rel="noopener">PDF ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/journal-article/pvcp-jag-2024/featured.png" alt="PVCP" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">JAG 2024</div>
            <div class="pub-card-title">Point and Voxel Cross Perception with Lightweight Cosformer for Large-Scale Point Cloud Semantic Segmentation</div>
            <a class="pub-card-link" href="https://doi.org/10.1016/j.jag.2024.103951" target="_blank" rel="noopener">DOI ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/journal-article/sptnet-tgrs-2024/featured.png" alt="SPTNet" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">IEEE TGRS 2024</div>
            <div class="pub-card-title">SPTNet: Sparse Convolution and Transformer Network for Woody and Foliage Components Separation From Point Clouds</div>
            <a class="pub-card-link" href="https://doi.org/10.1109/TGRS.2024.3376454" target="_blank" rel="noopener">DOI ↗</a>
          </div>
        </div>

        </div>
        </div>

        <div class="pub-section" id="multimodal-spatial-reasoning--urban-intelligence">
        <div class="pub-section-header">
          <div>
            <div class="pub-section-title">🏙️ Multimodal Spatial Reasoning &amp; Urban Intelligence</div>
            <div class="pub-section-subtitle">3D grounding · scene graphs · vision-language models · urban agents</div>
          </div>
          <a class="pub-all-link" href="/publications/">All →</a>
        </div>
        <div class="pub-scroll">

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/citystar-neurips-2026/featured.png" alt="CitySTAR" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">NeurIPS 2026</div>
            <div class="pub-card-title">CitySTAR: Agent-Driven Structured and Topology-Aware Reasoning for Open-Vocabulary Urban 3D Grounding</div>
            <a class="pub-card-link" href="https://arxiv.org/pdf/2609.19911" target="_blank" rel="noopener">PDF ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/journal-article/gaiaagent-isprs-2026/featured.png" alt="GaiaAgent" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">ISPRS J. 2026</div>
            <div class="pub-card-title">Towards Comprehensive Multi-Task Land Cover Change Detection Leveraging Vision-Language Model and LLM-Driven Agents</div>
            <a class="pub-card-link" href="https://doi.org/10.1016/j.isprsjprs.2026.05.025" target="_blank" rel="noopener">DOI ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/journal-article/chat3d-isprs-2024/featured.png" alt="Chat3D" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">ISPRS J. 2024</div>
            <div class="pub-card-title">Chat3D: Interactive Understanding 3D Scene-Level Point Clouds by Chatting with Foundation Model for Urban Ecological Construction</div>
            <a class="pub-card-link" href="https://doi.org/10.1016/j.isprsjprs.2024.04.024" target="_blank" rel="noopener">DOI ↗</a>
          </div>
        </div>

        </div>
        </div>

        <div class="pub-section" id="3d-reconstruction--scene-modeling">
        <div class="pub-section-header">
          <div>
            <div class="pub-section-title">🌐 3D Reconstruction &amp; Scene Modeling</div>
            <div class="pub-section-subtitle">Panoramic reconstruction · aerial benchmarks · Gaussian splatting · scene datasets</div>
          </div>
          <a class="pub-all-link" href="/publications/">All →</a>
        </div>
        <div class="pub-scroll">

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/preprint/bsl-eccv-2026/featured.png" alt="SkyLume" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">ECCV 2026</div>
            <div class="pub-card-title">SkyLume: A Large-Scale Multi-Illumination Aerial Benchmark for Urban Scene Reconstruction and Beyond</div>
            <a class="pub-card-link" href="https://arxiv.org/pdf/2512.14200" target="_blank" rel="noopener">PDF ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/skyanchor-sa-2026/featured.png" alt="SkyAnchor" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">SIGGRAPH Asia 2026</div>
            <div class="pub-card-title">SkyAnchor: Updating Metric-scale Aerial 3D Gaussian Scenes from Unposed Ground-View Sequences</div>
            <a class="pub-card-link" href="/publications/conference-paper/skyanchor-sa-2026/" rel="noopener">More ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/preprint/holo360d/featured.png" alt="Holo360D" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">ECCV 2026</div>
            <div class="pub-card-title">Holo360D: A Large-Scale Real-World Dataset with Continuous Trajectories for Advancing Panoramic 3D Reconstruction</div>
            <a class="pub-card-link" href="https://arxiv.org/pdf/2604.22482" target="_blank" rel="noopener">PDF ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/geopano-neurips-2026/featured.png" alt="GeoPano" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">NeurIPS 2026</div>
            <div class="pub-card-title">GeoPano: Towards Geometrically Accurate Panoramic 3D Reconstruction from a Single Panorama</div>
            <a class="pub-card-link" href="/publications/conference-paper/geopano-neurips-2026/" rel="noopener">More ↗</a>
          </div>
        </div>

        </div>
        </div>
    design:
      columns: '1'
  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - events
  #   design:
  #     view: card
  # - block: collection
  #   id: news
  #   content:
  #     title: Recent News
  #     subtitle: ''
  #     text: ''
  #     # Page type to display. E.g. post, talk, publication...
  #     page_type: blog
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 10
  #     # Filter on criteria
  #     filters:
  #       author: ''
  #       category: ''
  #       tag: ''
  #       exclude_featured: false
  #       exclude_future: false
  #       exclude_past: false
  #       publication_type: ''
  #     # Choose how many pages you would like to offset by
  #     offset: 0
  #     # Page order: descending (desc) or ascending (asc) date.
  #     order: desc
  #   design:
  #     # Choose a layout view
  #     view: card
  #     # Reduce spacing
  #     spacing:
  #       padding: [0, 0, 0, 0]
  - block: markdown
    id: awards
    content:
      title: ''
      text: |-
        <style>
        .awards-list { list-style: none; padding: 0; margin: 0; }
        .awards-list li {
          display: flex;
          align-items: baseline;
          gap: 1rem;
          padding: 0.5rem 0;
          border-bottom: 1px solid var(--color-gray-100, #f3f4f6);
          font-size: 0.95rem;
        }
        .dark .awards-list li { border-bottom-color: var(--color-gray-800, #1f2937); }
        .awards-list li:last-child { border-bottom: none; }
        .award-year {
          flex-shrink: 0;
          font-weight: 600;
          color: var(--color-primary-600, #2563eb);
          min-width: 2.8rem;
          font-size: 0.875rem;
        }
        .dark .award-year { color: var(--color-primary-400, #60a5fa); }
        .award-name {
          color: var(--color-gray-800, #1f2937);
          line-height: 1.5;
        }
        .dark .award-name { color: var(--color-gray-200, #e5e7eb); }
        .award-org {
          color: var(--color-gray-500, #6b7280);
          font-size: 0.82rem;
          margin-left: 0.25rem;
        }
        </style>

        ## 🏆 Honors & Awards

        <ul class="awards-list">
          <li>
            <span class="award-year">2026</span>
            <span class="award-name">Grand Prize, LoD2 Building Reconstruction Track<span class="award-org"> · Point Cloud Data Processing Competition, 10th National LiDAR Conference</span></span>
          </li>
          <li>
            <span class="award-year">2026</span>
            <span class="award-name">Outstanding Poster Award, 4th Songshan Remote Sensing Forum<span class="award-org"> · 2026 National Doctoral Academic Forum in Surveying, Mapping and Remote Sensing</span></span>
          </li>
          <li>
            <span class="award-year">2025</span>
            <span class="award-name">Second Prize, Railway Point Cloud Semantic Segmentation Track<span class="award-org"> · Point Cloud Data Processing Competition, 9th National LiDAR Conference</span></span>
          </li>
          <li>
            <span class="award-year">2024</span>
            <span class="award-name">Outstanding Master's Thesis<span class="award-org"> · Sun Yat-sen University</span></span>
          </li>
          <li>
            <span class="award-year">2023</span>
            <span class="award-name">Grand Prize, Fine-Grained Roadside Tree Extraction Track<span class="award-org"> · Data Processing Competition, 7th National LiDAR Conference</span></span>
          </li>
          <li>
            <span class="award-year">2021–23</span>
            <span class="award-name">First-Class Scholarships (3 consecutive years)<span class="award-org"> · Sun Yat-sen University</span></span>
          </li>
          <li>
            <span class="award-year">2021</span>
            <span class="award-name">Outstanding Graduate<span class="award-org"> · Shandong University of Science and Technology</span></span>
          </li>
        </ul>
    design:
      columns: '1'
  - block: cta-card
    demo: true # Only display this section in the HugoBlox Kit demo site
    content:
      title: 👉 Build your own academic website like this
      text: |-
        This site is generated by HugoBlox Kit - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

        <a class="github-button" href="https://github.com/HugoBlox/kit" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/kit on GitHub">Star</a>

        Easily build anything with blocks - no-code required!

        From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
      button:
        text: Get Started
        url: https://hugoblox.com/templates/
    design:
      card:
        # Card background color (CSS class)
        css_class: 'bg-primary-300 dark:bg-primary-700'
        css_style: ''
---
