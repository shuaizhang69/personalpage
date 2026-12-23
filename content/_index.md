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
        url: uploads/Shuai_Zhang_CV_2026-12.pdf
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
  - block: news
    id: news
    content:
      title: News
      # 日期使用 YYYY-MM-DD，正文支持 Markdown 链接，会刊名称加粗。
      items:
        - date: "2026-12-16"
          text: "[CityGRASP](/publications/conference-paper/citygrasp-iclr-2027/), [PanoDPG](/publications/conference-paper/panodpg-iclr-2027/) and [VibeArena](/publications/conference-paper/vibearena-iclr-2027/) were accepted to **ICLR 2027**."
        - date: "2026-12-08"
          text: "I attended **NeurIPS 2026** in Sydney, Australia, where our team presented [CitySTAR](/publications/conference-paper/citystar-neurips-2026/) and [GeoPano](/publications/conference-paper/geopano-neurips-2026/) as posters."
        - date: "2026-11-30"
          text: "[FlexPT](/publications/conference-paper/flexpt-aaai-2027/) was accepted to **AAAI 2027**."
        - date: "2026-11-30"
          text: "[SkyAnchor](/publications/conference-paper/skyanchor-sa-2026/) appeared in the **SIGGRAPH Asia 2026** conference proceedings."
        - date: "2026-11-01"
          text: "I won the [Grand Prize](#awards) in the LoD2 Building Reconstruction Track at the **10th National LiDAR Conference**."
        - date: "2026-09-24"
          text: "[CitySTAR](/publications/conference-paper/citystar-neurips-2026/) and [GeoPano](/publications/conference-paper/geopano-neurips-2026/) were accepted to **NeurIPS 2026**."
        - date: "2026-08-01"
          text: '[GaiaAgent](/publications/journal-article/urbanchange-isprs-2026/ "Towards Comprehensive Multi-Task Land Cover Change Detection Leveraging Vision-Language Model and LLM-Driven Agents") was published in the **ISPRS Journal of Photogrammetry and Remote Sensing**.'
        - date: "2026-07-23"
          text: "[GeoOpen3D](/publications/conference-paper/geoopen3d-isprs-2026/) appeared in the **ISPRS Congress 2026** conference proceedings."
        - date: "2026-06-18"
          text: "[SkyLume](/publications/preprint/bsl-eccv-2026/) and [Holo360D](/publications/preprint/holo360d/) were accepted to **ECCV 2026**."
        - date: "2026-05-08"
          text: "[UniD-Shift](/publications/preprint/unid-shift/) was accepted to **CVPR 2026 Findings**."
        - date: "2026-04-26"
          text: "I received an [Outstanding Poster Award](#awards) at the **4th Songshan Remote Sensing Forum** in Zhengzhou, China."
        - date: "2026-03-02"
          text: "[DSTI-Net](/publications/journal-article/dstinet-tgrs-2026/) was published in **IEEE Transactions on Geoscience and Remote Sensing**."
        - date: "2024-06-14"
          text: '[PVCFormer](/publications/journal-article/pvcp-jag-2024/ "Point and Voxel Cross Perception with Lightweight Cosformer for Large-Scale Point Cloud Semantic Segmentation") was published in the **International Journal of Applied Earth Observation and Geoinformation (JAG)**.'
        - date: "2024-05-09"
          text: "[Chat3D](/publications/journal-article/chat3d-isprs-2024/) was published in the **ISPRS Journal of Photogrammetry and Remote Sensing**."
        - date: "2024-03-18"
          text: "[SPTNet](/publications/journal-article/sptnet-tgrs-2024/) was published in **IEEE Transactions on Geoscience and Remote Sensing**."
  - block: markdown
    id: papers
    content:
      title: ''
      text: |-
        <style>
        .pub-heading, .pub-directory {
          display: flex;
          align-items: center;
          flex-wrap: wrap;
          gap: 0.75rem 1rem;
        }
        .pub-heading {
          justify-content: space-between;
          padding-top: 1rem;
          margin-bottom: 2.5rem;
        }
        #papers .pub-heading h2 { margin: 0 !important; }
        .pub-directory { font-size: 1rem; }
        .pub-directory a, .pub-all-link {
          display: inline-flex;
          align-items: center;
          justify-content: center;
          gap: 0.5rem;
          font-weight: 600;
          line-height: 1.4;
          text-decoration: none;
          white-space: nowrap;
          border-radius: 0.65rem;
        }
        .pub-directory a {
          padding: 0.8rem 1.25rem;
          color: white;
          background: var(--color-primary-600, #4f46e5);
          box-shadow: 0 3px 8px rgb(0 0 0 / 12%);
        }
        .pub-directory a:hover { background: var(--color-primary-700, #4338ca); }
        .pub-directory a:focus-visible, .pub-all-link:focus-visible {
          outline: 3px solid var(--color-primary-400);
          outline-offset: 3px;
        }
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
          flex: 0 0 max(260px, 27.5%);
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
        .pub-card-img { width: 100%; aspect-ratio: 2 / 1; margin: 0; object-fit: contain; display: block; background: white; }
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
          gap: 0.75rem;
          margin-bottom: 0.9rem;
          border-bottom: 2px solid var(--color-primary-200, #bfdbfe);
          padding-bottom: 0.5rem;
        }
        .dark .pub-section-header { border-color: var(--color-primary-800, #1e3a8a); }
        .pub-all-link {
          min-height: 2.25rem;
          padding: 0.375rem 0.875rem;
          font-size: 0.9rem;
          color: var(--color-primary-700, #4338ca);
          background: var(--color-primary-50, #eef2ff);
          border: 1px solid var(--color-primary-200, #c7d2fe);
        }
        .dark .pub-all-link {
          color: var(--color-primary-200);
          background: var(--color-primary-950);
          border-color: var(--color-primary-700);
        }
        .pub-all-link:hover { border-color: currentColor; }
        .pub-actions {
          display: flex;
          align-items: center;
          gap: 0.5rem;
          white-space: nowrap;
        }
        .pub-actions .pub-all-link { margin-right: 0.5rem; }
        .pub-actions button {
          display: grid;
          place-items: center;
          width: 2.25rem;
          height: 2.25rem;
          border: 1px solid var(--color-primary-300, #93c5fd);
          border-radius: 50%;
          font-size: 1.25rem;
          line-height: 1;
          cursor: pointer;
        }
        .pub-actions button:disabled { opacity: 0.35; cursor: default; }
        .pub-actions button:enabled:hover { background: var(--color-primary-600, #2563eb); color: white; }
        @media (max-width: 48rem) {
          .pub-heading { align-items: flex-start; flex-direction: column; margin-bottom: 1.75rem; }
          .pub-directory { gap: 0.5rem 1rem; font-size: 0.95rem; }
          .pub-section-header { flex-direction: column; gap: 0; }
          .pub-actions { align-self: flex-end; }
        }
        </style>

        <div class="pub-heading">
          <h2 id="publications">Publications</h2>
          <div class="pub-directory">
            <span>Looking for more papers?</span>
            <a href="/publications/">View all publications <span aria-hidden="true">→</span></a>
          </div>
        </div>

        <div class="pub-section" id="3d-point-cloud-representation--semantic-understanding">
        <div class="pub-section-header">
          <div>
            <div class="pub-section-title">🧊 3D Point Cloud Representation &amp; Semantic Understanding</div>
            <div class="pub-section-subtitle">Open-vocabulary segmentation · point cloud learning · training-free paradigms</div>
          </div>
          <a class="pub-all-link" href="/publications/" aria-label="View all publications">View all →</a>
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
          <a class="pub-all-link" href="/publications/" aria-label="View all publications">View all →</a>
        </div>
        <div class="pub-scroll">

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/citygrasp-iclr-2027/featured.jpg" alt="CityGRASP" loading="lazy">
          <div class="pub-card-body">
            <div class="pub-card-venue">ICLR 2027</div>
            <div class="pub-card-title">CityGRASP: Agent Driven Geo-Reasoning with Adaptive Spatial Programming for Open-Vocabulary Urban 3D Grounding</div>
            <a class="pub-card-link" href="/publications/conference-paper/citygrasp-iclr-2027/">More ↗</a>
          </div>
        </div>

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
          <img class="pub-card-img" src="/publications/journal-article/dstinet-tgrs-2026/featured.png" alt="DSTI-Net" loading="lazy">
          <div class="pub-card-body">
            <div class="pub-card-venue">IEEE TGRS 2026</div>
            <div class="pub-card-title">DSTI-Net: A Dynamic Spatial-Temporal Interaction Network with Semantic Guidance for 2D and 3D Change Detection</div>
            <a class="pub-card-link" href="https://doi.org/10.1109/TGRS.2026.3669158" target="_blank" rel="noopener">DOI ↗</a>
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
          <a class="pub-all-link" href="/publications/" aria-label="View all publications">View all →</a>
        </div>
        <div class="pub-scroll">

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/panodpg-iclr-2027/featured.jpg" alt="PanoDPG" loading="lazy">
          <div class="pub-card-body">
            <div class="pub-card-venue">ICLR 2027</div>
            <div class="pub-card-title">PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction</div>
            <a class="pub-card-link" href="/publications/conference-paper/panodpg-iclr-2027/">More ↗</a>
          </div>
        </div>

        <div class="pub-card">
          <img class="pub-card-img" src="/publications/conference-paper/vibearena-iclr-2027/featured.jpg" alt="VibeArena" loading="lazy">
          <div class="pub-card-body">
            <div class="pub-card-venue">ICLR 2027</div>
            <div class="pub-card-title">VibeArena: Self-Evolving Executable Worlds for Embodied Agents</div>
            <a class="pub-card-link" href="/publications/conference-paper/vibearena-iclr-2027/">More ↗</a>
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
          <img class="pub-card-img" src="/publications/conference-paper/geopano-neurips-2026/featured.png" alt="GeoPano" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">NeurIPS 2026</div>
            <div class="pub-card-title">GeoPano: Towards Geometrically Accurate Panoramic 3D Reconstruction from a Single Panorama</div>
            <a class="pub-card-link" href="/publications/conference-paper/geopano-neurips-2026/" rel="noopener">More ↗</a>
          </div>
        </div>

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
          <img class="pub-card-img" src="/publications/preprint/holo360d/featured.png" alt="Holo360D" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="pub-card-img-placeholder" style="display:none"></div>
          <div class="pub-card-body">
            <div class="pub-card-venue">ECCV 2026</div>
            <div class="pub-card-title">Holo360D: A Large-Scale Real-World Dataset with Continuous Trajectories for Advancing Panoramic 3D Reconstruction</div>
            <a class="pub-card-link" href="https://arxiv.org/pdf/2604.22482" target="_blank" rel="noopener">PDF ↗</a>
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
  - block: markdown
    id: awards
    content:
      title: ''
      text: |-
        <div class="scroll-heading">
          <h2 id="honors--awards">Honors &amp; Awards</h2>
          <button type="button" class="scroll-toggle" aria-controls="awards-list" hidden></button>
        </div>

        <ul id="awards-list" class="awards-list scroll-list" role="list" tabindex="0" aria-labelledby="honors--awards">
          <li>
            <span class="award-year">2026</span>
            <span class="award-name">Grand Prize, LoD2 Building Reconstruction Track</span>
            <span class="award-org">Point Cloud Data Processing Competition, 10th National LiDAR Conference</span>
          </li>
          <li>
            <span class="award-year">2026</span>
            <span class="award-name">Outstanding Poster Award, 4th Songshan Remote Sensing Forum</span>
            <span class="award-org">2026 National Doctoral Academic Forum in Surveying, Mapping and Remote Sensing</span>
          </li>
          <li>
            <span class="award-year">2025</span>
            <span class="award-name">Second Prize, Railway Point Cloud Semantic Segmentation Track</span>
            <span class="award-org">Point Cloud Data Processing Competition, 9th National LiDAR Conference</span>
          </li>
          <li>
            <span class="award-year">2024</span>
            <span class="award-name">Outstanding Master's Thesis</span>
            <span class="award-org">Sun Yat-sen University</span>
          </li>
          <li>
            <span class="award-year">2023</span>
            <span class="award-name">Grand Prize, Fine-Grained Roadside Tree Extraction Track</span>
            <span class="award-org">Data Processing Competition, 7th National LiDAR Conference</span>
          </li>
          <li>
            <span class="award-year">2021–23</span>
            <span class="award-name">First-Class Scholarships (3 consecutive years)</span>
            <span class="award-org">Sun Yat-sen University</span>
          </li>
          <li>
            <span class="award-year">2021</span>
            <span class="award-name">Outstanding Graduate</span>
            <span class="award-org">Shandong University of Science and Technology</span>
          </li>
        </ul>
    design:
      columns: '1'
  - block: markdown
    id: service
    content:
      text: |-
        ## Academic Service

        <dl class="reviewer-list">
          <div>
            <dt>Journal Reviewer</dt>
            <dd>ISPRS&nbsp;J, IEEE&nbsp;TGRS, IEEE&nbsp;TITS, JAG, Journal of Remote Sensing, Remote Sensing, The Photogrammetric Record</dd>
          </div>
          <div>
            <dt>Conference Reviewer</dt>
            <dd>CVPR, NeurIPS, ICLR</dd>
          </div>
        </dl>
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
