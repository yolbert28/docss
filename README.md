<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Visualizador QuickSort, QuickSelect y SortMerge — Pizarra</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tipografías Inter y JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>
  <style>
    .cell-box {
      transition: all 0.25s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .code-line {
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }
    .no-select {
      user-select: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Encabezado superior -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-col xl:flex-row xl:items-center xl:justify-between gap-3">
      <div>
        <div class="flex flex-wrap items-center gap-2">
          <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-mono font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
            QS / Select: DATOS 1..9 | A[10] = +∞
          </span>
          <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-mono font-semibold bg-purple-50 text-purple-700 border border-purple-200">
            SM: A[1..8] + APUNTADOR[0..8]
          </span>
        </div>
        <h1 class="text-lg sm:text-xl font-bold text-slate-900 mt-1">
          Visualizador Interactivo: QuickSort, QuickSelect y SortMerge
        </h1>
      </div>

      <!-- Navegación por 4 pestañas -->
      <nav class="flex flex-wrap gap-1.5 bg-slate-100 p-1.5 rounded-xl border border-slate-200/80" aria-label="Modos de visualización">
        <button id="tab-btn-1" onclick="switchTab(1)"
          class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-medium transition-all text-slate-600 hover:text-slate-900">
          1. Traza PARTIR(1, 10)
        </button>
        <button id="tab-btn-2" onclick="switchTab(2)"
          class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-medium transition-all text-slate-600 hover:text-slate-900">
          2. Árbol QS(1, 9)
        </button>
        <button id="tab-btn-3" onclick="switchTab(3)"
          class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-medium transition-all text-slate-600 hover:text-slate-900">
          3. QuickSelect (K = 7)
        </button>
        <button id="tab-btn-4" onclick="switchTab(4)"
          class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-slate-900 shadow-sm border border-slate-200/80">
          4. SortMerge SM(1, 8)
        </button>
        <button id="tab-btn-5" onclick="switchTab(5)"
          class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-medium transition-all text-slate-600 hover:text-slate-900">
          5. Ejercicios (10)
        </button>
      </nav>
    </div>
  </header>

  <!-- Contenido principal -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

    <!-- Columna Izquierda / Principal: Área Visual Interactiva (8 cols en desktop) -->
    <section class="lg:col-span-8 flex flex-col gap-5">

      <!-- Barra de controles de reproducción y progreso -->
      <div id="playback-controls" class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div class="flex flex-wrap items-center gap-2 no-select">
          <button id="btn-prev" onclick="prevStep()"
            class="px-3.5 py-2.5 rounded-xl text-sm font-semibold border border-slate-300 bg-white text-slate-700 hover:bg-slate-50 active:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed transition flex items-center gap-1.5">
            <span>←</span> Anterior
          </button>
          <button id="btn-next" onclick="nextStep()"
            class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700 active:bg-indigo-800 disabled:opacity-40 disabled:cursor-not-allowed shadow-sm transition flex items-center gap-1.5">
            Siguiente <span>→</span>
          </button>
          <button id="btn-play" onclick="toggleAutoPlay()"
            class="px-3.5 py-2.5 rounded-xl text-sm font-semibold border border-emerald-200 bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition flex items-center gap-1.5">
            <span id="play-icon">▶</span> <span id="play-text">Auto-Play</span>
          </button>
          <button id="btn-reset" onclick="resetStep()"
            class="px-3.5 py-2.5 rounded-xl text-sm font-medium border border-slate-200 bg-slate-50 text-slate-600 hover:bg-slate-100 hover:text-slate-900 transition">
            Reiniciar
          </button>
        </div>

        <!-- Indicador de paso y barra de progreso -->
        <div class="flex flex-col sm:items-end gap-1.5 flex-1">
          <div class="flex items-center justify-between sm:justify-end gap-3 w-full">
            <span class="text-[11px] text-slate-400 hidden sm:inline">Usa ← y → del teclado</span>
            <span id="step-badge" class="font-mono text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 border border-slate-200">
              Paso 1 / 9
            </span>
          </div>
          <div class="w-full sm:max-w-xs h-2 bg-slate-100 rounded-full overflow-hidden border border-slate-200/60">
            <div id="progress-bar" class="h-full bg-indigo-600 transition-all duration-300" style="width: 11%;"></div>
          </div>
        </div>
      </div>

      <!-- Tarjeta de Explicación del Paso Actual -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
          <h2 id="step-title" class="text-base sm:text-lg font-bold text-slate-900">
            Cargando...
          </h2>
          <span id="step-tag" class="font-mono text-xs font-semibold px-2.5 py-1 rounded-md bg-amber-50 text-amber-800 border border-amber-200">
            ...
          </span>
        </div>
        <p id="step-desc" class="text-sm text-slate-600 leading-relaxed">
          Cargando descripción del paso...
        </p>
      </div>

      <!-- Contenedor Dinámico según la Pestaña Activa -->
      <div id="visual-stage" class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
        <!-- Renderizado dinámico por pestaña -->
      </div>

      <!-- Leyenda visual compacta -->
      <div id="legend-bar" class="bg-white rounded-2xl border border-slate-200 px-4 py-3 shadow-sm flex flex-wrap items-center gap-x-5 gap-y-2 text-xs text-slate-600">
        <!-- Leyenda dinámica -->
      </div>
    </section>

    <!-- Columna Derecha: Pseudocódigo Pascal y Variables en Vivo (4 cols en desktop) -->
    <aside class="lg:col-span-4 flex flex-col gap-5">

      <!-- Monitor de Variables en Memoria -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">
          Estado de Variables
        </h3>
        <div id="vars-grid" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-2 gap-2.5 font-mono">
          <!-- Variables dinámicas -->
        </div>
      </div>

      <!-- Pseudocódigo Pascal de la Pizarra -->
      <div class="bg-slate-900 text-slate-100 rounded-2xl border border-slate-800 p-4 sm:p-5 shadow-sm overflow-x-auto">
        <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-3">
          <span id="code-header" class="font-mono text-xs font-semibold text-indigo-300">
            PARTIR(m; VAR p)
          </span>
          <span class="text-[11px] font-mono text-slate-400">Pascal · Pizarra</span>
        </div>
        <pre id="pseudocode-box" class="font-mono text-xs sm:text-[13px] leading-6 space-y-0.5"></pre>
      </div>

    </aside>
  </main>

  <script>
    // =========================================================================
    // 6. BANCO DE EJERCICIOS DE PRÁCTICA (5 QUICKSORT + 5 SORTMERGE)
    // =========================================================================

    const EXERCISES_DATA = [
      // --- 5 EJERCICIOS DE QUICKSORT ---
      {
        id: 'qs-1',
        algo: 'QS',
        num: 1,
        level: 'Básico · 6 elementos',
        title: 'Partición estándar y árbol completo',
        arrDisplay: 'A = (40, 20, 60, 10, 50, 30)   |   DATOS: 1..6, A[7] = +∞',
        cells: [40, 20, 60, 10, 50, 30, '∞'],
        questions: [
          '1. En la llamada raíz QS(1, 6), ¿cuánto vale J y qué posición definitiva p retorna PARTIR(1, J)?',
          '2. ¿Cómo queda el arreglo A[1..6] inmediatamente después de la primera partición?',
          '3. Escribe las dos llamadas recursivas hijas (izquierda y derecha) que se generan tras fijar el pivote.'
        ],
        solutionSummary: 'J = 7  |  p = 4  |  A = (10, 20, 30, [40], 50, 60)  |  Hijas: QS(1, 3) y QS(5, 6)',
        solutionSteps: [
          'Inicialización: V := A[1] = 40, i := 1, p := J = 7.',
          'Iteración 1: i avanza hasta 3 (A[3] = 60 ≥ 40) y p retrocede hasta 6 (A[6] = 30 ≤ 40). Como 3 < 6, se intercambian → (40, 20, 30, 10, 50, 60).',
          'Iteración 2: i avanza hasta 5 (A[5] = 50 ≥ 40) y p retrocede hasta 4 (A[4] = 10 ≤ 40). Como i ≥ p (5 ≥ 4), termina el ciclo WHILE.',
          'Ubicación del pivote: Se intercambia A[1] (40) con A[4] (10) → (10, 20, 30, [40], 50, 60). Retorna p = 4.',
          'Ramas generadas: QS(1, 3) para (10, 20, 30) y QS(5, 6) para (50, 60). En ambas ramas los pivotes ya están en su sitio (p = 1, p = 2 y p = 5).'
        ]
      },
      {
        id: 'qs-2',
        algo: 'QS',
        num: 2,
        level: 'Intermedio · 6 elementos',
        title: 'Arreglo ordenado descendente (recorrido extremo de i)',
        arrDisplay: 'A = (90, 80, 70, 60, 50, 40)   |   DATOS: 1..6, A[7] = +∞',
        cells: [90, 80, 70, 60, 50, 40, '∞'],
        questions: [
          '1. En QS(1, 6), ¿hasta qué índice avanza el puntero i antes de detenerse y qué posición p retorna PARTIR(1, 7)?',
          '2. ¿Qué llamada hija resulta vacía (caso base) y cuál continúa?',
          '3. En la siguiente llamada activa QS(1, 5), ¿qué valor de p retorna PARTIR(1, 6)?'
        ],
        solutionSummary: 'i llega hasta 7 (+∞)  |  p = 6  |  QS(7, 6) base y QS(1, 5) continúa  |  Siguiente p = 1',
        solutionSteps: [
          'En QS(1, 6), V = 90. Como todos los elementos son menores que 90, i avanza hasta el centinela i = 7 (+∞ ≥ 90) y p se detiene en p = 6 (40 ≤ 90).',
          'Se intercambia A[1] (90) con A[6] (40) → (40, 80, 70, 60, 50, [90]). Retorna p = 6.',
          'Se generan QS(1, 5) a la izquierda y QS(7, 6) a la derecha (caso base vacío porque 7 > 6).',
          'En QS(1, 5) con V = 40 y tope A[6] = 90: i para en 2 (80 ≥ 40) y p retrocede hasta 1 (40 ≤ 40). El 40 se intercambia consigo mismo y queda fijo en p = 1.'
        ]
      },
      {
        id: 'qs-3',
        algo: 'QS',
        num: 3,
        level: 'Intermedio · 7 elementos',
        title: 'Elementos repetidos iguales al pivote',
        arrDisplay: 'A = (30, 10, 30, 50, 20, 30, 40)   |   DATOS: 1..7, A[8] = +∞',
        cells: [30, 10, 30, 50, 20, 30, 40, '∞'],
        questions: [
          '1. Recuerda que REPEAT...UNTIL avanza/retrocede al menos una vez. ¿En qué índices ocurren los cruces internos de PARTIR(1, 8)?',
          '2. ¿En qué posición definitiva p queda el pivote V = 30 y cómo queda A[1..7]?',
          '3. ¿Qué subarreglos procesarán QS(1, p-1) y QS(p+1, 7)?'
        ],
        solutionSummary: 'Cruces: (3 ↔ 6) y (4 ↔ 5)  |  p = 4  |  A = (20, 10, 30, [30], 50, 30, 40)',
        solutionSteps: [
          'V = 30, i = 1, p = 8.',
          'Iteración 1: i avanza a 3 (A[3] = 30 ≥ 30) y p retrocede a 6 (A[6] = 30 ≤ 30). Como 3 < 6, se intercambian A[3] y A[6].',
          'Iteración 2: i avanza a 4 (A[4] = 50 ≥ 30) y p retrocede a 5 (A[5] = 20 ≤ 30). Como 4 < 5, se intercambian → (30, 10, 30, 20, 50, 30, 40).',
          'Iteración 3: i llega a 5 (50 ≥ 30) y p llega a 4 (20 ≤ 30). Como 5 ≥ 4, sale del WHILE e intercambia A[1] (30) con A[4] (20).',
          'Resultado: (20, 10, 30, [30], 50, 30, 40) con p = 4. Hijas: QS(1, 3) sobre (20, 10, 30) y QS(5, 7) sobre (50, 30, 40).'
        ]
      },
      {
        id: 'qs-4',
        algo: 'QS',
        num: 4,
        level: 'Análisis · 6 elementos',
        title: 'Arreglo ya ordenado ascendente (caso O(n²))',
        arrDisplay: 'A = (15, 25, 35, 45, 55, 65)   |   DATOS: 1..6, A[7] = +∞',
        cells: [15, 25, 35, 45, 55, 65, '∞'],
        questions: [
          '1. En QS(1, 6), ¿en qué posición p queda el pivote 15 tras PARTIR(1, 7)?',
          '2. ¿Cuántas veces en total se invocará el procedimiento PARTIR hasta terminar todo el árbol?',
          '3. ¿Por qué este caso degrada la complejidad de QuickSort a O(n²)?'
        ],
        solutionSummary: 'p = 1  |  5 llamadas a PARTIR  |  Particiones totalmente desbalanceadas (0 y n-1)',
        solutionSteps: [
          'En QS(1, 6), V = 15: i se detiene en 2 (25 ≥ 15) y p retrocede desde 7 hasta 1 (15 ≤ 15). Se intercambia A[1] consigo mismo y retorna p = 1.',
          'Esto genera una rama izquierda vacía QS(1, 0) y una rama derecha de tamaño n-1: QS(2, 6).',
          'El mismo patrón se repite en QS(2, 6) → p = 2, QS(3, 6) → p = 3, QS(4, 6) → p = 4 y QS(5, 6) → p = 5 (5 ejecuciones de PARTIR).',
          'Al reducir el tamaño en solo 1 elemento por nivel, se realizan 5 + 4 + 3 + 2 + 1 = 15 comparaciones (n(n-1)/2 = O(n²)).'
        ]
      },
      {
        id: 'qs-5',
        algo: 'QS',
        num: 5,
        level: 'Tipo Examen · 8 elementos',
        title: 'Corrida completa de 8 elementos (igual al formato de pizarra)',
        arrDisplay: 'A = (45, 20, 60, 15, 80, 35, 50, 25)   |   DATOS: 1..8, A[9] = +∞',
        cells: [45, 20, 60, 15, 80, 35, 50, 25, '∞'],
        questions: [
          '1. Traza PARTIR(1, 9) con V = 45: indica los intercambios internos, el valor final p y el estado de A[1..8].',
          '2. Resuelve la rama izquierda QS(1, p-1) indicando su pivote, valor de J y posición p retornada.',
          '3. Resuelve la rama derecha QS(p+1, 8) indicando su pivote, valor de J y posición p retornada.'
        ],
        solutionSummary: 'Raíz p = 5: (35, 20, 25, 15, [45], 80, 50, 60)  |  QS(1, 4) → p = 4  |  QS(6, 8) → p = 8',
        solutionSteps: [
          'Raíz QS(1, 8) → J = 9, PARTIR(1, 9), V = 45: intercambia A[3](60) ↔ A[8](25) y A[5](80) ↔ A[6](35). Luego i = 6 ≥ p = 5; intercambia A[1](45) ↔ A[5](35).',
          'Arreglo tras raíz: (35, 20, 25, 15, [45], 80, 50, 60) con p = 5.',
          'Rama izquierda QS(1, 4) sobre (35, 20, 25, 15): J = 5, PARTIR(1, 5), V = 35 → i llega a 5 (45 ≥ 35) y p para en 4 (15 ≤ 35). Intercambia 35 ↔ 15 → (15, 20, 25, [35]), retorna p = 4.',
          'Rama derecha QS(6, 8) sobre (80, 50, 60): J = 9, PARTIR(6, 9), V = 80 → i llega a 9 (+∞) y p para en 8 (60 ≤ 80). Intercambia 80 ↔ 60 → (60, 50, [80]), retorna p = 8.'
        ]
      },

      // --- 5 EJERCICIOS DE SORTMERGE CON CURSORES ---
      {
        id: 'sm-1',
        algo: 'SM',
        num: 1,
        level: 'Básico · 4 elementos',
        title: 'Primeras fusiones con APUNTADOR[0..4]',
        arrDisplay: 'A = (40, 15, 30, 20)   |   DATOS: 1..4, APUNTADOR[0..4] = (0, 0, 0, 0, 0)',
        cells: [40, 15, 30, 20],
        questions: [
          '1. Calcula M y qué cabeza P retornan las llamadas hijas SM(1, 2) y SM(3, 4).',
          '2. Traza la mezcla final MERGE(Q, R, P) en SM(1, 4) indicando los valores de I, J, K.',
          '3. Escribe el vector final APUNTADOR[0..4] y el recorrido ordenado desde P.'
        ],
        solutionSummary: 'SM(1,2)→P=2, SM(3,4)→P=4  |  APUNTADOR[0..4] = [2, 0, 4, 1, 3]  |  Cabeza P = 2',
        solutionSteps: [
          'SM(1, 4): M = (1 + 4) DIV 2 = 2 → llama a SM(1, 2, Q) y SM(3, 4, R).',
          'SM(1, 2): M = 1. MERGE(1, 2, P) compara A[1]=40 con A[2]=15 → APUNTADOR[2] := 1, retorna P = 2 (lista: 2 → 1 → 0).',
          'SM(3, 4): M = 3. MERGE(3, 4, P) compara A[3]=30 con A[4]=20 → APUNTADOR[4] := 3, retorna P = 4 (lista: 4 → 3 → 0).',
          'SM(1, 4) ejecuta MERGE(2, 4, P): enlaza 2(15) → 4(20) → 3(30) → 1(40) → 0.',
          'Vector final APUNTADOR[0..4] = [2, 0, 4, 1, 3], con cabeza P = APUNTADOR[0] = 2.'
        ]
      },
      {
        id: 'sm-2',
        algo: 'SM',
        num: 2,
        level: 'Intermedio · 5 elementos',
        title: 'Partición impar con DIV 2 (5 elementos)',
        arrDisplay: 'A = (25, 10, 35, 5, 20)   |   DATOS: 1..5, APUNTADOR[0..5] = (0, 0, 0, 0, 0, 0)',
        cells: [25, 10, 35, 5, 20],
        questions: [
          '1. En SM(1, 5), ¿cuánto vale M = (1 + 5) DIV 2 y qué llamadas recursivas genera?',
          '2. ¿Qué listas enlazadas (en índices) retornan SM(1, 3) y SM(4, 5)?',
          '3. Escribe el vector final APUNTADOR[0..5] tras ejecutar MERGE en la raíz.'
        ],
        solutionSummary: 'M = 3: SM(1,3)→P=2 y SM(4,5)→P=4  |  APUNTADOR[0..5] = [4, 3, 5, 0, 2, 1]  |  Cabeza P = 4',
        solutionSteps: [
          'SM(1, 5): M = (1 + 5) DIV 2 = 3 → llama a SM(1, 3, Q) y SM(4, 5, R).',
          'Rama SM(1, 3): M = 2. SM(1, 2) enlaza 2(10) → 1(25) (P = 2). Luego MERGE(2, 3, P) añade 3(35) al final: 2 → 1 → 3 → 0 (P = 2).',
          'Rama SM(4, 5): M = 4. MERGE(4, 5, P) enlaza 4(5) → 5(20) → 0 (P = 4).',
          'Raíz MERGE(2, 4, P): intercala ambas listas formando 4(5) → 2(10) → 5(20) → 1(25) → 3(35) → 0.',
          'Vector final APUNTADOR[0..5] = [4, 3, 5, 0, 2, 1] con cabeza P = 4.'
        ]
      },
      {
        id: 'sm-3',
        algo: 'SM',
        num: 3,
        level: 'Intermedio · 6 elementos',
        title: 'Mezcla balanceada de dos sublistas de 3 elementos',
        arrDisplay: 'A = (60, 20, 40, 10, 50, 30)   |   DATOS: 1..6, APUNTADOR[0..6] = (0, 0, 0, 0, 0, 0, 0)',
        cells: [60, 20, 40, 10, 50, 30],
        questions: [
          '1. ¿Qué cadenas de índices ordenados retornan SM(1, 3) y SM(4, 6)?',
          '2. Traza MERGE(Q, R, P) en SM(1, 6) y escribe el vector APUNTADOR[0..6] resultante.',
          '3. Verifica siguiendo los punteros desde P que se obtienen (10, 20, 30, 40, 50, 60).'
        ],
        solutionSummary: 'SM(1,3): 2→3→1 | SM(4,6): 4→6→5 | APUNTADOR[0..6] = [4, 0, 6, 5, 2, 1, 3] | P = 4',
        solutionSteps: [
          'SM(1, 6): M = (1 + 6) DIV 2 = 3 → llama a SM(1, 3, Q) y SM(4, 6, R).',
          'SM(1, 3): SM(1, 2) da 2(20) → 1(60); al mezclar con 3(40) queda 2(20) → 3(40) → 1(60) → 0 (Q = 2).',
          'SM(4, 6): SM(4, 5) da 4(10) → 5(50); al mezclar con 6(30) queda 4(10) → 6(30) → 5(50) → 0 (R = 4).',
          'Raíz MERGE(2, 4, P): enlaza 4(10) → 2(20) → 6(30) → 3(40) → 5(50) → 1(60) → 0.',
          'Vector final APUNTADOR[0..6] = [4, 0, 6, 5, 2, 1, 3], cabeza P = 4.'
        ]
      },
      {
        id: 'sm-4',
        algo: 'SM',
        num: 4,
        level: 'Intermedio · 6 elementos',
        title: 'Arreglo descendente invertido con cursores',
        arrDisplay: 'A = (65, 55, 45, 35, 25, 15)   |   DATOS: 1..6, APUNTADOR[0..6] = (0, 0, 0, 0, 0, 0, 0)',
        cells: [65, 55, 45, 35, 25, 15],
        questions: [
          '1. ¿Qué cabeza P retornan SM(1, 3) y SM(4, 6)?',
          '2. ¿Por qué en MERGE(3, 6, P) se vacía por completo una lista antes de enlazar la otra?',
          '3. Escribe el vector final APUNTADOR[0..6].'
        ],
        solutionSummary: 'SM(1,3)→P=3, SM(4,6)→P=6  |  APUNTADOR[0..6] = [6, 0, 1, 2, 3, 4, 5]  |  Cabeza P = 6',
        solutionSteps: [
          'SM(1, 3) invierte los enlaces de la primera mitad: 3(45) → 2(55) → 1(65) → 0 (Q = 3).',
          'SM(4, 6) invierte los enlaces de la segunda mitad: 6(15) → 5(25) → 4(35) → 0 (R = 6).',
          'En MERGE(3, 6, P), todos los elementos de R (15, 25, 35) son menores que el primero de Q (45), así que J llega a 0 primero y luego se engancha Q = 3 al final de 4 (APUNTADOR[4] := 3).',
          'Vector final APUNTADOR[0..6] = [6, 0, 1, 2, 3, 4, 5], con cabeza P = 6.'
        ]
      },
      {
        id: 'sm-5',
        algo: 'SM',
        num: 5,
        level: 'Tipo Examen · 8 elementos',
        title: 'Árbol completo de 8 elementos y tabla I | J | K final',
        arrDisplay: 'A = (80, 20, 45, 10, 70, 30, 60, 40)   |   DATOS: 1..8, APUNTADOR[0..8] = (0..0)',
        cells: [80, 20, 45, 10, 70, 30, 60, 40],
        questions: [
          '1. Resuelve la mitad izquierda SM(1, 4): indica los retornos de SM(1, 2), SM(3, 4) y la lista resultante Q.',
          '2. Resuelve la mitad derecha SM(5, 8): indica los retornos de SM(5, 6), SM(7, 8) y la lista resultante R.',
          '3. Ejecuta la fusión raíz MERGE(Q, R, P) en SM(1, 8) y escribe el vector APUNTADOR[0..8] completo.'
        ],
        solutionSummary: 'SM(1,4): 4→2→3→1 (Q=4) | SM(5,8): 6→8→7→5 (R=6) | APUNTADOR[0..8] = [4, 0, 6, 7, 2, 1, 8, 5, 3]',
        solutionSteps: [
          'Mitad izquierda SM(1, 4) (M = 2): SM(1, 2) → 2(20)→1(80) [P=2]; SM(3, 4) → 4(10)→3(45) [P=4]. MERGE(2, 4, Q) produce 4(10) → 2(20) → 3(45) → 1(80) → 0 (Q = 4).',
          'Mitad derecha SM(5, 8) (M = 6): SM(5, 6) → 6(30)→5(70) [P=6]; SM(7, 8) → 8(40)→7(60) [P=8]. MERGE(6, 8, R) produce 6(30) → 8(40) → 7(60) → 5(70) → 0 (R = 6).',
          'Fusión raíz SM(1, 8) → MERGE(4, 6, P): enlaza 4(10) → 2(20) → 6(30) → 8(40) → 3(45) → 7(60) → 5(70) → 1(80) → 0.',
          'Vector final APUNTADOR[0..8] = [4, 0, 6, 7, 2, 1, 8, 5, 3], con cabeza P = 4.'
        ]
      }
    ];

    // Estado persistente para los ejercicios de práctica
    let exerciseFilter = 'ALL'; // 'ALL' | 'QS' | 'SM'
    let openSolutions = {};
    let solvedExercises = {};
    let exerciseNotes = {};

    try {
      solvedExercises = JSON.parse(localStorage.getItem('pizarra_solved_v1') || '{}');
      exerciseNotes = JSON.parse(localStorage.getItem('pizarra_notes_v1') || '{}');
    } catch (e) {
      solvedExercises = {};
      exerciseNotes = {};
    }

    function setExerciseFilter(filter) {
      exerciseFilter = filter;
      renderTab5();
    }

    function toggleExerciseSolution(exId) {
      openSolutions[exId] = !openSolutions[exId];
      renderTab5();
    }

    function toggleExerciseDone(exId) {
      solvedExercises[exId] = !solvedExercises[exId];
      try {
        localStorage.setItem('pizarra_solved_v1', JSON.stringify(solvedExercises));
      } catch (e) {}
      renderTab5();
    }

    function saveExerciseNote(exId, value) {
      exerciseNotes[exId] = value;
      try {
        localStorage.setItem('pizarra_notes_v1', JSON.stringify(exerciseNotes));
      } catch (e) {}
    }

    // =========================================================================
    // 7. ESTADO GLOBAL Y CONTROLADORES DE NAVEGACIÓN
    // =========================================================================

    const PSEUDO_PARTIR = [
      { id: 1,  text: 'PARTIR(m; VAR p)  { DATOS: m .. p-1 }' },
      { id: 2,  text: 'BEGIN' },
      { id: 3,  text: '  V := A(m);  i := m;' },
      { id: 4,  text: '  WHILE i <= p DO' },
      { id: 5,  text: '  BEGIN' },
      { id: 6,  text: '    REPEAT i := i + 1 UNTIL A(i) >= V;' },
      { id: 7,  text: '    REPEAT p := p - 1 UNTIL A(p) <= V;' },
      { id: 8,  text: '    IF i < p THEN INTERCAMBIA(A(i), A(p));' },
      { id: 9,  text: '  END;' },
      { id: 10, text: '  INTERCAMBIA(A(m), A(p));' },
      { id: 11, text: 'END;' },
    ];

    const PSEUDO_QS = [
      { id: 1,  text: 'PROCEDURE QS(m, n);' },
      { id: 2,  text: 'BEGIN' },
      { id: 3,  text: '  IF m < n THEN   { Caso recursivo }' },
      { id: 4,  text: '  BEGIN' },
      { id: 5,  text: '    J := n + 1;' },
      { id: 6,  text: '    PARTIR(m, J); { Fija pivote en J }' },
      { id: 7,  text: '    QS(m, J - 1); { Rama izquierda }' },
      { id: 8,  text: '    QS(J + 1, n); { Rama derecha }' },
      { id: 9,  text: '  END;' },
      { id: 10, text: 'END;' },
    ];

    const PSEUDO_QSELECT = [
      { id: 1, text: '{ Buscar K-ésimo menor en DATOS: m..n }' },
      { id: 2, text: 'REPEAT' },
      { id: 3, text: '  J := n + 1;' },
      { id: 4, text: '  PARTIR(m, J);' },
      { id: 5, text: '  IF K = J THEN Encontrado := A(J)' },
      { id: 6, text: '  ELSE IF K < J THEN n := J - 1' },
      { id: 7, text: '  ELSE { K > J }     m := J + 1;' },
      { id: 8, text: 'UNTIL (K = J) OR (m = n);' },
    ];

    const PSEUDO_SM = [
      { id: 1,  text: 'PROCEDURE SM(MIN, MAX; VAR P);' },
      { id: 2,  text: 'BEGIN' },
      { id: 3,  text: '  IF MIN = MAX THEN P := MIN' },
      { id: 4,  text: '  ELSE BEGIN' },
      { id: 5,  text: '    M := (MIN + MAX) DIV 2;' },
      { id: 6,  text: '    SM(MIN, M, Q); SM(M+1, MAX, R);' },
      { id: 7,  text: '    MERGE(Q, R, P);' },
      { id: 8,  text: '  END;' },
      { id: 9,  text: 'END;' },
      { id: 10, text: 'PROCEDURE MERGE(Q, R; VAR P);' },
      { id: 11, text: 'BEGIN' },
      { id: 12, text: '  I := Q; J := R; K := 0;' },
      { id: 13, text: '  WHILE (I <> 0) AND (J <> 0) DO' },
      { id: 14, text: '    IF A(I) <= A(J) THEN BEGIN' },
      { id: 15, text: '      APUNTADOR(K):=I; K:=I; I:=APUNTADOR(I); END' },
      { id: 16, text: '    ELSE BEGIN' },
      { id: 17, text: '      APUNTADOR(K):=J; K:=J; J:=APUNTADOR(J); END;' },
      { id: 18, text: '  IF I = 0 THEN APUNTADOR(K):=J ELSE APUNTADOR(K):=I;' },
      { id: 19, text: '  P := APUNTADOR(0);' },
      { id: 20, text: 'END;' },
    ];

    // =========================================================================
    // 2. DATOS DE LA PESTAÑA 1: TRAZA PARTIR(1, 10)
    // =========================================================================

    const STEPS_TAB_1 = [
      {
        title: '1. Inicialización de PARTIR(1, 10)',
        tag: 'V := A[1] = 65 | i := 1 | p := 10',
        desc: 'Se toma el primer elemento como pivote V = 65. El puntero i comienza en m = 1 y el puntero p entra por referencia valiendo n + 1 = 10 (donde está el centinela +∞).',
        arr: [65, 70, 75, 80, 85, 60, 55, 50, 45, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: null,
        i: 1,
        p: 10,
        lines: [1, 3],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '1' },
          { k: 'Puntero p', v: '10 (+∞)' }, { k: 'Condición', v: 'i ≤ p (1 ≤ 10)' }
        ]
      },
      {
        title: '2. Iteración 1 — Búsqueda de punteros i y p',
        tag: 'i = 2 (70 ≥ 65) | p = 9 (45 ≤ 65)',
        desc: 'El ciclo REPEAT incrementa i a 2 y se detiene porque A[2] = 70 ≥ 65. Luego decrementa p a 9 y se detiene porque A[9] = 45 ≤ 65.',
        arr: [65, 70, 75, 80, 85, 60, 55, 50, 45, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [2, 9],
        i: 2,
        p: 9,
        lines: [4, 6, 7],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'A[i=2]', v: '70 (≥ 65)' },
          { k: 'A[p=9]', v: '45 (≤ 65)' }, { k: '¿i < p?', v: '2 < 9 (Sí)' }
        ]
      },
      {
        title: '3. Iteración 1 — Intercambio A[2] ↔ A[9]',
        tag: 'INTERCAMBIA(70, 45)',
        desc: 'Como i < p (2 < 9), se intercambian A[2] (70) y A[9] (45) para dejar los menores o iguales al pivote a la izquierda y los mayores a la derecha.',
        arr: [65, 45, 75, 80, 85, 60, 55, 50, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [2, 9],
        i: 2,
        p: 9,
        lines: [8],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '2' },
          { k: 'Puntero p', v: '9' }, { k: 'Acción', v: 'A[2] ↔ A[9]' }
        ]
      },
      {
        title: '4. Iteración 2 — Búsqueda de punteros i y p',
        tag: 'i = 3 (75 ≥ 65) | p = 8 (50 ≤ 65)',
        desc: 'i avanza a 3 (A[3] = 75 ≥ 65) y p retrocede a 8 (A[8] = 50 ≤ 65). Nuevamente ambos elementos están en el lado equivocado.',
        arr: [65, 45, 75, 80, 85, 60, 55, 50, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [3, 8],
        i: 3,
        p: 8,
        lines: [4, 6, 7],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'A[i=3]', v: '75 (≥ 65)' },
          { k: 'A[p=8]', v: '50 (≤ 65)' }, { k: '¿i < p?', v: '3 < 8 (Sí)' }
        ]
      },
      {
        title: '5. Iteración 2 — Intercambio A[3] ↔ A[8]',
        tag: 'INTERCAMBIA(75, 50)',
        desc: 'Como 3 < 8, se intercambian A[3] (75) y A[8] (50).',
        arr: [65, 45, 50, 80, 85, 60, 55, 75, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [3, 8],
        i: 3,
        p: 8,
        lines: [8],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '3' },
          { k: 'Puntero p', v: '8' }, { k: 'Acción', v: 'A[3] ↔ A[8]' }
        ]
      },
      {
        title: '6. Iteración 3 — Búsqueda e Intercambio A[4] ↔ A[7]',
        tag: 'i = 4 (80) ↔ p = 7 (55)',
        desc: 'i avanza hasta 4 (A[4] = 80 ≥ 65) y p retrocede hasta 7 (A[7] = 55 ≤ 65). Como 4 < 7, se intercambian 80 y 55.',
        arr: [65, 45, 50, 55, 85, 60, 80, 75, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [4, 7],
        i: 4,
        p: 7,
        lines: [6, 7, 8],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '4' },
          { k: 'Puntero p', v: '7' }, { k: 'Acción', v: 'A[4] ↔ A[7]' }
        ]
      },
      {
        title: '7. Iteración 4 — Búsqueda e Intercambio A[5] ↔ A[6]',
        tag: 'i = 5 (85) ↔ p = 6 (60)',
        desc: 'i avanza hasta 5 (A[5] = 85 ≥ 65) y p retrocede hasta 6 (A[6] = 60 ≤ 65). Como 5 < 6, se intercambian 85 y 60.',
        arr: [65, 45, 50, 55, 60, 85, 80, 75, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: [5, 6],
        i: 5,
        p: 6,
        lines: [6, 7, 8],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '5' },
          { k: 'Puntero p', v: '6' }, { k: 'Acción', v: 'A[5] ↔ A[6]' }
        ]
      },
      {
        title: '8. Iteración 5 — Cruce de Punteros (Fin del WHILE)',
        tag: 'i = 6 ≥ p = 5 (No se intercambian)',
        desc: 'i avanza a 6 (A[6] = 85 ≥ 65) y p retrocede a 5 (A[5] = 60 ≤ 65). Como i < p es FALSO (6 < 5), no hay intercambio interno y termina el ciclo WHILE.',
        arr: [65, 45, 50, 55, 60, 85, 80, 75, 70, '∞'],
        pivotIdx: 1,
        fixedIdx: null,
        swapPair: null,
        i: 6,
        p: 5,
        lines: [4, 6, 7, 9],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Puntero i', v: '6' },
          { k: 'Puntero p', v: '5' }, { k: '¿i < p?', v: '6 < 5 (Falso)' }
        ]
      },
      {
        title: '9. Ubicación Final del Pivote: INTERCAMBIA(A[1], A[5])',
        tag: 'Retorno VAR p = 5 (65 fijo)',
        desc: 'Al salir del ciclo, se intercambia el pivote A[1] (65) con A[p=5] (60). El 65 queda en su posición definitiva p = 5, separando los menores (1..4) de los mayores (6..9).',
        arr: [60, 45, 50, 55, 65, 85, 80, 75, 70, '∞'],
        pivotIdx: null,
        fixedIdx: 5,
        swapPair: [1, 5],
        i: 6,
        p: 5,
        lines: [10, 11],
        vars: [
          { k: 'Pivote V', v: '65' }, { k: 'Posición p', v: '5 (Fijo)' },
          { k: 'Izquierda', v: '1..4 (≤ 65)' }, { k: 'Derecha', v: '6..9 (≥ 65)' }
        ]
      }
    ];

    // =========================================================================
    // 3. DATOS DE LA PESTAÑA 2: ÁRBOL DE LLAMADAS QS(1, 9)
    // =========================================================================

    const TREE_NODES = [
      {
        id: 'qs_1_9', label: 'QS(1, 9)', jCalc: 'J := 9+1 = 10', partirCall: 'PARTIR(1, J)',
        isBase: false, m: 1, n: 9, J: 10, V: 65, retP: 5,
        x: 400, y: 38,
        desc: 'Llamada raíz sobre todo el arreglo. Calcula J := 9+1 = 10 y ejecuta PARTIR(1, J), fijando el pivote 65 en p = 5 y generando QS(1, 4) y QS(6, 9).',
        arrState: [60, 45, 50, 55, 65, 85, 80, 75, 70, '∞'],
        fixed: [5], activeRange: [1, 9],
        subBefore: '(65, 70, 75, 80, 85, 60, 55, 50, 45)',
        subAfter: '(60, 45, 50, 55) [65] (85, 80, 75, 70)'
      },
      {
        id: 'qs_1_4', label: 'QS(1, 4)', jCalc: 'J := 4+1 = 5', partirCall: 'PARTIR(1, J)',
        parent: 'qs_1_9', isBase: false, m: 1, n: 4, J: 5, V: 60, retP: 4,
        x: 210, y: 126,
        desc: 'Rama izquierda con tope A[5] = 65. Calcula J := 4+1 = 5 y ejecuta PARTIR(1, J) con V = 60, fijando 60 en p = 4.',
        arrState: [55, 45, 50, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [4, 5], activeRange: [1, 4],
        subBefore: '(60, 45, 50, 55)',
        subAfter: '(55, 45, 50) [60]'
      },
      {
        id: 'qs_1_3', label: 'QS(1, 3)', jCalc: 'J := 3+1 = 4', partirCall: 'PARTIR(1, J)',
        parent: 'qs_1_4', isBase: false, m: 1, n: 3, J: 4, V: 55, retP: 3,
        x: 135, y: 214,
        desc: 'Subrama izquierda con tope A[4] = 60. Calcula J := 3+1 = 4 y ejecuta PARTIR(1, J) con V = 55, fijando 55 en p = 3.',
        arrState: [50, 45, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [3, 4, 5], activeRange: [1, 3],
        subBefore: '(55, 45, 50)',
        subAfter: '(50, 45) [55]'
      },
      {
        id: 'qs_1_2', label: 'QS(1, 2)', jCalc: 'J := 2+1 = 3', partirCall: 'PARTIR(1, J)',
        parent: 'qs_1_3', isBase: false, m: 1, n: 2, J: 3, V: 50, retP: 2,
        x: 85, y: 302,
        desc: 'Subrama izquierda con tope A[3] = 55. Calcula J := 2+1 = 3 y ejecuta PARTIR(1, J) con V = 50, fijando 50 en p = 2 (y 45 en 1).',
        arrState: [45, 50, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [1, 2, 3, 4, 5], activeRange: [1, 2],
        subBefore: '(50, 45)',
        subAfter: '[45] [50]'
      },
      {
        id: 'qs_1_1', label: 'QS(1, 1)', parent: 'qs_1_2', isBase: true, m: 1, n: 1, J: '—', V: '—', retP: '—',
        x: 45, y: 385,
        desc: 'Caso base: m = n = 1 (un solo elemento). La condición m < n es falsa y la recursión se detiene.',
        arrState: [45, 50, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [1, 2, 3, 4, 5], activeRange: [1, 1],
        subBefore: '(45)',
        subAfter: '[45]'
      },
      {
        id: 'qs_3_2', label: 'QS(3, 2)', parent: 'qs_1_2', isBase: true, m: 3, n: 2, J: '—', V: '—', retP: '—',
        x: 135, y: 385,
        desc: 'Caso base vacío: m > n (3 > 2). No hay elementos a la derecha del pivote p = 2.',
        arrState: [45, 50, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [1, 2, 3, 4, 5], activeRange: null,
        subBefore: '∅',
        subAfter: '∅'
      },
      {
        id: 'qs_4_3', label: 'QS(4, 3)', parent: 'qs_1_3', isBase: true, m: 4, n: 3, J: '—', V: '—', retP: '—',
        x: 220, y: 302,
        desc: 'Caso base vacío: m > n (4 > 3). No hay elementos entre p = 3 y el límite 3.',
        arrState: [45, 50, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [1, 2, 3, 4, 5], activeRange: null,
        subBefore: '∅',
        subAfter: '∅'
      },
      {
        id: 'qs_5_4', label: 'QS(5, 4)', parent: 'qs_1_4', isBase: true, m: 5, n: 4, J: '—', V: '—', retP: '—',
        x: 295, y: 214,
        desc: 'Caso base vacío: m > n (5 > 4). Toda la mitad izquierda 1..5 quedó completamente ordenada.',
        arrState: [45, 50, 55, 60, 65, 85, 80, 75, 70, '∞'],
        fixed: [1, 2, 3, 4, 5], activeRange: null,
        subBefore: '∅',
        subAfter: '∅'
      },
      {
        id: 'qs_6_9', label: 'QS(6, 9)', jCalc: 'J := 9+1 = 10', partirCall: 'PARTIR(6, J)',
        parent: 'qs_1_9', isBase: false, m: 6, n: 9, J: 10, V: 85, retP: 9,
        x: 580, y: 126,
        desc: 'Rama derecha de la raíz con tope +∞ en 10. Calcula J := 9+1 = 10 y ejecuta PARTIR(6, J) con V = 85, fijando 85 en p = 9.',
        arrState: [45, 50, 55, 60, 65, 70, 80, 75, 85, '∞'],
        fixed: [1, 2, 3, 4, 5, 9], activeRange: [6, 9],
        subBefore: '(85, 80, 75, 70)',
        subAfter: '(70, 80, 75) [85]'
      },
      {
        id: 'qs_6_8', label: 'QS(6, 8)', jCalc: 'J := 8+1 = 9', partirCall: 'PARTIR(6, J)',
        parent: 'qs_6_9', isBase: false, m: 6, n: 8, J: 9, V: 70, retP: 6,
        x: 490, y: 214,
        desc: 'Subrama derecha con tope A[9] = 85. Calcula J := 8+1 = 9 y ejecuta PARTIR(6, J) con V = 70, fijando 70 en p = 6.',
        arrState: [45, 50, 55, 60, 65, 70, 80, 75, 85, '∞'],
        fixed: [1, 2, 3, 4, 5, 6, 9], activeRange: [6, 8],
        subBefore: '(70, 80, 75)',
        subAfter: '[70] (80, 75)'
      },
      {
        id: 'qs_7_8', label: 'QS(7, 8)', jCalc: 'J := 8+1 = 9', partirCall: 'PARTIR(7, J)',
        parent: 'qs_6_8', isBase: false, m: 7, n: 8, J: 9, V: 80, retP: 8,
        x: 490, y: 302,
        desc: 'Última partición sobre (80, 75). Calcula J := 8+1 = 9 y ejecuta PARTIR(7, J), fijando 80 en p = 8 y dejando 75 ordenado en 7.',
        arrState: [45, 50, 55, 60, 65, 70, 75, 80, 85, '∞'],
        fixed: [1, 2, 3, 4, 5, 6, 7, 8, 9], activeRange: [7, 8],
        subBefore: '(80, 75)',
        subAfter: '[75] [80]'
      },
      {
        id: 'qs_10_9', label: 'QS(10, 9)', parent: 'qs_6_9', isBase: true, m: 10, n: 9, J: '—', V: '—', retP: '—',
        x: 670, y: 214,
        desc: 'Caso base vacío: m > n (10 > 9). No hay elementos a la derecha del pivote 85 en p = 9.',
        arrState: [45, 50, 55, 60, 65, 70, 75, 80, 85, '∞'],
        fixed: [1, 2, 3, 4, 5, 6, 7, 8, 9], activeRange: null,
        subBefore: '∅',
        subAfter: '∅'
      }
    ];

    // =========================================================================
    // 4. DATOS DE LA PESTAÑA 3: QUICKSELECT (K = 7)
    // =========================================================================

    const STEPS_TAB_3 = [
      {
        title: '1. Inicio de QuickSelect: Buscar K = 7° menor en DATOS: 1..9',
        tag: 'm = 1, n = 9, K = 7',
        desc: 'Queremos encontrar el elemento que ocuparía la posición K = 7 si el arreglo estuviera ordenado, pero descartando mitades enteras sin ordenarlas.',
        arr: [65, 70, 75, 80, 85, 60, 55, 50, 45, '∞'],
        discarded: [],
        activeRange: [1, 9],
        pivotPos: null,
        foundPos: null,
        decision: 'Inicio: Rango activo DATOS: 1..9 | Se ejecutará PARTIR(1, 10)',
        lines: [1, 2, 3],
        vars: [
          { k: 'K buscado', v: '7° menor' }, { k: 'Rango (m..n)', v: '1..9' },
          { k: 'Tope J = n+1', v: '10' }, { k: 'Descartados', v: 'Ninguno' }
        ]
      },
      {
        title: '2. Paso 1: PARTIR(1, 10) → J = 5 (Descartamos 1..5)',
        tag: 'K > J (7 > 5) ⇒ Buscar en DATOS: 6..9',
        desc: 'PARTIR(1, 10) ubica el pivote 65 en J = 5. Como K = 7 es mayor que J = 5, el 7° menor está a la derecha. Descartamos por completo el rango 1..5 sin ordenarlo.',
        arr: [60, 45, 50, 55, 65, 85, 80, 75, 70, '∞'],
        discarded: [1, 2, 3, 4],
        activeRange: [6, 9],
        pivotPos: 5,
        foundPos: null,
        decision: 'IF K=J (7=5) NO | IF K<J (7<5) NO | IF K>J (7>5) SÍ ⇒ m := J + 1 = 6',
        lines: [4, 5, 6, 7],
        vars: [
          { k: 'K buscado', v: '7° menor' }, { k: 'Pivote J', v: '5 (A[5]=65)' },
          { k: 'Nuevo rango', v: '6..9' }, { k: 'Descartado', v: '1..5 (sin ordenar)' }
        ]
      },
      {
        title: '3. Paso 2: PARTIR(6, 10) → J = 9 (Descartamos posición 9)',
        tag: 'K < J (7 < 9) ⇒ Buscar en DATOS: 6..8',
        desc: 'Sobre DATOS: 6..9, PARTIR(6, 10) fija el pivote 85 en J = 9. Como K = 7 es menor que J = 9, descartamos la posición 9 y reducimos el rango a DATOS: 6..8.',
        arr: [60, 45, 50, 55, 65, 70, 80, 75, 85, '∞'],
        discarded: [1, 2, 3, 4, 5],
        activeRange: [6, 8],
        pivotPos: 9,
        foundPos: null,
        decision: 'IF K=J (7=9) NO | IF K<J (7<9) SÍ ⇒ n := J - 1 = 8',
        lines: [4, 5, 6],
        vars: [
          { k: 'K buscado', v: '7° menor' }, { k: 'Pivote J', v: '9 (A[9]=85)' },
          { k: 'Nuevo rango', v: '6..8' }, { k: 'Descartado', v: '1..5 y 9' }
        ]
      },
      {
        title: '4. Paso 3: PARTIR(6, 9) → J = 6 (Descartamos posición 6)',
        tag: 'K > J (7 > 6) ⇒ Buscar en DATOS: 7..8',
        desc: 'Sobre (70, 80, 75), PARTIR(6, 9) fija el pivote 70 en J = 6. Como K = 7 > J = 6, descartamos la posición 6 y pasamos a DATOS: 7..8.',
        arr: [60, 45, 50, 55, 65, 70, 80, 75, 85, '∞'],
        discarded: [1, 2, 3, 4, 5, 9],
        activeRange: [7, 8],
        pivotPos: 6,
        foundPos: null,
        decision: 'IF K=J (7=6) NO | IF K<J (7<6) NO | IF K>J (7>6) SÍ ⇒ m := J + 1 = 7',
        lines: [4, 5, 6, 7],
        vars: [
          { k: 'K buscado', v: '7° menor' }, { k: 'Pivote J', v: '6 (A[6]=70)' },
          { k: 'Nuevo rango', v: '7..8' }, { k: 'Descartado', v: '1..6 y 9' }
        ]
      },
      {
        title: '5. Paso 4: PARTIR(7, 9) → J = 8 ⇒ ¡Encontrado A[7] = 75!',
        tag: 'K < J (7 < 8) ⇒ m = n = 7 (A[7] = 75)',
        desc: 'Sobre (80, 75), PARTIR(7, 9) intercambia 80 y 75, fijando 80 en J = 8. Como K = 7 < J = 8, n baja a 7 (m = n = 7) y el 7° elemento menor es A[7] = 75.',
        arr: [60, 45, 50, 55, 65, 70, 75, 80, 85, '∞'],
        discarded: [1, 2, 3, 4, 5, 6, 9],
        activeRange: [7, 7],
        pivotPos: 8,
        foundPos: 7,
        decision: 'K < J (7 < 8) ⇒ n := 7 | m = n = K = 7 ⇒ Respuesta: A[7] = 75',
        lines: [5, 6, 8],
        vars: [
          { k: 'K buscado', v: '7° menor' }, { k: 'Estado', v: 'm = n = 7' },
          { k: 'Respuesta', v: 'A[7] = 75' }, { k: 'Sin ordenar', v: '1..4' }
        ]
      }
    ];

    // =========================================================================
    // 5. DATOS DE LA PESTAÑA 4: SORTMERGE CON CURSORES SM(1, 8)
    // =========================================================================

    const SM_ARRAY_A = [50, 10, 25, 30, 15, 70, 35, 55];

    const SM_TREE_NODES = [
      { id: 'sm_1_8', label: 'SM(1, 8)', mCalc: 'M=(1+8) DIV 2=4', mergeCall: 'MERGE(2, 5, 2)', m: 4, retP: 2, x: 410, y: 34, isBase: false, stepIdx: 11 },
      { id: 'sm_1_4', label: 'SM(1, 4)', mCalc: 'M=(1+4) DIV 2=2', mergeCall: 'MERGE(2, 3, 2)', parent: 'sm_1_8', m: 2, retP: 2, x: 210, y: 118, isBase: false, stepIdx: 3 },
      { id: 'sm_5_8', label: 'SM(5, 8)', mCalc: 'M=(5+8) DIV 2=6', mergeCall: 'MERGE(5, 7, 5)', parent: 'sm_1_8', m: 6, retP: 5, x: 610, y: 118, isBase: false, stepIdx: 10 },
      { id: 'sm_1_2', label: 'SM(1, 2)', mCalc: 'M=(1+2) DIV 2=1', mergeCall: 'MERGE(1, 2, 2)', parent: 'sm_1_4', m: 1, retP: 2, x: 110, y: 204, isBase: false, stepIdx: 1 },
      { id: 'sm_3_4', label: 'SM(3, 4)', mCalc: 'M=(3+4) DIV 2=3', mergeCall: 'MERGE(3, 4, 3)', parent: 'sm_1_4', m: 3, retP: 3, x: 310, y: 204, isBase: false, stepIdx: 2 },
      { id: 'sm_5_6', label: 'SM(5, 6)', mCalc: 'M=(5+6) DIV 2=5', mergeCall: 'MERGE(5, 6, 5)', parent: 'sm_5_8', m: 5, retP: 5, x: 510, y: 204, isBase: false, stepIdx: 8 },
      { id: 'sm_7_8', label: 'SM(7, 8)', mCalc: 'M=(7+8) DIV 2=7', mergeCall: 'MERGE(7, 8, 7)', parent: 'sm_5_8', m: 7, retP: 7, x: 710, y: 204, isBase: false, stepIdx: 9 },
      { id: 'sm_1_1', label: 'SM(1,1,1)', parent: 'sm_1_2', retP: 1, x: 60,  y: 286, isBase: true, stepIdx: 1 },
      { id: 'sm_2_2', label: 'SM(2,2,2)', parent: 'sm_1_2', retP: 2, x: 160, y: 286, isBase: true, stepIdx: 1 },
      { id: 'sm_3_3', label: 'SM(3,3,3)', parent: 'sm_3_4', retP: 3, x: 260, y: 286, isBase: true, stepIdx: 2 },
      { id: 'sm_4_4', label: 'SM(4,4,4)', parent: 'sm_3_4', retP: 4, x: 360, y: 286, isBase: true, stepIdx: 2 },
      { id: 'sm_5_5', label: 'SM(5,5,5)', parent: 'sm_5_6', retP: 5, x: 460, y: 286, isBase: true, stepIdx: 8 },
      { id: 'sm_6_6', label: 'SM(6,6,6)', parent: 'sm_5_6', retP: 6, x: 560, y: 286, isBase: true, stepIdx: 8 },
      { id: 'sm_7_7', label: 'SM(7,7,7)', parent: 'sm_7_8', retP: 7, x: 660, y: 286, isBase: true, stepIdx: 9 },
      { id: 'sm_8_8', label: 'SM(8,8,8)', parent: 'sm_7_8', retP: 8, x: 760, y: 286, isBase: true, stepIdx: 9 },
    ];

    const STEPS_TAB_4 = [
      {
        title: '1. Inicio SM(1, 8): Arreglo A[1..8] y Cursores APUNTADOR[0..8]',
        tag: 'M := (1 + 8) DIV 2 = 4',
        desc: 'En SortMerge con cursores el arreglo A[1..8] nunca mueve sus valores. Todo el ordenamiento ocurre enlazando índices en APUNTADOR[0..8] (inicializado en 0 = ∅). La posición 0 actúa como cabecera ficticia.',
        activeNode: 'sm_1_8',
        ptr: [0, 0, 0, 0, 0, 0, 0, 0, 0],
        modifiedIdx: [],
        i: null, j: null, k: null,
        chains: [
          { label: 'Estado inicial', head: null, nodes: [] }
        ],
        ijkTrace: [],
        lines: [1, 5, 6],
        vars: [
          { k: 'Llamada', v: 'SM(1, 8)' }, { k: 'Punto medio M', v: '4' },
          { k: 'Hijos', v: 'SM(1,4) y SM(5,8)' }, { k: 'NULL (∅)', v: '0' }
        ]
      },
      {
        title: '2. Rama SM(1, 2): MERGE(1, 2, P) → P = 2',
        tag: 'Hojas: SM(1,1)→1, SM(2,2)→2 | MERGE(1, 2) → 2',
        desc: 'Compara A[1]=50 con A[2]=10. Como 10 < 50, APUNTADOR[0] apunta a 2 y APUNTADOR[2] apunta a 1. Retorna P = 2 (lista enlazada: 10 → 50).',
        activeNode: 'sm_1_2',
        ptr: [2, 0, 1, 0, 0, 0, 0, 0, 0],
        modifiedIdx: [0, 2],
        i: 1, j: 0, k: 2,
        chains: [
          { label: 'Sublista SM(1,2) [P = 2]', head: 2, nodes: [{ idx: 2, val: 10 }, { idx: 1, val: 50 }] }
        ],
        ijkTrace: [
          { i: '1 (50)', j: '2 (10)', k: '0', note: 'A[1] <= A[2] (No) ⇒ APUNTADOR[0]:=2, K:=2, J:=0' },
          { i: '1 (50)', j: '∅ (0)',  k: '2', note: 'Sale WHILE ⇒ APUNTADOR[2]:=1, P:=2' }
        ],
        lines: [3, 7, 14, 17, 18, 19],
        vars: [
          { k: 'Q, R', v: 'Q = 1, R = 2' }, { k: 'Retorno P', v: '2 (A[2]=10)' },
          { k: 'APUNTADOR[2]', v: '1 (A[1]=50)' }, { k: 'Cadena', v: '2 → 1 → ∅' }
        ]
      },
      {
        title: '3. Rama SM(3, 4): MERGE(3, 4, P) → P = 3',
        tag: 'Hojas: SM(3,3)→3, SM(4,4)→4 | MERGE(3, 4) → 3',
        desc: 'Compara A[3]=25 con A[4]=30. Como 25 <= 30, APUNTADOR[0] apunta a 3 y APUNTADOR[3] apunta a 4. Retorna P = 3 (lista enlazada: 25 → 30).',
        activeNode: 'sm_3_4',
        ptr: [3, 0, 1, 4, 0, 0, 0, 0, 0],
        modifiedIdx: [0, 3],
        i: 0, j: 4, k: 3,
        chains: [
          { label: 'Sublista SM(1,2) [Q = 2]', head: 2, nodes: [{ idx: 2, val: 10 }, { idx: 1, val: 50 }] },
          { label: 'Sublista SM(3,4) [R = 3]', head: 3, nodes: [{ idx: 3, val: 25 }, { idx: 4, val: 30 }] }
        ],
        ijkTrace: [
          { i: '3 (25)', j: '4 (30)', k: '0', note: 'A[3] <= A[4] (Sí) ⇒ APUNTADOR[0]:=3, K:=3, I:=0' },
          { i: '∅ (0)',  j: '4 (30)', k: '3', note: 'Sale WHILE ⇒ APUNTADOR[3]:=4, P:=3' }
        ],
        lines: [3, 7, 14, 15, 18, 19],
        vars: [
          { k: 'Q, R', v: 'Q = 3, R = 4' }, { k: 'Retorno P', v: '3 (A[3]=25)' },
          { k: 'APUNTADOR[3]', v: '4 (A[4]=30)' }, { k: 'Cadena', v: '3 → 4 → ∅' }
        ]
      },
      {
        title: '4. SM(1, 4) — Inicio de MERGE(2, 3, P)',
        tag: 'I := 2 (10) | J := 3 (25) | K := 0',
        desc: 'Iniciamos la mezcla de Q = 2 (10 → 50) y R = 3 (25 → 30) tal como aparece en la tabla I | J | K de la esquina superior derecha de la pizarra.',
        activeNode: 'sm_1_4',
        ptr: [3, 0, 1, 4, 0, 0, 0, 0, 0],
        modifiedIdx: [],
        i: 2, j: 3, k: 0,
        chains: [
          { label: 'Lista Q (I = 2)', head: 2, nodes: [{ idx: 2, val: 10 }, { idx: 1, val: 50 }] },
          { label: 'Lista R (J = 3)', head: 3, nodes: [{ idx: 3, val: 25 }, { idx: 4, val: 30 }] }
        ],
        ijkTrace: [
          { i: '2', j: '3', k: '0', note: 'Inicialización: I:=Q(2), J:=R(3), K:=0' }
        ],
        lines: [10, 12, 13],
        vars: [
          { k: 'Puntero I', v: '2 (A[2]=10)' }, { k: 'Puntero J', v: '3 (A[3]=25)' },
          { k: 'Cursor K', v: '0 (Cabecera)' }, { k: 'Acción', v: 'Comparar A[2] y A[3]' }
        ]
      },
      {
        title: '5. MERGE(2, 3) Paso 1: A[2]=10 <= A[3]=25 (Sí)',
        tag: 'APUNTADOR[0]:=2 | K:=2 | I:=APUNTADOR[2]=1',
        desc: '10 <= 25 es verdadero: enlazamos el nodo 2 a la cabecera K = 0, avanzamos K a 2 y movemos I al siguiente de 2, que es 1 (valor 50).',
        activeNode: 'sm_1_4',
        ptr: [2, 0, 1, 4, 0, 0, 0, 0, 0],
        modifiedIdx: [0],
        i: 1, j: 3, k: 2,
        chains: [
          { label: 'Fusión parcial [Head = 2]', head: 2, nodes: [{ idx: 2, val: 10 }] }
        ],
        ijkTrace: [
          { i: '2', j: '3', k: '0', note: '10 <= 25 (Sí) ⇒ APUNTADOR[0]:=2' },
          { i: '1', j: '3', k: '2', note: 'K:=2, I:=APUNTADOR[2]=1' }
        ],
        lines: [14, 15],
        vars: [
          { k: 'Puntero I', v: '1 (A[1]=50)' }, { k: 'Puntero J', v: '3 (A[3]=25)' },
          { k: 'Cursor K', v: '2' }, { k: 'APUNTADOR[0]', v: '2' }
        ]
      },
      {
        title: '6. MERGE(2, 3) Paso 2: A[1]=50 <= A[3]=25 (No)',
        tag: 'APUNTADOR[2]:=3 | K:=3 | J:=APUNTADOR[3]=4',
        desc: '50 <= 25 es falso: enlazamos APUNTADOR[2] := 3 (25), avanzamos K a 3 y movemos J al siguiente de 3, que es 4 (valor 30).',
        activeNode: 'sm_1_4',
        ptr: [2, 0, 3, 4, 0, 0, 0, 0, 0],
        modifiedIdx: [2],
        i: 1, j: 4, k: 3,
        chains: [
          { label: 'Fusión parcial [Head = 2]', head: 2, nodes: [{ idx: 2, val: 10 }, { idx: 3, val: 25 }] }
        ],
        ijkTrace: [
          { i: '2', j: '3', k: '0', note: '10 <= 25 (Sí) ⇒ APUNTADOR[0]:=2' },
          { i: '1', j: '3', k: '2', note: '50 <= 25 (No) ⇒ APUNTADOR[2]:=3' },
          { i: '1', j: '4', k: '3', note: 'K:=3, J:=APUNTADOR[3]=4' }
        ],
        lines: [14, 17],
        vars: [
          { k: 'Puntero I', v: '1 (A[1]=50)' }, { k: 'Puntero J', v: '4 (A[4]=30)' },
          { k: 'Cursor K', v: '3' }, { k: 'APUNTADOR[2]', v: '3' }
        ]
      },
      {
        title: '7. MERGE(2, 3) Paso 3: A[1]=50 <= A[4]=30 (No)',
        tag: 'APUNTADOR[3]:=4 | K:=4 | J:=APUNTADOR[4]=0 (∅)',
        desc: '50 <= 30 es falso: enlazamos APUNTADOR[3] := 4 (30), avanzamos K a 4 y J pasa a APUNTADOR[4] = 0 (∅), terminando el ciclo WHILE.',
        activeNode: 'sm_1_4',
        ptr: [2, 0, 3, 4, 0, 0, 0, 0, 0],
        modifiedIdx: [3],
        i: 1, j: 0, k: 4,
        chains: [
          { label: 'Fusión parcial [Head = 2]', head: 2, nodes: [{ idx: 2, val: 10 }, { idx: 3, val: 25 }, { idx: 4, val: 30 }] }
        ],
        ijkTrace: [
          { i: '2', j: '3', k: '0', note: '10 <= 25 (Sí) ⇒ APUNTADOR[0]:=2' },
          { i: '1', j: '3', k: '2', note: '50 <= 25 (No) ⇒ APUNTADOR[2]:=3' },
          { i: '1', j: '4', k: '3', note: '50 <= 30 (No) ⇒ APUNTADOR[3]:=4' },
          { i: '1', j: '∅', k: '4', note: 'K:=4, J:=APUNTADOR[4]=0 (Sale WHILE)' }
        ],
        lines: [14, 17],
        vars: [
          { k: 'Puntero I', v: '1 (A[1]=50)' }, { k: 'Puntero J', v: '0 (∅)' },
          { k: 'Cursor K', v: '4' }, { k: 'Condición', v: 'J = 0 (Fin WHILE)' }
        ]
      },
      {
        title: '8. Fin SM(1, 4): Enganche final APUNTADOR[4]:=1 → P = 2',
        tag: 'Cadena 1..4: 2(10) → 3(25) → 4(30) → 1(50) → ∅',
        desc: 'Como J = 0, enganchamos el remanente de I (nodo 1) al final: APUNTADOR[4] := 1. Retorna P = 2. ¡Idéntico al renglón "2 | 0, 3, 4, 1" de la pizarra!',
        activeNode: 'sm_1_4',
        ptr: [2, 0, 3, 4, 1, 0, 0, 0, 0],
        modifiedIdx: [4],
        i: 1, j: 0, k: 4,
        chains: [
          { label: 'Mitad Izquierda Ordenada SM(1,4) [P = 2]', head: 2, nodes: [
            { idx: 2, val: 10 }, { idx: 3, val: 25 }, { idx: 4, val: 30 }, { idx: 1, val: 50 }
          ]}
        ],
        ijkTrace: [
          { i: '2', j: '3', k: '0', note: 'APUNTADOR[0]:=2' },
          { i: '1', j: '3', k: '2', note: 'APUNTADOR[2]:=3' },
          { i: '1', j: '4', k: '3', note: 'APUNTADOR[3]:=4' },
          { i: '1', j: '∅', k: '4', note: 'APUNTADOR[4]:=1 ⇒ P := APUNTADOR[0] = 2' }
        ],
        lines: [18, 19],
        vars: [
          { k: 'Retorno P', v: '2' }, { k: 'APUNTADOR[1..4]', v: '[0, 3, 4, 1]' },
          { k: 'Orden 1..4', v: '10, 25, 30, 50' }, { k: 'Siguiente rama', v: 'SM(5, 8)' }
        ]
      },
      {
        title: '9. Rama SM(5, 6): MERGE(5, 6, P) → P = 5',
        tag: 'Hojas: SM(5,5)→5, SM(6,6)→6 | MERGE(5, 6) → 5',
        desc: 'Continuamos con la mitad derecha. A[5]=15 <= A[6]=70, así que APUNTADOR[5] := 6 y retorna P = 5 (15 → 70), conservando intactos los enlaces de 1..4.',
        activeNode: 'sm_5_6',
        ptr: [5, 0, 3, 4, 1, 6, 0, 0, 0],
        modifiedIdx: [0, 5],
        i: 0, j: 6, k: 5,
        chains: [
          { label: 'Mitad Izquierda SM(1,4) [Q = 2]', head: 2, nodes: [
            { idx: 2, val: 10 }, { idx: 3, val: 25 }, { idx: 4, val: 30 }, { idx: 1, val: 50 }
          ]},
          { label: 'Sublista SM(5,6) [P = 5]', head: 5, nodes: [{ idx: 5, val: 15 }, { idx: 6, val: 70 }] }
        ],
        ijkTrace: [
          { i: '5 (15)', j: '6 (70)', k: '0', note: '15 <= 70 (Sí) ⇒ APUNTADOR[0]:=5, APUNTADOR[5]:=6, P:=5' }
        ],
        lines: [7, 15, 18, 19],
        vars: [
          { k: 'Llamada', v: 'SM(5, 6)' }, { k: 'Retorno P', v: '5' },
          { k: 'APUNTADOR[5]', v: '6' }, { k: 'Cadena', v: '5(15) → 6(70) → ∅' }
        ]
      },
      {
        title: '10. Rama SM(7, 8): MERGE(7, 8, P) → P = 7',
        tag: 'Hojas: SM(7,7)→7, SM(8,8)→8 | MERGE(7, 8) → 7',
        desc: 'A[7]=35 <= A[8]=55, así que APUNTADOR[7] := 8 y retorna P = 7 (35 → 55).',
        activeNode: 'sm_7_8',
        ptr: [7, 0, 3, 4, 1, 6, 0, 8, 0],
        modifiedIdx: [0, 7],
        i: 0, j: 8, k: 7,
        chains: [
          { label: 'Sublista SM(5,6) [Q = 5]', head: 5, nodes: [{ idx: 5, val: 15 }, { idx: 6, val: 70 }] },
          { label: 'Sublista SM(7,8) [R = 7]', head: 7, nodes: [{ idx: 7, val: 35 }, { idx: 8, val: 55 }] }
        ],
        ijkTrace: [
          { i: '7 (35)', j: '8 (55)', k: '0', note: '35 <= 55 (Sí) ⇒ APUNTADOR[0]:=7, APUNTADOR[7]:=8, P:=7' }
        ],
        lines: [7, 15, 18, 19],
        vars: [
          { k: 'Llamada', v: 'SM(7, 8)' }, { k: 'Retorno P', v: '7' },
          { k: 'APUNTADOR[7]', v: '8' }, { k: 'Cadena', v: '7(35) → 8(55) → ∅' }
        ]
      },
      {
        title: '11. Rama SM(5, 8): MERGE(5, 7, P) → P = 5',
        tag: 'Cadena 5..8: 5(15) → 7(35) → 8(55) → 6(70) → ∅',
        desc: 'Mezcla Q = 5 (15 → 70) y R = 7 (35 → 55). Los enlaces resultantes en 5..8 quedan: APUNTADOR[5]=7, APUNTADOR[7]=8, APUNTADOR[8]=6, APUNTADOR[6]=0.',
        activeNode: 'sm_5_8',
        ptr: [5, 0, 3, 4, 1, 7, 0, 8, 6],
        modifiedIdx: [0, 5, 7, 8],
        i: 6, j: 0, k: 8,
        chains: [
          { label: 'Mitad Izquierda SM(1,4) [Q = 2]', head: 2, nodes: [
            { idx: 2, val: 10 }, { idx: 3, val: 25 }, { idx: 4, val: 30 }, { idx: 1, val: 50 }
          ]},
          { label: 'Mitad Derecha SM(5,8) [R = 5]', head: 5, nodes: [
            { idx: 5, val: 15 }, { idx: 7, val: 35 }, { idx: 8, val: 55 }, { idx: 6, val: 70 }
          ]}
        ],
        ijkTrace: [
          { i: '5 (15)', j: '7 (35)', k: '0', note: '15 <= 35 (Sí) ⇒ APUNTADOR[0]:=5, I:=6' },
          { i: '6 (70)', j: '7 (35)', k: '5', note: '70 <= 35 (No) ⇒ APUNTADOR[5]:=7, J:=8' },
          { i: '6 (70)', j: '8 (55)', k: '7', note: '70 <= 55 (No) ⇒ APUNTADOR[7]:=8, J:=0' },
          { i: '6 (70)', j: '∅ (0)',  k: '8', note: 'APUNTADOR[8]:=6 ⇒ P := 5' }
        ],
        lines: [7, 13, 18, 19],
        vars: [
          { k: 'Llamada', v: 'SM(5, 8)' }, { k: 'Retorno P', v: '5' },
          { k: 'APUNTADOR[5..8]', v: '[7, 0, 8, 6]' }, { k: 'Orden 5..8', v: '15, 35, 55, 70' }
        ]
      },
      {
        title: '12. Fusión Raíz SM(1, 8): MERGE(2, 5, P) → P = 2 (¡Ordenado!)',
        tag: 'Cabeza Final P = 2 ⇒ 10, 15, 25, 30, 35, 50, 55, 70',
        desc: 'Mezcla final entre Q = 2 (10→25→30→50) y R = 5 (15→35→55→70). El arreglo A[1..8] sigue intacto, pero siguiendo APUNTADOR desde P = 2 se recorren todos los elementos ordenados.',
        activeNode: 'sm_1_8',
        ptr: [2, 8, 5, 4, 7, 3, 0, 1, 6],
        modifiedIdx: [0, 1, 2, 4, 5, 7, 8],
        i: 0, j: 6, k: 8,
        chains: [
          { label: 'Lista Final Ordenada [Cabeza P = 2]', head: 2, nodes: [
            { idx: 2, val: 10 }, { idx: 5, val: 15 }, { idx: 3, val: 25 }, { idx: 4, val: 30 },
            { idx: 7, val: 35 }, { idx: 1, val: 50 }, { idx: 8, val: 55 }, { idx: 6, val: 70 }
          ]}
        ],
        ijkTrace: [
          { i: '2(10)', j: '5(15)', k: '0', note: 'APUNTADOR[0]:=2, APUNTADOR[2]:=5' },
          { i: '3(25)', j: '6(70)', k: '5', note: 'APUNTADOR[5]:=3, APUNTADOR[3]:=4' },
          { i: '4(30)', j: '7(35)', k: '4', note: 'APUNTADOR[4]:=7, APUNTADOR[7]:=1' },
          { i: '1(50)', j: '8(55)', k: '1', note: 'APUNTADOR[1]:=8, APUNTADOR[8]:=6 ⇒ P := 2' }
        ],
        lines: [7, 18, 19, 20],
        vars: [
          { k: 'Cabeza Final P', v: '2 (A[2]=10)' }, { k: 'Cola (NULL)', v: '6 (APUNTADOR[6]=0)' },
          { k: 'A[1..8]', v: 'Intacto en memoria' }, { k: 'Complejidad', v: 'O(n log n)' }
        ]
      }
    ];

    // =========================================================================
    // 6. ESTADO GLOBAL Y CONTROLADORES DE NAVEGACIÓN
    // =========================================================================

    let currentTab = 4;
    let stepIndex = 0;
    let autoPlayTimer = null;

    function getTotalSteps() {
      if (currentTab === 1) return STEPS_TAB_1.length;
      if (currentTab === 2) return TREE_NODES.length;
      if (currentTab === 3) return STEPS_TAB_3.length;
      return STEPS_TAB_4.length;
    }

    function stopAutoPlay() {
      if (autoPlayTimer) {
        clearInterval(autoPlayTimer);
        autoPlayTimer = null;
      }
      const iconEl = document.getElementById('play-icon');
      const textEl = document.getElementById('play-text');
      const btnEl = document.getElementById('btn-play');
      if (iconEl && textEl && btnEl) {
        iconEl.textContent = '▶';
        textEl.textContent = 'Auto-Play';
        btnEl.className = 'px-3.5 py-2.5 rounded-xl text-sm font-semibold border border-emerald-200 bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition flex items-center gap-1.5';
      }
    }

    function toggleAutoPlay() {
      if (autoPlayTimer) {
        stopAutoPlay();
        return;
      }
      const total = getTotalSteps();
      if (stepIndex >= total - 1) {
        stepIndex = 0;
        renderAll();
      }
      const iconEl = document.getElementById('play-icon');
      const textEl = document.getElementById('play-text');
      const btnEl = document.getElementById('btn-play');
      if (iconEl && textEl && btnEl) {
        iconEl.textContent = '⏸';
        textEl.textContent = 'Pausar';
        btnEl.className = 'px-3.5 py-2.5 rounded-xl text-sm font-semibold border border-amber-300 bg-amber-50 text-amber-800 hover:bg-amber-100 transition flex items-center gap-1.5';
      }
      autoPlayTimer = setInterval(() => {
        const maxSteps = getTotalSteps();
        if (stepIndex < maxSteps - 1) {
          stepIndex++;
          renderAll();
        } else {
          stopAutoPlay();
        }
      }, 1800);
    }

    function switchTab(tabNum) {
      stopAutoPlay();
      currentTab = tabNum;
      stepIndex = 0;

      // Actualizar apariencia de las 5 pestañas
      for (let t = 1; t <= 5; t++) {
        const btn = document.getElementById(`tab-btn-${t}`);
        if (!btn) continue;
        if (t === tabNum) {
          btn.className = 'tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-slate-900 shadow-sm border border-slate-200/80';
        } else {
          btn.className = 'tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-medium transition-all text-slate-600 hover:text-slate-900';
        }
      }
      renderAll();
    }

    function nextStep() {
      const total = getTotalSteps();
      if (stepIndex < total - 1) {
        stepIndex++;
        renderAll();
      }
    }

    function prevStep() {
      if (stepIndex > 0) {
        stepIndex--;
        renderAll();
      }
    }

    function resetStep() {
      stopAutoPlay();
      stepIndex = 0;
      renderAll();
    }

    function selectTreeNode(nodeId) {
      stopAutoPlay();
      const idx = TREE_NODES.findIndex(n => n.id === nodeId);
      if (idx !== -1) {
        stepIndex = idx;
        renderAll();
      }
    }

    function selectSmNode(nodeId) {
      stopAutoPlay();
      const node = SM_TREE_NODES.find(n => n.id === nodeId);
      if (node && typeof node.stepIdx === 'number') {
        stepIndex = node.stepIdx;
        renderAll();
      }
    }

    // =========================================================================
    // 8. FUNCIONES DE RENDERIZADO POR PESTAÑA
    // =========================================================================

    function renderAll() {
      const playbackBar = document.getElementById('playback-controls');
      const legendBar = document.getElementById('legend-bar');

      if (currentTab === 5) {
        if (playbackBar) playbackBar.classList.add('hidden');
        if (legendBar) legendBar.classList.add('hidden');
        renderTab5();
        return;
      }

      if (playbackBar) playbackBar.classList.remove('hidden');
      if (legendBar) legendBar.classList.remove('hidden');

      const total = getTotalSteps();
      document.getElementById('btn-prev').disabled = stepIndex === 0;
      document.getElementById('btn-next').disabled = stepIndex === total - 1;
      document.getElementById('step-badge').textContent = `Paso ${stepIndex + 1} / ${total}`;
      document.getElementById('progress-bar').style.width = `${((stepIndex + 1) / total) * 100}%`;

      if (currentTab === 1) {
        renderTab1(STEPS_TAB_1[stepIndex]);
      } else if (currentTab === 2) {
        renderTab2(TREE_NODES[stepIndex]);
      } else if (currentTab === 3) {
        renderTab3(STEPS_TAB_3[stepIndex]);
      } else {
        renderTab4(STEPS_TAB_4[stepIndex]);
      }
    }

    function renderVars(varsList) {
      const grid = document.getElementById('vars-grid');
      grid.innerHTML = varsList.map(item => `
        <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-2.5">
          <div class="text-[11px] font-sans font-medium text-slate-500">${item.k}</div>
          <div class="text-xs sm:text-sm font-bold text-slate-900 mt-0.5 truncate" title="${item.v}">${item.v}</div>
        </div>
      `).join('');
    }

    function renderCode(lines, activeIds) {
      const box = document.getElementById('pseudocode-box');
      box.innerHTML = lines.map(line => {
        const isActive = activeIds.includes(line.id);
        return `
          <div class="code-line px-2.5 py-0.5 rounded-md border-l-2 ${
            isActive
              ? 'bg-indigo-500/25 border-indigo-400 text-white font-semibold'
              : 'border-transparent text-slate-300'
          }">${line.text}</div>
        `;
      }).join('');
    }

    // --- RENDER PESTAÑA 1: PARTIR(1, 10) ---
    function renderTab1(step) {
      document.getElementById('step-title').textContent = step.title;
      document.getElementById('step-tag').textContent = step.tag;
      document.getElementById('step-desc').textContent = step.desc;
      document.getElementById('code-header').textContent = 'PARTIR(m; VAR p)';

      const stage = document.getElementById('visual-stage');
      const cellsHtml = step.arr.map((val, idx0) => {
        const idx = idx0 + 1;
        const isSentinel = idx === 10;
        const isPivot = step.pivotIdx === idx;
        const isFixed = step.fixedIdx === idx;
        const isSwap = step.swapPair && step.swapPair.includes(idx);
        const isI = step.i === idx;
        const isP = step.p === idx;

        let cardStyle = 'bg-white border-slate-200 text-slate-800';
        if (isSentinel) cardStyle = 'bg-slate-100 border-dashed border-slate-300 text-slate-400';
        if (isPivot) cardStyle = 'bg-amber-50 border-amber-400 text-amber-900 ring-2 ring-amber-200';
        if (isFixed) cardStyle = 'bg-emerald-50 border-emerald-500 text-emerald-900 ring-2 ring-emerald-200';
        if (isSwap && !isFixed) cardStyle = 'bg-indigo-50 border-indigo-400 text-indigo-900';

        return `
          <div class="flex flex-col items-center">
            <!-- Puntero superior i -->
            <div class="h-6 flex items-center justify-center mb-1">
              ${isI ? `<span class="px-2 py-0.5 rounded-md text-[11px] font-mono font-bold bg-blue-600 text-white shadow-sm">i = ${idx}</span>` : ''}
            </div>
            <!-- Celda del arreglo -->
            <div class="cell-box w-full aspect-square max-w-[58px] rounded-xl border-2 flex flex-col items-center justify-center relative ${cardStyle}">
              <span class="font-mono text-sm sm:text-base font-bold">${val}</span>
              ${isPivot ? `<span class="text-[9px] font-bold uppercase tracking-wider text-amber-700 mt-0.5">Pivote</span>` : ''}
              ${isFixed ? `<span class="text-[9px] font-bold uppercase tracking-wider text-emerald-700 mt-0.5">Fijo</span>` : ''}
            </div>
            <!-- Índice del arreglo -->
            <span class="font-mono text-[11px] font-semibold text-slate-400 mt-1">[${idx}]</span>
            <!-- Puntero inferior p -->
            <div class="h-6 flex items-center justify-center mt-1">
              ${isP ? `<span class="px-2 py-0.5 rounded-md text-[11px] font-mono font-bold bg-orange-600 text-white shadow-sm">p = ${idx}</span>` : ''}
            </div>
          </div>
        `;
      }).join('');

      stage.innerHTML = `
        <div class="flex items-center justify-between mb-4">
          <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Arreglo A[1..10] en Memoria</span>
          ${step.swapPair ? `<span class="font-mono text-xs font-semibold px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 border border-indigo-200">Intercambio: A[${step.swapPair[0]}] ↔ A[${step.swapPair[1]}]</span>` : ''}
        </div>
        <div class="grid grid-cols-5 sm:grid-cols-10 gap-2 sm:gap-2.5">
          ${cellsHtml}
        </div>
      `;

      document.getElementById('legend-bar').innerHTML = `
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-amber-200 border border-amber-400"></span> Pivote V = 65</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-blue-600"></span> Puntero i (avanza)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-orange-600"></span> Puntero p (retrocede)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-indigo-200 border border-indigo-400"></span> Elementos intercambiados</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-200 border border-emerald-500"></span> Posición definitiva</span>
      `;

      renderVars(step.vars);
      renderCode(PSEUDO_PARTIR, step.lines);
    }

    // --- RENDER PESTAÑA 2: ÁRBOL QS(1, 9) ---
    function renderTab2(node) {
      document.getElementById('step-title').textContent = `Llamada Recursiva: ${node.label}`;
      document.getElementById('step-tag').textContent = node.isBase ? 'Caso Base (m ≥ n)' : `V = ${node.V} | PARTIR(${node.m}, ${node.J}) → p = ${node.retP}`;
      document.getElementById('step-desc').textContent = node.desc;
      document.getElementById('code-header').textContent = 'PROCEDURE QS(m, n)';

      // Construir aristas SVG
      const edgesSvg = TREE_NODES.filter(n => n.parent).map(child => {
        const parent = TREE_NODES.find(p => p.id === child.parent);
        const isSelected = child.id === node.id || parent.id === node.id;
        const y1 = parent.isBase ? parent.y + 15 : parent.y + 24;
        const y2 = child.isBase ? child.y - 15 : child.y - 24;
        return `
          <line x1="${parent.x}" y1="${y1}" x2="${child.x}" y2="${y2}"
            stroke="${isSelected ? '#4f46e5' : '#cbd5e1'}"
            stroke-width="${isSelected ? '2.5' : '1.5'}"
            stroke-dasharray="${child.isBase ? '4,3' : 'none'}" />
        `;
      }).join('');

      // Construir nodos clicables SVG (con cálculo de J y llamada PARTIR)
      const nodesSvg = TREE_NODES.map(n => {
        const isCurrent = n.id === node.id;
        let fill = n.isBase ? '#f8fafc' : '#ffffff';
        let stroke = n.isBase ? '#94a3b8' : '#6366f1';
        let titleFill = n.isBase ? '#64748b' : '#1e1b4b';
        let subFill = '#475569';
        let callFill = '#4338ca';

        if (isCurrent) {
          fill = '#4f46e5';
          stroke = '#312e81';
          titleFill = '#ffffff';
          subFill = '#e0e7ff';
          callFill = '#fde68a';
        }

        if (n.isBase) {
          return `
            <g class="cursor-pointer" onclick="selectTreeNode('${n.id}')">
              <rect x="${n.x - 38}" y="${n.y - 15}" width="76" height="30" rx="9"
                fill="${fill}" stroke="${stroke}" stroke-width="${isCurrent ? '2.5' : '1.5'}" />
              <text x="${n.x}" y="${n.y + 4}" text-anchor="middle" font-family="JetBrains Mono, monospace"
                font-size="11" font-weight="700" fill="${titleFill}">${n.label}</text>
            </g>
          `;
        }

        return `
          <g class="cursor-pointer" onclick="selectTreeNode('${n.id}')">
            <rect x="${n.x - 52}" y="${n.y - 24}" width="104" height="48" rx="10"
              fill="${fill}" stroke="${stroke}" stroke-width="${isCurrent ? '2.5' : '1.5'}" />
            <text x="${n.x}" y="${n.y - 9}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="11" font-weight="700" fill="${titleFill}">${n.label}</text>
            <text x="${n.x}" y="${n.y + 4}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="9.5" font-weight="500" fill="${subFill}">${n.jCalc}</text>
            <text x="${n.x}" y="${n.y + 17}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="9.5" font-weight="700" fill="${callFill}">${n.partirCall}</text>
            <circle cx="${n.x + 52}" cy="${n.y - 21}" r="10" fill="#10b981" />
            <text x="${n.x + 52}" y="${n.y - 17}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="10" font-weight="700" fill="#ffffff">${n.retP}</text>
          </g>
        `;
      }).join('');

      // Estado del arreglo en este nodo
      const arrCells = node.arrState.map((val, idx0) => {
        const idx = idx0 + 1;
        const isFixed = node.fixed.includes(idx);
        const inRange = node.activeRange && idx >= node.activeRange[0] && idx <= node.activeRange[1];
        let cls = 'bg-white border-slate-200 text-slate-700';
        if (idx === 10) cls = 'bg-slate-100 border-dashed border-slate-300 text-slate-400';
        else if (isFixed) cls = 'bg-emerald-50 border-emerald-500 text-emerald-900 font-bold';
        else if (inRange) cls = 'bg-indigo-50 border-indigo-400 text-indigo-900';

        return `
          <div class="flex flex-col items-center">
            <div class="w-full aspect-square max-w-[52px] rounded-xl border-2 flex items-center justify-center font-mono text-xs sm:text-sm font-bold ${cls}">
              ${val}
            </div>
            <span class="font-mono text-[10px] text-slate-400 mt-1">[${idx}]</span>
          </div>
        `;
      }).join('');

      document.getElementById('visual-stage').innerHTML = `
        <div class="mb-3 flex flex-wrap items-center justify-between gap-2">
          <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Árbol Recursivo (Haz clic en cualquier nodo)</span>
          <span class="font-mono text-xs text-slate-500">${node.subBefore} → ${node.subAfter}</span>
        </div>
        <div class="w-full overflow-x-auto bg-slate-50/70 rounded-xl border border-slate-200/80 p-2 mb-5">
          <svg viewBox="0 0 740 420" class="w-full min-w-[600px] h-auto select-none">
            ${edgesSvg}
            ${nodesSvg}
          </svg>
        </div>
        <div>
          <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Estado del Arreglo tras ${node.label}</div>
          <div class="grid grid-cols-5 sm:grid-cols-10 gap-2">
            ${arrCells}
          </div>
        </div>
      `;

      document.getElementById('legend-bar').innerHTML = `
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-indigo-600"></span> Nodo seleccionado</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-emerald-500"></span> Posición p retornada por PARTIR</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-100 border border-dashed border-slate-400"></span> Caso base (m ≥ n)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-100 border border-emerald-500"></span> Elementos ya ordenados</span>
      `;

      renderVars([
        { k: 'Llamada actual', v: node.label },
        { k: 'Tope J = n + 1', v: `${node.J}` },
        { k: 'Pivote V', v: `${node.V}` },
        { k: 'Posición fijada p', v: `${node.retP}` }
      ]);
      renderCode(PSEUDO_QS, node.isBase ? [1, 3, 10] : [1, 3, 5, 6, 7, 8]);
    }

    // --- RENDER PESTAÑA 3: QUICKSELECT (K = 7) ---
    function renderTab3(step) {
      document.getElementById('step-title').textContent = step.title;
      document.getElementById('step-tag').textContent = step.tag;
      document.getElementById('step-desc').textContent = step.desc;
      document.getElementById('code-header').textContent = 'QuickSelect (K = 7)';

      const cellsHtml = step.arr.map((val, idx0) => {
        const idx = idx0 + 1;
        const isDiscarded = step.discarded.includes(idx);
        const isPivot = step.pivotPos === idx;
        const isFound = step.foundPos === idx;
        const inRange = idx >= step.activeRange[0] && idx <= step.activeRange[1];

        let cls = 'bg-white border-slate-200 text-slate-800';
        let badge = '';
        if (idx === 10) {
          cls = 'bg-slate-100 border-dashed border-slate-300 text-slate-400';
        } else if (isFound) {
          cls = 'bg-emerald-50 border-emerald-500 text-emerald-900 ring-2 ring-emerald-300 scale-105';
          badge = `<span class="text-[9px] font-bold uppercase text-emerald-700 mt-0.5">K = 7</span>`;
        } else if (isPivot) {
          cls = 'bg-amber-50 border-amber-400 text-amber-900';
          badge = `<span class="text-[9px] font-bold uppercase text-amber-700 mt-0.5">J = ${idx}</span>`;
        } else if (isDiscarded) {
          cls = 'bg-slate-100 border-slate-200 text-slate-300 line-through opacity-60';
          badge = `<span class="text-[9px] text-slate-400 mt-0.5">Desc.</span>`;
        } else if (inRange) {
          cls = 'bg-indigo-50 border-indigo-400 text-indigo-900';
          badge = `<span class="text-[9px] font-semibold text-indigo-600 mt-0.5">Activo</span>`;
        }

        return `
          <div class="flex flex-col items-center">
            <div class="cell-box w-full aspect-square max-w-[58px] rounded-xl border-2 flex flex-col items-center justify-center ${cls}">
              <span class="font-mono text-sm sm:text-base font-bold">${val}</span>
              ${badge}
            </div>
            <span class="font-mono text-[11px] font-semibold text-slate-400 mt-1">[${idx}]</span>
          </div>
        `;
      }).join('');

      document.getElementById('visual-stage').innerHTML = `
        <div class="mb-4 p-3 rounded-xl bg-slate-900 text-indigo-200 font-mono text-xs sm:text-sm border border-slate-800">
          ${step.decision}
        </div>
        <div class="grid grid-cols-5 sm:grid-cols-10 gap-2 sm:gap-2.5">
          ${cellsHtml}
        </div>
      `;

      document.getElementById('legend-bar').innerHTML = `
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-indigo-100 border border-indigo-400"></span> Subarreglo activo (m..n)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-amber-100 border border-amber-400"></span> Pivote J evaluado</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-100 border border-slate-300 opacity-60"></span> Descartado sin ordenar</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-100 border border-emerald-500"></span> K = 7° elemento menor encontrado</span>
      `;

      renderVars(step.vars);
      renderCode(PSEUDO_QSELECT, step.lines);
    }

    // --- RENDER PESTAÑA 4: SORTMERGE CON CURSORES SM(1, 8) ---
    function renderTab4(step) {
      document.getElementById('step-title').textContent = step.title;
      document.getElementById('step-tag').textContent = step.tag;
      document.getElementById('step-desc').textContent = step.desc;
      document.getElementById('code-header').textContent = 'SM & MERGE (Cursores)';

      // 1. Memoria en paralelo: Índice [0..8], A[1..8] y APUNTADOR[0..8]
      let memoryCols = '';
      for (let idx = 0; idx <= 8; idx++) {
        const valA = idx === 0 ? 'HEAD' : SM_ARRAY_A[idx - 1];
        const valPtr = step.ptr[idx];
        const isMod = step.modifiedIdx.includes(idx);
        const isI = step.i === idx;
        const isJ = step.j === idx;
        const isK = step.k === idx;

        let ptrBoxCls = 'bg-white border-slate-200 text-slate-800';
        if (idx === 0) ptrBoxCls = 'bg-purple-50 border-purple-300 text-purple-900';
        if (isMod) ptrBoxCls = 'bg-amber-50 border-amber-400 text-amber-900 ring-2 ring-amber-200 font-bold';

        memoryCols += `
          <div class="flex flex-col items-center">
            <!-- Badges de punteros activos I, J, K -->
            <div class="min-h-[22px] flex flex-wrap items-center justify-center gap-0.5 mb-1">
              ${isI ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-mono font-bold bg-blue-600 text-white">I</span>` : ''}
              ${isJ ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-mono font-bold bg-orange-600 text-white">J</span>` : ''}
              ${isK ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-mono font-bold bg-purple-600 text-white">K</span>` : ''}
            </div>
            <!-- Índice -->
            <span class="font-mono text-[11px] font-bold text-slate-500 mb-1">[${idx}]</span>
            <!-- Celda A[idx] -->
            <div class="w-full py-2 rounded-t-xl border-x border-t ${
              idx === 0 ? 'bg-slate-100 border-slate-200 text-slate-400 text-[10px]' : 'bg-slate-50 border-slate-200 text-slate-700 text-xs sm:text-sm'
            } flex items-center justify-center font-mono font-semibold">
              ${valA}
            </div>
            <!-- Celda APUNTADOR[idx] -->
            <div class="cell-box w-full py-2 rounded-b-xl border-2 flex items-center justify-center font-mono text-xs sm:text-sm font-bold ${ptrBoxCls}">
              ${valPtr === 0 ? '0 (∅)' : valPtr}
            </div>
          </div>
        `;
      }

      // 2. Cadenas enlazadas visuales
      const chainsHtml = step.chains.map(ch => {
        if (!ch.nodes || ch.nodes.length === 0) {
          return `
            <div class="text-xs font-mono text-slate-500 bg-slate-50 rounded-xl p-3 border border-slate-200/80">
              Todos los cursores APUNTADOR[0..8] apuntan a 0 (∅) antes de iniciar las fusiones.
            </div>
          `;
        }
        const nodesRow = ch.nodes.map((n, idx) => `
          <div class="inline-flex items-center">
            <div class="flex items-center rounded-xl border-2 border-indigo-300 bg-white overflow-hidden shadow-xs">
              <span class="px-2 py-1 bg-indigo-600 text-white font-mono text-[11px] font-bold">[${n.idx}]</span>
              <span class="px-2.5 py-1 font-mono text-xs font-bold text-slate-900">${n.val}</span>
            </div>
            <span class="mx-1.5 font-mono text-xs font-bold text-indigo-500">→</span>
          </div>
        `).join('');

        return `
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80">
            <div class="text-[11px] font-bold uppercase tracking-wider text-indigo-700 mb-2">${ch.label}</div>
            <div class="flex flex-wrap items-center gap-y-2">
              ${nodesRow}
              <span class="px-2 py-1 rounded-lg bg-slate-200 text-slate-600 font-mono text-xs font-bold">0 (∅)</span>
            </div>
          </div>
        `;
      }).join('');

      // 3. Árbol recursivo SM(1, 8) clicable
      const smEdgesSvg = SM_TREE_NODES.filter(n => n.parent).map(child => {
        const parent = SM_TREE_NODES.find(p => p.id === child.parent);
        const isSel = child.id === step.activeNode || parent.id === step.activeNode;
        const y1 = parent.isBase ? parent.y + 14 : parent.y + 24;
        const y2 = child.isBase ? child.y - 14 : child.y - 24;
        return `
          <line x1="${parent.x}" y1="${y1}" x2="${child.x}" y2="${y2}"
            stroke="${isSel ? '#7c3aed' : '#cbd5e1'}"
            stroke-width="${isSel ? '2.5' : '1.5'}"
            stroke-dasharray="${child.isBase ? '4,3' : 'none'}" />
        `;
      }).join('');

      const smNodesSvg = SM_TREE_NODES.map(n => {
        const isCurrent = n.id === step.activeNode;
        let fill = n.isBase ? '#f8fafc' : '#ffffff';
        let stroke = n.isBase ? '#94a3b8' : '#7c3aed';
        let titleFill = n.isBase ? '#475569' : '#2e1065';
        let subFill = '#475569';
        let callFill = '#6d28d9';

        if (isCurrent) {
          fill = '#7c3aed';
          stroke = '#4c1d95';
          titleFill = '#ffffff';
          subFill = '#ede9fe';
          callFill = '#fde68a';
        }

        if (n.isBase) {
          return `
            <g class="cursor-pointer" onclick="selectSmNode('${n.id}')">
              <rect x="${n.x - 38}" y="${n.y - 14}" width="76" height="28" rx="8"
                fill="${fill}" stroke="${stroke}" stroke-width="${isCurrent ? '2.5' : '1.5'}" />
              <text x="${n.x}" y="${n.y + 4}" text-anchor="middle" font-family="JetBrains Mono, monospace"
                font-size="10.5" font-weight="700" fill="${titleFill}">${n.label}</text>
            </g>
          `;
        }

        return `
          <g class="cursor-pointer" onclick="selectSmNode('${n.id}')">
            <rect x="${n.x - 62}" y="${n.y - 24}" width="124" height="48" rx="10"
              fill="${fill}" stroke="${stroke}" stroke-width="${isCurrent ? '2.5' : '1.5'}" />
            <text x="${n.x}" y="${n.y - 9}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="11" font-weight="700" fill="${titleFill}">${n.label}</text>
            <text x="${n.x}" y="${n.y + 4}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="9" font-weight="500" fill="${subFill}">${n.mCalc}</text>
            <text x="${n.x}" y="${n.y + 17}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="9.5" font-weight="700" fill="${callFill}">${n.mergeCall}</text>
            <circle cx="${n.x + 62}" cy="${n.y - 21}" r="10" fill="#10b981" />
            <text x="${n.x + 62}" y="${n.y - 17}" text-anchor="middle" font-family="JetBrains Mono, monospace"
              font-size="10" font-weight="700" fill="#ffffff">${n.retP}</text>
          </g>
        `;
      }).join('');

      // 4. Tabla de traza I | J | K
      const traceTableHtml = step.ijkTrace.length > 0 ? `
        <div class="mt-4 overflow-x-auto rounded-xl border border-slate-200">
          <table class="w-full text-left font-mono text-xs">
            <thead class="bg-slate-100 text-slate-600 border-b border-slate-200">
              <tr>
                <th class="px-3 py-2">I</th>
                <th class="px-3 py-2">J</th>
                <th class="px-3 py-2">K</th>
                <th class="px-3 py-2 font-sans">Operación sobre APUNTADOR</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              ${step.ijkTrace.map(row => `
                <tr class="bg-white">
                  <td class="px-3 py-1.5 font-bold text-blue-700">${row.i}</td>
                  <td class="px-3 py-1.5 font-bold text-orange-700">${row.j}</td>
                  <td class="px-3 py-1.5 font-bold text-purple-700">${row.k}</td>
                  <td class="px-3 py-1.5 font-sans text-slate-600">${row.note}</td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        </div>
      ` : '';

      document.getElementById('visual-stage').innerHTML = `
        <div class="mb-2 flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Memoria Paralela: Fila superior A[1..8] · Fila inferior APUNTADOR[0..8]</span>
        </div>
        <div class="grid grid-cols-3 sm:grid-cols-9 gap-2 mb-5">
          ${memoryCols}
        </div>

        <div class="space-y-2.5 mb-5">
          ${chainsHtml}
        </div>

        <div class="mb-2 flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Árbol de Llamadas SM(1, 8) (Clic para saltar)</span>
          <span class="text-[11px] font-mono text-emerald-700 font-semibold">Círculo verde = Cabeza P retornada</span>
        </div>
        <div class="w-full overflow-x-auto bg-slate-50/70 rounded-xl border border-slate-200/80 p-2">
          <svg viewBox="0 0 820 320" class="w-full min-w-[650px] h-auto select-none">
            ${smEdgesSvg}
            ${smNodesSvg}
          </svg>
        </div>

        ${traceTableHtml}
      `;

      document.getElementById('legend-bar').innerHTML = `
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-200 border border-slate-300"></span> A[1..8] (Estático, no se mueve)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-amber-100 border border-amber-400"></span> Enlace modificado en APUNTADOR</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-blue-600"></span> Puntero I (lista Q)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-orange-600"></span> Puntero J (lista R)</span>
        <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-purple-600"></span> Cursor K (cola fusionada)</span>
      `;

      renderVars(step.vars);
      renderCode(PSEUDO_SM, step.lines);
    }

    // --- RENDER PESTAÑA 5: EJERCICIOS DE PRÁCTICA ---
    function renderTab5() {
      const totalSolved = EXERCISES_DATA.filter(ex => solvedExercises[ex.id]).length;
      const filtered = EXERCISES_DATA.filter(ex => exerciseFilter === 'ALL' || ex.algo === exerciseFilter);

      document.getElementById('step-title').textContent = 'Banco de Ejercicios de Práctica (QuickSort y SortMerge)';
      document.getElementById('step-tag').textContent = `Completados: ${totalSolved} / ${EXERCISES_DATA.length}`;
      document.getElementById('step-desc').textContent =
        'Resuelve cada ejercicio en tu cuaderno aplicando las mismas reglas de la pizarra (J := n+1 y PARTIR para QuickSort; M = (min+max) DIV 2 y APUNTADOR[0..n] para SortMerge). Puedes anotar tus resultados y desplegar la solución paso a paso cuando estés listo.';

      const filterBtnClass = (key) =>
        exerciseFilter === key
          ? 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-indigo-600 text-white shadow-sm transition'
          : 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 text-slate-600 hover:bg-slate-200/70 transition';

      const cardsHtml = filtered.map(ex => {
        const isDone = !!solvedExercises[ex.id];
        const isOpen = !!openSolutions[ex.id];
        const noteVal = (exerciseNotes[ex.id] || '').replace(/"/g, '&quot;');
        const isQS = ex.algo === 'QS';

        const badgeCls = isQS
          ? 'bg-indigo-50 text-indigo-700 border-indigo-200'
          : 'bg-purple-50 text-purple-700 border-purple-200';

        const cellsRow = ex.cells.map((c, idx0) => {
          const idx = idx0 + 1;
          const isSent = c === '∞';
          return `
            <div class="flex flex-col items-center">
              <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg border ${
                isSent ? 'bg-slate-100 border-dashed border-slate-300 text-slate-400' : 'bg-white border-slate-300 text-slate-800'
              } flex items-center justify-center font-mono text-xs sm:text-sm font-bold">
                ${c}
              </div>
              <span class="font-mono text-[10px] text-slate-400 mt-0.5">[${idx}]</span>
            </div>
          `;
        }).join('');

        return `
          <article class="rounded-2xl border ${isDone ? 'border-emerald-300 bg-emerald-50/20' : 'border-slate-200 bg-white'} p-4 sm:p-5 transition">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-2.5 py-1 rounded-lg text-xs font-mono font-bold border ${badgeCls}">
                  ${isQS ? `QuickSort #${ex.num}` : `SortMerge #${ex.num}`}
                </span>
                <span class="text-xs font-medium text-slate-500">${ex.level}</span>
              </div>
              <label class="inline-flex items-center gap-2 cursor-pointer select-none text-xs font-semibold ${
                isDone ? 'text-emerald-700' : 'text-slate-600'
              }">
                <input type="checkbox" ${isDone ? 'checked' : ''} onchange="toggleExerciseDone('${ex.id}')"
                  class="w-4 h-4 rounded border-slate-300 text-emerald-600 focus:ring-emerald-500" />
                <span>${isDone ? 'Resuelto' : 'Marcar resuelto'}</span>
              </label>
            </div>

            <h3 class="text-sm sm:text-base font-bold text-slate-900 mb-2">${ex.title}</h3>

            <!-- Arreglo inicial visual -->
            <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 mb-3">
              <div class="font-mono text-xs text-slate-600 mb-2">${ex.arrDisplay}</div>
              <div class="flex flex-wrap gap-1.5">
                ${cellsRow}
              </div>
            </div>

            <!-- Preguntas del ejercicio -->
            <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700 mb-3">
              ${ex.questions.map(q => `<li class="leading-relaxed">${q}</li>`).join('')}
            </ul>

            <!-- Cuaderno de notas del estudiante -->
            <div class="mb-3">
              <input type="text" value="${noteVal}" oninput="saveExerciseNote('${ex.id}', this.value)"
                placeholder="Anota aquí tu respuesta (ej: p = 4, APUNTADOR = [...]) para guardarla..."
                class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-slate-50/70 focus:bg-white focus:border-indigo-400 focus:outline-none font-mono text-xs text-slate-800" />
            </div>

            <!-- Botón desplegar solución -->
            <div class="flex items-center justify-between gap-2">
              <button onclick="toggleExerciseSolution('${ex.id}')"
                class="px-3.5 py-2 rounded-xl text-xs font-semibold border ${
                  isOpen
                    ? 'bg-slate-800 text-white border-slate-800'
                    : 'bg-white text-indigo-700 border-indigo-200 hover:bg-indigo-50'
                } transition">
                ${isOpen ? 'Ocultar Solución' : 'Ver Solución Paso a Paso'}
              </button>
            </div>

            ${isOpen ? `
              <div class="mt-3 p-3.5 rounded-xl bg-slate-900 text-slate-100 border border-slate-800 space-y-2">
                <div class="font-mono text-xs font-bold text-emerald-400">
                  Respuesta: ${ex.solutionSummary}
                </div>
                <ol class="list-decimal list-inside space-y-1 text-xs text-slate-300 leading-relaxed">
                  ${ex.solutionSteps.map(s => `<li>${s}</li>`).join('')}
                </ol>
              </div>
            ` : ''}
          </article>
        `;
      }).join('');

      document.getElementById('visual-stage').innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-4 border-b border-slate-200">
          <div class="flex flex-wrap gap-2">
            <button onclick="setExerciseFilter('ALL')" class="${filterBtnClass('ALL')}">Todos (10)</button>
            <button onclick="setExerciseFilter('QS')" class="${filterBtnClass('QS')}">QuickSort (5)</button>
            <button onclick="setExerciseFilter('SM')" class="${filterBtnClass('SM')}">SortMerge (5)</button>
          </div>
          <span class="text-xs text-slate-400">Tus notas y checks se guardan en este navegador</span>
        </div>
        <div class="space-y-4">
          ${cardsHtml}
        </div>
      `;

      // Panel lateral con recordatorio rápido de reglas y pseudocódigo
      renderVars([
        { k: 'QS: Tope derecho', v: 'J := n + 1' },
        { k: 'QS: Llamadas hijas', v: 'QS(m, J-1) y QS(J+1, n)' },
        { k: 'SM: Punto medio', v: 'M := (MIN+MAX) DIV 2' },
        { k: 'SM: Cabecera ficticia', v: 'P := APUNTADOR[0]' }
      ]);

      if (exerciseFilter === 'SM') {
        document.getElementById('code-header').textContent = 'SM & MERGE (Referencia)';
        renderCode(PSEUDO_SM, [5, 6, 7, 12, 18, 19]);
      } else {
        document.getElementById('code-header').textContent = 'PARTIR & QS (Referencia)';
        renderCode(PSEUDO_PARTIR, [3, 6, 7, 8, 10]);
      }
    }

    // =========================================================================
    // 9. SOPORTE DE TECLADO Y ARRANQUE INICIAL
    // =========================================================================
    // 8. SOPORTE DE TECLADO Y ARRANQUE INICIAL
    // =========================================================================

    document.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowRight') {
        nextStep();
      } else if (e.key === 'ArrowLeft') {
        prevStep();
      }
    });

    window.onload = function () {
      switchTab(4);
    };
  </script>
</body>
</html>
