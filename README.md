<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SparklePro Cleaners | Trusted Home & Office Cleaning Services</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            navy: '#0B2545',
                            dark: '#13315C',
                            blue: '#134074',
                            teal: '#00A896',
                            tealLight: '#02C39A',
                            accent: '#F39200',
                            lightBg: '#F8FAFC',
                            cardBg: '#FFFFFF',
                            slate: '#64748B'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FAFCFF;
        }
        h1, h2, h3, .font-heading {
            font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
        }
        .hero-pattern {
            background-color: #0b2545;
            background-image: radial-gradient(#134074 1px, transparent 1px), radial-gradient(#134074 1px, #0b2545 1px);
            background-size: 40px 40px;
            background-position: 0 0, 20px 20px;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.96);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        .badge-glow {
            box-shadow: 0 10px 25px -5px rgba(0, 168, 150, 0.25);
        }
    </style>
</head>
<body class="antialiased selection:bg-brand-teal selection:text-white">
        <!-- Top Utility Announcement & ZIP Checker Bar -->
    <div class="bg-brand-dark text-white text-xs md:text-sm py-2 px-4 border-b border-brand-blue/30">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
            <div class="flex items-center space-x-2">
                <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-brand-teal text-white">
                    <i data-lucide="shield-check" class="w-3.5 h-3.5 mr-1 inline"></i> 24-Hour Clean Guarantee
                </span>
                <span class="hidden md:inline text-slate-300">|</span>
                <span class="text-slate-200 hidden md:inline">Locally owned, bonded & insured cleaning professionals</span>
            </div>
            
  <div class="flex items-center space-x-4">
                <div class="flex items-center text-slate-200">
                    <i data-lucide="map-pin" class="w-3.5 h-3.5 mr-1 text-brand-tealLight"></i>
                    <span id="locationBadge" class="font-medium text-white">Serving Your Neighborhood</span>
                </div>
                <a href="tel:18005557727" class="font-bold text-brand-tealLight hover:text-white flex items-center transition-colors">
                    <i data-lucide="phone-call" class="w-3.5 h-3.5 mr-1"></i> (800) 555-SPARKLE
                </a>
            </div>
        </div>
    </div>
 <!-- Main Navigation Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md shadow-sm border-b border-slate-100 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Brand Logo -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-tr from-brand-navy via-brand-blue to-brand-teal flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
                        <i data-lucide="sparkles" class="w-6 h-6 text-brand-tealLight"></i>
                    </div>
                    <div>
                        <span class="text-2xl font-black tracking-tight text-brand-navy block leading-none font-heading">
                            Sparkle<span class="text-brand-teal">Pro</span>
                        </span>
                        <span class="text-[10px] tracking-widest uppercase font-semibold text-brand-slate block mt-1">
                            Home & Maid Services
                        </span>
                    </div>
                </a>
<!-- Desktop Navigation Links -->
                <nav class="hidden lg:flex items-center space-x-8 text-sm font-semibold text-slate-700">
                    <a href="#services" class="hover:text-brand-teal transition-colors">Services</a>
                    <a href="#calculator" class="hover:text-brand-teal transition-colors">Instant Estimate</a>
                    <a href="#checklist" class="hover:text-brand-teal transition-colors">What We Clean</a>
                    <a href="#guarantee" class="hover:text-brand-teal transition-colors">The Guarantee</a>
                    <a href="#testimonials" class="hover:text-brand-teal transition-colors">Reviews</a>
                    <a href="#faq" class="hover:text-brand-teal transition-colors">FAQ</a>
                </nav>
   <!-- Header Actions -->
                <div class="hidden sm:flex items-center space-x-4">
                    <button onclick="openBookingModal()" class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl font-bold text-sm text-white bg-brand-teal hover:bg-brand-tealLight hover:shadow-lg hover:shadow-brand-teal/20 transition-all active:scale-95">
                        <i data-lucide="calendar-check" class="w-4 h-4 mr-2"></i>
                        Book Service
                    </button>
                </div>
<!-- Mobile menu toggle -->
                <button id="mobileMenuBtn" aria-label="Toggle menu" class="lg:hidden p-2 text-slate-700 hover:text-brand-teal rounded-lg focus:outline-none">
                    <i data-lucide="menu" class="w-7 h-7"></i>
                </button>
            </div>
        </div>
<!-- Mobile Menu Dropdown -->
        <div id="mobileMenu" class="hidden lg:hidden border-t border-slate-100 bg-white px-4 pt-3 pb-6 space-y-3">
            <a href="#services" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">Services</a>
            <a href="#calculator" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">Instant Estimate</a>
            <a href="#checklist" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">What's Included</a>
            <a href="#guarantee" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">Why SparklePro</a>
            <a href="#testimonials" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">Reviews</a>
            <a href="#faq" class="block py-2 text-slate-800 font-medium hover:text-brand-teal" onclick="toggleMobileMenu()">FAQ</a>
            <div class="pt-3 border-t border-slate-100">
                <button onclick="openBookingModal(); toggleMobileMenu()" class="w-full py-3 rounded-xl font-bold text-center text-white bg-brand-teal">
                    Book Clean Now
                </button>
            </div>
        </div>
    </header>
<!-- HERO SECTION WITH INSTANT ESTIMATOR -->
    <section class="relative hero-pattern text-white pt-12 pb-20 md:py-24 overflow-hidden">
        <!-- Ambient decorative blurs -->
        <div class="absolute -top-32 -left-32 w-96 h-96 bg-brand-teal/20 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute top-1/2 -right-32 w-96 h-96 bg-brand-blue/40 rounded-full blur-3xl pointer-events-none"></div>

  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                 <!-- Hero Left Copy -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center px-3 py-1.5 rounded-full bg-white/10 border border-white/20 text-brand-tealLight text-xs md:text-sm font-semibold tracking-wide backdrop-blur-md">
                        <i data-lucide="star" class="w-4 h-4 fill-brand-accent text-brand-accent mr-1.5"></i>
                        Over 120,000+ Sparkling Cleans Completed
                    </div>

                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight font-heading">
                        A Clean You Trust, <br>
                        <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-tealLight to-emerald-300">
                            The Freedom You Deserve.
                        </span>
                    </h1>

                    <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                        Spend more time doing what you love and leave the dusting, scrubbing, and sanitizing to our background-checked, insured cleaning specialists. No long contracts, backed by our 24-hour redo guarantee.
                    </p>

                    <!-- Trust Checklist Bullets -->
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2 text-sm text-slate-200 text-left">
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>No Long Contracts</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>All Supplies Included</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>Insured & Bonded</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>Eco-Friendly Safe</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>Vetted Maid Teams</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-brand-tealLight shrink-0"></i>
                            <span>24-Hour Reclean</span>
                        </div>
                    </div>

                    <!-- Trust Badges Bar -->
                    <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-6 border-t border-white/10">
                        <div class="flex items-center space-x-2">
                            <div class="flex text-amber-400">
                                <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                                <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                                <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                                <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                                <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            </div>
                            <span class="text-xs font-semibold text-slate-200">4.9 / 5.0 (4,200+ Reviews)</span>
                        </div>
                        <span class="text-xs text-slate-400">• Molly Maid Standard of Clean</span>
                    </div>
                </div>

                <!-- Hero Right: Interactive Instant Estimate Calculator Widget -->
                <div class="lg:col-span-5" id="calculator">
                    <div class="glass-card rounded-3xl p-6 sm:p-8 shadow-2xl text-slate-800 border-2 border-brand-teal/20 relative overflow-hidden">
                        
                        <div class="flex items-center justify-between pb-4 border-b border-slate-100 mb-6">
                            <div>
                                <span class="text-xs font-bold uppercase tracking-wider text-brand-teal">Fast & Transparent</span>
                                <h3 class="text-xl font-extrabold text-brand-navy">Instant Price Estimate</h3>
                            </div>
                            <div class="bg-brand-teal/10 p-2.5 rounded-xl text-brand-teal">
                                <i data-lucide="calculator" class="w-6 h-6"></i>
                            </div>
                        </div>

                        <form id="heroEstimateForm" class="space-y-4" onsubmit="event.preventDefault(); openBookingModalWithData();">
                            <!-- ZIP code input -->
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Your ZIP Code</label>
                                <div class="relative">
                                    <input type="text" id="calcZip" value="90210" maxlength="5" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:ring-2 focus:ring-brand-teal focus:border-brand-teal outline-none font-medium text-slate-800 text-sm pl-10" placeholder="e.g. 90210" required>
                                    <i data-lucide="map-pin" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5"></i>
                                </div>
                            </div>

                            <!-- Home Size Grid: Bedrooms & Bathrooms -->
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Bedrooms</label>
                                    <select id="calcBeds" onchange="calculatePrice()" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 focus:ring-2 focus:ring-brand-teal outline-none font-medium text-slate-800 text-sm bg-white">
                                        <option value="1">1 Bedroom</option>
                                        <option value="2">2 Bedrooms</option>
                                        <option value="3" selected>3 Bedrooms</option>
                                        <option value="4">4 Bedrooms</option>
                                        <option value="5">5+ Bedrooms</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Bathrooms</label>
                                    <select id="calcBaths" onchange="calculatePrice()" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 focus:ring-2 focus:ring-brand-teal outline-none font-medium text-slate-800 text-sm bg-white">
                                        <option value="1">1 Bath</option>
                                        <option value="2" selected>2 Baths</option>
                                        <option value="3">3 Baths</option>
                                        <option value="4">4+ Baths</option>
                                    </select>
                                </div>
                            </div>

                            <!-- Service Frequency Tabs -->
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Cleaning Frequency (Save up to 20%)</label>
                                <div class="grid grid-cols-3 gap-2 text-center text-xs">
                                    <label class="cursor-pointer">
                                        <input type="radio" name="freq" value="weekly" class="peer sr-only" onchange="calculatePrice()">
                                        <div class="py-2.5 px-2 rounded-xl border border-slate-200 peer-checked:border-brand-teal peer-checked:bg-brand-teal/10 peer-checked:text-brand-navy font-semibold text-slate-600 transition-all">
                                            Weekly
                                            <span class="block text-[10px] text-brand-teal font-bold">-20%</span>
                                        </div>
                                    </label>
                                    <label class="cursor-pointer">
                                        <input type="radio" name="freq" value="biweekly" class="peer sr-only" checked onchange="calculatePrice()">
                                        <div class="py-2.5 px-2 rounded-xl border border-slate-200 peer-checked:border-brand-teal peer-checked:bg-brand-teal/10 peer-checked:text-brand-navy font-semibold text-slate-600 transition-all shadow-sm">
                                            Bi-Weekly
                                            <span class="block text-[10px] text-brand-teal font-bold">-15%</span>
                                        </div>
                                    </label>
                                    <label class="cursor-pointer">
                                        <input type="radio" name="freq" value="onetime" class="peer sr-only" onchange="calculatePrice()">
                                        <div class="py-2.5 px-2 rounded-xl border border-slate-200 peer-checked:border-brand-teal peer-checked:bg-brand-teal/10 peer-checked:text-brand-navy font-semibold text-slate-600 transition-all">
                                            One-Time
                                            <span class="block text-[10px] text-slate-400 font-normal">Standard</span>
                                        </div>
                                    </label>
                                </div>
                            </div>

                            <!-- Price Summary Display -->
                            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 flex items-center justify-between">
                                <div>
                                    <span class="text-xs font-medium text-slate-500 block">Estimated Rate per Clean</span>
                                    <div class="flex items-baseline gap-1">
                                        <span class="text-3xl font-black text-brand-navy" id="priceDisplay">$149</span>
                                        <span class="text-xs text-slate-500" id="frequencyLabel">/ bi-weekly visit</span>
                                    </div>
                                </div>
                                <div class="text-right">
                                    <span class="inline-block px-2.5 py-1 bg-emerald-100 text-emerald-800 text-xs font-bold rounded-lg">
                                        Supplies Included
                                    </span>
                                </div>
                            </div>

                            <!-- Submit CTA -->
                            <button type="submit" class="w-full py-3.5 px-4 rounded-xl bg-brand-navy hover:bg-brand-blue text-white font-bold text-sm tracking-wide shadow-lg shadow-brand-navy/20 transition-all active:scale-98 flex items-center justify-center gap-2">
                                <span>Continue to Book / Lock Rate</span>
                                <i data-lucide="arrow-right" class="w-4 h-4"></i>
                            </button>
                            <p class="text-[11px] text-center text-slate-400">Zero cancellation fees. Modify or skip appointments anytime.</p>
                        </form>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- TRUST BAR: THE 24-HOUR CLEAN GUARANTEE (Molly Maid Neighborly Style) -->
    <section class="bg-white border-b border-slate-200 py-10" id="guarantee">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                
                <div class="flex items-start space-x-3.5 p-3">
                    <div class="w-12 h-12 rounded-2xl bg-teal-50 flex items-center justify-center text-brand-teal shrink-0">
                        <i data-lucide="shield-check" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-slate-900 text-base">24-Hour Clean Guarantee</h4>
                        <p class="text-xs text-slate-500 mt-1">If you are not 100% satisfied with any area, notify us within 24 hours and we'll reclean it for free.</p>
                    </div>
                </div>

                <div class="flex items-start space-x-3.5 p-3">
                    <div class="w-12 h-12 rounded-2xl bg-blue-50 flex items-center justify-center text-brand-blue shrink-0">
                        <i data-lucide="user-check" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-slate-900 text-base">Vetted & Insured Maids</h4>
                        <p class="text-xs text-slate-500 mt-1">Every professional undergoes nationwide background checks, interviews, and hands-on training.</p>
                    </div>
                </div>

                <div class="flex items-start space-x-3.5 p-3">
                    <div class="w-12 h-12 rounded-2xl bg-amber-50 flex items-center justify-center text-brand-accent shrink-0">
                        <i data-lucide="file-x" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-slate-900 text-base">No Contracts Required</h4>
                        <p class="text-xs text-slate-500 mt-1">Complete flexibility. Pause, reschedule, or cancel your routine cleanings at any time with ease.</p>
                    </div>
                </div>

                <div class="flex items-start space-x-3.5 p-3">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-50 flex items-center justify-center text-emerald-600 shrink-0">
                        <i data-lucide="leaf" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-slate-900 text-base">Safe Eco-Friendly Supplies</h4>
                        <p class="text-xs text-slate-500 mt-1">Non-toxic, pet-safe, and family-friendly cleaning solutions with hospital-grade sanitization.</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- CORE SERVICES SECTION -->
    <section class="py-20 bg-brand-lightBg" id="services">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-xs font-bold uppercase tracking-wider text-brand-teal bg-brand-teal/10 px-3 py-1 rounded-full">Tailored Cleaning Plans</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-brand-navy mt-3 font-heading">
                    Cleaning Services Crafted Around Your Life
                </h2>
                <p class="text-slate-600 mt-3 text-base">
                    Whether you require regular recurring visits, a seasonal refresh, or help moving, our tailored cleaning solutions fit every home size and schedule.
                </p>
            </div>

            <!-- Service Cards Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                
                <!-- Card 1: Recurring Maid Service -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200/80 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all group flex flex-col justify-between">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-brand-navy text-brand-tealLight flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i data-lucide="repeat" class="w-7 h-7"></i>
                        </div>
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xl font-bold text-slate-900">Recurring Cleaning</h3>
                            <span class="text-xs font-bold text-brand-teal bg-teal-50 px-2.5 py-1 rounded-full">Most Popular</span>
                        </div>
                        <p class="text-slate-600 text-sm mb-6 leading-relaxed">
                            Maintain a spotless, fresh sanctuary year-round. Scheduled weekly, alternate weeks, or monthly to keep your home continuously spotless.
                        </p>
                        <ul class="space-y-2.5 text-sm text-slate-700 mb-8">
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Dusting, vacuuming & mopping all floors
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Kitchen counters, sink, & appliance exteriors
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Sanitizing toilets, tubs, & showers
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Bed making & trash removal
                            </li>
                        </ul>
                    </div>
                    <button onclick="selectServiceForQuote('recurring')" class="w-full py-2.5 rounded-xl border-2 border-brand-navy text-brand-navy font-bold text-sm hover:bg-brand-navy hover:text-white transition-all text-center">
                        Select Recurring Clean
                    </button>
                </div>

                <!-- Card 2: Deep Cleaning / Spring Clean -->
                <div class="bg-white rounded-3xl p-8 border-2 border-brand-teal shadow-md hover:shadow-xl hover:-translate-y-1 transition-all group flex flex-col justify-between relative overflow-hidden">
                    <div class="absolute top-0 right-0 bg-brand-teal text-white text-[10px] font-extrabold uppercase px-4 py-1 rounded-bl-xl tracking-wider">
                        Recommended 1st Clean
                    </div>
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-teal-500 text-white flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i data-lucide="sparkle" class="w-7 h-7"></i>
                        </div>
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xl font-bold text-slate-900">Deep / Spring Clean</h3>
                            <span class="text-xs font-semibold text-slate-500">Intensive</span>
                        </div>
                        <p class="text-slate-600 text-sm mb-6 leading-relaxed">
                            A comprehensive, top-to-bottom reset for homes that haven't been professionally cleaned in 30+ days. We tackle deep-seated dust and grime.
                        </p>
                        <ul class="space-y-2.5 text-sm text-slate-700 mb-8">
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Hand-wiping baseboards, doors & trim
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Detailed scrub of grout & tile build-up
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Light fixtures & ceiling fan blade wiping
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Cabinet exterior detailing & cobweb removal
                            </li>
                        </ul>
                    </div>
                    <button onclick="selectServiceForQuote('deep')" class="w-full py-2.5 rounded-xl bg-brand-teal text-white font-bold text-sm hover:bg-brand-tealLight transition-all text-center">
                        Select Deep Clean
                    </button>
                </div>

                <!-- Card 3: Move-In / Move-Out Cleaning -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200/80 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all group flex flex-col justify-between">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-brand-blue text-white flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i data-lucide="truck" class="w-7 h-7"></i>
                        </div>
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xl font-bold text-slate-900">Move-In / Move-Out</h3>
                            <span class="text-xs font-semibold text-slate-500">Turnover</span>
                        </div>
                        <p class="text-slate-600 text-sm mb-6 leading-relaxed">
                            Ensure your security deposit return or welcome your family into an immaculate, fully sanitized new home. Vacant property focus.
                        </p>
                        <ul class="space-y-2.5 text-sm text-slate-700 mb-8">
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Inside empty cabinets & drawers wiped
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Inside oven and refrigerator scrub
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Closets, shelving, and wall scuff spot-clean
                            </li>
                            <li class="flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4 text-brand-teal"></i>
                                Complete sanitization for peace of mind
                            </li>
                        </ul>
                    </div>
                    <button onclick="selectServiceForQuote('move')" class="w-full py-2.5 rounded-xl border-2 border-brand-navy text-brand-navy font-bold text-sm hover:bg-brand-navy hover:text-white transition-all text-center">
                        Select Move Clean
                    </button>
                </div>

            </div>

            <!-- Optional Custom Add-on Services bar -->
            <div class="mt-12 bg-white rounded-2xl p-6 border border-slate-200/80 shadow-sm">
                <div class="flex flex-col md:flex-row items-center justify-between gap-6">
                    <div>
                        <h4 class="font-bold text-slate-900 text-lg">Looking for specialized add-on items?</h4>
                        <p class="text-sm text-slate-500">Customize any standard visit with interior appliances, windows, and organizational work.</p>
                    </div>
                    <div class="flex flex-wrap gap-3">
                        <span class="inline-flex items-center text-xs font-semibold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-teal mr-1"></i> Inside Oven ($35)
                        </span>
                        <span class="inline-flex items-center text-xs font-semibold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-teal mr-1"></i> Inside Fridge ($35)
                        </span>
                        <span class="inline-flex items-center text-xs font-semibold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-teal mr-1"></i> Interior Windows ($45)
                        </span>
                        <span class="inline-flex items-center text-xs font-semibold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">
                            <i data-lucide="check" class="w-3.5 h-3.5 text-brand-teal mr-1"></i> Balcony Sweep ($25)
                        </span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- INTERACTIVE ROOM-BY-ROOM CHECKLIST VIEWER (Molly Maid Signature Element) -->
    <section class="py-20 bg-white" id="checklist">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="text-xs font-bold uppercase tracking-wider text-brand-teal bg-brand-teal/10 px-3 py-1 rounded-full">Transparent Standards</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-brand-navy mt-3 font-heading">
                    The Room-By-Room Cleaning Checklist
                </h2>
                <p class="text-slate-600 mt-2 text-base">
                    No guesswork. Our professional maid teams follow a standardized multi-point system to ensure consistent quality every single time.
                </p>
            </div>

            <!-- Checklist Tabs -->
            <div class="flex justify-center flex-wrap gap-2 mb-8">
                <button onclick="switchChecklistTab('kitchen')" id="tab-kitchen" class="tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-brand-navy text-white transition-all shadow-md flex items-center gap-2">
                    <i data-lucide="utensils" class="w-4 h-4"></i> Kitchen
                </button>
                <button onclick="switchChecklistTab('bathrooms')" id="tab-bathrooms" class="tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all flex items-center gap-2">
                    <i data-lucide="bath" class="w-4 h-4"></i> Bathrooms
                </button>
                <button onclick="switchChecklistTab('bedrooms')" id="tab-bedrooms" class="tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all flex items-center gap-2">
                    <i data-lucide="bed-double" class="w-4 h-4"></i> Bedrooms
                </button>
                <button onclick="switchChecklistTab('living')" id="tab-living" class="tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all flex items-center gap-2">
                    <i data-lucide="armchair" class="w-4 h-4"></i> Living Areas
                </button>
            </div>

            <!-- Dynamic Checklist Container -->
            <div class="bg-brand-lightBg rounded-3xl p-6 sm:p-10 border border-slate-200 max-w-4xl mx-auto">
                <div class="flex items-center justify-between border-b border-slate-200 pb-4 mb-6">
                    <div>
                        <h3 id="checklistTitle" class="text-2xl font-bold text-slate-900 font-heading">Kitchen Checklist</h3>
                        <p id="checklistSubtitle" class="text-xs sm:text-sm text-slate-500">Every surface cleaned, disinfected, and polished.</p>
                    </div>
                    <span class="inline-flex items-center text-xs font-bold text-brand-teal bg-teal-50 px-3 py-1 rounded-full">
                        <i data-lucide="check-circle" class="w-3.5 h-3.5 mr-1"></i> SparklePro Inspected
                    </span>
                </div>

                <div id="checklistItems" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- Populated via JavaScript -->
                </div>
            </div>
        </div>
    </section>

    <!-- WHY SPARKLEPRO / HOW IT WORKS SECTION -->
    <section class="py-20 bg-brand-navy text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-xs font-bold uppercase tracking-wider text-brand-tealLight bg-white/10 px-3 py-1 rounded-full">Hassle-Free Experience</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white mt-3 font-heading">
                    How Booking With Us Works
                </h2>
                <p class="text-slate-300 mt-2 text-sm sm:text-base">
                    From booking in seconds to returning home to a pristine house, we keep the entire process effortless.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Step 1 -->
                <div class="bg-white/5 border border-white/10 rounded-3xl p-8 relative hover:bg-white/10 transition-all">
                    <div class="w-12 h-12 rounded-2xl bg-brand-teal flex items-center justify-center font-black text-xl text-white mb-6">
                        1
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">Instant Online Quote</h3>
                    <p class="text-slate-300 text-sm leading-relaxed">
                        Select your home size and preferred frequency. Get a direct, transparent price without waiting days for an estimator to visit.
                    </p>
                </div>

                <!-- Step 2 -->
                <div class="bg-white/5 border border-white/10 rounded-3xl p-8 relative hover:bg-white/10 transition-all">
                    <div class="w-12 h-12 rounded-2xl bg-brand-teal flex items-center justify-center font-black text-xl text-white mb-6">
                        2
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">We Clean To Perfection</h3>
                    <p class="text-slate-300 text-sm leading-relaxed">
                        Our background-checked team arrives fully equipped with eco-friendly supplies and implements our systematic room checklist.
                    </p>
                </div>

                <!-- Step 3 -->
                <div class="bg-white/5 border border-white/10 rounded-3xl p-8 relative hover:bg-white/10 transition-all">
                    <div class="w-12 h-12 rounded-2xl bg-brand-teal flex items-center justify-center font-black text-xl text-white mb-6">
                        3
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">Relax & Enjoy Your Time</h3>
                    <p class="text-slate-300 text-sm leading-relaxed">
                        Step into a sparkling clean home. If anything doesn't meet your highest expectation, our 24-Hour Guarantee ensures we make it right.
                    </p>
                </div>
            </div>

            <div class="mt-14 text-center">
                <button onclick="openBookingModal()" class="px-8 py-4 rounded-xl font-bold text-sm bg-brand-teal hover:bg-brand-tealLight text-white shadow-xl transition-all">
                    Get Started With Your Clean
                </button>
            </div>
        </div>
    </section>

    <!-- REAL CUSTOMER TESTIMONIALS (Neighborly Trust Factor) -->
    <section class="py-20 bg-brand-lightBg" id="testimonials">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-xs font-bold uppercase tracking-wider text-brand-teal bg-brand-teal/10 px-3 py-1 rounded-full">Customer Stories</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-brand-navy mt-3 font-heading">
                    Trusted By Thousands Of Happy Families
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Read what your neighbors have to say about our professional, dependable cleaning crew.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Review 1 -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex text-amber-400 mb-4">
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                        </div>
                        <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                            "Having SparklePro come every other Tuesday has genuinely given my weekends back. The team is always punctual, respectful of our cat, and our hardwood floors shine like glass!"
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                        <div class="w-10 h-10 rounded-full bg-brand-navy text-white font-bold flex items-center justify-center text-sm">
                            EM
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Elena Morales</h4>
                            <span class="text-xs text-slate-400">Bi-Weekly Recurring Client • Dallas, TX</span>
                        </div>
                    </div>
                </div>

                <!-- Review 2 -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex text-amber-400 mb-4">
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                        </div>
                        <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                            "We booked a Move-Out deep clean for our apartment before turning in our keys. The landlord inspected and said it looked cleaner than when we moved in. 100% deposit returned without a question."
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                        <div class="w-10 h-10 rounded-full bg-brand-teal text-white font-bold flex items-center justify-center text-sm">
                            DW
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">David Warner</h4>
                            <span class="text-xs text-slate-400">Move-Out Clean Client • Austin, TX</span>
                        </div>
                    </div>
                </div>

                <!-- Review 3 -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex text-amber-400 mb-4">
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                            <i data-lucide="star" class="w-4 h-4 fill-amber-400"></i>
                        </div>
                        <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                            "The 24-Hour clean guarantee is real. One time a ceiling fan blade was missed, and they cheerfully dispatched someone the next morning to take care of it. Fantastic customer service."
                        </p>
                    </div>
                    <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                        <div class="w-10 h-10 rounded-full bg-brand-blue text-white font-bold flex items-center justify-center text-sm">
                            SL
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Sarah Jenkins</h4>
                            <span class="text-xs text-slate-400">Weekly Clean Client • Houston, TX</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FREQUENTLY ASKED QUESTIONS (Accordion) -->
    <section class="py-20 bg-white" id="faq">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-14">
                <span class="text-xs font-bold uppercase tracking-wider text-brand-teal bg-brand-teal/10 px-3 py-1 rounded-full">Got Questions?</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-brand-navy mt-3 font-heading">
                    Frequently Asked Questions
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Find quick answers about our equipment, scheduling policies, and service standards.
                </p>
            </div>

            <div class="space-y-4">
                <!-- FAQ 1 -->
                <div class="border border-slate-200 rounded-2xl overflow-hidden transition-all">
                    <button onclick="toggleFaq(1)" class="w-full px-6 py-4 text-left font-bold text-slate-900 flex justify-between items-center hover:bg-slate-50">
                        <span class="text-base">Do I need to provide cleaning supplies or equipment?</span>
                        <i id="faq-icon-1" data-lucide="chevron-down" class="w-5 h-5 text-slate-400 transition-transform"></i>
                    </button>
                    <div id="faq-content-1" class="hidden px-6 pb-4 text-sm text-slate-600 leading-relaxed">
                        No, never! Our professional teams arrive fully equipped with top-tier HEPA-filter vacuums, microfiber cloths, extension dusters, and environmentally safe, EPA-approved cleaning solutions. If you prefer us to use a specific solution on unique stone or hardwood, just leave it out and let us know.
                    </div>
                </div>

                <!-- FAQ 2 -->
                <div class="border border-slate-200 rounded-2xl overflow-hidden transition-all">
                    <button onclick="toggleFaq(2)" class="w-full px-6 py-4 text-left font-bold text-slate-900 flex justify-between items-center hover:bg-slate-50">
                        <span class="text-base">Do I have to be home while the team cleans?</span>
                        <i id="faq-icon-2" data-lucide="chevron-down" class="w-5 h-5 text-slate-400 transition-transform"></i>
                    </button>
                    <div id="faq-content-2" class="hidden px-6 pb-4 text-sm text-slate-600 leading-relaxed">
                        It's completely up to you! Most of our recurring clients provide a lockbox code, garage key, or smart lock access so they can return home to a clean space. Every staff member is background checked, bonded, and insured.
                    </div>
                </div>

                <!-- FAQ 3 -->
                <div class="border border-slate-200 rounded-2xl overflow-hidden transition-all">
                    <button onclick="toggleFaq(3)" class="w-full px-6 py-4 text-left font-bold text-slate-900 flex justify-between items-center hover:bg-slate-50">
                        <span class="text-base">What exactly is your 24-Hour Clean Guarantee?</span>
                        <i id="faq-icon-3" data-lucide="chevron-down" class="w-5 h-5 text-slate-400 transition-transform"></i>
                    </button>
                    <div id="faq-content-3" class="hidden px-6 pb-4 text-sm text-slate-600 leading-relaxed">
                        Just like the Molly Maid Neighborly pledge, if any spot or room does not meet your standard, simply contact us within 24 hours of your service. We will gladly send a team back to re-clean that specific area free of charge.
                    </div>
                </div>

                <!-- FAQ 4 -->
                <div class="border border-slate-200 rounded-2xl overflow-hidden transition-all">
                    <button onclick="toggleFaq(4)" class="w-full px-6 py-4 text-left font-bold text-slate-900 flex justify-between items-center hover:bg-slate-50">
                        <span class="text-base">What is your cancellation or rescheduling policy?</span>
                        <i id="faq-icon-4" data-lucide="chevron-down" class="w-5 h-5 text-slate-400 transition-transform"></i>
                    </button>
                    <div id="faq-content-4" class="hidden px-6 pb-4 text-sm text-slate-600 leading-relaxed">
                        Life happens! You can pause, reschedule, or cancel your cleanings without any penalty or lock-in fee by giving us at least 24 hours notice prior to your scheduled cleaning window.
                    </div>
                </div>

                <!-- FAQ 5 -->
                <div class="border border-slate-200 rounded-2xl overflow-hidden transition-all">
                    <button onclick="toggleFaq(5)" class="w-full px-6 py-4 text-left font-bold text-slate-900 flex justify-between items-center hover:bg-slate-50">
                        <span class="text-base">Are your cleaners pet-friendly?</span>
                        <i id="faq-icon-5" data-lucide="chevron-down" class="w-5 h-5 text-slate-400 transition-transform"></i>
                    </button>
                    <div id="faq-content-5" class="hidden px-6 pb-4 text-sm text-slate-600 leading-relaxed">
                        Yes, we love pets! All our cleaning formulas are non-toxic and pet-safe. We do ask that anxious dogs or free-roaming cats are kept in a comfortable secure area while our teams are carrying equipment and vacuuming.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CALL TO ACTION BANNER -->
    <section class="py-16 bg-gradient-to-r from-brand-navy via-brand-blue to-brand-dark text-white relative">
        <div class="max-w-6xl mx-auto px-4 text-center">
            <h2 class="text-3xl sm:text-4xl font-extrabold font-heading mb-4">
                Ready to Experience a Truly Clean Home?
            </h2>
            <p class="text-slate-300 max-w-xl mx-auto mb-8 text-base">
                Join thousands of homeowners who reclaim their weekends. Get your customized instant quote in less than 60 seconds.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                <button onclick="openBookingModal()" class="w-full sm:w-auto px-8 py-4 rounded-xl font-bold text-white bg-brand-teal hover:bg-brand-tealLight transition-all shadow-lg shadow-brand-teal/20 text-center">
                    Get Your Free Instant Estimate
                </button>
                <a href="tel:18005557727" class="w-full sm:w-auto px-8 py-4 rounded-xl font-bold text-white bg-white/10 hover:bg-white/20 border border-white/20 transition-all text-center flex items-center justify-center gap-2">
                    <i data-lucide="phone" class="w-4 h-4"></i> Call (800) 555-SPARKLE
                </a>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 pt-16 pb-12 border-t border-slate-800 text-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-10 pb-12 border-b border-slate-800">
                
                <!-- Col 1: Brand Info -->
                <div class="lg:col-span-2 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-9 h-9 rounded-xl bg-brand-teal flex items-center justify-center text-white">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                        <span class="text-xl font-black tracking-tight text-white font-heading">
                            Sparkle<span class="text-brand-teal">Pro</span>
                        </span>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-400 leading-relaxed max-w-sm">
                        Premier residential and light commercial maid services. Committed to reliable scheduling, transparent pricing, and our 24-hour redo guarantee.
                    </p>
                    <div class="text-xs text-slate-400">
                        <p class="flex items-center gap-2"><i data-lucide="shield-check" class="w-4 h-4 text-brand-teal"></i> Fully Licensed, Bonded & Insured</p>
                    </div>
                </div>

                <!-- Col 2: Cleaning Services -->
                <div>
                    <h5 class="font-bold text-white uppercase text-xs tracking-wider mb-4">Services</h5>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#services" class="hover:text-white transition-colors">Recurring Maid Service</a></li>
                        <li><a href="#services" class="hover:text-white transition-colors">Deep Spring Cleaning</a></li>
                        <li><a href="#services" class="hover:text-white transition-colors">Move-In / Move-Out</a></li>
                        <li><a href="#services" class="hover:text-white transition-colors">Apartment Cleaning</a></li>
                        <li><a href="#services" class="hover:text-white transition-colors">Special Event Pre/Post Clean</a></li>
                    </ul>
                </div>

                <!-- Col 3: Company & Trust -->
                <div>
                    <h5 class="font-bold text-white uppercase text-xs tracking-wider mb-4">Company</h5>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#guarantee" class="hover:text-white transition-colors">24-Hour Clean Guarantee</a></li>
                        <li><a href="#checklist" class="hover:text-white transition-colors">Room-by-Room Checklist</a></li>
                        <li><a href="#testimonials" class="hover:text-white transition-colors">Client Testimonials</a></li>
                        <li><a href="#faq" class="hover:text-white transition-colors">Frequently Asked Questions</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Join Our Cleaner Team</a></li>
                    </ul>
                </div>

                <!-- Col 4: Contact & Locations -->
                <div>
                    <h5 class="font-bold text-white uppercase text-xs tracking-wider mb-4">Contact</h5>
                    <ul class="space-y-2.5 text-xs">
                        <li class="flex items-center gap-2 text-white font-semibold">
                            <i data-lucide="phone" class="w-4 h-4 text-brand-teal"></i> (800) 555-SPARKLE
                        </li>
                        <li class="flex items-center gap-2">
                            <i data-lucide="mail" class="w-4 h-4 text-brand-teal"></i> care@sparkleproclean.com
                        </li>
                        <li class="flex items-center gap-2">
                            <i data-lucide="clock" class="w-4 h-4 text-brand-teal"></i> Mon-Sat: 7:30 AM - 7:00 PM
                        </li>
                    </ul>
                </div>
            </div>

            <!-- Bottom Sub-Footer -->
            <div class="pt-8 flex flex-col sm:flex-row justify-between items-center text-xs text-slate-500 gap-4">
                <p>&copy; <span id="currentYear"></span> SparklePro Clean Services LLC. Inspired by Molly Maid standards. All rights reserved.</p>
                <div class="flex space-x-6">
                    <a href="#" class="hover:text-slate-300">Privacy Policy</a>
                    <a href="#" class="hover:text-slate-300">Terms of Service</a>
                    <a href="#" class="hover:text-slate-300">Guarantee Details</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- INTERACTIVE BOOKING / ESTIMATE MODAL -->
    <div id="bookingModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/70 backdrop-blur-sm hidden opacity-0 transition-opacity duration-300">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-100 relative transform scale-95 transition-transform duration-300" id="bookingModalContent">
            
            <!-- Close Button -->
            <button onclick="closeBookingModal()" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 p-1.5 rounded-full hover:bg-slate-100 transition-colors">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <!-- Modal Header -->
            <div class="mb-6">
                <div class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-teal-50 text-brand-teal mb-2">
                    <i data-lucide="calendar" class="w-3.5 h-3.5 mr-1"></i> Lock In Your Quote
                </div>
                <h3 class="text-2xl font-bold text-slate-900 font-heading">Schedule Your Clean</h3>
                <p class="text-xs text-slate-500 mt-1">Confirm your specifications to match with an insured local crew.</p>
            </div>

            <!-- Booking Form -->
            <form id="modalBookingForm" onsubmit="handleBookingSubmission(event)" class="space-y-4">
                
                <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200 flex justify-between items-center">
                    <div>
                        <span class="text-xs text-slate-500 block">Configured Plan</span>
                        <span class="font-bold text-sm text-slate-900" id="modalPlanSummary">3 Beds, 2 Baths (Bi-Weekly)</span>
                    </div>
                    <div class="text-right">
                        <span class="text-xs text-slate-500 block">Est. Rate</span>
                        <span class="font-black text-lg text-brand-teal" id="modalRateSummary">$149</span>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">First Name</label>
                        <input type="text" required placeholder="Jane" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Last Name</label>
                        <input type="text" required placeholder="Doe" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Phone Number</label>
                        <input type="tel" required placeholder="(555) 000-0000" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Email Address</label>
                        <input type="email" required placeholder="jane@example.com" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Preferred First Cleaning Date</label>
                    <input type="date" id="bookingDateInput" required class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none text-slate-700">
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Special Instructions or Pet Notes (Optional)</label>
                    <textarea rows="2" placeholder="e.g. Friendly golden retriever at home, gate code #1234" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-brand-teal outline-none"></textarea>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-brand-teal hover:bg-brand-tealLight text-white font-bold text-sm shadow-md transition-all">
                    Confirm & Reserve Appointment
                </button>

                <p class="text-[11px] text-center text-slate-400">
                    No immediate charge. We confirm arrival timing prior to dispatch.
                </p>
            </form>

            <!-- Success State Message (Initially Hidden) -->
            <div id="bookingSuccessMessage" class="hidden text-center py-8 space-y-4">
                <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto">
                    <i data-lucide="check" class="w-8 h-8"></i>
                </div>
                <h4 class="text-2xl font-bold text-slate-900">Cleaning Scheduled!</h4>
                <p class="text-sm text-slate-600 max-w-sm mx-auto">
                    Thank you! We've received your request. A cleaning coordinator will email and text your final confirmation shortly.
                </p>
                <button onclick="closeBookingModal()" class="px-6 py-2.5 rounded-xl bg-brand-navy text-white text-xs font-bold">
                    Close Window
                </button>
            </div>

        </div>
    </div>

    <!-- JAVASCRIPT LOGIC -->
    <script>
        // Set dynamic current year in footer
        document.getElementById('currentYear').textContent = new Date().getFullYear();

        // Preset minimum date in booking modal to tomorrow
        const tomorrow = new Date();
        tomorrow.setDate(tomorrow.getDate() + 1);
        const yyyy = tomorrow.getFullYear();
        const mm = String(tomorrow.getMonth() + 1).padStart(2, '0');
        const dd = String(tomorrow.getDate()).padStart(2, '0');
        document.getElementById('bookingDateInput').min = `${yyyy}-${mm}-${dd}`;
        document.getElementById('bookingDateInput').value = `${yyyy}-${mm}-${dd}`;

        // Checklist Data Store
        const checklistData = {
            kitchen: {
                title: "Kitchen Checklist",
                subtitle: "Every surface scrubbed, grease degreased, and polished clean.",
                items: [
                    "Scrub & sanitize sink, faucet and drain strainer",
                    "Wipe exterior of large appliances (oven, fridge, dishwasher)",
                    "Clean microwave inside and out",
                    "Scrub stovetop and clean burner drip pans",
                    "Wipe and disinfect all countertop surfaces and backsplashes",
                    "Wipe exterior of all kitchen cabinet fronts",
                    "Empty trash bins and replace liners",
                    "Vacuum and thoroughly damp-mop tile / hardwood flooring"
                ]
            },
            bathrooms: {
                title: "Bathroom Checklist",
                subtitle: "Hospital-grade sanitization targeting soap scum, lime, and germs.",
                items: [
                    "Deep clean, scrub & sanitize bathtubs and shower walls",
                    "Remove soap scum from shower glass doors and tracks",
                    "Disinfect toilets completely inside, rim, base and tank",
                    "Shine chrome faucets, fixtures and clean vanity sinks",
                    "Wipe and streak-free polish vanity mirrors",
                    "Clean and disinfect vanity countertops and toothbrush holders",
                    "Wash bathroom floors and sanitize baseboards around toilets",
                    "Neatly fold towels and empty bathroom waste cans"
                ]
            },
            bedrooms: {
                title: "Bedroom Checklist",
                subtitle: "Dust-free, fresh air environment for relaxing sleep.",
                items: [
                    "Dust all flat surfaces (nightstands, dressers, headboards)",
                    "Wipe picture frames, decor items and lampshades",
                    "Make beds and change bed linens (if clean linens left out)",
                    "Dust accessible baseboards, windowsills and blinds",
                    "Vacuum carpets thoroughly or mop hardwood floors",
                    "Empty bedroom wastepaper baskets",
                    "Under-bed vacuuming (where easily accessible)"
                ]
            },
            living: {
                title: "Living & Dining Checklist",
                subtitle: "Welcoming spaces detailed for comfort and hosting.",
                items: [
                    "Dust ceiling fans (up to standard height) and light fixtures",
                    "Wipe coffee tables, entertainment consoles and end tables",
                    "Vacuum upholstered furniture including couch cushions",
                    "Dust windowsills, ledges, and window blinds",
                    "Clean glass surfaces and sliding patio door glass",
                    "Vacuum rugs and edge-to-edge vacuuming on all flooring",
                    "Tidy overall room appearance and straighten throws/pillows"
                ]
            }
        };

        // Switch Checklist Tabs
        function switchChecklistTab(key) {
            const tabs = ['kitchen', 'bathrooms', 'bedrooms', 'living'];
            tabs.forEach(t => {
                const btn = document.getElementById(`tab-${t}`);
                if (t === key) {
                    btn.className = "tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-brand-navy text-white transition-all shadow-md flex items-center gap-2";
                } else {
                    btn.className = "tab-btn px-6 py-3 rounded-xl font-bold text-sm bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all flex items-center gap-2";
                }
            });

            const data = checklistData[key];
            document.getElementById('checklistTitle').textContent = data.title;
            document.getElementById('checklistSubtitle').textContent = data.subtitle;

            const itemsContainer = document.getElementById('checklistItems');
            itemsContainer.innerHTML = data.items.map(item => `
                <div class="flex items-start gap-3 p-3 bg-white rounded-2xl border border-slate-100 shadow-sm">
                    <div class="w-5 h-5 rounded-full bg-teal-50 text-brand-teal flex items-center justify-center shrink-0 mt-0.5">
                        <i data-lucide="check" class="w-3.5 h-3.5"></i>
                    </div>
                    <span class="text-xs sm:text-sm text-slate-700 font-medium">${item}</span>
                </div>
            `).join('');

            lucide.createIcons();
        }

        // Initialize with Kitchen checklist
        switchChecklistTab('kitchen');

        // Estimate Pricing Calculator Engine
        function calculatePrice() {
            const beds = parseInt(document.getElementById('calcBeds').value) || 3;
            const baths = parseInt(document.getElementById('calcBaths').value) || 2;
            const freqInput = document.querySelector('input[name="freq"]:checked');
            const freq = freqInput ? freqInput.value : 'biweekly';

            // Base rate: $90 base + $22/bed + $20/bath
            let baseRate = 90 + (beds * 22) + (baths * 20);

            // Frequency modifiers
            let finalPrice = baseRate;
            let label = "/ bi-weekly visit";

            if (freq === 'weekly') {
                finalPrice = Math.round(baseRate * 0.80); // 20% discount
                label = "/ weekly visit (Best Value)";
            } else if (freq === 'biweekly') {
                finalPrice = Math.round(baseRate * 0.85); // 15% discount
                label = "/ bi-weekly visit";
            } else if (freq === 'onetime') {
                finalPrice = Math.round(baseRate * 1.15); // Standard deep initial rate
                label = "one-time deep clean";
            }

            document.getElementById('priceDisplay').textContent = `$${finalPrice}`;
            document.getElementById('frequencyLabel').textContent = label;
            return { beds, baths, freq, finalPrice };
        }

        // Calculate initial price on load
        calculatePrice();

        // Handle Service Card Click
        function selectServiceForQuote(serviceType) {
            const freqInputs = document.getElementsByName('freq');
            if (serviceType === 'recurring') {
                for (let r of freqInputs) { if (r.value === 'biweekly') r.checked = true; }
            } else if (serviceType === 'deep' || serviceType === 'move') {
                for (let r of freqInputs) { if (r.value === 'onetime') r.checked = true; }
            }
            calculatePrice();
            openBookingModal();
        }

        // Modal Functionality
        function openBookingModal() {
            const calc = calculatePrice();
            const freqName = calc.freq === 'weekly' ? 'Weekly' : (calc.freq === 'biweekly' ? 'Bi-Weekly' : 'One-Time');
            
            document.getElementById('modalPlanSummary').textContent = `${calc.beds} Beds, ${calc.baths} Baths (${freqName})`;
            document.getElementById('modalRateSummary').textContent = `$${calc.finalPrice}`;

            const modal = document.getElementById('bookingModal');
            const content = document.getElementById('bookingModalContent');
            
            // Reset state
            document.getElementById('modalBookingForm').classList.remove('hidden');
            document.getElementById('bookingSuccessMessage').classList.add('hidden');

            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                content.classList.remove('scale-95');
                content.classList.add('scale-100');
            }, 10);
        }

        function openBookingModalWithData() {
            openBookingModal();
        }

        function closeBookingModal() {
            const modal = document.getElementById('bookingModal');
            const content = document.getElementById('bookingModalContent');
            modal.classList.add('opacity-0');
            content.classList.add('scale-95');
            content.classList.remove('scale-100');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 250);
        }

        function handleBookingSubmission(e) {
            e.preventDefault();
            // Show success confirmation
            document.getElementById('modalBookingForm').classList.add('hidden');
            document.getElementById('bookingSuccessMessage').classList.remove('hidden');
            lucide.createIcons();
        }

        // Mobile Menu Toggle
        const mobileBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');

        mobileBtn.addEventListener('click', toggleMobileMenu);

        function toggleMobileMenu() {
            mobileMenu.classList.toggle('hidden');
        }

        // FAQ Accordion Toggle
        function toggleFaq(id) {
            const content = document.getElementById(`faq-content-${id}`);
            const icon = document.getElementById(`faq-icon-${id}`);
            
            const isOpen = !content.classList.contains('hidden');
            
            // Close all first for clean accordion
            for (let i = 1; i <= 5; i++) {
                const c = document.getElementById(`faq-content-${i}`);
                const ic = document.getElementById(`faq-icon-${i}`);
                if (c && ic) {
                    c.classList.add('hidden');
                    ic.classList.remove('rotate-180');
                }
            }

            if (!isOpen) {
                content.classList.remove('hidden');
                icon.classList.add('rotate-180');
            }
        }

        // Initialize icons on load
        window.addEventListener('load', () => {
            lucide.createIcons();
        });
    </script>
</body>
</html>
