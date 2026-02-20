The Easy Part
Instant Professionalism: By using Bootstrap's pre-made classes like rounded-pill and shadow-sm, I was able to give my buttons and containers a polished look immediately without writing complex CSS.
 Instead of coding a navigation bar from scratch, I used the Bootstrap CDN to pull in a high-quality framework with a single link.

 Difficult Part
 Getting SASS variables to override Bootstrap's default blue required learning about CSS Specificity and using !important to ensure my pink brand colors took priority.
 Managing Variables: While SASS variables like $primary are powerful, I had to ensure my logic for .nav-link didn't clash with my .btn logic, leading to some trial and error with how buttons hovered compared to text links.

In the end, I found that SASS provided the identity, while Bootstrap provided the bones.
I successfully "hijacked" a global framework to make it reflect my personal style, a hot pink brand that feels modern and unique.
This assignment taught me that being a developer isn't just about writing code, it's about troubleshooting the tools (SASS) so they play nicely with the design (Bootstrap).