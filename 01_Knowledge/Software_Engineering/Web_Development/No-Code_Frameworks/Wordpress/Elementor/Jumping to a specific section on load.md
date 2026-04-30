---
aliases: 174a0ed3-f464-416d-8ae1-8827922aa23d
modified: 2026-02-17 11:15:15
---
Since you're already using Elementor's Scroll Snap feature, you can achieve the desired effect **without custom code** by combining the Elementor settings and a small adjustment to the URL.

### Using Elementor's Built-In Scroll Snap

You can make the page load directly to a specific section by using **anchors or IDs**. Here's how:

1. **Assign an Anchor or ID to the Section**
    
    - Go to the section you want the page to scroll to in Elementor.
    - Under the **Advanced** tab, locate the **CSS ID** field.
    - Assign a unique ID to the section (e.g., `target-section`).
2. **Add the ID to Your Page URL**
    
    - After publishing your page, append the section's ID to the page URL using a hash (`#`).
    - For example:
        
        bash
        
        Copy code
        
        `https://yourwebsite.com/page-name#target-section`
        
    
    When the page loads with this URL, the browser will automatically jump to the specified section.