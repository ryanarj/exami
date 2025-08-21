<script lang="ts">
  import { onMount } from 'svelte';
  
  let currentQuestion = 0;
  let score = 0;
  let examCompleted = false;
  let timeElapsed = 0;
  let timer: number;
  let selectedAnswer: number | null = null;
  let showResult = false;
  let correctAnswer: number | null = null;
  
  // Generate 20 questions alternating between "before" and "after"
  const questions = Array.from({ length: 20 }, (_, index) => {
    const isBefore = index % 2 === 0; // Even indices are "before" questions
    const targetNumber = Math.floor(Math.random() * 19) + 1; // Random number 1-19
    
    let questionText: string;
    let correctAnswer: number;
    let wrongAnswer: number;
    
    if (isBefore) {
      questionText = `What number comes BEFORE ${targetNumber + 1}?`;
      correctAnswer = targetNumber;
      wrongAnswer = targetNumber + 2;
    } else {
      questionText = `What number comes AFTER ${targetNumber}?`;
      correctAnswer = targetNumber + 1;
      wrongAnswer = targetNumber - 1;
    }
    
    // Ensure wrong answer is valid (1-20)
    if (wrongAnswer < 1) wrongAnswer = targetNumber + 2;
    if (wrongAnswer > 20) wrongAnswer = targetNumber - 2;
    if (wrongAnswer < 1) wrongAnswer = 1;
    if (wrongAnswer > 20) wrongAnswer = 20;
    
    // Randomize answer positions
    const answers = [correctAnswer, wrongAnswer];
    if (Math.random() > 0.5) {
      answers.reverse();
    }
    
    return {
      text: questionText,
      answers: answers,
      correctAnswer: correctAnswer,
      explanation: isBefore 
        ? `${correctAnswer} comes before ${targetNumber + 1}`
        : `${correctAnswer} comes after ${targetNumber}`
    };
  });
  
  onMount(() => {
    startTimer();
    return () => {
      if (timer) clearInterval(timer);
    };
  });
  
  function startTimer() {
    timer = setInterval(() => {
      timeElapsed++;
    }, 1000);
  }
  
  function selectAnswer(answer: number) {
    if (selectedAnswer !== null) return; // Prevent multiple selections
    
    selectedAnswer = answer;
    correctAnswer = questions[currentQuestion].correctAnswer;
    
    if (answer === correctAnswer) {
      score++;
    }
    
    showResult = true;
    
    setTimeout(() => {
      showResult = false;
      selectedAnswer = null;
      correctAnswer = null;
      
      if (currentQuestion < questions.length - 1) {
        currentQuestion++;
      } else {
        completeExam();
      }
    }, 2000);
  }
  
  function completeExam() {
    examCompleted = true;
    if (timer) clearInterval(timer);
  }
  
  function restartExam() {
    currentQuestion = 0;
    score = 0;
    examCompleted = false;
    timeElapsed = 0;
    selectedAnswer = null;
    showResult = false;
    correctAnswer = null;
    startTimer();
  }
  
  function formatTime(seconds: number): string {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins}:${secs.toString().padStart(2, '0')}`;
  }
  
  function getGrade(): string {
    const percentage = (score / questions.length) * 100;
    if (percentage >= 90) return 'A+';
    if (percentage >= 80) return 'A';
    if (percentage >= 70) return 'B';
    if (percentage >= 60) return 'C';
    if (percentage >= 50) return 'D';
    return 'F';
  }
  
  function getFeedback(): string {
    const percentage = (score / questions.length) * 100;
    if (percentage >= 90) return 'Excellent! You know your numbers very well!';
    if (percentage >= 80) return 'Great job! You have a good understanding of numbers.';
    if (percentage >= 70) return 'Good work! Keep practicing to improve.';
    if (percentage >= 60) return 'Not bad! A bit more practice will help.';
    if (percentage >= 50) return 'Keep trying! Practice makes perfect.';
    return 'Don\'t worry! Let\'s practice more together.';
  }
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
  <!-- Header -->
  <header class="header">
    <div class="header-content">
      <div class="flex justify-between items-center py-6">
        <div class="flex items-center">
          <a href="/grade1" class="text-3xl font-bold gradient-text hover:text-indigo-700 transition-colors">Exami</a>
          <span class="ml-2 text-lg text-gray-600">Learning Platform</span>
        </div>
        <div class="text-sm text-gray-500">
          Numbers 1-20 Exam
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-4xl mx-auto px-4 py-8">
    {#if !examCompleted}
      <!-- Progress Bar -->
      <div class="card mb-8 p-6">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-6 gap-4">
          <h2 class="text-2xl font-bold text-gray-800">Numbers 1-20 Exam</h2>
          <div class="text-sm text-gray-600 whitespace-nowrap">
            Time: {formatTime(timeElapsed)}
          </div>
        </div>
        
        <div class="max-w-2xl mx-auto mb-6">
          <div class="progress-bar mb-4">
            <div class="progress-fill" style="width: {((currentQuestion + 1) / questions.length) * 100}%"></div>
          </div>
        </div>
        
        <div class="flex flex-col sm:flex-row justify-between text-sm text-gray-600 gap-2">
          <span>Question {currentQuestion + 1} of {questions.length}</span>
          <span>Score: {score}/{currentQuestion + 1}</span>
        </div>
      </div>

      <!-- Question Card -->
      <div class="card p-8">
        <div class="text-center mb-8">
          <h3 class="text-3xl font-bold text-gray-800 mb-4">
            {questions[currentQuestion].text}
          </h3>
          
          {#if showResult}
            <div class="mb-6 p-6 rounded-lg {selectedAnswer === correctAnswer ? 'bg-green-100 border-2 border-green-500' : 'bg-red-100 border-2 border-red-500'}">
              <div class="flex items-center justify-center mb-3">
                <span class="text-4xl mr-3">
                  {selectedAnswer === correctAnswer ? '😊' : '👩‍🏫'}
                </span>
                <p class="text-2xl font-bold {selectedAnswer === correctAnswer ? 'text-green-800' : 'text-red-800'}">
                  {selectedAnswer === correctAnswer ? 'Correct!' : 'Incorrect!'}
                </p>
              </div>
              <p class="text-lg mt-3 text-gray-700 text-center">
                {questions[currentQuestion].explanation}
              </p>
            </div>
          {/if}
        </div>

        <!-- Answer Choices -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          {#each questions[currentQuestion].answers as answer, index}
            <button
              class="answer-choice {selectedAnswer === answer ? (answer === correctAnswer ? 'correct' : 'incorrect') : ''} {selectedAnswer !== null ? 'disabled' : ''}"
              on:click={() => selectAnswer(answer)}
              disabled={selectedAnswer !== null}
            >
              <span class="text-2xl font-bold">{answer}</span>
            </button>
          {/each}
        </div>
      </div>
    {:else}
      <!-- Results Page -->
      <div class="card p-8 text-center">
        <div class="mb-8">
          <h2 class="text-4xl font-bold text-gray-800 mb-4">Exam Complete!</h2>
          <div class="text-6xl font-bold mb-4 {getGrade() === 'A+' ? 'text-green-600' : getGrade() === 'A' ? 'text-blue-600' : getGrade() === 'B' ? 'text-yellow-600' : getGrade() === 'C' ? 'text-orange-600' : 'text-red-600'}">
            {getGrade()}
          </div>
          <p class="text-xl text-gray-600 mb-6">{getFeedback()}</p>
        </div>

        <!-- Score Details -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
          <div class="bg-blue-50 p-4 rounded-lg">
            <div class="text-3xl font-bold text-blue-600">{score}</div>
            <div class="text-sm text-blue-800">Correct Answers</div>
          </div>
          <div class="bg-green-50 p-4 rounded-lg">
            <div class="text-3xl font-bold text-green-600">{Math.round((score / questions.length) * 100)}%</div>
            <div class="text-sm text-green-800">Success Rate</div>
          </div>
          <div class="bg-purple-50 p-4 rounded-lg">
            <div class="text-3xl font-bold text-purple-600">{formatTime(timeElapsed)}</div>
            <div class="text-sm text-purple-800">Time Taken</div>
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button class="btn-primary btn-large" on:click={restartExam}>
            Try Again
          </button>
          <a href="/grade1" class="btn-secondary btn-large">
            Back to Grade 1
          </a>
        </div>
      </div>
    {/if}
  </main>
</div>

<style>
  .answer-choice {
    padding: 2rem;
    border: 3px solid #e5e7eb;
    border-radius: 1rem;
    background-color: white;
    transition: all 0.3s ease;
    cursor: pointer;
    font-size: 1.5rem;
    font-weight: bold;
    color: #374151;
  }

  .answer-choice:hover:not(.disabled) {
    border-color: #3b82f6;
    background-color: #eff6ff;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(59, 130, 246, 0.2);
  }

  .answer-choice.correct {
    border-color: #10b981;
    background-color: #ecfdf5;
    color: #065f46;
  }

  .answer-choice.incorrect {
    border-color: #ef4444;
    background-color: #fef2f2;
    color: #991b1b;
  }

  .answer-choice.disabled {
    cursor: not-allowed;
  }

  .answer-choice.disabled:hover {
    transform: none;
    box-shadow: none;
  }
</style>
