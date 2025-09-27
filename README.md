<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Angel Duran - Field Engineer Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f5f5f4; /* Warm Neutral: Stone 100 */
        }
        .nav-link {
            transition: all 0.3s ease;
            border-bottom: 2px solid transparent;
        }
        .nav-link.active {
            border-bottom-color: #3b82f6; /* Blue 500 */
            color: #1f2937; /* Gray 800 */
        }
        .content-section {
            display: none;
        }
        .content-section.active {
            display: block;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 45vh;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -30px;
            top: 0;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background-color: #3b82f6;
            border: 4px solid #f5f5f4;
        }
        .timeline-path {
            position: absolute;
            left: -21px;
            top: 20px;
            width: 2px;
            height: calc(100% - 20px);
            background-color: #d1d5db;
        }
    </style>
</head>
<body class="text-gray-700">

    <div id="app" class="max-w-7xl mx-auto p-4 sm:p-6 lg:p-8">

        <header class="text-center py-10 border-b border-gray-200">
            <h1 class="text-4xl md:text-5xl font-bold text-gray-800">ANGEL DURAN</h1>
            <p class="mt-2 text-lg text-gray-500">(209) 289-8453 | Phoenix, Arizona</p>
            <div class="mt-6 max-w-3xl mx-auto bg-white p-6 rounded-lg shadow-sm">
                <h2 class="text-xl font-semibold text-gray-800 mb-2">Professional Summary</h2>
                <p id="summary" class="text-gray-600">Highly qualified and motivated candidate transitioning into a Field Engineering role, leveraging eight years of proven, hands-on carpentry expertise in complex commercial and residential projects. Eager to combine extensive field knowledge of construction means and methods, quality assurance, and scheduling with formal education in construction/business management. Dedicated to supporting project teams in layout, documentation, cost control, and ensuring technical compliance from the foundation up.</p>
            </div>
        </header>

        <nav class="sticky top-0 bg-white/80 backdrop-blur-md z-10 my-8 rounded-lg shadow-sm">
            <ul class="flex justify-center items-center space-x-4 sm:space-x-8 p-4">
                <li><a href="#overview" class="nav-link font-medium text-gray-500 hover:text-gray-800 pb-2 active">Overview</a></li>
                <li><a href="#timeline" class="nav-link font-medium text-gray-500 hover:text-gray-800 pb-2">Career Timeline</a></li>
                <li><a href="#projects" class="nav-link font-medium text-gray-500 hover:text-gray-800 pb-2">Project Showcase</a></li>
            </ul>
        </nav>

        <main id="main-content">
            <section id="overview" class="content-section active p-4 md:p-8 bg-white rounded-lg shadow-sm">
                <h2 class="text-2xl font-bold text-center text-gray-800 mb-2">Core Competencies</h2>
                <p class="text-center text-gray-500 max-w-3xl mx-auto mb-8">This section provides a high-level view of my capabilities, blending field-tested expertise with modern construction technology. The chart below visualizes the balance between hands-on trade skills and technical software proficiency, representing a key advantage in bridging the gap between design and execution.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center mb-12">
                    <div class="bg-gray-50 p-6 rounded-lg">
                        <h3 class="text-3xl font-bold text-blue-600">8+ Years</h3>
                        <p class="text-gray-500">Hands-On Field Experience</p>
                    </div>
                    <div class="bg-gray-50 p-6 rounded-lg">
                        <h3 class="text-3xl font-bold text-blue-600">OSHA 10</h3>
                        <p class="text-gray-500">Certified Safety Leader</p>
                    </div>
                    <div class="bg-gray-50 p-6 rounded-lg">
                        <h3 class="text-3xl font-bold text-blue-600">Procore</h3>
                        <p class="text-gray-500">Proficient User</p>
                    </div>
                </div>
                <div class="chart-container">
                    <canvas id="skillsChart"></canvas>
                </div>
            </section>

            <section id="timeline" class="content-section p-4 md:p-8 bg-white rounded-lg shadow-sm">
                   <h2 class="text-2xl font-bold text-center text-gray-800 mb-2">Career & Education Timeline</h2>
                   <p class="text-center text-gray-500 max-w-3xl mx-auto mb-12">My career path shows a deliberate transition from hands-on trade leadership to a technical management role. This timeline highlights key responsibilities and formal training, demonstrating a commitment to continuous growth within the construction industry.</p>
                <div class="relative pl-8">
                    <div id="timeline-container"></div>
                </div>
            </section>

            <section id="projects" class="content-section p-4 md:p-8 bg-white rounded-lg shadow-sm">
                   <h2 class="text-2xl font-bold text-center text-gray-800 mb-2">Project Showcase</h2>
                   <p class="text-center text-gray-500 max-w-3xl mx-auto mb-8">Below are examples of projects where I applied critical thinking, planning, and advanced trade skills. These experiences showcase my ability to manage complex tasks, ensure quality, and contribute to successful project outcomes, from large-scale commercial structures to high-detail residential developments.</p>
                <div id="projects-container" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                </div>
            </section>
        </main>

    </div>

    <script>
        const appData = {
            skills: {
                labels: ['Field Engineering', 'Trade Craft', 'Safety', 'Software'],
                data: [90, 95, 90, 85],
                tooltips: [
                    'Surveying/Layout, Advanced Blueprint Reading (Structural, Architectural), Quality Control (QC), Subcontractor Coordination, Material Take-offs, Construction Sequencing.',
                    'Rough Framing, Interior/Exterior Finish Carpentry, Rated shaft walls, Metal Stud Framing, Acoustic and Structural ceilings.',
                    'Job Hazard Analysis (JHA), Tool Talk Delivery, LOTO Procedures, Fall Protection.',
                    'Advanced Excel and Procore knowledge.'
                ]
            },
            timeline: [
                {
                    type: 'Professional Experience',
                    title: 'Foreman',
                    source: 'Cantua Construction, Hulse Construction, Western Partitions Inc',
                    date: '2016 - 2024 (8 Years Field Expertise)',
                    details: [
                        "Quality Assurance & Compliance: Successfully executed all stages of rough and finish carpentry, demolition, and new build specifications, serving as the primary quality check point for complex structural assembly and high-tolerance finishes.",
                        "Coordination & Interpretation: Regularly interpreted and executed technical specifications from structural and architectural drawings to resolve field conflicts, ensuring all project phases were executed with proper trade coordination.",
                        "Scheduling & Logistics: Collaborated with Site Superintendents to adjust work plans, ensuring efficient material flow and task sequencing to maintain tight project deadlines.",
                        "Leadership & Safety: Functioned as a team lead, mentoring junior carpenters and consistently enforcing strict job site safety protocols, including daily safety briefings and proper equipment usage.",
                        "Problem Resolution: Applied in-depth knowledge of building codes and trade practices to proactively identify design ambiguities and propose practical, cost-effective field solutions.",
                    ]
                },
                {
                    type: 'Education',
                    title: 'Business Management',
                    source: 'Pima Community College, Tucson, AZ',
                    date: 'Expected 2025',
                    details: [
                        "Pursuing formal education to supplement extensive field expertise with core business and management principles."
                    ]
                },
                {
                    type: 'Training',
                    title: 'Journeyman Program',
                    source: 'Carpenters Union 1912',
                    date: 'Completed 2020',
                    details: [
                        "Relevant Focus: Surveying, Construction Documentation, Scheduling, Cost Control, Safety, Subcontractors Coordination."
                    ]
                },
                {
                    type: 'Certifications',
                    title: 'Safety & Equipment',
                    source: 'Certified',
                    date: '2021 & Ongoing',
                    details: [
                        "OSHA 10-Hour Construction Safety Certification",
                        "Aerial Lift Operation",
                        "Scaffolding Competent Person",
                        "Powder Actuated Tools",
                        "Fall Protection"
                    ]
                }
            ],
            projects: [
                {
                    title: 'Sour Autism Center (2025)',
                    details: [
                        "Managed material staging and just-in-time delivery for specific framing phases to optimize storage space on a highly congested urban site.",
                        "Assisted in generating Submittals and RFIs to implement design changes, ensuring the most cost-efficient project outcomes."
                    ]
                },
                {
                    title: 'St. Joseph Hospital (2023)',
                    details: [
                        "Executed detailed interior finish carpentry packages, requiring precise installation of custom millwork and cabinetry, serving as the final point of quality acceptance before client handover."
                    ]
                }
            ]
        };

        document.addEventListener('DOMContentLoaded', () => {
            const navLinks = document.querySelectorAll('.nav-link');
            const contentSections = document.querySelectorAll('.content-section');
            const timelineContainer = document.getElementById('timeline-container');
            const projectsContainer = document.getElementById('projects-container');
            
            function renderTimeline() {
                let html = '';
                appData.timeline.forEach((item, index) => {
                    const isLast = index === appData.timeline.length - 1;
                    const detailsHtml = item.details.map(d => `<li class="text-gray-600">${d}</li>`).join('');
                    html += `
                        <div class="relative mb-8">
                            <div class="timeline-item"></div>
                            ${!isLast ? '<div class="timeline-path"></div>' : ''}
                            <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                                <p class="text-sm font-medium text-blue-600">${item.type.toUpperCase()}</p>
                                <h3 class="text-xl font-bold text-gray-800 mt-1">${item.title}</h3>
                                <p class="text-md text-gray-500 mb-4">${item.source} &bull; ${item.date}</p>
                                <ul class="list-disc list-inside space-y-2">
                                    ${detailsHtml}
                                </ul>
                            </div>
                        </div>
                    `;
                });
                timelineContainer.innerHTML = html;
            }

            function renderProjects() {
                let html = '';
                appData.projects.forEach(project => {
                    const detailsHtml = project.details.map(d => `<li class="text-gray-600">${d}</li>`).join('');
                    html += `
                        <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="text-xl font-bold text-gray-800 mb-4">${project.title}</h3>
                            <ul class="list-disc list-inside space-y-2">
                                ${detailsHtml}
                            </ul>
                        </div>
                    `;
                });
                projectsContainer.innerHTML = html;
            }
            
            navLinks.forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    
                    navLinks.forEach(l => l.classList.remove('active'));
                    e.target.classList.add('active');

                    contentSections.forEach(s => s.classList.remove('active'));
                    const targetId = e.target.getAttribute('href').substring(1);
                    document.getElementById(targetId).classList.add('active');
                });
            });

            const ctx = document.getElementById('skillsChart').getContext('2d');
            const skillsChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: appData.skills.labels,
                    datasets: [{
                        label: 'Proficiency Level',
                        data: appData.skills.data,
                        backgroundColor: [
                            'rgba(59, 130, 246, 0.6)',
                            'rgba(16, 185, 129, 0.6)',
                            'rgba(249, 115, 22, 0.6)',
                            'rgba(107, 114, 128, 0.6)'
                        ],
                        borderColor: [
                            '#3b82f6',
                            '#10b981',
                            '#f97316',
                            '#6b7280'
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            beginAtZero: true,
                            max: 100,
                            ticks: {
                                callback: function(value) {
                                    return value + '%'
                                }
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return ` Proficiency: ${context.raw}%`;
                                },
                                afterBody: function(context) {
                                    const index = context[0].dataIndex;
                                    const details = appData.skills.tooltips[index];
                                    return details.split(',').map(s => s.trim());
                                }
                            }
                        }
                    }
                }
            });

            renderTimeline();
            renderProjects();
        });
    </script>
</body>
</html>
