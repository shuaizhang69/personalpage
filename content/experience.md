---
title: 'Experience'
date: 2023-10-24
type: landing

design:
  spacing: '5rem'

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: resume-experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false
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
        .award-name { color: var(--color-gray-800, #1f2937); line-height: 1.5; }
        .dark .award-name { color: var(--color-gray-200, #e5e7eb); }
        .award-org { color: var(--color-gray-500, #6b7280); font-size: 0.82rem; margin-left: 0.25rem; }
        </style>

        ## 🏆 Honors & Awards

        <ul class="awards-list">
          <li><span class="award-year">2026</span><span class="award-name">Grand Prize, LoD2 Building Reconstruction Track<span class="award-org"> · 10th National LiDAR Conference</span></span></li>
          <li><span class="award-year">2026</span><span class="award-name">Outstanding Poster Award, 4th Songshan Remote Sensing Forum<span class="award-org"> · National Doctoral Academic Forum in Surveying, Mapping and Remote Sensing</span></span></li>
          <li><span class="award-year">2025</span><span class="award-name">Second Prize, Railway Point Cloud Semantic Segmentation Track<span class="award-org"> · 9th National LiDAR Conference</span></span></li>
          <li><span class="award-year">2024</span><span class="award-name">Outstanding Master's Thesis<span class="award-org"> · Sun Yat-sen University</span></span></li>
          <li><span class="award-year">2023</span><span class="award-name">Grand Prize, Fine-Grained Roadside Tree Extraction Track<span class="award-org"> · 7th National LiDAR Conference</span></span></li>
          <li><span class="award-year">2021–23</span><span class="award-name">First-Class Scholarships (3 consecutive years)<span class="award-org"> · Sun Yat-sen University</span></span></li>
          <li><span class="award-year">2021</span><span class="award-name">Outstanding Graduate<span class="award-org"> · Shandong University of Science and Technology</span></span></li>
        </ul>
    design:
      columns: '1'
---
