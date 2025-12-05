[idnex.html](https://github.com/user-attachments/files/23952985/idnex.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HD K-SHIPYARD Responsive System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    
    <style>
        /* Theme Configuration */
        :root { --bg-dark: #0B1120; --panel-dark: #151e32; --border-color: #2D3B55; --accent-blue: #3b82f6; }
        body { font-family: 'Pretendard', sans-serif; background-color: var(--bg-dark); color: #e2e8f0; overflow: hidden; }
        
        /* Glass Panel */
        .glass-panel { 
            background: var(--panel-dark); 
            border: 1px solid var(--border-color); 
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
            backdrop-filter: blur(10px);
        }
        
        /* Value Chain Arrows */
        .chain-arrow { position: relative; }
        .chain-arrow::after {
            content: ''; position: absolute; top: 50%; right: -18px; transform: translateY(-50%);
            border-width: 6px 0 6px 8px; border-color: transparent transparent transparent #475569;
        }
        .chain-step:last-child .chain-arrow::after { display: none; }

        /* Animations */
        .fade-in { animation: fadeIn 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .pop-in { animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
        @keyframes popIn { from { opacity: 0; transform: scale(0.9); } to { opacity: 1; transform: scale(1); } }

        /* Mobile Sidebar Transition */
        .sidebar-transition { transition: transform 0.3s ease-in-out; }
        
        /* Utilities */
        .nav-item.active { background: linear-gradient(90deg, rgba(59,130,246,0.1) 0%, transparent 100%); border-left: 3px solid #3b82f6; color: white; font-weight: bold; }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #475569; border-radius: 3px; }
        
        /* Mobile Scroll Hide */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="h-screen flex text-sm">

    <div id="mobile-overlay" onclick="toggleSidebar()" class="fixed inset-0 bg-black/50 z-30 hidden lg:hidden backdrop-blur-sm transition-opacity"></div>

    <aside id="sidebar" class="fixed inset-y-0 left-0 z-40 w-64 bg-[#0F1623] border-r border-[#1E293B] flex flex-col shadow-2xl transform -translate-x-full lg:translate-x-0 lg:relative sidebar-transition">
        <div class="h-16 flex items-center justify-between px-4 border-b border-[#1E293B] bg-[#0F1623]">
            <div class="bg-white/90 py-1.5 px-4 rounded shadow-lg mx-auto lg:mx-0">
                <img src="https://www.hd.com/common/kr/images/icon-brand-ci-signature.svg" class="h-5" alt="HD Logo">
            </div>
            <button onclick="toggleSidebar()" class="lg:hidden text-slate-400 hover:text-white"><i class="fas fa-times text-lg"></i></button>
        </div>
        
        <div class="p-4 border-b border-[#1E293B]">
            <div class="flex justify-between text-[10px] text-slate-400 mb-1 font-bold">
                <span>TARGET PROJECT</span>
                <span class="text-green-500">● LIVE</span>
            </div>
            <select id="project-select" class="w-full bg-[#1A2332] text-white text-xs p-2.5 rounded border border-[#2D3B55] outline-none">
                <option value="H3024">H-3024 (LNG선) - 건조중</option>
                <option value="H3025">H-3025 (VLCC) - 설계단계</option>
            </select>
        </div>
        
        <nav class="flex-1 overflow-y-auto py-2 space-y-0.5" id="main-nav">
            <div class="px-4 py-3 text-[10px] font-bold text-slate-500 mt-1">DASHBOARD</div>
            <button onclick="renderView('dashboard')" class="nav-item w-full flex items-center px-4 py-3 text-slate-400 hover:text-white transition active">
                <i class="fas fa-chart-pie w-5 mr-3 text-center"></i> 통합 관제
            </button>
            <div class="px-4 py-3 text-[10px] font-bold text-slate-500 mt-2">PROCESS DETAIL</div>
            <button onclick="renderView('sales')" class="nav-item w-full flex items-center px-4 py-3 text-slate-400 hover:text-white transition"><i class="fas fa-handshake w-5 mr-3 text-center"></i> 영업 / 수주</button>
            <button onclick="renderView('design')" class="nav-item w-full flex items-center px-4 py-3 text-slate-400 hover:text-white transition"><i class="fas fa-drafting-compass w-5 mr-3 text-center"></i> 설계 / 기술</button>
            <button onclick="renderView('procure')" class="nav-item w-full flex items-center px-4 py-3 text-slate-400 hover:text-white transition"><i class="fas fa-boxes w-5 mr-3 text-center"></i> 자재 / 조달</button>
            <button onclick="renderView('production')" class="nav-item w-full flex items-center px-4 py-3 text-slate-400 hover:text-white transition"><i class="fas fa-industry w-5 mr-3 text-center"></i> 생산 / 야드</button>
            <div class="px-4 py-3 text-[10px] font-bold text-slate-500 mt-2">DATA OPS</div>
            <button onclick="openExcelModal()" class="mx-4 mt-1 flex items-center justify-center px-4 py-2.5 text-xs font-bold text-green-400 border border-green-800 rounded bg-green-900/10 hover:bg-green-900/30 transition shadow-lg group">
                <i class="fas fa-file-excel mr-2 group-hover:scale-110 transition"></i> 엑셀 등록
            </button>
        </nav>
        
        <div class="p-4 border-t border-[#1E293B] text-[10px] text-slate-500 bg-[#0B1120]">
            <div>Server: 10.20.104.55 (Internal)</div>
            <div class="mt-1">Sync: <span id="clock" class="text-slate-300 font-mono">12:00:00</span></div>
        </div>
    </aside>

    <main class="flex-1 flex flex-col relative bg-[#0B1120] overflow-hidden w-full">
        <header class="h-14 flex items-center justify-between px-4 lg:px-6 border-b border-[#1E293B] bg-[#0F1623] shrink-0">
            <div class="flex items-center gap-3">
                <button onclick="toggleSidebar()" class="lg:hidden text-white text-xl p-1"><i class="fas fa-bars"></i></button>
                <h2 id="page-title" class="text-sm lg:text-base font-bold text-white flex items-center gap-2 lg:gap-3">
                    <span class="w-1.5 h-5 bg-blue-500 rounded-sm"></span>
                    <span class="truncate">통합 공정 현황</span>
                </h2>
            </div>
            
            <div class="flex items-center gap-2 lg:gap-4">
                <button class="bg-red-600/90 hover:bg-red-500 text-white px-2 lg:px-3 py-1.5 rounded text-[10px] lg:text-xs font-bold shadow-[0_0_15px_rgba(220,38,38,0.5)] animate-pulse flex items-center gap-1 lg:gap-2">
                    <i class="fas fa-exclamation-triangle"></i> <span class="hidden sm:inline">긴급 이슈</span> 2건
                </button>
                <div class="h-6 w-[1px] bg-slate-700 mx-1 lg:mx-2"></div>
                <div class="flex items-center gap-2 lg:gap-3">
                    <div class="text-right hidden md:block leading-tight">
                        <p class="text-xs text-white font-bold">김현대 수석</p>
                        <p class="text-[10px] text-slate-400">공정관리팀 (PM)</p>
                    </div>
                    <div class="w-8 h-8 rounded-full bg-gradient-to-br from-blue-600 to-cyan-600 border border-slate-500 flex items-center justify-center text-[10px] font-bold text-white">KH</div>
                </div>
            </div>
        </header>

        <div id="content-area" class="flex-1 overflow-y-auto p-4 lg:p-6 scroll-smooth w-full">
            </div>
    </main>

    <aside class="w-72 bg-[#111827] border-l border-[#1E293B] hidden xl:flex flex-col z-20 flex-shrink-0">
        <div class="h-14 flex items-center px-4 border-b border-[#1E293B] bg-[#111827]">
            <h3 class="text-xs font-bold text-slate-300"><i class="fas fa-comments mr-2 text-blue-500"></i>공정 간 실시간 소통</h3>
        </div>
        <div class="flex-1 overflow-y-auto p-4 space-y-4 bg-[#0B1120]">
            <div class="bg-blue-900/20 border border-blue-800/50 rounded p-3">
                <div class="flex justify-between text-[10px] text-blue-300 mb-1"><span class="bg-blue-900 px-1 rounded">SYSTEM</span><span>10:00 AM</span></div>
                <p class="text-xs text-blue-100">H-3024 블록 탑재 계획이 확정되었습니다.</p>
            </div>
            <div class="flex gap-2">
                <div class="w-7 h-7 rounded-full bg-slate-700 flex items-center justify-center text-[10px] text-white border border-slate-600">자재</div>
                <div>
                    <div class="text-[10px] text-slate-400 mb-1">자재팀 이대리 (10:15)</div>
                    <div class="bg-[#1F2937] text-xs text-slate-300 p-2.5 rounded rounded-tl-none border border-slate-700">후판 입고 지연 건, 협력사와 협의 완료했습니다.</div>
                </div>
            </div>
             <div class="bg-red-900/20 border border-red-800/50 rounded p-3 animate-pulse">
                <div class="flex justify-between text-[10px] text-red-300 mb-1"><span class="bg-red-900 px-1 rounded">ALERT</span><span>Just Now</span></div>
                <p class="text-xs text-red-100">가공부 B라인 크레인 점검 요망 [EQP-ERR-02]</p>
            </div>
        </div>
        <div class="p-3 border-t border-[#1E293B] bg-[#111827]">
            <input type="text" placeholder="메시지 입력..." class="w-full bg-[#1F2937] border border-slate-600 rounded px-3 py-2 text-xs text-white outline-none focus:border-blue-500">
        </div>
    </aside>

    <div id="process-modal" class="fixed inset-0 z-50 hidden bg-black/80 flex items-center justify-center backdrop-blur-sm p-4">
        <div class="bg-[#162032] w-full max-w-3xl rounded-xl border border-slate-600 shadow-2xl overflow-hidden pop-in flex flex-col max-h-[90vh]">
            <div class="p-4 border-b border-slate-700 flex justify-between items-center bg-[#0F1623]">
                <div class="flex items-center gap-3">
                    <span id="modal-status-badge" class="w-3 h-3 rounded-full bg-red-500 shadow-[0_0_10px_red]"></span>
                    <h3 id="modal-title" class="text-base lg:text-lg font-bold text-white">공정 상세 정보</h3>
                </div>
                <button onclick="closeProcessModal()" class="text-slate-400 hover:text-white px-2"><i class="fas fa-times text-lg"></i></button>
            </div>
            
            <div class="p-4 lg:p-6 grid grid-cols-1 lg:grid-cols-2 gap-4 lg:gap-6 overflow-y-auto">
                <div class="space-y-4">
                    <div class="bg-slate-800/50 p-4 rounded-lg border border-slate-700">
                        <p class="text-xs text-slate-400 font-bold mb-1">담당 부서 (Responsibility)</p>
                        <p id="modal-dept" class="text-sm text-white font-bold flex items-center gap-2"><i class="fas fa-users text-blue-400"></i> 자재구매 2팀</p>
                        <p id="modal-manager" class="text-xs text-slate-500 mt-1">책임자: 최부장 (Ext. 4021)</p>
                    </div>
                    <div class="bg-slate-800/50 p-4 rounded-lg border border-slate-700">
                        <p class="text-xs text-slate-400 font-bold mb-2">공정 진행률 (Progress)</p>
                        <div class="flex justify-between items-end mb-1">
                            <span id="modal-progress-text" class="text-2xl font-bold text-white">82%</span>
                            <span class="text-xs text-red-400 font-bold">▼ 계획 대비 -3%</span>
                        </div>
                        <div class="w-full bg-slate-700 h-2 rounded-full overflow-hidden">
                            <div id="modal-progress-bar" class="bg-blue-500 h-full transition-all duration-1000" style="width: 82%"></div>
                        </div>
                    </div>
                </div>
                <div class="bg-slate-900 p-4 rounded-lg border border-slate-700 flex flex-col h-full min-h-[150px]">
                    <h4 class="text-xs font-bold text-slate-300 mb-3 border-b border-slate-700 pb-2">🚨 현재 발생 이슈</h4>
                    <div id="modal-issues" class="flex-1 space-y-2 overflow-y-auto pr-1"></div>
                </div>
            </div>
        </div>
    </div>

    <div id="excel-modal" class="fixed inset-0 z-50 hidden bg-black/80 flex items-center justify-center backdrop-blur-sm p-4">
        <div class="bg-[#162032] w-full max-w-xl rounded-xl border border-slate-600 shadow-2xl overflow-hidden transform scale-95 transition-all" id="excel-content">
            <div class="bg-[#0F1623] p-4 border-b border-slate-700 flex justify-between items-center">
                <h3 class="font-bold text-white"><i class="fas fa-file-excel text-green-500 mr-2"></i>엑셀 등록</h3>
                <button onclick="closeExcelModal()" class="text-slate-400 hover:text-white px-2"><i class="fas fa-times"></i></button>
            </div>
            <div class="p-6 lg:p-8 text-center" id="drop-zone" onclick="processUpload()">
                <div class="border-2 border-dashed border-slate-600 rounded-lg p-6 lg:p-8 hover:border-green-500 cursor-pointer bg-[#1e293b]">
                    <i class="fas fa-cloud-upload-alt text-4xl text-slate-500 mb-3"></i>
                    <p class="text-sm text-white font-bold">파일을 드래그하거나 클릭하세요</p>
                </div>
            </div>
            <div id="progress-area" class="hidden p-6 lg:p-8">
                <div class="flex justify-between text-xs text-slate-300 mb-1"><span>분석 중...</span><span id="pct">0%</span></div>
                <div class="w-full bg-slate-700 h-2 rounded-full"><div id="bar" class="bg-blue-500 h-2 rounded-full w-0"></div></div>
                <div id="preview" class="hidden mt-4 bg-slate-900 p-3 rounded text-xs text-left h-32 overflow-y-auto font-mono text-slate-300"></div>
            </div>
            <div class="p-4 bg-[#0F1623] text-right border-t border-slate-700">
                <button id="btn-save" class="bg-blue-600 text-white px-4 py-2 rounded text-xs font-bold opacity-50" disabled onclick="finishUpload()">등록 완료</button>
            </div>
        </div>
    </div>

    <script>
        // --- MOBILE SIDEBAR TOGGLE ---
        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('mobile-overlay');
            if (sidebar.classList.contains('-translate-x-full')) {
                sidebar.classList.remove('-translate-x-full'); // Show
                overlay.classList.remove('hidden');
            } else {
                sidebar.classList.add('-translate-x-full'); // Hide
                overlay.classList.add('hidden');
            }
        }

        // --- DATA & RENDER ---
        const processDetails = {
            'SALES': { title: "영업 및 수주 (Sales)", dept: "영업 1팀", manager: "김이사", progress: 100, status: "blue", issues: [] },
            'PLAN': { title: "공정 및 설계 (Planning)", dept: "기본설계팀", manager: "박수석", progress: 100, status: "blue", issues: [] },
            'PROCURE': { 
                title: "자재 및 조달 (Procurement)", dept: "자재구매팀", manager: "최부장 (Ext.4021)", progress: 82, status: "red",
                issues: [{ code: "MAT-ERR-02", msg: "후판(20t) 입고 지연 (3일)", risk: "High" }, { code: "VND-DLY-01", msg: "협력사 납기 미준수", risk: "Medium" }]
            },
            'FABRICATION': { 
                title: "가공 및 절단 (Fabrication)", dept: "가공생산팀", manager: "이공장장", progress: 65, status: "yellow",
                issues: [{ code: "PROC-WAIT", msg: "자재 미입고로 인한 대기", risk: "Medium" }]
            },
            'BLOCK': { title: "조립 및 도장 (Block)", dept: "조립 2팀", manager: "정팀장", progress: 40, status: "slate", issues: [{code:"INFO", msg:"선행 공정 대기 중", risk:"Low"}] },
            'ERECTION': { title: "도크 탑재 (Erection)", dept: "탑재팀", manager: "강팀장", progress: 10, status: "slate", issues: [] },
            'DELIVERY': { title: "시운전 및 인도 (Delivery)", dept: "시운전팀", manager: "-", progress: 0, status: "slate", issues: [] }
        };

        function renderView(viewName) {
            const container = document.getElementById('content-area');
            const title = document.getElementById('page-title');
            document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
            event.currentTarget.classList.add('active');
            
            // Close mobile sidebar if open
            if(window.innerWidth < 1024) {
                document.getElementById('sidebar').classList.add('-translate-x-full');
                document.getElementById('mobile-overlay').classList.add('hidden');
            }
            
            container.innerHTML = '';
            container.classList.remove('fade-in');
            void container.offsetWidth; 
            container.classList.add('fade-in');

            if(viewName === 'dashboard') {
                title.innerHTML = `<span class="w-1.5 h-5 bg-blue-500 rounded-sm mr-2"></span> <span class="truncate">통합 공정 현황 (Overview)</span>`;
                renderDashboard(container);
            } else if (viewName === 'sales') renderDetailView(container, '영업/수주', 'Sales');
            else if (viewName === 'design') renderDetailView(container, '설계/기술', 'Design');
            else if (viewName === 'procure') renderProcure(container);
            else if (viewName === 'production') renderProduction(container);
        }

        function renderDashboard(c) {
            c.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 lg:gap-6 mb-4 lg:mb-6">
                    <div class="lg:col-span-4 glass-panel rounded-lg p-5 lg:p-6 border-t-2 border-blue-500 relative overflow-hidden group">
                        <div class="absolute right-4 top-4 opacity-10"><i class="fas fa-chart-line text-5xl lg:text-6xl text-blue-500"></i></div>
                        <p class="text-slate-400 text-xs font-bold mb-1">전체 건조 진행률</p>
                        <h3 class="text-3xl lg:text-4xl font-bold text-white">45.2<span class="text-base lg:text-lg text-slate-500">%</span></h3>
                        <div class="w-full bg-slate-700 h-1.5 rounded-full mt-4"><div class="bg-blue-500 h-full" style="width: 45.2%"></div></div>
                        <p class="text-xs text-green-400 mt-2 font-bold"><i class="fas fa-arrow-up"></i> 계획 대비 +1.2%</p>
                    </div>
                    <div class="lg:col-span-5 glass-panel rounded-lg p-5 lg:p-6 border-2 border-green-600 bg-green-900/10">
                        <p class="text-green-400 text-xs font-bold">현재 주요 마일스톤</p>
                        <h3 class="text-xl lg:text-2xl font-bold text-white flex items-center gap-2 mt-2">Keel Laying (기공) 완료 <i class="fas fa-check-circle text-green-500"></i></h3>
                        <p class="text-xs text-slate-400 mt-3">Next: Launching (진수) D-45</p>
                    </div>
                    <div class="lg:col-span-3 glass-panel rounded-lg p-5 lg:p-6 border-t-2 border-red-500 hover:bg-red-900/10 transition cursor-pointer" onclick="openProcessModal('PROCURE')">
                        <div class="flex justify-between"><p class="text-slate-400 text-xs font-bold">긴급 이슈</p><i class="fas fa-chevron-right text-xs text-slate-500"></i></div>
                        <h3 class="text-3xl lg:text-4xl font-bold text-white mt-1">2 <span class="text-base lg:text-lg text-slate-500">건</span></h3>
                        <p class="text-xs text-red-400 mt-2 font-bold">즉시 조치 필요</p>
                    </div>
                </div>

                <div class="glass-panel rounded-lg p-5 lg:p-6 mb-4 lg:mb-6">
                    <h3 class="text-xs font-bold text-white mb-4 lg:mb-6 border-l-4 border-slate-500 pl-3 uppercase">전체 공정 흐름 (가로 스크롤)</h3>
                    <div class="flex justify-between items-center overflow-x-auto pb-4 gap-2 no-scrollbar lg:scrollbar-default">
                        ${drawChainStep('SALES', '영업/수주', '완료', 'blue')}
                        ${drawChainStep('PLAN', '공정/설계', '완료', 'blue')}
                        ${drawChainStep('PROCURE', '자재/조달', '이슈 발생', 'red')}
                        ${drawChainStep('FABRICATION', '가공/절단', '지연 위험', 'yellow')}
                        ${drawChainStep('BLOCK', '조립/도장', '대기 중', 'slate')}
                        ${drawChainStep('ERECTION', '도크 탑재', '대기 중', 'slate')}
                        ${drawChainStep('DELIVERY', '시운전/인도', '잠금', 'slate', true)}
                    </div>
                </div>

                <div class="glass-panel rounded-lg p-5 lg:p-6 h-[250px] lg:h-[320px]">
                    <h3 class="text-xs font-bold text-white mb-4">통합 일정 차트</h3>
                    <div class="h-full pb-8"><canvas id="mainChart"></canvas></div>
                </div>
            `;
            setTimeout(() => {
                initChart('mainChart', 'bar', {
                    labels: ['설계', '자재', '가공', '조립', '탑재', '인도'],
                    datasets: [{ label: '계획', data: [100, 100, 80, 60, 20, 0], backgroundColor: '#3b82f6' }, { label: '실적', data: [100, 85, 75, 50, 15, 0], backgroundColor: '#10b981' }]
                });
            }, 100);
        }

        function drawChainStep(id, title, status, color, isLast=false) {
            const c = { blue: 'bg-[#1e3a8a] border-blue-500 text-blue-300', red: 'bg-[#450a0a] border-red-500 text-red-300 animate-pulse', yellow: 'bg-[#422006] border-yellow-500 text-yellow-300', slate: 'bg-[#1e293b] border-slate-600 text-slate-400' }[color];
            return `
                <div class="flex-1 min-w-[120px] lg:min-w-[130px] chain-step ${!isLast ? 'chain-arrow' : ''}" onclick="openProcessModal('${id}')">
                    <div class="${c} border rounded p-3 relative mx-2 hover:-translate-y-1 transition duration-300 cursor-pointer shadow-lg group">
                        <div class="text-[10px] font-bold mb-2 opacity-70">${id}</div>
                        <div class="text-sm font-bold text-white whitespace-nowrap">${title}</div>
                        <div class="text-[10px] mt-1 text-right text-white/70">${status}</div>
                    </div>
                </div>
            `;
        }

        // --- MODALS & HELPERS ---
        function openProcessModal(stepId) {
            const data = processDetails[stepId];
            if(!data) return;
            document.getElementById('modal-title').innerText = data.title;
            document.getElementById('modal-dept').innerHTML = `<i class="fas fa-users text-blue-400 mr-2"></i> ${data.dept}`;
            document.getElementById('modal-manager').innerText = `책임자: ${data.manager}`;
            document.getElementById('modal-progress-text').innerText = `${data.progress}%`;
            document.getElementById('modal-progress-bar').style.width = `${data.progress}%`;
            
            const badge = document.getElementById('modal-status-badge');
            const colorClass = data.status === 'red' ? 'bg-red-500 shadow-red-500' : data.status === 'blue' ? 'bg-blue-500 shadow-blue-500' : 'bg-slate-500';
            badge.className = `w-3 h-3 rounded-full shadow-[0_0_10px] ${colorClass}`;
            document.getElementById('modal-progress-bar').className = `h-full transition-all duration-1000 ${data.status === 'red' ? 'bg-red-500' : 'bg-blue-500'}`;

            const issuesContainer = document.getElementById('modal-issues');
            issuesContainer.innerHTML = '';
            if(data.issues.length > 0) {
                data.issues.forEach(issue => {
                    issuesContainer.innerHTML += `<div class="p-3 rounded border text-xs bg-red-900/20 border-red-500/50 text-red-200"><div class="font-bold flex justify-between"><span>[${issue.code}]</span><span>${issue.risk}</span></div><div class="mt-1">${issue.msg}</div></div>`;
                });
            } else {
                issuesContainer.innerHTML = `<div class="text-slate-500 text-center py-4 text-xs">특이사항 없음</div>`;
            }
            document.getElementById('process-modal').classList.remove('hidden');
        }
        function closeProcessModal() { document.getElementById('process-modal').classList.add('hidden'); }

        function openExcelModal() { document.getElementById('excel-modal').classList.remove('hidden'); document.getElementById('drop-zone').classList.remove('hidden'); document.getElementById('progress-area').classList.add('hidden'); }
        function closeExcelModal() { document.getElementById('excel-modal').classList.add('hidden'); }
        function processUpload() { document.getElementById('drop-zone').classList.add('hidden'); document.getElementById('progress-area').classList.remove('hidden'); let w=0; const i=setInterval(()=>{ w+=5; document.getElementById('bar').style.width=w+'%'; document.getElementById('pct').innerText=w+'%'; if(w>=100){ clearInterval(i); document.getElementById('preview').innerHTML = `<div class="text-green-400">✓ 검증 완료</div>[ROW 1] 후판 ST-01 : 500 EA...`; document.getElementById('preview').classList.remove('hidden'); document.getElementById('btn-save').disabled=false; document.getElementById('btn-save').classList.remove('opacity-50'); } },50); }
        function finishUpload() { closeExcelModal(); alert("등록 완료!"); }

        function renderDetailView(c, t1, t2) { c.innerHTML = `<div class="glass-panel p-6 rounded text-center text-slate-500 mt-10"><i class="fas fa-tools text-4xl mb-4"></i><h3 class="text-white font-bold text-xl">${t1}</h3><p>상세 페이지 로딩...</p></div>`; }
        function renderProcure(c) { c.innerHTML = `<div class="glass-panel p-5 lg:p-6 rounded mb-6"><h3 class="text-white font-bold mb-4">자재 상세 현황</h3><table class="w-full text-xs text-slate-300 text-left"><thead class="bg-slate-800"><tr><th class="p-3">품목</th><th class="p-3">상태</th></tr></thead><tbody><tr><td class="p-3">후판</td><td class="text-red-400 font-bold p-3">지연</td></tr></tbody></table></div>`; }
        function renderProduction(c) { c.innerHTML = `<div class="glass-panel p-5 lg:p-6 rounded"><h3 class="text-white font-bold">디지털 야드 맵</h3><div class="h-64 bg-slate-800 mt-4 rounded border border-slate-700 flex items-center justify-center text-slate-500">3D Map View Loading...</div></div>`; }

        function initChart(id,type,data){ const ctx=document.getElementById(id); if(ctx) new Chart(ctx, {type,data,options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:'#94a3b8'}}},scales:{x:{grid:{display:false}},y:{grid:{color:'#334155'}}}}}); }
        setInterval(() => { document.getElementById('clock').innerText = new Date().toLocaleTimeString(); }, 1000);
        document.addEventListener('DOMContentLoaded', () => document.querySelector('.nav-item').click());
    </script>
</body>
</html>
