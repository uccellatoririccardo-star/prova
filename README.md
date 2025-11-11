# prova
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Analisi di Mercato Interattiva - 9 Nov 2025</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            max-height: 400px;
        }
        [role="tabpanel"] {
            display: none;
        }
        [role="tabpanel"][aria-hidden="false"] {
            display: block;
        }
        .europa-content {
            display: none;
        }
        .europa-content.active {
            display: block;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="container mx-auto p-4 md:p-8 max-w-7xl">
        
        <header class="mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-blue-800 mb-2">Mercati globali frenati da tech in ripiegamento e incertezza macro-US</h1>
            <p class="text-lg text-gray-600">Morning Market Brief del 9 Novembre 2025</p>
        </header>

        <nav class="mb-6" role="tablist" aria-label="Analisi di Mercato">
            <div class="flex flex-wrap border-b border-gray-300">
                <button role="tab" aria-selected="true" aria-controls="pane-sintesi" id="tab-sintesi" class="nav-tab text-sm md:text-base font-medium py-3 px-4 md:px-6 border-b-2 border-blue-600 text-blue-700 bg-white rounded-t-lg focus:outline-none">
                    Sintesi Standard
                </button>
                <button role="tab" aria-selected="false" aria-controls="pane-temi" id="tab-temi" class="nav-tab text-sm md:text-base font-medium py-3 px-4 md:px-6 text-gray-600 hover:text-blue-600 focus:outline-none">
                    Temi Globali (Extended)
                </button>
                <button role="tab" aria-selected="false" aria-controls="pane-europa" id="tab-europa" class="nav-tab text-sm md:text-base font-medium py-3 px-4 md:px-6 text-gray-600 hover:text-blue-600 focus:outline-none">
                    Focus Italia & Europa
                </button>
                <button role="tab" aria-selected="false" aria-controls="pane-outlook" id="tab-outlook" class="nav-tab text-sm md:text-base font-medium py-3 px-4 md:px-6 text-gray-600 hover:text-blue-600 focus:outline-none">
                    Outlook Trimestrale
                </button>
            </div>
        </nav>

        <main>
            <div role="tabpanel" id="pane-sintesi" aria-labelledby="tab-sintesi" aria-hidden="false">
                <section class="mb-6">
                    <p class="text-gray-700 mb-6 font-semibold text-lg border-l-4 border-blue-500 pl-3">
                        Panoramica rapida dei mercati alla chiusura di USA/Asia e dei temi chiave della giornata.
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                        <div class="bg-white p-5 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-lg text-gray-800 mb-2">Mercati USA</h3>
                            <p class="text-gray-600">Negli Stati Uniti, i mercati hanno chiuso in modo misto: il S&P 500 e il Dow Jones hanno registrato guadagni limitati mentre il <span class="font-medium text-red-600">Nasdaq Composite ha chiuso in calo</span>, penalizzato dal settore tecnologico. (Reuters)</p>
                        </div>
                        <div class="bg-white p-5 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-lg text-gray-800 mb-2">Mercati Asia</h3>
                            <p class="text-gray-600">La seduta è stata debole con gli investitori che scontano rischi legati alla crescita e all’orientamento della <span class="font-medium text-red-600">politica monetaria globale</span>. (STL.News)</p>
                        </div>
                        <div class="bg-white p-5 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-lg text-gray-800 mb-2">Mercati Europa</h3>
                            <p class="text-gray-600">I listini hanno chiuso la settimana in <span class="font-medium text-yellow-700">leggera flessione</span>, influenzati dal nervosismo tecnico e dalle valutazioni elevate nel segmento growth. (Anadolu Ajansı)</p>
                        </div>
                    </div>
                    
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div class="lg:col-span-2 bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-xl text-gray-800 mb-4">📰 Notizie Chiave</h3>
                            <ul class="space-y-3">
                                <li class="flex items-start">
                                    <span class="text-blue-600 mr-3 mt-1">▶</span>
                                    <p class="text-gray-700"><span class="font-semibold">Tech/IA Sotto Pressione:</span> Le azioni legate all’IA sono al centro delle preoccupazioni, con valutazioni che molti analisti considerano eccessive e suscettibili di una correzione. (The Guardian)</p>
                                </li>
                                <li class="flex items-start">
                                    <span class="text-blue-600 mr-3 mt-1">▶</span>
                                    <p class="text-gray-700"><span class="font-semibold">Incertezza Dati USA:</span> Il prolungato shutdown del governo federale riduce la disponibilità di dati macro ufficiali, aumentando l’incertezza sulle mosse future della Federal Reserve. (MarketWatch)</p>
                                </li>
                                <li class="flex items-start">
                                    <span class="text-blue-600 mr-3 mt-1">▶</span>
                                    <p class="text-gray-700"><span class="font-semibold">Euro Digitale:</span> Le banche italiane supportano il progetto della BCE, pur chiedendo che i costi correlati siano diluiti nel tempo. (Reuters)</p>
                                </li>
                            </ul>
                        </div>
                        <div class="bg-blue-50 p-6 rounded-lg border border-blue-200">
                            <h3 class="font-bold text-xl text-blue-800 mb-4">🎯 Insight Rapido</h3>
                            <p class="text-gray-700">
                                Il mercato entra in una fase di maggiore prudenza: il rallentamento del comparto tech/IA, l’incertezza sui dati macro e la mancanza di una direzione chiara della politica monetaria stanno rendendo gli investitori più selettivi. 
                            </p>
                            <p class="text-gray-700 mt-3">
                                In questo contesto, la <span class="font-semibold">rotazione verso titoli difensivi</span> o settori meno esposti al rischio di tasso potrebbe prevalere nel breve termine.
                            </p>
                        </div>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200 mt-6">
                        <h3 class="font-bold text-xl text-gray-800 mb-4">📅 Agenda del Giorno</h3>
                        <ul class="space-y-2 text-gray-700">
                            <li class="flex items-start">
                                <span class="text-gray-500 mr-3 mt-1">▪</span>
                                Verifica di eventuali comunicazioni alternative ai tradizionali indicatori macro USA post-shutdown.
                            </li>
                            <li class="flex items-start">
                                <span class="text-gray-500 mr-3 mt-1">▪</span>
                                Attenzione alle dichiarazioni della Fed e alle operazioni delle banche centrali che saranno lette come segnali anche per Europa.
                            </li>
                            <li class="flex items-start">
                                <span class="text-gray-500 mr-3 mt-1">▪</span>
                                Apertura europea: monitorare la reazione degli investitori al rallentamento tecnologico e al sentiment più prudente sui tassi.
                            </li>
                        </ul>
                    </div>
                </section>
            </div>

            <div role="tabpanel" id="pane-temi" aria-labelledby="tab-temi" aria-hidden="true">
                <section>
                    <p class="text-gray-700 mb-6 font-semibold text-lg border-l-4 border-blue-500 pl-3">
                        Analisi estesa dei flussi di mercato e del sentiment sulla politica monetaria e sulle valutazioni del settore tecnologico (Extended Morning Market Brief).
                    </p>
                    
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200 mb-6">
                        <h3 class="font-bold text-xl text-gray-800 mb-4">Flussi & Politica Monetaria</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div class="space-y-3">
                                <h4 class="font-semibold text-lg text-gray-700">Flussi e Asset Allocation</h4>
                                <p class="text-gray-600">Malgrado la debolezza degli indici, i flussi verso le azioni globali non si sono fermati completamente, indicando che alcuni investitori stanno riasset­tando piuttosto che abbandonare l’equity. Tuttavia, l’interesse verso asset obbligazionari più brevi e strumenti a minor rischio sta aumentando. (The Economist)</p>
                                <p class="text-gray-600">I mercati obbligazionari mostrano una crescente oscillazione nei rendimenti, mentre il petrolio continua a segnalare offerta in eccesso e domanda relativamente piatta.</p>
                            </div>
                            <div class="space-y-3">
                                <h4 class="font-semibold text-lg text-gray-700">Valutazioni e Vulnerabilità</h4>
                                <p class="text-gray-600">Il consensus è che il ciclo di allentamento globale possa essere prossimo al termine, il che implica che i tassi non potranno scendere ulteriormente come sperato dagli investitori. Questo cambia la dinamica del rischio: asset growth, tech, duration lunga diventano più vulnerabili.</p>
                                <p class="text-gray-600">Le valutazioni elevate nel settore tecnologico sono sotto esame: gli investitori chiedono più evidenza di guadagni sostenibili per giustificare i multipli attuali.</p>
                            </div>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-xl text-gray-800 mb-4">Valutazioni Tech e IA: Il Divario</h3>
                            <p class="text-gray-700 mb-4">Le valutazioni sono in un momento critico. Gli investitori chiedono più evidenza di guadagni sostenibili per giustificare i multipli attuali, alimentando il nervosismo sul Nasdaq.</p>
                            <div class="chart-container h-64 md:h-80">
                                <canvas id="techValuationChart"></canvas>
                            </div>
                        </div>
                        
                        <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                            <h3 class="font-bold text-xl text-gray-800 mb-4">Impatto Shutdown USA</h3>
                            <p class="text-gray-700 mb-4">L'impasse politica e la carenza di dati macro ufficiali creano un vuoto informativo che complica le decisioni della Federal Reserve e aumenta la volatilità. Il processo è chiaro:</p>
                            <div class="flex flex-col space-y-2">
                                <div class="bg-gray-100 p-3 rounded-md text-center font-medium">Shutdown Federale USA</div>
                                <div class="text-center text-2xl text-blue-600">↓</div>
                                <div class="bg-gray-100 p-3 rounded-md text-center font-medium">Mancanza Dati Macro Ufficiali</div>
                                <div class="text-center text-2xl text-blue-600">↓</div>
                                <div class="bg-gray-100 p-3 rounded-md text-center font-medium">Incertezza sulle Mosse della Fed</div>
                                <div class="text-center text-2xl text-blue-600">↓</div>
                                <div class="bg-red-50 border border-red-200 p-3 rounded-md text-center font-medium text-red-700">Aumento Prudenza e Volatilità</div>
                            </div>
                        </div>
                    </div>
                </section>
            </div>

            <div role="tabpanel" id="pane-europa" aria-labelledby="tab-europa" aria-hidden="true">
                <section>
                    <p class="text-gray-700 mb-6 font-semibold text-lg border-l-4 border-blue-500 pl-3">
                        «Italia e Europa in bilico tra tech globale, tassi e contesti strutturali». Analisi dettagliata per settori chiave.
                    </p>
                    <div class="flex flex-wrap gap-2 mb-6">
                        <button class="europa-tab-button bg-blue-600 text-white py-2 px-5 rounded-full text-sm font-medium focus:outline-none" data-target="europa-banche">
                            Banche
                        </button>
                        <button class="europa-tab-button bg-white text-gray-700 border border-gray-300 hover:bg-gray-100 py-2 px-5 rounded-full text-sm font-medium focus:outline-none" data-target="europa-obbligazioni">
                            Obbligazioni
                        </button>
                        <button class="europa-tab-button bg-white text-gray-700 border border-gray-300 hover:bg-gray-100 py-2 px-5 rounded-full text-sm font-medium focus:outline-none" data-target="europa-energia">
                            Energia
                        </button>
                        <button class="europa-tab-button bg-white text-gray-700 border border-gray-300 hover:bg-gray-100 py-2 px-5 rounded-full text-sm font-medium focus:outline-none" data-target="europa-bce">
                            BCE
                        </button>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200 min-h-[300px]">
                        <div id="europa-banche" class="europa-content active space-y-3">
                            <h3 class="font-bold text-xl text-gray-800 mb-3">Settore Bancario: Tra Margini Favorevoli e Rischio Credito</h3>
                            <p class="text-gray-700">Il settore bancario italiano si trova esposto a due forze in contrapposizione: da un lato un contesto di margini da interesse più favorevoli rispetto all’era dei tassi bassissimi, dall’altro l’incertezza sui costi di raccolta e la qualità del credito in un’economia che rallenta.</p>
                            <p class="text-gray-700"><span class="font-semibold">Posizionamento:</span> Le banche che hanno già iniziato una trasformazione digitale e diversificano i ricavi da interessi verso commissioni e servizi, sono meglio posizionate. Ma restano vulnerabili quelle che dipendono ancora in larga parte dalla struttura tradizionale del business, soprattutto se emergono shock esterni o un’accelerazione dei rendimenti.</p>
                            <p class="text-gray-700"><span class="font-semibold">Euro Digitale:</span> Le istituzioni italiane supportano il progetto del digital euro dell’ECB, pur segnalando la necessità di diluire i costi legati all’implementazione.</p>
                        </div>
                        <div id="europa-obbligazioni" class="europa-content space-y-3">
                            <h3 class="font-bold text-xl text-gray-800 mb-3">Obbligazioni: Rischio Duration per l'Europa Periferica</h3>
                            <p class="text-gray-700">L’Europa periferica – Italia compresa – si trova a dover gestire un contesto in cui i rendimenti sono saliti e la duration è diventata un fattore di rischio. I rendimenti dei titoli sovrani europei continuano a salire e gli spread delle economie periferiche restano sotto osservazione in un contesto di tassi potenzialmente più elevati.</p>
                            <p class="text-gray-700">I titoli di Stato italiani, pur con spread ancora contenuti, richiedono un monitoraggio attento: un repentino rialzo globale dei tassi può provocare una compressione del valore dei portafogli e un aumento dei costi di finanziamento per molti attori domestici.</p>
                        </div>
                        <div id="europa-energia" class="europa-content space-y-3">
                            <h3 class="font-bold text-xl text-gray-800 mb-3">Energia: La Doppia Contraddizione e le Utility Green</h3>
                            <p class="text-gray-700">Il settore energetico vive una doppia contraddizione: il calo dei prezzi delle materie prime penalizza le società integrate tradizionali. Al contempo, la spinta regolatoria verso la decarbonizzazione apre una finestra per le utility “green”.</p>
                            <p class="text-gray-700">In Italia, aziende come Enel ed Edison stanno rimodellando i loro piani industriali verso efficienza, riduzione del debito e investimenti in rinnovabili. Ma restano esposte al rischio di politiche energetiche domestiche che potrebbero comprimere i margini.</p>
                        </div>
                        <div id="europa-bce" class="europa-content space-y-3">
                            <h3 class="font-bold text-xl text-gray-800 mb-3">BCE: Approccio Attendista e Normalizzazione Graduale</h3>
                            <p class="text-gray-700">La politica monetaria europea resta condizionata dalla traiettoria dell’inflazione e dalla stabilità del sistema finanziario. L’European Central Bank mantiene un approccio "data-dependent" e le prossime comunicazioni saranno importanti per indirizzare le aspettative.</p>
                            <p class="text-gray-700">La normalizzazione del bilancio e della struttura del credito banca-centro saranno graduali. Questo crea uno scenario in cui <span class="font-semibold">tassi stabili o moderatamente più alti</span> diventano lo scenario base, aumentando la vulnerabilità di asset a lungo termine o fortemente levereggiati.</p>
                        </div>
                    </div>
                </section>
            </div>

            <div role="tabpanel" id="pane-outlook" aria-labelledby="tab-outlook" aria-hidden="true">
                <section>
                    <p class="text-gray-700 mb-6 font-semibold text-lg border-l-4 border-blue-500 pl-3">
                        Scenario più probabile per il prossimo trimestre e principali rischi da monitorare per la gestione del portafoglio.
                    </p>
                    
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200 mb-6">
                        <h3 class="font-bold text-xl text-gray-800 mb-4">Scenario Trimestrale: Tassi Stabili e Crescita Modesta</h3>
                        <p class="text-gray-700 mb-3">Guardando al trimestre che viene, lo scenario più probabile rimane quello di <span class="font-semibold">tassi in Europa stabili o in lieve aumento</span>, in presenza di inflazione che si rifiuta di scendere rapidamente e di una crescita economica che resta modesta.</p>
                        <p class="text-gray-700 mb-3"><span class="font-semibold">Settori Posizionati:</span> Banche con bilanci solidi, trasformazione digitale e diversificazione dei ricavi. Utility orientate alla transizione energetica, con un profilo rischio/rendimento più favorevole rispetto alle società integrate petrolifere.</p>
                        <p class="text-gray-700"><span class="font-semibold">Gestione:</span> La selezione degli investimenti, la conservazione di una parte di liquidità e un’attenta gestione della duration restano elementi essenziali per affrontare il prossimo periodo con maggiore tranquillità.</p>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                        <h3 class="font-bold text-xl text-gray-800 mb-4">Analisi Interattiva dei Rischi</h3>
                        <p class="text-gray-700 mb-6">Clicca su una sezione del grafico o sulla legenda per visualizzare i dettagli di ciascun fattore di rischio e prepararsi al contesto più volatile.</p>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                            <div class="chart-container h-64 md:h-80">
                                <canvas id="riskOutlookChart"></canvas>
                            </div>
                            <div id="risk-detail-content" class="bg-gray-50 p-5 rounded-lg border border-gray-200 min-h-[250px]">
                                <h4 class="font-bold text-lg text-blue-800 mb-2">Seleziona un Rischio</h4>
                                <p class="text-gray-700">Clicca su un segmento del grafico a ciambella per visualizzare qui l'analisi dettagliata del rischio corrispondente.</p>
                            </div>
                        </div>
                    </div>
                </section>
            </div>
        </main>
    </div>

    <script>
        window.addEventListener('DOMContentLoaded', () => {
            
            const tabs = document.querySelectorAll('[role="tab"]');
            const panes = document.querySelectorAll('[role="tabpanel"]');
            
            const tabClasses = {
                active: 'border-blue-600 text-blue-700 bg-white rounded-t-lg',
                inactive: 'border-transparent text-gray-600 hover:text-blue-600'
            };

            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    panes.forEach(pane => {
                        pane.setAttribute('aria-hidden', 'true');
                    });
                    
                    tabs.forEach(t => {
                        t.setAttribute('aria-selected', 'false');
                        // Rimuove la classe attiva da tutte le schede
                        t.classList.remove('border-blue-600', 'text-blue-700', 'bg-white', 'rounded-t-lg');
                        t.classList.add('border-transparent', 'text-gray-600', 'hover:text-blue-600');
                    });
                    
                    const targetPane = document.getElementById(tab.getAttribute('aria-controls'));
                    targetPane.setAttribute('aria-hidden', 'false');
                    
                    tab.setAttribute('aria-selected', 'true');
                    // Aggiunge la classe attiva alla scheda selezionata
                    tab.classList.remove('border-transparent', 'text-gray-600', 'hover:text-blue-600');
                    tab.classList.add('border-blue-600', 'text-blue-700', 'bg-white', 'rounded-t-lg');
                });
            });

            // Inizializza la prima tab come attiva
            document.getElementById('tab-sintesi').click();


            const europaTabs = document.querySelectorAll('.europa-tab-button');
            const europaContents = document.querySelectorAll('.europa-content');
            
            const europaTabClasses = {
                active: 'bg-blue-600 text-white',
                inactive: 'bg-white text-gray-700 border border-gray-300 hover:bg-gray-100'
            };

            europaTabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const targetId = tab.getAttribute('data-target');
                    
                    europaContents.forEach(content => {
                        content.classList.remove('active');
                    });
                    
                    europaTabs.forEach(t => {
                        t.className = t.className.replace(europaTabClasses.active, europaTabClasses.inactive);
                    });
                    
                    document.getElementById(targetId).classList.add('active');
                    tab.className = tab.className.replace(europaTabClasses.inactive, europaTabClasses.active);
                });
            });

            // Correzione e Aggiornamento dell'oggetto riskData con virgolette doppie e contenuto esteso
            const riskData = {
                "Rialzo Tassi Globali": {
                    title: "Rialzo Imprevisto dei Rendimenti Globali",
                    text: "Un rialzo imprevisto e repentino dei rendimenti globali rappresenta il primo rischio. Questo scenario, se si concretizzasse, potrebbe comprimere in modo significativo i titoli finanziari e le obbligazioni, aumentando i costi di finanziamento e il valore del rischio nei portafogli."
                },
                "Peggioramento Macro Globale": {
                    title: "Peggioramento Macroeconomico Globale",
                    text: "Il secondo rischio è un deterioramento della situazione macroeconomica globale più rapido di quello attualmente atteso. Una recessione più profonda o diffusa colpirebbe direttamente la domanda, gli utili aziendali e la qualità del credito su scala internazionale."
                },
                "Regolamentazione Energia": {
                    title: "Interventi Regolatori in Europa/Italia",
                    text: "Un terzo rischio è legato a interventi regolatori, nuove politiche o tasse nel settore energia in Europa o in Italia. Queste mosse potrebbero comprimere gli utili delle utility, anche quelle 'green', alterando l'attuale profilo di rischio/rendimento."
                },
                "Correzione Tech/IA": {
                    title: "Correzione Estesa nel Settore Tech/IA",
                    text: "Infine, una correzione significativa nel settore tecnologico e dell'IA, dove le valutazioni sono percepite come eccessive, potrebbe innescare un sell-off generalizzato e trascinare i mercati globali in una fase di elevata e prolungata volatilità."
                }
            };
            
            const riskDetailContent = document.getElementById('risk-detail-content');

            function updateRiskDetail(label) {
                const data = riskData[label];
                if (data) {
                    riskDetailContent.innerHTML = `
                        <h4 class="font-bold text-lg text-blue-800 mb-2">${data.title}</h4>
                        <p class="text-gray-700">${data.text}</p>
                    `;
                }
            }

            function renderTechChart() {
                const ctx = document.getElementById('techValuationChart').getContext('2d');
                new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: ['Valutazioni Settore IA', 'Guadagni Sostenibili Attesi'],
                        datasets: [{
                            label: 'Divario Valutazione',
                            data: [100, 45], // Dati che indicano il divario
                            backgroundColor: ['rgba(59, 130, 246, 0.7)', 'rgba(156, 163, 175, 0.7)'],
                            borderColor: ['rgba(59, 130, 246, 1)', 'rgba(156, 163, 175, 1)'],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        indexAxis: 'y',
                        plugins: {
                            legend: { display: false },
                            tooltip: {
                                callbacks: {
                                    title: (context) => context[0].label,
                                    label: (context) => `Livello: ${context.raw}`
                                }
                            }
                        },
                        scales: {
                            x: {
                                beginAtZero: true,
                                title: { display: true, text: 'Livello Relativo' }
                            }
                        }
                    }
                });
            }

            function renderRiskChart() {
                const ctx = document.getElementById('riskOutlookChart').getContext('2d');
                const riskLabels = Object.keys(riskData);
                const riskChart = new Chart(ctx, {
                    type: 'doughnut',
                    data: {
                        labels: riskLabels,
                        datasets: [{
                            label: 'Fattori di Rischio',
                            data: [25, 25, 25, 25], // Ponderazione uniforme per visualizzazione
                            backgroundColor: [
                                'rgba(239, 68, 68, 0.8)',   // Rosso per Tassi Globali
                                'rgba(245, 158, 11, 0.8)',  // Arancione per Macro Globale
                                'rgba(59, 130, 246, 0.8)',  // Blu per Regolamentazione
                                'rgba(16, 185, 129, 0.8)'   // Verde per Tech/IA
                            ],
                            borderColor: '#ffffff',
                            borderWidth: 3
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                position: 'bottom',
                                onClick: (e, legendItem) => {
                                    updateRiskDetail(legendItem.text);
                                }
                            },
                            tooltip: {
                                enabled: true,
                                callbacks: {
                                    label: (context) => context.label
                                }
                            }
                        },
                        onClick: (e) => {
                            const activePoints = riskChart.getElementsAtEventForMode(e, 'nearest', { intersect: true }, true);
                            if (activePoints.length) {
                                const firstPoint = activePoints[0];
                                const label = riskChart.data.labels[firstPoint.index];
                                updateRiskDetail(label);
                            }
                        }
                    }
                });
                
                // Inizializza il dettaglio del rischio con il primo elemento
                updateRiskDetail(riskLabels[0]);
            }

            renderTechChart();
            renderRiskChart();
        });
    </script>
</body>
</html>
