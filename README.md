<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nasz Rodzinny Zeszyt Przepisów</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Caveat (ręczne pismo) & Lora (klasyczna szeryfowa) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&family=Lora:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            paper: '#fdf8f0',
            paperDark: '#f5ecdd',
            ink: '#3e2e23',
            inkLight: '#6e5849',
            terracotta: '#b85c38',
            terracottaDark: '#964728',
            sage: '#6a7f63',
            sageLight: '#e6ede3',
            wheat: '#e4d5be',
          },
          fontFamily: {
            hand: ['"Caveat"', 'cursive'],
            serif: ['"Lora"', 'Georgia', 'serif'],
          },
          boxShadow: {
            card: '0 4px 14px -2px rgba(62, 46, 35, 0.08), 0 2px 6px -1px rgba(62, 46, 35, 0.05)',
            cardHover: '0 10px 24px -4px rgba(62, 46, 35, 0.14), 0 4px 10px -2px rgba(62, 46, 35, 0.08)',
            modal: '0 20px 45px -10px rgba(45, 30, 20, 0.25)',
          }
        }
      }
    }
  </script>
  <style>
    /* Tło przypominające ciepły papier zeszytowy z delikatnymi liniami */
    body {
      background-color: #fdf8f0;
      background-image:
        linear-gradient(to right, rgba(184, 92, 56, 0.08) 1px, transparent 1px),
        repeating-linear-gradient(
          to bottom,
          transparent 0px,
          transparent 31px,
          rgba(139, 115, 85, 0.11) 31px,
          rgba(139, 115, 85, 0.11) 32px
        );
      background-size: 100% 100%, 100% 32px;
      background-position: 48px 0, 0 0;
      color: #3e2e23;
      font-family: 'Lora', Georgia, serif;
      min-height: 100vh;
    }

    @media (max-width: 640px) {
      body {
        background-position: 16px 0, 0 0;
      }
    }

    /* Delikatny efekt taśmy malarskiej (washi tape) na kartach */
    .washi-tape {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%) rotate(-1.5deg);
      width: 84px;
      height: 22px;
      background: rgba(228, 213, 190, 0.78);
      border-left: 1px dashed rgba(139, 115, 85, 0.25);
      border-right: 1px dashed rgba(139, 115, 85, 0.25);
      box-shadow: 0 1px 3px rgba(62, 46, 35, 0.1);
      pointer-events: none;
    }

    .recipe-card:nth-child(even) .washi-tape {
      transform: translateX(-50%) rotate(1.8deg);
      background: rgba(197, 212, 191, 0.75);
    }

    /* Animacja pojawiania się kart i okien */
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeInUp 0.28s ease-out forwards;
    }

    /* Przekreślenie składnika po odhaczeniu */
    .ingredient-checked {
      text-decoration: line-through;
      color: #8f7a6a;
    }

    /* Pasek przewijania w stylu vintage */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f5ecdd;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbb69a;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #b09878;
    }

    /* Drukowanie pojedynczego przepisu */
    @media print {
      body { background: #fff !important; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="antialiased selection:bg-terracotta/20 selection:text-ink">

  <!-- Główny kontener -->
  <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-10">

    <!-- Nagłówek zeszytu -->
    <header class="relative text-center mb-8 sm:mb-10 pb-6 border-b-2 border-dashed border-wheat no-print">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sageLight text-sage text-xs sm:text-sm font-medium mb-3 border border-sage/20">
        <span>🌿</span>
        <span>Skarbnica domowych smaków</span>
      </div>
      <h1 class="font-hand text-5xl sm:text-6xl md:text-7xl font-bold text-ink tracking-wide leading-tight">
        Nasz Rodzinny Zeszyt Przepisów
      </h1>
      <p class="mt-2 text-inkLight italic text-sm sm:text-base max-w-xl mx-auto">
        Spisane z serca i przekazywane z pokolenia na pokolenie — najlepsze obiady, ciasta i sekrety z naszej kuchni.
      </p>

      <!-- Pasek akcji: wyszukiwarka + przycisk dodawania -->
      <div class="mt-6 flex flex-col sm:flex-row items-stretch sm:items-center justify-center gap-3 max-w-2xl mx-auto">
        <div class="relative flex-1">
          <svg class="w-5 h-5 text-inkLight absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z" />
          </svg>
          <input
            id="searchInput"
            type="text"
            placeholder="Szukaj po nazwie lub składniku..."
            class="w-full pl-11 pr-4 py-3 rounded-xl bg-white/90 border border-wheat text-ink placeholder:text-inkLight/70 focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta shadow-sm transition"
          />
        </div>
        <button
          id="openAddModalBtn"
          class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-terracotta hover:bg-terracottaDark text-paper font-medium shadow-md hover:shadow-lg transition transform active:scale-95 whitespace-nowrap cursor-pointer"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
          </svg>
          <span>Dodaj nowy przepis</span>
        </button>
      </div>

      <!-- Status zapisu / połączenia -->
      <div id="syncStatus" class="mt-3 text-xs text-inkLight/80 flex items-center justify-center gap-1.5">
        <span class="w-2 h-2 rounded-full bg-amber-500 animate-pulse" id="syncDot"></span>
        <span id="syncText">Otwieranie zeszytu...</span>
      </div>
    </header>

    <!-- Filtry kategorii -->
    <nav class="mb-8 no-print" aria-label="Kategorie przepisów">
      <div id="categoryFilters" class="flex flex-wrap items-center justify-center gap-2">
        <!-- Generowane dynamicznie w JS -->
      </div>
    </nav>

    <!-- Siatka kart przepisów -->
    <main id="recipesContainer" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-7 pb-12 no-print">
      <!-- Ładowanie -->
    </main>

    <!-- Stan pusty / brak wyników wyszukiwania -->
    <div id="emptyState" class="hidden text-center py-14 px-6 max-w-lg mx-auto bg-white/75 rounded-2xl border border-dashed border-wheat shadow-sm no-print">
      <div class="text-5xl mb-3">📖</div>
      <h2 id="emptyStateTitle" class="font-hand text-3xl text-ink font-bold mb-2">Jeszcze nie ma tu takiego przepisu</h2>
      <p id="emptyStateDesc" class="text-inkLight text-sm sm:text-base mb-6">
        Zapisz swój pierwszy rodzinny smak lub spróbuj wpisać inną frazę w wyszukiwarce.
      </p>
      <div class="flex flex-wrap justify-center gap-3">
        <button
          id="emptyAddBtn"
          class="px-5 py-2.5 rounded-xl bg-terracotta hover:bg-terracottaDark text-paper text-sm font-medium shadow transition cursor-pointer"
        >
          + Dopisz przepis do zeszytu
        </button>
        <button
          id="seedDemoBtn"
          class="px-5 py-2.5 rounded-xl bg-sageLight hover:bg-sage/20 text-sage border border-sage/30 text-sm font-medium transition cursor-pointer"
        >
          Wstaw 3 przykładowe przepisy
        </button>
      </div>
    </div>

    <!-- Stopka -->
    <footer class="mt-4 pt-6 border-t border-dashed border-wheat text-center text-xs sm:text-sm text-inkLight/80 no-print">
      <p class="font-hand text-xl text-inkLight">„Najlepsze przepisy to te zapisane na poplamionych mąką kartkach.”</p>
    </footer>
  </div>

  <!-- =========================================================
       MODAL 1: SZCZEGÓŁY PRZEPISU (widok do gotowania)
       ========================================================= -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-ink/50 backdrop-blur-xs">
    <div class="relative w-full max-w-3xl max-h-[92vh] overflow-y-auto bg-paper rounded-2xl border border-wheat shadow-modal animate-fade-in">
      <!-- Górny pasek z akcjami -->
      <div class="sticky top-0 z-10 flex items-center justify-between px-5 sm:px-7 py-3.5 bg-paperDark/95 backdrop-blur border-b border-wheat no-print">
        <span id="detailCategoryBadge" class="px-3 py-1 rounded-full text-xs font-medium bg-sageLight text-sage border border-sage/20">
          Kategoria
        </span>
        <div class="flex items-center gap-1.5 sm:gap-2">
          <button id="printRecipeBtn" title="Drukuj przepis" class="p-2 rounded-lg text-inkLight hover:text-ink hover:bg-wheat/50 transition cursor-pointer">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M6 9V2h12v7M6 18H4a2 2 0 01-2-2v-5a2 2 0 012-2h16a2 2 0 012 2v5a2 2 0 01-2 2h-2M6 14h12v8H6v-8z" />
            </svg>
          </button>
          <button id="editRecipeBtn" title="Edytuj przepis" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-sm text-ink bg-white/80 border border-wheat hover:bg-wheat/40 transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
            </svg>
            <span class="hidden sm:inline">Edytuj</span>
          </button>
          <button id="deleteRecipeBtn" title="Usuń przepis" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-sm text-red-700 bg-red-50 border border-red-200 hover:bg-red-100 transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
            </svg>
            <span class="hidden sm:inline">Usuń</span>
          </button>
          <button id="closeDetailBtn" title="Zamknij" class="p-2 ml-1 rounded-lg text-inkLight hover:text-ink hover:bg-wheat/50 transition cursor-pointer">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Treść przepisu -->
      <div class="p-5 sm:p-8">
        <div class="text-center pb-5 mb-6 border-b border-dashed border-wheat">
          <h2 id="detailTitle" class="font-hand text-4xl sm:text-5xl font-bold text-ink leading-tight"></h2>
          <p id="detailAuthor" class="mt-2 text-sm sm:text-base italic text-terracotta"></p>
          <div class="mt-4 flex flex-wrap items-center justify-center gap-4 text-sm text-inkLight">
            <span id="detailTime" class="inline-flex items-center gap-1.5 bg-paperDark/70 px-3 py-1 rounded-full">
              ⏱️ —
            </span>
            <span id="detailServings" class="inline-flex items-center gap-1.5 bg-paperDark/70 px-3 py-1 rounded-full">
              🍽️ —
            </span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-12 gap-7">
          <!-- Składniki z checkboxami -->
          <div class="md:col-span-5 bg-white/80 rounded-xl p-5 border border-wheat/80 self-start">
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-hand text-3xl text-ink font-bold">Składniki</h3>
              <span class="text-[11px] text-inkLight/80 no-print">Kliknij, by odhaczyć</span>
            </div>
            <ul id="detailIngredients" class="space-y-2.5 text-sm sm:text-[15px]">
              <!-- Generowane w JS -->
            </ul>
          </div>

          <!-- Sposób przygotowania -->
          <div class="md:col-span-7">
            <h3 class="font-hand text-3xl text-ink font-bold mb-3">Sposób przygotowania</h3>
            <div id="detailSteps" class="space-y-3 text-sm sm:text-[15px] leading-relaxed text-ink">
              <!-- Generowane w JS -->
            </div>

            <!-- Notatka / Wskazówka rodzinna -->
            <div id="detailNoteWrapper" class="mt-6 p-4 rounded-xl bg-amber-50/90 border-l-4 border-terracotta shadow-xs">
              <p class="font-hand text-xl font-bold text-terracotta mb-1">💡 Notatka rodzinna / Sekretny sposób</p>
              <p id="detailNote" class="text-sm italic text-ink/90 leading-relaxed"></p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- =========================================================
       MODAL 2: FORMULARZ DODAWANIA / EDYCJI PRZEPISU
       ========================================================= -->
  <div id="formModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-ink/50 backdrop-blur-xs">
    <div class="relative w-full max-w-2xl max-h-[92vh] overflow-y-auto bg-paper rounded-2xl border border-wheat shadow-modal animate-fade-in">
      <div class="sticky top-0 z-10 flex items-center justify-between px-5 sm:px-7 py-4 bg-paperDark/95 backdrop-blur border-b border-wheat">
        <h2 id="formModalTitle" class="font-hand text-3xl sm:text-4xl font-bold text-ink">Nowy wpis w zeszycie</h2>
        <button id="closeFormBtn" class="p-2 rounded-lg text-inkLight hover:text-ink hover:bg-wheat/50 transition cursor-pointer">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <form id="recipeForm" class="p-5 sm:p-7 space-y-5">
        <input type="hidden" id="recipeId" />

        <div>
          <label for="inputTitle" class="block text-sm font-semibold text-ink mb-1.5">Tytuł przepisu *</label>
          <input
            id="inputTitle"
            type="text"
            required
            placeholder="np. Szarlotka Babci Zosi na kruchym cieście"
            class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink"
          />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label for="inputAuthor" class="block text-sm font-semibold text-ink mb-1.5">Autor / Od kogo</label>
            <input
              id="inputAuthor"
              type="text"
              placeholder="np. Babcia Zosia, Mama, Ciocia Halina"
              class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink"
            />
          </div>
          <div>
            <label for="inputCategory" class="block text-sm font-semibold text-ink mb-1.5">Kategoria *</label>
            <select
              id="inputCategory"
              required
              class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink"
            >
              <option value="Obiady">Obiady</option>
              <option value="Zupy">Zupy</option>
              <option value="Wypieki i Desery">Wypieki i Desery</option>
              <option value="Przetwory">Przetwory</option>
              <option value="Święta">Święta</option>
              <option value="Inne">Inne</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label for="inputTime" class="block text-sm font-semibold text-ink mb-1.5">Czas przygotowania</label>
            <input
              id="inputTime"
              type="text"
              placeholder="np. 1 godz. 15 min"
              class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink"
            />
          </div>
          <div>
            <label for="inputServings" class="block text-sm font-semibold text-ink mb-1.5">Liczba porcji</label>
            <input
              id="inputServings"
              type="text"
              placeholder="np. 4–6 porcji lub duża blacha"
              class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink"
            />
          </div>
        </div>

        <div>
          <label for="inputIngredients" class="block text-sm font-semibold text-ink mb-1">Składniki (jeden w linii) *</label>
          <p class="text-xs text-inkLight mb-1.5">Każdy składnik wpisz w nowej linii, żeby potem wygodnie odhaczać je podczas gotowania.</p>
          <textarea
            id="inputIngredients"
            rows="5"
            required
            placeholder="500 g mąki pszennej&#10;250 g zimnego masła&#10;1 szklanka cukru&#10;2 jajka..."
            class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink resize-y"
          ></textarea>
        </div>

        <div>
          <label for="inputSteps" class="block text-sm font-semibold text-ink mb-1">Sposób przygotowania *</label>
          <p class="text-xs text-inkLight mb-1.5">Każdy krok możesz oddzielić enterem.</p>
          <textarea
            id="inputSteps"
            rows="6"
            required
            placeholder="1. Mąkę przesiej na stolnicę i posiekaj z zimnym masłem...&#10;2. Dodaj żółtka i szybko zagnieć ciasto..."
            class="w-full px-4 py-2.5 rounded-xl bg-white border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink resize-y"
          ></textarea>
        </div>

        <div>
          <label for="inputNote" class="block text-sm font-semibold text-ink mb-1.5">Notatka / Wskazówka rodzinna</label>
          <textarea
            id="inputNote"
            rows="2"
            placeholder="np. Sekretny składnik to szczypta cynamonu i łyżka kwaśnej śmietany..."
            class="w-full px-4 py-2.5 rounded-xl bg-amber-50/70 border border-wheat focus:outline-none focus:ring-2 focus:ring-terracotta/40 focus:border-terracotta text-ink resize-y"
          ></textarea>
        </div>

        <div class="pt-3 flex flex-col-reverse sm:flex-row items-stretch sm:items-center justify-end gap-3 border-t border-dashed border-wheat">
          <button
            type="button"
            id="cancelFormBtn"
            class="px-5 py-2.5 rounded-xl bg-white border border-wheat text-inkLight hover:text-ink hover:bg-wheat/30 font-medium transition cursor-pointer"
          >
            Anuluj
          </button>
          <button
            type="submit"
            id="saveRecipeBtn"
            class="px-6 py-2.5 rounded-xl bg-terracotta hover:bg-terracottaDark text-paper font-medium shadow-md transition cursor-pointer"
          >
            Zapisz w zeszycie
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- =========================================================
       MODAL 3: POTWIERDZENIE USUNIĘCIA (zamiast confirm())
       ========================================================= -->
  <div id="confirmDeleteModal" class="fixed inset-0 z-[60] hidden items-center justify-center p-4 bg-ink/55 backdrop-blur-xs">
    <div class="w-full max-w-md bg-paper rounded-2xl border border-wheat shadow-modal p-6 text-center animate-fade-in">
      <div class="text-4xl mb-2">🗑️</div>
      <h3 class="font-hand text-3xl font-bold text-ink mb-2">Wyrwać tę kartkę z zeszytu?</h3>
      <p class="text-sm text-inkLight mb-6">
        Czy na pewno chcesz trwale usunąć przepis <strong id="deleteRecipeName" class="text-ink"></strong>? Tej operacji nie można cofnąć.
      </p>
      <div class="flex items-center justify-center gap-3">
        <button id="cancelDeleteBtn" class="px-5 py-2.5 rounded-xl bg-white border border-wheat text-ink hover:bg-wheat/30 text-sm font-medium transition cursor-pointer">
          Zostaw przepis
        </button>
        <button id="confirmDeleteBtn" class="px-5 py-2.5 rounded-xl bg-red-700 hover:bg-red-800 text-white text-sm font-medium shadow transition cursor-pointer">
          Tak, usuń
        </button>
      </div>
    </div>
  </div>

  <!-- Powiadomienie (Toast) -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[70] hidden px-5 py-3 rounded-xl bg-ink text-paper text-sm shadow-lg flex items-center gap-2 no-print">
    <span id="toastText"></span>
  </div>

  <!-- Firebase + Logika aplikacji -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, collection, addDoc, updateDoc, deleteDoc, doc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // Stałe i kategorie
    const CATEGORIES = ['Wszystkie', 'Obiady', 'Zupy', 'Wypieki i Desery', 'Przetwory', 'Święta', 'Inne'];

    // Przykładowe swojskie przepisy na start
    const DEMO_RECIPES = [
      {
        title: "Szarlotka Babci Zosi na kruchym cieście",
        author: "Babcia Zosia",
        category: "Wypieki i Desery",
        time: "1 godz. 15 min",
        servings: "Duża blacha (ok. 16 kawałków)",
        ingredients: [
          "500 g mąki pszennej",
          "250 g zimnego masła",
          "180 g cukru pudru",
          "4 żółtka",
          "2 łyżki gęstej kwaśnej śmietany 18%",
          "1,5 łyżeczki proszku do pieczenia",
          "2 kg kwaskowych jabłek (np. szara reneta lub antonówka)",
          "2 łyżeczki cynamonu",
          "3 łyżki cukru do jabłek (lub do smaku)",
          "2 łyżki bułki tartej do podsypania spodu"
        ],
        steps: "1. Mąkę przesiej na stolnicę z proszkiem do pieczenia i cukrem pudrem. Dodaj pokrojone zimne masło i posiekaj nożem do konsystencji drobnej kruszonki.\n2. Dodaj żółtka oraz kwaśną śmietanę, szybko zagnieć gładkie ciasto. Podziel je na dwie części (większą 2/3 na spód i mniejszą 1/3 na wierzch), owiń folią i włóż do lodówki na 30 minut.\n3. Jabłka obierz, usuń gniazda nasienne i zetrzyj na tarce o grubych oczkach (lub pokrój w drobną kostkę). Wymieszaj z cynamonem i cukrem.\n4. Formę wyłóż papierem do pieczenia. Większą część ciasta rozwałkuj na dnie, ponakłuwaj widelcem i oprósz bułką tartą, żeby ciasto nie namokło od soku.\n5. Wyłóż jabłka, a na wierzch zetrzyj na tarce resztę schłodzonego ciasta. Piecz w 180°C przez około 45–50 minut do ładnego zarumienienia.",
        note: "Sekret Babci Zosi: koniecznie dodaj odrobinę kwaśnej śmietany do ciasta — dzięki niej spód jest kruchy jeszcze na trzeci dzień, a przed podaniem oprósz ciasto cukrem pudrem."
      },
      {
        title: "Niedzielny Rosół z Kury i Wołowiny",
        author: "Mama",
        category: "Zupy",
        time: "3 godz. (powolne pyrkanie)",
        servings: "6–8 porcji",
        ingredients: [
          "1/2 kury zagrodowej lub 4 porcje rosołowe",
          "300 g szpondra wołowego z kością",
          "3 duże marchewki",
          "2 korzenie pietruszki",
          "1/2 małego selera",
          "1 kawałek pora (biała i jasnozielona część)",
          "1 średnia cebula",
          "2 ząbki czosnku",
          "2 liście laurowe, 4 ziarna ziela angielskiego, 6 ziaren czarnego pieprzu",
          "Pęczek natki pietruszki i gałązka lubczyku",
          "Sól do smaku"
        ],
        steps: "1. Mięso dokładnie umyj, włóż do dużego garnka i zalej zimną wodą (ok. 3,5–4 litry). Postaw na bardzo małym ogniu i powoli doprowadzaj do wrzenia.\n2. Gdy na powierzchni pojawią się szumowiny, delikatnie je zbierz łyżką cedzakową.\n3. Dodaj oczyszczone warzywa, przyprawy (liść laurowy, ziele, pieprz), czosnek i gałązkę lubczyku.\n4. Cebulę przekrój na pół i opal nad ogniem lub na suchej patelni aż będzie ciemnozłota, po czym wrzuć do garnka dla pięknego koloru.\n5. Gotuj na minimalnym ogniu bez przykrycia (rosół ma tylko delikatnie „mrugać”) przez około 2,5–3 godziny. Posól dopiero pod koniec gotowania i podawaj z domowym makaronem oraz świeżą natką pietruszki.",
        note: "Najważniejsza zasada: rosół nie może gwałtownie wrzeć, bo wtedy zmętnieje! Jeśli dodasz gałązkę lubczyku, cały dom będzie pachniał niedzielą."
      },
      {
        title: "Domowe Kopytka jak Puszki",
        author: "Ciocia Halina",
        category: "Obiady",
        time: "45 min",
        servings: "4 porcje",
        ingredients: [
          "1 kg ziemniaków mączystych (najlepiej z poprzedniego dnia)",
          "1 duże jajko",
          "ok. 1 szklanka mąki pszennej (plus trochę do podsypywania)",
          "1 łyżka mąki ziemniaczanej",
          "1/2 łyżeczki soli",
          "Do podania: masło z bułką tartą lub podsmażona cebulka ze skwarkami"
        ],
        steps: "1. Ugotowane, przestudzone ziemniaki przeciśnij przez praskę lub dokładnie zmiel w maszynce na gładką masę.\n2. Przełóż ziemniaki na stolnicę, uformuj z nich koło i podziel nożem na cztery równe części. Jedną ćwiartkę wyjmij i połóż na pozostałych, a w puste miejsce wsyp mąkę pszenną (do poziomu pozostałych ziemniaków) oraz łyżkę mąki ziemniaczanej.\n3. Wbij jajko, dodaj sól i bardzo szybko zagnieć miękkie, jednolite ciasto — nie wyrabiaj go zbyt długo, żeby nie zrobiło się twarde.\n4. Podziel ciasto na kawałki, formuj z nich wałeczki o grubości kciuka, lekko spłaszcz i krój nożem po skosie.\n5. Wrzucaj partiami do osolonego wrzątku. Gdy wypłyną na powierzchnię, gotuj jeszcze około 1–2 minuty i wyjmuj łyżką cedzakową.",
        note: "Patent z wyjmowaniem 1/4 ziemniaków sprawdza się zawsze — niezależnie od wielkości porcji, kopytka wychodzą mięciutkie i puszyste."
      }
    ];

    // Stan aplikacji
    let recipes = [];
    let activeCategory = 'Wszystkie';
    let searchQuery = '';
    let selectedRecipeId = null;
    let db = null;
    let auth = null;
    let currentUser = null;
    let appId = typeof __app_id !== 'undefined' ? __app_id : 'rodzinny-zeszyt-default';
    let isFirebaseReady = false;
    let unsubscribeSnapshot = null;

    // Elementy DOM
    const recipesContainer = document.getElementById('recipesContainer');
    const categoryFilters = document.getElementById('categoryFilters');
    const searchInput = document.getElementById('searchInput');
    const emptyState = document.getElementById('emptyState');
    const emptyStateTitle = document.getElementById('emptyStateTitle');
    const emptyStateDesc = document.getElementById('emptyStateDesc');
    const seedDemoBtn = document.getElementById('seedDemoBtn');
    const syncDot = document.getElementById('syncDot');
    const syncText = document.getElementById('syncText');

    // Modale
    const detailModal = document.getElementById('detailModal');
    const formModal = document.getElementById('formModal');
    const confirmDeleteModal = document.getElementById('confirmDeleteModal');
    const toast = document.getElementById('toast');
    const toastText = document.getElementById('toastText');

    // Pomocnicze funkcje UI
    function showToast(message) {
      toastText.textContent = message;
      toast.classList.remove('hidden');
      setTimeout(() => {
        toast.classList.add('hidden');
      }, 3200);
    }

    function setSyncStatus(mode, text) {
      syncText.textContent = text;
      syncDot.className = 'w-2 h-2 rounded-full ' + (
        mode === 'online' ? 'bg-sage' :
        mode === 'error' ? 'bg-red-500' : 'bg-amber-500 animate-pulse'
      );
    }

    function getCategoryEmoji(cat) {
      switch (cat) {
        case 'Obiady': return '🍲';
        case 'Zupy': return '🥣';
        case 'Wypieki i Desery': return '🥧';
        case 'Przetwory': return '🫙';
        case 'Święta': return '🎄';
        default: return '📝';
      }
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    // Renderowanie filtrów kategorii
    function renderCategoryFilters() {
      categoryFilters.innerHTML = CATEGORIES.map(cat => {
        const isActive = cat === activeCategory;
        const count = cat === 'Wszystkie'
          ? recipes.length
          : recipes.filter(r => r.category === cat).length;

        return `
          <button
            data-cat="${escapeHtml(cat)}"
            class="px-3.5 py-2 rounded-full text-xs sm:text-sm font-medium border transition cursor-pointer flex items-center gap-1.5 ${
              isActive
                ? 'bg-terracotta text-paper border-terracotta shadow-sm'
                : 'bg-white/80 text-inkLight border-wheat hover:border-terracotta/50 hover:text-ink'
            }"
          >
            ${cat !== 'Wszystkie' ? `<span>${getCategoryEmoji(cat)}</span>` : ''}
            <span>${escapeHtml(cat)}</span>
            <span class="text-[11px] opacity-75 ${isActive ? 'text-paper' : 'text-inkLight'}">(${count})</span>
          </button>
        `;
      }).join('');

      categoryFilters.querySelectorAll('button').forEach(btn => {
        btn.addEventListener('click', () => {
          activeCategory = btn.dataset.cat;
          renderCategoryFilters();
          renderRecipes();
        });
      });
    }

    // Renderowanie kart przepisów
    function renderRecipes() {
      const q = searchQuery.trim().toLowerCase();
      const filtered = recipes.filter(r => {
        const matchesCat = activeCategory === 'Wszystkie' || r.category === activeCategory;
        if (!matchesCat) return false;
        if (!q) return true;
        const inTitle = (r.title || '').toLowerCase().includes(q);
        const inAuthor = (r.author || '').toLowerCase().includes(q);
        const inIngredients = Array.isArray(r.ingredients)
          ? r.ingredients.some(i => i.toLowerCase().includes(q))
          : false;
        return inTitle || inAuthor || inIngredients;
      });

      if (filtered.length === 0) {
        recipesContainer.classList.add('hidden');
        emptyState.classList.remove('hidden');
        if (recipes.length === 0) {
          emptyStateTitle.textContent = 'Nasz zeszyt czeka na pierwsze przepisy';
          emptyStateDesc.textContent = 'Dodaj ulubione danie rodzinne albo wstaw 3 przykładowe swojskie przepisy na dobry początek.';
          seedDemoBtn.classList.remove('hidden');
        } else {
          emptyStateTitle.textContent = 'Nie znaleziono pasującego przepisu';
          emptyStateDesc.textContent = 'Spróbuj wybrać inną kategorię lub wpisać inną nazwę składnika.';
          seedDemoBtn.classList.add('hidden');
        }
        return;
      }

      emptyState.classList.add('hidden');
      recipesContainer.classList.remove('hidden');

      recipesContainer.innerHTML = filtered.map((recipe, idx) => {
        const ingCount = Array.isArray(recipe.ingredients) ? recipe.ingredients.length : 0;
        const previewNote = recipe.note ? recipe.note : (recipe.steps || '').split('\n')[0];
        const rotationClass = idx % 3 === 0 ? '-rotate-[0.4deg]' : idx % 3 === 1 ? 'rotate-[0.5deg]' : '-rotate-[0.2deg]';

        return `
          <article
            data-id="${escapeHtml(recipe.id)}"
            class="recipe-card group relative bg-white/95 rounded-xl p-5 pt-7 border border-wheat shadow-card hover:shadow-cardHover hover:-translate-y-1 transition-all duration-200 cursor-pointer flex flex-col justify-between ${rotationClass} hover:rotate-0 animate-fade-in"
          >
            <div class="washi-tape"></div>

            <div>
              <div class="flex items-center justify-between gap-2 mb-2.5">
                <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-medium bg-sageLight text-sage border border-sage/20">
                  <span>${getCategoryEmoji(recipe.category)}</span>
                  <span>${escapeHtml(recipe.category || 'Inne')}</span>
                </span>
                ${recipe.time ? `<span class="text-xs text-inkLight">⏱️ ${escapeHtml(recipe.time)}</span>` : ''}
              </div>

              <h3 class="font-hand text-3xl font-bold text-ink leading-snug group-hover:text-terracotta transition">
                ${escapeHtml(recipe.title)}
              </h3>

              ${recipe.author ? `
                <p class="text-xs italic text-terracotta/90 mt-1">od: ${escapeHtml(recipe.author)}</p>
              ` : ''}

              <p class="mt-3 text-sm text-inkLight line-clamp-2 leading-relaxed">
                ${escapeHtml(previewNote)}
              </p>
            </div>

            <div class="mt-5 pt-3 border-t border-dashed border-wheat flex items-center justify-between text-xs text-inkLight">
              <span>${ingCount} ${ingCount === 1 ? 'składnik' : ingCount >= 2 && ingCount <= 4 ? 'składniki' : 'składników'}</span>
              <span class="font-medium text-terracotta group-hover:underline">Otwórz przepis →</span>
            </div>
          </article>
        `;
      }).join('');

      recipesContainer.querySelectorAll('.recipe-card').forEach(card => {
        card.addEventListener('click', () => openDetailModal(card.dataset.id));
      });
    }

    // Otwieranie widoku szczegółowego przepisu
    function openDetailModal(id) {
      const recipe = recipes.find(r => r.id === id);
      if (!recipe) return;
      selectedRecipeId = id;

      document.getElementById('detailCategoryBadge').textContent = `${getCategoryEmoji(recipe.category)} ${recipe.category || 'Inne'}`;
      document.getElementById('detailTitle').textContent = recipe.title;
      const authorEl = document.getElementById('detailAuthor');
      if (recipe.author) {
        authorEl.textContent = `Przepis od: ${recipe.author}`;
        authorEl.classList.remove('hidden');
      } else {
        authorEl.classList.add('hidden');
      }

      document.getElementById('detailTime').textContent = `⏱️ ${recipe.time || 'Nie podano czasu'}`;
      document.getElementById('detailServings').textContent = `🍽️ ${recipe.servings || 'Nie podano porcji'}`;

      // Składniki z możliwością odhaczania
      const ingList = document.getElementById('detailIngredients');
      const ingredients = Array.isArray(recipe.ingredients) ? recipe.ingredients : [];
      ingList.innerHTML = ingredients.map((item, idx) => `
        <li class="flex items-start gap-2.5 group cursor-pointer select-none">
          <input
            type="checkbox"
            id="ing-check-${idx}"
            class="mt-1 w-4 h-4 rounded accent-sage cursor-pointer shrink-0"
          />
          <label for="ing-check-${idx}" class="text-ink cursor-pointer leading-snug transition">
            ${escapeHtml(item)}
          </label>
        </li>
      `).join('');

      ingList.querySelectorAll('input[type="checkbox"]').forEach(cb => {
        cb.addEventListener('change', (e) => {
          const label = e.target.nextElementSibling;
          label.classList.toggle('ingredient-checked', e.target.checked);
        });
      });

      // Kroki przygotowania
      const stepsContainer = document.getElementById('detailSteps');
      const steps = (recipe.steps || '').split('\n').map(s => s.trim()).filter(Boolean);
      stepsContainer.innerHTML = steps.map(step => `
        <p class="pb-2 border-b border-dotted border-wheat/70 last:border-b-0">${escapeHtml(step)}</p>
      `).join('');

      // Notatka rodzinna
      const noteWrapper = document.getElementById('detailNoteWrapper');
      if (recipe.note && recipe.note.trim()) {
        document.getElementById('detailNote').textContent = recipe.note;
        noteWrapper.classList.remove('hidden');
      } else {
        noteWrapper.classList.add('hidden');
      }

      detailModal.classList.remove('hidden');
      detailModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeDetailModal() {
      detailModal.classList.add('hidden');
      detailModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Otwieranie formularza dodawania / edycji
    function openFormModal(recipe = null) {
      const formTitle = document.getElementById('formModalTitle');
      const idInput = document.getElementById('recipeId');
      const titleInput = document.getElementById('inputTitle');
      const authorInput = document.getElementById('inputAuthor');
      const catInput = document.getElementById('inputCategory');
      const timeInput = document.getElementById('inputTime');
      const servingsInput = document.getElementById('inputServings');
      const ingInput = document.getElementById('inputIngredients');
      const stepsInput = document.getElementById('inputSteps');
      const noteInput = document.getElementById('inputNote');

      if (recipe) {
        formTitle.textContent = 'Edytuj przepis';
        idInput.value = recipe.id;
        titleInput.value = recipe.title || '';
        authorInput.value = recipe.author || '';
        catInput.value = recipe.category || 'Obiady';
        timeInput.value = recipe.time || '';
        servingsInput.value = recipe.servings || '';
        ingInput.value = Array.isArray(recipe.ingredients) ? recipe.ingredients.join('\n') : '';
        stepsInput.value = recipe.steps || '';
        noteInput.value = recipe.note || '';
      } else {
        formTitle.textContent = 'Nowy wpis w zeszycie';
        document.getElementById('recipeForm').reset();
        idInput.value = '';
      }

      formModal.classList.remove('hidden');
      formModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
      setTimeout(() => titleInput.focus(), 100);
    }

    function closeFormModal() {
      formModal.classList.add('hidden');
      formModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Referencja do kolekcji w Firestore
    function getRecipesCollectionRef() {
      return collection(db, 'artifacts', appId, 'public', 'data', 'family_recipes');
    }

    // Zapisywanie (dodawanie lub edycja)
    async function saveRecipe(event) {
      event.preventDefault();
      if (!currentUser && isFirebaseReady) {
        showToast('Poczekaj chwilę na połączenie z zeszytem...');
        return;
      }

      const id = document.getElementById('recipeId').value.trim();
      const title = document.getElementById('inputTitle').value.trim();
      const author = document.getElementById('inputAuthor').value.trim();
      const category = document.getElementById('inputCategory').value;
      const time = document.getElementById('inputTime').value.trim();
      const servings = document.getElementById('inputServings').value.trim();
      const ingredientsRaw = document.getElementById('inputIngredients').value;
      const ingredients = ingredientsRaw.split('\n').map(s => s.trim()).filter(Boolean);
      const steps = document.getElementById('inputSteps').value.trim();
      const note = document.getElementById('inputNote').value.trim();

      if (!title || ingredients.length === 0 || !steps) {
        showToast('Uzupełnij tytuł, składniki oraz sposób przygotowania.');
        return;
      }

      const recipeData = {
        title,
        author,
        category,
        time,
        servings,
        ingredients,
        steps,
        note,
        updatedAt: Date.now()
      };

      const saveBtn = document.getElementById('saveRecipeBtn');
      saveBtn.disabled = true;
      saveBtn.textContent = 'Zapisywanie...';

      try {
        if (isFirebaseReady && db) {
          if (id) {
            await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'family_recipes', id), recipeData);
            showToast('Przepis został zaktualizowany!');
          } else {
            recipeData.createdAt = Date.now();
            await addDoc(getRecipesCollectionRef(), recipeData);
            showToast('Dodano nowy przepis do zeszytu!');
          }
        } else {
          // Tryb zapasowy w pamięci, gdyby środowisko nie miało konfiguracji bazy
          if (id) {
            const idx = recipes.findIndex(r => r.id === id);
            if (idx !== -1) recipes[idx] = { ...recipes[idx], ...recipeData };
            showToast('Przepis zaktualizowany (tryb lokalny).');
          } else {
            recipes.unshift({ id: 'local-' + Date.now(), ...recipeData, createdAt: Date.now() });
            showToast('Dodano przepis (tryb lokalny).');
          }
          renderCategoryFilters();
          renderRecipes();
        }

        closeFormModal();
        if (id && !detailModal.classList.contains('hidden')) {
          setTimeout(() => openDetailModal(id), 150);
        }
      } catch (err) {
        console.error('Błąd zapisu:', err);
        showToast('Nie udało się zapisać przepisu. Spróbuj ponownie.');
      } finally {
        saveBtn.disabled = false;
        saveBtn.textContent = 'Zapisz w zeszycie';
      }
    }

    // Usuwanie przepisu
    async function deleteSelectedRecipe() {
      if (!selectedRecipeId) return;
      try {
        if (isFirebaseReady && db) {
          await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'family_recipes', selectedRecipeId));
        } else {
          recipes = recipes.filter(r => r.id !== selectedRecipeId);
          renderCategoryFilters();
          renderRecipes();
        }
        confirmDeleteModal.classList.add('hidden');
        confirmDeleteModal.classList.remove('flex');
        closeDetailModal();
        selectedRecipeId = null;
        showToast('Kartka została usunięta z zeszytu.');
      } catch (err) {
        console.error('Błąd usuwania:', err);
        showToast('Nie udało się usunąć przepisu.');
      }
    }

    // Wstawianie przykładowych przepisów
    async function seedDemoRecipes() {
      try {
        if (isFirebaseReady && db && currentUser) {
          const colRef = getRecipesCollectionRef();
          for (const item of DEMO_RECIPES) {
            await addDoc(colRef, { ...item, createdAt: Date.now(), updatedAt: Date.now() });
          }
          showToast('Wstawiono 3 domowe przepisy na start!');
        } else {
          recipes = DEMO_RECIPES.map((r, i) => ({ id: 'demo-' + i, ...r, createdAt: Date.now() }));
          renderCategoryFilters();
          renderRecipes();
          showToast('Wstawiono 3 przykładowe przepisy.');
        }
      } catch (err) {
        console.error('Błąd wstawiania przykładowych przepisów:', err);
        showToast('Nie udało się wstawić przykładowych przepisów.');
      }
    }

    // Podpięcie zdarzeń
    document.getElementById('openAddModalBtn').addEventListener('click', () => openFormModal());
    document.getElementById('emptyAddBtn').addEventListener('click', () => openFormModal());
    seedDemoBtn.addEventListener('click', seedDemoRecipes);

    document.getElementById('closeDetailBtn').addEventListener('click', closeDetailModal);
    document.getElementById('closeFormBtn').addEventListener('click', closeFormModal);
    document.getElementById('cancelFormBtn').addEventListener('click', closeFormModal);
    document.getElementById('recipeForm').addEventListener('submit', saveRecipe);

    document.getElementById('editRecipeBtn').addEventListener('click', () => {
      const recipe = recipes.find(r => r.id === selectedRecipeId);
      if (recipe) openFormModal(recipe);
    });

    document.getElementById('deleteRecipeBtn').addEventListener('click', () => {
      const recipe = recipes.find(r => r.id === selectedRecipeId);
      if (!recipe) return;
      document.getElementById('deleteRecipeName').textContent = `„${recipe.title}”`;
      confirmDeleteModal.classList.remove('hidden');
      confirmDeleteModal.classList.add('flex');
    });

    document.getElementById('cancelDeleteBtn').addEventListener('click', () => {
      confirmDeleteModal.classList.add('hidden');
      confirmDeleteModal.classList.remove('flex');
    });
    document.getElementById('confirmDeleteBtn').addEventListener('click', deleteSelectedRecipe);

    document.getElementById('printRecipeBtn').addEventListener('click', () => window.print());

    searchInput.addEventListener('input', (e) => {
      searchQuery = e.target.value;
      renderRecipes();
    });

    // Zamykanie modali kliknięciem w tło lub ESC
    [detailModal, formModal, confirmDeleteModal].forEach(modal => {
      modal.addEventListener('click', (e) => {
        if (e.target === modal) {
          if (modal === detailModal) closeDetailModal();
          if (modal === formModal) closeFormModal();
          if (modal === confirmDeleteModal) {
            modal.classList.add('hidden');
            modal.classList.remove('flex');
          }
        }
      });
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (!confirmDeleteModal.classList.contains('hidden')) {
          confirmDeleteModal.classList.add('hidden');
          confirmDeleteModal.classList.remove('flex');
        } else if (!formModal.classList.contains('hidden')) {
          closeFormModal();
        } else if (!detailModal.classList.contains('hidden')) {
          closeDetailModal();
        }
      }
    });

    // Inicjalizacja bazy danych Firebase
    async function initApp() {
      renderCategoryFilters();
      try {
        if (typeof __firebase_config === 'undefined' || !__firebase_config) {
          throw new Error('Brak konfiguracji chmury — uruchamiam tryb podglądu.');
        }

        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);
        isFirebaseReady = true;

        // Najpierw logowanie (wymagane przed zapytaniami)
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        onAuthStateChanged(auth, (user) => {
          if (!user) return;
          currentUser = user;
          setSyncStatus('online', 'Zeszyt zapisuje się automatycznie');

          if (unsubscribeSnapshot) unsubscribeSnapshot();
          unsubscribeSnapshot = onSnapshot(
            getRecipesCollectionRef(),
            (snapshot) => {
              const items = [];
              snapshot.forEach((docSnap) => {
                items.push({ id: docSnap.id, ...docSnap.data() });
              });
              // Sortowanie w pamięci (najnowsze na górze)
              items.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
              recipes = items;
              renderCategoryFilters();
              renderRecipes();
            },
            (error) => {
              console.error('Błąd odczytu z bazy:', error);
              setSyncStatus('error', 'Problem z połączeniem z zeszytem');
            }
          );
        });
      } catch (err) {
        console.warn(err.message);
        isFirebaseReady = false;
        setSyncStatus('online', 'Podgląd lokalny z przykładowymi przepisami');
        recipes = DEMO_RECIPES.map((r, i) => ({ id: 'demo-' + i, ...r, createdAt: Date.now() - i * 1000 }));
        renderCategoryFilters();
        renderRecipes();
      }
    }

    initApp();
  </script>
</body>
</html>
