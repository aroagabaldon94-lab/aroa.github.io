<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apprentice Team Manager Handover Dashboard</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* CSS to ensure clean printing of all data to PDF */
        #print-dossier {
            display: none;
        }
        @media print {
            body {
                background-color: white !important;
                color: black !important;
                font-size: 11px;
            }
            .no-print {
                display: none !important;
            }
            .print-card {
                border: 1px solid #cbd5e1 !important;
                box-shadow: none !important;
                margin-bottom: 1.5rem !important;
                page-break-inside: avoid;
            }
            #print-dossier {
                display: block !important;
            }
            .advisor-print-block {
                page-break-after: always;
            }
            .advisor-print-block:last-child {
                page-break-after: avoid;
            }
            input, select, textarea {
                border: none !important;
                background: transparent !important;
                appearance: none !important;
                padding: 0 !important;
                box-shadow: none !important;
                resize: none;
            }
        }
    </style>
</head>
<body class="bg-slate-50 min-h-screen font-sans text-slate-800">

    <!-- Screen Header -->
    <header class="bg-slate-900 text-white shadow-md no-print">
        <div class="max-w-7xl mx-auto px-4 py-5 flex flex-col md:flex-row justify-between items-center gap-4">
            <div>
                <h1 class="text-xl font-bold tracking-tight">Apprentice Team Manager Handover</h1>
                <p class="text-slate-400 text-xs mt-1">Track daily productivity, attendance exceptions, evaluations, and 1-to-1s across variable backfill periods.</p>
            </div>
            <div class="flex gap-2">
                <button onclick="saveToLocalStorage()" class="bg-slate-800 hover:bg-slate-700 px-3.5 py-2 rounded text-xs font-semibold border border-slate-700 transition">
                    Save Progress
                </button>
                <button onclick="clearData()" class="bg-red-950 hover:bg-red-900 text-red-200 px-3.5 py-2 rounded text-xs font-semibold border border-red-800 transition">
                    Reset Form
                </button>
                <button onclick="exportToPDF()" class="bg-emerald-700 hover:bg-emerald-600 px-3.5 py-2 rounded text-xs font-semibold text-white transition flex items-center gap-1">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3.5 w-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg>
                    Export / Print PDF
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-6 space-y-6 no-print">
        
        <!-- Metadata & Variable Timeframe Card -->
        <section class="bg-white p-5 rounded-lg shadow-sm border border-slate-200 print-card">
            <h2 class="text-sm font-bold text-slate-900 mb-4 pb-2 border-b border-slate-100 uppercase tracking-wider flex items-center gap-2">
                <span class="text-indigo-600">✦</span> Backfill Parameters
            </h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-4">
                <div class="sm:col-span-1">
                    <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Apprentice Manager</label>
                    <input type="text" id="meta-apprentice" class="w-full border-slate-300 rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500" placeholder="Your Name">
                </div>
                <div>
                    <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Permanent Manager</label>
                    <input type="text" id="meta-permanent" class="w-full border-slate-300 rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500" placeholder="Receiver Name">
                </div>
                <div>
                    <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Team Name</label>
                    <input type="text" id="meta-team" class="w-full border-slate-300 rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500" placeholder="E.g., Squad B">
                </div>
                <div>
                    <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Start Date</label>
                    <input type="date" id="meta-start" class="w-full border-slate-300 rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500">
                </div>
                <div>
                    <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">End Date</label>
                    <input type="date" id="meta-end" class="w-full border-slate-300 rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500">
                </div>
                <div>
                    <label class="block text-[10px] font-bold uppercase text-indigo-600 mb-1">Duration (Days)</label>
                    <input type="number" id="meta-duration" min="1" max="31" class="w-full bg-indigo-50/50 border-indigo-200 text-indigo-950 font-semibold rounded border p-1.5 text-xs focus:ring-indigo-500 focus:border-indigo-500" onchange="handleDurationChange(this.value)">
                </div>
            </div>
        </section>

        <!-- Daily Activity Log Spreadsheet Container -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Sidebar: Advisor Directory (15 Advisors) -->
            <div class="lg:col-span-4 bg-white rounded-lg shadow-sm border border-slate-200 p-4 flex flex-col h-[580px]">
                <div class="mb-3">
                    <h3 class="text-sm font-bold text-slate-900">Advisors List</h3>
                    <p class="text-[10px] text-slate-500">Select an advisor to view and edit their daily log spreadsheet.</p>
                </div>
                <div class="overflow-y-auto flex-1 space-y-1 pr-1" id="advisor-list-container">
                    <!-- Javascript populates 15 advisors here -->
                </div>
            </div>

            <!-- Main Workspace: Excel-like Daily Log Grid -->
            <div class="lg:col-span-8 bg-white rounded-lg shadow-sm border border-slate-200 p-4 flex flex-col h-[580px]">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-slate-100 pb-3 mb-3">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-bold text-slate-400 uppercase">Selected Advisor:</span>
                            <input type="text" id="active-advisor-name" class="font-bold text-base text-slate-900 border-b border-transparent hover:border-slate-300 focus:border-indigo-500 px-1 rounded transition" oninput="handleActiveNameChange(this.value)">
                        </div>
                        <p class="text-[10px] text-slate-500 mt-0.5">Edit this advisor's daily metrics. Values auto-save as you type.</p>
                    </div>
                </div>

                <div class="overflow-auto flex-1 border border-slate-150 rounded">
                    <table class="w-full text-left text-xs border-collapse">
                        <thead class="sticky top-0 bg-slate-100 z-10 shadow-sm">
                            <tr class="text-slate-600 uppercase text-[10px] font-bold border-b border-slate-200">
                                <th class="p-2.5 w-16">Day</th>
                                <th class="p-2.5 w-44">Status / Exception</th>
                                <th class="p-2.5 w-24">Daily Productivity</th>
                                <th class="p-2.5 w-24 text-center">QA Eval?</th>
                                <th class="p-2.5 w-24 text-center">1-to-1 / Check-In?</th>
                                <th class="p-2.5">Daily Notes / Context</th>
                            </tr>
                        </thead>
                        <tbody id="daily-log-tbody" class="divide-y divide-slate-150">
                            <!-- Populated with rows matching active Advisor and variable timeframe -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- Dynamic Logs (Tickets & Follow-ups) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- Tickets Filed Dynamic Section -->
            <section class="bg-white p-5 rounded-lg shadow-sm border border-slate-200">
                <div class="flex justify-between items-center mb-4 pb-2 border-b border-slate-100">
                    <h2 class="text-sm font-bold text-slate-900 uppercase tracking-wider flex items-center gap-2">
                        <span class="text-indigo-600">🛠</span> Tickets & Technical Issues
                    </h2>
                    <button onclick="addTicketRow()" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-[10px] px-2.5 py-1.5 rounded font-bold transition">
                        + Add Ticket
                    </button>
                </div>
                <div class="overflow-x-auto max-h-60">
                    <table class="w-full text-xs text-left">
                        <thead>
                            <tr class="text-slate-400 uppercase font-bold border-b border-slate-150 text-[10px]">
                                <th class="pb-2 w-1/4">Ticket ID</th>
                                <th class="pb-2 w-1/2">Description</th>
                                <th class="pb-2 w-1/4">Status</th>
                                <th class="pb-2 w-12"></th>
                            </tr>
                        </thead>
                        <tbody id="tickets-tbody" class="divide-y divide-slate-100">
                            <!-- Populated dynamically -->
                        </tbody>
                    </table>
                </div>
            </section>

            <!-- Action Items/Follow-ups Section -->
            <section class="bg-white p-5 rounded-lg shadow-sm border border-slate-200">
                <div class="flex justify-between items-center mb-4 pb-2 border-b border-slate-100">
                    <h2 class="text-sm font-bold text-slate-900 uppercase tracking-wider flex items-center gap-2">
                        <span class="text-indigo-600">📋</span> Action Items / Tasks for Follow-Up
                    </h2>
                    <button onclick="addActionRow()" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-[10px] px-2.5 py-1.5 rounded font-bold transition">
                        + Add Follow-up
                    </button>
                </div>
                <div class="overflow-x-auto max-h-60">
                    <table class="w-full text-xs text-left">
                        <thead>
                            <tr class="text-slate-400 uppercase font-bold border-b border-slate-150 text-[10px]">
                                <th class="pb-2 w-1/3">Action Item</th>
                                <th class="pb-2 w-1/4">Owner</th>
                                <th class="pb-2 w-1/4">Priority</th>
                                <th class="pb-2 w-12"></th>
                            </tr>
                        </thead>
                        <tbody id="actions-tbody" class="divide-y divide-slate-100">
                            <!-- Populated dynamically -->
                        </tbody>
                    </table>
                </div>
            </section>
        </div>

        <!-- Surveys & Peer Feedback Review Bottom Section -->
        <section class="bg-white p-5 rounded-lg shadow-sm border border-slate-200">
            <h2 class="text-sm font-bold text-slate-900 mb-4 pb-2 border-b border-slate-100 uppercase tracking-wider flex items-center gap-2">
                <span class="text-indigo-600">📊</span> Customer Surveys & Peer Feedback Review
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-4">
                <div class="bg-slate-50 p-3.5 rounded border border-slate-200">
                    <label class="flex items-center gap-2 font-bold text-xs text-slate-700 uppercase mb-2">
                        <input type="checkbox" id="fb-surveys-reviewed" class="rounded text-indigo-600 focus:ring-indigo-500 h-4 w-4" onchange="updateFeedbackField('surveysReviewed', this.checked)">
                        Surveys Reviewed?
                    </label>
                    <div class="mt-1">
                        <label class="block text-[10px] text-slate-500 uppercase mb-1">Volume Reviewed</label>
                        <input type="number" id="fb-surveys-count" min="0" class="w-full border-slate-300 rounded border p-1 text-xs" placeholder="0" oninput="updateFeedbackField('surveysCount', this.value)">
                    </div>
                </div>

                <div class="bg-slate-50 p-3.5 rounded border border-slate-200">
                    <label class="flex items-center gap-2 font-bold text-xs text-slate-700 uppercase mb-2">
                        <input type="checkbox" id="fb-peer-reviewed" class="rounded text-indigo-600 focus:ring-indigo-500 h-4 w-4" onchange="updateFeedbackField('peerReviewed', this.checked)">
                        Peer Feedback Reviewed?
                    </label>
                    <div class="mt-1">
                        <label class="block text-[10px] text-slate-500 uppercase mb-1">Volume Reviewed</label>
                        <input type="number" id="fb-peer-count" min="0" class="w-full border-slate-300 rounded border p-1 text-xs" placeholder="0" oninput="updateFeedbackField('peerCount', this.value)">
                    </div>
                </div>

                <div class="md:col-span-2">
                    <label class="block text-xs font-bold uppercase text-slate-700 mb-1">Survey & Feedback Insights Summary</label>
                    <textarea id="fb-notes" rows="3" class="w-full border-slate-300 rounded border p-2 text-xs focus:ring-indigo-500" placeholder="Note down key takeaways from surveys or recurring peer commendations/concerns..." oninput="updateFeedbackField('notes', this.value)"></textarea>
                </div>
            </div>
        </section>

        <!-- Qualitative Observations / Noticeable Notes -->
        <section class="bg-white p-5 rounded-lg shadow-sm border border-slate-200">
            <h2 class="text-sm font-bold text-slate-900 mb-3 pb-2 border-b border-slate-100 uppercase tracking-wider flex items-center gap-2">
                <span class="text-indigo-600">📝</span> Handover Insights & Observations Report
            </h2>
            <textarea id="observations-notes" rows="4" class="w-full border-slate-300 rounded border p-3 text-xs focus:ring-indigo-500" placeholder="Enter notes regarding overall team health, dynamic modifications, operational bottlenecks, or administrative exceptions noted during your backfill duration..."></textarea>
        </section>
    </main>

    <!-- PRINT PORTAL: Hidden on-screen, dynamically compiled into multi-page document when print layout is triggered -->
    <div id="print-dossier" class="p-8">
        <!-- Will be programmatically populated on window.print() -->
    </div>

    <footer class="bg-slate-100 border-t border-slate-200 py-4 no-print">
        <div class="max-w-7xl mx-auto px-4 text-center text-[10px] text-slate-500">
            Apprentice Handover Framework • Changes are auto-saved locally in your web browser.
        </div>
    </footer>

    <!-- Interactive JS Core Engine -->
    <script>
        // Default state configuration
        const ADVISOR_COUNT = 15;
        const DEFAULT_DAYS = 5;

        let state = {
            metadata: { apprentice: '', permanent: '', team: '', start: '', end: '', durationDays: DEFAULT_DAYS },
            advisors: [],
            tickets: [],
            actions: [],
            feedback: { surveysReviewed: false, surveysCount: 0, peerReviewed: false, peerCount: 0, notes: '' },
            observations: '',
            activeAdvisorIndex: 0
        };

        // Initialize state structural defaults
        function buildDefaultState() {
            state.metadata.durationDays = DEFAULT_DAYS;
            state.advisors = [];
            for (let i = 0; i < ADVISOR_COUNT; i++) {
                state.advisors.push({
                    id: i + 1,
                    name: `Advisor ${i + 1}`,
                    dailyLogs: buildEmptyLogs(DEFAULT_DAYS)
                });
            }
            state.tickets = [{ id: 'SYS-402', desc: 'CRM connection degradation mid-afternoon', status: 'Open' }];
            state.actions = [{ task: 'Hold team debrief on QA calibration shifts', owner: 'Incoming Manager', priority: 'High' }];
            state.feedback = { surveysReviewed: false, surveysCount: 0, peerReviewed: false, peerCount: 0, notes: '' };
            state.observations = '';
            state.activeAdvisorIndex = 0;
        }

        function buildEmptyLogs(days) {
            const logs = [];
            for (let d = 1; d <= days; d++) {
                logs.push({
                    dayNum: d,
                    status: 'Present', // Present, Unplanned Sick Leave, Planned Annual Leave, Downtime
                    tasks: '',
                    evaluation: false,
                    oneToOne: false,
                    notes: ''
                });
            }
            return logs;
        }

        // Initialize App on DOM load
        window.addEventListener('DOMContentLoaded', () => {
            loadFromLocalStorage();
            renderAll();
        });

        // Combined UI Render Pipeline
        function renderAll() {
            renderMetadata();
            renderAdvisorList();
            renderActiveSpreadsheet();
            renderTickets();
            renderActions();
            renderFeedbackSection();
        }

        function renderMetadata() {
            document.getElementById('meta-apprentice').value = state.metadata.apprentice || '';
            document.getElementById('meta-permanent').value = state.metadata.permanent || '';
            document.getElementById('meta-team').value = state.metadata.team || '';
            document.getElementById('meta-start').value = state.metadata.start || '';
            document.getElementById('meta-end').value = state.metadata.end || '';
            document.getElementById('meta-duration').value = state.metadata.durationDays || DEFAULT_DAYS;
            document.getElementById('observations-notes').value = state.observations || '';

            // Listeners
            ['apprentice', 'permanent', 'team', 'start', 'end'].forEach(key => {
                document.getElementById(`meta-${key}`).replaceWith(document.getElementById(`meta-${key}`).cloneNode(true));
                document.getElementById(`meta-${key}`).addEventListener('input', (e) => {
                    state.metadata[key] = e.target.value;
                    debouncedSave();
                });
            });

            document.getElementById('observations-notes').replaceWith(document.getElementById('observations-notes').cloneNode(true));
            document.getElementById('observations-notes').addEventListener('input', (e) => {
                state.observations = e.target.value;
                debouncedSave();
            });
        }

        // Render Sidebar List of 15 Advisors
        function renderAdvisorList() {
            const container = document.getElementById('advisor-list-container');
            container.innerHTML = '';

            state.advisors.forEach((adv, index) => {
                // Calculate summaries for indicators
                const totalPresent = adv.dailyLogs.filter(l => l.status === 'Present').length;
                const totalEvals = adv.dailyLogs.filter(l => l.evaluation).length;
                const totalChecks = adv.dailyLogs.filter(l => l.oneToOne).length;
                
                const btn = document.createElement('button');
                btn.className = `w-full text-left p-2.5 rounded transition flex flex-col gap-1 border ${
                    index === state.activeAdvisorIndex 
                    ? 'bg-indigo-50 border-indigo-200 shadow-sm' 
                    : 'hover:bg-slate-50 border-transparent'
                }`;
                btn.onclick = () => {
                    state.activeAdvisorIndex = index;
                    renderAdvisorList();
                    renderActiveSpreadsheet();
                };

                btn.innerHTML = `
                    <div class="flex justify-between items-center w-full">
                        <span class="font-bold text-xs text-slate-900">${adv.name}</span>
                        <span class="text-[9px] text-indigo-700 font-bold px-1.5 py-0.5 bg-indigo-100/60 rounded">ID #${adv.id}</span>
                    </div>
                    <div class="flex items-center gap-3 text-[10px] text-slate-500">
                        <span>Pres: <b class="text-slate-700">${totalPresent}/${adv.dailyLogs.length}</b></span>
                        <span>Eval: <b class="text-slate-700">${totalEvals}</b></span>
                        <span>1:1s: <b class="text-slate-700">${totalChecks}</b></span>
                    </div>
                `;
                container.appendChild(btn);
            });
        }

        // Render Active Advisor Spreadsheet Grid
        function renderActiveSpreadsheet() {
            const activeAdv = state.advisors[state.activeAdvisorIndex];
            if (!activeAdv) return;

            document.getElementById('active-advisor-name').value = activeAdv.name;

            const tbody = document.getElementById('daily-log-tbody');
            tbody.innerHTML = '';

            activeAdv.dailyLogs.forEach((log, logIdx) => {
                const tr = document.createElement('tr');
                tr.className = "hover:bg-slate-50/60 transition";
                tr.innerHTML = `
                    <td class="p-2 font-bold text-slate-600">Day ${log.dayNum}</td>
                    <td class="p-2">
                        <select onchange="updateDailyLog(${logIdx}, 'status', this.value)" class="w-full bg-slate-50 border border-slate-200 rounded p-1 text-xs focus:ring-indigo-500 focus:border-indigo-500">
                            <option value="Present" ${log.status === 'Present' ? 'selected':''}>Present</option>
                            <option value="Unplanned Sick Leave" ${log.status === 'Unplanned Sick Leave' ? 'selected':''}>Unplanned Sick Leave</option>
                            <option value="Planned Annual Leave" ${log.status === 'Planned Annual Leave' ? 'selected':''}>Planned Annual Leave</option>
                            <option value="Downtime" ${log.status === 'Downtime' ? 'selected':''}>Downtime</option>
                        </select>
                    </td>
                    <td class="p-2">
                        <input type="text" value="${log.tasks}" oninput="updateDailyLog(${logIdx}, 'tasks', this.value)" placeholder="e.g. 45" class="w-full bg-slate-50 border border-slate-200 rounded p-1 text-xs text-center focus:ring-indigo-500 focus:border-indigo-500">
                    </td>
                    <td class="p-2 text-center">
                        <input type="checkbox" ${log.evaluation ? 'checked':''} onchange="updateDailyLog(${logIdx}, 'evaluation', this.checked)" class="h-4.5 w-4.5 rounded text-indigo-600 border-slate-300 focus:ring-indigo-500">
                    </td>
                    <td class="p-2 text-center">
                        <input type="checkbox" ${log.oneToOne ? 'checked':''} onchange="updateDailyLog(${logIdx}, 'oneToOne', this.checked)" class="h-4.5 w-4.5 rounded text-indigo-600 border-slate-300 focus:ring-indigo-500">
                    </td>
                    <td class="p-2">
                        <input type="text" value="${log.notes}" oninput="updateDailyLog(${logIdx}, 'notes', this.value)" placeholder="Add daily context..." class="w-full bg-slate-50 border border-slate-200 rounded p-1 text-xs focus:ring-indigo-500 focus:border-indigo-500">
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        // Active Advisor Name Change Action
        function handleActiveNameChange(newName) {
            state.advisors[state.activeAdvisorIndex].name = newName;
            debouncedSave();
            // Debounce active name sidebar updates slightly
            clearTimeout(window.sidebarTimeout);
            window.sidebarTimeout = setTimeout(renderAdvisorList, 800);
        }

        // Handle Variable Timeframe Duration Scaling
        function handleDurationChange(daysVal) {
            let targetDays = parseInt(daysVal) || DEFAULT_DAYS;
            if (targetDays < 1) targetDays = 1;
            if (targetDays > 31) targetDays = 31;
            
            state.metadata.durationDays = targetDays;
            
            // Adjust log length for all 15 advisors
            state.advisors.forEach(adv => {
                let currentLogs = adv.dailyLogs;
                if (currentLogs.length < targetDays) {
                    for (let d = currentLogs.length + 1; d <= targetDays; d++) {
                        currentLogs.push({
                            dayNum: d,
                            status: 'Present',
                            tasks: '',
                            evaluation: false,
                            oneToOne: false,
                            notes: ''
                        });
                    }
                } else if (currentLogs.length > targetDays) {
                    adv.dailyLogs = currentLogs.slice(0, targetDays);
                }
            });

            saveToLocalStorage();
            renderActiveSpreadsheet();
            renderAdvisorList();
        }

        // Cell value changes updates inside core state
        function updateDailyLog(logIdx, field, value) {
            state.advisors[state.activeAdvisorIndex].dailyLogs[logIdx][field] = value;
            debouncedSave();
            
            // Quick sidebar counters live sync
            if (field === 'status' || field === 'evaluation' || field === 'oneToOne') {
                clearTimeout(window.sidebarCountersTimeout);
                window.sidebarCountersTimeout = setTimeout(renderAdvisorList, 500);
            }
        }

        // Tickets Grid logic
        function renderTickets() {
            const tbody = document.getElementById('tickets-tbody');
            tbody.innerHTML = '';
            state.tickets.forEach((ticket, idx) => {
                const tr = document.createElement('tr');
                tr.className = 'hover:bg-slate-50';
                tr.innerHTML = `
                    <td class="py-2 pr-2">
                        <input type="text" value="${ticket.id}" oninput="updateTicket(${idx}, 'id', this.value)" class="w-full bg-transparent border-b border-transparent hover:border-slate-200 focus:border-indigo-500 rounded p-0.5 font-bold text-indigo-700">
                    </td>
                    <td class="py-2 pr-2">
                        <input type="text" value="${ticket.desc}" oninput="updateTicket(${idx}, 'desc', this.value)" class="w-full bg-transparent border-b border-transparent hover:border-slate-200 focus:border-indigo-500 rounded p-0.5">
                    </td>
                    <td class="py-2 pr-2">
                        <select onchange="updateTicket(${idx}, 'status', this.value)" class="bg-transparent border border-transparent hover:border-slate-300 rounded p-0.5 text-xs focus:border-indigo-500">
                            <option value="Open" ${ticket.status === 'Open' ? 'selected' : ''}>Open</option>
                            <option value="Resolved" ${ticket.status === 'Resolved' ? 'selected' : ''}>Resolved</option>
                        </select>
                    </td>
                    <td class="py-2 text-right">
                        <button onclick="removeTicketRow(${idx})" class="text-red-500 hover:text-red-700 font-bold">×</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function addTicketRow() {
            state.tickets.push({ id: `TKT-${Math.floor(100 + Math.random() * 900)}`, desc: '', status: 'Open' });
            renderTickets();
            saveToLocalStorage();
        }

        function updateTicket(idx, field, val) {
            state.tickets[idx][field] = val;
            debouncedSave();
        }

        function removeTicketRow(idx) {
            state.tickets.splice(idx, 1);
            renderTickets();
            saveToLocalStorage();
        }

        // Action Item Log logic
        function renderActions() {
            const tbody = document.getElementById('actions-tbody');
            tbody.innerHTML = '';
            state.actions.forEach((act, idx) => {
                const tr = document.createElement('tr');
                tr.className = 'hover:bg-slate-50';
                tr.innerHTML = `
                    <td class="py-2 pr-2">
                        <input type="text" value="${act.task}" oninput="updateAction(${idx}, 'task', this.value)" class="w-full bg-transparent border-b border-transparent hover:border-slate-200 focus:border-indigo-500 rounded p-0.5">
                    </td>
                    <td class="py-2 pr-2">
                        <input type="text" value="${act.owner}" oninput="updateAction(${idx}, 'owner', this.value)" class="w-full bg-transparent border-b border-transparent hover:border-slate-200 focus:border-indigo-500 rounded p-0.5 font-semibold text-slate-700">
                    </td>
                    <td class="py-2 pr-2">
                        <select onchange="updateAction(${idx}, 'priority', this.value)" class="bg-transparent border border-transparent hover:border-slate-300 rounded p-0.5 text-xs focus:border-indigo-500">
                            <option value="High" ${act.priority === 'High' ? 'selected' : ''}>High</option>
                            <option value="Medium" ${act.priority === 'Medium' ? 'selected' : ''}>Medium</option>
                            <option value="Low" ${act.priority === 'Low' ? 'selected' : ''}>Low</option>
                        </select>
                    </td>
                    <td class="py-2 text-right">
                        <button onclick="removeActionRow(${idx})" class="text-red-500 hover:text-red-700 font-bold">×</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function addActionRow() {
            state.actions.push({ task: '', owner: '', priority: 'Medium' });
            renderActions();
            saveToLocalStorage();
        }

        function updateAction(idx, field, val) {
            state.actions[idx][field] = val;
            debouncedSave();
        }

        function removeActionRow(idx) {
            state.actions.splice(idx, 1);
            renderActions();
            saveToLocalStorage();
        }

        // Bottom Survey Feedback Section Renderer
        function renderFeedbackSection() {
            document.getElementById('fb-surveys-reviewed').checked = state.feedback.surveysReviewed || false;
            document.getElementById('fb-surveys-count').value = state.feedback.surveysCount || 0;
            document.getElementById('fb-peer-reviewed').checked = state.feedback.peerReviewed || false;
            document.getElementById('fb-peer-count').value = state.feedback.peerCount || 0;
            document.getElementById('fb-notes').value = state.feedback.notes || '';
        }

        function updateFeedbackField(field, value) {
            state.feedback[field] = value;
            debouncedSave();
        }

        // Local Browser Save Engines
        function saveToLocalStorage() {
            localStorage.setItem('handoverDataV2', JSON.stringify(state));
        }

        function loadFromLocalStorage() {
            const saved = localStorage.getItem('handoverDataV2');
            if (saved) {
                try {
                    state = JSON.parse(saved);
                } catch (e) {
                    console.error("Failed parsing handover data v2. Initializing standard template.", e);
                    buildDefaultState();
                }
            } else {
                buildDefaultState();
            }
        }

        function clearData() {
            if (confirm("Reset layout? This clears all values permanently from cache.")) {
                localStorage.removeItem('handoverDataV2');
                buildDefaultState();
                renderAll();
            }
        }

        let timeout;
        function debouncedSave() {
            clearTimeout(timeout);
            timeout = setTimeout(saveToLocalStorage, 500);
        }

        // Prepare full dossier print document compile
        function compilePrintDossier() {
            const portal = document.getElementById('print-dossier');
            portal.innerHTML = '';

            // Master Cover Info
            let html = `
                <div class="border-b-2 border-slate-900 pb-4 mb-8">
                    <h1 class="text-2xl font-bold text-slate-900">Apprentice Team Manager Handover Dossier</h1>
                    <p class="text-xs text-slate-500">Comprehensive Operational Record for Team: ${state.metadata.team || 'Unspecified'}</p>
                    <div class="grid grid-cols-2 gap-4 mt-4 text-xs">
                        <div><strong>Apprentice Manager:</strong> ${state.metadata.apprentice || 'N/A'}</div>
                        <div><strong>Permanent Manager:</strong> ${state.metadata.permanent || 'N/A'}</div>
                        <div><strong>Backfill Duration:</strong> ${state.metadata.start || 'N/A'} to ${state.metadata.end || 'N/A'} (${state.metadata.durationDays} Days)</div>
                    </div>
                </div>
            `;

            // Sequential Advisor Roster Daily Records Output
            html += `<h2 class="text-base font-bold text-slate-900 mb-4 tracking-wider uppercase border-b border-slate-300 pb-1">Individual Advisor Activity ledgers</h2>`;
            state.advisors.forEach(adv => {
                html += `
                    <div class="advisor-print-block print-card p-4 bg-white border border-slate-300 rounded mb-6">
                        <div class="flex justify-between items-center border-b border-slate-200 pb-2 mb-3">
                            <span class="text-sm font-bold text-slate-900">${adv.name}</span>
                            <span class="text-xs font-bold text-slate-500">Advisor ID: #${adv.id}</span>
                        </div>
                        <table class="w-full text-left text-[10px] border-collapse">
                            <thead>
                                <tr class="bg-slate-50 border-b border-slate-300 text-slate-600 font-bold uppercase">
                                    <th class="p-1.5 w-16">Day</th>
                                    <th class="p-1.5 w-32">Status / Exception</th>
                                    <th class="p-1.5 w-24">Productivity</th>
                                    <th class="p-1.5 w-20 text-center">QA Done?</th>
                                    <th class="p-1.5 w-20 text-center">Check-In?</th>
                                    <th class="p-1.5">Context / Daily Notes</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200">
                `;

                adv.dailyLogs.forEach(log => {
                    html += `
                        <tr>
                            <td class="p-1.5 font-semibold text-slate-600">Day ${log.dayNum}</td>
                            <td class="p-1.5">${log.status}</td>
                            <td class="p-1.5">${log.tasks || '0'}</td>
                            <td class="p-1.5 text-center">${log.evaluation ? 'Yes' : 'No'}</td>
                            <td class="p-1.5 text-center">${log.oneToOne ? 'Yes' : 'No'}</td>
                            <td class="p-1.5 text-slate-600">${log.notes || '-'}</td>
                        </tr>
                    `;
                });

                html += `
                            </tbody>
                        </table>
                    </div>
                `;
            });

            // Feedback and Tickets
            html += `
                <div class="advisor-print-block print-card p-4 bg-white border border-slate-300 rounded mb-6 mt-8">
                    <h2 class="text-sm font-bold text-slate-900 pb-2 mb-3 border-b border-slate-300 uppercase">Surveys, Feedback & Observations Summary</h2>
                    <div class="grid grid-cols-2 gap-4 text-xs mb-4">
                        <div>
                            <strong>Customer Surveys Reviewed:</strong> ${state.feedback.surveysReviewed ? 'Yes (' + state.feedback.surveysCount + ')' : 'No'}
                        </div>
                        <div>
                            <strong>Peer Feedback Reviewed:</strong> ${state.feedback.peerReviewed ? 'Yes (' + state.feedback.peerCount + ')' : 'No'}
                        </div>
                    </div>
                    <div class="text-xs mb-4">
                        <strong>Survey & Feedback Insights Summary:</strong>
                        <p class="text-slate-600 mt-1">${state.feedback.notes || 'No insights logged.'}</p>
                    </div>
                    <div class="text-xs">
                        <strong>Handover Insights & Observations:</strong>
                        <p class="text-slate-600 mt-1">${state.observations || 'No observation notes logged.'}</p>
                    </div>
                </div>
            `;

            // Active Technical Issues & Action List
            html += `
                <div class="advisor-print-block print-card p-4 bg-white border border-slate-300 rounded mb-6">
                    <h2 class="text-sm font-bold text-slate-900 pb-2 mb-3 border-b border-slate-300 uppercase">Tickets & Key Handoff Activities</h2>
                    
                    <div class="mb-4">
                        <strong class="text-xs text-slate-700">Tickets Logged:</strong>
                        <ul class="list-disc list-inside text-xs text-slate-600 mt-1">
                            ${state.tickets.map(t => `<li><strong>${t.id}:</strong> ${t.desc || '(No Description)'} [${t.status}]</li>`).join('') || '<li>No tickets logged.</li>'}
                        </ul>
                    </div>

                    <div>
                        <strong class="text-xs text-slate-700">Action Items & Tasks for Follow-Up:</strong>
                        <ul class="list-disc list-inside text-xs text-slate-600 mt-1">
                            ${state.actions.map(a => `<li><strong>${a.task || '(No Task Details)'}</strong> [Priority: ${a.priority}] - Owner: ${a.owner || 'N/A'}</li>`).join('') || '<li>No follow-up actions logged.</li>'}
                        </ul>
                    </div>
                </div>
            `;

            portal.innerHTML = html;
        }

        // Trigger PDF printer
        function exportToPDF() {
            compilePrintDossier();
            window.print();
        }
    </script>
</body>
</html>
