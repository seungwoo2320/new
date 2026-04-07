# new
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="utf-8"/>
    <meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" name="viewport"/>
    <title>학업 산책 • 모바일 미리보기</title>
    
    <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Be+Vietnam+Pro:wght@400;500;600&display=swap" rel="stylesheet"/>
    <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet"/>

    <script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        content: ["*"],
        theme: {
          extend: {
            colors: { /* 기존 색상 유지 */ },
            fontFamily: {
              "headline": ["Plus Jakarta Sans"],
              "body": ["Be Vietnam Pro"]
            }
          }
        }
      }
    </script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Be+Vietnam+Pro:wght@400;500;600&display=swap');
        
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        
        body {
            font-family: 'Be Vietnam Pro', sans-serif;
            background: #111111;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 100dvh;
            margin: 0;
            padding: 20px;
        }
        
        .phone-frame {
            width: 390px;
            height: 844px;
            background: #f9f9fe;
            border-radius: 68px;
            box-shadow: 0 0 0 12px #1f1f1f, 0 0 0 16px #2a2a2a, 0 30px 60px -10px rgba(0,0,0,0.6);
            position: relative;
            overflow: hidden;
            border: 14px solid #1f1f1f;
        }
        
        .dynamic-island {
            position: absolute;
            top: 14px;
            left: 50%;
            transform: translateX(-50%);
            width: 130px;
            height: 28px;
            background: #111111;
            border-radius: 9999px;
            z-index: 50;
        }
        
        .screen {
            width: 100%;
            height: 100%;
            background: #f9f9fe;
            border-radius: 54px;
            overflow: hidden;
            position: relative;
        }
        
        .status-bar {
            height: 44px;
            background: transparent;
            display: flex;
            align-items: center;
            padding: 0 24px;
            font-size: 13px;
            color: #24667f;
        }
    </style>
