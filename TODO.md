# TODO List - Navbar Update Task

## Task
Update all HTML files to make the "Services" navbar link clickable while keeping the dropdown working on hover.
Update all HTML files to have consistent navbar with proper links.

## Files Updated
- [x] Prime Agrisol/home_prime_agrisol/code.html - Changed Services button to link
- [x] drip_accessories_products.html - Updated navbar with proper links
- [x] automation_controllers_products.html - Updated navbar with proper links

## Files to Update
- [ ] about_us.html
- [ ] blog.html
- [ ] contact_us.html
- [ ] design_consultancy_services.html
- [ ] faqs.html
- [ ] filtration_fertigation_products.html
- [ ] home.html
- [ ] irrigation_kits_products.html
- [ ] irrigation_services.html
- [ ] landscape_products.html
- [ ] landscape_services.html
- [ ] pumps_products.html
- [ ] services.html
- [ ] solar_services.html
- [ ] sprinkler_lawn_products.html
- [ ] valves_monitoring_products.html
- [ ] products.html

## Update Pattern
The new navbar structure should be:
```html
<!-- TopAppBar Navigation -->
<header class="bg-white/95 backdrop-blur-md text-green-700 font-['Work_Sans'] tracking-tight docked full-width top-0 sticky z-50 border-b border-slate-100 shadow-sm shadow-green-900/5">
<nav class="max-w-7xl mx-auto flex items-center justify-between px-8 py-4">
<!-- Brand -->
<div class="flex items-center gap-2">
<img class="h-10 w-auto flex-shrink-0" src="assets/image.png" alt="Prime Agrisol Logo">
<span class="text-2xl font-bold text-green-800">Prime Agrisol</span>
</div>
<!-- Desktop Nav -->
<div class="hidden md:flex items-center gap-8">
<a class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300" href="home.html">Home</a>
<a class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300" href="about_us.html">About Us</a>
<div class="relative group">
<a href="services.html" class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300 flex items-center gap-1">
Services <span class="material-symbols-outlined text-sm" data-icon="expand_more">expand_more</span>
</a>
<!-- Dropdown Services -->
<div class="absolute top-full left-0 w-64 bg-white shadow-xl opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-300 border border-slate-100 z-50">
<div class="p-2 flex flex-col">
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="irrigation_services.html">Irrigation Design &amp; Installation</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="landscape_services.html">Landscape Design &amp; Installation</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="solar_services.html">Smart Solar Solutions</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="design_consultancy_services.html">Design Consultancy</a>
</div>
</div>
</div>
<div class="relative group">
<a href="products.html" class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300 flex items-center gap-1">
Products <span class="material-symbols-outlined text-sm" data-icon="expand_more">expand_more</span>
</a>
<!-- Dropdown Products -->
<div class="absolute top-full left-0 w-64 bg-white shadow-xl opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-300 border border-slate-100 z-50">
<div class="p-2 flex flex-col">
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="irrigation_kits_products.html">Irrigation Kits</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="drip_accessories_products.html">Drip Irrigation Accessories</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="sprinkler_lawn_products.html">Sprinkler &amp; Lawn Irrigation</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="filtration_fertigation_products.html">Filteration &amp; Fertigation</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="valves_monitoring_products.html">Valves &amp; Monitoring</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="automation_controllers_products.html">Automation &amp; Controllers</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="landscape_products.html">Landscape &amp; Garden Products</a>
<a class="px-4 py-3 hover:bg-green-50 text-slate-700 text-sm" href="pumps_products.html">Pumps</a>
</div>
</div>
</div>
<a class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300" href="blog.html">Blog</a>
<a class="text-slate-600 font-medium hover:text-green-600 transition-colors duration-300" href="faqs.html">FAQ</a>
<a class="bg-primary text-white px-6 py-2 rounded-full font-bold transition-all hover:bg-primary-container" href="contact_us.html">Contact</a>
</div>
<!-- Mobile Trigger -->
<button class="md:hidden text-primary">
<span class="material-symbols-outlined text-3xl" data-icon="menu">menu</span>
</button>
</nav>
</header>
```

## Notes
- The Services link should navigate to services.html
- The Products link should navigate to products.html  
- Dropdowns should appear on hover (via group-hover CSS classes from Tailwind)
- Active page should have border styling (border-b-2 border-green-700)
