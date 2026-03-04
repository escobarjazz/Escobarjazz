<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Emmanuel "Manny" Escobar | Jazz • Education • Heritage</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=Montserrat:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'sand': '#E6DCC4',
                        'terracotta': '#C65D3B',
                        'deep-blue': '#1A2F4B',
                        'warm-black': '#0F1419',
                        'gold': '#D4AF37',
                        'cream': '#F5F1E8'
                    },
                    fontFamily: {
                        'serif': ['Cormorant Garamond', 'serif'],
                        'sans': ['Montserrat', 'sans-serif'],
                        'display': ['Playfair Display', 'serif']
                    }
                }
            }
        }
    </script>
    
    <style>
        .grain-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        
        .text-reveal {
            clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 100%);
        }
        
        .hover-lift {
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .hover-lift:hover {
            transform: translateY(-8px);
        }
        
        .marquee-container {
            overflow: hidden;
            white-space: nowrap;
        }
        .marquee-content {
            display: inline-block;
            animation: marquee 30s linear infinite;
        }
        @keyframes marquee {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }
        
        .vinyl-spin {
            animation: spin 8s linear infinite;
            animation-play-state: paused;
        }
        .vinyl-spin:hover {
            animation-play-state: running;
        }
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        
        .gradient-text {
            background: linear-gradient(135deg, #D4AF37 0%, #C65D3B 50%, #D4AF37 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shine 3s linear infinite;
        }
        @keyframes shine {
            to { background-position: 200% center; }
        }
        
        .nav-blur {
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
        }
        
        .image-mask {
            mask-image: linear-gradient(to bottom, black 50%, transparent 100%);
            -webkit-mask-image: linear-gradient(to bottom, black 50%, transparent 100%);
        }
    </style>
</head>
<body class="bg-warm-black text-cream font-sans antialiased selection:bg-terracotta selection:text-white">

    <div class="grain-overlay"></div>

    <!-- Navigation -->
    <nav id="navbar" class="fixed w-full z-40 transition-all duration-500 py-6">
        <div class="max-w-7xl mx-auto px-6 flex justify-between items-center">
            <a href="#" class="font-display text-2xl tracking-wider text-white">
                ESCOBAR<span class="text-terracotta">.</span>
            </a>
            
            <div class="hidden md:flex items-center space-x-8 text-sm tracking-widest uppercase font-medium">
                <a href="#about" class="hover:text-terracotta transition-colors">About</a>
                <a href="#pedagogy" class="hover:text-terracotta transition-colors">Pedagogy</a>
                <a href="#performance" class="hover:text-terracotta transition-colors">Performance</a>
                <a href="#education" class="hover:text-terracotta transition-colors">Education</a>
                <a href="#contact" class="px-6 py-2 border border-terracotta text-terracotta hover:bg-terracotta hover:text-white transition-all">Connect</a>
            </div>
            
            <button class="md:hidden text-white" onclick="toggleMenu()">
                <i data-lucide="menu" class="w-6 h-6"></i>
            </button>
        </div>
        
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden fixed inset-0 bg-warm-black z-50 flex flex-col items-center justify-center space-y-8 text-2xl font-display">
            <button onclick="toggleMenu()" class="absolute top-6 right-6 text-white">
                <i data-lucide="x" class="w-8 h-8"></i>
            </button>
            <a href="#about" onclick="toggleMenu()" class="hover:text-terracotta">About</a>
            <a href="#pedagogy" onclick="toggleMenu()" class="hover:text-terracotta">Pedagogy</a>
            <a href="#performance" onclick="toggleMenu()" class="hover:text-terracotta">Performance</a>
            <a href="#education" onclick="toggleMenu()" class="hover:text-terracotta">Education</a>
            <a href="#contact" onclick="toggleMenu()" class="text-terracotta">Connect</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative min-h-screen flex items-center overflow-hidden">
        <!-- Background Elements -->
        <div class="absolute inset-0 bg-gradient-to-br from-warm-black via-deep-blue to-warm-black"></div>
        <div class="absolute top-0 right-0 w-1/2 h-full bg-terracotta/5 blur-3xl"></div>
        <div class="absolute bottom-0 left-0 w-96 h-96 bg-gold/5 rounded-full blur-3xl"></div>
        
        <!-- Abstract Pattern -->
        <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(circle at 2px 2px, rgba(212,175,55,0.3) 1px, transparent 0); background-size: 40px 40px;"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-6 pt-32 pb-20 grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <div class="inline-flex items-center space-x-2 text-terracotta text-sm tracking-[0.3em] uppercase font-semibold">
                    <span class="w-12 h-px bg-terracotta"></span>
                    <span>Musician • Educator • Artist</span>
                </div>
                
                <h1 class="font-display text-6xl md:text-8xl lg:text-9xl leading-[0.9] text-white">
                    Emmanuel<br>
                    <span class="italic text-transparent bg-clip-text bg-gradient-to-r from-gold to-terracotta">"Manny"</span><br>
                    Escobar
                </h1>
                
                <p class="font-serif text-xl md:text-2xl text-sand/80 max-w-lg leading-relaxed italic">
                    Bridging the sacred traditions of Afro-Caribbean rhythm with the improvisational freedom of jazz.
                </p>
                
                <div class="flex flex-wrap gap-4 pt-4">
                    <a href="#pedagogy" class="group px-8 py-4 bg-terracotta text-white font-medium tracking-wider uppercase text-sm hover:bg-white hover:text-warm-black transition-all duration-300 flex items-center gap-2">
                        Explore Pedagogy
                        <i data-lucide="arrow-right" class="w-4 h-4 group-hover:translate-x-1 transition-transform"></i>
                    </a>
                    <a href="https://www.youtube.com/@manny.escobarjazz" target="_blank" class="px-8 py-4 border border-white/20 text-white font-medium tracking-wider uppercase text-sm hover:border-gold hover:text-gold transition-all duration-300 flex items-center gap-2">
                        <i data-lucide="play" class="w-4 h-4"></i>
                        Watch Performances
                    </a>
                </div>

                <!-- Endorsements -->
                <div class="pt-8 border-t border-white/10">
                    <p class="text-xs text-sand/50 uppercase tracking-widest mb-4">Endorsing Artist</p>
                    <div class="flex flex-wrap gap-6 items-center opacity-60 grayscale hover:grayscale-0 transition-all duration-500">
                        <span class="font-display text-lg">Cannonball</span>
                        <span class="font-display text-lg">Antigua Winds</span>
                        <span class="font-display text-lg">Rigotti Reeds</span>
                        <span class="font-display text-lg">Syos</span>
                    </div>
                </div>
            </div>

            <!-- Visual Element -->
            <div class="relative hidden lg:block">
                <div class="relative w-full aspect-[3/4] rounded-sm overflow-hidden">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black via-transparent to-transparent z-10"></div>
                    <!-- Placeholder for Manny's image - using a sophisticated placeholder that suggests a performer -->
                    <div class="w-full h-full bg-gradient-to-br from-deep-blue to-warm-black flex items-center justify-center relative overflow-hidden group">
                        <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1511192336575-5a79af67a629?w=800&q=80')] bg-cover bg-center opacity-40 mix-blend-luminosity group-hover:opacity-60 transition-opacity duration-700"></div>
                        <div class="absolute inset-0 bg-gradient-to-t from-warm-black via-transparent to-transparent"></div>
                        
                        <!-- Vinyl Record Animation -->
                        <div class="absolute -right-20 top-1/2 -translate-y-1/2 w-96 h-96 rounded-full bg-black border-8 border-white/5 shadow-2xl vinyl-spin opacity-50">
                            <div class="absolute inset-0 rounded-full border border-white/10"></div>
                            <div class="absolute inset-4 rounded-full border border-white/5"></div>
                            <div class="absolute inset-8 rounded-full border border-white/5"></div>
                            <div class="absolute inset-12 rounded-full border border-white/5"></div>
                            <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-24 h-24 bg-terracotta/20 rounded-full backdrop-blur-sm"></div>
                        </div>
                    </div>
                </div>
                
                <!-- Floating Stats -->
                <div class="absolute -bottom-6 -left-6 bg-warm-black border border-white/10 p-6 backdrop-blur-md">
                    <div class="text-3xl font-display text-gold">20+</div>
                    <div class="text-xs uppercase tracking-widest text-sand/60">Years Performing</div>
                </div>
                <div class="absolute -top-6 -right-6 bg-warm-black border border-white/10 p-6 backdrop-blur-md">
                    <div class="text-3xl font-display text-terracotta">50+</div>
                    <div class="text-xs uppercase tracking-widest text-sand/60">Artists Collaborated</div>
                </div>
            </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-50">
            <span class="text-[10px] uppercase tracking-[0.3em]">Scroll</span>
            <div class="w-px h-12 bg-gradient-to-b from-white to-transparent"></div>
        </div>
    </section>

    <!-- Marquee Section -->
    <div class="bg-terracotta py-4 overflow-hidden border-y border-white/10">
        <div class="marquee-container">
            <div class="marquee-content text-warm-black font-display text-lg tracking-widest uppercase">
                Wynton Marsalis • Esperanza Spalding • George Garzone • Joe Lovano • Art Ensemble of Chicago • Jason Marsalis • Reggie Workman • Loren Allred • Marquis Hill • Louis Cato •
                Wynton Marsalis • Esperanza Spalding • George Garzone • Joe Lovano • Art Ensemble of Chicago • Jason Marsalis • Reggie Workman • Loren Allred • Marquis Hill • Louis Cato •
            </div>
        </div>
    </div>

    <!-- About Section -->
    <section id="about" class="py-32 relative">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid lg:grid-cols-12 gap-16">
                <div class="lg:col-span-4">
                    <div class="sticky top-32">
                        <span class="text-terracotta text-sm tracking-[0.3em] uppercase font-semibold block mb-4">The Artist</span>
                        <h2 class="font-display text-5xl text-white mb-6">Heritage &<br>Harmony</h2>
                        <div class="w-20 h-1 bg-gold mb-8"></div>
                        <p class="font-serif text-sand/70 italic text-lg leading-relaxed">
                            "Music is the vessel through which we transmit culture, history, and the unspoken truths of our ancestors."
                        </p>
                    </div>
                </div>
                
                <div class="lg:col-span-8 space-y-8">
                    <div class="prose prose-lg prose-invert max-w-none">
                        <p class="text-sand/90 text-lg leading-relaxed font-light">
                            Emmanuel "Manny" Escobar is an <span class="text-gold font-medium">Afro-Puerto Rican</span> musician, educator, and endorsed artist whose work stands at the crossroads of jazz innovation and Afro-Caribbean tradition. A graduate of <span class="text-white font-medium">Berklee College of Music</span> and the <span class="text-white font-medium">Chicago College of Performing Arts</span>, Manny has cultivated a voice that honors the past while fearlessly exploring new sonic territories.
                        </p>
                        
                        <p class="text-sand/80 leading-relaxed">
                            His musical journey began in the rich cultural tapestry of Puerto Rican musical traditions, later expanding through rigorous study with jazz legends including <span class="text-terracotta">George Garzone</span>, <span class="text-terracotta">James Moody</span>, <span class="text-terracotta">Phil Woods</span>, and <span class="text-terracotta">Greg Fishman</span>. This unique synthesis of street-born rhythm and conservatory precision defines his approach to both performance and pedagogy.
                        </p>

                        <p class="text-sand/80 leading-relaxed">
                            As an endorsing educator for <span class="text-gold">Cannonball Musical Instruments</span> and performing artist for <span class="text-gold">Antigua Winds</span>, <span class="text-gold">Rigotti Reeds</span>, and <span class="text-gold">Syos Mouthpieces</span>, Manny represents the vanguard of modern woodwind performance. His work with <span class="text-white">Nightshift Entertainment</span> has taken him from intimate jazz clubs to international festivals, always carrying the banner of educational equity and cultural preservation.
                        </p>
                    </div>

                    <!-- Education Timeline -->
                    <div class="pt-8 border-t border-white/10">
                        <h3 class="font-display text-2xl text-white mb-6">Academic Foundation</h3>
                        <div class="space-y-4">
                            <div class="flex gap-4 items-start group">
                                <div class="w-2 h-2 rounded-full bg-terracotta mt-2 group-hover:scale-150 transition-transform"></div>
                                <div>
                                    <div class="text-white font-medium">Berklee College of Music</div>
                                    <div class="text-sm text-sand/60">Studies with George Garzone, Jim Stinnett, Hal Crook, Bill Pierce</div>
                                </div>
                            </div>
                            <div class="flex gap-4 items-start group">
                                <div class="w-2 h-2 rounded-full bg-terracotta mt-2 group-hover:scale-150 transition-transform"></div>
                                <div>
                                    <div class="text-white font-medium">Chicago College of Performing Arts</div>
                                    <div class="text-sm text-sand/60">Jan Berry Baker, Paul Wertico, Mike Smith</div>
                                </div>
                            </div>
                            <div class="flex gap-4 items-start group">
                                <div class="w-2 h-2 rounded-full bg-terracotta mt-2 group-hover:scale-150 transition-transform"></div>
                                <div>
                                    <div class="text-white font-medium">The Bloom School of Jazz</div>
                                    <div class="text-sm text-sand/60">Under David Bloom</div>
                                </div>
                            </div>
                            <div class="flex gap-4 items-start group">
                                <div class="w-2 h-2 rounded-full bg-terracotta mt-2 group-hover:scale-150 transition-transform"></div>
                                <div>
                                    <div class="text-white font-medium">Alice S. Pfaelzer Conservatory</div>
                                    <div class="text-sm text-sand/60">Merit School of Music</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- The Escobar Pedagogy Section -->
    <section id="pedagogy" class="py-32 bg-deep-blue/30 relative overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-terracotta/5 via-transparent to-transparent"></div>
        
        <div class="max-w-7xl mx-auto px-6 relative z-10">
            <div class="text-center mb-20">
                <span class="text-terracotta text-sm tracking-[0.3em] uppercase font-semibold block mb-4">The Method</span>
                <h2 class="font-display text-5xl md:text-6xl text-white mb-6">The Escobar Pedagogy</h2>
                <p class="text-sand/70 max-w-2xl mx-auto text-lg font-serif italic">
                    Four pillars designed to transform students into complete, expressive, and intuitive musicians.
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Pillar 1 -->
                <div class="group bg-warm-black/50 backdrop-blur-sm border border-white/5 p-8 hover:border-terracotta/50 transition-all duration-500 hover:-translate-y-2">
                    <div class="w-12 h-12 rounded-full bg-terracotta/10 flex items-center justify-center mb-6 group-hover:bg-terracotta transition-colors">
                        <i data-lucide="flame" class="w-6 h-6 text-terracotta group-hover:text-white transition-colors"></i>
                    </div>
                    <div class="text-6xl font-display text-white/5 absolute top-4 right-4 group-hover:text-terracotta/20 transition-colors">01</div>
                    <h3 class="font-display text-2xl text-white mb-2">Feeling</h3>
                    <p class="text-terracotta text-xs uppercase tracking-widest mb-4">The Spark</p>
                    <p class="text-sand/70 text-sm leading-relaxed">
                        Before scales or chords, we connect with the sound. The emotional quality of music—the "bent" note that makes you wince, the groove that makes you move.
                    </p>
                </div>

                <!-- Pillar 2 -->
                <div class="group bg-warm-black/50 backdrop-blur-sm border border-white/5 p-8 hover:border-gold/50 transition-all duration-500 hover:-translate-y-2">
                    <div class="w-12 h-12 rounded-full bg-gold/10 flex items-center justify-center mb-6 group-hover:bg-gold transition-colors">
                        <i data-lucide="anchor" class="w-6 h-6 text-gold group-hover:text-warm-black transition-colors"></i>
                    </div>
                    <div class="text-6xl font-display text-white/5 absolute top-4 right-4 group-hover:text-gold/20 transition-colors">02</div>
                    <h3 class="font-display text-2xl text-white mb-2">Grounding</h3>
                    <p class="text-gold text-xs uppercase tracking-widest mb-4">The Roots</p>
                    <p class="text-sand/70 text-sm leading-relaxed">
                        Finding the "Clave"—the rhythmic and harmonic grammar that holds music together. Structure enables true creative freedom.
                    </p>
                </div>

                <!-- Pillar 3 -->
                <div class="group bg-warm-black/50 backdrop-blur-sm border border-white/5 p-8 hover:border-terracotta/50 transition-all duration-500 hover:-translate-y-2">
                    <div class="w-12 h-12 rounded-full bg-terracotta/10 flex items-center justify-center mb-6 group-hover:bg-terracotta transition-colors">
                        <i data-lucide="brain" class="w-6 h-6 text-terracotta group-hover:text-white transition-colors"></i>
                    </div>
                    <div class="text-6xl font-display text-white/5 absolute top-4 right-4 group-hover:text-terracotta/20 transition-colors">03</div>
                    <h3 class="font-display text-2xl text-white mb-2">Thinking</h3>
                    <p class="text-terracotta text-xs uppercase tracking-widest mb-4">The Craft</p>
                    <p class="text-sand/70 text-sm leading-relaxed">
                        Analysis meets intuition. Dissecting recordings, exploring harmonic movement, moving from playing notes to having a conversation.
                    </p>
                </div>

                <!-- Pillar 4 -->
                <div class="group bg-warm-black/50 backdrop-blur-sm border border-white/5 p-8 hover:border-gold/50 transition-all duration-500 hover:-translate-y-2">
                    <div class="w-12 h-12 rounded-full bg-gold/10 flex items-center justify-center mb-6 group-hover:bg-gold transition-colors">
                        <i data-lucide="users" class="w-6 h-6 text-gold group-hover:text-warm-black transition-colors"></i>
                    </div>
                    <div class="text-6xl font-display text-white/5 absolute top-4 right-4 group-hover:text-gold/20 transition-colors">04</div>
                    <h3 class="font-display text-2xl text-white mb-2">Connecting</h3>
                    <p class="text-gold text-xs uppercase tracking-widest mb-4">The Story</p>
                    <p class="text-sand/70 text-sm leading-relaxed">
                        Music lives in the world. Ensemble playing, stage presence, and finding your unique voice to tell your story.
                    </p>
                </div>
            </div>

            <!-- Workshop Arc -->
            <div class="mt-20 bg-warm-black/80 border border-white/10 p-8 md:p-12">
                <h3 class="font-display text-3xl text-white mb-8 text-center">The Workshop Arc</h3>
                <div class="grid md:grid-cols-4 gap-8 relative">
                    <div class="hidden md:block absolute top-8 left-0 right-0 h-px bg-gradient-to-r from-transparent via-terracotta/30 to-transparent"></div>
                    
                    <div class="text-center relative">
                        <div class="w-4 h-4 bg-terracotta rounded-full mx-auto mb-4 relative z-10 ring-4 ring-warm-black"></div>
                        <h4 class="text-white font-medium mb-2">Opening</h4>
                        <p class="text-xs text-sand/60 uppercase tracking-wider mb-2">Feeling</p>
                        <p class="text-sm text-sand/70">Deep listening to enter the sonic space</p>
                    </div>
                    <div class="text-center relative">
                        <div class="w-4 h-4 bg-gold rounded-full mx-auto mb-4 relative z-10 ring-4 ring-warm-black"></div>
                        <h4 class="text-white font-medium mb-2">Foundation</h4>
                        <p class="text-xs text-sand/60 uppercase tracking-wider mb-2">Grounding</p>
                        <p class="text-sm text-sand/70">Introducing essential tools and concepts</p>
                    </div>
                    <div class="text-center relative">
                        <div class="w-4 h-4 bg-terracotta rounded-full mx-auto mb-4 relative z-10 ring-4 ring-warm-black"></div>
                        <h4 class="text-white font-medium mb-2">Application</h4>
                        <p class="text-xs text-sand/60 uppercase tracking-wider mb-2">Thinking</p>
                        <p class="text-sm text-sand/70">Hands-on improvisation and exploration</p>
                    </div>
                    <div class="text-center relative">
                        <div class="w-4 h-4 bg-gold rounded-full mx-auto mb-4 relative z-10 ring-4 ring-warm-black"></div>
                        <h4 class="text-white font-medium mb-2">Integration</h4>
                        <p class="text-xs text-sand/60 uppercase tracking-wider mb-2">Connecting</p>
                        <p class="text-sm text-sand/70">Group performance and personal application</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Performance Section -->
    <section id="performance" class="py-32">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between items-end mb-16">
                <div>
                    <span class="text-terracotta text-sm tracking-[0.3em] uppercase font-semibold block mb-4">Performance</span>
                    <h2 class="font-display text-5xl text-white">Selected Collaborations</h2>
                </div>
                <p class="text-sand/60 max-w-md mt-4 md:mt-0 text-sm leading-relaxed">
                    From the Newport Jazz Festival to international tours, sharing stages with Grammy winners and cultural icons.
                </p>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-terracotta/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute inset-0 flex items-center justify-center opacity-20 group-hover:opacity-40 transition-opacity">
                        <i data-lucide="music" class="w-12 h-12 text-terracotta"></i>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Wynton Marsalis</div>
                        <div class="text-xs text-terracotta uppercase tracking-wider">Jazz at Lincoln Center</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-gold/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute inset-0 flex items-center justify-center opacity-20 group-hover:opacity-40 transition-opacity">
                        <i data-lucide="mic" class="w-12 h-12 text-gold"></i>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Esperanza Spalding</div>
                        <div class="text-xs text-gold uppercase tracking-wider">Bassist/Vocalist</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-terracotta/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute inset-0 flex items-center justify-center opacity-20 group-hover:opacity-40 transition-opacity">
                        <i data-lucide="theater" class="w-12 h-12 text-terracotta"></i>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Loren Allred</div>
                        <div class="text-xs text-terracotta uppercase tracking-wider">The Greatest Showman</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-gold/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute inset-0 flex items-center justify-center opacity-20 group-hover:opacity-40 transition-opacity">
                        <i data-lucide="crown" class="w-12 h-12 text-gold"></i>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Art Ensemble</div>
                        <div class="text-xs text-gold uppercase tracking-wider">Of Chicago</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-terracotta/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">George Garzone</div>
                        <div class="text-xs text-terracotta uppercase tracking-wider">Saxophone Legend</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-gold/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Joe Lovano</div>
                        <div class="text-xs text-gold uppercase tracking-wider">Grammy Winner</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-terracotta/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Louis Cato</div>
                        <div class="text-xs text-terracotta uppercase tracking-wider">Stay Human</div>
                    </div>
                </div>

                <div class="group relative aspect-square bg-warm-black border border-white/5 overflow-hidden hover:border-gold/30 transition-all">
                    <div class="absolute inset-0 bg-gradient-to-t from-warm-black to-transparent z-10"></div>
                    <div class="absolute bottom-0 left-0 right-0 p-4 z-20">
                        <div class="text-white font-display text-lg">Marquis Hill</div>
                        <div class="text-xs text-gold uppercase tracking-wider">Trumpet</div>
                    </div>
                </div>
            </div>

            <div class="mt-12 text-center">
                <p class="text-sand/50 text-sm mb-4">Also performed with: The Tavares, Jason Marsalis, Reggie Workman, Mayra Andrade, Kassav, Maria de Barros, Cesaria Evora Orchestra, and more.</p>
                <a href="https://www.youtube.com/@manny.escobarjazz" target="_blank" class="inline-flex items-center gap-2 text-terracotta hover:text-white transition-colors text-sm uppercase tracking-widest">
                    <i data-lucide="youtube" class="w-4 h-4"></i>
                    View Performance Archive
                </a>
            </div>
        </div>
    </section>

    <!-- Education & Institutions -->
    <section id="education" class="py-32 bg-gradient-to-b from-deep-blue/20 to-warm-black">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid lg:grid-cols-2 gap-16">
                <div>
                    <span class="text-terracotta text-sm tracking-[0.3em] uppercase font-semibold block mb-4">Education</span>
                    <h2 class="font-display text-5xl text-white mb-8">Teaching &<br>Leadership</h2>
                    <p class="text-sand/80 text-lg leading-relaxed mb-8 font-serif italic">
                        "Education is not the filling of a pail, but the lighting of a fire." 
                    </p>
                    <p class="text-sand/70 leading-relaxed mb-8">
                        Currently serving as adjunct faculty at Trinity Academy for the Performing Arts and the Rhode Island Philharmonic Music School. Former Music Director at Providence Country Day School and Jazz History lecturer at the Zeiterion Theater.
                    </p>
                    <div class="flex gap-4">
                        <div class="px-6 py-3 bg-terracotta/10 border border-terracotta/30 text-terracotta text-sm font-medium">
                            2024 Artist in Residence
                        </div>
                        <div class="px-6 py-3 bg-gold/10 border border-gold/30 text-gold text-sm font-medium">
                            New Bedford Whaling Museum
                        </div>
                    </div>
                </div>

                <div class="space-y-4">
                    <h3 class="font-display text-2xl text-white mb-6">Institutional Affiliations</h3>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">AS220</div>
                            <div class="text-xs text-sand/50">Providence, RI</div>
                        </div>
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">Rhode Island Philharmonic</div>
                            <div class="text-xs text-sand/50">Music School</div>
                        </div>
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">Trinity Academy</div>
                            <div class="text-xs text-sand/50">Performing Arts</div>
                        </div>
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">Brown University</div>
                            <div class="text-xs text-sand/50">Africana Studies Dept.</div>
                        </div>
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">Providence Conservatory</div>
                            <div class="text-xs text-sand/50">Lab School (Founder)</div>
                        </div>
                        <div class="bg-warm-black/50 border border-white/5 p-4 hover:border-terracotta/30 transition-colors">
                            <div class="text-white font-medium">Zeiterion Theater</div>
                            <div class="text-xs text-sand/50">Creative Classroom</div>
                        </div>
                    </div>

                    <div class="mt-8 pt-8 border-t border-white/10">
                        <h4 class="text-white font-medium mb-4">Certifications</h4>
                        <div class="flex flex-wrap gap-2">
                            <span class="px-3 py-1 bg-white/5 text-sand/70 text-xs rounded-full">Logic Pro Certified</span>
                            <span class="px-3 py-1 bg-white/5 text-sand/70 text-xs rounded-full">Reason Studios Certified</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact / CTA -->
    <section id="contact" class="py-32 relative overflow-hidden">
        <div class="absolute inset-0 bg-terracotta/5"></div>
        <div class="absolute top-0 left-0 w-full h-px bg-gradient-to-r from-transparent via-terracotta/50 to-transparent"></div>
        
        <div class="max-w-4xl mx-auto px-6 text-center relative z-10">
            <h2 class="font-display text-5xl md:text-6xl text-white mb-6">Let's Create Together</h2>
            <p class="text-sand/70 text-lg mb-12 max-w-2xl mx-auto">
                Whether you're seeking private instruction, workshop facilitation, or collaboration, let's explore how music can transform your community.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 justify-center mb-12">
                <a href="mailto:contact@escobarjazz.com" class="px-10 py-4 bg-terracotta text-white font-medium tracking-wider uppercase text-sm hover:bg-white hover:text-warm-black transition-all duration-300">
                    Book a Consultation
                </a>
                <a href="#" class="px-10 py-4 border border-white/20 text-white font-medium tracking-wider uppercase text-sm hover:border-gold hover:text-gold transition-all duration-300">
                    Download EPK
                </a>
            </div>

            <div class="flex justify-center gap-8">
                <a href="https://instagram.com/manny.escobarjazz" target="_blank" class="w-12 h-12 rounded-full border border-white/10 flex items-center justify-center text-sand hover:border-terracotta hover:text-terracotta transition-all">
                    <i data-lucide="instagram" class="w-5 h-5"></i>
                </a>
                <a href="https://tiktok.com/@manny.escobarjazz" target="_blank" class="w-12 h-12 rounded-full border border-white/10 flex items-center justify-center text-sand hover:border-terracotta hover:text-terracotta transition-all">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z"/></svg>
                </a>
                <a href="https://youtube.com/@manny.escobarjazz" target="_blank" class="w-12 h-12 rounded-full border border-white/10 flex items-center justify-center text-sand hover:border-terracotta hover:text-terracotta transition-all">
                    <i data-lucide="youtube" class="w-5 h-5"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black py-12 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center gap-6">
            <div class="font-display text-2xl tracking-wider text-white">
                ESCOBAR<span class="text-terracotta">.</span>
            </div>
            <div class="text-sand/40 text-sm">
                &copy; 2024 Emmanuel Escobar. All rights reserved.
            </div>
            <div class="text-sand/40 text-xs uppercase tracking-widest">
                Jazz • Education • Heritage
            </div>
        </div>
    </footer>

    <script>
        // Initialize Lucide icons
        lucide.createIcons();

        // Mobile menu toggle
        function toggleMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('nav-blur', 'bg-warm-black/80', 'border-b', 'border-white/5');
                navbar.classList.remove('py-6');
                navbar.classList.add('py-4');
            } else {
                navbar.classList.remove('nav-blur', 'bg-warm-black/80', 'border-b', 'border-white/5');
                navbar.classList.remove('py-4');
                navbar.classList.add('py-6');
            }
        });

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Intersection Observer for reveal animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all cards and sections
        document.querySelectorAll('.group').forEach((el, index) => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = `opacity 0.6s ease ${index * 0.1}s, transform 0.6s ease ${index * 0.1}s`;
            observer.observe(el);
        });
    </script>
</body>
</html>
