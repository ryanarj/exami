<script lang="ts">
  let activeGrade = 1;
  const grades = [1, 2, 3, 4, 5, 6];

  function getOrdinalGrade(grade: number): string {
    const suffixes = ['th', 'st', 'nd', 'rd'];
    const v = grade % 100;
    return grade + (suffixes[(v - 20) % 10] || suffixes[v] || suffixes[0]);
  }
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
  <!-- Header -->
  <header class="header">
    <div class="header-content">
      <div class="flex justify-between items-center py-6">
        <div class="flex items-center">
          <h1 class="text-3xl font-bold gradient-text">Exami</h1>
          <span class="ml-2 text-lg text-gray-600">Learning Platform</span>
        </div>
        <div class="text-sm text-gray-500">
          1st-6th Grades
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
    <!-- Welcome Section -->
    <div class="text-center mb-8 fade-in">
      <h2 class="text-4xl font-bold text-gray-800 mb-4">
        Welcome to <span class="gradient-text">Exami</span>
      </h2>
      <p class="text-xl text-gray-600 max-w-3xl mx-auto">
        Your comprehensive learning platform for 1st to 6th grades. 
        Explore interactive lessons in Math, Science, and Grammar designed to make learning fun and engaging.
      </p>
    </div>

    <!-- Grade Navigation Tabs -->
    <div class="card mb-8 slide-up">
      <div class="border-b border-gray-200">
        <nav class="nav-tabs" aria-label="Grade tabs">
          {#each grades as grade}
            <button
              class="nav-tab {activeGrade === grade ? 'active' : ''}"
              on:click={() => activeGrade = grade}
            >
              {getOrdinalGrade(grade)} Grade
            </button>
          {/each}
        </nav>
      </div>

      <!-- Grade Content -->
      <div class="p-6">
        {#if activeGrade === 1}
          <div class="text-center fade-in">
            <div class="card p-8 max-w-2xl mx-auto">
              <h2 class="text-3xl font-bold text-gray-800 mb-4">1st Grade Learning Hub</h2>
              <p class="text-gray-600 mb-8 text-lg">
                Welcome to 1st Grade! Explore interactive lessons in Math, Science, and Grammar designed specifically for first graders.
              </p>
              
              <!-- Subject Cards -->
              <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <!-- Math Card -->
                <div class="subject-card math">
                  <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">📐</span>
                    <h3 class="text-xl font-semibold text-blue-800">Math</h3>
                  </div>
                  <div class="description-box math">
                    <p class="text-blue-700">Learn numbers, counting, and basic operations</p>
                  </div>
                  <ul class="text-sm text-blue-600 space-y-1">
                    <li>• Numbers 1-20</li>
                    <li>• Addition & Subtraction</li>
                    <li>• Shapes & Patterns</li>
                  </ul>
                </div>

                <!-- Science Card -->
                <div class="subject-card science">
                  <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🔬</span>
                    <h3 class="text-xl font-semibold text-green-800">Science</h3>
                  </div>
                  <div class="description-box science">
                    <p class="text-green-700">Explore the world around you</p>
                  </div>
                  <ul class="text-sm text-green-600 space-y-1">
                    <li>• Living Things</li>
                    <li>• Weather & Seasons</li>
                    <li>• Simple Machines</li>
                  </ul>
                </div>

                <!-- Grammar Card -->
                <div class="subject-card grammar">
                  <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">📝</span>
                    <h3 class="text-xl font-semibold text-purple-800">Grammar</h3>
                  </div>
                  <div class="description-box grammar">
                    <p class="text-purple-700">Build strong language skills</p>
                  </div>
                  <ul class="text-sm text-purple-600 space-y-1">
                    <li>• Letters & Sounds</li>
                    <li>• Simple Sentences</li>
                    <li>• Basic Punctuation</li>
                  </ul>
                </div>
              </div>

              <a 
                href="/grade1" 
                class="btn-primary btn-large"
              >
                Start Learning 1st Grade
              </a>
            </div>
          </div>
        {:else}
          <div class="text-center py-12 fade-in">
            <div class="card p-8 max-w-md mx-auto">
              <h3 class="text-xl font-semibold text-gray-600 mb-2">{getOrdinalGrade(activeGrade)} Grade Coming Soon!</h3>
              <p class="text-gray-500 mb-4">We're working hard to bring you amazing content for {getOrdinalGrade(activeGrade)} Grade.</p>
              <div class="loading h-4 w-32 mx-auto rounded"></div>
            </div>
          </div>
        {/if}
      </div>
    </div>
  </main>
</div>
