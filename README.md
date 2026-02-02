🚀 Scroll Animations Using Pure CSS
A modern, experimental landing page demonstrating scroll-driven animations using only CSS —
no JavaScript, no libraries, no hacks.

This project explores the CSS Scroll-Driven Animations API using:

animation-timeline: view();
to trigger smooth, high-performance animations as elements enter the viewport.

👉 Live Demo:
👉 Source Code:

❓ Why This Project Exists
Most scroll animation projects rely on:
JavaScript observers
Heavy animation libraries
Performance-killing scroll listeners
This project intentionally avoids all of that.

🎯 Goal:
Prove that modern CSS alone is now powerful enough to handle scroll-based animations cleanly, declaratively, and efficiently.

If you’re still using JavaScript for basic scroll reveals in 2025 — you’re behind.

🧠 Core Concepts Demonstrated
1️⃣ Scroll-Driven Animations (No JavaScript)
Uses the CSS View Timeline API:

animation-timeline: view();
animation-range: entry 10% cover 70vh;

Animations are triggered natively by the browser, not by JavaScript.

2️⃣ Animation Patterns Used
Fade & Slide Up
Scale-In Reveal
Grow From Center
Staggered Section Entry
Hover effects layered on scroll animations

All animations are:
✅ GPU-friendly
✅ Declarative
✅ Easy to tweak

@keyframes comeUp {
  from {
    opacity: 0;
    transform: translateY(100%) scale(0.5);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes growCenter {
  from {
    opacity: 0;
    scale: 0;
  }
  to {
    opacity: 1;
    scale: 1;
  }
}
Animations are reused across sections for consistency
(not random one-off effects — a common mistake).

🧩 Sections Animated on Scroll
Hero content entrance
Stats grid reveal
Card-based sections
Split image/text layouts
Image hover + scroll combinations
Quotes and typography reveals

Every major section responds to scroll — without a single line of JavaScript.

🛠 Tech Stack
HTML5
CSS3
Scroll-Driven Animations API
View Timelines
Keyframes
CSS Variables

Custom Scrollbar Styling

❌ No JavaScript
❌ No frameworks

If you’re looking for React here, you missed the point.
