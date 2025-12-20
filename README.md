# repairshop.com
<!DOCTYPE html>
<html lang="en-PH">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vehicle Repair Shop PH - Vehicle Repair Shop</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Custom Tailwind Config -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#0F52BA', // Philippine blue accent
                        secondary: '#FF7F00', // Sunset orange (Pinoy vibe)
                        dark: '#1A1A2E',
                        light: '#F9FBFF'
                    },
                    fontFamily: {
                        inter: ['Inter', 'sans-serif']
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' }
                        }
                    },
                    animation: {
                        fadeIn: 'fadeIn 0.3s ease-in-out'
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .shadow-pinoy {
                box-shadow: 0 4px 20px rgba(15, 82, 186, 0.1);
            }
            .text-bayanihan {
                text-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
            }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
<body class="font-inter bg-light text-dark">
    <!-- Navigation Bar -->
    <header id="navbar" class="fixed w-full top-0 z-50 bg-white/95 backdrop-blur-sm shadow-sm transition-all duration-300">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <a href="#" class="flex items-center gap-2">
                <i class="fa-solid fa-wrench text-primary text-2xl"></i>
                <span class="text-xl font-bold text-primary">AutoFix PH</span>
            </a>

            <!-- Desktop Menu -->
            <nav class="hidden md:flex items-center gap-8">
                <a href="#home" class="font-medium hover:text-primary transition-colors">Home</a>
                <a href="#services" class="font-medium hover:text-primary transition-colors">Mga Serbisyo</a>
                <a href="#contact" class="font-medium hover:text-primary transition-colors">Kontakto</a>
                <button id="loginBtn" class="px-4 py-2 border border-primary text-primary rounded-md hover:bg-primary/5 transition-colors">Mag-login</button>
                <button id="signupBtn" class="px-4 py-2 bg-primary text-white rounded-md hover:bg-primary/90 transition-colors">Mag-sign up</button>
            </nav>

            <!-- Mobile Menu Button -->
            <button id="mobileMenuBtn" class="md:hidden text-dark text-xl">
                <i class="fa-solid fa-bars"></i>
            </button>
        </div>

        <!-- Mobile Menu -->
        <div id="mobileMenu" class="md:hidden hidden bg-white border-t animate-fadeIn">
            <div class="container mx-auto px-4 py-3 flex flex-col gap-4">
                <a href="#home" class="font-medium hover:text-primary transition-colors py-2">Home</a>
                <a href="#services" class="font-medium hover:text-primary transition-colors py-2">Mga Serbisyo</a>
                <a href="#contact" class="font-medium hover:text-primary transition-colors py-2">Kontakto</a>
                <button id="mobileLoginBtn" class="px-4 py-2 border border-primary text-primary rounded-md hover:bg-primary/5 transition-colors">Mag-login</button>
                <button id="mobileSignupBtn" class="px-4 py-2 bg-primary text-white rounded-md hover:bg-primary/90 transition-colors">Mag-sign up</button>
            </div>
        </div>
    </header>

    <!-- Hero Section (Philippines-Focused) -->
    <section id="home" class="pt-24 pb-16 md:pt-32 md:pb-24 bg-gradient-to-br from-primary/5 to-light">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center gap-8 md:gap-16">
            <div class="w-full md:w-1/2 space-y-6">
                <h1 class="text-[clamp(2rem,5vw,3.5rem)] font-bold leading-tight text-bayanihan">
                    Maaasahan na <span class="text-primary">Pagsasaayos ng Sasakyan</span> sa Pilipinas
                </h1>
                <p class="text-gray-600 text-lg">
                    Mabilis, tapat, at may abot-kayang halaga (₱) — para sa lahat ng uri ng sasakyan. May 24/7 suporta at secure na pag-login para sa iyong mga booking.
                </p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <a href="#services" class="px-6 py-3 bg-primary text-white rounded-md hover:bg-primary/90 transition-colors text-center">
                        Tingnan ang Mga Serbisyo
                    </a>
                    <a href="#loginBtn" class="px-6 py-3 border border-primary text-primary rounded-md hover:bg-primary/5 transition-colors text-center">
                        Mag-login Para Mag-book
                    </a>
                </div>
                <div class="flex flex-wrap items-center gap-4 text-gray-500">
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-check-circle text-secondary"></i>
                        <span>Serbisyo sa Parehong Araw</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-check-circle text-secondary"></i>
                        <span>Garantiya sa Gawain (30 Araw)</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-check-circle text-secondary"></i>
                        <span>Mga Sertipikadong Teknikyano</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-check-circle text-secondary"></i>
                        <span>Tanggap ang GCash/PayMaya</span>
                    </div>
                </div>
            </div>
            <div class="w-full md:w-1/2">
                <img src="https://images.unsplash.com/photo-1581362574573-311230236164?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" 
                     alt="Teknikyano na Nag-aayos ng Sasakyan" 
                     class="w-full h-auto rounded-lg shadow-pinoy">
            </div>
        </div>
    </section>

    <!-- Services Section (Taglish) -->
    <section id="services" class="py-16 md:py-24">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12 space-y-4">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-bayanihan">Mga <span class="text-primary">Serbisyo Namin</span></h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Kumpleto at abot-kayang serbisyo para sa lahat ng uri ng sasakyan — mula sa jeep hanggang sa private car.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service 1 -->
                <div class="bg-white rounded-lg shadow-pinoy p-6 hover:shadow-lg transition-shadow group">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary/20 transition-colors">
                        <i class="fa-solid fa-car text-primary text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Pangkalahatang Pagpapanatili</h3>
                    <p class="text-gray-600 mb-3">Oil change, pag-ikot ng gulong, pagsusuri ng preno, at pagpapalakas ng likido.</p>
                    <p class="text-secondary font-medium mb-4">Mga Halaga: ₱800 - ₱2,500</p>
                    <a href="#loginBtn" class="text-primary font-medium flex items-center gap-1 hover:underline">
                        Mag-book (Kailangan ng Login) <i class="fa-solid fa-arrow-right text-sm"></i>
                    </a>
                </div>

                <!-- Service 2 -->
                <div class="bg-white rounded-lg shadow-pinoy p-6 hover:shadow-lg transition-shadow group">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary/20 transition-colors">
                        <i class="fa-solid fa-engine text-primary text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Pag-aayos ng Engine</h3>
                    <p class="text-gray-600 mb-3">Diagnostiko, tune-up, pagpapalit ng sinturon, at malaking pag-aayos ng engine.</p>
                    <p class="text-secondary font-medium mb-4">Mga Halaga: ₱3,000 - ₱15,000</p>
                    <a href="#loginBtn" class="text-primary font-medium flex items-center gap-1 hover:underline">
                        Mag-book (Kailangan ng Login) <i class="fa-solid fa-arrow-right text-sm"></i>
                    </a>
                </div>

                <!-- Service 3 -->
                <div class="bg-white rounded-lg shadow-pinoy p-6 hover:shadow-lg transition-shadow group">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary/20 transition-colors">
                        <i class="fa-solid fa-battery-full text-primary text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Elektrisidad & Baterya</h3>
                    <p class="text-gray-600 mb-3">Pagsusuri ng baterya, pag-aayos ng kable, serbisyo ng alternator, at pag-aayos ng sistema.</p>
                    <p class="text-secondary font-medium mb-4">Mga Halaga: ₱1,200 - ₱8,000</p>
                    <a href="#loginBtn" class="text-primary font-medium flex items-center gap-1 hover:underline">
                        Mag-book (Kailangan ng Login) <i class="fa-solid fa-arrow-right text-sm"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section (Philippine Details) -->
    <section id="contact" class="py-16 md:py-24 bg-primary/5">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12 space-y-4">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-bayanihan">Kontakto <span class="text-primary">Namin</span></h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Tawagan o mensahe kami — bukas mula Lunes hanggang Linggo, 7AM hanggang 7PM (PHT).</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white rounded-lg shadow-pinoy p-6 text-center">
                    <i class="fa-solid fa-map-marker-alt text-primary text-3xl mb-4"></i>
                    <h3 class="text-lg font-semibold mb-2">Lokasyon</h3>
                    <p class="text-gray-600">123 Main St., Barangay Pag-asa, Quezon City, Metro Manila</p>
                </div>

                <div class="bg-white rounded-lg shadow-pinoy p-6 text-center">
                    <i class="fa-solid fa-phone text-primary text-3xl mb-4"></i>
                    <h3 class="text-lg font-semibold mb-2">Tawag</h3>
                    <p class="text-gray-600">+63 917 123 4567 <br> +63 2 8765 4321</p>
                </div>

                <div class="bg-white rounded-lg shadow-pinoy p-6 text-center">
                    <i class="fa-solid fa-envelope text-primary text-3xl mb-4"></i>
                    <h3 class="text-lg font-semibold mb-2">Email & Bayad</h3>
                    <p class="text-gray-600">info@autofixph.com <br> GCash/PayMaya: 0917 123 4567</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Login Modal -->
    <div id="loginModal" class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 hidden animate-fadeIn">
        <div class="bg-white rounded-lg shadow-lg w-full max-w-md p-6">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-bold text-primary">Mag-login sa AutoFix PH</h3>
                <button id="closeLoginModal" class="text-gray-500 hover:text-dark text-xl">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form id="loginForm" class="space-y-4">
                <div>
                    <label for="loginEmail" class="block text-gray-700 mb-1">Email o Numero ng Telepono</label>
                    <input type="text" id="loginEmail" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary" placeholder="example@gmail.com o +63 917..." required>
                </div>

                <div>
                    <label for="loginPassword" class="block text-gray-700 mb-1">Password</label>
                    <input type="password" id="loginPassword" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary" placeholder="••••••••" required>
                    <div class="flex justify-end mt-1">
                        <a href="#" class="text-primary text-sm hover:underline">Kalimutan ang Password?</a>
                    </div>
                </div>

                <button type="submit" class="w-full px-4 py-2 bg-primary text-white rounded-md hover:bg-primary/90 transition-colors">
                    Mag-login
                </button>

                <div class="text-center text-gray-600">
                    <p>Hindi pa may account? <a href="#" id="switchToSignup" class="text-primary hover:underline">Mag-sign up dito</a></p>
                </div>
            </form>
        </div>
    </div>

    <!-- Signup Modal -->
    <div id="signupModal" class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 hidden animate-fadeIn">
        <div class="bg-white rounded-lg shadow-lg w-full max-w-md p-6">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl
                