</head>
<body>

    <div class="phone-frame">
        <div class="dynamic-island"></div>

        <div class="screen flex flex-col">

            <!-- Status Bar -->
            <div class="status-bar">
                <div class="flex-1">9:41</div>
                <div class="flex items-center gap-3">
                    <span class="material-symbols-outlined text-sm">signal_cellular_alt</span>
                    <span class="material-symbols-outlined text-sm">wifi</span>
                    <span class="material-symbols-outlined text-sm">battery_full</span>
                </div>
            </div>

            <!-- TopAppBar -->
            <header class="flex justify-between items-center px-5 py-3 border-b border-surface-container-low bg-[#f9f9fe]">
                <div class="flex items-center gap-3">
                    <button class="text-[#24667f] active:scale-95 transition-all">
                        <span class="material-symbols-outlined text-3xl">menu</span>
                    </button>
                    <h1 class="font-['Plus_Jakarta_Sans'] font-bold text-2xl tracking-tight text-[#24667f]">학업 산책</h1>
                </div>
                <div class="w-9 h-9 rounded-2xl overflow-hidden ring-2 ring-primary-container shadow-sm">
                    <img alt="프로필" class="w-full h-full object-cover" 
                         src="https://lh3.googleusercontent.com/aida-public/AB6AXuDgsHSnIl05uCWbN1PUZHYXMNnDMJmngSYqAP0m2MMNOBZBXedHqT1WHqWpK4tfTjig1GrsKCBemyNw2poNaiSrKAv1YUIxO-PMSne3nCAmq7hbu4qEnQbAEAWzl-DZVnK67i2vqPLSaSeVgPoQF8rUZ3J32fNXQwr_Dg8XYwCPR_kNxObEaZULAvdQE-xqWAJm0mu1JAgqPWDNwx5QS0m4cHz6S9vGo10dP4267OirrIMkPpEaS4GlmU5WYsP6FeK1Vwagfmkmv1k"/>
                </div>
            </header>

            <!-- Main Content -->
            <main class="flex-1 px-5 pt-6 pb-4 space-y-8 overflow-y-auto">
                <!-- 기존 홈 화면 내용 (Welcome, Calendar, Focus, To-Do 등) -->
                <!-- 필요에 따라 그대로 유지하거나 간단히 유지했습니다 -->
                <section class="space-y-2">
                    <p class="text-on-surface-variant font-medium text-sm">2024년 5월 23일 목요일</p>
                    <h2 class="text-[28px] leading-tight font-headline font-extrabold tracking-tight text-on-surface">
                        안녕하세요, 지훈님!<br/>오늘의 산책을 시작해볼까요?
                    </h2>
                </section>

                <!-- 다른 섹션들 (Mini Calendar, Focus, To-Do 등) 생략 가능 -->
                <!-- 실제로는 이전에 만든 내용을 여기에 넣으시면 됩니다 -->

            </main>

            <!-- Bottom Navigation -->
            <nav class="bg-white/95 backdrop-blur-2xl border-t border-surface-container-low py-2 px-4">
                <div class="flex justify-around items-center">
                    <a href="#" class="flex flex-col items-center justify-center text-[#5b5f68] py-2 px-4 rounded-2xl hover:bg-surface-container-low transition-all">
                        <span class="material-symbols-outlined text-2xl">home</span>
                        <span class="text-[10px] font-medium mt-0.5">홈</span>
                    </a>
                    
                    <a href="#" class="flex flex-col items-center justify-center text-[#5b5f68] py-2 px-4 rounded-2xl hover:bg-surface-container-low transition-all">
                        <span class="material-symbols-outlined text-2xl">check_circle</span>
                        <span class="text-[10px] font-medium mt-0.5">할 일</span>
                    </a>
                    
                    <a href="#" class="flex flex-col items-center justify-center text-[#5b5f68] py-2 px-4 rounded-2xl hover:bg-surface-container-low transition-all">
                        <span class="material-symbols-outlined text-2xl">calendar_month</span>
                        <span class="text-[10px] font-medium mt-0.5">캘린더</span>
                    </a>
                    
                    <!-- 고객소개 버튼 (클릭 시 페르소나 모달 열림) -->
                    <button onclick="showPersona()" 
                            class="flex flex-col items-center justify-center text-[#5b5f68] py-2 px-4 rounded-2xl hover:bg-surface-container-low transition-all">
                        <span class="material-symbols-outlined text-2xl">group</span>
                        <span class="text-[10px] font-medium mt-0.5">고객소개</span>
                    </button>
                </div>
            </nav>

            <!-- FAB -->
            <button class="absolute bottom-28 right-5 w-16 h-16 bg-gradient-to-br from-primary to-primary-dim text-white rounded-3xl shadow-2xl flex items-center justify-center active:scale-90 transition-all z-40">
                <span class="material-symbols-outlined text-4xl">add_task</span>
            </button>

        </div>
    </div>

    <!-- 고객 페르소나 모달 -->
    <div id="personaModal" class="hidden fixed inset-0 bg-black/70 z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full max-h-[90vh] overflow-hidden shadow-2xl">
            
            <!-- 모달 헤더 -->
            <div class="relative">
                <img src="https://i.imgur.com/5z3vK8P.jpeg" 
                     alt="서하린" 
                     class="w-full h-80 object-cover">
                <button onclick="hidePersona()" 
                        class="absolute top-4 right-4 w-9 h-9 bg-black/50 hover:bg-black/70 text-white rounded-full flex items-center justify-center transition-all">
                    ✕
                </button>
            </div>

            <div class="p-7 space-y-6 overflow-y-auto max-h-[calc(90vh-320px)]">
                <div>
                    <h2 class="text-3xl font-bold">서하린</h2>
                    <p class="text-gray-600">29세 · 프리랜서 일러스트레이터 & 브랜드 아티스트</p>
                </div>

                <div class="space-y-4 text-sm">
                    <p>감성적이면서도 프로페셔널한 29세 여성 아티스트입니다. 자연광이 아름다운 공간에서 작업하고, 예쁜 사진을 찍으며 창작 에너지를 충전하는 것을 좋아해요.</p>
                    
                    <div class="pt-4 border-t">
                        <p class="italic text-gray-700">"작업할 때 공간 자체가 영감이 되어야 해요. 빛이 예쁘게 들어오고, 내가 앉아 있는 순간이 사진으로 남기고 싶을 정도로 아름다운 곳이 필요해요."</p>
                    </div>
                </div>
            </div>

            <div class="p-5 border-t flex justify-center">
                <button onclick="hidePersona()" 
                        class="px-8 py-3 bg-gray-100 hover:bg-gray-200 rounded-2xl font-medium transition-all">
                    닫기
                </button>
            </div>
        </div>
    </div>

    <script>
        function showPersona() {
            document.getElementById('personaModal').classList.remove('hidden');
            document.getElementById('personaModal').classList.add('flex');
        }
        
        function hidePersona() {
            const modal = document.getElementById('personaModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }
        
        // ESC 키로 모달 닫기
        document.addEventListener('keydown', function(e) {
            if (e.key === "Escape") {
                hidePersona();
            }
        });
    </script>

</body>
</html>
