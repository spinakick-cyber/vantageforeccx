<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vantage Forex | Professional Trading Platform</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            font-family: 'Inter', sans-serif;
        }
        .mono {
            font-family: 'JetBrains Mono', monospace;
        }
        .glass {
            background: rgba(17, 24, 39, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .glass-light {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .gradient-text {
            background: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .glow {
            box-shadow: 0 0 20px rgba(59, 130, 246, 0.3);
        }
        .animate-float {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        .ticker-item {
            animation: ticker 30s linear infinite;
        }
        @keyframes ticker {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .hidden-section {
            display: none;
        }
        .active-section {
            display: block;
        }
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #3b82f6;
            border-radius: 4px;
        }
        .chart-container {
            height: 600px;
            width: 100%;
        }
        .btn-hover {
            transition: all 0.3s ease;
        }
        .btn-hover:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(59, 130, 246, 0.4);
        }
        .input-field {
            background: rgba(30, 41, 59, 0.8);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }
        .input-field:focus {
            border-color: #3b82f6;
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
            outline: none;
        }
        .telegram-pulse {
            animation: pulse-blue 2s infinite;
        }
        @keyframes pulse-blue {
            0% { box-shadow: 0 0 0 0 rgba(59, 130, 246, 0.7); }
            70% { box-shadow: 0 0 0 20px rgba(59, 130, 246, 0); }
            100% { box-shadow: 0 0 0 0 rgba(59, 130, 246, 0); }
        }
    </style>
</head>
<body class="bg-slate-950 text-white overflow-x-hidden">

    <!-- Live Market Ticker -->
    <div class="bg-slate-900 border-b border-slate-800 overflow-hidden whitespace-nowrap py-2">
        <div class="ticker-item inline-flex space-x-8 text-sm mono">
            <span class="text-green-400">EUR/USD 1.0845 <i class="fas fa-caret-up"></i> +0.23%</span>
            <span class="text-red-400">GBP/USD 1.2634 <i class="fas fa-caret-down"></i> -0.15%</span>
            <span class="text-green-400">USD/JPY 149.82 <i class="fas fa-caret-up"></i> +0.45%</span>
            <span class="text-green-400">AUD/USD 0.6543 <i class="fas fa-caret-up"></i> +0.12%</span>
            <span class="text-red-400">USD/CAD 1.3542 <i class="fas fa-caret-down"></i> -0.08%</span>
            <span class="text-green-400">XAU/USD 2145.80 <i class="fas fa-caret-up"></i> +0.89%</span>
            <span class="text-red-400">BTC/USD 67432.50 <i class="fas fa-caret-down"></i> -1.23%</span>
            <span class="text-green-400">EUR/USD 1.0845 <i class="fas fa-caret-up"></i> +0.23%</span>
            <span class="text-red-400">GBP/USD 1.2634 <i class="fas fa-caret-down"></i> -0.15%</span>
            <span class="text-green-400">USD/JPY 149.82 <i class="fas fa-caret-up"></i> +0.45%</span>
            <span class="text-green-400">AUD/USD 0.6543 <i class="fas fa-caret-up"></i> +0.12%</span>
            <span class="text-red-400">USD/CAD 1.3542 <i class="fas fa-caret-down"></i> -0.08%</span>
            <span class="text-green-400">XAU/USD 2145.80 <i class="fas fa-caret-up"></i> +0.89%</span>
            <span class="text-red-400">BTC/USD 67432.50 <i class="fas fa-caret-down"></i> -1.23%</span>
        </div>
    </div>

    <!-- Navigation -->
    <nav class="glass sticky top-0 z-50 px-6 py-4">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-3 cursor-pointer" onclick="showSection('landing')">
                <div class="w-10 h-10 bg-gradient-to-br from-blue-500 to-purple-600 rounded-lg flex items-center justify-center">
                    <i class="fas fa-chart-line text-white text-xl"></i>
                </div>
                <span class="text-2xl font-bold tracking-tight">VANTAGE<span class="gradient-text">FOREX</span></span>
            </div>
            
            <div class="hidden md:flex items-center space-x-8">
                <button onclick="showSection('landing')" class="hover:text-blue-400 transition">Markets</button>
                <button onclick="showSection('landing')" class="hover:text-blue-400 transition">Trading</button>
                <button onclick="showSection('landing')" class="hover:text-blue-400 transition">Analysis</button>
                <button onclick="showSection('landing')" class="hover:text-blue-400 transition">Education</button>
            </div>

            <div class="flex items-center space-x-4" id="nav-auth-buttons">
                <button onclick="showSection('login')" class="hidden md:block px-6 py-2 rounded-full border border-slate-600 hover:border-blue-500 hover:text-blue-400 transition">
                    Log In
                </button>
                <button onclick="showSection('signup')" class="px-6 py-2 rounded-full bg-blue-600 hover:bg-blue-500 btn-hover font-semibold">
                    Sign Up
                </button>
            </div>
            
            <!-- Logged In User Display (Hidden by default) -->
            <div id="user-menu" class="hidden items-center space-x-4">
                <div class="flex items-center space-x-2 glass px-4 py-2 rounded-full">
                    <div class="w-8 h-8 bg-gradient-to-br from-green-400 to-blue-500 rounded-full flex items-center justify-center">
                        <i class="fas fa-user text-sm"></i>
                    </div>
                    <span id="username-display" class="font-medium">Trader</span>
                </div>
                <button onclick="logout()" class="text-red-400 hover:text-red-300 transition">
                    <i class="
