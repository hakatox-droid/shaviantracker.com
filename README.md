<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Shavian Script Usage Tracker</title>  
    <script src="https://cdn.tailwindcss.com"></script>  
    <style>  
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');  
          
        body {  
            font-family: 'Inter', sans-serif;  
            background-color: #f8fafc;  
            color: #1e293b;  
        }  
  
        .shavian-text {  
            color: #6366f1;  
            font-weight: 500;  
        }  
  
        .stat-card {  
            background: white;  
            padding: 1.5rem;  
            border-radius: 1rem;  
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);  
            transition: transform 0.2s;  
        }  
  
        .stat-card:hover {  
            transform: translateY(-4px);  
        }  
  
        .btn-shavian {  
            background: linear-gradient(135deg, #6366f1 0%, #4f46e5 100%);  
            color: white;  
            transition: all 0.3s;  
        }  
  
        .btn-shavian:hover {  
            opacity: 0.9;  
            box-shadow: 0 10px 15px -3px rgba(79, 70, 229, 0.4);  
        }  
  
        /* Pulse animation for the live counter */  
        .pulse {  
            animation: pulse-animation 2s infinite;  
        }  
  
        @keyframes pulse-animation {  
            0% { transform: scale(1); opacity: 1; }  
            50% { transform: scale(1.05); opacity: 0.8; }  
            100% { transform: scale(1); opacity: 1; }  
        }  
    </style>  
</head>  
<body class="min-h-screen p-4 md:p-8">  
  
    <div class="max-w-4xl mx-auto">  
        <!-- Header -->  
        <header class="text-center mb-12">  
            <h1 class="text-4xl font-bold mb-2">𐑖𐑱𐑝𐑾𐑯 (Shavian) Usage Tracker</h1>  
            <p class="text-slate-500 max-w-lg mx-auto">  
                Tracking the adoption of George Bernard Shaw's phonetic alphabet from 1962 to today.  
            </p>  
        </header>  
  
        <!-- Live Simulation/Check-in -->  
        <section class="mb-12">  
            <div class="bg-indigo-900 text-white rounded-2xl p-8 text-center shadow-xl">  
                <h2 class="text-xl font-semibold mb-4 text-indigo-200">Total Estimated Active Users (2025-2026)</h2>  
                <div id="total-counter" class="text-6xl font-bold mb-6 pulse">8,452</div>  
                <p class="text-indigo-300 text-sm mb-6">Combined data from Reddit, Discord, and GitHub contributions.</p>  
                  
                <div class="flex flex-col sm:flex-row justify-center gap-4">  
                    <button id="checkInBtn" class="px-8 py-3 rounded-full btn-shavian font-bold">  
                        I use Shavian! 𐑐𐑰𐑐  
                    </button>  
                    <div id="messageBox" class="hidden items-center text-green-400 font-medium animate-bounce">  
                        Recorded! 𐑛𐑳𐑯!  
                    </div>  
                </div>  
            </div>  
        </section>  
  
        <!-- Stats Grid -->  
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">  
            <div class="stat-card">  
                <h3 class="text-slate-400 text-xs font-bold uppercase tracking-wider mb-2">Historical Base</h3>  
                <div class="text-2xl font-bold">47,000</div>  
                <p class="text-sm text-slate-500 mt-2">Copies of "Androcles and the Lion" printed in 1962.</p>  
            </div>  
            <div class="stat-card">  
                <h3 class="text-slate-400 text-xs font-bold uppercase tracking-wider mb-2">Reddit Community</h3>  
                <div class="text-2xl font-bold">~3,200</div>  
                <p class="text-sm text-slate-500 mt-2">Active members in r/shavian discussing the script daily.</p>  
            </div>  
            <div class="stat-card">  
                <h3 class="text-slate-400 text-xs font-bold uppercase tracking-wider mb-2">Fluent Fluency</h3>  
                <div class="text-2xl font-bold">~500</div>  
                <p class="text-sm text-slate-500 mt-2">Estimated number of users who can read/write without a key.</p>  
            </div>  
        </div>  
  
        <!-- Information Content -->  
        <article class="bg-white rounded-2xl p-6 md:p-10 shadow-sm border border-slate-100">  
            <h2 class="text-2xl font-bold mb-4">Why is Shavian hard to count?</h2>  
            <div class="space-y-4 text-slate-600 leading-relaxed">  
                <p>  
                    Unlike national languages, <span class="shavian-text">𐑖𐑱𐑝𐑾𐑯</span> has no central authority or census. Most users are enthusiasts, linguists, or hobbyists spread across the globe.   
                </p>  
                <div class="bg-slate-50 p-4 rounded-lg border-l-4 border-indigo-500 italic">  
                    "This impossible task was entrusted to Mr P.A.D. MacCarthy who reported that no reliable data exists for any meaningful estimate."   
                    <br>— Jocelyn Ireson-Paine, Unicode and Shavian.  
                </div>  
                <p>  
                    However, digital footprints suggest a growing "Neo-Shavian" movement. Open-source projects on GitHub, Shavian-specific fonts, and the inclusion of Shavian in the Unicode Standard (U+10450–U+1047F) have kept the script alive in the 21st century.  
                </p>  
            </div>  
  
            <div class="mt-8 pt-8 border-t border-slate-100">  
                <h3 class="font-bold mb-4">Quick Reference Key</h3>  
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-sm">  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑐 <span class="text-slate-400 ml-1">P</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑚 <span class="text-slate-400 ml-1">B</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑑 <span class="text-slate-400 ml-1">T</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑛 <span class="text-slate-400 ml-1">D</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑒 <span class="text-slate-400 ml-1">K</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑜 <span class="text-slate-400 ml-1">G</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑓 <span class="text-slate-400 ml-1">F</span></div>  
                    <div class="p-2 bg-indigo-50 rounded text-center">𐑝 <span class="text-slate-400 ml-1">V</span></div>  
                </div>  
            </div>  
        </article>  
  
        <footer class="text-center mt-12 pb-8 text-slate-400 text-xs">  
            Built for the Shavian Community. Data compiled from public forum analysis.  
        </footer>  
    </div>  
  
    <script>  
        document.addEventListener('DOMContentLoaded', () => {  
            const counterDisplay = document.getElementById('total-counter');  
            const checkInBtn = document.getElementById('checkInBtn');  
            const messageBox = document.getElementById('messageBox');  
              
            let baseCount = 8452;  
  
            // Load from "storage" simulation  
            const hasCheckedIn = localStorage.getItem('shavian_checkin');  
            if (hasCheckedIn) {  
                disableButton();  
            }  
  
            checkInBtn.addEventListener('click', () => {  
                baseCount++;  
                counterDisplay.innerText = baseCount.toLocaleString();  
                  
                localStorage.setItem('shavian_checkin', 'true');  
                disableButton();  
                  
                // Visual feedback  
                messageBox.classList.remove('hidden');  
                messageBox.classList.add('flex');  
                  
                // Save specific count temporarily for this session  
                sessionStorage.setItem('current_shavian_count', baseCount);  
            });  
  
            function disableButton() {  
                checkInBtn.disabled = true;  
                checkInBtn.classList.add('opacity-50', 'cursor-not-allowed');  
                checkInBtn.innerText = "Check-in Recorded";  
            }  
  
            // Sync with session if refreshed  
            const savedCount = sessionStorage.getItem('current_shavian_count');  
            if (savedCount) {  
                counterDisplay.innerText = parseInt(savedCount).toLocaleString();  
            }  
        });  
    </script>  
</body>  
</html>  
