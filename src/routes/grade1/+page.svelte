<script lang="ts">
  let activeSubject = 'math';
  const subjects = [
    { id: 'math', name: 'Math', icon: '📐', color: 'blue' },
    { id: 'science', name: 'Science', icon: '🔬', color: 'green' },
    { id: 'grammar', name: 'Grammar', icon: '📝', color: 'purple' }
  ];

  const mathTopics = [
    { title: 'Numbers 1-20', description: 'Learn to count and recognize numbers', completed: false, link: '/grade1/math/numbers-1-20' },
    { title: 'Addition', description: 'Add numbers up to 20', completed: false, link: '/grade1/math/addition' },
    { title: 'Subtraction', description: 'Subtract numbers up to 20', completed: false, link: '/grade1/math/subtraction' },
    { title: 'Shapes', description: 'Identify basic shapes', completed: false, link: '/grade1/math/shapes' },
    { title: 'Patterns', description: 'Recognize and create patterns', completed: false, link: '#' }
  ];

  const scienceTopics = [
    { title: 'Living Things', description: 'Learn about plants and animals', completed: false },
    { title: 'Weather', description: 'Understand different weather conditions', completed: false },
    { title: 'Seasons', description: 'Learn about the four seasons', completed: false },
    { title: 'Simple Machines', description: 'Discover basic machines around us', completed: false },
    { title: 'Senses', description: 'Explore our five senses', completed: false }
  ];

  const grammarTopics = [
    { title: 'Letters & Sounds', description: 'Learn alphabet and phonics', completed: false },
    { title: 'Simple Sentences', description: 'Build basic sentences', completed: false },
    { title: 'Nouns', description: 'Identify people, places, and things', completed: false },
    { title: 'Verbs', description: 'Learn action words', completed: false },
    { title: 'Punctuation', description: 'Use periods and question marks', completed: false }
  ];

  function getTopics() {
    switch (activeSubject) {
      case 'math': return mathTopics;
      case 'science': return scienceTopics;
      case 'grammar': return grammarTopics;
      default: return mathTopics;
    }
  }

  function getSubjectColor() {
    const subject = subjects.find(s => s.id === activeSubject);
    return subject?.color || 'blue';
  }
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
  <!-- Header -->
  <header class="header">
    <div class="header-content">
      <div class="flex justify-between items-center py-6">
        <div class="flex items-center">
          <a href="/" class="text-3xl font-bold gradient-text hover:text-indigo-700 transition-colors">Exami</a>
          <span class="ml-2 text-lg text-gray-600">Learning Platform</span>
        </div>
        <div class="text-sm text-gray-500">
          1st Grade
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
    <!-- Page Header -->
    <div class="mb-8 fade-in">
      <h1 class="text-4xl font-bold text-gray-800 mb-2">1st Grade Learning Hub</h1>
      <p class="text-xl text-gray-600">Choose a subject to start learning!</p>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-4 gap-6">
      <!-- Sidebar -->
      <div class="lg:col-span-1">
        <div class="sidebar">
          <h3 class="text-lg font-semibold text-gray-800 mb-4">Subjects</h3>
          <nav class="sidebar-nav">
            {#each subjects as subject}
              <button
                class="sidebar-item {activeSubject === subject.id ? 'active' : ''}"
                on:click={() => activeSubject = subject.id}
              >
                <span class="mr-2">{subject.icon}</span>
                {subject.name}
              </button>
            {/each}
          </nav>
        </div>
      </div>

      <!-- Main Content Area -->
      <div class="lg:col-span-3">
        <div class="card p-6 slide-up">
          <!-- Subject Header -->
          <div class="flex items-center mb-6">
            <span class="text-3xl mr-4">{subjects.find(s => s.id === activeSubject)?.icon}</span>
            <div>
              <h2 class="text-2xl font-bold text-gray-800">{subjects.find(s => s.id === activeSubject)?.name}</h2>
              <p class="text-gray-600">1st Grade {subjects.find(s => s.id === activeSubject)?.name} Lessons</p>
            </div>
          </div>

          <!-- Subject Description -->
          <div class="mb-8">
            {#if activeSubject === 'math'}
              <div class="description-box math">
                <p class="text-gray-700">Welcome to 1st Grade Math! Here you'll learn fundamental mathematical concepts including numbers, basic operations, shapes, and patterns. Each lesson builds upon the previous one to help you develop strong math skills.</p>
              </div>
            {:else if activeSubject === 'science'}
              <div class="description-box science">
                <p class="text-gray-700">Explore the fascinating world of 1st Grade Science! Discover living things, weather patterns, seasons, and simple machines. Learn to observe, question, and understand the world around you through hands-on activities.</p>
              </div>
            {:else if activeSubject === 'grammar'}
              <div class="description-box grammar">
                <p class="text-gray-700">Build strong language skills with our 1st Grade Grammar lessons! Learn about letters, sounds, sentence structure, and basic parts of speech. Develop your reading and writing abilities through fun, interactive exercises.</p>
              </div>
            {/if}
          </div>

          <!-- Topics Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            {#each getTopics() as topic, index}
              <div class="lesson-card">
                <div class="flex items-start justify-between mb-2">
                  <h3 class="font-semibold text-gray-800">{topic.title}</h3>
                  <span class="status-badge {topic.completed ? 'completed' : 'pending'}">
                    {topic.completed ? 'Completed' : 'Not Started'}
                  </span>
                </div>
                <p class="text-sm text-gray-600 mb-3">{topic.description}</p>
                {#if topic.link && topic.link !== '#'}
                  <a href={topic.link} class="btn-primary btn-small">
                    Start Lesson
                  </a>
                {:else}
                  <button class="btn-primary btn-small" disabled>
                    Coming Soon
                  </button>
                {/if}
              </div>
            {/each}
          </div>

          <!-- Progress Section -->
          <div class="mt-8 p-4 bg-gray-50 rounded-lg border border-gray-200">
            <h3 class="font-semibold text-gray-800 mb-2">Your Progress</h3>
            <div class="flex items-center">
              <div class="progress-bar">
                <div class="progress-fill" style="width: 0%"></div>
              </div>
              <span class="text-sm text-gray-600">0% Complete</span>
            </div>
            <p class="text-sm text-gray-600 mt-2">Complete lessons to track your progress!</p>
          </div>
        </div>
      </div>
    </div>
  </main>
</div>
